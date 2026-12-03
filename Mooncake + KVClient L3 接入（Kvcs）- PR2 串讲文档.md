# Mooncake + KVClient L3 接入（Kvcs）— PR2 串讲文档

版本：v2.1　日期：2026-12-03

## 基线

| 项 | 值 |
| --- | --- |
| 分支 | `pr2-on-feat` @ `3a64f2f7` |
| 改动 | 13 个文件，+779 / −95 |
| 前置 | PR1 控制面；KVClient SDK |
| 行号 | 指向当前工作区 |

---

# 第一部分：功能与结构

## 1.1 定位

PR2 接通 kvclient 数据面：内存注册、`Put`/`PutV`/`PutBatch`、`Get`/`GetBatch`、`Exists`、`Delete`/`DeleteBatch`。内存必须先注册，数据面只查表。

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
    M["Master<br/>enable_dfs_ / use_kvclient_"] --> C["Client<br/>WriteDfsReplicas / 读路径"]
    R["RealClient<br/>arena / register_buffer 注册"] --> C
    C --> B["DistributedStorageBackend<br/>多 slice 读 staging"]
    B --> A["KvClientObjectStorageAdapter<br/>PutBatch / GetBatch / Exists / DeleteBatch"]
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
        +PutBatch(requests)
        +GetBatch(requests)
        +Exists(key)
        +DeleteBatch(keys)
        +Init()
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        -waitForCompletion(task_id, entry_count)
        -ToErrorCode(status)$
        -FindHandle(ptr, size)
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

入口 `RegisterMemory`（[adapter.cpp:198-225](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L198-L225)）：

| 步骤 | 行为 |
| --- | --- |
| 未初始化 | `!initialized_ \|\| !kv_client_` → `DFS_SERVICE_UNAVAILABLE` |
| 入参 | `ptr == nullptr` / `size == 0` → `INVALID_PARAMS` |
| 设备指针 | 命中 accelerator registry → `NOT_SUPPORTED` |
| SDK | `RegisterRegions` 一次，单条 `{HOST, ptr, size}` |
| 成功 | `status.ok() && registered.size() == 1 && handle != kInvalidMRHandle`，否则 `DFS_SERVICE_UNAVAILABLE` |
| 落表 | 成功后追加 `{addr, size, handle, permanent}` |

空 SDK 视图返回 OK 但零注册，数量与 handle 必须同时校验。

| 调用方 | 位置 | permanent | 失败处理 |
| --- | --- | --- | --- |
| arena | `RealClient::setup_internal`，`file_storage_->Init()` 成功后；门控 `enable_kvclient && client_buffer_allocator_`，范围 `getBase()` / `size()` | `true` | 致命：ERROR + 返回错误，启动失败 |
| 用户 buffer | `RealClient::register_buffer_internal`，TE 注册后 | `false` | 仅 `VLOG(1)`；TE 注册仍成功，该 buffer 的写后续被拒 |

注销返回 `tl::expected<void, ErrorCode>`，调用链 `RealClient` → `Client` → backend → adapter，返回值逐层透传。**先调 SDK，成功后才删表。**

| 情况 | 结果 |
| --- | --- |
| `!kv_client_` / `ptr == nullptr` | `INVALID_PARAMS` |
| 未找到非 permanent 区域（含 permanent 命中） | 成功，不调用 SDK |
| SDK 失败 | `DFS_SERVICE_UNAVAILABLE`；区域保留，可重试；调用方不得释放或重映射 |
| SDK 成功 | 按 handle 删除区域 |
| `RealClient` 收到 `NOT_SUPPORTED` | 忽略；其余错误上报 |

析构：一次批量 `UnregisterRegions(全部 handle)`，失败仅 WARNING，随后 `Shutdown()`。

```mermaid
sequenceDiagram
    autonumber
    participant RC as RealClient
    participant CL as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    RC->>CL: RegisterDfsMemory(ptr, size, permanent)
    CL->>BE: RegisterObjectMemory(ptr, size, permanent)
    BE->>AD: RegisterMemory(ptr, size, permanent)
    alt 未初始化
        AD-->>RC: DFS_SERVICE_UNAVAILABLE
    else ptr 为空 / size 为 0
        AD-->>RC: INVALID_PARAMS
    else 设备指针
        AD-->>RC: NOT_SUPPORTED
    else
        AD->>SDK: RegisterRegions([{HOST, ptr, size}])
        alt 失败 / 数量≠1 / handle 非法
            AD-->>RC: DFS_SERVICE_UNAVAILABLE
        else 成功
            AD->>AD: regions_.push_back({addr, size, handle, permanent})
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
    Note over AD: 未初始化 → 整批 DFS_SERVICE_UNAVAILABLE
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
            AD->>AD: 参与项 = to_error(submit)
        else 已受理
            AD->>SDK: Wait(task_id, 0, result)
            AD->>AD: 逐项 ok ? 成功 : to_error(status)
        end
    end
    AD-->>BE: 逐项 expected
```

