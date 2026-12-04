# Mooncake + KVClient L3 接入（Kvcs）— PR3 实施步骤

版本：v3.0　日期：2026-12-04
代码基线：`Mooncake_l3_pr3` @ `d8436df5`（已推送 `origin/PR3`），基于 `pr2-on-feat` @ `6512481e`；feat 祖先 `cce78494`
状态：**已实现并推送**。本文描述落地版，非设计稿。测试审计后的增删见 §4.6。
对应设计：`PR 实施设计.md` §3（v1.5）、`v3.md` §2.2.3 / §3.6（v6.0）——两者的 PR3 描述已过期，以本文为准

全文行号锚定上述基线，换基线后必须重新 grep。

## 1. 范围

**落在 feat 线。** 另有 develop 线（`origin/PR2` @ `f593d035`，基线 `be985aa7`）：4 个提交标题相同，但 `BatchRemove` 多 `BatchRemoveExternalAsync` / `CompleteExternalRemove` 钩子，改法不同，本文不覆盖。

设计列 7 项 / 预算 460 行，实测 5 项已在基线：

| 项 | 状态 | 位置 |
| --- | --- | --- |
| `ReconcileMissingKvReplica` 改名 | 已落地 | `client_service.cpp:5507`（旧名全仓命中 0） |
| miss 清理门控 | 已落地，用 `UsesObjectStorage()`，比文档更宽 | `client_service.cpp:5510` |
| `Remove` 走 batch | 已落地 | `client_service.cpp:3858-3865` |
| `RemoveAll` / `RemoveByRegex` 拒绝 | 已落地 | `client_service.cpp:3887-3889`、`:3909-3911` |
| `AttachHostId` 夹 `dfs_replica_num=1` | 已落地 | `client_service.cpp:552-562` |
| **`BatchRemove` value-first** | **本 PR 落地** | `client_service.cpp:3925-3976`，+17/−7 |
| **Client 级测试** | **本 PR 落地** | 新文件 380 行 9 例 + Master/config 补 3 例 |

**⇒ 实际改动 = 1 个函数 + 1 个测试文件 + 1 行 CMake + 3 个补充用例。**

### 文档偏差

- §3.6.4 的 28 个适配器用例名全部不存在，实际仅 5 个 TEST（`kvclient_object_storage_adapter_test.cpp:171/194/217/231/252`）。根因：`3a64f2f7` 改为「一次注册长期持有」模型，`MakeCacheKey`、`RegisterBuffers`/`UnregisterBuffers`、`ToWriteErrorCode`、`Completion.terminal` 均已删除（命中 0）。「PR3 承接 19 个用例」不存在。
- `v3.md` 已按本基线重锚（v6.0）；`PR 实施设计.md` 的 PR3 行号仍按旧基线。
- 配置测试原有 5 个 kvclient 用例，审计后删 1 折 1 ⇒ **4 个**（`:195/209/309/317`，`:209` 受 `MOONCAKE_KVCLIENT_TEST_NO_SDK` 门控）。

## 2. 动机与语义

**动机**：kvclient 的 value 泄漏永久不可回收——`BatchDeleteObjects` 全仓仅 1 个调用点（`client_service.cpp:3950`），Master 侧 `DeleteObject` 仅 1 次且属 KVCS（`master_service.cpp:427`），kvclient 无淘汰（`kKvcsDfs` 仅 `KvcsDfsEviction`，`:448-450`）、无容量 provider、`ListKeys` 返回 `NOT_SUPPORTED`，内存淘汰够不到 DFS-only 对象（`metadata/lease_eviction_index.cpp:804-808` 要求 completed memory 副本）。元数据先删 ⇒ value 永久孤儿。

**目标**：kvclient 下先删 value，value 已消失（成功或幂等 not-found）才删元数据。KVCS 保持 metadata-first（有容量 provider + `KvcsDfsEviction`），新分支只判 `UsesKvClient()`。

### 2.1 H1 — lease 拒绝（预期，可自愈）

`Get` → `Query` → `ReadReplicaList` 无条件授完整 TTL lease（`master_service.cpp:4725`；默认 10 s，CI 500 ms）→ `CheckRemovable` 拒（`:7435`）。改后 value 已删、元数据保留，下次读 miss 经 reconcile 擦除（`client_service.cpp:1637`，批量 `:1955`）或 lease 过期后重试成功。`PutEnd` 授零 TTL lease（`master_service.cpp:5603`）⇒ 仅「Get 完立即 Remove」触发。

