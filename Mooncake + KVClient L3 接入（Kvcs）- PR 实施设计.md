# Mooncake + KVClient L3 接入（Kvcs）— 三个 PR 的实施设计

> **历史归档，已被 v3 取代。** 本文保留设计期原貌，图表与描述不反映当前代码。以 `Mooncake + KVClient L3 接入（Kvcs）- v3.md` 为准。

版本：v1.5　更新日期：2026-11-19
对应设计文档：`Mooncake + KVClient L3 接入（Kvcs）- v3.md` v4.10
代码核对基线：`Mooncake` main `46c5eca8`

本文把落地工作拆成三个 PR，每个 PR 给出类图、流程图、时序图与关键伪代码。三个 PR 按顺序合入，合并后仓库始终可构建。

| PR | 模块 | 标题 | 依赖 | 预算 |
| --- | --- | --- | --- | --- |
| 1 | M1 配置构建 + 适配器控制面 | `[Store] Add kvclient backend wiring and adapter control plane` | 无 | 495 |
| 2 | M2 适配器数据面 + Master | `[Store] Implement kvclient batch data path and master gates` | PR1 | 490 |
| 3 | M3 Client 集成 + 测试 | `[Store] Adopt value-first delete for KVClient and add adapter tests` | PR2 | 460 |

---

## PR1：配置构建 + 适配器控制面

### 1.1 目标

让 `fs_adapter_type=kvclient` 在运行时可达：配置能解析、工厂能创建适配器、FileStorage/RealClient 能注入 DFS 后端、SDK 缺失失败。适配器只落地控制面（`Init`、等待、错误映射、删除），读写方法以 `NOT_SUPPORTED` 占位，PR2 替换。

### 1.2 改动文件

| 文件 | 改动 |
| --- | --- |
| `mooncake-common/include/environment_variables.h` | 新增 `KvClientEnvironmentVariables`（仅 `MOONCAKE_KVCLIENT_CONFIG`） |
| `include/storage/distributed/kvclient/kvclient_config.h` | 新增，header-only：`KvClientAdapterConfig { std::string config_path; }`、`FromEnvironment()`、`Validate()` |
| `include/storage/distributed/kvclient/kvclient_adapter_factory.h` | 新增，厂商无关工厂声明 |
| `include/storage/distributed/kvclient/kvclient_object_storage_adapter.h` | 新增，类定义（`kKvClientAdapterName`、注入构造、全部纯虚 override；数据方法占位；含 `Completion` 与 `waitForCompletion`，删除路径依赖它） |
| `src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp` | 新增，控制面实现（`Init`、`Delete`、`DeleteBatch`、私有 `MakeCacheKey` 编码）+ 数据方法 NOT_SUPPORTED 占位 + 工厂实现 |
| `include/config/distributed_storage_config.h`、`src/config/distributed_storage_config.cpp` | `UsesKvClient()`、`Validate()` 分支、`UsesObjectStorage()` 列表 |
| `src/config/file_storage_config.cpp` | `Validate()` 跳过本地目录校验 |
| `include/storage/distributed/distributed_storage_backend.h` | 新增 `UsesKvClient()` |
| `src/storage_backend.cpp` | 工厂新增 `UsesKvClient()` 分支 |
| `src/file_storage.cpp` | `enable_dfs` 加入 `UsesKvClient()` |
| `src/real_client.cpp` | 新增 `enable_kvclient`；构造条件与 `kDistributed` 强制均加入 |
| `src/CMakeLists.txt` | pkg-config / `find_path`+`find_library` 检测、条件源、define/link（具体落点见 1.6.6） |
| `tests/distributed_storage_config_test.cpp` | 新增 kvclient 解析、校验、allocator 与 SDK 缺失工厂用例 |
| `tests/CMakeLists.txt` | SDK 缺失时给配置测试定义 `MOONCAKE_KVCLIENT_TEST_NO_SDK=1` |

### 1.3 类图

```mermaid
classDiagram
    direction TB

    class KvClientAdapterConfig {
        +string config_path
        +FromEnvironment()$
        +Validate() bool
    }

    class Completion["Completion（私有嵌套）"] {
        +bool terminal
        +vector~Status~ entryStatus
    }

    class KvClientObjectStorageAdapter {
        -KvClientAdapterConfig config_
        -unique_ptr~KvClient~ kv_client_
        -bool initialized_
        +KvClientObjectStorageAdapter(config)
        +KvClientObjectStorageAdapter(config, client)
        +~KvClientObjectStorageAdapter()
        +Init() expected
        +GetName() char*
        +Exists(key) expected
        +ListKeys() expected
        +Delete(key) expected
        +DeleteBatch(keys) results
        -MakeCacheKey(key) BinaryKey
        -waitForCompletion(task_id, count) Completion
        +Put(key, data) expected
        +PutV(key, iov, iovcnt) expected
        +PutBatch(requests) results
        +Get(key, buf, len) expected
        +GetBatch(requests) results
        -ToErrorCode(status) ErrorCode$
    }

    KvClientObjectStorageAdapter ..> Completion : 返回

    class SdkKvClient["kv::KvClient"] {
        +Init(cfg)
        +StoreAsync(...)
        +LoadAsync(...)
        +DeleteAsync(...)
        +QueryAsync(...)
        +Wait(task_id, timeout, result)
        +RegisterRegions(...)
        +UnregisterRegions(...)
        +Shutdown()
    }

    class Factory["CreateKvClientObjectStorageAdapter()"] {
        +returns expected~ObjectStorageAdapter~
    }

    KvClientObjectStorageAdapter *-- SdkKvClient : 持有
    KvClientObjectStorageAdapter ..> KvClientAdapterConfig : 读取
    Factory ..> KvClientObjectStorageAdapter : 创建（SDK 存在）
```

> 数据面只有 batch 一条路径：`Put` / `PutV` / `Get` 都只是把单条请求包装成 `PutBatch` / `GetBatch` 调用，不单独实现 I/O；`Delete` 同样只是 `DeleteBatch` 的单条包装。PR1 实现 `Delete` 与 `DeleteBatch`（控制面删除），`Put` / `PutV` / `PutBatch` / `Get` / `GetBatch` 以 `NOT_SUPPORTED` 占位。PR2 把 `PutBatch` / `GetBatch` 变成真实数据路径，并实现 `Exists`；`Put` / `PutV` 按 KVCS 结构改为 `Put` → `PutV` → `PutBatch` 的包装，`Get` 保持 `NOT_SUPPORTED`（读路径在步骤 6）。`GetName()` 的真实签名是 `const char* GetName() const override`，不是 `char*`；适配器头必须 override `object_storage_adapter.h` 的全部纯虚函数（`Put` / `PutV` / `Get` / `Exists` / `Delete` / `ListKeys` / `Init` / `GetName`），并声明析构 `~KvClientObjectStorageAdapter() override`，否则类保持抽象、`make_unique` 无法编译。
>
> **PR2 实现注意**：`Completion` 是 PR1 已存在的类内私有嵌套类型，图中仅示意，PR2 **不要**重新声明；PR2 不再有 `BufferPlan`。buffer 注册由适配器新增的两个私有成员函数 `RegisterBuffers` / `UnregisterBuffers` 在每次 batch 调用内完成，不修改请求结构或上层接口。

### 1.4 流程图

```mermaid
flowchart TB
    ENV["环境变量：MOONCAKE_KVCLIENT_*"] --> CFG["KvClientAdapterConfig::FromEnvironment()"]
    CFG --> VAL{"Validate()"}
    VAL -->|失败| ERR1["工厂返回 INVALID_PARAMS"]
    VAL -->|通过| FOUND{"CMake: MOONCAKE_KVCLIENT_SDK_FOUND?"}
    FOUND -->|否| STUB["storage_backend.cpp 的 #else 分支<br/>直接返回 NOT_SUPPORTED（不编适配器 TU）"]
    FOUND -->|是| CREATE["make_unique<KvClientObjectStorageAdapter>(cfg)"]
    CREATE --> BACKEND["DistributedStorageBackend(cfg, dcfg, nullptr, adapter)"]
    BACKEND --> INJECT["FileStorage 构造：SetDfsStorageBackend(backend)<br/>enable_dfs = !UsesObjectStorage() || UsesKvcs() || UsesKvClient()"]
    INJECT --> INIT["FileStorage::Init → Backend::Init → Adapter::Init"]
    INIT --> OK["后端可用；读写方法暂 NOT_SUPPORTED"]
```

### 1.5 时序图

```mermaid
sequenceDiagram
    autonumber
    participant RC as RealClient
    participant FS as FileStorage
    participant F as CreateStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant BE as DistributedStorageBackend
    participant SDK as kv::KvClient
    participant C as Client

    RC->>FS: 构造（UsesKvClient 强制 kDistributed）
    FS->>F: CreateStorageBackend(config)
    F->>F: DistributedStorageConfig::Validate()
    F->>AD: CreateKvClientObjectStorageAdapter()
    AD->>AD: KvClientAdapterConfig::FromEnvironment().Validate()
    F->>BE: DistributedStorageBackend(cfg, dcfg, nullptr, adapter)
    F-->>FS: backend
    FS->>C: SetDfsStorageBackend(backend)
    RC->>FS: Init()
    FS->>BE: Init()
    BE->>AD: Init()
    AD->>AD: kv::CreateKvClient()
    AD->>AD: KvClientConfig::LoadFromFile(path, cfg)
    AD->>AD: cfg.keyResolution = {}（强制 GENERIC）
    AD->>AD: cfg.useBatchIoForSingleKey = true（强制批量协议）
    AD->>SDK: Init(cfg)
    SDK-->>AD: Status
    AD-->>BE: OK
    BE-->>FS: OK
```

### 1.6 伪代码

#### 1.6.1 配置

```cpp
// mooncake-common/include/environment_variables.h
struct KvClientEnvironmentVariables {
    MC_DEFINE_ENV_VAR(std::string, MOONCAKE_KVCLIENT_CONFIG);
};

// kvclient_config.h（header-only，不包含 SDK 头）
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

> PR1 的配置只保留 `config_path`；请求参数与超时由 KvClient SDK 负责，适配器不做数值校验。

#### 1.6.2 key 编码（适配器私有方法）

编码逻辑只存在于 `KvClientObjectStorageAdapter::MakeCacheKey`，不单独建头文件：

```cpp
// kvclient_object_storage_adapter.cpp（匿名命名空间）
inline constexpr uint64_t kKvClientHashSeed = 5381;   // 与 SDK key_resolver 一致