`to_error` 是 `PutBatch` 内的局部 lambda：仅 `CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` 映射为 `FILE_WRITE_FAIL`，其余落到 `ToErrorCode`。

## 1.7 读路径

```mermaid
sequenceDiagram
    autonumber
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    BE->>BE: 多 slice 读先 staging 成连续 buffer
    BE->>AD: GetBatch(requests)
    Note over AD: 未初始化 → 整批 DFS_SERVICE_UNAVAILABLE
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

`arena_handles` 声明在函数作用域，块存活到 `BatchWrite` 返回。`RealClient` 在 TE 注册后 `SetDfsStagingAllocator(client_buffer_allocator_)`（[real_client.cpp:1271](../Mooncake/mooncake-store/src/real_client.cpp#L1271)），teardown 时先置 `nullptr`（[real_client.cpp:2024](../Mooncake/mooncake-store/src/real_client.cpp#L2024)）。

---

# 第二部分：代码实现

基线 `cce78494` → `3a64f2f7`，**+779 / −95**，13 文件。

## 2.1 改动清单

| 文件 | + | − | 改动 |
| --- | ---: | ---: | --- |
| [kvclient_object_storage_adapter.cpp](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) | 323 | 50 | 数据面、内存生命周期、错误映射、析构 |
| [kvclient_object_storage_adapter_test.cpp](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp) | 277 | 0 | 5 个用例 |
| [client_service.cpp](../Mooncake/mooncake-store/src/client_service.cpp) | 87 | 25 | arena staging；注册转发 |
| [real_client.cpp](../Mooncake/mooncake-store/src/real_client.cpp) | 25 | 0 | arena 致命注册；buffer 顺带注册；注销；teardown |
| [kvclient_object_storage_adapter.h](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h) | 18 | 4 | `Region` 表、`FindHandle`；删 `OpKind` |
| [object_storage_adapter.h:136-147](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h#L136-L147) | 12 | 0 | 虚 `RegisterMemory` / `UnregisterMemory` |
| [distributed_storage_backend.h:88-99](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L88-L99) | 12 | 0 | `RegisterObjectMemory` / `UnregisterObjectMemory` |
| [client_service.h](../Mooncake/mooncake-store/include/client_service.h) | 9 | 0 | `SetDfsStagingAllocator`、注册接口、成员 |
| [tests/CMakeLists.txt:499-506](../Mooncake/mooncake-store/tests/CMakeLists.txt#L499-L506) | 8 | 0 | 测试目标 |
| [master_service.cpp:6426](../Mooncake/mooncake-store/src/master_service.cpp#L6426)、[6443-6445](../Mooncake/mooncake-store/src/master_service.cpp#L6443-L6445) | 4 | 7 | 淘汰门禁；删 4 行注释 |
| [src/CMakeLists.txt:225-226](../Mooncake/mooncake-store/src/CMakeLists.txt#L225-L226) | 2 | 5 | 注释精简 |
| [kvclient_adapter_factory.h:11](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h#L11) | 1 | 2 | 注释精简 |
| [storage_backend.cpp:7223](../Mooncake/mooncake-store/src/storage_backend.cpp#L7223) | 1 | 2 | clang-format |

## 2.2 接口与注册表

[object_storage_adapter.h:136-147](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h#L136-L147)

```cpp
virtual tl::expected<void, ErrorCode> RegisterMemory(
    void* ptr, size_t size, bool permanent = false) {
    (void)ptr;
    (void)size;
    (void)permanent;
    return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
}
virtual tl::expected<void, ErrorCode> UnregisterMemory(void* ptr) {
    (void)ptr;
    return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
}
```

带默认实现而非纯虚，已有 adapter 无需改动。

[kvclient_object_storage_adapter.h:56-73](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L56-L73)

```cpp
struct Region {
    uintptr_t base = 0;
    size_t size = 0;
    kv::MRHandle handle = kv::kInvalidMRHandle;
    bool permanent = false;
};

Completion waitForCompletion(kv::TaskId task_id, size_t entry_count);
static ErrorCode ToErrorCode(const kv::Status& status);
tl::expected<kv::MRHandle, ErrorCode> FindHandle(void* ptr,
                                                 size_t size) const;

KvClientAdapterConfig config_;
std::unique_ptr<kv::KvClient> kv_client_;
bool initialized_ = false;