### 2.2 H2 — 并发 in-flight Put（真实回归）

`PutStart` 铸 PROCESSING descriptor（`master_service.cpp:5058-5065`）→ 写 value → `PutEnd` 才 `mark_complete()`（`:5545`）。`BatchRemove` 插在中间：

- metadata-first：`AllReplicas(fn_is_completed)` 先拒（`:7445` `REPLICA_IS_NOT_READY`），value 未动。
- value-first：value 先删，`PutEnd` 随后发布指向空值的 COMPLETE 副本 ⇒ 窗口内静默数据丢失。

`force=true` 不能规避（`:7438-7443` 注释明确 force 不绕过 replica 检查），`OBJECT_HAS_REPLICATION_TASK`（`:7447-7448`）同理，靠读 miss 自愈。

**⇒ PR 描述必须写明 trade-off：用「可自愈的短暂缺失」换掉「不可回收的永久泄漏」，不能宣称无副作用。**

### 2.3 H3 — 绕过 Client 门控（范围外，已知限制）

`RemoveAll` 的 `NOT_SUPPORTED` 只在 Client 侧。以下路径无 provider 删除、无 kvclient 守卫：

| 路径 | 位置 |
| --- | --- |
| Master `RemoveAll` → `RemoveTenantObjects` → `Erase()` | `master_service.cpp:7543`/`:7603` → `:7453-7515` → `:7509` |
| admin `POST /api/v1/remove_all` | `master_admin_service.cpp:1420-1439`，路由 `:1570` |
| `PutRevoke` 擦 PROCESSING DFS 副本 | `master_service.cpp:5788-5797` + `:5841-5846` |
| stale-handle 清理 | `master_service.cpp:5298-5325`、`:2498-2565` |

`PutEnd` 零 TTL lease ⇒ admin remove_all 不带 force 也能删大多数对象 ⇒ 整个 L3 泄漏。修复需 Master 侧 provider 删除钩子，属独立 RFC，PR3 不扩范围。

## 3. 步骤 1：改写 `Client::BatchRemove`

唯一生产改动：`mooncake-store/src/client_service.cpp:3925-3976`，**+17 / −7**。头文件不动。

**现有函数本就是两段式**：① 算 `results` → ② 收集成功项到 `removed_keys` / `removed_indices` → ③ 对成功项再算一批并按原下标回填。value-first 只需**交换 ① 和 ③ 的调用对象**，骨架、变量名、`reserve`、收集循环全部不动。

落地共 4 处：

**① 分支判定 + 第一段（`:3931-3935`）**：

```cpp
    const bool value_first =
        dfs_storage_backend_ && dfs_storage_backend_->UsesKvClient();

    auto results = value_first ? dfs_storage_backend_->BatchDeleteObjects(keys)
                               : master_client_.BatchRemove(keys, force);
```

**② 条数归一化（`:3937-3940`，review 后补）**：

```cpp
    if (value_first && results.size() != keys.size()) {
        results.assign(keys.size(),
                       tl::make_unexpected(ErrorCode::INTERNAL_ERROR));
    }
```

`DeleteBatch` 是虚接口、无条数契约，`BatchDeleteObjects` 直接透传不归一化。若不补这段，短返回值会被 `std::min` **静默截断**：尾部 key 既不删元数据也不报错。DFS backend 另外 4 处调用点（`distributed_storage_backend.cpp:767/957/1030/1108`）都做了同样归一化，此处补齐以保持一致。

**③ 第二段门控与调用对象（`:3954-3960`）**：

```cpp
    if (!removed_keys.empty() &&
        (value_first ||
         (dfs_storage_backend_ && dfs_storage_backend_->UsesKvcs()))) {
        const auto deleted =
            value_first
                ? master_client_.BatchRemove(removed_keys, force)
                : dfs_storage_backend_->BatchDeleteObjects(removed_keys);
```

**④ 去掉覆盖条件（`:3967`）**——唯一一处逻辑改动：

