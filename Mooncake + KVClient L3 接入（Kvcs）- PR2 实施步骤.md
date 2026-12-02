# Mooncake + KVClient L3 接入（Kvcs）— PR2 实施记录

版本：v2.0　日期：2026-12-01
代码基线：`Mooncake` 分支 `Mooncake_l3_pr2`，HEAD `4b7c5e12`
对应设计：`Mooncake + KVClient L3 接入（Kvcs）- PR 实施设计.md`（PR2 章节）

---

## 1. 范围

PR2 在 PR1 控制面之上补齐数据面与内存注册；Master 门控随 PR1 同步。

| 项 | 实现 |
| --- | --- |
| 内存注册 | 适配器单一 `regions_` 表；arena 与用户 buffer 共用 `RegisterMemory` |
| 写 | `Put` → `PutV` → `PutBatch`；预注册内存零拷贝；`StoreAsync` + `Wait` |
| 读 | `Get` → `GetBatch`；预注册内存零拷贝；`LoadAsync` + `Wait` |
| 查询 | `Exists` 走 `QueryAsync` |
| GPU 写 | `WriteDfsReplicas` 每 key 一块连续 arena 做 D2H staging |
| Master | `use_kvclient_` 早退、descriptor、DFS 可用性门、驱逐白名单（随 PR1 同步） |
| 测试 | `kvclient_object_storage_adapter_test.cpp`，20 例 |

PR2 不含：`ReconcileMissingKvReplica` 改名、`AttachHostId`（均已在其他提交落地）、`ListKeys`（仍 `NOT_SUPPORTED`）、`CheckHealth` / `GetRange` / `PutOnce` / `PutVOnce`（保持基类默认）。

---

## 2. 内存注册契约

### 2.1 数据结构

`regions_`（`std::vector<Region>`）由 `regions_mutex_` 保护。`Region { uintptr_t base; size_t size; kv::MRHandle handle; bool permanent; }`（`kvclient_object_storage_adapter.h:56-61`）。

### 2.2 `RegisterMemory(ptr, size, permanent)`（`kvclient_object_storage_adapter.cpp:214-238`）

1. `kv_client_` 存在、`ptr != nullptr`、`size != 0`，否则 `INVALID_PARAMS`。
2. 设备指针（`FindDeviceForPointer(ptr) != nullptr`）→ `NOT_SUPPORTED`。
3. `RegisterRegions` 一次；要求 `status.ok()`、`registered.size() == 1`、`handle != kInvalidMRHandle`。空 view 返回 OK 但零注册，条数与 handle 都必须检查。
4. 追加 `regions_`。

### 2.3 `UnregisterMemory(ptr)`（`kvclient_object_storage_adapter.cpp:240-270`）

- 只匹配 `!permanent && base == ptr`；未命中返回成功。
- 先调 SDK `UnregisterRegions`；成功后才删除 `Region`。
- 失败保留 `Region` 并返回 `DFS_SERVICE_UNAVAILABLE`：可重试，调用方不得释放或重映射 buffer。
- `permanent`（arena）永不被调用方注销。

### 2.4 生命周期

- 析构（`kvclient_object_storage_adapter.cpp:41-59`）：一次批量 `UnregisterRegions` 全部 `Region`，再 `Shutdown()`。
- 无 per-IO 注册：`Put` / `Get` 只查表，不注册。

### 2.5 两个调用方

| 调用方 | 位置 | permanent | 失败处理 |
| --- | --- | --- | --- |
| arena | `real_client.cpp:1660-1669` | true | 致命：`LOG(ERROR)` + 返回错误；仅 `enable_kvclient && client_buffer_allocator_` 时执行 |
| 用户 buffer | `real_client.cpp:4892-4897` | false | 仅 `VLOG(1)`；TE 注册仍成功，后续写该 buffer 被拒 |

```mermaid
sequenceDiagram
    participant RC as RealClient
    participant C as Client
    participant B as DistributedStorageBackend
    participant A as KvClientObjectStorageAdapter
    participant S as KvClient SDK

    RC->>C: RegisterDfsMemory(ptr, size, permanent)
    C->>B: RegisterObjectMemory
    B->>A: RegisterMemory
    A->>S: RegisterRegions
    alt 失败 / 注册数≠1 / handle 非法
        A-->>RC: DFS_SERVICE_UNAVAILABLE
    else 成功
        A->>A: regions_.push_back
        A-->>RC: OK
    end
    Note over A,S: 此后 PutBatch/GetBatch 只查找，不再注册

    RC->>C: Put / Get
    C->>B: BatchWrite / BatchRead
    B->>A: PutBatch / GetBatch
    A->>A: FindHandle(ptr, size)
    A->>S: StoreAsync / LoadAsync
    A->>S: Wait(task_id, 0, result)
    S-->>A: entryStatus
```