kv::BinaryKey KvClientObjectStorageAdapter::MakeCacheKey(
    std::string_view logical_key) const {
    uint64_t hash =
        XXH64(logical_key.data(), logical_key.size(), kKvClientHashSeed);
    if (hash == 0) hash = kKvClientHashSeed;   // 全零映射为非零常量
    kv::BinaryKey key{};
    // 显式小端逐字节写入，与 SDK key_resolver 的打包方式一致；
    // 不用 memcpy（主机字节序），否则大小端客户端会得到不同的 CacheKey。
    for (size_t i = 0; i < sizeof(hash); ++i)
        key[i] = static_cast<std::byte>(hash >> (8 * i));
    return key;
}
```

> 三个 wire 值必须同时固定：seed `5381`、`hash == 0` 的替代值 `5381`（不是 `1`）、以及小端字节序。SDK 的 `key_resolver` 对 string key 使用 `XXH64(..., 5381)` 后逐字节取低 8 位，见 `kv_semantics/src/client/key_resolver.cc:51-55`；Mooncake 只传 `CacheKey::FromBytes`，不走 SDK 的 string 路径。

#### 1.6.3 工厂与 SDK 缺失分支

```cpp
// kvclient_adapter_factory.h（厂商无关）
tl::expected<std::unique_ptr<ObjectStorageAdapter>, ErrorCode>
CreateKvClientObjectStorageAdapter();

// storage_backend.cpp（工厂分支；SDK 缺失时不引用任何 SDK 符号）
// 只允许包含厂商无关的 kvclient_adapter_factory.h；不得包含适配器头或 key codec。
#if defined(MOONCAKE_HAVE_KVCLIENT_SDK)
#include "storage/distributed/kvclient/kvclient_adapter_factory.h"
#endif
...
// 接在既有 UsesKvcs() 分支之后；object_storage_adapter 变量在分支前已声明。
} else if (distributed_config.UsesKvClient()) {
#ifdef MOONCAKE_HAVE_KVCLIENT_SDK
    auto adapter = CreateKvClientObjectStorageAdapter();
    if (!adapter) return tl::make_unexpected(adapter.error());
    object_storage_adapter = std::move(*adapter);
#else
    LOG(ERROR) << "KVClient SDK not built in; kvclient backend unavailable";
    return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
#endif
}

// 与既有分支共用收尾：工厂返回的是 ObjectStorageAdapter，
// 必须包装进 DistributedStorageBackend；不能直接 return 工厂结果。
return std::make_shared<DistributedStorageBackend>(
    config, distributed_config, std::move(fs_adapter),
    std::move(object_storage_adapter));

// kvclient_object_storage_adapter.cpp（SDK 存在时才参与编译）
tl::expected<std::unique_ptr<ObjectStorageAdapter>, ErrorCode>
CreateKvClientObjectStorageAdapter() {
    auto config = KvClientAdapterConfig::FromEnvironment();
    if (!config) return tl::make_unexpected(config.error());
    return std::make_unique<KvClientObjectStorageAdapter>(*config);
}
```

#### 1.6.4 控制面

适配器头必须声明名称常量、注入构造、析构，并 override 全部纯虚函数：

```cpp
inline constexpr char kKvClientAdapterName[] = "kvclient";
```

`Init` 的关键是**把 client 创建到局部变量，成功后才写入成员**。SDK `Init` 非幂等（第二次调用返回 `RESOURCE_BUSY`），因此每次重试都必须重新执行配置加载与校验，任何失败路径都不能留下"非空但未初始化"的 `kv_client_`。

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Init() {
    if (initialized_) return {};
    if (!config_.Validate()) return tl::make_unexpected(ErrorCode::INVALID_PARAMS);

    // 注入构造已提供 client（测试缝）：只校验适配器配置，跳过 SDK 级初始化。
    if (kv_client_) {
        initialized_ = true;
        return {};
    }

    auto client = kv::CreateKvClient();      // 先建到局部变量，成功后才赋值
    if (!client) return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

    kv::KvClientConfig cfg;
    if (!kv::KvClientConfig::LoadFromFile(config_.config_path, cfg).ok())
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    cfg.keyResolution = {};                  // 强制 GENERIC
    // 单条读写也必须走批量协议：非批量 LOAD/STORE 路径只返回 CQE 状态、没有
    // per-entry result buffer，数据面无法区分「对象不存在」与一般失败。
    // 只影响 LoadAsync / StoreAsync（提交 8af2fc10，PR1 上无行为变化）。
    cfg.useBatchIoForSingleKey = true;
    // Init 非幂等；局部 client 只在成功后提交，重试会从新的 client 开始。
    if (!client->Init(cfg).ok())
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

    kv_client_ = std::move(client);          // 仅在此处提交，失败不会污染成员
    initialized_ = true;
    LOG(INFO) << "KVClient adapter initialized";
    return {};
}

KvClientObjectStorageAdapter::~KvClientObjectStorageAdapter() {
    // 没有独立的 Shutdown()：先停止受理，再由 SDK 排空 pending task。
    if (kv_client_) kv_client_->Shutdown();
}

ErrorCode KvClientObjectStorageAdapter::ToErrorCode(const kv::Status& s) {
    using kv::StatusCode;
    switch (s.code) {
        case StatusCode::OK: return ErrorCode::OK;
        case StatusCode::TIMEOUT:
        case StatusCode::CQE_IO_TIMEOUT: return ErrorCode::RPC_TIMEOUT;
        case StatusCode::IN_PROGRESS:
        case StatusCode::CANCELED: return ErrorCode::INTERNAL_ERROR;

        // 对象 miss：只有 entry 级 key-not-found 才是 OBJECT_NOT_FOUND。
        case StatusCode::CQE_KEY_NOT_EXIST:
        case StatusCode::ENTRY_KEY_NOT_FOUND:
        case StatusCode::ENTRY_KEY_NOT_EXIST: return ErrorCode::OBJECT_NOT_FOUND;

        // NOT_FOUND 是路由/配置/视图错误，不是对象 miss；
        // 映射为 OBJECT_NOT_FOUND 会让 PR3 误删元数据、PR2 误触发 miss 清理。
        case StatusCode::NOT_FOUND:
        case StatusCode::NOT_INITIALIZED:
        case StatusCode::CONNECTION_ERROR:
        case StatusCode::IO_ERROR:
        case StatusCode::UNSUPPORTED:
        // Delete 的逐项失败码；ENTRY_KEY_NOT_EXIST 是 QUERY 专用。
        case StatusCode::ENTRY_DELETE_FAILED:
            return ErrorCode::DFS_SERVICE_UNAVAILABLE;

        case StatusCode::INVALID_ARGUMENT:
        case StatusCode::BUFFER_NOT_REGISTERED:
        case StatusCode::BUFFER_NOT_SUPPORTED: return ErrorCode::INVALID_PARAMS;
        case StatusCode::CQE_OUT_OF_CREATE_SIZE:
        case StatusCode::RESOURCE_BUSY:
        case StatusCode::CQE_RESOURCE_BUSY: return ErrorCode::NO_AVAILABLE_HANDLE;
        default: return ErrorCode::INTERNAL_ERROR;
    }
}

KvClientObjectStorageAdapter::Completion
KvClientObjectStorageAdapter::waitForCompletion(kv::TaskId task_id,
                                                size_t entry_count) {
    kv::TaskResult result;
    // 0 表示由 SDK 决定超时。
    const auto wait_status = kv_client_->Wait(task_id, 0, result);
    const auto code = wait_status.ok() ? result.status.code : wait_status.code;
    const kv::Status& task_status = wait_status.ok() ? result.status : wait_status;

    Completion c;
    switch (code) {
        case kv::StatusCode::OK:
        case kv::StatusCode::PARTIAL_FAILED:
            // 只有这两个 task 状态携带可信的逐项结果。
            c.terminal = true;
            break;
        case kv::StatusCode::TASK_NOT_FOUND:
            // Wait 在超时后也会移除 task；未知 task 不能证明底层 I/O 已结束。
            // 保守地按非终态处理，让调用方保留 handle（零拷贝下不保留内存）。
            c.terminal = false;
            c.entryStatus.assign(
                entry_count,
                kv::Status::Error(kv::StatusCode::INTERNAL_ERROR,
                                  "task not found"));
            return c;
        case kv::StatusCode::TIMEOUT:
        case kv::StatusCode::IN_PROGRESS:
        case kv::StatusCode::CANCELED:
            // SDK 在返回超时前可能已填充 entryStatus，但 task 未终态；
            // 逐项结果不可信，统一用 task 级状态填充并保留资源。
            c.terminal = false;
            c.entryStatus.assign(entry_count, task_status);
            return c;
        default:
            // task 级最终错误；entryStatus 可能仍是提交时的 OK，不能逐项读取。
            c.terminal = true;
            c.entryStatus.assign(entry_count, task_status);
            return c;
    }

    if (result.entryStatus.size() != entry_count) {
        c.entryStatus.assign(
            entry_count,
            kv::Status::Error(kv::StatusCode::INTERNAL_ERROR,
                              "entry count mismatch"));
        return c;
    }
    c.entryStatus = std::move(result.entryStatus);
    return c;
}
```

#### 1.6.5 删除（PR1 已落地的唯一数据方法）

```cpp
ObjectStorageIoResults KvClientObjectStorageAdapter::DeleteBatch(
    std::span<const std::string> keys) {
    // Init 前或 Init 失败后直接调用：逐项失败，不解引用空 client。
    if (!initialized_ || !kv_client_) {
        return ObjectStorageIoResults(
            keys.size(),
            tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE));
    }
    ObjectStorageIoResults results(keys.size());
    if (keys.empty()) return results;

    std::vector<kv::CacheKey> cache_keys;
    std::vector<size_t> indices;
    for (size_t i = 0; i < keys.size(); ++i) {
        if (keys[i].empty()) {
            results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
            continue;
        }
        cache_keys.push_back(kv::CacheKey::FromBytes(MakeCacheKey(keys[i])));
        indices.push_back(i);
    }
    if (cache_keys.empty()) return results;

    kv::TaskId task_id = kv::kInvalidTaskId;
    const auto submit = kv_client_->DeleteAsync(cache_keys, task_id);
    if (!submit.ok()) {
        for (size_t i : indices) results[i] = tl::make_unexpected(ToErrorCode(submit));
        return results;
    }
    const auto completion = waitForCompletion(task_id, cache_keys.size());
    for (size_t j = 0; j < indices.size(); ++j) {
        results[indices[j]] = completion.entryStatus[j].ok()
                                  ? tl::expected<void, ErrorCode>{}
                                  : tl::make_unexpected(
                                        ToErrorCode(completion.entryStatus[j]));
    }
    return results;
}

// Delete 只是 DeleteBatch 的单条包装；PR1 即落地，不属于 NOT_SUPPORTED 占位。
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Delete(
    const std::string& key) {
    std::array<std::string, 1> keys{key};
    auto results = DeleteBatch(keys);
    return results.empty()
               ? tl::make_unexpected(ErrorCode::INVALID_PARAMS)
               : std::move(results.front());
}
```

