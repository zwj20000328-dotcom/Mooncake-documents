# Mooncake + KVClient L3 接入（Kvcs）— PR2 串讲文档

版本：v2.0　日期：2026-12-01

## 基线

| 项 | 值 |
| --- | --- |
| 分支 | `Mooncake_l3_pr2` |
| 改动 | 13 个文件，+659 / −578 |
| 前置 | PR1 控制面；KVClient SDK |
| 行号 | 指向当前工作区 |

---

# 第一部分：功能与结构

## 1.1 定位

PR2 接通 kvclient 数据面：内存注册、`Put`/`PutV`/`PutBatch`、`Get`/`GetBatch`、`Exists`、`Delete`/`DeleteBatch`。

内存必须先注册。数据面只查表，不注册、不注销。

## 1.2 功能范围

| 交付项 | 行为 |
| --- | --- |
| 内存注册 | 一张区域表、一个入口；arena 与用户 buffer 同路径 |
| 写 | 校验 + `FindHandle` + `StoreAsync` 整批提交 |
| 读 | 校验 + `FindHandle` + `LoadAsync` 直写调用方内存 |
| 查询 | `Exists` 用 `QueryAsync`，按 entry code 判定 |
| 删除 | `DeleteAsync`；key 不存在视为成功 |
| GPU staging | `WriteDfsReplicas` 用 arena 连续块承接设备 slice |
| Master 门控（随 PR1 同步） | 启动识别、descriptor 铸造、可用性门、淘汰白名单 |

不在 PR2 范围：`ListKeys`（SDK 无枚举接口）、`CheckHealth` / `GetRange`（不 override）、host 多段非连续写（SDK 每 entry 只描述一段连续区间）、多 slice 读（后端 staging 未注册，`FindHandle` 拒绝）、snapshot / oplog（启动即拒）。

## 1.3 端到端链路

```mermaid
flowchart TD
    M["Master<br/>enable_dfs_ / use_kvclient_"] --> C["Client<br/>WriteDfsReplicas / BatchRead"]
    R["RealClient<br/>arena / register_buffer 注册"] --> C
    C --> B["DistributedStorageBackend<br/>多 slice 读 staging"]
    B --> A["KvClientObjectStorageAdapter<br/>FindHandle → PutBatch / GetBatch / Exists"]
    A --> S["kv::KvClient<br/>RegisterRegions / StoreAsync / LoadAsync / Wait"]
```

## 1.4 类图

```mermaid
classDiagram
    direction TB

    class ObjectStorageAdapter {
        <<abstract>>
        +PutBatch(requests)
        +GetBatch(requests)
        +Exists(key)
        +DeleteBatch(keys)
        +Init()
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        +GetName()
    }

    class KvClientObjectStorageAdapter {
        -KvClientAdapterConfig config_
        -unique_ptr kv_client_
        -bool initialized_
        -mutex regions_mutex_
        -vector~Region~ regions_
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        -waitForCompletion(task_id, entry_count)
        -FindHandle(ptr, size)
        -ToErrorCode(status)
        -ToWriteErrorCode(status)
    }

    class Region {
        +uintptr_t base
        +size_t size
        +MRHandle handle
        +bool permanent
    }

    class Completion {
        +vector~Status~ entryStatus
    }

    class RealClient {
        -register_buffer_internal(buffer, size)
        -unregister_buffer_internal(buffer)
    }

    class Client {
        +WriteDfsReplicas(keys, slice_lists, descriptors)
        +RegisterDfsMemory(ptr, size, permanent)
        +UnregisterDfsMemory(ptr)
        +SetDfsStagingAllocator(allocator)
    }

    class DistributedStorageBackend {
        +RegisterObjectMemory(ptr, size, permanent)
        +UnregisterObjectMemory(ptr)
    }

    class KvClientSDK {
        <<SDK>>
        +RegisterRegions(regions, out)
        +UnregisterRegions(handles)
        +StoreAsync(entries, task_id)
        +LoadAsync(entries, task_id)
        +QueryAsync(keys, task_id)
        +DeleteAsync(keys, task_id)
        +Wait(task_id, timeout, result)
    }

    RealClient --> Client
    Client --> DistributedStorageBackend : dfs_storage_backend_
    DistributedStorageBackend o-- ObjectStorageAdapter
    ObjectStorageAdapter <|-- KvClientObjectStorageAdapter
    KvClientObjectStorageAdapter *-- Region
    KvClientObjectStorageAdapter *-- Completion
    KvClientObjectStorageAdapter --> KvClientSDK : 独占持有
```