mutable std::mutex regions_mutex_;
std::vector<Region> regions_;
```

单表 + `permanent` 标志；`OpKind` 枚举已删除。

[distributed_storage_backend.h:88-98](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L88-L98)

```cpp
tl::expected<void, ErrorCode> RegisterObjectMemory(void* ptr, size_t size,
                                                   bool permanent = false) {
    if (!object_storage_adapter_)
        return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
    return object_storage_adapter_->RegisterMemory(ptr, size, permanent);
}
tl::expected<void, ErrorCode> UnregisterObjectMemory(void* ptr) {
    if (!object_storage_adapter_)
        return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
    return object_storage_adapter_->UnregisterMemory(ptr);
}
```

[client_service.h:796-802](../Mooncake/mooncake-store/include/client_service.h#L796-L802)、[1263](../Mooncake/mooncake-store/include/client_service.h#L1263)

```cpp
void SetDfsStagingAllocator(
    std::shared_ptr<ClientBufferAllocator> allocator) {
    dfs_staging_allocator_ = std::move(allocator);
}
tl::expected<void, ErrorCode> RegisterDfsMemory(void* ptr, size_t size,
                                                bool permanent = false);
tl::expected<void, ErrorCode> UnregisterDfsMemory(void* ptr);

std::shared_ptr<ClientBufferAllocator> dfs_staging_allocator_;
```

## 2.3 适配器契约与错误映射

[kvclient_object_storage_adapter.cpp:61-94](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L61-L94) 的 `Init` 要求 `GENERIC` key resolution 与 `useBatchIoForSingleKey`。单条 `LoadAsync` / `StoreAsync` 也走 `BATCH_LOAD` / `BATCH_STORE`，因此有 per-entry result。

[L96-156](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L96-L156)

| 状态码 | 结果 |
| --- | --- |
| `TIMEOUT`、`CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `NOT_FOUND`、`NOT_INITIALIZED`、`CONNECTION_ERROR`、`BUFFER_NOT_REGISTERED`、`RESOURCE_BUSY`、`CQE_RESOURCE_BUSY`、`CQE_WRITE_FAULT`、`ENTRY_DELETE_FAILED`、`ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_KEY_NOT_FOUND`、`ENTRY_DATA_NOT_EXIST`、`CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| `ENTRY_NO_RETRY_ADVISED`、`IO_ERROR`、`INTERNAL_ERROR`、`UNSUPPORTED`、`BUFFER_NOT_SUPPORTED`、`CQE_INTERNAL_ERROR`、`CQE_INVALID_COMMAND_OPCODE`、`CQE_INVALID_FIELD_IN_COMMAND`、`CQE_CHECK_RESULT_BUFFER`、`CQE_KEY_ALREADY_EXISTED`、默认 | `INTERNAL_ERROR` |

写方向唯一覆盖（[L324-333](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L324-L333)）：

```cpp
const auto to_error = [](const kv::Status& status) {
    switch (status.code) {
        case kv::StatusCode::CQE_WRITE_FAULT:
        case kv::StatusCode::ENTRY_KEY_NOT_FOUND:
        case kv::StatusCode::ENTRY_DATA_NOT_EXIST:
            return ErrorCode::FILE_WRITE_FAIL;
        default:
            return ToErrorCode(status);
    }
};
```

`GetBatch`、`DeleteBatch`、`Exists` 直接用 `ToErrorCode`。

## 2.4 `FindHandle`

[kvclient_object_storage_adapter.cpp:185-196](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L185-L196)

```cpp
tl::expected<kv::MRHandle, ErrorCode> KvClientObjectStorageAdapter::FindHandle(
    void* ptr, size_t size) const {
    const auto addr = reinterpret_cast<uintptr_t>(ptr);
    std::lock_guard lock(regions_mutex_);
    for (const auto& region : regions_) {
        const auto offset = addr - region.base;
        if (offset <= region.size && size <= region.size - offset) {
            return region.handle;
        }
    }
    return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
}
```

无符号回绕使 `addr < base` 自动落空；右侧减法避免 `offset + size` 溢出。纯查表，无回退注册。

## 2.5 `RegisterMemory`

[kvclient_object_storage_adapter.cpp:198-225](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L198-L225)

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::RegisterMemory(
    void* ptr, size_t size, bool permanent) {
    if (!initialized_ || !kv_client_) {
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
    }
    if (ptr == nullptr || size == 0) {
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    }
    if (device::GetAcceleratorRegistry()
            .RuntimeAccelerators()
            .FindDeviceForPointer(ptr) != nullptr) {
        return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
    }
    const auto addr = reinterpret_cast<uintptr_t>(ptr);
    std::vector<kv::MemoryRegion> regions{
        {kv::MemoryType::HOST, reinterpret_cast<uint64_t>(ptr), size, -1, -1}};
    std::vector<kv::RegisteredMemory> registered;
    const auto status = kv_client_->RegisterRegions(regions, registered);
    // An empty view returns OK with zero registrations, so the count and the
    // handle must both be checked.
    if (!status.ok() || registered.size() != 1 ||
        registered[0].handle == kv::kInvalidMRHandle) {
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
    }
    std::lock_guard lock(regions_mutex_);
    regions_.push_back({addr, size, registered[0].handle, permanent});
    return {};
}
```