#### 1.6.6 构建（CMake）

四个落点必须分开，不能把 KVCS 的写法整体照搬：

```cmake
# ① 检测块：与 src/CMakeLists.txt 的 KVCS 检测块并列
set(MOONCAKE_KVCLIENT_SDK_FOUND OFF)
set(MOONCAKE_KVCLIENT_SDK_ROOT "" CACHE PATH
    "KVClient SDK source tree or install prefix")
option(MOONCAKE_KVCLIENT_REQUIRED
       "Fail configuration when the KVClient SDK is not found" OFF)

find_package(PkgConfig QUIET)
if(PkgConfig_FOUND)
  pkg_check_modules(KVCLIENT QUIET IMPORTED_TARGET GLOBAL "kvclient")
endif()

if(TARGET PkgConfig::KVCLIENT)
  add_library(Mooncake::kvclient INTERFACE IMPORTED GLOBAL)
  set_target_properties(Mooncake::kvclient PROPERTIES
                        INTERFACE_LINK_LIBRARIES PkgConfig::KVCLIENT)
  set(MOONCAKE_KVCLIENT_SDK_FOUND ON)
  message(STATUS "KVClient SDK found via pkg-config: kvclient backend enabled")
else()
  set(_kvclient_hints)
  if(MOONCAKE_KVCLIENT_SDK_ROOT)
    list(APPEND _kvclient_hints "${MOONCAKE_KVCLIENT_SDK_ROOT}")
  endif()
  if(DEFINED ENV{MOONCAKE_KVCLIENT_SDK_ROOT})
    list(APPEND _kvclient_hints "$ENV{MOONCAKE_KVCLIENT_SDK_ROOT}")
  endif()
  find_path(MOONCAKE_KVCLIENT_INCLUDE_DIR
            NAMES kv_client.h
            HINTS ${_kvclient_hints}
            PATH_SUFFIXES include kv_semantics/include include/kv_semantics)
  find_library(MOONCAKE_KVCLIENT_LIBRARY
               NAMES kv_client
               HINTS ${_kvclient_hints}
               PATH_SUFFIXES lib lib64 kv_semantics/src ucm/store/asu src
                             build/src build)
  find_library(MOONCAKE_KVCLIENT_TRANSPORT_LIBRARY
               NAMES kv_transport
               HINTS ${_kvclient_hints}
               PATH_SUFFIXES lib lib64 kv_semantics/src ucm/store/asu src
                             build/src build)
  if(MOONCAKE_KVCLIENT_INCLUDE_DIR AND MOONCAKE_KVCLIENT_LIBRARY)
    add_library(Mooncake::kvclient UNKNOWN IMPORTED GLOBAL)
    set(_kvclient_link_libraries "${MOONCAKE_KVCLIENT_LIBRARY}")
    if(MOONCAKE_KVCLIENT_TRANSPORT_LIBRARY)
      list(APPEND _kvclient_link_libraries
           "${MOONCAKE_KVCLIENT_TRANSPORT_LIBRARY}")
    endif()
    set_target_properties(
      Mooncake::kvclient
      PROPERTIES IMPORTED_LOCATION "${MOONCAKE_KVCLIENT_LIBRARY}"
                 INTERFACE_INCLUDE_DIRECTORIES
                 "${MOONCAKE_KVCLIENT_INCLUDE_DIR}"
                 INTERFACE_LINK_LIBRARIES "${_kvclient_link_libraries}")
    set(MOONCAKE_KVCLIENT_SDK_FOUND ON)
    message(STATUS "KVClient SDK found: include=${MOONCAKE_KVCLIENT_INCLUDE_DIR}"
                   ", library=${MOONCAKE_KVCLIENT_LIBRARY}")
  endif()
endif()

if(NOT MOONCAKE_KVCLIENT_SDK_FOUND)
  if(MOONCAKE_KVCLIENT_REQUIRED OR MOONCAKE_KVCLIENT_SDK_ROOT)
    message(
      FATAL_ERROR
        "KVClient SDK not found (MOONCAKE_KVCLIENT_REQUIRED=ON or "
        "MOONCAKE_KVCLIENT_SDK_ROOT was set). Set MOONCAKE_KVCLIENT_SDK_ROOT "
        "to a source tree or install prefix that contains kv_client.h and "
        "libkv_client, or set MOONCAKE_KVCLIENT_INCLUDE_DIR and "
        "MOONCAKE_KVCLIENT_LIBRARY.")
  endif()
  message(
    STATUS
      "KVClient SDK not found: adapter disabled. Set "
      "MOONCAKE_KVCLIENT_SDK_ROOT or pass -DMOONCAKE_KVCLIENT_REQUIRED=ON "
      "to make this fatal.")
endif()
set(MOONCAKE_KVCLIENT_SDK_FOUND
    ${MOONCAKE_KVCLIENT_SDK_FOUND}
    PARENT_SCOPE)

# ② 条件源：必须在 add_library(mooncake_store_client_objects ...) 之前
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  list(APPEND MOONCAKE_STORE_CLIENT_SOURCES
       storage/distributed/kvclient/kvclient_object_storage_adapter.cpp)
endif()

# ③ define/link：storage_backend.cpp 与适配器 TU 都在 client objects 中。
#    挂到 mooncake_store_shared_objects 会让 storage_backend.cpp 永远走 #else。
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  target_compile_definitions(mooncake_store_client_objects
                             PRIVATE MOONCAKE_HAVE_KVCLIENT_SDK=1)
  target_link_libraries(mooncake_store_client_objects
                        PRIVATE Mooncake::kvclient)
endif()

# ④ 最终库：OBJECT 库的 PRIVATE 链接不传播，mooncake_store 需要再链一次
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  target_link_libraries(mooncake_store PRIVATE Mooncake::kvclient)
endif()
```

> - SDK 只安装 `libkv_client.so` / `libkv_transport.so`，**不安装头文件、不生成 `kvclient.pc`**。因此检测顺序是：pkg-config（未来兼容）→ `MOONCAKE_KVCLIENT_SDK_ROOT` / `MOONCAKE_KVCLIENT_INCLUDE_DIR` + `MOONCAKE_KVCLIENT_LIBRARY` 的 `find_path`/`find_library`。SDK 源码树可直接作为 root：头文件在 `kv_semantics/include`，库在 `build/src` 或安装目录 `kv_semantics/src`。`MOONCAKE_KVCLIENT_REQUIRED=ON` 或显式设置 `MOONCAKE_KVCLIENT_SDK_ROOT` 时，未找到 SDK 直接 `FATAL_ERROR`，避免"构建成功但适配器从未编译"掩盖编译错误。
> - `mooncake_store_master` 不链接 KVClient SDK。适配器源不得放进 `MOONCAKE_STORE_SHARED_SOURCES`（该对象库会经 `$<TARGET_OBJECTS>` 进入 master）。`storage_backend.cpp` 只允许在 `MOONCAKE_HAVE_KVCLIENT_SDK` 内包含厂商无关的 `kvclient_adapter_factory.h`，不得包含 `kvclient_object_storage_adapter.h`。检测到 SDK 时适配器 TU 才参与编译；SDK 缺失时工厂的 `#else` 分支返回 `NOT_SUPPORTED`，不引用任何 SDK 符号。

### 1.7 验收

| 项 | 预期 |
| --- | --- |
| SDK 缺失构建 | 工厂分支返回 `NOT_SUPPORTED`，适配器 TU 不参与编译，其余后端不受影响 |
| SDK 存在但未检测到且 `MOONCAKE_KVCLIENT_REQUIRED=ON` 或设置了 `SDK_ROOT` | configure 阶段 `FATAL_ERROR`，不会生成"未编译适配器"的构建 |
| 指定 `MOONCAKE_KVCLIENT_SDK_ROOT` 或 include/library | 适配器 TU 参与编译，`MOONCAKE_HAVE_KVCLIENT_SDK` 生效 |
| 配置缺失/空 `MOONCAKE_KVCLIENT_CONFIG` | 工厂返回 `INVALID_PARAMS`，不启动 SDK |
| SDK client 配置文件无法加载 | `Init` 失败 `INVALID_PARAMS` |
| 读写方法 | `Put` / `PutV` / `PutBatch` / `Get` / `GetBatch` 返回 `NOT_SUPPORTED`（PR2 替换）；`Delete` / `DeleteBatch` 已实现 |

---

## PR2：适配器数据面 + Master

### 2.1 目标

实现批读写（写零拷贝、读在 `waitForCompletion` 内同步完成）、适配器内部 buffer 注册与 `Exists` 查询；并把 Master 侧的描述符铸造与门控接上，使 KVClient 后端可端到端读写。

#### 2.1.1 已确认决策（2026-11-19）

| 决策项 | 结论 | 对实施的影响 |
| --- | --- | --- |
| 写路径 | 零拷贝；成功与否由 KvClient 判定 | 适配器不 staging、不补齐、不做业务参数校验；只保留空 key、N==0、空指针、重复 key、切片连续性守卫 |
| 读路径 | 适配器内部注册目标 buffer 做零拷贝读；`LoadAsync` + `waitForCompletion` 同步完成 | `GetBatch` 在调用内注册目标 buffer，返回时逐项结果已就绪；返回后 buffer 可复用，无完成句柄 |
| buffer 注册 | **适配器内部按请求注册，调用返回前注销**；不改上层接口 | `PutBatch` / `GetBatch` 内用私有成员 `RegisterBuffers` 注册 `iov[0].base` / 目标 buffer，返回前用 `UnregisterBuffers` 统一注销；`ObjectPutRequest` / `ObjectGetRequest`、`ObjectStorageAdapter` 与 `DistributedStorageBackend` 均不变 |
| 超时 | 由 KvClient SDK 负责 | `Wait(task_id, 0, result)`；适配器不设超时状态、不重试、不保留资源 |
| `Exists` | PR2 实现：`QueryAsync` + `Wait` | 不注册 buffer；按 entry 级 `ENTRY_KEY_EXIST` / `ENTRY_KEY_NOT_EXIST` 返回 |
| provider 模式 | 不要求 `asuSharedProvider=1` | 部署按 KV 默认配置执行，文档不再把 SHARED 作为前置条件 |
| SDK 覆盖语义 | `StoreAsync` 对已存在 key 为覆盖写（upsert） | `PutBatch` 不做预删，不需要 `DeleteAsync` + `StoreAsync` 组合；重复写不会返回 `CQE_KEY_ALREADY_EXISTED` |
| kvclient + oplog | `InitDfsAllocatorFromEnvironment` 在 `enable_oplog_` 为真时 `throw std::invalid_argument` 拒绝启动 | kvclient 不支持快照/oplog 恢复；恢复门保持 KVCS-only，不并入 `use_kvclient_` |
| PR2 测试归属 | PR2 自带适配器单测（原文档放在 PR3） | `tests/kvclient_object_storage_adapter_test.cpp` 与 `tests/CMakeLists.txt` 纳入 PR2 改动面 |

