# Mooncake + KVClient L3 接入（Kvcs）— PR1 逐行代码解读

版本：v2.0　日期：2026-11-25

---

## 0. 阅读约定

### 0.1 基线

| 项 | 值 |
| --- | --- |
| 分支 | `Mooncake_l3_pr1`，HEAD `6e705711` |
| 本机 SDK | `tmp_pr1641/ucm-pr`，分支 `feat/kvclient-typed-keys-namespaces`，tip `0149f2b` |
| 适配器 | [kvclient_object_storage_adapter.cpp](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) 255 行 |

### 0.2 行号规则

链接指向**当前工作区**，点击即命中；无历史锚点。

### 0.3 验证状态

适配器 TU 用 `~/kv` 中**真实构建**的 SDK（非 stub）编译：exit 0、0 error、0 warning（`-Wall -Wextra`），产物约 44 KB。CI 不编译该文件（`.github/` 下无任何 `KVCLIENT` 字样），只能本地验证。

---

## 1. 改动总览

| 层 | 文件 |
| --- | --- |
| 配置 | [environment_variables.h](mooncake-common/include/environment_variables.h#L177)、[kvclient_config.h](mooncake-store/include/storage/distributed/kvclient/kvclient_config.h)、[distributed_storage_config.h](mooncake-store/include/config/distributed_storage_config.h#L27)、[distributed_storage_config.cpp](mooncake-store/src/config/distributed_storage_config.cpp#L78) |
| 接线 | [distributed_storage_backend.h](mooncake-store/include/storage/distributed/distributed_storage_backend.h#L78)、[file_storage_config.cpp](mooncake-store/src/config/file_storage_config.cpp#L238)、[file_storage.cpp](mooncake-store/src/file_storage.cpp#L162)、[real_client.cpp](mooncake-store/src/real_client.cpp#L1618)、[storage_backend.cpp](mooncake-store/src/storage_backend.cpp#L6522) |
| 门控 | [client_service.cpp](mooncake-store/src/client_service.cpp#L3967)、[client_service.h](mooncake-store/include/client_service.h#L1099)、[master_service.cpp](mooncake-store/src/master_service.cpp#L916)、[master_service.h](mooncake-store/include/master_service.h#L2070) |
| 适配器 | [kvclient_adapter_factory.h](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h)、[kvclient_object_storage_adapter.h](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h)、[kvclient_object_storage_adapter.cpp](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) |
| 构建 | [src/CMakeLists.txt](mooncake-store/src/CMakeLists.txt#L223)、[tests/CMakeLists.txt](mooncake-store/tests/CMakeLists.txt#L402) |
| 测试 | [distributed_storage_config_test.cpp](mooncake-store/tests/distributed_storage_config_test.cpp#L194) |

---

## 2. 环境变量

[environment_variables.h:176-178](mooncake-common/include/environment_variables.h#L176)

```cpp
struct KvClientEnvironmentVariables {
    MC_DEFINE_ENV_VAR(std::string, MOONCAKE_KVCLIENT_CONFIG);
};
```

- **176** —— 紧邻 `KvcsEnvironmentVariables`，同类后端聚在一起。
- **177** —— `MC_DEFINE_ENV_VAR`（[L10-11](mooncake-common/include/environment_variables.h#L10)）展开为 `inline static constexpr EnvironmentVariable<std::string>`，把类型与名字绑进同一常量，`inline` 允许头文件定义。
- **178** —— 无需注册表：`Environ::ReadOr` 按引用取值。

只有 1 个变量；max-object-size 与 wait-timeout 已删除——超时归 SDK，大小与对齐由 KvClient 判定。

---

## 3. SDK-free 配置单元

[kvclient_config.h](mooncake-store/include/storage/distributed/kvclient/kvclient_config.h)（31 行）

- **L3** —— 只需 `<string>`。
- **L5** —— `tl::expected`。
- **L7-9** —— 环境变量、`Environ::ReadOr`、`ErrorCode`。
- **L13-14** —— 注释固定本文件的约束：必须能在没有 SDK 的环境编译，因为 `storage_backend.cpp` 经工厂头间接依赖它。
- **L15-16** —— 唯一字段 `config_path`。
- **L18-26** —— `FromEnvironment()`：`ReadOr` 读环境变量，空路径即 `INVALID_PARAMS`，按值返回。
- **L28** —— `Validate()` 只检查非空。

保留 `Validate()` 是因为 `Init()`（[adapter .cpp:41](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L41)）也要调用它，覆盖测试注入路径。

---

## 4. SDK-free 工厂声明

[kvclient_adapter_factory.h](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h)（16 行）

- **L3/L5** —— `unique_ptr`、`expected`。
- **L7** —— 基类完整定义：声明返回 `unique_ptr<ObjectStorageAdapter>` 需要完整类型。
- **L11-12** —— 注释说明存在理由：`storage_backend.cpp` 在 SDK 缺失时也要编译，只能 include 这个不含 `kv_*.h` 的头。
- **L13-14** —— 返回**基类**指针，调用方无需知道派生类。

---

## 5. 适配器类声明

[kvclient_object_storage_adapter.h](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h)

### 5.1 include 区 [L1-L10](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L1)

- **L3-L5** —— `memory` / `string` / `vector`。
- **L7-L8** —— SDK 头。这两行决定本文件只能被 SDK-enabled 的 TU include，故 L16-17 有显式警告。
- **L9** —— 配置结构体。
- **L10** —— 基类。

### 5.2 类头与接口 [L14-L45](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L14)

- **L14** —— `kKvClientAdapterName = "kvclient"`，必须与 [distributed_storage_config.h:33](mooncake-store/include/config/distributed_storage_config.h#L33) 的比较值逐字一致。
- **L18** —— `final`。
- **L20-L24** —— 生产构造 + 测试注入构造；析构在 `.cpp` 里调 `Shutdown()`。
- **L26-L42** —— 基类全部纯虚函数；漏一个即成抽象类。签名对照见 [object_storage_adapter.h](mooncake-store/include/storage/distributed/object_storage_adapter.h)。
- **L44-L45** —— `Init()` 与 `GetName()`。有意不覆写 `GetRange`/`CheckHealth`/`SupportsSinglePutAttempt`/`PutOnce`/`PutVOnce`——基类默认实现已给出 `NOT_SUPPORTED` 或 `false`。

### 5.3 私有部分 [L48-L59](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L48)

```cpp
    enum class OpKind { kDelete, kStore, kLoad, kExist };

    struct Completion {
        std::vector<kv::Status> entryStatus;
    };

    Completion waitForCompletion(kv::TaskId task_id, size_t entry_count);
    static ErrorCode ToErrorCode(const kv::Status& status, OpKind op);

    KvClientAdapterConfig config_;
    std::unique_ptr<kv::KvClient> kv_client_;
    bool initialized_ = false;
```

- **L48 `OpKind`** —— 同一个 SDK 状态码在删除、写入、读取下含义不同，映射需要知道来源操作。当前 `DeleteBatch` 传 `kDelete`，其余三项为数据面预留。
- **L50-52 `Completion`** —— 只剩 `entryStatus`。任务级错误一律填满、没有「保留句柄」语义，不再需要 `terminal` 标志。
- **L54** —— `Wait` 在 SDK 侧非 const，故本函数也非 const。
- **L55** —— `static` 纯映射。
- **L57-59** —— 配置副本按值持有；客户端独占；标志声明处初始化。

---

## 6. `Init()`

[kvclient_object_storage_adapter.cpp:39-72](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L39)

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Init() {
    if (initialized_) return {};
    if (!config_.Validate())
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);

    // Injected client (test seam): only the adapter config is validated.
    if (kv_client_) {
        initialized_ = true;
        return {};
    }

    auto client = kv::CreateKvClient();
    if (!client) return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

    kv::KvClientConfig cfg;
    // The adapter needs the generic resolver so logical keys are hashed
    // verbatim, and the batch protocol so single-key requests carry per-entry
    // results.
    if (!kv::KvClientConfig::LoadFromFile(config_.config_path, cfg).ok() ||
        cfg.keyResolution.engine != kv::InferenceEngine::GENERIC ||
        !cfg.useBatchIoForSingleKey) {
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    }

    // Init is not idempotent; the local client is only committed to the member
    // after this succeeds, so a retry starts from a fresh client.
    if (!client->Init(cfg).ok())
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

    kv_client_ = std::move(client);
    initialized_ = true;
    LOG(INFO) << "KVClient adapter initialized";
    return {};
}
```

- **L40** —— 幂等短路。
- **L41-42** —— 先校验配置再建资源。
- **L45-48** —— 注入客户端只跳过创建与加载，仍要求配置合法。
- **L50-51** —— 局部变量 `client`。SDK 的 `Init` 不幂等（无条件置 `initialized_`），失败时若已污染成员，重试会撞上半初始化客户端而假成功；用局部变量保证失败后成员状态完全不变。
- **L53-61** —— **配置全部来自文件，适配器只校验不覆盖**：
  - 必须 `engine == GENERIC`：其他 resolver 会剥离 `group:` / `pp_rank:` / `_cp.._pp..` 等字段，改变键的物理身份，把不同逻辑键映射到同一物理键。
  - 必须 `useBatchIoForSingleKey == true`：非 batch 的单键路径只返回 CQE 状态、没有逐条结果，读 miss 会退化成通用失败。
  - 两者都是 SDK 默认值，但配置文件可以覆盖，所以必须显式拒绝。
- **L63-66** —— 失败返回服务不可用，局部 `client` 析构。
- **L68-71** —— 先转移所有权再置标志，不会留下「已初始化但无客户端」的中间态。

---

## 7. 错误码映射

[kvclient_object_storage_adapter.cpp:74-139](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L74)

- **L76** —— `using kv::StatusCode` 缩短书写。
- **L78-79** —— `OK` 直通。
- **L81-83** —— 两种超时 → `RPC_TIMEOUT`，区分超时与服务故障。
- **L85-86** —— `CANCELED` → `TASK_CANCELED`：有独立错误码时不要并进内部错误。
- **L88-96** —— 路由/视图/设备侧故障 → `DFS_SERVICE_UNAVAILABLE`。注释强调 `NOT_FOUND` 是路由错误而非对象缺失——误映射会让读路径驱逐仍有效的 DFS 副本。
- **L98-100** —— `ENTRY_DELETE_FAILED` 只在删除路径有意义，其他操作下是内部错误。
- **L102-105** —— `ENTRY_RETRY_ADVISED` 在写入/读取下按服务故障上报；删除路径不产生它。
- **L107-108** —— `ENTRY_NO_RETRY_ADVISED` 显式不可重试，归内部错误。
- **L110-116** —— `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST`：LOAD 与 BATCH_STORE 共用一个解码器，读是 miss、写是写失败。
- **L118-120** —— `CQE_KEY_NOT_EXIST` 同上；删除路径已在 `DeleteBatch` 里单独按成功处理。
- **L122-123** —— 参数错误 → `INVALID_PARAMS`。
- **L125-128** —— 容量类 → `NO_AVAILABLE_HANDLE`，可退避重试。
- **L130-137** —— 兜底。注释列出不可能出现或属协议异常的码，避免读者以为漏映射。

---

## 8. `waitForCompletion()`

[kvclient_object_storage_adapter.cpp:141-166](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L141)

```cpp
kv::TaskResult result;
const auto wait_status = kv_client_->Wait(task_id, 0, result);
const auto code = wait_status.ok() ? result.status.code : wait_status.code;
const kv::Status& task_status =
    wait_status.ok() ? result.status : wait_status;

Completion completion;
if (code == kv::StatusCode::OK || code == kv::StatusCode::PARTIAL_FAILED) {
    if (result.entryStatus.size() != entry_count) {
        completion.entryStatus.assign(
            entry_count, kv::Status::Error(kv::StatusCode::INTERNAL_ERROR,
                                           "entry count mismatch"));
        return completion;
    }
    completion.entryStatus = std::move(result.entryStatus);
    return completion;
}

// Wait consumes the task even on timeout, so no task-level error is
// retryable here; report it for every entry.
completion.entryStatus.assign(entry_count, task_status);
return completion;
```

- **L145** —— `Wait(task_id, 0, ...)`：`0` 表示用 SDK 配置的 `defaultWaitTimeoutMs`，适配器不设第二套超时。
- **L146** —— 双层状态：`Wait` 返回值是等待层，`result.status` 是任务层；等待层成功时才看任务层。
- **L151-159** —— 唯一可信分支。条目数与提交数不符即契约违背，用 `INTERNAL_ERROR` 填满，保证下游按位置取值不越界；相等则整体移动，避免拷贝。
- **L162-165** —— 其余一切任务级状态（`TASK_NOT_FOUND`、`TIMEOUT`、`IN_PROGRESS`、`CANCELED` 及各种终态错误）统一用任务级状态填满。**理由**：`Wait` 消费任务，即使超时也 `Remove(taskId)`，任何任务级错误都没有重试语义，调用方也不需要保留句柄。

---

## 9. 键的解析

适配器不再自己哈希，也不再持有 `MakeCacheKey`。所有键走同一条路径：

```cpp
cache_keys.push_back(kv::CacheKey::FromString(key));
```

- SDK 的 `KeyResolver::Resolve` 对字符串键走 `ParseEngineKey` → `XXH64`，产出 8 字节身份。
- `FromString` 本身不会失败，因此 `cache_keys[i]` 与 `keys[i]` 恒等对应——这是 `DeleteBatch` 能按位置回填结果、不需要下标映射的前提。
- 解析结果取决于 `inference.engine`，这正是 `Init` 强制 `GENERIC` 的原因。

---

## 10. `Delete()` / `DeleteBatch()`

### 10.1 `Delete()` [L168-174](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L168)

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Delete(
    const std::string& key) {
    std::array<std::string, 1> keys{key};
    auto results = DeleteBatch(keys);
    return results.empty() ? tl::make_unexpected(ErrorCode::INVALID_PARAMS)
                           : std::move(results.front());
}
```

单键复用批量路径，避免两套语义。`std::array` 在栈上，`std::span` 隐式构造，零堆分配。

### 10.2 `DeleteBatch()` [L176-208](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L176)

```cpp
if (!initialized_ || !kv_client_) {
    return Errors<void>(keys.size(), ErrorCode::DFS_SERVICE_UNAVAILABLE);
}
if (keys.empty()) return {};

std::vector<kv::CacheKey> cache_keys;
cache_keys.reserve(keys.size());
for (const auto& key : keys) {
    if (key.empty())
        return Errors<void>(keys.size(), ErrorCode::INVALID_PARAMS);
    cache_keys.push_back(kv::CacheKey::FromString(key));
}

kv::TaskId task_id = kv::kInvalidTaskId;
const auto submit = kv_client_->DeleteAsync(cache_keys, task_id);
if (!submit.ok())
    return Errors<void>(keys.size(), ToErrorCode(submit, OpKind::kDelete));

const auto completion = waitForCompletion(task_id, cache_keys.size());
ObjectStorageIoResults results(keys.size());
for (size_t i = 0; i < keys.size(); ++i) {
    const auto& status = completion.entryStatus[i];
    // Deleting an absent key is success; "not exist" is the end state the
    // caller asked for.
    results[i] =
        (status.ok() || status.code == kv::StatusCode::CQE_KEY_NOT_EXIST)
            ? tl::expected<void, ErrorCode>{}
            : tl::make_unexpected(ToErrorCode(status, OpKind::kDelete));
}
return results;
```

- **L178-180** —— 双重守卫：既查标志也查指针，注入构造与未初始化都覆盖。
- **L181** —— 空请求直接返回空结果。
- **L183-189** —— 逐键转换。`FromString` 不失败，所以不需要压缩下标；空 key 是调用方违约（master 的 `BatchRemove` 与 `PrepareWriteStart` 都拒绝空 key），整批返回 `INVALID_PARAMS`，而不是让 SDK 去删「空串派生出的身份」。
- **L191-194** —— 提交失败时任务未被接受，没有逐条结果，全量填提交错误。
- **L196-206** —— 结果按位置回填。删除不存在的键视为成功——这正是调用方想要的状态；其余状态经 `ToErrorCode(..., kDelete)` 映射。
- **L197** —— `entryStatus` 长度由 `waitForCompletion` 保证等于 `keys.size()`，无越界。

---

## 11. 数据面桩与工厂

### 11.1 桩 [L210-245](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L210)

`Put`、`PutV`、`PutBatch`、`Get`、`GetBatch`、`Exists`、`ListKeys` 全部返回 `NOT_SUPPORTED`。

- 单值接口直接 `tl::make_unexpected(NOT_SUPPORTED)`。
- 批量接口用 `Errors<T>`（[L16-23](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L16)）填满**正确数量**的错误，满足基类「每请求一结果、顺序一致」的契约。

### 11.2 工厂 [L247-252](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L247)

返回 `unique_ptr<ObjectStorageAdapter>`，与 [kvclient_adapter_factory.h:13-14](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h#L13) 逐字一致；只调生产构造函数，`Init()` 由后端稍后调用。

---

## 12. 配置层

### 12.1 后端类型 [distributed_storage_config.h:27-33](mooncake-store/include/config/distributed_storage_config.h#L27)

把 `"kvclient"` 加入 `UsesObjectStorage()`，kvclient 自动继承对象存储的全部既有行为（跳过文件系统分配器、走 object adapter、被 `ValidateForAllocator` 拒绝）。

### 12.2 校验分支 [distributed_storage_config.cpp:78-92](mooncake-store/src/config/distributed_storage_config.cpp#L78)

在 `UsesKvcs()` 之后、`fsdir` 检查之前提前返回：强制 `single_tenant`，跳过 `fsdir`/`shard_count`/`shard_capacity`/`alignment`/`eviction_check_interval` 等文件系统专属校验。

单租户是硬约束：同步写路径传原始用户键，只有 offload/read 的 RPC 路径用 `TenantId::MakeScopedKey`；SDK 的 `IoOptions.kvns` 未被消费，多租户会直接碰撞。

---

## 13. 接线层

| 位置 | 作用 |
| --- | --- |
| [real_client.cpp:1618](mooncake-store/src/real_client.cpp#L1618) | `enable_kvclient` 与 `enable_kvcs` 平行，并强制 `storage_backend_type = kDistributed` |
| [file_storage.cpp:162](mooncake-store/src/file_storage.cpp#L162) | `enable_dfs` 加 `UsesKvClient()`，并把后端注入 client |
| [file_storage_config.cpp:238](mooncake-store/src/config/file_storage_config.cpp#L238) | 远程对象存储跳过本地目录校验 |
| [storage_backend.cpp:77](mooncake-store/src/storage_backend.cpp#L77) | 条件 include SDK-free 工厂头 |
| [storage_backend.cpp:6522](mooncake-store/src/storage_backend.cpp#L6522) | kvclient 走工厂；无 SDK 时记日志并 `NOT_SUPPORTED` |
| [distributed_storage_backend.h:78](mooncake-store/include/storage/distributed/distributed_storage_backend.h#L78) | 后端级 `UsesKvClient()` 谓词 |

---

## 14. 运行期门控

### 14.1 Master

| 位置 | 改动 |
| --- | --- |
| [master_service.cpp:852](mooncake-store/src/master_service.cpp#L852) | `enable_dfs_` 纳入 `UsesKvClient()` |
| [master_service.cpp:916-933](mooncake-store/src/master_service.cpp#L916) | 新增 kvclient 分支：拒绝 oplog/snapshot 恢复，置 `use_kvclient_`，不建文件系统分配器并返回 |
| [master_service.cpp:5082](mooncake-store/src/master_service.cpp#L5082) | 为 kvclient 铸单个 DFS descriptor |
| [master_service.cpp:5240-5243](mooncake-store/src/master_service.cpp#L5240) | `PutStart` 准入条件放行 `use_kvclient_` |
| [master_service.h:2070](mooncake-store/include/master_service.h#L2070) | 新增成员 `use_kvclient_` |

只改第一行不够：不加 [916](mooncake-store/src/master_service.cpp#L916) 的分支，代码会继续走到文件系统分配器，用空的 `fsdir` 建 `ShardAllocator` 并失败；不加 [5240](mooncake-store/src/master_service.cpp#L5240) 的条件，`PutStart` 会把所有 `dfs_replica_num > 0` 的请求判为 `DFS_SERVICE_UNAVAILABLE`。

### 14.2 Client

| 位置 | 作用 |
| --- | --- |
| [client_service.cpp:602](mooncake-store/src/client_service.cpp#L602) `AttachHostId` | kvclient 同样限定 `dfs_replica_num = 1` |
| [client_service.cpp:3880](mooncake-store/src/client_service.cpp#L3880) `Remove` | 转 `BatchRemove` |
| [client_service.cpp:3907](mooncake-store/src/client_service.cpp#L3907) `RemoveByRegex` | 无键列举能力，返回 `NOT_SUPPORTED`，避免只删元数据 |
| [client_service.cpp:3929](mooncake-store/src/client_service.cpp#L3929) `RemoveAll` | 同上 |
| [client_service.cpp:3967](mooncake-store/src/client_service.cpp#L3967) `BatchRemove` | **删除链路的关键**：`UsesKvcs()` 或 `UsesKvClient()` |
| [client_service.cpp:5523](mooncake-store/src/client_service.cpp#L5523) `ReconcileMissingKvReplica` | 从 `UsesKvcs()` 改为 `UsesObjectStorage()`，覆盖 kvclient |

删除链路：`Remove` → `BatchRemove` → `BatchDeleteObjects`（内部用 `UsesObjectStorage()`）→ 适配器 `DeleteBatch`。

---

## 15. 构建

- **检测** [src/CMakeLists.txt:223-307](mooncake-store/src/CMakeLists.txt#L223)：`pkg_check_modules` 之外补 `find_path` + 两个 `find_library`，`PATH_SUFFIXES` 覆盖源码树与 install 布局。
- **fail-fast** [L289-298](mooncake-store/src/CMakeLists.txt#L289)：`REQUIRED=ON` 或指定了 root 却找不到则 `FATAL_ERROR`。
- **源文件** [L733-736](mooncake-store/src/CMakeLists.txt#L733)：仅在找到 SDK 时加入 `MOONCAKE_STORE_CLIENT_SOURCES`，不进 `SHARED_SOURCES`（master 保持厂商中立）。
- **宏与链接** [L760-767](mooncake-store/src/CMakeLists.txt#L760)：定义在 `mooncake_store_client_objects`；最终库 [L881-883](mooncake-store/src/CMakeLists.txt#L881) 再链接一次。

`storage_backend.cpp` 只出现在 `CLIENT_SOURCES`（[L119](mooncake-store/src/CMakeLists.txt#L119)），该列表只喂给同一个 target，因此宏无遗漏。

---

## 16. 测试

| 用例 | 锁定行为 |
| --- | --- |
| [L194](mooncake-store/tests/distributed_storage_config_test.cpp#L194) `ExplicitKvClientAdapterSelectsObjectStorage` | 字符串解析 + 谓词互斥 |
| [L207](mooncake-store/tests/distributed_storage_config_test.cpp#L207) `KvClientFactoryReturnsNotSupportedWithoutSdk` | 无 SDK 时返回 `NOT_SUPPORTED`（只在 SDK 缺失的构建编译） |
| [L309](mooncake-store/tests/distributed_storage_config_test.cpp#L309) `KvClientRejectsMultiTenant` | 单租户强制 |
| [L316](mooncake-store/tests/distributed_storage_config_test.cpp#L316) `KvClientSkipsFilesystemRootChecks` | 分支先于 `fsdir` 检查返回 |
| [L328](mooncake-store/tests/distributed_storage_config_test.cpp#L328) `KvClientIsNotAValidAllocatorBackend` | 不能当分配器后端 |

宏门控 [tests/CMakeLists.txt:402-405](mooncake-store/tests/CMakeLists.txt#L402) 取反：只在 SDK 缺失时定义 `MOONCAKE_KVCLIENT_TEST_NO_SDK=1`。
