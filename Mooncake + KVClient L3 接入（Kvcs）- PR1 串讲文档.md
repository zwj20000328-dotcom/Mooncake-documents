# Mooncake + KVClient L3 接入（Kvcs）— PR1 串讲文档

版本：v2.0　日期：2026-11-25

---

## 基线

| 项 | 值 |
| --- | --- |
| 分支 | `Mooncake_l3_pr1`（HEAD `6e705711`，已合 upstream） |
| 本机 SDK | `tmp_pr1641/ucm-pr`，分支 `feat/kvclient-typed-keys-namespaces`，tip `0149f2b` |
| 适配器规模 | [kvclient_object_storage_adapter.cpp](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) 255 行，控制面已完整、数据面仍为桩 |

链接指向当前工作区。

---

# 第一部分：功能、结构与类图

## 1.1 定位

PR1 让 `fs_adapter_type=kvclient` 在运行时**能被选中并初始化**，并打通**删除链路**；读写数据面仍在 PR2。

## 1.2 PR 边界

| 已交付 | 留给后续 |
| --- | --- |
| 配置解析与校验（含单租户强制） | `PutBatch` / `GetBatch` / `Exists` 数据面 → PR2 |
| SDK 检测：无 `.pc` 文件时手工探测 + fail-fast | buffer 注册与 512B 对齐契约 → PR2 |
| 后端工厂接线、客户端与 Master 门槛 | miss 自愈、value-first 删除 → PR3 |
| 适配器控制面：`Init` / `Delete` / `DeleteBatch` / 错误码映射 | 可观测性（metric、结构化日志）→ 未排期 |

`Put`/`PutV`/`PutBatch`/`Get`/`GetBatch`/`Exists`/`ListKeys` 返回 `NOT_SUPPORTED`，是刻意的分层结果。

## 1.3 端到端链路

```mermaid
flowchart TD
    A["MOONCAKE_DISTRIBUTED_FS_ADAPTER_TYPE=kvclient"] --> B["DistributedStorageConfig::FromEnvironment"]
    B --> C{"Validate()<br/>single_tenant 必须为 true"}
    C -->|不满足| C1["配置校验失败"]
    C -->|满足| D["RealClient::setup_internal<br/>强制 kDistributed"]
    D --> E["FileStorage 构造<br/>enable_dfs = true"]
    E --> F["CreateStorageBackend"]
    F --> G{"UsesKvClient()?"}
    G -->|是, 有 SDK| H["CreateKvClientObjectStorageAdapter()"]
    G -->|是, 无 SDK| G1["return NOT_SUPPORTED"]
    H --> I["KvClientAdapterConfig::FromEnvironment"]
    I --> J["KvClientObjectStorageAdapter"]
    J --> K["DistributedStorageBackend 包装"]
    K --> L["Init(): LoadFromFile → 校验 → client->Init"]
    M["Master: enable_dfs_ | use_kvclient_"] --> N["PutStart 接受 dfs_replica_num"]
    O["Client: UsesKvcs() || UsesKvClient()"] --> P["BatchRemove → BatchDeleteObjects"]
```

除构造函数式接线外，还有两条**运行期门槛**必须同时成立：

