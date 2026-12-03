# Mooncake + KVClient L3 接入（Kvcs）— PR2 逐行代码解读

版本：v2.1　日期：2026-12-03
分支 `pr2-on-feat`，HEAD `3a64f2f7`。行号指向当前工作区。

---

## 0. 改动总览

| # | 文件 | +/− | 内容 |
| --- | --- | --- | --- |
| 1 | [`kvclient_object_storage_adapter.h`](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h) | +18/−4 | `Region` 注册表；注册/注销/查找声明 |
| 2 | [`kvclient_object_storage_adapter.cpp`](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp) | +323/−50 | 数据面 + 注册表实现 |
| 3 | [`object_storage_adapter.h`](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h) | +12/−0 | `RegisterMemory` / `UnregisterMemory` 默认 `NOT_SUPPORTED` |
| 4 | [`distributed_storage_backend.h`](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h) | +12/−0 | 转发到适配器 |
| 5 | [`client_service.h`](../Mooncake/mooncake-store/include/client_service.h) | +9/−0 | staging allocator；`RegisterDfsMemory` / `UnregisterDfsMemory` |
| 6 | [`client_service.cpp`](../Mooncake/mooncake-store/src/client_service.cpp) | +87/−25 | `WriteDfsReplicas` arena staging + 转发 |
| 7 | [`real_client.cpp`](../Mooncake/mooncake-store/src/real_client.cpp) | +25/−0 | arena 注册；用户 buffer 附带注册/注销 |
| 8 | [`master_service.cpp`](../Mooncake/mooncake-store/src/master_service.cpp) | +4/−7 | kvclient 门控 + 驱逐白名单 |
| 9 | [`kvclient_adapter_factory.h`](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h) | +1/−2 | 仅删注释 |
| 10 | [`src/CMakeLists.txt`](../Mooncake/mooncake-store/src/CMakeLists.txt) | +2/−5 | 仅删注释 |
| 11 | [`storage_backend.cpp`](../Mooncake/mooncake-store/src/storage_backend.cpp) | +1/−2 | 格式 |
| 12 | [`tests/CMakeLists.txt`](../Mooncake/mooncake-store/tests/CMakeLists.txt) | +8/−0 | 新增测试目标 |
| 13 | [`kvclient_object_storage_adapter_test.cpp`](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp) | +277/−0 | 5 个用例 |