```cpp
                results[removed_indices[i]] = deleted[i];   // 原为 if (!deleted[i]) ...
```

原来第二段只需覆盖失败项（成功项本就是成功）；现在 kvclient 第二段是元数据删除，**成功失败都必须覆盖**，否则 lease 拒绝会被静默丢弃。对 KVCS 无影响（写回成功是幂等）。

**要点：**

1. **收集循环未改**（`:3946-3951` 仍是 `if (results[i])`）。设计稿曾在此加 `OBJECT_NOT_FOUND` 分支，**已删除**：SDK `trans_task_utils.cc` 的 `ResultBufferEntryToStatus` 按 opType 分派，`ENTRY_KEY_NOT_FOUND`/`ENTRY_DATA_NOT_EXIST` 只在 `BATCH_STORE`/`BATCH_LOAD` 分支产生，**DELETE 分支只产 `ENTRY_DELETE_FAILED` 或 `IO_ERROR`**；加上 `CQE_KEY_NOT_EXIST` 已在适配器 `:293` 折叠 ⇒ `DeleteBatch` 永不返 `OBJECT_NOT_FOUND`，该分支是死代码。
2. **`removed_indices` 不可用 `removed_keys.size()` 替代**。它是**稀疏**的（3 key 中间失败 ⇒ `[0,2]`），`size()` 只能做长度比较，做不了下标映射。已实验：改成 `results[i]` 后 `MixedBatchRetiresOnlyDeletedKeys` 失败。
3. `BumpKeyGenerations(keys)`（`:3927`）与 `RemoveHotKeys(removed_keys)`（`:3972`）**不动**。`removed_keys` 现装「value 已删项」——元数据删除失败时该 key 仍移出热缓存，这是对的：value 已不存在，留缓存只会读脏数据。
4. 空 `keys`：第一段仍发一次 0-key 调用，`removed_keys` 空 ⇒ 第二段跳过，与旧代码对称。

**兼容性**：重复 key 适配器不去重，3 个相同 key 全返 OK ⇒ 都进第二段 ⇒ master 第 1 成功、第 2/3 `OBJECT_NOT_FOUND`，与 `batch_remove_test.cpp:234-247` 一致。无 backend 时第二段跳过，退化为纯 master 删除。

## 4. 步骤 2：Client 级测试

新文件 `mooncake-store/tests/kvclient_client_remove_test.cpp`。

**绝不能挂在 `if(MOONCAKE_KVCLIENT_SDK_FOUND)` 下。** `.github/` 61 个文件中 `KVCLIENT` 命中 0 ⇒ 该开关在 CI 恒 OFF ⇒ 适配器 TU（`src/CMakeLists.txt:735-738`）与现有测试目标（`tests/CMakeLists.txt:501-506`）全被排除，现有 5 个适配器测试在 CI 一次都没跑过。

### 4.1 无 SDK 配方

| 步 | 做法 | 依据 |
| --- | --- | --- |
| 1 | `MOONCAKE_DFS_FS_ADAPTER=kvclient` + `EmbeddedMaster` ⇒ `use_kvclient_=true` | `master_service.cpp:907-919`，零 SDK 依赖 |
| 2 | 绕过工厂，直接构造 `DistributedStorageBackend(file_cfg, dist_cfg{fs_adapter_type="kvclient"}, nullptr, fakeAdapter)` | `UsesKvClient()` = `object_storage_adapter_` 非空 + config 字符串（`distributed_storage_backend.h:78-80`），不探测 SDK；工厂无 SDK 返 `NOT_SUPPORTED`（`storage_backend.cpp:7220-7229`） |
| 3 | `backend_->Init()` ⇒ 仅调 `fakeAdapter->Init()` | `Init()` 的 `UsesObjectStorage()` 分支；须 `enable_health_check=false`，否则还会调 `CheckHealth` |
| 4 | `client->SetDfsStorageBackend(backend_)` | `client_service.h:794`，public |

构造约束：`CHECK((fs_adapter_ != nullptr) != (object_storage_adapter_ != nullptr))`（`distributed_storage_backend.cpp:228`）⇒ `fs_adapter` 传 `nullptr`。

### 4.2 复用骨架

