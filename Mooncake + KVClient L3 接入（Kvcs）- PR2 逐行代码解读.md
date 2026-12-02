# Mooncake + KVClient L3 接入（Kvcs）— PR2 逐行代码解读

版本：v2.0　日期：2026-12-01

分支 `Mooncake_l3_pr2`，HEAD `4b7c5e12`。本文所有行号指向当前工作区。

---

## 0. 改动总览

| # | 文件 | +/− | 内容 |
| --- | --- | --- | --- |
| 1 | [`kvclient_object_storage_adapter.h`](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h) | +18/−12 | `Region` 注册表；注册/注销/查找声明 |
| 2 | [`kvclient_object_storage_adapter.cpp`](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) | +239/−212 | 数据面 + 注册表实现 |
| 3 | [`object_storage_adapter.h`](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h) | +12/−0 | `RegisterMemory` / `UnregisterMemory` 默认 `NOT_SUPPORTED` |
| 4 | [`distributed_storage_backend.h`](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h) | +12/−0 | 转发到适配器 |
| 5 | [`client_service.h`](../Mooncake/mooncake-store/include/client_service.h) | +9/−0 | staging allocator；`RegisterDfsMemory` / `UnregisterDfsMemory` |
| 6 | [`client_service.cpp`](../Mooncake/mooncake-store/src/client_service.cpp) | +87/−25 | `WriteDfsReplicas` arena staging + 转发 |
| 7 | [`real_client.cpp`](../Mooncake/mooncake-store/src/real_client.cpp) | +25/−0 | arena 注册；用户 buffer 附带注册/注销 |
| 8 | [`master_service.cpp`](../Mooncake/mooncake-store/src/master_service.cpp) | +0/−10 | 仅删注释 |
| 9 | [`kvclient_adapter_factory.h`](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h) | +1/−2 | 仅删注释 |
| 10 | [`src/CMakeLists.txt`](../Mooncake/mooncake-store/src/CMakeLists.txt) | +2/−5 | 仅删注释 |
| 11 | [`storage_backend.cpp`](../Mooncake/mooncake-store/src/storage_backend.cpp) | +1/−2 | 格式 |
| 12 | [`tests/CMakeLists.txt`](../Mooncake/mooncake-store/tests/CMakeLists.txt) | +2/−3 | 仅删注释 |
| 13 | [`kvclient_object_storage_adapter_test.cpp`](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp) | +251/−307 | 重写为 20 个用例 |

共 13 个文件。行号规则与 PR1 解读文档不同：本文指向工作区，PR1 文档锚定提交版。

---

## 1. 内存注册模型

| 约束 | 实现 |
| --- | --- |
| 注册表 | `regions_`（`std::vector<Region>`）+ `regions_mutex_`；`Region{base, size, handle, permanent}` |
| 唯一注册入口 | 适配器 `RegisterMemory(ptr, size, permanent)` |
| arena | `RealClient::setup_internal` 在 `file_storage_->Init()` 成功后注册，`permanent=true`；**失败即 setup 失败** |
| 用户 buffer | `register_buffer_internal` 附带注册，`permanent=false`；失败仅 `VLOG(1)`，该 buffer 后续写被拒 |
| 查找 | `FindHandle` 纯查表，未命中返回 `INVALID_PARAMS`；无回退注册 |
| 注销 | 先调 SDK，成功后才删表；失败保留 `Region` 可重试并上抛错误 |
| permanent | 调用方无法注销 |
| 析构 | 批量注销全部 `Region`，再 `Shutdown()` |
| per-IO 注册 | 无。`Put` / `Get` 不注册 buffer |

---

## 2. 适配器头文件

文件：[`kvclient_object_storage_adapter.h`](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h)

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L3](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L3) | `#include <cstdint>` | `uintptr_t` |
| [L52-54](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L52-L54) | `struct Completion { entryStatus; }` | `waitForCompletion` 返回值 |
| [L56-61](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L56-L61) | `struct Region` | 一块已注册内存及其 handle |
| [L63](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L63) | `Completion waitForCompletion(task_id, entry_count)` | 等待并展开逐项状态 |
| [L64](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L64) | `static ErrorCode ToErrorCode(status)` | 读/删/查映射 |
| [L65](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L65) | `static ErrorCode ToWriteErrorCode(status)` | 写侧覆盖映射 |
| [L66-67](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L66-L67) | `FindHandle(ptr, size) const` | 查注册表 |
| [L73-74](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L73-L74) | `regions_mutex_` / `regions_` | 注册表 |