共 13 个文件。行号指向工作区（PR1 文档锚定提交版）。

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
| [L65-66](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L65-L66) | `FindHandle(ptr, size) const` | 查注册表 |
| [L72-73](../Mooncake/mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h#L72-L73) | `regions_mutex_` / `regions_` | 注册表 |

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

### 3.2 错误映射（L96-156）

`ToErrorCode`（[L96-156](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L96-L156)）：

| `StatusCode` | `ErrorCode` |
| --- | --- |
| `TIMEOUT` / `CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `NOT_FOUND` / `NOT_INITIALIZED` / `CONNECTION_ERROR` / `BUFFER_NOT_REGISTERED` / `RESOURCE_BUSY` / `CQE_RESOURCE_BUSY` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_WRITE_FAULT` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_DELETE_FAILED` / `ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `ENTRY_NO_RETRY_ADVISED` | `INTERNAL_ERROR` |
| `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` / `CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| 其余 / `default` | `INTERNAL_ERROR` |

`NOT_FOUND` 是路由错误而非对象不存在，映射成 `OBJECT_NOT_FOUND` 会让读路径驱逐活副本（[L106-108](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L106-L108)）。

写侧 `to_error` 是 `PutBatch` 内的局部 lambda（[L324-333](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L324-L333)）：

| `StatusCode` | `ErrorCode` |
| --- | --- |
| `CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` | `FILE_WRITE_FAIL` |
| 其余 | 委托 `ToErrorCode` |

| 调用点 | 映射 |
| --- | --- |
| `PutBatch` 提交失败、终态逐项 | `to_error` |
| `GetBatch` / `DeleteBatch` / `Exists` | `ToErrorCode` |

### 3.3 `waitForCompletion`（L158-183）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L162](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L162) | `Wait(task_id, 0, result)` | 同步等待；超时由 SDK 决定 |
| [L163-165](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L163-L165) | `code = wait_status.ok() ? result.status.code : wait_status.code` | 统一 task 级状态 |
| [L168-177](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L168-L177) | `OK` / `PARTIAL_FAILED`：条数一致则用 SDK 逐项结果 | 条数不符时每项填 `INTERNAL_ERROR` |
| [L179-182](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L179-L182) | 其他 task 状态：每项填 task 状态 | 超时/取消无逐项结果 |

`PARTIAL_FAILED` 是终态：读 miss 仍携带可信的逐项结果。

### 3.4 `FindHandle`（L185-196）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L187](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L187) | `ptr` → `uintptr_t` | 地址运算 |
| [L188](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L188) | 加锁遍历 `regions_` | |
| [L190-191](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L190-L191) | `offset = addr - base; offset <= region.size && size <= region.size - offset` | 包含判断 |
| [L195](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L195) | 未命中 → `INVALID_PARAMS` | 纯查表 |

### 3.5 `RegisterMemory`（L198-225）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L200-204](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L200-L205) | 未 Init / 无 client → `DFS_SERVICE_UNAVAILABLE`；`ptr==nullptr` / `size==0` → `INVALID_PARAMS` | |
| [L206-210](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L206-L210) | 设备指针 → `NOT_SUPPORTED` | 只收 host 内存 |
| [L212-213](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L212-L213) | `MemoryRegion{HOST, ptr, size, -1, -1}` | 注册调用方内存本身 |
| [L215](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L215) | `RegisterRegions(regions, registered)` | 单次 |
| [L218-221](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L218-L221) | `!ok()` / `size!=1` / `handle==kInvalidMRHandle` → `DFS_SERVICE_UNAVAILABLE` | 空视图返回 OK 但 0 条 |
| [L222-223](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L222-L223) | 加锁 `push_back({addr, size, handle, permanent})` | |

### 3.6 `UnregisterMemory`（L227-257）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L229-231](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L229-L231) | 无 client / `nullptr` → `INVALID_PARAMS` | |
| [L233-242](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L233-L242) | 找 `!permanent && base==ptr` | 未找到 → 成功（幂等 no-op） |
| [L243](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L243) | `UnregisterRegions({handle})` | 先调 SDK |
| [L244-250](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L244-L250) | 失败 → `LOG(ERROR)` + `DFS_SERVICE_UNAVAILABLE` | `Region` 保留；调用方不得释放/重映射 |
| [L251-255](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L251-L255) | 成功后按 `handle` 删表 | |

### 3.7 析构（L41-59）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L42](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L42) | 无 client → 返回 | |
| [L43-47](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L43-L47) | 锁内移出全部 `Region` | |
| [L48-50](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L48-L50) | 收集 `handle` | |
| [L51-57](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L51-L57) | 一次 `UnregisterRegions`；失败 `LOG(WARNING)` | 覆盖 permanent |
| [L58](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L58) | `Shutdown()` | |

### 3.8 `Delete` / `DeleteBatch`（L259-298）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L259-265](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L259-L265) | `Delete` → 单元素 `DeleteBatch`，取首项 | 空结果防御 |
| [L269-271](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L269-L271) | 未 Init → 全批 `DFS_SERVICE_UNAVAILABLE` | |
| [L272](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L272) | 空批 → `{}` | |
| [L276-278](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L276-L278) | 任一空 key → **整批** `INVALID_PARAMS` | 因此无需 `indices` |
| [L279](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L279) | `CacheKey::FromString` | |
| [L282-284](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L282-L284) | `DeleteAsync`；提交失败 → 整批 `ToErrorCode` | |
| [L286](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L286) | `waitForCompletion(task_id, keys.size())` | |
| [L287-296](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L287-L296) | 每项：`ok()` 或 `CQE_KEY_NOT_EXIST` → 成功 | 删不存在的键视为成功 |

### 3.9 `Put` / `PutV` / `PutBatch`（L300-414）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L302](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L302) | `iovec{const_cast<char*>(data.data()), data.size()}` | `span` → 单 iovec |
| [L303](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L303) | → `PutV` | |
| [L308](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L308) | `PutBatch({{logical_key, iov, iovcnt}})` | 单元素 batch |
| [L309-310](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L309-L310) | 空结果防御 → 取首项 | |

`PutBatch`：

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L316](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L316) | `results(requests.size())` | 一请求一结果，真值默认成功 |
| [L317-322](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L317-L322) | 未 Init → 全批 `DFS_SERVICE_UNAVAILABLE` | |
| [L324-333](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L324-L333) | 局部 lambda `to_error` | 写侧覆盖映射 |
| [L335](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L335) | `std::set<std::string> seen` | 同批 key 去重 |
| [L336-339](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L336-L339) | `entries` / `indices` + `reserve` | |
| [L341-345](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L341-L345) | 空 key / `iov==nullptr` / `iovcnt<=0` → `INVALID_PARAMS` | |
| [L347-350](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L347-L350) | 重复 key → `INVALID_PARAMS` | 只查不插 |
| [L355-356](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L355-L356) | `base = iov[0].iov_base` | |
| [L359-371](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L359-L371) | 逐段：空指针 / 零长 / `size_t` 回绕 / `iov_base != base+total` → 非法 | 连续性校验；SDK 每 entry 只读一段连续区间 |
| [L372-375](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L372-L375) | 非法或 `total==0` → `INVALID_PARAMS` | |
| [L376-380](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L376-L380) | `FindHandle(iov[0].iov_base, total)`；未命中 → 该项错误 | 不注册 |
| [L381](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L381) | 完全受理后才 `seen.insert` | 被拒项不占用 key |
| [L383-393](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L383-L393) | `KVBuffer{FromString, {HOST,base,total,-1,-1}, handle, offset=0, mrKey=nullopt}`；`entries` / `indices` 平行追加 | |
| [L396-399](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L396-L399) | `if (!entries.empty())` → `StoreAsync(entries, task_id)` | 直接写，不预删 |
| [L399-402](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L399-L402) | 提交失败 → 仅参与项 `to_error` | 守卫错误保持不变 |
| [L404-410](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L404-L410) | `waitForCompletion` → 逐项 `ok()` / `to_error` | |
| [L413](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L413) | 返回 `results` | 无 try/catch，无注销 |

### 3.10 `Get` / `GetBatch`（L416-484）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L418-420](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L418-L420) | `Get` → 单元素 `GetBatch`，取首项 | 空结果防御 |
| [L427-432](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L427-L432) | 未 Init → 全批 `DFS_SERVICE_UNAVAILABLE` | |
| [L434-437](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L434-L437) | `entries` / `indices` + `reserve` | 无 `seen`：同 key 可重复读 |
| [L438-443](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L438-L443) | 空 key / `buffer==nullptr` / `size==0` → `INVALID_PARAMS` | 单段连续，无需连续性循环 |
| [L444-448](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L444-L448) | `FindHandle(buffer, size)`；未命中 → 该项错误 | |
| [L450-459](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L450-L459) | `KVBuffer` + `entries` / `indices` | |
| [L462-464](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L462-L464) | `LoadAsync(entries, task_id)` | |
| [L465-468](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L465-L468) | 提交失败 → 参与项 `ToErrorCode` | |
| [L471-480](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L471-L480) | 逐项：`ok()` → `requests[index].size`；否则 `ToErrorCode` | SDK 不暴露实传字节数 |
| [L483](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L483) | 返回 `results` | |

### 3.11 `Exists` / `ListKeys`（L486-518）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L488-490](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L488-L490) | 未 Init → `DFS_SERVICE_UNAVAILABLE` | |
| [L491-493](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L491-L493) | 空 key → `INVALID_PARAMS` | 空串哈希仍合法，必须显式拒绝 |
| [L495-498](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L495-L498) | `QueryAsync`；提交失败 → `ToErrorCode` | 查询不注册 buffer |
| [L502](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L502) | `waitForCompletion` | miss 的 `PARTIAL_FAILED` 仍可信 |
| [L505-512](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L505-L512) | `ENTRY_KEY_EXIST` → `true`；`ENTRY_KEY_NOT_EXIST` → `false`；`default` → `ToErrorCode` | 两种结果都是 Error 状态，不能靠 `ok()` |
| [L515-518](../Mooncake/mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp#L515-L518) | `ListKeys` → `NOT_SUPPORTED` | SDK 无枚举接口 |

---

## 4. 上层接线

### 4.1 基类与 backend

| 位置 | 代码 | 作用 |
| --- | --- | --- |
| [`object_storage_adapter.h` L136-146](../Mooncake/mooncake-store/include/storage/distributed/object_storage_adapter.h#L136-L146) | `RegisterMemory` / `UnregisterMemory` 默认 `NOT_SUPPORTED` | 非 kvclient 适配器无需实现 |
| [`distributed_storage_backend.h` L88-98](../Mooncake/mooncake-store/include/storage/distributed/distributed_storage_backend.h#L88-L98) | `RegisterObjectMemory` / `UnregisterObjectMemory` | 无适配器 → `NOT_SUPPORTED`，否则转发 |

### 4.2 `Client::WriteDfsReplicas`（L3064-3262）

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L3068-3074](../Mooncake/mooncake-store/src/client_service.cpp#L3068-L3074) | 尺寸不符 → 全 `INVALID_PARAMS`；空 → `{}` | |
| [L3075-3084](../Mooncake/mooncake-store/src/client_service.cpp#L3075-L3084) | 无 backend → 全 `DFS_SERVICE_UNAVAILABLE` | |
| [L3093-3094](../Mooncake/mooncake-store/src/client_service.cpp#L3093-L3094) | `staging_buffers` / `arena_handles` 函数级声明 | 生命周期覆盖 `BatchWrite` |
| [L3121-3130](../Mooncake/mooncake-store/src/client_service.cpp#L3121-L3130) | 预扫 `total_bytes`、`has_device_slice` | |
| [L3133-3138](../Mooncake/mooncake-store/src/client_service.cpp#L3133-L3138) | 设备切片 + `dfs_staging_allocator_` + `UsesKvClient()` + 非零 → 分配一块连续 arena | 每个 key 一块 |
| [L3140-3159](../Mooncake/mooncake-store/src/client_service.cpp#L3140-L3159) | 逐切片 `CopyToHost` 到递增偏移 | 失败 → `TRANSFER_FAIL` |
| [L3160-3166](../Mooncake/mooncake-store/src/client_service.cpp#L3160-L3166) | 设备切片但分配失败（kvclient）→ `NO_AVAILABLE_HANDLE` | 无 pinned 回退 |
| [L3167-3197](../Mooncake/mooncake-store/src/client_service.cpp#L3167-L3197) | 其余情况（含 kvclient host-only）→ 原路径：host slice 透传，设备 slice 走 pinned-pool D2H | 不变 |
| [L3198-3205](../Mooncake/mooncake-store/src/client_service.cpp#L3198-L3205) | staging 失败计入 DFS 写错误 | |
| [L3216-3217](../Mooncake/mooncake-store/src/client_service.cpp#L3216-L3217) | `BatchWrite(requests)` | |
| [L3258-3260](../Mooncake/mooncake-store/src/client_service.cpp#L3258-L3260) | 释放 pinned staging | arena block 由 `arena_handles` 析构归还 |

### 4.3 `Client` 内存 API

| 位置 | 代码 | 作用 |
| --- | --- | --- |
| [`client_service.h` L796-799](../Mooncake/mooncake-store/include/client_service.h#L796-L799) | `SetDfsStagingAllocator` | 存/清 arena 分配器 |
| [`client_service.h` L800-802](../Mooncake/mooncake-store/include/client_service.h#L800-L802) | `RegisterDfsMemory` / `UnregisterDfsMemory` | 声明 |
| [`client_service.cpp` L4557-4562](../Mooncake/mooncake-store/src/client_service.cpp#L4557-L4562) | 无 backend → `NOT_SUPPORTED`；否则 `RegisterObjectMemory` | |
| [`client_service.cpp` L4564-4568](../Mooncake/mooncake-store/src/client_service.cpp#L4564-L4568) | `UnregisterObjectMemory` | |

### 4.4 `RealClient` 接线

| 行 | 代码 | 作用 |
| --- | --- | --- |
| [L1271](../Mooncake/mooncake-store/src/real_client.cpp#L1271) | `SetDfsStagingAllocator(client_buffer_allocator_)` | TE 注册本地 buffer 后 |
| [L1655-1670](../Mooncake/mooncake-store/src/real_client.cpp#L1655-L1670) | `file_storage_->Init()` 成功后注册 arena，`permanent=true` | 失败 `LOG(ERROR)` + 返回错误；门控 `enable_kvclient && client_buffer_allocator_` |
| [L2022-2026](../Mooncake/mooncake-store/src/real_client.cpp#L2022-L2026) | `SetDfsStagingAllocator(nullptr)` | TE 注销前清空 |
| [L4895-4900](../Mooncake/mooncake-store/src/real_client.cpp#L4895-L4900) | `register_buffer_internal` 附带注册用户 buffer（`permanent=false`） | 失败仅 `VLOG(1)`，后续写被拒 |
| [L4922-4928](../Mooncake/mooncake-store/src/real_client.cpp#L4922-L4928) | 注销用户 buffer；`NOT_SUPPORTED` 忽略，其他失败上抛 | 调用方不得释放该 buffer |

---

## 5. Master 门控

| 位置 | 代码 | 作用 |
| --- | --- | --- |
| [`master_service.h` L2089](../Mooncake/mooncake-store/include/master_service.h#L2089) | `bool use_kvclient_{false};` | 默认关闭 |
| [`master_service.cpp` L844-845](../Mooncake/mooncake-store/src/master_service.cpp#L844-L845) | `enable_dfs_ = enabled \|\| UsesKvcs() \|\| UsesKvClient()` | 门控入口 |
| [L907-919](../Mooncake/mooncake-store/src/master_service.cpp#L907-L919) | kvclient 分支：带 oplog 恢复则 `throw`；置 `use_kvclient_=true`；日志后 `return` | 不初始化 filesystem allocator |
| [L5059-5063](../Mooncake/mooncake-store/src/master_service.cpp#L5059-L5063) | descriptor 与 KVCS 共用；`shard_idx=-1`，不 `AlignUp` | `object_size = aligned_size = value_length` |
| [L5223-5226](../Mooncake/mooncake-store/src/master_service.cpp#L5223-L5226) | `!use_kvcs_ && !use_kvclient_` 才要求 allocator | |
| [L6424-6426](../Mooncake/mooncake-store/src/master_service.cpp#L6424-L6426) / [L6443-6445](../Mooncake/mooncake-store/src/master_service.cpp#L6443-L6445) | 驱逐白名单并入 `use_kvclient_` | `expected_replica_id==nullptr` 时仍拒 |
| [L3510](../Mooncake/mooncake-store/src/master_service.cpp#L3510) / [L3793](../Mooncake/mooncake-store/src/master_service.cpp#L3793) / [L4081](../Mooncake/mooncake-store/src/master_service.cpp#L4081) | 恢复门保持 KVCS-only | kvclient + oplog 启动期已拒 |

---

## 6. 测试

文件：[`kvclient_object_storage_adapter_test.cpp`](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp)，5 个用例。

| 用例（行） | 断言 |
| --- | --- |
| `ArenaRegisteredOnceAndReusedByPut`([L171](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L171)) | arena 只注册一次；两个 Put 复用同一 handle；无 `mrKey` |
| `UnregisteredRangeIsRejected`([L194](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L194)) | 未注册/跨边界 → `INVALID_PARAMS`；零 Store/Load/Register |
| `MixedBatchSubmitsOnlyRegisteredEntries`([L217](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L217)) | 混合批只提交命中项 |
| `ExternalRegionLifecycle`([L231](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L231)) | 外部 region 注册一次、多次复用；注销后写被拒 |
| `ArenaIsPermanentAndUnregisterFailureIsRetryable`([L252](../Mooncake/mooncake-store/tests/kvclient_object_storage_adapter_test.cpp#L252)) | permanent 不可注销；失败保留 `Region` 且可重试 |

构建：`tests/CMakeLists.txt` [L501-505](../Mooncake/mooncake-store/tests/CMakeLists.txt#L501-L505) 用 `if(MOONCAKE_KVCLIENT_SDK_FOUND)` 包裹，只链 `Mooncake::kvclient`（`mooncake_store` 为 PRIVATE 链接，include 目录不传播）。

---

## 7. 未决风险

| 风险 | 现状 |
| --- | --- |
| **短读无法检测** | `GetBatch` 成功项一律返回请求长度；SDK 不暴露实传字节数，截断只能靠上层 checksum |
| **注销失败残留** | `Region` 保留可重试；最终由适配器析构兜底 |
| **长度校验缺失** | `region.size` 直接取 value 长度，本层不校验 SDK 的长度对齐/上限 |
| **端到端写** | `AttachHostId` 在 kvclient 下已夹 `dfs_replica_num = 1`（`client_service.cpp:554-560`），调用方无需显式传 |
| **`EvictDiskReplica` / `BatchEvictDiskReplica` 的 DFS 分支不可用** | 传 `nullptr`，DFS 仍被拒；PR2 只验证 `EvictDiskReplicaIfCurrent` |
| **`CheckHealth` 未实现** | `MOONCAKE_DISTRIBUTED_HEALTH_CHECK=1` 时 Init 失败 |
| **GPU 写无 pinned 回退** | kvclient 设备切片无法 staging 到 arena 时直接 `NO_AVAILABLE_HANDLE` |