`initialized_` 与 `kv_client_` 双守卫；拒设备指针（下方硬编码 `HOST`）；SDK 成功后才入表。

## 2.6 `UnregisterMemory`

[kvclient_object_storage_adapter.cpp:227-257](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L227-L257)

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::UnregisterMemory(
    void* ptr) {
    if (!kv_client_ || ptr == nullptr) {
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    }
    kv::MRHandle handle = kv::kInvalidMRHandle;
    {
        std::lock_guard lock(regions_mutex_);
        auto it = std::find_if(
            regions_.begin(), regions_.end(), [ptr](const Region& region) {
                return !region.permanent &&
                       region.base == reinterpret_cast<uintptr_t>(ptr);
            });
        if (it == regions_.end()) return {};
        handle = it->handle;
    }
    const auto status = kv_client_->UnregisterRegions({handle});
    if (!status.ok()) {
        // The region stays recorded so a retry can still reach the handle; the
        // caller must not free or remap the buffer while the SDK maps it.
        LOG(ERROR) << "KVClient region unregister failed, ptr=" << ptr
                   << ", error=" << status.message;
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
    }
    std::lock_guard lock(regions_mutex_);
    auto it = std::find_if(
        regions_.begin(), regions_.end(),
        [handle](const Region& region) { return region.handle == handle; });
    if (it != regions_.end()) regions_.erase(it);
    return {};
}
```

`permanent` 跳过即返回成功（幂等）；SDK 先行、成功后才删表；SDK 调用在锁外，删表按 handle 重查。

## 2.7 析构

[kvclient_object_storage_adapter.cpp:41-59](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L41-L59)

```cpp
KvClientObjectStorageAdapter::~KvClientObjectStorageAdapter() {
    if (!kv_client_) return;
    std::vector<Region> regions;
    {
        std::lock_guard lock(regions_mutex_);
        regions = std::move(regions_);
    }
    std::vector<kv::MRHandle> handles;
    handles.reserve(regions.size());
    for (const auto& region : regions) handles.push_back(region.handle);
    if (!handles.empty()) {
        const auto status = kv_client_->UnregisterRegions(handles);
        if (!status.ok()) {
            LOG(WARNING) << "KVClient region unregister failed, handles="
                         << handles.size() << ", error=" << status.message;
        }
    }
    kv_client_->Shutdown();
}
```

此处不区分 `permanent`；注销必须先于 `Shutdown`。

## 2.8 `PutBatch`

[kvclient_object_storage_adapter.cpp:313-414](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L313-L414)

```cpp
std::vector<tl::expected<void, ErrorCode>>
KvClientObjectStorageAdapter::PutBatch(
    const std::vector<ObjectPutRequest>& requests) {
    std::vector<tl::expected<void, ErrorCode>> results(requests.size());
    if (!initialized_ || !kv_client_) {
        for (auto& result : results) {
            result = tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
        }
        return results;
    }

    const auto to_error = [](const kv::Status& status) { /* 见 2.3 */ };

    std::set<std::string> seen;
    std::vector<kv::KVBuffer> entries;
    std::vector<size_t> indices;
    entries.reserve(requests.size());
    indices.reserve(requests.size());
    for (size_t i = 0; i < requests.size(); ++i) {
        if (requests[i].logical_key.empty() || requests[i].iov == nullptr ||
            requests[i].iovcnt <= 0) {
            results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
            continue;
        }
        const std::string& logical_key = requests[i].logical_key;
        if (seen.find(logical_key) != seen.end()) {
            results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
            continue;
        }
        // The SDK reads one contiguous range per entry, so every segment must
        // physically follow the previous one; the running total doubles as that
        // offset. Address arithmetic uses integers because comparing pointers
        // from different allocations is undefined.
        const auto base =
            reinterpret_cast<uintptr_t>(requests[i].iov[0].iov_base);
        size_t total = 0;
        bool valid = true;
        for (int j = 0; j < requests[i].iovcnt; ++j) {
            const auto& segment = requests[i].iov[j];
            if (segment.iov_base == nullptr || segment.iov_len == 0 ||
                segment.iov_len > std::numeric_limits<size_t>::max() - total) {
                valid = false;
                break;
            }
            if (reinterpret_cast<uintptr_t>(segment.iov_base) != base + total) {
                valid = false;
                break;
            }
            total += segment.iov_len;
        }
        if (!valid || total == 0) {
            results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
            continue;
        }
        auto handle = FindHandle(requests[i].iov[0].iov_base, total);
        if (!handle) {
            results[i] = tl::make_unexpected(handle.error());
            continue;
        }
        seen.insert(logical_key);

        kv::KVBuffer entry;
        entry.key = kv::CacheKey::FromString(logical_key);
        entry.buffer.region = {
            kv::MemoryType::HOST,
            reinterpret_cast<uint64_t>(requests[i].iov[0].iov_base), total, -1,
            -1};
        entry.buffer.handle = *handle;
        entry.offset = 0;
        entry.mrKey = std::nullopt;
        entries.push_back(std::move(entry));
        indices.push_back(i);
    }

    if (!entries.empty()) {
        kv::TaskId task_id = kv::kInvalidTaskId;
        const auto submit = kv_client_->StoreAsync(entries, task_id);
        if (!submit.ok()) {
            for (size_t index : indices) {
                results[index] = tl::make_unexpected(to_error(submit));
            }
        } else {
            const auto completion = waitForCompletion(task_id, entries.size());
            for (size_t j = 0; j < entries.size(); ++j) {
                const auto& status = completion.entryStatus[j];
                results[indices[j]] =
                    status.ok() ? tl::expected<void, ErrorCode>{}
                                : tl::make_unexpected(to_error(status));
            }
        }
    }
    return results;
}
```

`seen` 只收全通过项；`indices[j]` 把 `entryStatus[j]` 映回 `requests[indices[j]]`。`Put` / `PutV`（[L300-311](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L300-L311)）包成单元素批次委托。

## 2.9 `GetBatch`

[kvclient_object_storage_adapter.cpp:423-484](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L423-L484)

```cpp
std::vector<tl::expected<size_t, ErrorCode>>
KvClientObjectStorageAdapter::GetBatch(
    const std::vector<ObjectGetRequest>& requests) {
    std::vector<tl::expected<size_t, ErrorCode>> results(requests.size());
    if (!initialized_ || !kv_client_) {
        for (auto& result : results) {
            result = tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
        }
        return results;
    }

    std::vector<kv::KVBuffer> entries;
    std::vector<size_t> indices;
    entries.reserve(requests.size());
    indices.reserve(requests.size());
    for (size_t i = 0; i < requests.size(); ++i) {
        if (requests[i].logical_key.empty() || requests[i].buffer == nullptr ||
            requests[i].size == 0) {
            results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
            continue;
        }
        auto handle = FindHandle(requests[i].buffer, requests[i].size);
        if (!handle) {
            results[i] = tl::make_unexpected(handle.error());
            continue;
        }

        kv::KVBuffer entry;
        entry.key = kv::CacheKey::FromString(requests[i].logical_key);
        entry.buffer.region = {kv::MemoryType::HOST,
                               reinterpret_cast<uint64_t>(requests[i].buffer),
                               requests[i].size, -1, -1};
        entry.buffer.handle = *handle;
        entry.offset = 0;
        entry.mrKey = std::nullopt;
        entries.push_back(std::move(entry));
        indices.push_back(i);
    }

    if (!entries.empty()) {
        kv::TaskId task_id = kv::kInvalidTaskId;
        const auto submit = kv_client_->LoadAsync(entries, task_id);
        if (!submit.ok()) {
            for (size_t index : indices) {
                results[index] = tl::make_unexpected(ToErrorCode(submit));
            }
        } else {
            const auto completion = waitForCompletion(task_id, entries.size());
            for (size_t j = 0; j < entries.size(); ++j) {
                const auto& status = completion.entryStatus[j];
                const size_t index = indices[j];
                // The SDK exposes no transferred byte count, so a truncated
                // read is left to checksum verification above.
                results[index] =
                    status.ok()
                        ? tl::expected<size_t, ErrorCode>{requests[index].size}
                        : tl::make_unexpected(ToErrorCode(status));
            }
        }
    }
    return results;
}
```

单 buffer 天然连续，无 iovec 校验循环；成功返回请求长度。`Get`（[L416-421](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L416-L421)）委托。

## 2.10 `Exists`

[kvclient_object_storage_adapter.cpp:486-513](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L486-L513)

```cpp
tl::expected<bool, ErrorCode> KvClientObjectStorageAdapter::Exists(
    const std::string& logical_key) {
    if (!initialized_ || !kv_client_) {
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
    }
    if (logical_key.empty()) {
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    }

    std::vector<kv::CacheKey> keys{kv::CacheKey::FromString(logical_key)};
    kv::TaskId task_id = kv::kInvalidTaskId;
    const auto submit = kv_client_->QueryAsync(keys, task_id);
    if (!submit.ok()) return tl::make_unexpected(ToErrorCode(submit));

    // A missing key leaves the task PARTIAL_FAILED, which still carries a
    // trustworthy per-entry result, so it must not be treated as a failure.
    const auto completion = waitForCompletion(task_id, keys.size());
    // Both outcomes are reported as Error statuses, so ok() cannot tell a hit
    // from a miss; branch on the code instead.
    switch (completion.entryStatus[0].code) {
        case kv::StatusCode::ENTRY_KEY_EXIST:
            return true;
        case kv::StatusCode::ENTRY_KEY_NOT_EXIST:
            return false;
        default:
            return tl::make_unexpected(ToErrorCode(completion.entryStatus[0]));
    }
}
```

命中与未命中都不是 `OK`，必须按 code 分支。

## 2.11 `DeleteBatch`（PR2 仅去 `OpKind`）

[kvclient_object_storage_adapter.cpp:284](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L284)、[295](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L295)

```cpp
if (!submit.ok()) return Errors<void>(keys.size(), ToErrorCode(submit));
...
results[i] =
    (status.ok() || status.code == kv::StatusCode::CQE_KEY_NOT_EXIST)
        ? tl::expected<void, ErrorCode>{}
        : tl::make_unexpected(ToErrorCode(status));