### 2.2 改动文件

| 文件 | 改动 |
| --- | --- |
| `include/storage/distributed/kvclient/kvclient_object_storage_adapter.h` | 新增私有成员 `RegisterBuffers` / `UnregisterBuffers` 声明；补 `<cstdint>` |
| `src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp` | `RegisterBuffers` / `UnregisterBuffers`（按请求注册、批量注销）、`Put`/`PutV` 单条包装、写零拷贝、读零拷贝（`LoadAsync` + `waitForCompletion`）、`Exists` 查询 |
| `include/master_service.h` / `src/master_service.cpp` | `use_kvclient_`、门控、descriptor、白名单；`InitDfsAllocatorFromEnvironment` 新增 kvclient 早退分支（`enable_oplog_` 拒绝） |
| `tests/kvclient_object_storage_adapter_test.cpp` | 新增，适配器数据面、handle 透传与读结果单测（SDK 存在时编译） |
| `tests/CMakeLists.txt` | SDK 存在时新增测试目标并 `target_link_libraries(... Mooncake::kvclient)` |

> **buffer 注册**：由适配器的私有成员函数 `RegisterBuffers` / `UnregisterBuffers` 完成。`RegisterBuffers` 按请求调用 `RegisterRegions` 拿到 handle，`UnregisterBuffers` 在 batch 返回前逐个 `UnregisterRegions`；注销失败只打 `LOG(WARNING)`。两者直接用成员 `kv_client_`，适配器不维护跨调用的注册表。
>
> **写路径**：适配器用刚注册的 handle 构造 `KVBuffer` 并 `StoreAsync`；不拷贝、不补齐；成功与否由 KvClient 判定。
>
> **读路径**：适配器在 `GetBatch` 内注册目标 buffer，`LoadAsync` 后用 `waitForCompletion` 同步等待并逐项映射；返回前注销 handle。
>
> **超时**：全部由 KvClient SDK 负责；适配器只映射 SDK 返回的状态。
>
> **接口不变**：不改 `ObjectStorageAdapter`、`ObjectPutRequest` / `ObjectGetRequest` 与 `DistributedStorageBackend`；读接口保持同步，`Client`/`RealClient` 无需改动。
>
> **测试归属**：PR2 只保留 9 个核心适配器用例（注册生命周期、写守卫与连续性、单条写、读成功与 miss、`Exists`、Init 守卫、超时释放）；其余 19 个适配器用例与 Client 集成用例放入 PR3（见 §3.6.4）。

### 2.3 类图

```mermaid
classDiagram
    direction TB

    class ObjectPutRequest {
        +string logical_key
        +const_iovec* iov
        +int iovcnt
    }

    class ObjectGetRequest {
        +string logical_key
        +void* buffer
        +size_t size
    }

    class Completion["Completion（私有嵌套）"] {
        +bool terminal
        +vector~Status~ entryStatus
    }

    class SdkKvClient["kv::KvClient"] {
        +RegisterRegions(regions, out) Status
        +UnregisterRegions(handles) Status
    }

    class DistributedStorageBackend {
        -ObjectStorageAdapter* object_storage_adapter_
        +BatchWrite(requests) results
        +BatchRead(requests) results
    }

    class KvClientObjectStorageAdapter {
        -KvClientAdapterConfig config_
        -unique_ptr~KvClient~ kv_client_
        -bool initialized_
        +Put(key, data) expected
        +PutV(key, iov, iovcnt) expected
        +PutBatch(requests) results
        +Get(key, buf, len) expected
        +GetBatch(requests) results
        +Exists(key) expected~bool~
        -RegisterBuffers(ptr, size) expected~uint64_t~
        -UnregisterBuffers(handles)
        -waitForCompletion(task_id, count) Completion
        -MakeCacheKey(key) BinaryKey
    }

    class MasterService {
        -bool use_kvclient_
        -PrepareWriteStart(...)
        +GetReplicaList(...)
        +EvictDiskReplicaIfCurrent(...)
    }

    DistributedStorageBackend ..> KvClientObjectStorageAdapter : 提交/读取
    KvClientObjectStorageAdapter ..> SdkKvClient : RegisterRegions / UnregisterRegions / StoreAsync
    KvClientObjectStorageAdapter ..> ObjectPutRequest : 读取 iov
    KvClientObjectStorageAdapter ..> ObjectGetRequest : 读取 buffer
    KvClientObjectStorageAdapter ..> Completion : 返回
    MasterService ..> DistributedFSDescriptor : 铸造
```

> 本图只列 PR2 新增或变更的成员；`Init` / `Delete` / `DeleteBatch` / `ListKeys` 等 PR1 成员未重复列出。`RegisterBuffers` / `UnregisterBuffers` 是适配器的私有成员函数（不是匿名命名空间函数），直接用 `kv_client_`，调用点不传 client。`Put` → `PutV` → `PutBatch` 是单条包装链，与 KVCS 一致。

### 2.4 流程图（写/读共用骨架）

```mermaid
flowchart TB
    A["PutBatch / GetBatch(requests)"] --> A2["初始化 handles 列表<br/>后续步骤在 try 块内"]
    A2 --> B["逐条守卫"]
    B --> C{"空 key / 空指针 / 长度非法?"}
    C -->|是| E["errors[i]=INVALID_PARAMS"]
    C -->|否| REG["RegisterBuffers(base, size)<br/>RegisterRegions"]
    REG --> REGOK{"注册成功?"}
    REGOK -->|否| E
    REGOK -->|是| SUB{"写还是读?"}
    SUB -->|写| STORE["StoreAsync"]
    STORE --> SUBOK{"提交被受理?"}
    SUBOK -->|否| SUBFAIL["逐项 ToErrorCode(submit)"]
    SUBOK -->|是| WAIT["waitForCompletion<br/>Wait(task_id, 0, result)"]
    WAIT --> TERM{"entryStatus 可用?"}
    TERM -->|否| TASKE["task 级错误统一映射"]
    TERM -->|是| MAPW["逐项映射 entryStatus"]
    SUB -->|读| LOAD["LoadAsync"]
    LOAD --> RWAIT["waitForCompletion<br/>Wait(task_id, 0, result)"]
    RWAIT --> RMAPR["逐项返回 N"]
    SUBFAIL --> UNREG
    TASKE --> UNREG
    MAPW --> UNREG
    RMAPR --> UNREG
    UNREG["UnregisterBuffers(handles)：<br/>逐 handle UnregisterRegions"] --> END["返回结果"]
    B -.->|"异常展开"| CATCH["catch(...)"]
    SUB -.->|"异常展开"| CATCH
    WAIT -.->|"异常展开"| CATCH
    CATCH -.-> CU["UnregisterBuffers(handles)"]
    CU -.-> RETHROW["rethrow"]
    X["Exists(key)"] --> XQ["QueryAsync"]
    XQ --> XW["Wait(task_id, 0, result)"]
    XW --> XC{"entry code"}
    XC -->|"ENTRY_KEY_EXIST"| XT["true"]
    XC -->|"ENTRY_KEY_NOT_EXIST"| XF["false"]
    XC -->|其他| XE["ToErrorCode"]
    XT --> XEND["返回结果"]
    XF --> XEND
    XE --> XEND
```

### 2.5 时序图（写路径）

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient
    participant S as 远端存储

    C->>BE: BatchWrite(key, desc, slices)
    BE->>BE: 校验 total_size == desc.object_size<br/>每 slice 转 iovec
    BE->>AD: PutBatch(ObjectPutRequest{key, iov, iovcnt})
    Note over AD: 单条入口 Put → PutV → PutBatch，最终都汇聚到这里
    AD->>AD: 初始化 handles 列表（try 块内）
    loop 每个请求
        AD->>AD: 守卫（空 key / 空指针 / 长度）
        AD->>AD: RegisterBuffers(iov[0].base, total)
        AD->>SDK: RegisterRegions([{HOST, base, total}])
        SDK-->>AD: handle
        alt 注册失败
            AD->>AD: results[i]=错误，该项不提交
        else 注册成功
            AD->>AD: handles.push_back(handle)<br/>构造 KVBuffer{key, region, buffer.handle=handle}
        end
    end
    AD->>SDK: StoreAsync(entries, taskId)
    alt 提交被拒
        AD->>AD: 逐项 ToErrorCode(submit)
    else 已受理
        AD->>SDK: Wait(taskId, 0, result)
        SDK->>S: worker 线程异步派发 / 子批写入
        alt entryStatus 可用
            SDK-->>AD: entryStatus[]
            AD->>AD: 逐项映射（写侧零拷贝、无回拷）
        else task 级错误
            AD->>AD: 统一映射 task 状态
        end
    end
    AD->>AD: UnregisterBuffers(handles)
    AD->>SDK: UnregisterRegions(handle) × N
    Note over AD: 异常展开时 catch(...) 同样先 UnregisterBuffers 再 throw
    AD-->>BE: 逐项 expected
    BE-->>C: results[index]
```

### 2.5.1 时序图（读路径）

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    C->>BE: BatchRead(key, desc, slices)
    BE->>BE: 选择目标 buffer（调用方 buffer 或后端 staging）
    BE->>AD: GetBatch(ObjectGetRequest{key, buffer, N})
    AD->>AD: 初始化 handles 列表（try 块内）
    loop 每个请求
        AD->>AD: 守卫（空 key / 空指针 / size==0）
        AD->>AD: RegisterBuffers(buffer, N)
        AD->>SDK: RegisterRegions([{HOST, buffer, N}])
        alt 注册失败
            AD->>AD: results[i]=错误，该项不提交
        else 注册成功
            AD->>AD: handles.push_back(handle)<br/>构造 KVBuffer{key, region, buffer.handle=handle}
        end
    end
    AD->>SDK: LoadAsync(entries, taskId)
    alt 提交被拒
        AD->>AD: 逐项 ToErrorCode(submit)
    else 已受理
        AD->>SDK: Wait(taskId, 0, result)
        alt entryStatus 可用
            SDK-->>AD: entryStatus[]
            AD->>AD: 逐项映射；成功项 = N
        else task 级错误
            AD->>AD: 统一映射 task 状态
        end
    end
    AD->>AD: UnregisterBuffers(handles)
    AD->>SDK: UnregisterRegions(handle) × N
    Note over AD: 异常展开时 catch(...) 同样先 UnregisterBuffers 再 throw
    AD-->>BE: 逐项 expected~size_t~
    BE-->>C: 逐 key 结果
```