| 需要 | 抄哪里 |
| --- | --- |
| fake 对象适配器（全部纯虚已实现） | `object_storage_backend_test.cpp:23-103` `MemoryObjectAdapter` |
| backend 构造 | `object_storage_backend_test.cpp:161-168`，`fs_adapter_type` 改 `"kvclient"` |
| Client + Master fixture | `dfs_sync_client_test.cpp:54-100`（env → `master_.Start` → `Client::Create` `:120` → `MountSegment` → 注入 `:99`） |
| DFS-only 写配置 | 同上 `:132-137` `DfsOnlyConfig()` |
| env RAII | 同上 `SetEnv`/`RestoreEnv`，或 `master_service_dfs_scenario_test.cpp:17-38` |
| lease 时长 | `InProcMasterConfigBuilder().set_default_kv_lease_ttl(...)`（`master_config.h:1639`） |

fake 适配器需补：override `DeleteBatch` 记录调用序列与入参、可注入逐项错误与条数不符（基类默认串行调 `Delete`，不记批次，`object_storage_adapter.h:122-128`）；走 Put 建对象时还需 override `RegisterMemory`/`UnregisterMemory` 返 `{}`（基类默认 `NOT_SUPPORTED`，`:136-146`）。

### 4.3 三个陷阱

1. **断言元数据存在性用无 lease 探针。** `Query`/`BatchQuery`（`master_service.cpp:4725`）与 `ExistKey`/`BatchExistKey`（`:2963`/`:3002`）都授 lease，会污染后续 Remove。用 `ProbeKey`（`client_service.cpp:4342`）或 `BatchProbeKey`（`:4369`）——传 `grant_lease=false`（`master_service.cpp:2968`/`:3029`）。但测 miss reconcile 必须用 `Query`：reconcile 要求 `resolved_tenant_id`（`client_service.cpp:5514`），而 `QueryReadOnly` 丢弃该字段（`:1412-1424`）。
2. **不要在未 `Connect` 的 Client 上调 `SetDfsStorageBackend`。** 它启动 heartbeat（`client_service.cpp:913-923`），首轮立即 `Ping`（`:5936-5939`），而 `invoke_rpc_with_client_pool` 无空指针保护地解引用 `client_pool`（`master_client.cpp:467`），未 Connect 时为 null ⇒ 崩。用 `Client::Create(...)`。
3. **`ReconcileMissingKvReplica`（`client_service.h:1107`）与 `AttachHostId`（`:1187`）都是 private**，`Client` 无 test peer（头文件仅 `:99` 一处 `friend class Client`，位于 `ReadReplicaSelector` 内，方向相反）⇒ 只能经 `Get`/`Put` 间接覆盖。`BatchRemove`/`Remove`/`RemoveAll`/`RemoveByRegex`/`SetDfsStorageBackend`/`ProbeKey` 均 public。

### 4.4 无需 link-wrap

用 lease 制造「元数据删除必失败」，断言 fake 适配器收到 `DeleteBatch` 且 `ProbeKey` 仍 true ⇒ 唯一对应 value-first。`-Wl,--wrap` 先例仅限静态构建（`src/CMakeLists.txt:187-200`、`real_client_shutdown_test.cpp:17-31`）；`MasterClient` 无 virtual，`DistributedStorageBackend` 的 `BatchDeleteObjects`/`UsesKvClient` 非虚，均无法子类打桩。

### 4.5 用例清单（落地 9 个）

| 用例 | 构造 → 断言 |
| --- | --- |
| `ValueFirstDeleteOrder` | DFS-only 对象 → `Query` 授 lease → `BatchRemove(force=false)`：返 `OBJECT_HAS_LEASE`，适配器收到 `DeleteBatch`，`ProbeKey` 仍 true |
| `ValueDeleteFailureKeepsBoth` | 注入 `DFS_SERVICE_UNAVAILABLE`：返该错误，两侧保留；清注入后重试成功 |
| `MixedBatchRetiresOnlyDeletedKeys` | 3 key 注入 1 个失败 ⇒ provider 收全部 3 个、master 只收 2 个，下标与错误正确回填 |
| `RemoveAllAndRegexAreNotSupported` | 两接口 `NOT_SUPPORTED`，`ProbeKey` 不变，适配器零调用 |
| `DuplicateKeysKeepPerKeyResults` | 3 个相同 key ⇒ 第 1 成功、第 2/3 `OBJECT_NOT_FOUND` |
| `EmptyBatchReturnsNoResults` | 空批返空；第一段仍调一次空 `DeleteBatch` |
| `ShortProviderResultFailsEveryKey` | `short_delete_result=true` ⇒ 全项 `INTERNAL_ERROR`，三个 key 元数据均保留 |
| `MissReconcileEvictsDfsReplica` | 从适配器抹掉 value（不经 Client）→ `Query`+`Get` 返 `OBJECT_NOT_FOUND` → `ProbeKey` false |
| `KvcsKeepsMetadataFirst` | `fs_adapter_type="kvcs-lowlevel"` ⇒ provider **零调用**，value 仍在（与第 1 条恰好相反） |