---

## 3. 适配器

### 3.1 头文件（`kvclient_object_storage_adapter.h`）

- 私有：`Completion { std::vector<kv::Status> entryStatus; }`、`Region`、`waitForCompletion`、`ToErrorCode`、`ToWriteErrorCode`、`FindHandle`、`config_`、`kv_client_`、`initialized_`、`regions_mutex_`、`regions_`。
- 公共：`RegisterMemory` / `UnregisterMemory` override 基类；`GetName()` 返回 `"kvclient"`。

### 3.2 `FindHandle(ptr, size)`（`kvclient_object_storage_adapter.cpp:201-212`）

纯查找。命中条件：`offset = addr - base`，`offset <= region.size && size <= region.size - offset`。未命中 `INVALID_PARAMS`，无回退注册。

### 3.3 `PutBatch`（`kvclient_object_storage_adapter.cpp:326-416`）

逐请求校验：

1. `logical_key` 非空、`iov != nullptr`、`iovcnt > 0`。
2. 同批重复 key（`std::set<std::string> seen`）→ `INVALID_PARAMS`。
3. 每段非空、非零、无 `size_t` 溢出，且物理连续：`iov[j].iov_base == base + running_total`。
4. `FindHandle(iov[0].iov_base, total)`；未注册 → `INVALID_PARAMS`。
5. 构造 `kv::KVBuffer{key = CacheKey::FromString(key), region = {HOST, addr, total, -1, -1}, handle = found, offset = 0, mrKey = nullopt}`。

整批一次 `StoreAsync` + `waitForCompletion`；逐项按 `ToWriteErrorCode` 映射。被拒请求不进入 entries，`indices[j]` 回填原请求。不预删，覆盖写直接 `StoreAsync`。

`Put` / `PutV` 是单条包装，最终都走 `PutBatch`。

### 3.4 `GetBatch`（`kvclient_object_storage_adapter.cpp:425-486`）

逐请求校验：key 非空、`buffer != nullptr`、`size != 0`；`FindHandle(buffer, size)`。整批一次 `LoadAsync` + `waitForCompletion`。成功返回请求长度 `size`（SDK 不暴露实际传输字节数）。读路径无同批去重。

### 3.5 `DeleteBatch` / `Exists` / `ListKeys`

| 方法 | 行为 |
| --- | --- |
| `DeleteBatch`（`:280-311`） | 未初始化 → 全批 `DFS_SERVICE_UNAVAILABLE`；任一空 key → 全批 `INVALID_PARAMS`；`DeleteAsync` + `Wait`；`CQE_KEY_NOT_EXIST` 视为成功。无需 `indices` |
| `Exists`（`:488-515`） | 未初始化 / 空 key 本地拒绝；`QueryAsync` + `waitForCompletion`；按 entry code 分支：`ENTRY_KEY_EXIST` → `true`，`ENTRY_KEY_NOT_EXIST` → `false`，其余映射错误。不能用 `ok()` 区分命中与未命中 |
| `ListKeys`（`:517-520`） | `NOT_SUPPORTED` |

### 3.6 `waitForCompletion` 与错误映射

`waitForCompletion`（`:174-199`）调 `Wait(task_id, 0, result)`。`OK` / `PARTIAL_FAILED` 为终态且逐项可信；条数不符填 `INTERNAL_ERROR`；其他状态把 task 状态填满每个 entry。超时由 SDK 断链。

`ToErrorCode`（`:96-159`，通用 LOAD 语义）：

| SDK 状态 | Mooncake |
| --- | --- |
| `TIMEOUT` / `CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `CANCELED` | `TASK_CANCELED` |
| `NOT_FOUND` / `NOT_INITIALIZED` / `CONNECTION_ERROR` / `BUFFER_NOT_REGISTERED` / `RESOURCE_BUSY` / `CQE_RESOURCE_BUSY` / `CQE_WRITE_FAULT` / `ENTRY_DELETE_FAILED` / `ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` / `CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| `ENTRY_NO_RETRY_ADVISED` 及其余 | `INTERNAL_ERROR` |

`ToWriteErrorCode`（`:161-172`）：`CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` → `FILE_WRITE_FAIL`；其余委托 `ToErrorCode`。

### 3.7 `Init`

`Init`（`:61-94`）：校验 `config_.Validate()`；注入 client 时只校验配置并置 `initialized_`；否则 `CreateKvClient`，要求 SDK 配置为 `GENERIC` 且 `useBatchIoForSingleKey`，`client->Init()` 成功后才提交 `kv_client_`。

---

## 4. Client 与 GPU 写路径

### 4.1 转发与注入