### 2.5.2 时序图（Exists）

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    C->>AD: Exists(key)
    AD->>AD: 空 key → INVALID_PARAMS
    AD->>SDK: QueryAsync({CacheKey}, taskId)
    AD->>SDK: Wait(taskId, 0, result)
    alt ENTRY_KEY_EXIST
        AD-->>C: true
    else ENTRY_KEY_NOT_EXIST
        AD-->>C: false
    else 其他 entry 状态
        AD-->>C: ToErrorCode
    end
```

### 2.6 伪代码

#### 2.6.0 对 PR1 `ToErrorCode` 的补充（数据面落地后发现的缺口）

PR1 的 `ToErrorCode`（§1.6.4）只覆盖控制面用到的状态码。PR2 实现读写数据面后，对照 SDK 的 `ResultBufferEntryToStatus`（`trans_task_utils.cc`）发现三个缺口：

```cpp
// ① 读 miss 的第二个码：LOAD 用 ENTRY_KEY_NOT_FOUND / ENTRY_DATA_NOT_EXIST
//    报告未命中，QUERY 用 ENTRY_KEY_NOT_EXIST。PR1 只列了前两者中的第一个，
//    缺 ENTRY_DATA_NOT_EXIST 会让读 miss 落到 default → INTERNAL_ERROR，
//    §2.7 验收要求的 OBJECT_NOT_FOUND 不成立，PR3 的 miss 自愈也不会触发。
case StatusCode::CQE_KEY_NOT_EXIST:
case StatusCode::ENTRY_KEY_NOT_EXIST:       // QUERY 专用，写侧不会出现
    return ErrorCode::OBJECT_NOT_FOUND;
case StatusCode::ENTRY_KEY_NOT_FOUND:
case StatusCode::ENTRY_DATA_NOT_EXIST:      // PR2 补
    return is_write ? ErrorCode::FILE_WRITE_FAIL
                    : ErrorCode::OBJECT_NOT_FOUND;

// ② SDK 标注可重试的两个 entry 码。原先落到 default → INTERNAL_ERROR，
//    而单条 LOAD 下同一 raw 值经 EntryStatusCode(LOAD, raw) 变成 IO_ERROR →
//    DFS_SERVICE_UNAVAILABLE，两条路径不一致。
case StatusCode::ENTRY_RETRY_ADVISED:       // PR2 补
    return ErrorCode::DFS_SERVICE_UNAVAILABLE;
case StatusCode::ENTRY_NO_RETRY_ADVISED:    // PR2 补：显式声明，不静默落入 default
    return ErrorCode::INTERNAL_ERROR;
```

```cpp
// ③ 读写方向由调用方表态，不再拆成两个函数。
static ErrorCode ToErrorCode(const kv::Status& status, bool is_write);
```

约束：

- ①② 改的是 PR1 已落地代码，属于 PR2 的修正，需在 PR 描述中说明。
- ③ **`is_write` 不加默认值**。带默认值的参数会让新增写调用点在漏传时静默拿到读语义——编译通过、行为错；无默认值则编译器强制每处表态。这与仓库既有约定一致：`MapNvmeKvStatus(uint32_t status, bool is_write)`（`executor_util.h:62`）同样是显式 bool、无默认值。
- **只有 `PutBatch` 的终态逐项映射传 `true`**——那是唯一能收到 `BATCH_STORE` entry 状态的地方。同一函数里另外两处传 `false`：`StoreAsync` 的提交状态只可能是 `NOT_INITIALIZED` / `INVALID_ARGUMENT` / resolver 错误 / `INTERNAL_ERROR` / `RESOURCE_BUSY`；`waitForCompletion` 的非终态 fan-out 只填 `TIMEOUT` / `IN_PROGRESS` / `CANCELED` 或合成的 `INTERNAL_ERROR`。两者都不可能携带 `ENTRY_*`，在那里用写侧映射是空转。
- `DeleteBatch` / `GetBatch` / `Exists` 的全部调用点传 `false`。

#### 2.6.1 Init 期 arena 与槽位

**放弃零拷贝**：适配器自持 arena，`Init()` 注册一次，所有 I/O 在槽位上拷贝。完整推导见设计文档 §3.2.1–§3.2.5；这里只列 PR2 要落地的形状。

```cpp
// Init()：客户端 Init 之后
task_timeout_ms_ = cfg.timeoutMs;      // == 0 直接拒绝（无截止则同步等待无界）
arena_ = AlignedClientBufferAllocator::create(config_.arena_bytes, "");
std::vector<kv::RegisteredMemory> registered;
const auto status = kv_client_->RegisterRegions(
    {{{kv::MemoryType::HOST, (uint64_t)arena_->getBase(), arena_->size(), -1,
       -1}}}, registered);
if (!status.ok() || registered.size() != 1) return DFS_SERVICE_UNAVAILABLE;
arena_handle_ = registered[0].handle;
```

- **槽位**：`arena_->allocate(align_up(N, 512))`；写侧 gather iov 并把 padding 清零，读侧先 memset、成功后只拷回 N 字节。
- **完成**：`WaitForTask` = `Check` 非消费轮询到终态，再 `Wait` 取结果；轮询截止 = `2 × timeoutMs + 1s`。
- **回收**：`ReclaimBuffers(task_id, slots)` 停用待判定；`ReclaimBuffers(invalid, slots)` 直接隔离。合并成同一个函数，凭 `task_id` 是否有效区分。
- **`Check` 为真不代表 DMA 静止**：条目为 `TIMEOUT` / `CQE_IO_TIMEOUT` / `IN_PROGRESS` 时，槽位进 `quarantined_`，只在 `Shutdown()` 返回之后释放。
- **聚合状态是 `PARTIAL_FAILED`**（即使全部条目超时），因此必须逐条读 `entryStatus`；按聚合状态整体映射会落到 `default → INTERNAL_ERROR`。
- **`> C = 0xFFFF00` 的对象直接拒绝**（`INVALID_PARAMS`），不切分。
- 请求结构与上层接口不变。

#### 2.6.2 批提交

> ⚠️ 下面的伪代码是「按调用注册、零拷贝」版本，已被 §2.6.1 的 arena 方案取代；实现以设计文档 §3.2.3 为准。

```cpp
// 单条入口与 KVCS 一致：Put → PutV → PutBatch。
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Put(
    const std::string& logical_key, std::span<const char> data) {
    iovec iov{const_cast<char*>(data.data()), data.size()};
    return PutV(logical_key, &iov, 1);
}

tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::PutV(
    const std::string& logical_key, const iovec* iov, int iovcnt) {
    auto results = PutBatch({{logical_key, iov, iovcnt}});
    return results.empty() ? tl::make_unexpected(ErrorCode::INVALID_PARAMS)
                           : std::move(results.front());
}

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

    std::vector<uint64_t> handles;
    handles.reserve(requests.size());
    // 注册过的 handle 必须在异常展开时也释放。
    try {
        std::set<kv::BinaryKey> seen;   // 仅写侧：同批重复 key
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
            const auto binary_key = MakeCacheKey(requests[i].logical_key);
            if (seen.find(binary_key) != seen.end()) {
                results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
                continue;
            }
            // 逐段求和：空段或回绕都会导致注册/提交区间错误。SDK 每个 entry
            // 只读一段连续区间，所以每一段还必须物理紧跟上一段；累加值正好
            // 就是该段的期望起始偏移。地址运算用整数，因为比较不同分配来的
            // 指针是 UB。
            const auto base =
                reinterpret_cast<uintptr_t>(requests[i].iov[0].iov_base);
            size_t total = 0;
            bool valid = true;
            for (int j = 0; j < requests[i].iovcnt; ++j) {
                const auto& segment = requests[i].iov[j];
                if (segment.iov_base == nullptr || segment.iov_len == 0 ||
                    segment.iov_len >
                        std::numeric_limits<size_t>::max() - total) {
                    valid = false;
                    break;
                }
                if (reinterpret_cast<uintptr_t>(segment.iov_base) !=
                    base + total) {
                    valid = false;
                    break;
                }
                total += segment.iov_len;
            }
            if (!valid || total == 0) {
                results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
                continue;
            }
            auto handle = RegisterBuffers(requests[i].iov[0].iov_base, total);
            if (!handle) {
                results[i] = tl::make_unexpected(handle.error());
                continue;
            }
            // 先登记 handle，后续分配抛异常时 catch 仍能释放它。
            handles.push_back(*handle);
            seen.insert(binary_key);

            kv::KVBuffer entry;
            entry.key = kv::CacheKey::FromBytes(binary_key);
            entry.buffer.region = {
                kv::MemoryType::HOST,
                reinterpret_cast<uint64_t>(requests[i].iov[0].iov_base), total,
                -1, -1};
            entry.buffer.handle = *handle;
            entry.offset = 0;
            entry.mrKey = std::nullopt;   // SDK 按 handle 回填
            entries.push_back(std::move(entry));
            indices.push_back(i);
        }

        if (!entries.empty()) {
            kv::TaskId task_id = kv::kInvalidTaskId;
            const auto submit = kv_client_->StoreAsync(entries, task_id);
            if (!submit.ok()) {
                // 提交状态只可能是 NOT_INITIALIZED / INVALID_ARGUMENT /
                // resolver 错误 / INTERNAL_ERROR / RESOURCE_BUSY，不含 ENTRY_*。
                for (size_t i : indices)
                    results[i] =
                        tl::make_unexpected(ToErrorCode(submit, false));
            } else {
                const auto completion =
                    waitForCompletion(task_id, entries.size());
                if (completion.entryStatus.size() != entries.size()) {
                    for (size_t i : indices)
                        results[i] =
                            tl::make_unexpected(ErrorCode::INTERNAL_ERROR);
                } else if (!completion.terminal) {
                    // 非终态只填 TIMEOUT / IN_PROGRESS / CANCELED 或合成的
                    // INTERNAL_ERROR，同样不含 ENTRY_*。
                    const auto error =
                        ToErrorCode(completion.entryStatus[0], false);
                    for (size_t i : indices)
                        results[i] = tl::make_unexpected(error);
                } else {
                    // 唯一能收到 BATCH_STORE entry 状态的分支，故传 true。
                    for (size_t j = 0; j < entries.size(); ++j) {
                        const auto& st = completion.entryStatus[j];
                        results[indices[j]] =
                            st.ok() ? tl::expected<void, ErrorCode>{}
                                    : tl::make_unexpected(
                                          ToErrorCode(st, true));
                    }
                }
            }
        }
    } catch (...) {
        UnregisterBuffers(handles);
        throw;
    }
    UnregisterBuffers(handles);
    return results;
}
```

> **实现约束**：
>
> 1. 入口先检查 `!initialized_ || !kv_client_`，逐项返回 `DFS_SERVICE_UNAVAILABLE`。
> 2. 写路径零拷贝：不分配 staging、不拷贝、不补齐；成功与否由 `StoreAsync` 判定。
> 3. 每个参与项在提交前调用 `RegisterBuffers`；注册失败只影响该项，且该项不占用 key。
> 4. `StoreAsync` 已确认是覆盖写，因此不预删。
> 5. Task 级错误统一映射到参与项；适配器不设超时状态；返回前用 `UnregisterBuffers` 注销已注册 handle。
> 6. `Put` / `PutV` 只是单条包装：`Put` 把 `span` 转成一个 iovec 调 `PutV`，`PutV` 用单元素 `PutBatch` 提交，与 KVCS 结构一致。
> 7. `PutBatch` 用 `try/catch` 包住注册与提交；`catch` 中先 `UnregisterBuffers` 再 `throw`，异常路径同样释放 handle。

#### 2.6.2.1 读路径：同步 `GetBatch`

读路径与写路径同构：`RegisterBuffers` 在调用内注册目标 buffer，`LoadAsync` 提交，`waitForCompletion` 等待，成功项返回 N；返回前用 `UnregisterBuffers` 注销。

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

    std::vector<uint64_t> handles;
    handles.reserve(requests.size());
    // 注册过的 handle 在批次异常展开时也必须释放。
    try {
        std::vector<kv::KVBuffer> entries;
        std::vector<size_t> indices;
        entries.reserve(requests.size());
        indices.reserve(requests.size());
        for (size_t i = 0; i < requests.size(); ++i) {
            if (requests[i].logical_key.empty() ||
                requests[i].buffer == nullptr || requests[i].size == 0) {
                results[i] = tl::make_unexpected(ErrorCode::INVALID_PARAMS);
                continue;
            }
            // 整段目标 buffer 都注册；SDK 直接把对象写进这块内存。
            auto handle =
                RegisterBuffers(requests[i].buffer, requests[i].size);
            if (!handle) {
                results[i] = tl::make_unexpected(handle.error());
                continue;
            }
            // 先登记 handle，后续分配抛异常时 catch 仍能释放它。
            handles.push_back(*handle);

            kv::KVBuffer entry;
            entry.key =
                kv::CacheKey::FromBytes(MakeCacheKey(requests[i].logical_key));
            entry.buffer.region = {
                kv::MemoryType::HOST,
                reinterpret_cast<uint64_t>(requests[i].buffer),
                requests[i].size, -1, -1};
            entry.buffer.handle = *handle;
            entry.offset = 0;
            entry.mrKey = std::nullopt;   // SDK 按 handle 回填
            entries.push_back(std::move(entry));
            indices.push_back(i);
        }

        if (!entries.empty()) {
            kv::TaskId task_id = kv::kInvalidTaskId;
            const auto submit = kv_client_->LoadAsync(entries, task_id);
            if (!submit.ok()) {
                for (size_t i : indices)
                    results[i] =
                        tl::make_unexpected(ToErrorCode(submit, false));
            } else {
                const auto completion =
                    waitForCompletion(task_id, entries.size());
                if (completion.entryStatus.size() != entries.size()) {
                    for (size_t i : indices)
                        results[i] =
                            tl::make_unexpected(ErrorCode::INTERNAL_ERROR);
                } else if (!completion.terminal) {
                    const auto error =
                        ToErrorCode(completion.entryStatus[0], false);
                    for (size_t i : indices)
                        results[i] = tl::make_unexpected(error);
                } else {
                    for (size_t j = 0; j < entries.size(); ++j) {
                        const auto& st = completion.entryStatus[j];
                        const size_t index = indices[j];
                        results[index] =
                            st.ok()
                                ? tl::expected<size_t, ErrorCode>{
                                      requests[index].size}
                                : tl::make_unexpected(ToErrorCode(st, false));
                    }
                }
            }
        }
    } catch (...) {
        UnregisterBuffers(handles);
        throw;
    }
    UnregisterBuffers(handles);
    return results;
}
```

> **实现约束**：
>
> 1. 入口先检查 `!initialized_ || !kv_client_`，逐项返回 `DFS_SERVICE_UNAVAILABLE`。
> 2. 空 key / `size == 0` / 空指针的参与项返回 `INVALID_PARAMS`；每个参与项由 `RegisterBuffers` 注册目标 buffer，失败只影响该项。
> 3. 返回值是 N（请求长度），不是 SDK 传输长度；后端据此发现短读。
> 4. `Wait` 在 `GetBatch` 内完成；返回前用 `UnregisterBuffers` 注销 handle，buffer 随后可复用。
> 5. 多切片由后端 staging 承接，`GetBatch` 返回后散回；适配器只看到一段连续目标 buffer。
> 6. 读路径**不做同批去重**：同一 key 读两次合法（各自独立的目标 buffer），因此没有 `seen`。
> 7. 单一出口：`handles` 在 `try` 外声明，正常路径与 `catch` 各注销一次，互不重复。
> 8. **LOAD 的 miss 码与 QUERY 不同**：LOAD 用 `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST`，QUERY 用 `ENTRY_KEY_NOT_EXIST`。§1.6.4 的 `ToErrorCode` 需补上 `ENTRY_DATA_NOT_EXIST`，否则读 miss 落到 `default` 变成 `INTERNAL_ERROR`，既违反本节验收也让 PR3 的 miss 自愈失效。

#### 2.6.2.2 Exists

`Exists` 走 SDK 的查询接口，不注册 buffer：

```cpp
tl::expected<bool, ErrorCode> KvClientObjectStorageAdapter::Exists(
    const std::string& logical_key) {
    if (!initialized_ || !kv_client_) {
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
    }
    if (logical_key.empty()) {
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    }

    std::vector<kv::CacheKey> keys{
        kv::CacheKey::FromBytes(MakeCacheKey(logical_key))};
    kv::TaskId task_id = kv::kInvalidTaskId;
    const auto submit = kv_client_->QueryAsync(keys, task_id);
    if (!submit.ok())
        return tl::make_unexpected(ToErrorCode(submit, false));

    // key 不存在会让 task 级变成 PARTIAL_FAILED，但它仍携带可信的逐项结果，
    // 因此不能当失败处理。复用 waitForCompletion 而不是裸调 Wait。
    const auto completion = waitForCompletion(task_id, keys.size());
    if (!completion.terminal) {
        return tl::make_unexpected(
            ToErrorCode(completion.entryStatus[0], false));
    }
    // 两种结果都由 Status::Error 产生，ok() 无法区分命中与未命中，必须按 code 分支。
    switch (completion.entryStatus[0].code) {
        case kv::StatusCode::ENTRY_KEY_EXIST: return true;
        case kv::StatusCode::ENTRY_KEY_NOT_EXIST: return false;
        default:
            return tl::make_unexpected(
                ToErrorCode(completion.entryStatus[0], false));
    }
}
```

约束：

- **不能用 `entryStatus[0].ok()`**：`ENTRY_KEY_EXIST` 与 `ENTRY_KEY_NOT_EXIST` 都由 `Status::Error(...)` 产生（SDK `trans_task_utils.cc:142-143`），两种结果都不是 `OK`，必须按 code 分支。
- **不能用 `Wait` 的返回值当成功判据**：`WaitContext` 直接 `return result.status`，而 key 不存在时 `Finalize` 把 `finalStatus` 置为 `PARTIAL_FAILED`（`task_manager.cc:254-256`）。若写成 `if (!wait.ok()) return error`，每次 miss 都会返回错误，`false` 分支永远不可达。
- 复用 `waitForCompletion`：它已把 `OK` / `PARTIAL_FAILED` 判为终态（entryStatus 可信），非终态则把 task 状态填满每个 entry；与 `DeleteBatch` / `PutBatch` 行为一致。
- 不再做 `queryResult->exists.size()` 一致性校验：SDK 的 `CompleteTransportTask` 已校验条数并把不匹配转成 `INTERNAL_ERROR` 填进 entryStatus（`task_manager.cc:182-186`），落到本函数的 `default` 分支即映射为 `INTERNAL_ERROR`。
- 查询不注册 buffer，无额外资源需要保留；`Exists` 不需要 try/catch。
- 空 key 在本地拒绝，不发起 SDK 查询。
- `ListKeys` 仍保持 `NOT_SUPPORTED`：SDK 没有 key 枚举接口。

#### 2.6.3 单条入口包装

handle 由适配器内部注册产生，单条入口无需额外参数，按 KVCS 的结构包装到 batch 路径：

```cpp
// Put → PutV → PutBatch
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Put(
    const std::string& logical_key, std::span<const char> data) {
    iovec iov{const_cast<char*>(data.data()), data.size()};
    return PutV(logical_key, &iov, 1);
}

tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::PutV(
    const std::string& logical_key, const iovec* iov, int iovcnt) {
    auto results = PutBatch({{logical_key, iov, iovcnt}});
    return results.empty() ? tl::make_unexpected(ErrorCode::INVALID_PARAMS)
                           : std::move(results.front());
}

// 读路径在步骤 6 实现
tl::expected<size_t, ErrorCode> KvClientObjectStorageAdapter::Get(
    const std::string&, void*, size_t) {
    return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);
}
```

约束：

- `Put` 把 `span` 转成单个 iovec 调 `PutV`；`PutV` 构造单元素 `PutBatch` 并取回唯一结果，两者都不单独实现 I/O。
- `Get` 在本步骤保持 `NOT_SUPPORTED`；步骤 6 落地 `GetBatch` 后改为单元素包装：`GetBatch({{logical_key, buf, len}})` 取首项，语义与 `Put`/`PutV` 对称——单条读同样走批量协议。

#### 2.6.4 Master 门控

