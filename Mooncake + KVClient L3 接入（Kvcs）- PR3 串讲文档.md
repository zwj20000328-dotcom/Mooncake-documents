# Mooncake + KVClient L3 接入（Kvcs）— PR3 串讲文档

版本：v2.0　日期：2026-12-04（测试审计后）

## 基线

| 项 | 值 |
| --- | --- |
| 分支 | `Mooncake_l3_pr3` @ `d8436df5`，基于 `pr2-on-feat` @ `6512481e` |
| 改动 | 已推送提交 3 文件 +398/−7；审计后工作区另有 4 个测试文件 +34/−19 |
| 前置 | PR1 控制面、PR2 数据面 |
| 行号 | 指向当前工作区 |

---

# 第一部分：功能与结构

## 1.1 定位

PR3 只改 `BatchRemove`：kvclient 下先删 value、再删元数据。其余删除路径的门控（`Remove` 走 batch、`RemoveAll` / `RemoveByRegex` 返回 `NOT_SUPPORTED`、读 miss 自愈）已在基线，本 PR 用测试锁定。

## 1.2 为什么改

kvclient 的 value 一旦漏删就无法回收：Master 只在 `BatchRemove` 这一个调用点触发 value 删除，kvclient 也没有按 key 枚举和淘汰。

原顺序是「先删元数据，成功后再删 value」。元数据删除成功而 value 删除失败时，元数据已经没了，这个 value 再也找不回来。对调后，value 删除失败的 key 元数据仍在，重试 `BatchRemove` 即可删掉。

## 1.3 删除顺序

```mermaid
sequenceDiagram
    autonumber
    participant CL as Client
    participant BE as DistributedStorageBackend
    participant AD as ObjectStorageAdapter
    participant M as Master

    CL->>BE: BatchDeleteObjects(keys)
    BE->>AD: DeleteBatch(keys)
    AD-->>CL: 逐项结果
    loop 每个删除成功的 key
        CL->>M: BatchRemove(removed_keys, force)
    end
    CL-->>CL: 结果按原下标回填
```

| 顺序 | 适用 | value 删除失败 | 元数据删除失败（如 lease 未过期） |
| --- | --- | --- | --- |
| value-first | kvclient | 元数据保留，可重试 | value 已删，元数据保留；下次读 miss 时自愈 |
| metadata-first | KVCS（不变） | 元数据已删，value 泄漏 | value 不动 |

已知代价：lease 不再能保护 value。lease 未过期时 Master 仍拒绝删除元数据，但 value 已经删掉，对持有 lease 的读方来说数据提前消失了。两种情况会触发：删除一个刚被读过的对象，或者删除与一个尚未完成的写并发。两者都会在下一次读 miss 时清掉残留的元数据。

---

# 第二部分：代码实现

## 2.1 改动清单