- **Master 侧**：`enable_dfs_` 与 `use_kvclient_` 决定 `PutStart` 是否接受 `dfs_replica_num > 0`（[master_service.cpp:852](mooncake-store/src/master_service.cpp#L852)、[916](mooncake-store/src/master_service.cpp#L916)、[5240](mooncake-store/src/master_service.cpp#L5240)）。
- **Client 侧**：删除路径的门槛决定适配器的 `DeleteBatch` 能否被调用（[client_service.cpp:3967](mooncake-store/src/client_service.cpp#L3967)）。

## 1.4 类图

```mermaid
classDiagram
    direction TB

    class ObjectStorageAdapter {
        <<abstract>>
        +Put(key, data)*
        +PutV(key, iov, iovcnt)*
        +PutBatch(requests)
        +Get(key, buf, len)*
        +GetBatch(requests)
        +Exists(key)*
        +Delete(key)*
        +DeleteBatch(keys)
        +ListKeys()*
        +Init()*
        +GetName()
    }

    class KvClientObjectStorageAdapter {
        -KvClientAdapterConfig config_
        -unique_ptr kv_client_
        -bool initialized_
        +Init()
        +Delete(key)
        +DeleteBatch(keys)
        +GetName()
        -waitForCompletion(taskId, n)
        -ToErrorCode(status, op)
    }
    note for KvClientObjectStorageAdapter "Put/PutV/PutBatch/Get/GetBatch/Exists/ListKeys 仍返回 NOT_SUPPORTED"

    class OpKind {
        <<enum>>
        kDelete
        kStore
        kLoad
        kExist
    }

    class Completion {
        +StatusList entryStatus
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
        +DeleteAsync(keys, taskId)
        +Wait(taskId, timeoutMs, result)
    }

    ObjectStorageAdapter <|-- KvClientObjectStorageAdapter
    KvClientObjectStorageAdapter --> KvClientAdapterConfig
    KvClientObjectStorageAdapter --> KvClientSDK
    KvClientObjectStorageAdapter *-- Completion
    KvClientObjectStorageAdapter *-- OpKind
```

三处结构要点：

1. **一个实现类，两套头文件**。适配器头含 SDK 头，只有 SDK-enabled 的 TU 能 include；对外只暴露 SDK-free 的 [kvclient_adapter_factory.h](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h)。
2. **键的解析交给 SDK**。适配器不再自己算哈希，用 `kv::CacheKey::FromString(logical_key)`，由 SDK 的 resolver 产出 8 字节身份。
3. **错误码映射按操作分类**。同一个 SDK 状态码在删除、写入、读取下含义不同，`ToErrorCode(status, op)` 用 `OpKind` 区分。

## 1.5 文件分层

| 层 | 文件 | 职责 |
| --- | --- | --- |
| **配置** | [environment_variables.h](mooncake-common/include/environment_variables.h#L177) | 声明 `MOONCAKE_KVCLIENT_CONFIG` |
| | [kvclient_config.h](mooncake-store/include/storage/distributed/kvclient/kvclient_config.h#L15) | SDK-free 配置单元 |
| | [distributed_storage_config.h](mooncake-store/include/config/distributed_storage_config.h#L27) | 识别 `kvclient` 后端类型 |
| | [distributed_storage_config.cpp](mooncake-store/src/config/distributed_storage_config.cpp#L78) | 单租户强制、跳过文件系统校验 |
| **接线** | [distributed_storage_backend.h](mooncake-store/include/storage/distributed/distributed_storage_backend.h#L78) | 后端级 `UsesKvClient()` 谓词 |
| | [file_storage_config.cpp](mooncake-store/src/config/file_storage_config.cpp#L238) | 跳过本地目录校验 |
| | [file_storage.cpp](mooncake-store/src/file_storage.cpp#L162) | 启用 DFS 路径 |
| | [real_client.cpp](mooncake-store/src/real_client.cpp#L1618) | 客户端启动接线 |
| | [storage_backend.cpp](mooncake-store/src/storage_backend.cpp#L6522) | 创建适配器 |
| **门控** | [client_service.cpp](mooncake-store/src/client_service.cpp#L3967) | 删除/清理路径识别 kvclient |
| | [master_service.cpp](mooncake-store/src/master_service.cpp#L916) | Master 启用 DFS 并铸 descriptor |
| **适配器** | [kvclient_object_storage_adapter.h](mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h) | 类声明（含 SDK 头） |
| | [kvclient_object_storage_adapter.cpp](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) | 实现 |
| **构建** | [src/CMakeLists.txt](mooncake-store/src/CMakeLists.txt#L223) | SDK 检测 + 编译接线 |
| **测试** | [tests/CMakeLists.txt](mooncake-store/tests/CMakeLists.txt#L402) / [distributed_storage_config_test.cpp](mooncake-store/tests/distributed_storage_config_test.cpp#L194) | 宏门控 + 5 个新用例 |

## 1.6 三条契约

#### 接口契约

基类 [object_storage_adapter.h](mooncake-store/include/storage/distributed/object_storage_adapter.h) 要求批量接口**每个请求一个结果、顺序一致**；数量不符会被上层判整批 `INTERNAL_ERROR`。

#### SDK 契约

- `Wait(taskId, 0, result)` 的 `0` 表示用 SDK 配置的 `defaultWaitTimeoutMs`，超时策略归 SDK。
- `Wait` **消费任务**——即使超时也 `Remove(taskId)`，所以任何任务级错误都不可重试。
- 只有 `OK` / `PARTIAL_FAILED` 的 `entryStatus` 可信；其余任务级状态没有任何逐条结果。
- `CacheKey::FromString` 本身不失败，但 resolver 的行为由 `inference.engine` 决定，必须是 `GENERIC`。

#### 部署契约

- 必须 `single_tenant=true`（写路径传原始 key，多租户会碰撞）。
- `MOONCAKE_DISTRIBUTED_HEALTH_CHECK` 必须为 false（适配器未实现 `CheckHealth()`，误开启会让后端 `Init` 失败）。
- 配置文件必须写 `inference.engine=generic` 且 `client.useBatchIoForSingleKey=true`，否则适配器 `Init` 直接拒绝。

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

只有一个字段。这个头必须保持 SDK-free：`storage_backend.cpp` 在 SDK 缺失时也要编译，而它经工厂头间接依赖本文件。

### 2.1.2 后端类型识别

[distributed_storage_config.h:27](mooncake-store/include/config/distributed_storage_config.h#L27)

`UsesObjectStorage()` 里加入 `"kvclient"` 后，kvclient 自动继承对象存储的全部既有行为：跳过文件系统分配器、走 object adapter 路径、被 `ValidateForAllocator` 拒绝。

### 2.1.3 单租户强制

[distributed_storage_config.cpp:78](mooncake-store/src/config/distributed_storage_config.cpp#L78) 在 `UsesKvcs()` 分支之后、`fsdir` 检查之前提前返回。

单租户是硬约束：同步写路径 `Client::Put/BatchPut` → `WriteDfsReplicas` → `DfsWriteRequest` → `ObjectPutRequest` 传的是原始用户键，只有 offload/read 的 RPC 路径用 `TenantId::MakeScopedKey`；SDK 的 `IoOptions.kvns` 未被消费。

## 2.2 接线层与门控

- [real_client.cpp:1618](mooncake-store/src/real_client.cpp#L1618)：`enable_kvclient` 与 `enable_kvcs` 平行，并强制 `storage_backend_type = kDistributed`。
- [file_storage.cpp:162](mooncake-store/src/file_storage.cpp#L162)：`enable_dfs` 加 `UsesKvClient()`，否则 `dfs_storage_backend_` 为 null。
- [storage_backend.cpp:6522](mooncake-store/src/storage_backend.cpp#L6522)：kvclient 走工厂；无 SDK 时记日志并返回 `NOT_SUPPORTED`。
- [master_service.cpp:852](mooncake-store/src/master_service.cpp#L852)：`enable_dfs_` 纳入 kvclient；[916](mooncake-store/src/master_service.cpp#L916) 新增 kvclient 分支设 `use_kvclient_` 并返回（不建文件系统分配器）；[5082](mooncake-store/src/master_service.cpp#L5082) 允许为 kvclient 铸单个 DFS descriptor；[5240](mooncake-store/src/master_service.cpp#L5240) 让 `PutStart` 对 kvclient 放行。
- [client_service.cpp:3967](mooncake-store/src/client_service.cpp#L3967)：`BatchRemove` 的 `UsesKvcs() || UsesKvClient()`，这是删除能到达适配器的关键；[602](mooncake-store/src/client_service.cpp#L602) `AttachHostId` 同样限定 `dfs_replica_num = 1`；[3907](mooncake-store/src/client_service.cpp#L3907)/[3929](mooncake-store/src/client_service.cpp#L3929) 让 `RemoveByRegex`/`RemoveAll` 对 kvclient 返回 `NOT_SUPPORTED`。

## 2.3 `Init()`

[kvclient_object_storage_adapter.cpp:39](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L39)

```cpp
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
```

- **配置全部来自文件，适配器只校验不覆盖**。两项是硬要求：非 `GENERIC` 的 resolver 会剥离 `group:`/`pp_rank:` 等字段，改变键的物理身份；关掉 batch IO 后单键请求不再携带逐条结果，读 miss 会退化成通用失败。
- **局部变量 `client`，成功后才提交给成员**。SDK 的 `Init` 不幂等，失败时成员被污染会让重试撞上半初始化客户端而假成功。

## 2.4 错误码映射

[l:74](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L74)，签名 `ToErrorCode(const kv::Status&, OpKind)`。

| SDK 状态 | 映射 | 说明 |
| --- | --- | --- |
| `OK` | `OK` | |
| `TIMEOUT`、`CQE_IO_TIMEOUT` | `RPC_TIMEOUT` | |
| `CANCELED` | `TASK_CANCELED` | 有独立错误码，不必并入内部错误 |
| `NOT_FOUND`、`NOT_INITIALIZED`、`CONNECTION_ERROR`、`BUFFER_NOT_REGISTERED`、`CQE_WRITE_FAULT`、`CQE_UNRECOVERED_READ_ERROR` | `DFS_SERVICE_UNAVAILABLE` | 路由/视图/设备侧故障，可重试 |
| `ENTRY_DELETE_FAILED` | 删除→`DFS_SERVICE_UNAVAILABLE`，其他→`INTERNAL_ERROR` | 只在删除路径有意义 |
| `ENTRY_RETRY_ADVISED` | 写入/读取→`DFS_SERVICE_UNAVAILABLE`，其他→`INTERNAL_ERROR` | |
| `ENTRY_NO_RETRY_ADVISED` | `INTERNAL_ERROR` | 显式不可重试 |
| `ENTRY_KEY_NOT_FOUND`、`ENTRY_DATA_NOT_EXIST` | 读→`OBJECT_NOT_FOUND`，写→`FILE_WRITE_FAIL`，其他→`INTERNAL_ERROR` | LOAD 与 BATCH_STORE 共用一个解码器 |
| `CQE_KEY_NOT_EXIST` | 读→`OBJECT_NOT_FOUND`，其他→`INTERNAL_ERROR` | |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` | |
| `RESOURCE_BUSY`、`CQE_RESOURCE_BUSY`、`CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` | 容量类，可退避 |
| 其余 | `INTERNAL_ERROR` | 协议异常或本操作不可能产生 |

关键点：`NOT_FOUND` **不能**映射成 `OBJECT_NOT_FOUND`——它是路由/视图错误，误映射会让读路径驱逐仍然有效的 DFS 副本。

## 2.5 `waitForCompletion()`

[l:141](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L141)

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

// Wait consumes the task even on timeout, so no task-level error is
// retryable here; report it for every entry.
completion.entryStatus.assign(entry_count, task_status);
return completion;
```

只有两种任务状态携带可信的逐条结果；其余（含 `TASK_NOT_FOUND`、`TIMEOUT`、`IN_PROGRESS`、`CANCELED`）一律用任务级状态填满所有条目。因为 `Wait` 会消费任务，任何任务级错误都不具备重试语义，调用方不需要保留句柄。

条目数不符用 `INTERNAL_ERROR` 填满，保证下游按位置取值不越界。

## 2.6 键的解析

适配器不再自己哈希。`DeleteBatch` 用 `kv::CacheKey::FromString(key)` 交给 SDK：

```cpp
cache_keys.push_back(kv::CacheKey::FromString(key));
```

SDK 的 `KeyResolver::Resolve` 对字符串键走 `ParseEngineKey` 再 `XXH64`。`FromString` 本身不会失败，但解析结果取决于 `inference.engine`——这正是 `Init` 强制 `GENERIC` 的原因：其他引擎会剥离命名空间字段，把不同的逻辑键映射到同一个物理键。

## 2.7 `Delete()` / `DeleteBatch()`

[l:168](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L168) / [l:176](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L176)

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
}
```

四个设计点：

1. **没有 `indices`**。`FromString` 不失败，`cache_keys[i]` 与 `keys[i]` 恒等对应，结果按位置回填即可。
2. **空 key 整批拒绝**。master 的 `BatchRemove` 与 `PrepareWriteStart` 都拒绝空 key，空 key 到达这里说明调用方违约；整批返回 `INVALID_PARAMS`，而不是让 SDK 去删「空串派生出的身份」。
3. **`CQE_KEY_NOT_EXIST` 视为成功**。删除一个本就不存在的键，正是调用方想要的状态；不把它报成错误。
4. **`Delete` 只是单键包装**，与批量共享同一套语义。

## 2.8 数据面桩与工厂

`Put`/`PutV`/`PutBatch`/`Get`/`GetBatch`/`Exists`/`ListKeys` 全部返回 `NOT_SUPPORTED`（[l:210-245](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L210)）。批量桩用 `Errors<T>` 填满正确数量的错误，满足基类「每请求一结果」的契约。

工厂 [l:247](mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L247) 返回 `unique_ptr<ObjectStorageAdapter>`，与 [kvclient_adapter_factory.h:13](mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h#L13) 一致。

## 2.9 SDK 检测

SDK 不发布 `kvclient.pc`，纯 `pkg_check_modules` 必然失败；而适配器 TU 被 `if(MOONCAKE_KVCLIENT_SDK_FOUND)` 包着，SDK 没找到时构建照样绿灯但该文件从不编译。

- **手工探测** [src/CMakeLists.txt:255](mooncake-store/src/CMakeLists.txt#L255)：`find_path` + 两个 `find_library`。
- **fail-fast** [src/CMakeLists.txt:289](mooncake-store/src/CMakeLists.txt#L289)：`REQUIRED=ON` 或指定了 root 却找不到则 `FATAL_ERROR`。
- **宏与链接** [src/CMakeLists.txt:760](mooncake-store/src/CMakeLists.txt#L760)：定义在 `mooncake_store_client_objects` 上——`storage_backend.cpp` 与适配器 TU 同在该 target；适配器不进 `SHARED_SOURCES`，master 保持厂商中立。

## 2.10 测试

| 用例 | 锁定行为 |
| --- | --- |
| [L194](mooncake-store/tests/distributed_storage_config_test.cpp#L194) `ExplicitKvClientAdapterSelectsObjectStorage` | 字符串解析 + 两个谓词互斥 |
| [L207](mooncake-store/tests/distributed_storage_config_test.cpp#L207) `KvClientFactoryReturnsNotSupportedWithoutSdk` | 无 SDK 时返回 `NOT_SUPPORTED`（只在 SDK 缺失的构建里编译） |
| [L309](mooncake-store/tests/distributed_storage_config_test.cpp#L309) `KvClientRejectsMultiTenant` | 单租户强制 |
| [L316](mooncake-store/tests/distributed_storage_config_test.cpp#L316) `KvClientSkipsFilesystemRootChecks` | 分支先于 `fsdir` 检查返回 |
| [L328](mooncake-store/tests/distributed_storage_config_test.cpp#L328) `KvClientIsNotAValidAllocatorBackend` | 不能当文件系统分配器后端 |