```cpp
// 初始化落点：MasterService::InitDfsAllocatorFromEnvironment(const MasterServiceConfig&)
// （实际 master_service.cpp:855-951；文档旧行号 :906-911 已漂移）
const auto dfs_config = DistributedStorageConfig::FromEnvironment();
enable_dfs_ = DfsEnablementConfig::FromEnvironment().enabled ||
              dfs_config.UsesKvcs() || dfs_config.UsesKvClient();
if (!enable_dfs_) return;

// ... Validate() / single_tenant 检查不变 ...

// 必须在 filesystem allocator 初始化（:930）之前新增 kvclient 早退分支，
// 否则会落入 oplog 检查（throw）或 ShardAllocator::Init（必然失败）。
if (dfs_config.UsesKvClient()) {
    if (enable_oplog_) {
        // kvclient 不支持元数据恢复；启动期拒绝，避免运行期 restore 静默失败。
        // 用 throw 而非 LOG(FATAL)：与本函数既有配置校验一致，master.cpp 有
        // catch (const std::invalid_argument&) 的优雅退出惯例。
        LOG(ERROR) << "KVClient DFS cannot be enabled with snapshot or oplog "
                      "recovery because metadata restoration is not supported";
        throw std::invalid_argument(
            "KVClient DFS is incompatible with snapshot/oplog recovery");
    }
    use_kvclient_ = true;
    // 不创建 EFC target 与水位淘汰；直接返回。
    LOG(INFO) << "KVClient distributed object storage initialized, config={"
              << dfs_config.FormatStr() << "}";
    return;
}

// DFS 可用性门（实际 master_service.cpp:5146-5154）：保留 !enable_dfs_ 前缀
if (config.dfs_replica_num > 0 &&
    (!enable_dfs_ ||
     (!use_kvcs_ && !use_kvclient_ &&
      (!dfs_allocator_ || !dfs_allocator_->IsInitialized())))) {
    // 现有实现返回 DFS_SERVICE_UNAVAILABLE（:5153），不要改成 INVALID_PARAMS。
    return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
}

// PrepareWriteStart 不新增 nof 拒绝：NOF 与 use_kvclient_ 正交，
// nof_replica_num > 0 由既有 #ifndef USE_NOF 门（:5163-5170）拦截。

// descriptor 铸造：kvclient 与 KVCS 形状一致
if (config.dfs_replica_num > 0) {
    if (use_kvcs_ || use_kvclient_) {
        DistributedFSDescriptor d;
        d.object_size = value_length;
        d.aligned_size = value_length;
        d.shard_idx = -1;
        replicas.emplace_back(std::move(d), ReplicaStatus::PROCESSING);
    } else if (!dfs_allocator_ || !dfs_allocator_->IsInitialized()) {
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);
    }
}

// 白名单 1：replica_type 校验
const bool supports_dfs_condition =
    replica_type == ReplicaType::DFS &&
    expected_replica_id != nullptr &&
    (use_kvcs_ || use_kvclient_);

// 白名单 2：target_pred 里同样要放宽（实际 :6328-6343）
auto target_pred = [this, replica_type, &client_id, expected_replica_id](
                       const Replica& r) {
    if (replica_type == ReplicaType::DFS) {
        return (use_kvcs_ || use_kvclient_) &&
               expected_replica_id != nullptr &&
               r.is_dfs_replica() && r.id() == *expected_replica_id;
    }
    // DISK / LOCAL_DISK 分支保持原样
    return false;
};
```

> **Master 侧实现约束**：
>
> - 不新增请求参数预检；参数合法性由 SDK 判定。
> - descriptor 与 KVCS 形状一致（`aligned_size = value_length`），不需要 `CheckedAlignUp` 或 `kvclient_config.h`。
> - 恢复门（`master_service.cpp:3434 / 3726 / 4014`）保持 KVCS-only，**不要**并入 `use_kvclient_`；kvclient 的恢复能力由启动期 `throw std::invalid_argument` 拒绝 `enable_oplog_` 兜底。
> - **不新增 nof 拒绝**。NOF 副本由 `nof_segment_manager_` 独立分配、经 `WriteMemoryAndNofReplicas` 传输，从不进对象存储后端，与 `use_kvclient_` 正交；`nof_replica_num > 0` 在非 `USE_NOF` 构建已由既有 `#ifndef USE_NOF` 分支（`:5163-5170`）拦截，在 `USE_NOF` 构建下未挂载 NOF segment 时由 `HasExpectedReplicaAllocation` 返回 `NO_AVAILABLE_HANDLE`。kvcs 后端从无等价门，新增一条只会造成后端不对称。
> - `PrepareWriteStart` 同时覆盖 `PutStart`、`UpsertStart` 与 `BatchPutStart`。
> - `EvictDiskReplica` / `BatchEvictDiskReplica` 以 `expected_replica_id = nullptr` 调用共享实现，DFS 永远被拒；PR2 不改变该行为，只有 `EvictDiskReplicaIfCurrent` 可用。

### 2.7 验收

| 场景 | 预期 | 层级 |
| --- | --- | --- |
| N=1024 零拷贝写 | 不暂存、不拷贝；适配器内按请求 `RegisterBuffers` 并只用返回的 handle；`StoreAsync` 成功 | 适配器单测 |
| 切片不连续 | 逐段校验 `iov[j].base == base + 已累加长度`；不满足逐项 `INVALID_PARAMS`，不注册、不提交 | 适配器单测 |
| 切片连续 | 同一分配切成多段 → 成功；`region.addr` = 首段基址、`region.size` = 总长 | 适配器单测 |
| SDK 拒绝无效请求 | 适配器不做业务参数校验、不补齐；按 SDK 状态映射 | 适配器单测 |
| 同批重复 key | 第一条受理，后续条目 `INVALID_PARAMS` | 适配器单测 |
| buffer 注册失败 | 该参与项 `INVALID_PARAMS` / `DFS_SERVICE_UNAVAILABLE`，不提交、不占用 key；其余项不受影响 | 适配器单测 |
| 写 entry 级失败 | `PutBatch` 终态逐项映射传 `is_write=true`：`ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` → `FILE_WRITE_FAIL`（不是 `OBJECT_NOT_FOUND`）；`ENTRY_RETRY_ADVISED` → `DFS_SERVICE_UNAVAILABLE` | 适配器单测 |
| 写提交/非终态状态 | 这两处传 `is_write=false`：提交状态与非终态 fan-out 都不可能携带 `ENTRY_*`，用写侧映射是空转 | 代码审查 |
| 写 task 级错误 | 参与项统一映射 task 状态；`PutBatch` 返回前用 `UnregisterBuffers` 注销全部 handle | 适配器单测 |
| 注销失败 | 只 `LOG(WARNING)`，不影响逐项结果、不重试 | 适配器单测 |
| 单条 `Put` / `PutV` | `Put` 转成单 iovec 调 `PutV`；`PutV` 走单元素 `PutBatch`，结果与批量路径一致；`Get` 仍 `NOT_SUPPORTED` | 适配器单测 |
| 已存在 key 覆盖写 | `StoreAsync` 直接覆盖；调用序列中不出现 `DeleteAsync` | 适配器单测（fake client） |
| 空 key / N=0 | 逐项 `INVALID_PARAMS`，不进入提交 | 适配器单测 |
| Init 前调用 `PutBatch` / `GetBatch` | 逐项 `DFS_SERVICE_UNAVAILABLE`，不空指针 | 适配器单测 |
| 读成功 | `GetBatch` → 注册目标 buffer → `LoadAsync` + `Wait`；逐项返回 N；返回前注销 handle | 适配器单测 |
| 读提交失败 | 逐项 `ToErrorCode(submit, false)`；调用方 buffer 未被触碰 | 适配器单测 |
| 读 task 级错误 | 不读 `entryStatus`；逐项统一映射 task 状态；返回前注销 handle | 适配器单测 |
| 读 miss | 适配器返回 `OBJECT_NOT_FOUND`；触发 miss 清理属于 PR3 | 单测 + PR3 集成 |
| `Exists` 存在/不存在 | `QueryAsync` entry 为 `ENTRY_KEY_EXIST` / `ENTRY_KEY_NOT_EXIST` → `true` / `false`；不得用 `ok()` 判断 | 适配器单测 |
| `Exists` 错误 | entry 级错误按 `ToErrorCode` 映射；空 key → `INVALID_PARAMS` | 适配器单测 |
| `ListKeys` | 仍为 `NOT_SUPPORTED` | 适配器单测 |
| kvclient + `enable_oplog` | Master 启动期 `throw std::invalid_argument`，拒绝启动 | 启动验收 |
| Master descriptor | `object_size=N`；`aligned_size=N`；`shard_idx=-1` | 集成 |
| 恢复门 | 保持 KVCS-only；kvclient 不做元数据恢复 | 代码审查 |

---

## PR3：Client 集成 + 测试

### 3.1 目标

把删除顺序改为 value-first、放宽 miss 清理与 Remove 门控、改名 `ReconcileMissingKvReplica`，并补齐单元/集成测试。

### 3.2 改动文件

| 文件 | 改动 |
| --- | --- |
| `include/client_service.h` | `ReconcileMissingKvcsReplica` → `ReconcileMissingKvReplica` |
| `src/client_service.cpp` | 改名（声明 + 2 处调用点 `:1626`、`:1936`）；`BatchRemove` 的 KVClient 分支；`Remove`/`RemoveAll`/`RemoveByRegex` 门控；`AttachHostId` |
| `tests/kvclient_object_storage_adapter_test.cpp` | 新增（含 `MakeCacheKey` 稳定性/小端断言） |
| `tests/CMakeLists.txt` | 新增测试目标（仅 SDK 存在时），并 `target_link_libraries(... Mooncake::kvclient)` |

### 3.3 类图

```mermaid
classDiagram
    direction TB

    class Client {
        -shared_ptr~DistributedStorageBackend~ dfs_storage_backend_
        +BatchRemove(keys, force) vector~expected~
        +Remove(key) expected~void~
        +RemoveAll() expected~long~
        +RemoveByRegex(regex) expected~long~
        -ReconcileMissingKvReplica(key, query, replica)
    }

    class DistributedStorageBackend {
        +UsesKvcs() bool
        +UsesKvClient() bool
        +BatchDeleteObjects(keys) vector~expected~
    }

    class MasterClient {
        +BatchRemove(keys, force) vector~expected~
        +EvictDiskReplicaIfCurrent(key, tenant, type, id) expected~bool~
    }

    Client o-- DistributedStorageBackend
    Client ..> MasterClient : RPC
```