| 文件 | + | − | 改动 |
| --- | ---: | ---: | --- |
| [client_service.cpp:3925-3976](../Mooncake/mooncake-store/src/client_service.cpp#L3925-L3976) | 17 | 7 | `BatchRemove` 两段调换，加条数守卫 |
| [kvclient_client_remove_test.cpp](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp) | 368 | 0 | 新增，9 个用例（审计删 1） |
| [tests/CMakeLists.txt:426](../Mooncake/mooncake-store/tests/CMakeLists.txt#L426) | 1 | 0 | 注册测试目标 |

审计后补充（覆盖 PR1~3，非仅 PR3）：

| 文件 | 改动 |
| --- | --- |
| [master_service_test.cpp:230](../Mooncake/mooncake-store/tests/master_service_test.cpp#L230) | +2 例：oplog 启动拒绝、仅设 adapter 即启用 DFS |
| [file_storage_config_test.cpp:342](../Mooncake/mooncake-store/tests/file_storage_config_test.cpp#L342) | +1 例：远端存储跳过本地路径校验 |
| [distributed_storage_config_test.cpp:317](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L317) | 删 1 例并把其独有断言折叠进 `KvClientSkipsFilesystemRootChecks` |

## 2.2 `BatchRemove`

[client_service.cpp:3931-3970](../Mooncake/mooncake-store/src/client_service.cpp#L3931-L3970)

```cpp
const bool value_first =
    dfs_storage_backend_ && dfs_storage_backend_->UsesKvClient();

auto results = value_first ? dfs_storage_backend_->BatchDeleteObjects(keys)
                           : master_client_.BatchRemove(keys, force);
```

第一段按 `value_first` 二选一，第二段对调。`results` 的下标始终对应入参 `keys`，第二段的结果经 `removed_indices` 回填到原位置。

```cpp
if (results[i]) {
    removed_keys.emplace_back(keys[i]);
    removed_indices.push_back(i);
}
```

只有第一段成功的 key 进入第二段。value 不存在不算失败：适配器把 SDK 的 `CQE_KEY_NOT_EXIST` 折叠成成功（[adapter.cpp:306](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L306)），所以元数据照样被清理，Client 侧不需要额外判断。

```cpp
if (value_first && results.size() != keys.size()) {
    results.assign(keys.size(),
                   tl::make_unexpected(ErrorCode::INTERNAL_ERROR));
}
```

`DeleteBatch` 是虚接口，不保证返回条数等于入参条数。条数不符时整批返回 `INTERNAL_ERROR`，不进入第二段，避免尾部 key 被静默跳过。DFS 后端的其他适配器调用点也是这样处理。

## 2.3 测试

### 测试方法

| 项 | 做法 |
| --- | --- |
| 被测对象 | 真实 `Client` + 内嵌 Master，走完整的 `BatchRemove` → Master RPC 链路 |
| value 存储 | [RecordingObjectAdapter](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L24)：内存 map，记录每次 `DeleteBatch` 的入参，可按 key 注入错误，也可让它少返回结果 |
| 接入方式 | 直接构造 `DistributedStorageBackend`（`fs_adapter_type="kvclient"`）并 `SetDfsStorageBackend`，不经过 SDK 工厂 |
| 顺序判定 | 不打桩、不拦截 RPC：先用 `Query` 授予 lease，使元数据删除必然失败，再断言适配器已收到删除 |
| 元数据探测 | `ProbeKey`，不授 lease，避免干扰后续断言 |
| 构建接线 | `add_store_test` 在 SDK 门控**之外**，无 SDK 的 CI 也会编译并执行 |

### 测试结果

无 SDK 构建（与 CI 一致），9 个用例全部通过。

| 用例 | 操作 | 断言 |
| --- | --- | --- |
| [L224](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L224) `ValueFirstDeleteOrder` | `Query` 授 lease 后 `BatchRemove` | 返回 `OBJECT_HAS_LEASE`；value 已删；元数据保留 |
| [L240](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L240) `ValueDeleteFailureKeepsBoth` | 注入 `DFS_SERVICE_UNAVAILABLE`，再重试 | 首次返回该错误，两侧保留；重试成功 |
| [L259](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L259) `MixedBatchRetiresOnlyDeletedKeys` | 3 个 key，其中 1 个注入失败 | 仅失败 key 保留元数据；下标一致；适配器只调 1 次 |
| [L281](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L281) `RemoveAllAndRegexAreNotSupported` | 调 `RemoveAll`、`RemoveByRegex` | 均 `NOT_SUPPORTED`；适配器零调用；对象不变 |
| [L299](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L299) `DuplicateKeysKeepPerKeyResults` | 同一 key 传 3 次 | 第 1 项成功，第 2、3 项 `OBJECT_NOT_FOUND` |
| [L312](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L312) `EmptyBatchReturnsNoResults` | 传空列表 | 返回空；适配器收到 1 次空调用 |
| [L319](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L319) `ShortProviderResultFailsEveryKey` | 让适配器少返回一条结果 | 3 个 key 全 `INTERNAL_ERROR`；元数据全保留 |
| [L337](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L337) `MissReconcileEvictsDfsReplica` | 抹掉 value 后 `Get` | `Get` 返 `OBJECT_NOT_FOUND`；元数据被清除 |
| [L352](../Mooncake/mooncake-store/tests/kvclient_client_remove_test.cpp#L352) `KvcsKeepsMetadataFirst` | 换 `kvcs-lowlevel`，授 lease 后 `BatchRemove` | 返回 `OBJECT_HAS_LEASE`；value 未删；适配器零调用 |

前 3 个锁定 PR3 的删除顺序，中间 4 个锁定 `BatchRemove` 边界行为，后 2 个锁定基线已有行为。

另有 3 个补充用例（同样无 SDK、CI 执行）：

| 用例 | 断言 |
| --- | --- |
| [master_service_test.cpp:230](../Mooncake/mooncake-store/tests/master_service_test.cpp#L230) `KvClientObjectStorageRejectsRecovery` | kvclient + oplog 构造 `MasterService` 抛 `std::invalid_argument` |
| [master_service_test.cpp:241](../Mooncake/mooncake-store/tests/master_service_test.cpp#L241) `KvClientAdapterAloneEnablesDfs` | 不设 `MOONCAKE_ENABLE_DFS`，仅设 adapter ⇒ `EnableDfs` 为真 |
| [file_storage_config_test.cpp:342](../Mooncake/mooncake-store/tests/file_storage_config_test.cpp#L342) `RemoteObjectStorageSkipsLocalPathChecks` | kvclient 下空路径 `Validate()` 通过；换 posix 同配置必须失败 |

### 测试有效性

对代码做两种临时改动后分别重跑，确认用例能拦住回退：

| 临时改动 | 失败的用例 | 通过 |
| --- | --- | --- |
| 改回「先删元数据」 | `ValueFirstDeleteOrder`、`ValueDeleteFailureKeepsBoth`、`MixedBatchRetiresOnlyDeletedKeys`、`ShortProviderResultFailsEveryKey`、`EmptyBatchReturnsNoResults` | 其余 4 个 |
| 只去掉条数守卫 | `ShortProviderResultFailsEveryKey` | 其余 8 个 |
| 删掉 Master 的 oplog throw | `KvClientObjectStorageRejectsRecovery` | — |
| 删掉 `\|\| UsesKvClient()` 启用门 | `KvClientAdapterAloneEnablesDfs` | — |

### 测试审计（2026-12-04）

对 PR1~3 全部 kvclient 测试做了一轮审计（3 层并行分析 + 逐条对抗性验证），19 条提案驳回 6 条。

**删 2**：
- `AbsentValueIsFoldedIntoSuccessByAdapter` —— fake 的 `DeleteBatch` 不查 `objects`，`objects.erase` 是惰性操作（删掉该行测试照常通过），剩余断言与 `MixedBatchRetiresOnlyDeletedKeys` 同分支。
- `KvClientIsNotAValidAllocatorBackend` —— 断言三重重复；独有部分已折叠进 `KvClientSkipsFilesystemRootChecks`。

**增 3**：见上表，均做过变异验证。

**驳回**：`EmptyBatch` / `DuplicateKeys` 不删（与 `batch_remove_test` 走不同 backend 不同分支）；`RegisterDfsMemory` 转发不补（6 行 pass-through，同义反复）；`DeleteBatch` 空 key、`PutBatch` 重复 key 不补（feature 前既有，PR1~3 未改）。

### 用例总数

| 文件 | 用例数 | CI 执行 |
| --- | ---: | --- |
| `kvclient_client_remove_test.cpp` | 9 | ✅ |
| `kvclient_object_storage_adapter_test.cpp` | 5 | ❌ SDK 门控 |
| `distributed_storage_config_test.cpp`（kvclient） | 4 | ✅ |
| `master_service_test.cpp`（kvclient） | 2 | ✅ |
| `file_storage_config_test.cpp`（新增） | 1 | ✅ |
| **合计** | **21** | **16 个在 CI 跑** |

### 未覆盖

- `force=true` 的删除。
- 真实 SDK 适配器的 10 项行为（`GetBatch`、`Exists` 三分支、`DeleteBatch` 折叠、`PutV` 多 iovec、写向错误覆盖、提交失败、`RegisterMemory` 结果校验、`waitForCompletion` 异常、析构注销）——需 FakeKvClient，**CI 不执行**，应单独立项。
- arena staging 与 RealClient buffer 钩子：**可**无 SDK 测（`FakeAcceleratorDevice` 可全局注册），但需新建 fixture，改动面大。
- 删除与并发写同时发生的情况（即 H2 窗口）。

## 2.4 复现

```bash
# 无 SDK，与 CI 一致。构建目录放在 WSL 家目录下，不要放 /tmp。
cmake -S <repo> -B ~/pr3_build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DUSE_HTTP=ON -DUSE_ETCD=OFF -DUSE_CXL=ON -DUSE_REDIS=ON \
  -DUSE_CUDA=OFF -DUSE_MNNVL=OFF -DUSE_UB=OFF -DWITH_P2P_STORE=OFF \
  -DWITH_STORE_GO=OFF -DWITH_STORE_RUST=OFF \
  -DBUILD_UNIT_TESTS=ON -DBUILD_EXAMPLES=OFF -DENABLE_DEBUG_SYMBOLS=OFF
ninja -C ~/pr3_build mooncake-store/tests/kvclient_client_remove_test
~/pr3_build/mooncake-store/tests/kvclient_client_remove_test
```

10 个用例约 40 秒。
