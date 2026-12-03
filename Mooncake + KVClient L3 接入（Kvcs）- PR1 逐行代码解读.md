# Mooncake + KVClient L3 接入（Kvcs）— PR1 逐行代码解读

版本：v3.0　日期：2026-12-03　代码基线：`pr2-on-feat` @ `3a64f2f7`（含 PR2）

行号链接指向当前工作区，均已按该提交核对。

---

## 1. 改动总览

| 层 | 文件 |
| --- | --- |
| 配置 | [environment_variables.h](../Mooncake/mooncake-common/include/environment_variables.h#L179)、[kvclient_config.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_config.h)、[distributed_storage_config.h](../Mooncake/mooncake-store/include/config/distributed_storage_config.h#L27)、[distributed_storage_config.cpp](../Mooncake/mooncake-store/src/config/distributed_storage_config.cpp#L78) |
| 接线 | [distributed_storage_backend.h](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L78)、[file_storage_config.cpp](../Mooncake/mooncake-store/src/config/file_storage_config.cpp#L248)、[file_storage.cpp](../Mooncake/mooncake-store/src/file_storage.cpp#L164)、[real_client.cpp](../Mooncake/mooncake-store/src/real_client.cpp#L1641)、[storage_backend.cpp](../Mooncake/mooncake-store/src/storage_backend.cpp#L7220) |
| 门控 | [client_service.cpp](../Mooncake/mooncake-store/src/client_service.cpp#L3925)、[client_service.h](../Mooncake/mooncake-store/include/client_service.h#L1107)、[master_service.cpp](../Mooncake/mooncake-store/src/master_service.cpp#L907)、[master_service.h](../Mooncake/mooncake-store/include/master_service.h#L2089) |
| 适配器 | [kvclient_adapter_factory.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h)、[kvclient_object_storage_adapter.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h)、[kvclient_object_storage_adapter.cpp](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) |
| 构建 | [src/CMakeLists.txt](../Mooncake/mooncake-store/src/CMakeLists.txt#L225)、[tests/CMakeLists.txt](../Mooncake/mooncake-store/tests/CMakeLists.txt#L421) |
| 测试 | [distributed_storage_config_test.cpp](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L194) |

---

## 2. 环境变量

[environment_variables.h:179-181](../Mooncake/mooncake-common/include/environment_variables.h#L179)

```cpp
struct KvClientEnvironmentVariables {
    MC_DEFINE_ENV_VAR(std::string, MOONCAKE_KVCLIENT_CONFIG);
};
```

- `MC_DEFINE_ENV_VAR`（[L10-11](../Mooncake/mooncake-common/include/environment_variables.h#L10)）展开为 `inline static constexpr EnvironmentVariable<std::string>`，类型与名字绑定，`inline` 允许头文件定义。
- `Environ::ReadOr` 按引用取值，无注册表。
- 仅此 1 个变量；max-object-size、wait-timeout 已删除——超时归 SDK，大小与对齐由 KvClient 判定。

---

## 3. SDK-free 配置单元

[kvclient_config.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_config.h)（31 行）

- **L3/L5** —— `<string>`、`tl::expected`。
- **L7-9** —— 环境变量、`Environ::ReadOr`、`ErrorCode`。
- **L13-14** —— 注释固定约束：无 SDK 环境也必须可编译。
- **L15-16** —— 唯一字段 `config_path`。
- **L18-26** —— `FromEnvironment()`：`ReadOr` 读环境变量，空路径即 `INVALID_PARAMS`，按值返回。
- **L28** —— `Validate()` 只检查非空；`Init()`（[adapter.cpp:63](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L63)）复用，覆盖测试注入路径。

---

## 4. SDK-free 工厂声明

[kvclient_adapter_factory.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h)（15 行）

- **L3/L5** —— `unique_ptr`、`expected`。
- **L7** —— 基类完整定义：返回 `unique_ptr<ObjectStorageAdapter>` 需要完整类型。
- **L11** —— 注释说明存在理由：`storage_backend.cpp` 在 SDK 缺失时也必须编译，只能 include 这个不含 `kv_*.h` 的头。
- **L12-13** —— 返回基类指针，调用方无需知道派生类。

---

## 5. 适配器类声明

[kvclient_object_storage_adapter.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h)（76 行；实现 527 行）

### 5.1 include 区 [L1-L12](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L1)

- **L3-L7** —— 标准库；**L11-L12** —— 配置结构体与基类。
- **L9-L10** —— SDK 头 `kv_client.h` / `kv_types.h`；本头只能被 SDK-enabled 的 TU include（L18-19 警告）。

### 5.2 类头与接口 [L16-L49](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L16)

- **L16** —— `kKvClientAdapterName = "kvclient"`，须与 [distributed_storage_config.h:33](../Mooncake/mooncake-store/include/config/distributed_storage_config.h#L33) 的比较值逐字一致。
- **L20** —— `final`。
- **L22-L25** —— 生产构造、测试注入构造、析构（`.cpp` 中注销全部区间后 `Shutdown()`）。
- **L27-L43** —— 覆写纯虚接口：`Put`、`PutV`、`PutBatch`、`Get`、`GetBatch`、`Exists`、`Delete`、`DeleteBatch`、`ListKeys`。
- **L45-L49** —— `Init`、`RegisterMemory`、`UnregisterMemory`、`GetName`；两个注册接口基类只有默认 `NOT_SUPPORTED`。
- 不覆写 `GetRange`、`GetBatchWithCompletion`、`CheckHealth`、`SupportsSinglePut*`、`PutOnce`、`PutVOnce`，沿用基类默认。

### 5.3 私有部分 [L51-L73](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L51)

| 成员 | 行 | 作用 |
| --- | --- | --- |
| `struct Completion { std::vector<kv::Status> entryStatus; }` | L52-54 | 逐条状态 |
| `struct Region { base; size; handle; permanent; }` | L56-61 | 已注册区间 |
| `waitForCompletion(kv::TaskId, size_t)` | L63 | 非 const（SDK `Wait` 非 const） |
| `static ToErrorCode(const kv::Status&)` | L64 | 纯映射，无操作类型参数 |
| `FindHandle(void*, size_t) const` | L65-66 | 纯包含查找，未命中 `INVALID_PARAMS` |
| `config_` / `kv_client_` / `initialized_` | L68-70 | 配置副本、独占客户端、启动标志 |
| `regions_mutex_` / `regions_` | L72-73 | `std::mutex` 保护注册表 |

---

## 6. `Init()`

[kvclient_object_storage_adapter.cpp:61-94](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L61)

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

- **L62** —— 幂等短路；**L63-64** —— 先校验配置再建资源。
- **L67-70** —— 注入客户端只跳过创建与文件加载，仍要求配置合法。
- **L75-83** —— 配置全部来自文件，适配器只校验不覆盖：`engine` 必须 `GENERIC`（其他 resolver 改写键身份）；`useBatchIoForSingleKey` 必须为 true（否则单键路径没有逐条结果，读 miss 退化为通用失败）。
- **L87-88** —— SDK `Init` 不幂等；失败不污染成员，重试从新客户端开始。
- **L90-93** —— 先转移所有权再置标志，不留下「已初始化但无客户端」的中间态。

---

## 7. 错误码映射

[kvclient_object_storage_adapter.cpp:96-156](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L96)

| SDK 状态 | `ErrorCode` | 行 |
| --- | --- | --- |
| `TIMEOUT` / `CQE_IO_TIMEOUT` | `RPC_TIMEOUT` | L99-101 |
| `NOT_FOUND` / `NOT_INITIALIZED` / `CONNECTION_ERROR` / `BUFFER_NOT_REGISTERED` / `RESOURCE_BUSY` / `CQE_RESOURCE_BUSY` | `DFS_SERVICE_UNAVAILABLE` | L103-112 |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` | L114-116 |
| `CQE_WRITE_FAULT` | `DFS_SERVICE_UNAVAILABLE` | L118-119 |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` | L121-122 |
| `ENTRY_DELETE_FAILED` / `ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` | L124-127 |
| `ENTRY_NO_RETRY_ADVISED` | `INTERNAL_ERROR` | L129-130 |
| `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` / `CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` | L132-135 |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` | L137-138 |
| 其余（协议异常、未知结果、`CQE_KEY_ALREADY_EXISTED`） | `INTERNAL_ERROR` | L140-155 |

- `NOT_FOUND` 是路由错误，不是对象缺失；映射成 `OBJECT_NOT_FOUND` 会让读路径驱逐仍有效的 DFS 副本。
- 写路径的 `FILE_WRITE_FAIL` 由 `PutBatch` 内局部 `to_error` 补充（[L324-333](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L324)）。
- 删除不存在的键在 `DeleteBatch` 内按成功处理（[L289-295](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L289)）。

---

## 8. `waitForCompletion()`

[kvclient_object_storage_adapter.cpp:158-183](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L158)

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

- **L162** —— `Wait(task_id, 0, ...)`：`0` 表示用 SDK 配置的 `defaultWaitTimeoutMs`，适配器不设第二套超时。
- **L163-165** —— 双层状态：等待层成功时才看任务层。
- **L168-177** —— `OK` / `PARTIAL_FAILED` 且条目数相等才采信；不等即契约违背，用 `INTERNAL_ERROR` 填满，保证下游按位置取值不越界。
- **L179-182** —— 其余任务级状态统一填满。`Wait` 消费任务，即使超时也 `Remove(taskId)`，没有重试语义。

---

## 9. 键的解析

所有键走 `kv::CacheKey::FromString`（[L279](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L279)、[L384](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L384)、[L451](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L451)、[L495](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L495)）。

- `FromString` 不失败，`cache_keys[i]` 与 `keys[i]` 恒等对应，`DeleteBatch` 可按位置回填，无需下标映射。
- 解析结果取决于 `inference.engine`，这是 `Init` 强制 `GENERIC` 的原因。

---

## 10. `Delete()` / `DeleteBatch()`

### 10.1 `Delete()` [L259-265](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L259)

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Delete(
    const std::string& key) {
    std::array<std::string, 1> keys{key};
    auto results = DeleteBatch(keys);
    return results.empty() ? tl::make_unexpected(ErrorCode::INVALID_PARAMS)
                           : std::move(results.front());
}
```

单键复用批量路径，避免两套语义；`std::array` 在栈上，`std::span` 隐式构造，零堆分配。

### 10.2 `DeleteBatch()` [L267-298](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L267)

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
if (!submit.ok()) return Errors<void>(keys.size(), ToErrorCode(submit));

const auto completion = waitForCompletion(task_id, cache_keys.size());
ObjectStorageIoResults results(keys.size());
for (size_t i = 0; i < keys.size(); ++i) {
    const auto& status = completion.entryStatus[i];
    // Deleting an absent key is success; "not exist" is the end state the
    // caller asked for.
    results[i] =
        (status.ok() || status.code == kv::StatusCode::CQE_KEY_NOT_EXIST)
            ? tl::expected<void, ErrorCode>{}
            : tl::make_unexpected(ToErrorCode(status));
}
return results;
```

- **L269-271** —— 双重守卫：既查标志也查指针，覆盖注入构造与未初始化。
- **L272** —— 空请求直接返回空结果。
- **L274-280** —— 逐键转换；空 key 是调用方违约，整批返回 `INVALID_PARAMS`，不让 SDK 去删「空串派生出的身份」。
- **L282-284** —— 提交失败时任务未被接受，没有逐条结果，全量填提交错误。
- **L286-296** —— 按位置回填；删除不存在的键视为成功；其余状态经 `ToErrorCode` 映射。
- **L289** —— `entryStatus` 长度由 `waitForCompletion` 保证等于 `keys.size()`，无越界。

---

## 11. 数据面与工厂

数据面由 PR2 实现，逐行见 PR2 文档；此处只列契约。

| 接口 | 行 | 行为 |
| --- | --- | --- |
| `Put` / `PutV` | L300-311 | 转单元素 `PutBatch` |
| `PutBatch` | L313-414 | 守卫 → `FindHandle` → 一次 `StoreAsync`；局部 `to_error` 把 `CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` 映射为 `FILE_WRITE_FAIL` |
| `Get` | L416-421 | 转单元素 `GetBatch` |
| `GetBatch` | L423-484 | 守卫 → `FindHandle` → 一次 `LoadAsync`；成功返回请求长度 |
| `Exists` | L486-513 | `QueryAsync`；`ENTRY_KEY_EXIST` → true，`ENTRY_KEY_NOT_EXIST` → false |
| `ListKeys` | L515-518 | `NOT_SUPPORTED` |

工厂 [L520-525](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L520) 返回 `unique_ptr<ObjectStorageAdapter>`，与 [kvclient_adapter_factory.h:12-13](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h#L12) 一致；只调生产构造函数，`Init()` 由后端稍后调用。

---

## 12. 配置层

### 12.1 后端类型 [distributed_storage_config.h:27-33](../Mooncake/mooncake-store/include/config/distributed_storage_config.h#L27)

`UsesObjectStorage()` 纳入 `"kvclient"`，自动继承对象存储行为：跳过文件系统分配器、走 object adapter、被 `ValidateForAllocator` 拒绝（[cpp:155-161](../Mooncake/mooncake-store/src/config/distributed_storage_config.cpp#L155)）。`UsesKvClient()` 是独立谓词（L33）。

### 12.2 校验分支 [distributed_storage_config.cpp:78-92](../Mooncake/mooncake-store/src/config/distributed_storage_config.cpp#L78)

在 `UsesKvcs()` 之后、`fsdir` 检查之前提前返回：强制 `single_tenant`，跳过文件系统专属校验。

单租户是硬约束：同步写路径传原始用户键（offload/read 的 RPC 路径才用 `TenantId::MakeScopedKey`），而 SDK 的 `IoOptions.kvns` 未被消费。

---

## 13. 接线层

| 位置 | 作用 |
| --- | --- |
| [real_client.cpp:1641-1647](../Mooncake/mooncake-store/src/real_client.cpp#L1641) | `enable_kvclient` 与 `enable_kvcs` 平行，并强制 `storage_backend_type = kDistributed`；L1661-1670 注册 `client_buffer_allocator_` |
| [file_storage.cpp:164-166](../Mooncake/mooncake-store/src/file_storage.cpp#L164) | `enable_dfs` 纳入 `UsesKvClient()`，并把后端注入 client |
| [file_storage_config.cpp:248-249](../Mooncake/mooncake-store/src/config/file_storage_config.cpp#L248) | 远程对象存储跳过本地目录校验 |
| [storage_backend.cpp:78](../Mooncake/mooncake-store/src/storage_backend.cpp#L78) | 条件 include SDK-free 工厂头 |
| [storage_backend.cpp:7220-7229](../Mooncake/mooncake-store/src/storage_backend.cpp#L7220) | kvclient 走工厂；无 SDK 时记日志并 `NOT_SUPPORTED` |
| [distributed_storage_backend.h:78-80](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L78) | 后端级 `UsesKvClient()` 谓词 |

---

## 14. 运行期门控

### 14.1 Master

| 位置 | 改动 |
| --- | --- |
| [master_service.cpp:844-845](../Mooncake/mooncake-store/src/master_service.cpp#L844) | `enable_dfs_` 纳入 `UsesKvClient()` |
| [master_service.cpp:907-919](../Mooncake/mooncake-store/src/master_service.cpp#L907) | kvclient 分支：拒绝 oplog/snapshot 恢复，置 `use_kvclient_`，不建文件系统分配器并返回 |
| [master_service.cpp:5058-5065](../Mooncake/mooncake-store/src/master_service.cpp#L5058) | 为 kvclient 铸单个 DFS descriptor |
| [master_service.cpp:5223-5226](../Mooncake/mooncake-store/src/master_service.cpp#L5223) | `PrepareWriteStart` 准入条件放行 `use_kvclient_` |
| [master_service.h:2089](../Mooncake/mooncake-store/include/master_service.h#L2089) | 成员 `use_kvclient_` |

缺 L907 分支会落到空 `fsdir` 的 `ShardAllocator`；缺 L5223 条件会把所有 `dfs_replica_num > 0` 的请求判为 `DFS_SERVICE_UNAVAILABLE`。

### 14.2 Client

| 位置 | 作用 |
| --- | --- |
| [client_service.cpp:552-560](../Mooncake/mooncake-store/src/client_service.cpp#L552) `AttachHostId` | kvclient 同样限定 `dfs_replica_num = 1` |
| [client_service.cpp:3858-3864](../Mooncake/mooncake-store/src/client_service.cpp#L3858) `Remove` | 转 `BatchRemove` |
| [client_service.cpp:3883-3889](../Mooncake/mooncake-store/src/client_service.cpp#L3883) `RemoveByRegex` | 无键列举能力，返回 `NOT_SUPPORTED`，避免只删元数据 |
| [client_service.cpp:3908-3911](../Mooncake/mooncake-store/src/client_service.cpp#L3908) `RemoveAll` | 同上 |
| [client_service.cpp:3925-3965](../Mooncake/mooncake-store/src/client_service.cpp#L3925) `BatchRemove` | **删除链路的关键**：`UsesKvcs()` 或 `UsesKvClient()` |
| [client_service.cpp:5507-5512](../Mooncake/mooncake-store/src/client_service.cpp#L5507) `ReconcileMissingKvReplica` | 改用 `UsesObjectStorage()`，覆盖 kvclient |

删除链路：`Remove` → `BatchRemove` → `BatchDeleteObjects`（内部 `UsesObjectStorage()`，[distributed_storage_backend.cpp:1148](../Mooncake/mooncake-store/src/storage/distributed/distributed_storage_backend.cpp#L1148)）→ 适配器 `DeleteBatch`。

---

## 15. 构建

- **检测** [src/CMakeLists.txt:225-306](../Mooncake/mooncake-store/src/CMakeLists.txt#L225)：`pkg_check_modules` 之外补 `find_path` + 两个 `find_library`，`PATH_SUFFIXES` 覆盖源码树与 install 布局。
- **fail-fast** [L288-303](../Mooncake/mooncake-store/src/CMakeLists.txt#L288)：`MOONCAKE_KVCLIENT_REQUIRED=ON` 或指定了 root 却找不到则 `FATAL_ERROR`。
- **源文件** [L735-738](../Mooncake/mooncake-store/src/CMakeLists.txt#L735)：仅在找到 SDK 时加入 `MOONCAKE_STORE_CLIENT_SOURCES`，不进 `SHARED_SOURCES`（master 保持厂商中立）。
- **宏与链接** [L763-770](../Mooncake/mooncake-store/src/CMakeLists.txt#L763)：定义在 `mooncake_store_client_objects`；最终库 [L886-889](../Mooncake/mooncake-store/src/CMakeLists.txt#L886) 再链接一次。
- `storage_backend.cpp` 只在 `CLIENT_SOURCES`（[L121](../Mooncake/mooncake-store/src/CMakeLists.txt#L121)），该列表只喂给同一个 target，因此宏无遗漏。

---

## 16. 测试

| 用例 | 锁定行为 |
| --- | --- |
| [L194-195](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L194) `ExplicitKvClientAdapterSelectsObjectStorage` | 字符串解析 + 谓词互斥 |
| [L207-209](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L207) `KvClientFactoryReturnsNotSupportedWithoutSdk` | 无 SDK 时返回 `NOT_SUPPORTED`（只在 SDK 缺失的构建编译） |
| [L309](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L309) `KvClientRejectsMultiTenant` | 单租户强制 |
| [L316-317](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L316) `KvClientSkipsFilesystemRootChecks` | 分支先于 `fsdir` 检查返回 |
| [L328-329](../Mooncake/mooncake-store/tests/distributed_storage_config_test.cpp#L328) `KvClientIsNotAValidAllocatorBackend` | 不能当分配器后端 |

宏门控 [tests/CMakeLists.txt:421-424](../Mooncake/mooncake-store/tests/CMakeLists.txt#L421) 取反：只在 SDK 缺失时定义 `MOONCAKE_KVCLIENT_TEST_NO_SDK=1`。