### 3.4 流程图（BatchRemove）

```mermaid
flowchart TB
    A["Client::BatchRemove(keys, force)"] --> B{"UsesKvClient()?"}
    B -->|否| OLD["沿用现有路径：<br/>先删元数据，KVCS 再删 value"]
    B -->|是| C["value-first：BatchDeleteObjects(keys)"]
    C --> D{"逐项结果"}
    D -->|成功或 OBJECT_NOT_FOUND| E["加入 metadata_keys"]
    D -->|其他错误| F["results[i]=错误<br/>value 与元数据都保留"]
    E --> G["MasterClient::BatchRemove(metadata_keys, force)"]
    G --> H{"逐项元数据删除"}
    H -->|成功| I["results[i]=成功<br/>清 hot cache"]
    H -->|失败（lease 等）| J["results[i]=错误<br/>value 已删、元数据保留，靠 miss 自愈"]
    I --> K["回填原下标，返回"]
    J --> K
    F --> K
```

### 3.5 时序图（value-first 删除）

```mermaid
sequenceDiagram
    autonumber
    participant APP as 应用
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient
    participant MC as MasterClient
    participant M as MasterService

    APP->>C: BatchRemove(keys, force)
    C->>BE: BatchDeleteObjects(全部 keys)
    BE->>AD: DeleteBatch(keys)
    AD->>SDK: DeleteAsync + Wait
    SDK-->>AD: entryStatus[]
    AD-->>BE: OK / OBJECT_NOT_FOUND / 错误
    BE-->>C: 逐项结果
    C->>C: 成功项 → metadata_keys
    C->>MC: BatchRemove(metadata_keys, force)
    MC->>M: RPC
    M->>M: CheckRemovable（lease/就绪/复制任务）
    alt 允许
        M-->>MC: OK
        MC-->>C: OK
        C->>C: 清 hot cache
    else 拒绝
        M-->>MC: OBJECT_HAS_LEASE 等
        MC-->>C: 错误
        C->>C: 保留元数据，等 miss 自愈
    end
    C-->>APP: 逐 key 结果
```

### 3.6 伪代码

#### 3.6.1 BatchRemove

```cpp
std::vector<tl::expected<void, ErrorCode>> Client::BatchRemove(
    const std::vector<std::string>& keys, bool force) {
    std::vector<tl::expected<void, ErrorCode>> results(keys.size());
    if (hot_cache_) hot_cache_->BumpKeyGenerations(keys);
    const bool kvclient =
        dfs_storage_backend_ && dfs_storage_backend_->UsesKvClient();

    std::vector<std::string> metadata_keys;
    std::vector<size_t> metadata_indices;

    if (kvclient) {
        const auto deleted = dfs_storage_backend_->BatchDeleteObjects(keys);
        if (deleted.size() != keys.size()) {
            for (auto& r : results)
                r = tl::make_unexpected(ErrorCode::INTERNAL_ERROR);
            return results;
        }
        for (size_t i = 0; i < keys.size(); ++i) {
            if (deleted[i] ||
                deleted[i].error() == ErrorCode::OBJECT_NOT_FOUND) {
                metadata_keys.push_back(keys[i]);
                metadata_indices.push_back(i);
            } else {
                results[i] = tl::make_unexpected(deleted[i].error());
            }
        }
    } else {
        metadata_keys = keys;
        metadata_indices.resize(keys.size());
        std::iota(metadata_indices.begin(), metadata_indices.end(), 0);
    }

    if (!metadata_keys.empty()) {
        const auto master = master_client_.BatchRemove(metadata_keys, force);
        for (size_t j = 0; j < metadata_indices.size(); ++j) {
            results[metadata_indices[j]] =
                j < master.size() ? master[j]
                                  : tl::make_unexpected(ErrorCode::RPC_FAIL);
        }
    }

    if (!kvclient && dfs_storage_backend_ &&
        dfs_storage_backend_->UsesKvcs()) {
        std::vector<std::string> removed;
        std::vector<size_t> indices;
        for (size_t i = 0; i < keys.size(); ++i) {
            if (results[i]) { removed.push_back(keys[i]); indices.push_back(i); }
        }
        if (!removed.empty()) {
            const auto vals = dfs_storage_backend_->BatchDeleteObjects(removed);
            for (size_t j = 0; j < indices.size(); ++j) {
                if (j >= vals.size())
                    results[indices[j]] = tl::make_unexpected(ErrorCode::INTERNAL_ERROR);
                else if (!vals[j])
                    results[indices[j]] = vals[j];
            }
        }
    }

    if (hot_cache_) {
        std::vector<std::string> hot;
        for (size_t j = 0; j < metadata_indices.size(); ++j)
            if (results[metadata_indices[j]]) hot.push_back(metadata_keys[j]);
        if (!hot.empty()) hot_cache_->RemoveHotKeys(hot);
    }
    return results;
}
```

#### 3.6.2 miss 清理门控

```cpp
void Client::ReconcileMissingKvReplica(
    const std::string& key, const QueryResult& query,
    const Replica::Descriptor& replica) {
    if (!dfs_storage_backend_ ||
        !(dfs_storage_backend_->UsesKvcs() ||
          dfs_storage_backend_->UsesKvClient()) ||
        !replica.is_dfs_replica() ||
        !query.resolved_tenant_id.has_value()) {
        return;
    }
    auto r = master_client_.EvictDiskReplicaIfCurrent(
        key, *query.resolved_tenant_id, ReplicaType::DFS, replica.id);
    if (!r) {
        LOG(WARNING) << "conditional eviction failed, key=" << key
                     << ", error=" << toString(r.error());
    }
}
```

#### 3.6.3 门控放宽

```cpp
// Remove：单 key
if (!dfs_storage_backend_ ||
    !(dfs_storage_backend_->UsesKvcs() ||
      dfs_storage_backend_->UsesKvClient())) {
    // ...原有路径...
}

// RemoveAll / RemoveByRegex
if (dfs_storage_backend_ &&
    (dfs_storage_backend_->UsesKvcs() ||
     dfs_storage_backend_->UsesKvClient())) {
    return tl::make_unexpected(ErrorCode::NOT_SUPPORTED);   // 不删元数据
}

// AttachHostId：const 入参，改本地副本
ReplicateConfig Client::AttachHostId(const ReplicateConfig& config) const {
    ReplicateConfig client_cfg = config;
    if (dfs_storage_backend_ &&
        (dfs_storage_backend_->UsesKvcs() ||
         dfs_storage_backend_->UsesKvClient())) {
        client_cfg.dfs_replica_num = 1;
    }
    if (!host_id_.empty()) client_cfg.host_id = host_id_;
    return client_cfg;
}
```

#### 3.6.4 测试清单

PR2 保留的 9 个核心适配器用例：

| 用例 | 覆盖点 |
| --- | --- |
| `RegisterBuffersRegistersAndReleases` | 每请求注册、批末批量注销、handle 进入 `KVBuffer` |
| `RejectsEmptyKeyZeroLengthAndDuplicate` | 结构守卫与同批去重 |
| `RejectsNonContiguousSegments` | 切片不连续被拒，零注册零提交 |
| `SingleEntryUsesBatchPath` | `Put` / `PutV` 走批量路径 |
| `ReadSucceeds` | 读成功返回请求长度、返回前注销 |
| `ReadMissIsObjectNotFound` | `ENTRY_KEY_NOT_FOUND` → `OBJECT_NOT_FOUND` |
| `ExistsReturnsEntryCode` | 命中/未命中按 entry code 判定 |
| `UninitializedBatchFailsSafely` | 未 Init 时零 SDK 调用 |
| `WaitTimeoutReleasesBuffers` | 超时后仍注销 handle（失败即断链） |

PR3 承接的 19 个适配器用例（实现不变，仅调整归属）：

| 主题 | 用例 |
| --- | --- |
| 删除 | `DeleteSendsStringKeys`、`DeleteEntryFailureIsServiceUnavailable` |
| 连续切片与注册失败 | `AcceptsContiguousSegments`、`RegisterFailureIsolatesEntry`、`RegisterFailureDoesNotClaimKey`、`UnregisterFailureIsLoggedNotFatal` |
| 写结果映射 | `WriteTaskErrorMapsAll`、`WriteSubmitFailureKeepsGuardErrors`、`WriteEntryFailureKeepsOtherEntriesAndReleases`、`DeviceCapacityMapsToNoAvailableHandle`、`DeviceBusyIsServiceUnavailable`、`MediaFaultMapsByDataDirection` |
| 读结果映射 | `ReadSubmitFailureLeavesBufferUntouched`、`ReadTaskErrorMapsAll`、`ReadDataNotExistIsObjectNotFound` |
| 单条读与覆盖写 | `SingleEntryReadUsesBatchPath`、`OverwriteDoesNotPreDelete` |
| 查询错误与占位 | `ExistsErrors`、`ListKeysIsUnsupported` |

PR3 新增的 Client 级用例：

| 用例 | 覆盖点 |
| --- | --- |
| `ValueFirstDeleteOrder` | kvclient 下先删 value 再删元数据 |
| `ValueDeleteMissIsSuccess` | value 删除返回 `OBJECT_NOT_FOUND` 仍删除元数据 |
| `MetadataFailureKeepsValueDeleted` | 元数据删除被 lease 拒绝：value 已删、元数据保留 |
| `RemoveAllAndRegexAreNotSupported` | 两个接口 `NOT_SUPPORTED`，元数据不变 |
| `MissReconcileUsesObjectStorage` | 只有对象存储后端、DFS 副本且 tenant 已解析时触发 |

### 3.7 验收

| 场景 | 预期 |
| --- | --- |
| value 删除失败 | 该 key 不删元数据，两者保留可重试 |
| value 删除成功、元数据被 lease 拒绝 | value 已删、元数据保留；后续读 miss 自愈 |
| `RemoveAll` / `RemoveByRegex` | `NOT_SUPPORTED`，元数据完全未变 |
| miss 清理 | 仅 `use_kvcs_ \|\| use_kvclient_` 且 DFS 副本且 tenant 已解析时触发；ReplicaID 不匹配保留 R2 |

---

## 合并顺序与回滚

1. PR1 合并后：`kvclient` 配置可启动，读写返回 `NOT_SUPPORTED`，所有既有后端回归通过。
2. PR2 合并后：KVClient 后端端到端可用；Master 门控生效。
3. PR3 合并后：删除语义与 miss 自愈生效，测试补齐。

任一步回滚不需要数据迁移：配置项未启用时新代码路径不可达；已写入的 L3 对象不依赖 PR3 的 Client 逻辑。