```

任一空 key 拒绝整批，提交集等于请求集，无需 `indices`。

## 2.12 注册转发与 GPU arena

### 2.12.1 转发链

[client_service.cpp:4557-4568](../Mooncake/mooncake-store/src/client_service.cpp#L4557-L4568)

```cpp
tl::expected<void, ErrorCode> Client::RegisterDfsMemory(void* ptr, size_t size,
                                                        bool permanent) {
    if (!dfs_storage_backend_)
        return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
    return dfs_storage_backend_->RegisterObjectMemory(ptr, size, permanent);
}

tl::expected<void, ErrorCode> Client::UnregisterDfsMemory(void* ptr) {
    if (!dfs_storage_backend_)
        return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
    return dfs_storage_backend_->UnregisterObjectMemory(ptr);
}
```

[distributed_storage_backend.h:88-98](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L88-L98) → [kvclient_object_storage_adapter.cpp:198](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L198) / [227](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L227)（见 §2.5、§2.6）。

### 2.12.2 分配器注入

[client_service.h:796-799](../Mooncake/mooncake-store/include/client_service.h#L796-L799)、[1263](../Mooncake/mooncake-store/include/client_service.h#L1263)

```cpp
void SetDfsStagingAllocator(
    std::shared_ptr<ClientBufferAllocator> allocator) {
    dfs_staging_allocator_ = std::move(allocator);
}