| 接口 | 位置 | 行为 |
| --- | --- | --- |
| `SetDfsStagingAllocator` | `client_service.h:796-799` | 保存 `shared_ptr<ClientBufferAllocator>` |
| `RegisterDfsMemory` | `client_service.cpp:4622-4627` | 转发 backend `RegisterObjectMemory`；无 backend → `NOT_SUPPORTED` |
| `UnregisterDfsMemory` | `client_service.cpp:4629-4633` | 转发 backend `UnregisterObjectMemory`；无 backend → `NOT_SUPPORTED` |

### 4.2 `WriteDfsReplicas`（`client_service.cpp:3135-3333`）

- 预扫描每 key 的 `total_bytes` 与 `has_device_slice`。
- `has_device_slice && dfs_staging_allocator_ && UsesKvClient() && total_bytes > 0`：为整个 key 分配一块连续 arena，逐 slice `CopyToHost` 到递增偏移（host memcpy、device D2H）。
- 该分配不可用且为 kvclient 设备写：该 key 失败 `NO_AVAILABLE_HANDLE`，无 pinned 池回退。
- 其他 DFS 后端保持原 pinned 池路径。
- `CopyToHost` 失败 → `TRANSFER_FAIL`。
- `arena_handles` 在函数作用域声明，保证 block 存活到 `BatchWrite` 返回之后。

---

## 5. RealClient

| 时机 | 行为 | 位置 |
| --- | --- | --- |
| local memory 注册成功后 | 注入 `SetDfsStagingAllocator(client_buffer_allocator_)` | `real_client.cpp:1270` |
| `file_storage_->Init()` 成功后 | arena `RegisterDfsMemory(base, size, true)`；失败 `LOG(ERROR)` + 返回错误，`setup_internal` 失败 | `real_client.cpp:1660-1669` |
| teardown | 先 `SetDfsStagingAllocator(nullptr)`，再 `unregisterLocalMemory` | `real_client.cpp:2021-2023` |
| `register_buffer_internal` | TE 注册成功后 `RegisterDfsMemory(buffer, registration_size, false)`；失败仅 `VLOG(1)` | `real_client.cpp:4892-4897` |
| `unregister_buffer_internal` | 先 `UnregisterDfsMemory`；失败且非 `NOT_SUPPORTED` → `LOG(ERROR)` + 返回错误，不释放 buffer；之后才做 TE 注销 | `real_client.cpp:4919-4930` |

---

## 6. 基类与 Backend

- `ObjectStorageAdapter::RegisterMemory(ptr, size, permanent = false)` / `UnregisterMemory` 默认 `NOT_SUPPORTED`（`object_storage_adapter.h:115-125`）。
- `DistributedStorageBackend::RegisterObjectMemory` / `UnregisterObjectMemory` 转发给 `object_storage_adapter_`，无 adapter → `NOT_SUPPORTED`（`distributed_storage_backend.h:88-98`）。

---

## 7. Master 门控

| 项 | 实现 | 位置 |
| --- | --- | --- |
| `enable_dfs_` | `DfsEnablementConfig::enabled \|\| UsesKvcs() \|\| UsesKvClient()` | `master_service.cpp:853-854` |
| kvclient 早退 | `recovery_enabled`（即 `enable_oplog_`）时 `throw std::invalid_argument`；否则 `use_kvclient_ = true`、日志后 `return` | `master_service.cpp:916-928` |
| descriptor | `use_kvcs_ \|\| use_kvclient_` 时 `object_size = aligned_size = value_length`、`shard_idx = -1` | `master_service.cpp:5078-5082` |
| DFS 可用性门 | 保持 `DFS_SERVICE_UNAVAILABLE` | `master_service.cpp:5236-5244` |
| 驱逐白名单 | `EvictDiskReplicaIfCurrent` 放行 kvclient DFS | `master_service.cpp:6437-6439`、`:6455-6458` |
| 恢复门 | 仍只用 `use_kvcs_` | `master_service.cpp:3512`、`:3805`、`:4093` |

不新增 NOF 拒绝：NOF 与 `use_kvclient_` 正交，`PrepareWriteStart` 不加 kvclient 专属门。

---

## 8. 测试

`mooncake-store/tests/CMakeLists.txt:504-509`：仅 `MOONCAKE_KVCLIENT_SDK_FOUND` 时编译，链接 `Mooncake::kvclient`。