1. 基类新增 `RegisterMemory` / `UnregisterMemory`，默认 `NOT_SUPPORTED`；其余后端不变。
2. 区域表与锁只在适配器内部；SDK 类型只在适配器头出现，工厂头保持 SDK-free。
3. `Client` 持有 `dfs_storage_backend_`；`MasterService` 只做门控与元数据。

## 1.5 内存注册

| 项 | 内容 |
| --- | --- |
| 容器 | `std::vector<Region> regions_` |
| 锁 | `std::mutex regions_mutex_` |
| `Region` | `{ uintptr_t base; size_t size; kv::MRHandle handle; bool permanent; }` |

入口 `RegisterMemory`（[adapter.cpp:214-238](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L214-L238)）：

| 步骤 | 行为 |
| --- | --- |
| 入参 | `!kv_client_` / `ptr == nullptr` / `size == 0` → `INVALID_PARAMS` |
| 设备指针 | 命中 accelerator registry → `NOT_SUPPORTED` |
| SDK | `RegisterRegions` 一次，单条 `{HOST, ptr, size}` |
| 成功 | `status.ok() && registered.size() == 1 && handle != kInvalidMRHandle`，否则 `DFS_SERVICE_UNAVAILABLE` |
| 落表 | 成功后追加 `{addr, size, handle, permanent}` |

空 SDK 视图返回 OK 但零注册，数量与 handle 必须同时校验。

| 调用方 | 位置 | permanent | 失败处理 |
| --- | --- | --- | --- |
| arena | `RealClient::setup_internal`，`file_storage_->Init()` 成功后 | `true` | 致命：ERROR + 返回错误，启动失败 |
| 用户 buffer | `RealClient::register_buffer_internal`，TE 注册成功后 | `false` | 仅 `VLOG(1)`；TE 注册仍成功，该 buffer 的写后续被拒 |

arena 受 `enable_kvclient && client_buffer_allocator_` 门控，范围 `getBase()` / `size()`。

注销返回 `tl::expected<void, ErrorCode>`，链路 adapter → backend → `Client` → `RealClient`。**先调 SDK，成功后才删表。**

| 情况 | 结果 |
| --- | --- |
| 未找到非 permanent 区域（含 permanent 命中） | 成功，不调用 SDK |
| SDK 失败 | `DFS_SERVICE_UNAVAILABLE`；区域保留，可重试；调用方不得释放或重映射 |
| SDK 成功 | 按 handle 删除区域 |
| `RealClient` 收到 `NOT_SUPPORTED` | 忽略；其余错误上报 |

析构：一次批量 `UnregisterRegions(全部 handle)`，失败仅 WARNING，随后 `Shutdown()`。

```mermaid
sequenceDiagram
    autonumber
    participant RC as RealClient
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    RC->>AD: RegisterDfsMemory → RegisterObjectMemory → RegisterMemory(ptr, size, permanent)
    alt 未初始化 / ptr 空 / size 为 0
        AD-->>RC: INVALID_PARAMS
    else 设备指针
        AD-->>RC: NOT_SUPPORTED
    else 合法
        AD->>SDK: RegisterRegions([{HOST, ptr, size}])
        alt 失败 / 数量≠1 / handle 非法
            AD-->>RC: DFS_SERVICE_UNAVAILABLE
        else 成功
            AD->>AD: regions_.push_back({base, size, handle, permanent})
            AD-->>RC: 成功
        end
    end
```

## 1.6 写路径