### 4.6 测试审计（2026-12-04，覆盖 PR1~3 而非仅 PR3）

对全部 kvclient 测试做了一轮审计：3 层并行分析 + 每条发现对抗性验证，19 条提案**驳回 6 条**。

**删除 2 个（均经实验证明）**

| 用例 | 为什么删 |
| --- | --- |
| `AbsentValueIsFoldedIntoSuccessByAdapter`（原 `ValueDeleteMissIsSuccess`） | fake 的 `DeleteBatch`（`kvclient_client_remove_test.cpp:59-74`）**根本不查 `objects`**，不在 `delete_errors` 里就无条件返成功 ⇒ `objects.erase("k")` 是惰性操作。实验：删掉该行测试照常通过。剩余断言与 `MixedBatchRetiresOnlyDeletedKeys` 同分支。真正的折叠在 SDK 适配器，fake 完全绕开 |
| `DistributedStorageConfigValidationTest.KvClientIsNotAValidAllocatorBackend` | `Validate()==true` 已被另两个 kvclient 用例断言；`ValidateForAllocator()==false` 是 `UsesObjectStorage()` 通用行为，OSS 孪生测试覆盖同一行。**删除+折叠**：把该断言并入 `KvClientSkipsFilesystemRootChecks`（必须折叠——若 `"kvclient"` 从 `UsesObjectStorage()` 摘掉，OSS 测试仍绿，只有 kvclient 断言能抓到） |

**新增 3 个（均无 SDK 依赖、CI 执行，且做过变异验证）**

| 用例 | 守护 | 变异验证 |
| --- | --- | --- |
| `MasterServiceTest.KvClientObjectStorageRejectsRecovery` | kvclient + oplog 启动期 throw（`master_service.cpp:908-913`） | 删 throw → 失败 ✅ |
| `MasterServiceTest.KvClientAdapterAloneEnablesDfs` | 仅设 adapter 即启用 DFS（`:844-845`） | 删 `\|\| UsesKvClient()` → 失败 ✅ |
| `FileStorageConfigTest.RemoteObjectStorageSkipsLocalPathChecks` | 远端对象存储跳过本地路径校验（`file_storage_config.cpp:244-251`） | 自带 posix 对照，同配置必须失败 ✅ |

**驳回的关键提案（不要日后又加回来）**

- `EmptyBatchReturnsNoResults` / `DuplicateKeysKeepPerKeyResults` **不删**：与 `batch_remove_test` 走**不同 backend、不同分支**（后者从不设 DFS backend）。断言相似 ≠ 路径相同。
- `Client::RegisterDfsMemory` / `UnregisterDfsMemory` 转发**不补**：6 行纯 pass-through，测它等于测参数有没有传过去，同义反复；permanent 语义已由适配器测试覆盖。
- `DeleteBatch` 空 key / `PutBatch` 重复 key **不补**：feature 之前就存在、PR1~3 未改动，超出范围。

**已知未覆盖（需单独立项，不混入本 PR）**

- 适配器 10 项缺口（`GetBatch` 快乐路径与错误映射、`Exists` 三分支、`DeleteBatch` 折叠、`PutV` 多 iovec 合并、`PutBatch` 写向错误覆盖与提交失败、`RegisterMemory` 结果校验、`waitForCompletion` 异常、析构注销）——**全部需要 FakeKvClient，CI 不执行**。
- arena staging 与 RealClient buffer 钩子：**可**在无 SDK 下测（`FakeAcceleratorDevice` + `AcceleratorDeviceRegistrar` 可全局注册，见 `runtime_accelerator_test.cpp:10`；RealClient 经 friend 可注入 fake backend），但需新建 fixture、跨文件注册全局设备，改动面远超本次清理。