| 用例 | 断言 |
| --- | --- |
| `InitRegistersArenaOnce` | arena 一次注册；两次 Put 复用同一 handle；无注销 |
| `UnregisteredBufferIsRejected` | 未注册 buffer 的 Put/Get 均 `INVALID_PARAMS`，零 I/O |
| `StraddlingRangeIsRejected` | 跨越 arena 末尾的 Get → `INVALID_PARAMS` |
| `MixedBatchSubmitsOnlyRegisteredEntries` | 混合批次只提交已注册项 |
| `RejectsEmptyKeyZeroLengthAndDuplicate` | 空 key / 零长度 / 空段 / 无 iov / 重复 key 逐项拒绝；首发成功 |
| `RejectsNonContiguousSegments` | 非连续 2-iov → `INVALID_PARAMS`，零提交 |
| `AcceptsContiguousSegments` | 连续 16+16 → 成功，`region.size == 32` |
| `ReadSucceeds` | 一次 `LoadAsync` + `Wait`；返回请求长度；无注册 |
| `ReadMissIsObjectNotFound` | `PARTIAL_FAILED` + `ENTRY_KEY_NOT_FOUND` → `OBJECT_NOT_FOUND` |
| `ExistsReturnsEntryCode` | `ENTRY_KEY_EXIST` → true；`ENTRY_KEY_NOT_EXIST`（`PARTIAL_FAILED`）→ false |
| `UninitializedBatchFailsSafely` | 未 Init 时三类调用均 `DFS_SERVICE_UNAVAILABLE`，零 SDK 调用 |
| `WaitTimeoutKeepsArenaRegistered` | `TIMEOUT` → `RPC_TIMEOUT`，arena 不注销 |
| `WithoutArenaEveryWriteIsRejected` | 无任何 Region 时写 → `INVALID_PARAMS` |
| `ArenaRegistrationFailureRejectsWrites` | arena 注册失败后写 → `INVALID_PARAMS` |
| `ExternalRegionRegisteredOnceReusedAcrossBatches` | 外部 Region 一次注册、多批复用；注销后失效 |
| `ArenaCannotBeUnregisteredByCaller` | permanent Region 注销调用无效果 |
| `ExternalRegistrationFailureRejectsWrites` | 外部注册失败后写 → `INVALID_PARAMS` |
| `UnregisteredRegionRejectsLaterWrites` | 注销后的 Region 再次写 → `INVALID_PARAMS` |
| `FailedUnregisterKeepsRegionAndIsRetryable` | 注销失败后 Region 仍可用；重试成功（`unregister_calls_ == 2`） |
| `DestructorUnregistersArena` | 析构批量注销全部 Region 并 `Shutdown` |

测试替身为 `FakeKvClient`：记录调用并注入 submit / task / entry / register / unregister 状态；`RegisterRegions` 按输入顺序发放单调 handle。

已知缺口：无 `WriteDfsReplicas` arena staging / 耗尽分支测试；无 `Client` 转发方法测试。

---

## 9. 验收清单

| 项 | 通过标准 |
| --- | --- |
| 内存注册 | arena 一次注册；用户 buffer 每次注册一次；两者同一 `RegisterMemory` 路径 |
| 写 | 预注册内存 `FindHandle` 命中后零拷贝 `StoreAsync`；未注册 / 不连续 / 重复 key 逐项 `INVALID_PARAMS` |
| 读 | `FindHandle` 命中后 `LoadAsync`；成功返回请求长度 |
| 注销 | SDK 成功后才删 Region；失败可重试且 buffer 不得释放；permanent 不可注销 |
| `Exists` | entry code 决定 true/false；错误正确映射 |
| GPU 写 | kvclient 设备写每 key 一块连续 arena；分配失败 `NO_AVAILABLE_HANDLE`，无 pinned 回退 |
| Master 启动 | kvclient 早退生效；`enable_oplog=true` 启动期拒绝 |
| descriptor | `object_size == aligned_size == N`，`shard_idx = -1` |
| 结构守卫 | Init 前调用返回 `DFS_SERVICE_UNAVAILABLE` |
| 测试 | 20 例通过；SDK 缺失构建不受影响 |

---

## 10. 已知风险与待确认

| 风险 | 状态 |
| --- | --- |
| 注销失败的 buffer 生命周期 | Region 保留、可重试；调用方在成功前不得释放或重映射 |
| 超时后 SDK 断链 | `Wait` 超时即链路终止，此后释放 buffer 安全 |
| host 多 slice 被拒 | `batch_put_from_multi_buffers` 默认不 staging，多 host buffer 触发连续性校验失败 |
| `client_service.cpp` 无测试 | arena staging / 耗尽 / 转发方法零覆盖 |
| `CheckHealth` 未实现 | 打开健康检查时 Init 失败；部署须关闭 |
| `EvictDiskReplica` / `BatchEvictDiskReplica` | DFS 分支仍不可用；仅 `EvictDiskReplicaIfCurrent` 放行 |
| 端到端写 | 调用方须显式传 `dfs_replica_num=1`；`AttachHostId` 在 PR3 |