```mermaid
sequenceDiagram
    autonumber
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    BE->>AD: PutBatch(requests)
    loop 每个请求
        AD->>AD: 守卫：空 key / iov 空 / iovcnt≤0 / 同批重复 key
        AD->>AD: 逐段：非空、非零、不回绕、物理连续
        AD->>AD: FindHandle(iov[0].iov_base, total)
        alt 失败
            AD->>AD: results[i] = INVALID_PARAMS
        else 命中
            AD->>AD: KVBuffer{key, region{HOST, addr, total}, handle}
        end
    end
    alt 有可提交项
        AD->>SDK: StoreAsync(entries, task_id)
        alt 提交失败
            AD->>AD: 参与项 = ToWriteErrorCode(submit)
        else 已受理
            AD->>SDK: Wait(task_id, 0, result)
            AD->>AD: 逐项 ok ? 成功 : ToWriteErrorCode(status)
        end
    end
    AD-->>BE: 逐项 expected
```

## 1.7 读路径

```mermaid
sequenceDiagram
    autonumber
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    BE->>BE: 多 slice 读先 staging 成连续 buffer
    BE->>AD: GetBatch(requests)
    loop 每个请求
        AD->>AD: 守卫：空 key / 空 buffer / size 为 0
        AD->>AD: FindHandle(buffer, size)
        alt 失败
            AD->>AD: results[i] = INVALID_PARAMS
        else 命中
            AD->>AD: KVBuffer{key, region{HOST, buffer, size}, handle}
        end
    end
    alt 有可提交项
        AD->>SDK: LoadAsync(entries, task_id)
        alt 提交失败
            AD->>AD: 参与项 = ToErrorCode(submit)
        else 已受理
            AD->>SDK: Wait(task_id, 0, result)
            AD->>AD: 逐项 ok ? 请求长度 : ToErrorCode(status)
        end
    end
    AD-->>BE: 逐项 expected，成功值为请求长度
    BE->>BE: 多 slice 从 staging 散回各 slice
```

多 slice 读的 staging 是未注册普通内存，`FindHandle` 拒绝；当前仅单 slice 读可用。

## 1.8 `Exists`

| 判定 | 结果 |
| --- | --- |
| 未初始化 | `DFS_SERVICE_UNAVAILABLE` |
| 空 key | `INVALID_PARAMS` |
| `ENTRY_KEY_EXIST` | `true` |
| `ENTRY_KEY_NOT_EXIST` | `false` |
| 其他 entry 码 | `ToErrorCode(entry)` |

miss 时 task 级为 `PARTIAL_FAILED`，仍带可信 entry 结果；命中与未命中的 entry 都是 Error status，只能按 code 分支。

## 1.9 GPU 写 staging

```mermaid
flowchart TD
    A["WriteDfsReplicas 预扫<br/>total_bytes / has_device_slice"] --> B{"has_device_slice &&<br/>dfs_staging_allocator_ &&<br/>UsesKvClient() &&<br/>total_bytes > 0"}
    B -->|是| D["allocate(total_bytes)<br/>单块连续 arena"]
    D -->|成功| E["逐 slice CopyToHost 到递增偏移<br/>host memcpy / device D2H"]
    E -->|成功| F["host_slices 指向 arena"]
    E -->|失败| G["TRANSFER_FAIL"]
    D -->|失败| H["NO_AVAILABLE_HANDLE"]
    B -->|否| C{"has_device_slice &&<br/>UsesKvClient()?"}
    C -->|是| H
    C -->|否| P["原路径<br/>host 直接透传；设备切片走 pinned-pool"]
    F --> W["BatchWrite"]
    P --> W
```

`arena_handles` 声明在函数作用域，块存活到 `BatchWrite` 返回。`RealClient` 在 TE 注册后 `SetDfsStagingAllocator(client_buffer_allocator_)`，teardown 时先置 `nullptr`。

---

# 第二部分：代码实现

## 2.1 改动清单