### 4.7 用例总数

| 文件 | 用例数 | CI 执行 |
| --- | --- | --- |
| `kvclient_client_remove_test.cpp` | 9 | ✅ |
| `kvclient_object_storage_adapter_test.cpp` | 5 | ❌ SDK 门控 |
| `distributed_storage_config_test.cpp`（kvclient 部分） | 4 | ✅（1 个仅无 SDK 时启用） |
| `master_service_test.cpp`（kvclient 部分） | 2 | ✅ |
| `file_storage_config_test.cpp`（新增） | 1 | ✅ |
| **合计** | **21** | **16 个在 CI 跑** |

## 5. 步骤 3：CMake

`mooncake-store/tests/CMakeLists.txt`，放在 SDK 门控（`:499-506`）**之外**，例如紧邻 `:425`：

```cmake
add_store_test(kvclient_client_remove_test kvclient_client_remove_test.cpp)
```

`add_store_test`（`:3-19`）已链所需库，不需要 `Mooncake::kvclient`——该测试不 include SDK 头。

## 6. 步骤 4：文档同步

| 文档 | 改什么 |
| --- | --- |
| `PR 实施设计.md` §3.2 / §3.6.4 | 去掉已落地项；测试清单按实测重写 |
| `v3.md` §0.1 / §2.2.3 / §3.6 / §4.1 / §5 | PR3 状态改「已落地」；行号重锚；20 个用例改 5 个；移除「删除 value 泄漏」限制项 |

本仓库 `docs/` 的 kvclient 命中 0，无需改动。（若将来要改，先读 `docs/AGENTS.md`。）

## 7. 本地验证

CI 绿灯不证明任何 kvclient 代码被编译过。环境已就绪（WSL `~/kv` 持久保留）。

**主验证（无 SDK，CI 等价）：**

```bash
# 构建目录必须在家目录 ext4；/tmp 是 tmpfs，WSL 关 VM 即清空
REPO=/mnt/d/xiaojun/work/Mooncake/Mooncake
MC_BUILD=$HOME/kv/mc_build
cmake -S "$REPO" -B "$MC_BUILD" -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DUSE_HTTP=ON -DUSE_ETCD=OFF -DUSE_CXL=ON -DUSE_REDIS=ON \
  -DUSE_CUDA=OFF -DUSE_MNNVL=OFF -DUSE_UB=OFF -DWITH_P2P_STORE=OFF \
  -DWITH_STORE_GO=OFF -DWITH_STORE_RUST=OFF \
  -DBUILD_UNIT_TESTS=ON -DBUILD_EXAMPLES=OFF -DENABLE_DEBUG_SYMBOLS=OFF \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache
cmake --build "$MC_BUILD" --target kvclient_client_remove_test --parallel 4
"$MC_BUILD"/mooncake-store/tests/kvclient_client_remove_test
```

本机无 CUDA，用上面的 OFF 组合（对应 `ci.yml:980`），别照抄含 `USE_CUDA=ON` 的那套。15 GB 内存下 `-j24` 会 OOM，用 `--parallel 4`。

**回归确认（带 SDK，本 PR 不改适配器）：** 加 `-DMOONCAKE_KVCLIENT_SDK_ROOT=$HOME/kv/prefix -DMOONCAKE_KVCLIENT_REQUIRED=ON`，configure 须输出 `KVClient SDK found`，再单编适配器 TU 并用 `nm -C` 确认符号。`REQUIRED=ON` 必须带，否则找不到 SDK 是静默跳过（`src/CMakeLists.txt:288-302`）。

**pre-commit：**

```bash
git fetch origin main
pre-commit run --files $(git diff --name-only --diff-filter=ACMR origin/main...HEAD)
```

不用 `--all-files`。`mooncake-code-format` 钩子只处理已 staged 文件，未 stage 时 Passed 是空跑——先 `git add` 再跑，或用 `clang-format-20 --dry-run`。