std::shared_ptr<ClientBufferAllocator> dfs_staging_allocator_;
```

[real_client.cpp:1271](../Mooncake/mooncake-store/src/real_client.cpp#L1271)（setup，TE 注册后）、[2024](../Mooncake/mooncake-store/src/real_client.cpp#L2024)（teardown，先于 `unregisterLocalMemory`）

```cpp
client_->SetDfsStagingAllocator(client_buffer_allocator_);
client_->SetDfsStagingAllocator(nullptr);
```

### 2.12.3 arena staging 三分支

[client_service.cpp:3094](../Mooncake/mooncake-store/src/client_service.cpp#L3094)

```cpp
std::vector<BufferHandle> arena_handles;
```

函数作用域，存活到 `BatchWrite` 返回。

[client_service.cpp:3121-3197](../Mooncake/mooncake-store/src/client_service.cpp#L3121-L3197)

```cpp
uint64_t total_bytes = 0;
bool has_device_slice = false;
for (const auto& slice : *slice_lists[i]) {
    total_bytes += slice.size;
    if (slice.ptr != nullptr &&
        runtime_accelerator.FindDeviceForPointer(slice.ptr) !=
            nullptr) {
        has_device_slice = true;
    }
}
// One contiguous arena block per key: the adapter requires physically
// contiguous iovecs, and the arena is already registered with the SDK.
std::optional<BufferHandle> arena_block;
if (has_device_slice && dfs_staging_allocator_ &&
    dfs_storage_backend_->UsesKvClient() && total_bytes > 0) {
    arena_block = dfs_staging_allocator_->allocate(
        static_cast<size_t>(total_bytes));
}