| 文件 | 改动 |
| --- | --- |
| [object_storage_adapter.h](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h#L115-L125) | 新增 `RegisterMemory` / `UnregisterMemory` |
| [kvclient_object_storage_adapter.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L52-L74) | `Region` 表、`FindHandle`、两套错误映射 |
| [kvclient_object_storage_adapter.cpp](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) | 数据面重写 |
| [distributed_storage_backend.h](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L88-L98) | `RegisterObjectMemory` / `UnregisterObjectMemory` 转发 |
| [client_service.cpp](../Mooncake/mooncake-store/src/client_service.cpp#L3135-L3333) | `WriteDfsReplicas` arena staging；注册转发 |
| [real_client.cpp](../Mooncake/mooncake-store/src/real_client.cpp#L1660-L1669) | arena 致命注册；buffer 顺带注册（`:4892-4897`）；teardown 清空 allocator（`:2023`） |
| [master_service.cpp](../Mooncake/mooncake-store/src/master_service.cpp#L853-L928) | 门控沿用 PR1 同步；PR2 仅删注释 |
| [tests/CMakeLists.txt](../Mooncake/mooncake-store/tests/CMakeLists.txt#L504-L509) | 测试目标 |
| [kvclient_object_storage_adapter_test.cpp](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp) | 20 个用例 |

## 2.2 适配器契约

[kvclient_object_storage_adapter.cpp:61-94](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L61-L94) 的 `Init` 要求 `GENERIC` key resolution 与 `useBatchIoForSingleKey`。单条 `LoadAsync` / `StoreAsync` 也走 `BATCH_LOAD` / `BATCH_STORE`；非批量路径没有 per-entry result。

错误映射（[L96-172](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L96-L172)）：

| 状态码 | 结果 |
| --- | --- |
| `TIMEOUT`、`CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `CANCELED` | `TASK_CANCELED` |
| `NOT_FOUND`、`NOT_INITIALIZED`、`CONNECTION_ERROR`、`BUFFER_NOT_REGISTERED`、`RESOURCE_BUSY`、`CQE_RESOURCE_BUSY`、`CQE_WRITE_FAULT`、`ENTRY_DELETE_FAILED`、`ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_KEY_NOT_FOUND`、`ENTRY_DATA_NOT_EXIST`、`CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| `ENTRY_NO_RETRY_ADVISED`、`IO_ERROR`、`INTERNAL_ERROR`、`UNSUPPORTED`、`BUFFER_NOT_SUPPORTED`、`CQE_*`、默认 | `INTERNAL_ERROR` |

写方向单独覆盖：

```cpp
case StatusCode::CQE_WRITE_FAULT:
case StatusCode::ENTRY_KEY_NOT_FOUND:
case StatusCode::ENTRY_DATA_NOT_EXIST:
    return ErrorCode::FILE_WRITE_FAIL;
default:
    return ToErrorCode(status);
```

`PutBatch` 的提交失败与逐项终态用 `ToWriteErrorCode`；`GetBatch`、`DeleteBatch`、`Exists` 用 `ToErrorCode`。

## 2.3 `FindHandle`

[kvclient_object_storage_adapter.cpp:201-212](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L201-L212)

```cpp
const auto offset = addr - region.base;
if (offset <= region.size && size <= region.size - offset) return region.handle;
```

纯查表，未命中即 `INVALID_PARAMS`。无回退注册。

## 2.4 批量实现

[kvclient_object_storage_adapter.cpp:326-416](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L326-L416)

`PutBatch` 逐请求拒绝：空 key、空 iov、`iovcnt ≤ 0`、同批重复 key、空段、零长段、`size_t` 回绕、`iov[j].iov_base != base + running_total`、`FindHandle` 未命中。全部填 `INVALID_PARAMS`。

通过后构造条目，整批一次 `StoreAsync`：

```cpp
entry.key = kv::CacheKey::FromString(logical_key);
entry.buffer.region = {kv::MemoryType::HOST, addr, total, -1, -1};
entry.buffer.handle = *handle;
entry.offset = 0;
entry.mrKey = std::nullopt;
```

`indices[j]` 把 `entryStatus[j]` 映回 `requests[indices[j]]`：被拒请求不进 `entries`。

[kvclient_object_storage_adapter.cpp:425-486](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L425-L486) 的 `GetBatch` 同构：空 key / 空 buffer / size 为 0 拒绝；一次 `LoadAsync`；成功返回请求长度，SDK 不暴露实际传输量。

[kvclient_object_storage_adapter.cpp:280-311](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L280-L311) 的 `DeleteBatch`：任一空 key 拒绝整批，因此提交集等于请求集，无需 `indices`；`status.ok()` 或 `CQE_KEY_NOT_EXIST` 都算成功。

## 2.5 注册转发与 GPU arena

[client_service.cpp:4622-4633](../Mooncake/mooncake-store/src/client_service.cpp#L4622-L4633)：`Client::RegisterDfsMemory` / `UnregisterDfsMemory` 直接转发给 backend，再转发给 adapter。

[client_service.cpp:3202-3237](../Mooncake/mooncake-store/src/client_service.cpp#L3202-L3237)：kvclient 设备写只接受 arena 连续块；分配失败直接 `NO_AVAILABLE_HANDLE`，无 pinned-pool 回退。其余情况（含 kvclient host-only）走原路径。

[real_client.cpp:4892-4897](../Mooncake/mooncake-store/src/real_client.cpp#L4892-L4897)：`register_buffer_internal` 在 TE 注册后顺带 `RegisterDfsMemory(buffer, registration_size)`，失败只 `VLOG(1)`。

[real_client.cpp:4919-4925](../Mooncake/mooncake-store/src/real_client.cpp#L4919-L4925)：注销先走 `UnregisterDfsMemory`；非 `NOT_SUPPORTED` 的失败上报，并提示不得释放或重映射。

## 2.6 Master 门控

| 位置 | 改动 |
| --- | --- |
| [L853-854](../Mooncake/mooncake-store/src/master_service.cpp#L853-L854) | `enable_dfs_` 加入 `UsesKvClient()` |
| [L916-928](../Mooncake/mooncake-store/src/master_service.cpp#L916-L928) | kvclient 分支：oplog 时抛 `invalid_argument`，否则置 `use_kvclient_` |
| [L5078-5082](../Mooncake/mooncake-store/src/master_service.cpp#L5078-L5082) | descriptor 铸造加入 `use_kvclient_`；`shard_idx = -1` |
| [L5236-5244](../Mooncake/mooncake-store/src/master_service.cpp#L5236-L5244) | DFS 可用性门加入 `!use_kvclient_` |
| [L6437-6441](../Mooncake/mooncake-store/src/master_service.cpp#L6437-L6441)、[L6455-L6458](../Mooncake/mooncake-store/src/master_service.cpp#L6455-L6458) | 淘汰准入与匹配谓词成对加入 `use_kvclient_` |

恢复路径保持 KVCS-only：kvclient + oplog 启动即拒。

## 2.7 测试

```cmake
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  add_store_test(kvclient_object_storage_adapter_test
                 kvclient_object_storage_adapter_test.cpp)
  target_link_libraries(kvclient_object_storage_adapter_test
                        PRIVATE Mooncake::kvclient)
endif()
```

`mooncake_store` 以 `PRIVATE` 链接 `Mooncake::kvclient`，include 目录不传递，测试需再链一次。`FakeKvClient` 记录调用并注入提交、task、entry 级失败。

| 主题 | 用例 |
| --- | --- |
| 注册 | `InitRegistersArenaOnce`、`ExternalRegionRegisteredOnceReusedAcrossBatches`、`ArenaRegistrationFailureRejectsWrites`、`ExternalRegistrationFailureRejectsWrites` |
| 查找 | `UnregisteredBufferIsRejected`、`StraddlingRangeIsRejected`、`MixedBatchSubmitsOnlyRegisteredEntries`、`WithoutArenaEveryWriteIsRejected` |
| 注销 | `ArenaCannotBeUnregisteredByCaller`、`UnregisteredRegionRejectsLaterWrites`、`FailedUnregisterKeepsRegionAndIsRetryable`、`DestructorUnregistersArena` |
| 写守卫 | `RejectsEmptyKeyZeroLengthAndDuplicate`、`RejectsNonContiguousSegments`、`AcceptsContiguousSegments` |
| 读 | `ReadSucceeds`、`ReadMissIsObjectNotFound`、`WaitTimeoutKeepsArenaRegistered` |
| 查询 | `ExistsReturnsEntryCode` |
| 边界 | `UninitializedBatchFailsSafely` |

未覆盖：`WriteDfsReplicas` staging / 耗尽分支、`Client` 转发方法。