---

## 3. 适配器实现

文件：[`kvclient_object_storage_adapter.cpp`](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp)

### 3.1 `Init`（L61-94）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L62](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L62) | `if (initialized_) return {};` | 幂等 |
| [L63-64](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L63-L64) | `config_.Validate()` 失败 → `INVALID_PARAMS` | 空 `config_path` 拒绝 |
| [L67-70](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L67-L70) | 注入 client 时只置 `initialized_` | 测试接缝，不调 SDK `Init` |
| [L72-73](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L72-L73) | `kv::CreateKvClient()` | 失败 → `DFS_SERVICE_UNAVAILABLE` |
| [L79-83](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L79-L83) | `LoadFromFile` 后要求 `GENERIC` 且 `useBatchIoForSingleKey` | 不满足 → `INVALID_PARAMS`；**只校验，不覆盖配置** |
| [L87-88](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L87-L88) | `client->Init(cfg)` | 失败 → `DFS_SERVICE_UNAVAILABLE` |
| [L90-93](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L90-L93) | 提交 client、置位、日志 | 本地 client 成功后才接管，重试从新 client 开始 |

### 3.2 错误映射（L96-172）

`ToErrorCode`（[L96-159](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L96-L159)）：

| `StatusCode` | `ErrorCode` |
| --- | --- |
| `TIMEOUT` / `CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `CANCELED` | `TASK_CANCELED` |
| `NOT_FOUND` / `NOT_INITIALIZED` / `CONNECTION_ERROR` / `BUFFER_NOT_REGISTERED` / `RESOURCE_BUSY` / `CQE_RESOURCE_BUSY` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_WRITE_FAULT` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_DELETE_FAILED` / `ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `ENTRY_NO_RETRY_ADVISED` | `INTERNAL_ERROR` |
| `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` / `CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| 其余 / `default` | `INTERNAL_ERROR` |

- `NOT_FOUND` 是路由错误而非对象不存在，映射成 `OBJECT_NOT_FOUND` 会让读路径驱逐活副本（[L106-108](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L106-L108)）。

`ToWriteErrorCode`（[L161-172](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L161-L172)）：

| `StatusCode` | `ErrorCode` |
| --- | --- |
| `CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` | `FILE_WRITE_FAIL` |
| 其余 | 委托 `ToErrorCode` |

| 调用点 | 映射 |
| --- | --- |
| `PutBatch` 提交失败、终态逐项 | `ToWriteErrorCode` |
| `GetBatch` / `DeleteBatch` / `Exists` | `ToErrorCode` |

### 3.3 `waitForCompletion`（L174-199）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L178](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L178) | `Wait(task_id, 0, result)` | 同步等待；超时由 SDK 决定 |
| [L179-181](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L179-L181) | `code = ok() ? result.status : wait_status` | 统一 task 级状态 |
| [L184-193](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L184-L193) | `OK` / `PARTIAL_FAILED`：条数一致则用 SDK 逐项结果 | 条数不符时每项填 `INTERNAL_ERROR` |
| [L195-198](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L195-L198) | 其他 task 状态：每项填 task 状态 | 超时/取消无逐项结果 |

`PARTIAL_FAILED` 是终态：读 miss 仍携带可信的逐项结果。

### 3.4 `FindHandle`（L201-212）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L203](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L203) | `ptr` → `uintptr_t` | 地址运算 |
| [L204](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L204) | 加锁遍历 `regions_` | |
| [L206-208](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L206-L208) | `offset = addr - base; offset <= region.size && size <= region.size - offset` | 包含判断 |
| [L211](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L211) | 未命中 → `INVALID_PARAMS` | 纯查表 |

### 3.5 `RegisterMemory`（L214-238）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L216-218](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L216-L218) | 空 client / `ptr==nullptr` / `size==0` → `INVALID_PARAMS` | |
| [L219-223](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L219-L223) | 设备指针 → `NOT_SUPPORTED` | 只收 host 内存 |
| [L225-226](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L225-L226) | `MemoryRegion{HOST, ptr, size, -1, -1}` | 注册调用方内存本身 |
| [L228](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L228) | `RegisterRegions(regions, registered)` | 单次 |
| [L231-234](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L231-L234) | `!ok()` / `size!=1` / `handle==kInvalidMRHandle` → `DFS_SERVICE_UNAVAILABLE` | 空视图返回 OK 但 0 条 |
| [L235-236](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L235-L236) | 加锁 `push_back({addr, size, handle, permanent})` | |

### 3.6 `UnregisterMemory`（L240-270）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L242-244](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L242-L244) | 空 client / `nullptr` → `INVALID_PARAMS` | |
| [L247-254](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L247-L254) | 找 `!permanent && base==ptr` | 未找到 → 成功（幂等 no-op） |
| [L256](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L256) | `UnregisterRegions({handle})` | 先调 SDK |
| [L257-263](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L257-L263) | 失败 → `LOG(ERROR)` + `DFS_SERVICE_UNAVAILABLE` | `Region` 保留；调用方不得释放/重映射 |
| [L264-268](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L264-L268) | 成功后按 `handle` 删表 | |

### 3.7 析构（L41-59）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L42](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L42) | 无 client → 返回 | |
| [L43-47](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L43-L47) | 锁内移出全部 `Region` | |
| [L48-50](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L48-L50) | 收集 `handle` | |
| [L51-57](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L51-L57) | 一次 `UnregisterRegions`；失败 `LOG(WARNING)` | 覆盖 permanent |
| [L58](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L58) | `Shutdown()` | |

### 3.8 `Delete` / `DeleteBatch`（L272-311）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L274-277](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L274-L277) | `Delete` → 单元素 `DeleteBatch`，取首项 | 空结果防御 |
| [L282-284](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L282-L284) | 未 Init → 全批 `DFS_SERVICE_UNAVAILABLE` | |
| [L285](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L285) | 空批 → `{}` | |
| [L289-293](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L289-L293) | 任一空 key → **整批** `INVALID_PARAMS` | 因此无需 `indices` |
| [L292](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L292) | `CacheKey::FromString` | |
| [L295-297](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L295-L297) | `DeleteAsync`；提交失败 → 整批 `ToErrorCode` | |
| [L299](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L299) | `waitForCompletion(task_id, keys.size())` | |
| [L301-309](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L301-L309) | 每项：`ok()` 或 `CQE_KEY_NOT_EXIST` → 成功 | 删不存在的键视为成功 |

### 3.9 `Put` / `PutV` / `PutBatch`（L313-416）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L315](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L315) | `iovec{const_cast<char*>(data.data()), data.size()}` | `span` → 单 iovec |
| [L316](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L316) | → `PutV` | |
| [L321](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L321) | `PutBatch({{logical_key, iov, iovcnt}})` | 单元素 batch |
| [L322-323](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L322-L323) | 空结果防御 → 取首项 | |

`PutBatch`：

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L329](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L329) | `results(requests.size())` | 一请求一结果，真值默认成功 |
| [L330-335](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L330-L335) | 未 Init → 全批 `DFS_SERVICE_UNAVAILABLE` | |
| [L337](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L337) | `std::set<std::string> seen` | 同批 key 去重 |
| [L338-341](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L338-L341) | `entries` / `indices` + `reserve` | |
| [L342-347](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L342-L347) | 空 key / `iov==nullptr` / `iovcnt<=0` → `INVALID_PARAMS` | |
| [L348-352](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L348-L352) | 重复 key → `INVALID_PARAMS` | 只查不插 |
| [L357-358](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L357-L358) | `base = iov[0].iov_base` | |
| [L361-373](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L361-L373) | 逐段：空指针 / 零长 / `size_t` 回绕 / `iov_base != base+total` → 非法 | 连续性校验；SDK 每 entry 只读一段连续区间 |
| [L374-377](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L374-L377) | 非法或 `total==0` → `INVALID_PARAMS` | |
| [L378-382](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L378-L382) | `FindHandle(iov[0].iov_base, total)`；未命中 → 该项错误 | 不注册 |
| [L383](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L383) | 完全受理后才 `seen.insert` | 被拒项不占用 key |
| [L385-393](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L385-L393) | `KVBuffer{FromString, {HOST,base,total,-1,-1}, handle, offset=0, mrKey=nullopt}` | |
| [L394-395](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L394-L395) | `entries` + `indices` 平行追加 | |
| [L398-400](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L398-L400) | `if (!entries.empty())` → `StoreAsync(entries, task_id)` | 直接写，不预删 |
| [L401-404](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L401-L404) | 提交失败 → 仅参与项 `ToWriteErrorCode` | 守卫错误保持不变 |
| [L406-412](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L406-L412) | `waitForCompletion` → 逐项 `ok()` / `ToWriteErrorCode` | |
| [L415](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L415) | 返回 `results` | 无 try/catch，无注销 |

### 3.10 `Get` / `GetBatch`（L418-486）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L420-422](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L420-L422) | `Get` → 单元素 `GetBatch`，取首项 | 空结果防御 |
| [L428-434](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L428-L434) | 未 Init → 全批 `DFS_SERVICE_UNAVAILABLE` | |
| [L436-439](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L436-L439) | `entries` / `indices` + `reserve` | 无 `seen`：同 key 可重复读 |
| [L440-445](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L440-L445) | 空 key / `buffer==nullptr` / `size==0` → `INVALID_PARAMS` | 单段连续，无需连续性循环 |
| [L446-450](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L446-L450) | `FindHandle(buffer, size)`；未命中 → 该项错误 | |
| [L452-461](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L452-L461) | `KVBuffer` + `entries` / `indices` | |
| [L464-466](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L464-L466) | `LoadAsync(entries, task_id)` | |
| [L467-470](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L467-L470) | 提交失败 → 参与项 `ToErrorCode` | |
| [L472-482](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L472-L482) | 逐项：`ok()` → `requests[index].size`；否则 `ToErrorCode` | SDK 不暴露实传字节数 |
| [L485](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L485) | 返回 `results` | |

### 3.11 `Exists` / `ListKeys`（L488-520）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L490-492](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L490-L492) | 未 Init → `DFS_SERVICE_UNAVAILABLE` | |
| [L493-495](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L493-L495) | 空 key → `INVALID_PARAMS` | 空串哈希仍合法，必须显式拒绝 |
| [L497-500](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L497-L500) | `QueryAsync`；提交失败 → `ToErrorCode` | 查询不注册 buffer |
| [L504](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L504) | `waitForCompletion` | miss 的 `PARTIAL_FAILED` 仍可信 |
| [L507-514](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L507-L514) | `ENTRY_KEY_EXIST` → `true`；`ENTRY_KEY_NOT_EXIST` → `false`；`default` → `ToErrorCode` | 两种结果都是 Error 状态，不能靠 `ok()` |
| [L518-519](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L518-L519) | `ListKeys` → `NOT_SUPPORTED` | SDK 无枚举接口 |

---

## 4. 上层接线

### 4.1 基类与 backend

| 位置 | 代码 | 作用 |
| --- | --- | --- |
| [`object_storage_adapter.h` L115-125](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h#L115-L125) | `RegisterMemory` / `UnregisterMemory` 默认 `NOT_SUPPORTED` | 非 kvclient 适配器无需实现 |
| [`distributed_storage_backend.h` L88-98](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L88-L98) | `RegisterObjectMemory` / `UnregisterObjectMemory` | 无适配器 → `NOT_SUPPORTED`，否则转发 |

### 4.2 `Client::WriteDfsReplicas`（L3135-3333）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L3139-3145](../Mooncake/mooncake-store/src/client_service.cpp#L3139-L3145) | 尺寸不符 → 全 `INVALID_PARAMS`；空 → `{}` | |
| [L3146-3155](../Mooncake/mooncake-store/src/client_service.cpp#L3146-L3155) | 无 backend → 全 `DFS_SERVICE_UNAVAILABLE` | |
| [L3164-3165](../Mooncake/mooncake-store/src/client_service.cpp#L3164-L3165) | `staging_buffers` / `arena_handles` 函数级声明 | 生命周期覆盖 `BatchWrite` |
| [L3192-3201](../Mooncake/mooncake-store/src/client_service.cpp#L3192-L3201) | 预扫 `total_bytes`、`has_device_slice` | |
| [L3204-3209](../Mooncake/mooncake-store/src/client_service.cpp#L3204-L3209) | 设备切片 + `dfs_staging_allocator_` + `UsesKvClient()` + 非零 → 分配一块连续 arena | |
| [L3211-3230](../Mooncake/mooncake-store/src/client_service.cpp#L3211-L3230) | 逐切片 `CopyToHost` 到递增偏移 | 失败 → `TRANSFER_FAIL` |
| [L3231-3237](../Mooncake/mooncake-store/src/client_service.cpp#L3231-L3237) | 设备切片但分配失败（kvclient）→ `NO_AVAILABLE_HANDLE` | 无 pinned 回退 |
| [L3238-3268](../Mooncake/mooncake-store/src/client_service.cpp#L3238-L3268) | 其余情况（含 kvclient host-only）→ 原路径：host slice 透传，设备 slice 走 pinned-pool D2H | 不变 |
| [L3269-3276](../Mooncake/mooncake-store/src/client_service.cpp#L3269-L3276) | staging 失败计入 DFS 写错误 | |
| [L3287-3288](../Mooncake/mooncake-store/src/client_service.cpp#L3287-L3288) | `BatchWrite(requests)` | |
| [L3329-3331](../Mooncake/mooncake-store/src/client_service.cpp#L3329-L3331) | 释放 pinned staging | arena block 由 `arena_handles` 析构归还 |

### 4.3 `Client` 内存 API

| 位置 | 代码 | 作用 |
| --- | --- | --- |
| [`client_service.h` L796-799](../Mooncake/mooncake-store/include/client_service.h#L796-L799) | `SetDfsStagingAllocator` | 存/清 arena 分配器 |
| [`client_service.h` L800-802](../Mooncake/mooncake-store/include/client_service.h#L800-L802) | `RegisterDfsMemory` / `UnregisterDfsMemory` | 声明 |
| [`client_service.cpp` L4622-4627](../Mooncake/mooncake-store/src/client_service.cpp#L4622-L4627) | 无 backend → `NOT_SUPPORTED`；否则 `RegisterObjectMemory` | |
| [`client_service.cpp` L4629-4633](../Mooncake/mooncake-store/src/client_service.cpp#L4629-L4633) | `UnregisterObjectMemory` | |

### 4.4 `RealClient` 接线

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L1270](../Mooncake/mooncake-store/src/real_client.cpp#L1270) | `SetDfsStagingAllocator(client_buffer_allocator_)` | TE 注册本地 buffer 后 |
| [L1660-1669](../Mooncake/mooncake-store/src/real_client.cpp#L1660-L1669) | `file_storage_->Init()` 成功后注册 arena，`permanent=true` | 失败 `LOG(ERROR)` + 返回错误，setup 失败；门控 `enable_kvclient && client_buffer_allocator_` |
| [L2023](../Mooncake/mooncake-store/src/real_client.cpp#L2023) | `SetDfsStagingAllocator(nullptr)` | TE 注销前清空 |
| [L4892-4897](../Mooncake/mooncake-store/src/real_client.cpp#L4892-L4897) | `register_buffer_internal` 附带注册用户 buffer（默认 `permanent=false`） | 失败仅 `VLOG(1)`，后续写被拒 |
| [L4919-4925](../Mooncake/mooncake-store/src/real_client.cpp#L4919-L4925) | 注销用户 buffer；`NOT_SUPPORTED` 忽略，其他失败上抛 | 调用方不得释放该 buffer |

---

## 5. Master 门控

| 位置 | 代码 | 作用 |
| --- | --- | --- |
| [`master_service.h` L2070](../Mooncake/mooncake-store/include/master_service.h#L2070) | `bool use_kvclient_{false};` | 默认关闭 |
| [`master_service.cpp` L853-854](../Mooncake/mooncake-store/src/master_service.cpp#L853-L854) | `enable_dfs_ = enabled \|\| UsesKvcs() \|\| UsesKvClient()` | 门控入口 |
| [L916-928](../Mooncake/mooncake-store/src/master_service.cpp#L916-L928) | kvclient 分支：带 oplog 恢复则 `throw`；置 `use_kvclient_=true`；日志后 `return` | 不初始化 filesystem allocator |
| [L5078](../Mooncake/mooncake-store/src/master_service.cpp#L5078) | descriptor 与 KVCS 共用；`shard_idx=-1`，不 `AlignUp` | `object_size = aligned_size = value_length` |
| [L5236-5244](../Mooncake/mooncake-store/src/master_service.cpp#L5236-L5244) | `!use_kvcs_ && !use_kvclient_` 才要求 allocator | 否则 kvclient 写全被拒 |
| [L6437-6439](../Mooncake/mooncake-store/src/master_service.cpp#L6437-L6439) / [L6456-6458](../Mooncake/mooncake-store/src/master_service.cpp#L6456-L6458) | 驱逐白名单并入 `use_kvclient_` | `expected_replica_id==nullptr` 时仍拒 |
| [L3512](../Mooncake/mooncake-store/src/master_service.cpp#L3512) / [L3805](../Mooncake/mooncake-store/src/master_service.cpp#L3805) / [L4093](../Mooncake/mooncake-store/src/master_service.cpp#L4093) | 恢复门保持 KVCS-only | kvclient + oplog 启动期已拒 |

---

## 6. 测试

文件：[`kvclient_object_storage_adapter_test.cpp`](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp)，20 个用例。

| 组 | 用例（行） | 断言 |
| --- | --- | --- |
| 注册表 | `InitRegistersArenaOnce`([L192](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L192))、`WithoutArenaEveryWriteIsRejected`([L417](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L417))、`ArenaRegistrationFailureRejectsWrites`([L434](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L434)) | arena 只注册一次；无/失败 arena 时写被拒 |
| 查找 | `UnregisteredBufferIsRejected`([L222](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L222))、`StraddlingRangeIsRejected`([L242](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L242))、`MixedBatchSubmitsOnlyRegisteredEntries`([L253](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L253)) | 纯查表；跨边界拒绝；混合批只提交命中项 |
| 请求校验 | `RejectsEmptyKeyZeroLengthAndDuplicate`([L271](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L271))、`RejectsNonContiguousSegments`([L298](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L298))、`AcceptsContiguousSegments`([L310](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L310)) | 结构守卫；连续性拒绝/接受 |
| 读写 | `ReadSucceeds`([L323](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L323))、`ReadMissIsObjectNotFound`([L342](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L342))、`ExistsReturnsEntryCode`([L357](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L357))、`UninitializedBatchFailsSafely`([L379](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L379))、`WaitTimeoutKeepsArenaRegistered`([L403](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L403)) | 读回请求长度；miss 映射；未 Init 零 SDK 调用；超时不注销 |
| 外部 region | `ExternalRegionRegisteredOnceReusedAcrossBatches`([L454](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L454))、`ExternalRegistrationFailureRejectsWrites`([L498](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L498))、`UnregisteredRegionRejectsLaterWrites`([L515](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L515)) | 一次注册多次复用；注册失败；注销后拒绝 |
| 注销 | `ArenaCannotBeUnregisteredByCaller`([L481](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L481))、`FailedUnregisterKeepsRegionAndIsRetryable`([L533](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L533))、`DestructorUnregistersArena`([L557](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L557)) | permanent 不可注销；失败保留且可重试；析构批量注销后 `Shutdown` |

构建：`tests/CMakeLists.txt` [L504-509](../Mooncake/mooncake-store/tests/CMakeLists.txt#L504-L509) 用 `if(MOONCAKE_KVCLIENT_SDK_FOUND)` 包裹，只链 `Mooncake::kvclient`（`mooncake_store` 为 PRIVATE 链接，include 目录不传播）。

---

## 7. 未决风险

| 风险 | 现状 |
| --- | --- |
| **短读无法检测** | `GetBatch` 成功项一律返回请求长度；SDK 不暴露实传字节数，截断只能靠上层 checksum |
| **注销失败残留** | `Region` 保留可重试；最终由适配器析构兜底 |
| **长度校验缺失** | `region.size` 直接取 value 长度，本层不校验 SDK 的长度对齐/上限 |
| **端到端写依赖显式 `dfs_replica_num=1`** | PR2 不改 `AttachHostId`（PR3），否则只写内存副本 |
| **`EvictDiskReplica` / `BatchEvictDiskReplica` 的 DFS 分支不可用** | 传 `nullptr`，DFS 仍被拒；PR2 只验证 `EvictDiskReplicaIfCurrent` |
| **`CheckHealth` 未实现** | `MOONCAKE_DISTRIBUTED_HEALTH_CHECK=1` 时 Init 失败 |
| **GPU 写无 pinned 回退** | kvclient 设备切片无法 staging 到 arena 时直接 `NO_AVAILABLE_HANDLE` |