if (arena_block) {
    staging_performed = true;
    auto* dst = static_cast<char*>(arena_block->ptr());
    size_t offset = 0;
    for (const auto& slice : *slice_lists[i]) {
        if (!runtime_accelerator.CopyToHost(dst + offset, slice.ptr,
                                                    slice.size)) {
            LOG(ERROR) << "DFS arena staging failed, key=" << keys[i]
                       << ", size=" << slice.size;
            results[i] = ErrorCode::TRANSFER_FAIL;
            staging_succeeded = false;
            break;
        }
        host_slices.emplace_back(Slice{dst + offset, slice.size});
        offset += slice.size;
    }
    key_bytes = total_bytes;
    if (staging_succeeded) {
        arena_handles.push_back(std::move(*arena_block));
    }
} else if (has_device_slice && dfs_storage_backend_->UsesKvClient()) {
    // The adapter only accepts registered memory, so a device slice
    // that cannot be staged into the arena has nowhere to go.
    LOG(ERROR) << "DFS staging arena exhausted, key=" << keys[i]
               << ", size=" << total_bytes;
    results[i] = ErrorCode::NO_AVAILABLE_HANDLE;
    staging_succeeded = false;
} else {
    for (const auto& slice : *slice_lists[i]) {
        device::PointerInfo info{};
        auto* device = slice.ptr == nullptr
                           ? nullptr
                           : runtime_accelerator.FindDeviceForPointer(
                                 slice.ptr, &info);
        if (device == nullptr) {
            key_bytes += slice.size;
            host_slices.push_back(slice);
            continue;
        }

        staging_performed = true;
        device->SetContext(info.device_id);
        auto buffer = pinned_buffer_pool_->Acquire(slice.size);
        if (!device->Copy(buffer.data, slice.ptr, slice.size,
                          device::CopyDirection::kDeviceToHost)) {
            LOG(ERROR) << "DFS D2H staging failed, action=stage, key="
                       << keys[i] << ", size=" << slice.size
                       << ", device_id=" << info.device_id;
            pinned_buffer_pool_->Release(std::move(buffer));
            results[i] = ErrorCode::TRANSFER_FAIL;
            staging_succeeded = false;
            break;
        }
        key_bytes += slice.size;
        host_slices.emplace_back(Slice{buffer.data, slice.size});
        staging_buffers.push_back(std::move(buffer));
    }
}
```

kvclient 设备写无 pinned-pool 回退；kvclient host-only 与非 kvclient 走第三分支。

[client_service.cpp:3198-3204](../Mooncake/mooncake-store/src/client_service.cpp#L3198-L3204)

```cpp
if (!staging_succeeded) {
    // Counted as a DFS write failure: the key was destined for DFS and
    // never got there, even though the backend was never reached.
    if (dfs_metric) {
        dfs_metric->RecordWriteErrors(toString(results[i]));
    }
    continue;
}
```

### 2.12.4 arena 一次性注册

[real_client.cpp:1661-1670](../Mooncake/mooncake-store/src/real_client.cpp#L1661-L1670)，在 `file_storage_->Init()` 之后

```cpp
if (enable_kvclient && client_buffer_allocator_) {
    auto dfs = client_->RegisterDfsMemory(
        client_buffer_allocator_->getBase(),
        client_buffer_allocator_->size(), true);
    if (!dfs) {
        LOG(ERROR) << "KvClient arena registration failed: "
                   << toString(dfs.error());
        return dfs;
    }
}
```

`permanent=true`；失败即 setup 失败。

### 2.12.5 用户 buffer 顺带注册

[real_client.cpp:4895-4900](../Mooncake/mooncake-store/src/real_client.cpp#L4895-L4900)，TE 注册与 `registered_buffer_sizes_` 记录之后

```cpp
if (auto dfs = client_->RegisterDfsMemory(buffer, registration_size);
    !dfs) {
    VLOG(1) << "KvClient pre-registration unavailable for buffer " << buffer
            << ", size " << registration_size << ": "
            << toString(dfs.error()) << "; writes to it will be rejected";
}
return result;
```

用 `registration_size`（TE 实际注册区间）；best-effort，不改 `register_buffer` 结果。

### 2.12.6 注销顺序

[real_client.cpp:4922-4928](../Mooncake/mooncake-store/src/real_client.cpp#L4922-L4928)，先于 TE hook 与 `unregisterLocalMemory`

```cpp
if (auto dfs = client_->UnregisterDfsMemory(buffer);
    !dfs && dfs.error() != ErrorCode::NOT_SUPPORTED) {
    LOG(ERROR) << "KvClient memory unregistration failed for buffer "
               << buffer << ": " << toString(dfs.error())
               << "; do not free or remap this buffer";
    return tl::unexpected(dfs.error());
}
auto &hook = TeUnregisterHookForTestingSlot();
if (hook) {
    return hook(buffer);
}
return client_->unregisterLocalMemory(buffer, true);
```

`NOT_SUPPORTED`（无对象存储后端）放行；其余失败中止，调用方不得释放或重映射。

## 2.13 Master 门控

PR2 唯一功能改动——淘汰准入与匹配谓词成对加入 `use_kvclient_`（[L6424-6426](../Mooncake/mooncake-store/src/master_service.cpp#L6424-L6426)、[L6443-6445](../Mooncake/mooncake-store/src/master_service.cpp#L6443-L6445)）：

```cpp
const bool supports_dfs_condition = replica_type == ReplicaType::DFS &&
                                    expected_replica_id != nullptr &&
                                    (use_kvcs_ || use_kvclient_);
