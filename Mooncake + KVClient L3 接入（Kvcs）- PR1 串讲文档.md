# Mooncake + KVClient L3 接入（Kvcs）— PR1 串讲文档

版本：v3.0　日期：2026-12-03

---

## 基线

| 项 | 值 |
| --- | --- |
| 分支 | `pr2-on-feat`（PR1 控制面已同步；数据面属 PR2） |
| 本机 SDK | `tmp_pr1641/ucm-pr`，分支 `feat/kvclient-typed-keys-namespaces`，tip `0149f2b` |
| 适配器规模 | [kvclient_object_storage_adapter.cpp](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) 527 行（含 PR2 数据面；本文只讲控制面） |

链接指向当前工作区，锚点按 `pr2-on-feat` 校验。

---

# 第一部分：功能、结构与类图

## 1.1 定位

PR1 让 `fs_adapter_type=kvclient` 在运行时能被选中并初始化，并打通删除链路。读写在 PR2。

## 1.2 PR 边界

| 已交付 | 留给后续 |
| --- | --- |
| 配置解析与校验（含单租户强制） | 数据面 `Put` / `Get` / `Exists` → PR2 |
| SDK 检测：无 `.pc` 文件时手工探测 + fail-fast | buffer 注册与 512B 对齐契约 → PR2 |
| 后端工厂接线、客户端与 Master 门槛 | value-first 删除 → PR3（miss 自愈已落地） |
| 适配器控制面：`Init` / `Delete` / `DeleteBatch` / 错误码映射 | 可观测性（metric、结构化日志）→ 未排期 |

## 1.3 端到端链路

```mermaid
flowchart TD
    A["MOONCAKE_DFS_FS_ADAPTER=kvclient"] --> B["DistributedStorageConfig::FromEnvironment"]
    B --> C{"Validate()<br/>single_tenant 必须为 true"}
    C -->|否| C1["配置校验失败"]
    C -->|是| D["RealClient::setup_internal<br/>storage_backend_type = kDistributed"]
    D --> E["FileStorage 构造<br/>enable_dfs = true"]
    E --> F["CreateStorageBackend"]
    F --> G{"UsesKvClient()?"}
    G -->|是, 有 SDK| H["CreateKvClientObjectStorageAdapter<br/>KvClientAdapterConfig::FromEnvironment"]
    G -->|是, 无 SDK| G1["return NOT_SUPPORTED"]
    H --> I["KvClientObjectStorageAdapter"]
    I --> J["DistributedStorageBackend"]
    J --> K["Init(): Validate → LoadFromFile<br/>GENERIC + useBatchIoForSingleKey 校验 → kv::KvClient::Init"]
    M["Master: enable_dfs_ = UsesKvcs() || UsesKvClient()<br/>use_kvclient_ = true"] --> N["PutStart 接受 dfs_replica_num"]
    O["Client: UsesKvcs() || UsesKvClient()"] --> P["BatchRemove → BatchDeleteObjects"]
```