WSL 坑（详见记忆 `kvclient-sdk-local-build`）：MSYS 改写路径/变量、Windows PATH 含空格导致内联 export 失败、`.sh` 的 CRLF、WSL 侧 git 须对齐 `core.autocrlf`。

## 8. 验收

| 项 | 标准 |
| --- | --- |
| value-first 顺序 | provider 删除先于 master；lease 拒绝时 value 已删、元数据保留 |
| value 删除失败 | 该 key 两者保留可重试，其他 key 不受影响 |
| 条数守卫 | 第一段短于入参 ⇒ 全项 `INTERNAL_ERROR`（`:3937-3940`）；第二段条数不符 ⇒ 该批全项 `INTERNAL_ERROR` |
| 下标回填 | 混合批次逐项结果与入参下标严格对应 |
| KVCS 不回归 | 仍 metadata-first；KVCS / oss / s3 / hf3fs / posix 测试全绿 |
| 批量删除门控 | kvclient 下 `NOT_SUPPORTED`，元数据完全未变 |
| miss 自愈 | DFS 副本 + tenant 已解析 + entry 级 not-found ⇒ 擦元数据；ReplicaID 不匹配则保留 |
| 热缓存 | `BumpKeyGenerations` 覆盖全部 key；`RemoveHotKeys` 覆盖第一段成功项（value-first 下即 value 已删项） |
| 空批 / 重复 key | 与既有 `batch_remove_test` 一致 |
| **测试在 CI 真实执行** | 新目标不在 SDK 门控内，无 SDK 构建下可编译并通过 |
| Master 门控 | kvclient + oplog 启动期 throw；仅设 adapter 即启用 DFS |
| 远端存储配置 | kvclient 下 `FileStorageConfig::Validate` 跳过本地路径校验 |

**实测结果（2026-12-04）**

| 套件 | 结果 |
| --- | --- |
| `kvclient_client_remove_test`（带 SDK / 无 SDK 各一次） | 9/9 ✅ |
| `master_service_test` | 133/133 ✅ |
| `distributed_storage_config_test` | 16/16 ✅ |
| `file_storage_config_test` | 15/15 ✅ |
| `batch_remove_test`（既有回归） | 7/7 ✅ |
| clang-format-20 | 全部改动文件 0 违规 |
| pre-commit（PR 范围） | 全部 Passed |

## 9. 已知限制（写进 PR 描述）

PR3 新增/保留的两条：**H2 并发 Put 窗口**（§2.2）、**H3 绕过 Client 的元数据删除**（§2.3）。

**H1 的措辞必须硬**（外部 review 指出，已采纳）：lease 保护的是**数据本身**（`lease.h:16-18` 注释），value 先删对 lease 持有者是**契约违约**，不能淡化为「短暂缺失」。提交说明已写明「a lease no longer protects the value」。用户决定保持现状，不做 tombstone —— 现有 `MarkRemovedAndPersist` 全锁在 `enable_ha_ && enable_oplog_` 之后，而 kvclient 启动期就拒绝 oplog，需给非 HA 路径新造机制 + 新 RPC，属独立 RFC。

其余承自 PR1/PR2，详见 `v3.md` §5：无 key 枚举、无容量管理与淘汰、512B 对齐属调用方契约（D-1）、`enable_health_check` 须为 false（D-2）、多 slice host 读被拒、截断读不可检测、无可观测性、不支持恢复。

## 10. PR 提交

- 实际提交：`d8436df5` **`[Store] Remove kvclient values before their metadata`**（已推送 `origin/PR3`，fast-forward 后又 `--force-with-lease` 补 DCO）
- 用 `.github/pull_request_template.md`；Module 选 Mooncake Store；**Merge Priority 建议 P1**（现有部署删除会永久泄漏 L3），而非模板默认 P2。
- < 500 LOC 不触发 RFC；开 PR 前检查是否已有 issue / open PR 覆盖。
- **不加 `Co-authored-by: Claude`**（用户 2026-12-04 明确要求，优先于 `AGENTS.md`）。
- DCO 由人类作者签。本次经用户明确授权后 `--amend -s` 补签，身份 `zhangwenjun <zwj20000328@gmail.com>`。
- 提交前 `git diff` 复核 + PR 范围 pre-commit。
- 描述必须写明 §2.2 trade-off 与 §2.3 限制，不能宣称无副作用。