...
} else if (replica_type == ReplicaType::DFS) {
    return (use_kvcs_ || use_kvclient_) &&
           expected_replica_id != nullptr && r.is_dfs_replica() &&
           r.id() == *expected_replica_id;
}
```

其余门控（[L844](../Mooncake/mooncake-store/src/master_service.cpp#L844)、[L907-918](../Mooncake/mooncake-store/src/master_service.cpp#L907-L918)、[L5059](../Mooncake/mooncake-store/src/master_service.cpp#L5059)、[L5225](../Mooncake/mooncake-store/src/master_service.cpp#L5225)）沿用 PR1；PR2 另删 4 行注释。恢复路径保持 KVCS-only。

## 2.14 测试

[tests/CMakeLists.txt:499-506](../Mooncake/mooncake-store/tests/CMakeLists.txt#L499-L506)

```cmake
# mooncake_store links Mooncake::kvclient PRIVATE, which does not propagate
# include dirs, so the test must link it too to see the SDK headers.
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  add_store_test(kvclient_object_storage_adapter_test
                 kvclient_object_storage_adapter_test.cpp)
  target_link_libraries(kvclient_object_storage_adapter_test
                        PRIVATE Mooncake::kvclient)
endif()
```

[kvclient_object_storage_adapter_test.cpp:76-94](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L76-L94)

```cpp
kv::Status RegisterRegions(
    const std::vector<kv::MemoryRegion>& regions,
    std::vector<kv::RegisteredMemory>& out) override {
    ++register_calls_;
    registered_regions_.insert(registered_regions_.end(), regions.begin(),
                               regions.end());
    out.clear();
    if (!register_status_.ok()) return register_status_;
    for (const auto& region : regions) {
        out.push_back(kv::RegisteredMemory{region, next_handle_++, 1});
    }
    return {};
}

kv::Status UnregisterRegions(
    const std::vector<kv::MRHandle>& handles) override {
    ++unregister_calls_;
    return unregister_status_;
}
```

[L139-164](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L139-L164)

```cpp
struct Harness {
    std::vector<char> arena;
    std::unique_ptr<KvClientObjectStorageAdapter> adapter;
    FakeKvClient* fake = nullptr;
    bool initialized = false;

    static constexpr size_t kArenaBytes = 4096;

    explicit Harness(bool init = true) : arena(kArenaBytes, '\0') {
        auto client = std::make_unique<FakeKvClient>();
        fake = client.get();
        adapter = std::make_unique<KvClientObjectStorageAdapter>(
            KvClientAdapterConfig{"/tmp/kvclient.conf"}, std::move(client));
        if (init) {
            auto result = adapter->Init();
            initialized =
                result.has_value() &&
                adapter->RegisterMemory(arena.data(), arena.size(), true)
                    .has_value();
        }
    }

    char* At(size_t offset) { return arena.data() + offset; }
};
```

`arena` 先声明，逆序析构保证 adapter 先销毁；句柄从 1 起单调发放（arena=1、外部=2）。

| 主题 | 用例 |
| --- | --- |
| 注册与复用 | `ArenaRegisteredOnceAndReusedByPut`、`ExternalRegionLifecycle` |
| 查找 | `UnregisteredRangeIsRejected`、`MixedBatchSubmitsOnlyRegisteredEntries` |
| 注销 | `ArenaIsPermanentAndUnregisterFailureIsRetryable` |

未覆盖：写守卫细分、读 / `Exists`、`WriteDfsReplicas` staging、`Client` 转发方法。