运行期门槛：Master `enable_dfs_` / `use_kvclient_`（[844](mooncake-store/src/master_service.cpp#L844)、[907](mooncake-store/src/master_service.cpp#L907)、[5224](mooncake-store/src/master_service.cpp#L5224)）；Client 删除路径（[client_service.cpp:3945](mooncake-store/src/client_service.cpp#L3945)）。

## 1.4 类图

```mermaid
classDiagram
    direction TB

    class ObjectStorageAdapter {
        <<abstract>>
        +Put(logical_key, data)*
        +PutV(logical_key, iov, iovcnt)*
        +PutBatch(requests)
        +Get(logical_key, buf, len)*
        +GetBatch(requests)
        +Exists(logical_key)*
        +Delete(logical_key)*
        +DeleteBatch(logical_keys)
        +ListKeys()*
        +Init()*
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        +GetName()*
    }

    class KvClientObjectStorageAdapter {
        +KvClientObjectStorageAdapter(config)
        +KvClientObjectStorageAdapter(config, client)
        +Init()
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        +Put(logical_key, data)
        +PutV(logical_key, iov, iovcnt)
        +PutBatch(requests)
        +Get(logical_key, buf, len)
        +GetBatch(requests)
        +Exists(logical_key)
        +Delete(logical_key)
        +DeleteBatch(logical_keys)
        +ListKeys()
        +GetName()
        -waitForCompletion(task_id, entry_count)
        -ToErrorCode(status)
        -FindHandle(ptr, size)
        -KvClientAdapterConfig config_
        -unique_ptr kv_client_
        -bool initialized_
        -mutex regions_mutex_
        -vector regions_
    }
    note for KvClientObjectStorageAdapter "RegisterMemory/UnregisterMemory 与 Put/Get 等数据面方法属 PR2"

    class Completion {
        +vector entryStatus
    }

    class Region {
        +uintptr_t base
        +size_t size
        +MRHandle handle
        +bool permanent
    }

    class KvClientAdapterConfig {
        +string config_path
        +FromEnvironment()
        +Validate()
    }

    class KvClientSDK {
        <<SDK>>
        +Init(cfg)
        +Shutdown()
        +DeleteAsync(keys, task_id)
        +Wait(task_id, timeout_ms, result)
    }

    ObjectStorageAdapter <|-- KvClientObjectStorageAdapter
    KvClientObjectStorageAdapter --> KvClientAdapterConfig
    KvClientObjectStorageAdapter --> KvClientSDK
    KvClientObjectStorageAdapter *-- Completion
    KvClientObjectStorageAdapter *-- Region
```

三处结构要点：

1. **一个实现类，两套头文件**。适配器头含 SDK 头，只有 SDK-enabled 的 TU 能 include；对外只暴露 SDK-free 的 [kvclient_adapter_factory.h](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h)。
2. **键的解析交给 SDK**。适配器用 `kv::CacheKey::FromString(logical_key)`，由 SDK 的 resolver 产出 8 字节身份。
3. **错误码映射与操作无关**。`ToErrorCode(const kv::Status&)` 只按 SDK 状态码映射。

## 1.5 文件分层

| 层 | 文件 | 职责 |
| --- | --- | --- |
| **配置** | [environment_variables.h](mooncake-common/include/environment_variables.h#L180) | 声明 `MOONCAKE_KVCLIENT_CONFIG` |
| | [kvclient_config.h](mooncake-store/include/storage/distributed/kvclient/kvclient_config.h#L15) | SDK-free 配置单元 |
| | [distributed_storage_config.h](mooncake-store/include/config/distributed_storage_config.h#L27) | 识别 `kvclient` 后端类型 |
| | [distributed_storage_config.cpp](mooncake-store/src/config/distributed_storage_config.cpp#L78) | 单租户强制、跳过文件系统校验 |
| **接线** | [distributed_storage_backend.h](mooncake-store/include/storage/distributed/distributed_storage_backend.h#L78) | 后端级 `UsesKvClient()` 谓词 |
| | [file_storage_config.cpp](mooncake-store/src/config/file_storage_config.cpp#L249) | 跳过本地目录校验 |
| | [file_storage.cpp](mooncake-store/src/file_storage.cpp#L164) | 启用 DFS 路径 |
| | [real_client.cpp](mooncake-store/src/real_client.cpp#L1641) | 客户端启动接线 |
| | [storage_backend.cpp](mooncake-store/src/storage_backend.cpp#L7220) | 创建适配器 |
| **门控** | [client_service.cpp](mooncake-store/src/client_service.cpp#L3945) | 删除/清理路径识别 kvclient |
| | [master_service.cpp](mooncake-store/src/master_service.cpp#L907) | Master 启用 DFS 并铸 descriptor |
| **适配器** | [kvclient_object_storage_adapter.h](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h) | 类声明（含 SDK 头） |
| | [kvclient_object_storage_adapter.cpp](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) | 实现 |
| **构建** | [src/CMakeLists.txt](mooncake-store/src/CMakeLists.txt#L227) | SDK 检测 + 编译接线 |
| **测试** | [tests/CMakeLists.txt](mooncake-store/tests/CMakeLists.txt#L421) / [distributed_storage_config_test.cpp](mooncake-store/tests/distributed_storage_config_test.cpp#L194) | 宏门控 + 5 个新用例 |

## 1.6 三条契约

### 接口契约

基类 [object_storage_adapter.h](mooncake-store/include/storage/distributed/object_storage_adapter.h) 要求批量接口**每个请求一个结果、顺序一致**。

### SDK 契约

- `Wait(taskId, 0, result)` 的 `0` 表示用 SDK 配置的 `defaultWaitTimeoutMs`。
- `Wait` **消费任务**，超时也 `Remove(taskId)`；任务级错误不可重试。
- 只有 `OK` / `PARTIAL_FAILED` 的 `entryStatus` 可信。
- `CacheKey::FromString` 本身不失败；resolver 行为由 `inference.engine` 决定，必须是 `GENERIC`。

### 部署契约

- `single_tenant=true`（写路径传原始 key，多租户会碰撞）。
- `MOONCAKE_DISTRIBUTED_HEALTH_CHECK=false`（适配器未实现 `CheckHealth()`）。
- 配置文件必须写 `inference.engine=generic` 与 `client.useBatchIoForSingleKey=true`。

---

# 第二部分：代码实现

## 2.1 配置层

### 2.1.1 适配器配置

[kvclient_config.h:15](mooncake-store/include/storage/distributed/kvclient/kvclient_config.h#L15)

```cpp
struct KvClientAdapterConfig {
    std::string config_path;

    static tl::expected<KvClientAdapterConfig, ErrorCode> FromEnvironment() {
        KvClientAdapterConfig cfg;
        cfg.config_path = Environ::ReadOr(
            KvClientEnvironmentVariables::MOONCAKE_KVCLIENT_CONFIG,
            std::string{});
        if (!cfg.Validate())
            return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
        return cfg;
    }

    bool Validate() const { return !config_path.empty(); }
};
```

只有一个字段。该头必须保持 SDK-free：`storage_backend.cpp` 在 SDK 缺失时也要编译。

### 2.1.2 后端类型识别

[distributed_storage_config.h:27](mooncake-store/include/config/distributed_storage_config.h#L27)

`UsesObjectStorage()` 加入 `"kvclient"` 后，kvclient 继承对象存储的既有行为：跳过文件系统分配器、走 object adapter 路径、被 `ValidateForAllocator` 拒绝。

### 2.1.3 单租户强制

[distributed_storage_config.cpp:78](mooncake-store/src/config/distributed_storage_config.cpp#L78) 在 `UsesKvcs()` 分支之后、`fsdir` 检查之前提前返回。

同步写路径传原始用户键；只有 offload/read 的 RPC 路径用 `TenantId::MakeScopedKey`，SDK 的 `IoOptions.kvns` 未被消费。

## 2.2 接线层与门控

- [real_client.cpp:1641](mooncake-store/src/real_client.cpp#L1641)：`enable_kvclient` 与 `enable_kvcs` 平行，并强制 `storage_backend_type = kDistributed`。
- [file_storage.cpp:164](mooncake-store/src/file_storage.cpp#L164)：`enable_dfs` 纳入 `UsesKvClient()`。
- [storage_backend.cpp:7220](mooncake-store/src/storage_backend.cpp#L7220)：kvclient 走工厂；无 SDK 时记日志并返回 `NOT_SUPPORTED`。
- [master_service.cpp:844](mooncake-store/src/master_service.cpp#L844)：`enable_dfs_` 纳入 kvclient；[907](mooncake-store/src/master_service.cpp#L907) 设 `use_kvclient_` 并返回；[5059](mooncake-store/src/master_service.cpp#L5059) 为 kvclient 铸单个 DFS descriptor；[5224](mooncake-store/src/master_service.cpp#L5224) 让 `PutStart` 放行。
- [client_service.cpp:3945](mooncake-store/src/client_service.cpp#L3945)：`BatchRemove` 的 `UsesKvcs() || UsesKvClient()`；[552](mooncake-store/src/client_service.cpp#L552) `AttachHostId` 限定 `dfs_replica_num = 1`；[3887](mooncake-store/src/client_service.cpp#L3887) / [3909](mooncake-store/src/client_service.cpp#L3909) 让 `RemoveByRegex` / `RemoveAll` 返回 `NOT_SUPPORTED`。

## 2.3 `Init()`

[kvclient_object_storage_adapter.cpp:61](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L61)

```cpp
auto client = kv::CreateKvClient();
if (!client) return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

kv::KvClientConfig cfg;
if (!kv::KvClientConfig::LoadFromFile(config_.config_path, cfg).ok() ||
    cfg.keyResolution.engine != kv::InferenceEngine::GENERIC ||
    !cfg.useBatchIoForSingleKey) {
    return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
}
```

- **配置只校验不覆盖**：非 `GENERIC` 会改变键的物理身份；关闭 batch IO 后单键请求不携带逐条结果。
- **局部变量 `client`，成功后才提交成员**：`Init` 不幂等，失败重试必须从新客户端开始。

## 2.4 错误码映射

[kvclient_object_storage_adapter.cpp:96](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L96)，签名 `ToErrorCode(const kv::Status&)`。

| SDK 状态 | 映射 |
| --- | --- |
| `TIMEOUT`、`CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `NOT_FOUND`、`NOT_INITIALIZED`、`CONNECTION_ERROR`、`BUFFER_NOT_REGISTERED`、`RESOURCE_BUSY`、`CQE_RESOURCE_BUSY`、`CQE_WRITE_FAULT`、`ENTRY_DELETE_FAILED`、`ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_KEY_NOT_FOUND`、`ENTRY_DATA_NOT_EXIST`、`CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| `ENTRY_NO_RETRY_ADVISED`、`IO_ERROR`、`INTERNAL_ERROR`、`UNSUPPORTED`、`BUFFER_NOT_SUPPORTED`、`CQE_INTERNAL_ERROR`、`CQE_INVALID_COMMAND_OPCODE`、`CQE_INVALID_FIELD_IN_COMMAND`、`CQE_CHECK_RESULT_BUFFER`、`CQE_KEY_ALREADY_EXISTED`、其余 | `INTERNAL_ERROR` |

关键点：`NOT_FOUND` **不能**映射成 `OBJECT_NOT_FOUND`——它是路由/视图错误，误映射会让读路径驱逐仍然有效的 DFS 副本。

## 2.5 `waitForCompletion()`

[kvclient_object_storage_adapter.cpp:158](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L158)

```cpp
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

completion.entryStatus.assign(entry_count, task_status);
return completion;
```

只有 `OK` / `PARTIAL_FAILED` 携带可信的逐条结果；其余任务级状态填满所有条目且不可重试。条目数不符用 `INTERNAL_ERROR` 填满，避免下游越界。

## 2.6 键的解析

适配器不再自己哈希。`DeleteBatch` 用 `kv::CacheKey::FromString(key)` 交给 SDK：

```cpp
cache_keys.push_back(kv::CacheKey::FromString(key));
```

`FromString` 本身不会失败，解析结果取决于 `inference.engine`——这是 `Init` 强制 `GENERIC` 的原因。

## 2.7 `Delete()` / `DeleteBatch()`

[kvclient_object_storage_adapter.cpp:259](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L259) / [267](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L267)

```cpp
ObjectStorageIoResults KvClientObjectStorageAdapter::DeleteBatch(
    std::span<const std::string> keys) {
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
        results[i] =
            (status.ok() || status.code == kv::StatusCode::CQE_KEY_NOT_EXIST)
                ? tl::expected<void, ErrorCode>{}
                : tl::make_unexpected(ToErrorCode(status));
    }
    return results;
}
```

1. **没有 `indices`**：`cache_keys[i]` 与 `keys[i]` 恒等对应，按位置回填。
2. **空 key 整批拒绝**：调用方违约时返回 `INVALID_PARAMS`，不把空串派生身份交给 SDK。
3. **`CQE_KEY_NOT_EXIST` 视为成功**：删除不存在的键正是调用方想要的状态。
4. **`Delete` 是单键包装**，共享同一套语义。

## 2.8 工厂

[CreateKvClientObjectStorageAdapter：520](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L520) 读取 `KvClientAdapterConfig::FromEnvironment()` 并返回 `unique_ptr<ObjectStorageAdapter>`，与 [kvclient_adapter_factory.h:13](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h#L13) 一致。

## 2.9 SDK 检测

SDK 不发布 `kvclient.pc`；适配器 TU 被 `if(MOONCAKE_KVCLIENT_SDK_FOUND)` 包着，SDK 未检出时构建绿灯但该文件不编译。

- **手工探测** [src/CMakeLists.txt:254](mooncake-store/src/CMakeLists.txt#L254)：`find_path` + 两个 `find_library`。
- **fail-fast** [src/CMakeLists.txt:288](mooncake-store/src/CMakeLists.txt#L288)：`REQUIRED=ON` 或指定 root 却找不到则 `FATAL_ERROR`。
- **宏与链接** [src/CMakeLists.txt:766-769](mooncake-store/src/CMakeLists.txt#L766)：定义在 `mooncake_store_client_objects` 上；适配器不进 `SHARED_SOURCES`，master 保持厂商中立。

## 2.10 测试

| 用例 | 锁定行为 |
| --- | --- |
| [L194](mooncake-store/tests/distributed_storage_config_test.cpp#L194) `ExplicitKvClientAdapterSelectsObjectStorage` | 字符串解析 + 两个谓词互斥 |
| [L208](mooncake-store/tests/distributed_storage_config_test.cpp#L208) `KvClientFactoryReturnsNotSupportedWithoutSdk` | 无 SDK 时返回 `NOT_SUPPORTED`（仅 SDK 缺失的构建编译） |
| [L309](mooncake-store/tests/distributed_storage_config_test.cpp#L309) `KvClientRejectsMultiTenant` | 单租户强制 |
| [L316](mooncake-store/tests/distributed_storage_config_test.cpp#L316) `KvClientSkipsFilesystemRootChecks` | 分支先于 `fsdir` 检查返回 |
| [L328](mooncake-store/tests/distributed_storage_config_test.cpp#L328) `KvClientIsNotAValidAllocatorBackend` | 不能当文件系统分配器后端 |
