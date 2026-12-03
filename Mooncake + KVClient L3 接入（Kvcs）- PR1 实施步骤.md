# Mooncake + KVClient L3 接入（Kvcs）— PR1 实施步骤

版本：v1.2　日期：2026-12-03

对应设计文档：`Mooncake + KVClient L3 接入（Kvcs）- PR 实施设计.md`（PR1 章节）

代码基线：`Mooncake` `pr2-on-feat`（PR1 控制面）

---

## 0. 前提与决策

### 0.1 PR1 边界

PR1 只让 `fs_adapter_type=kvclient` 在运行时可达：

- 解析 `MOONCAKE_KVCLIENT_CONFIG`；
- 工厂创建适配器，`FileStorage` / `RealClient` 注入为 DFS；
- 适配器只实现控制面：`Init`、`waitForCompletion`、错误映射、`Delete` / `DeleteBatch`；
- 其余数据入口返回 `NOT_SUPPORTED`。

PR1 不做：Master 门控与描述符铸造（PR2）、`Put` / `Get` / `Exists` 数据路径（PR2）、Client 删除路径接入（PR2/PR3）、内存注册（PR2）、SDK 相关单元测试（PR3）。

### 0.2 固定决策

| 项 | 决策 |
| --- | --- |
| SDK 配置 | 必须 `keyResolution.engine == GENERIC` 且 `useBatchIoForSingleKey`，否则 `Init` 返回 `INVALID_PARAMS` |
| key | 交给 SDK `kv::CacheKey::FromString`，适配器不自算 hash |
| `Delete` | PR1 实现；`Delete` = `DeleteBatch` 单条包装 |
| 超时 | `Wait(task_id, 0)` 使用 SDK `defaultWaitTimeoutMs`；适配器不设超时 |
| 配置层测试 | 随 PR1；不依赖 SDK |

### 0.3 分支

```bash
git switch main
git switch -c feat/kvclient-pr1
```

---

## 1. 实施顺序

| # | 内容 | 主要文件 |
| --- | --- | --- |
| 1 | 环境变量 | `mooncake-common/include/environment_variables.h` |
| 2 | 配置单元 | `mooncake-store/include/storage/distributed/kvclient/kvclient_config.h` |
| 3 | 适配器头 + SDK-free 工厂头 | 同目录 `kvclient_object_storage_adapter.h`、`kvclient_adapter_factory.h` |
| 4 | 适配器实现 | `mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp` |
| 5 | 配置、工厂、注入 | 7 个既有文件 |
| 6 | CMake | `mooncake-store/src/CMakeLists.txt` |
| 7 | 测试 | 配置层单测 |
| 8 | 构建验证 | `cmake` |
| 9 | PR 提交 | PR 描述 |

---

## 2. 步骤 1：环境变量

文件：`mooncake-common/include/environment_variables.h`

```cpp
struct KvClientEnvironmentVariables {
    MC_DEFINE_ENV_VAR(std::string, MOONCAKE_KVCLIENT_CONFIG);
};
```

- 必须位于文件末尾 `#undef MC_DEFINE_ENV_VAR` 之前。
- 只新增这一个变量；不注册到 `default_config.h`。

---

## 3. 步骤 2：配置单元

新增 `mooncake-store/include/storage/distributed/kvclient/kvclient_config.h`：header-only，不含任何 SDK 头。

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

`Validate()` 只检查 `config_path` 非空；对象大小与 512B 对齐由 SDK 判定。

---

## 4. 步骤 3：适配器头与工厂头

### 4.1 适配器头

新增 `mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h`。该头包含 SDK，只允许 SDK 开启的 TU 包含。

```cpp
inline constexpr char kKvClientAdapterName[] = "kvclient";

class KvClientObjectStorageAdapter final : public ObjectStorageAdapter {
   public:
    explicit KvClientObjectStorageAdapter(KvClientAdapterConfig config = {});
    KvClientObjectStorageAdapter(KvClientAdapterConfig config,
                                 std::unique_ptr<kv::KvClient> client);
    ~KvClientObjectStorageAdapter() override;

    // 全部纯虚函数 override：Put / PutV / PutBatch / Get / GetBatch /
    // Exists / Delete / DeleteBatch / ListKeys（签名见 object_storage_adapter.h）
    tl::expected<void, ErrorCode> Init() override;
    const char* GetName() const override { return kKvClientAdapterName; }

   private:
    struct Completion {
        std::vector<kv::Status> entryStatus;
    };
    Completion waitForCompletion(kv::TaskId task_id, size_t entry_count);
    static ErrorCode ToErrorCode(const kv::Status& status);

    KvClientAdapterConfig config_;
    std::unique_ptr<kv::KvClient> kv_client_;
    bool initialized_ = false;
};
```

- `GetName` 必须是 `const char* GetName() const override`。
- 必须 override 全部纯虚函数，否则类保持抽象。
- 注入构造是 PR3 fake SDK 测试的接缝，PR1 即声明。
- PR2 追加：`RegisterMemory` / `UnregisterMemory`、`struct Region`、`FindHandle`、`regions_mutex_`、`regions_`。PR1 不含。

### 4.2 工厂头

新增 `mooncake-store/include/storage/distributed/kvclient/kvclient_adapter_factory.h`：SDK-free，是 `storage_backend.cpp` 唯一可包含的 kvclient 头。

```cpp
tl::expected<std::unique_ptr<ObjectStorageAdapter>, ErrorCode>
CreateKvClientObjectStorageAdapter();
```

---

## 5. 步骤 4：适配器实现

新增 `mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp`。

### 5.1 Init

```cpp
tl::expected<void, ErrorCode> KvClientObjectStorageAdapter::Init() {
    if (initialized_) return {};
    if (!config_.Validate())
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);

    // 注入 client（测试缝）：只校验适配器配置
    if (kv_client_) {
        initialized_ = true;
        return {};
    }

    auto client = kv::CreateKvClient();
    if (!client) return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

    kv::KvClientConfig cfg;
    if (!kv::KvClientConfig::LoadFromFile(config_.config_path, cfg).ok() ||
        cfg.keyResolution.engine != kv::InferenceEngine::GENERIC ||
        !cfg.useBatchIoForSingleKey) {
        return tl::make_unexpected(ErrorCode::INVALID_PARAMS);
    }

    // Init 非幂等；成功后才提交到成员，重试从新 client 开始
    if (!client->Init(cfg).ok())
        return tl::make_unexpected(ErrorCode::DFS_SERVICE_UNAVAILABLE);

    kv_client_ = std::move(client);
    initialized_ = true;
    return {};
}
```

- 不覆盖 SDK 配置；GENERIC resolver 与 batch 协议是硬性前提。
- 失败路径不留下“非空但未初始化”的 `kv_client_`。

### 5.2 析构

```cpp
KvClientObjectStorageAdapter::~KvClientObjectStorageAdapter() {
    if (kv_client_) kv_client_->Shutdown();
}
```

PR2 在 `Shutdown` 前追加 region 反注册。

### 5.3 错误映射

`static ErrorCode ToErrorCode(const kv::Status&)`：

| SDK `StatusCode` | `ErrorCode` |
| --- | --- |
| `TIMEOUT`、`CQE_IO_TIMEOUT` | `RPC_TIMEOUT` |
| `NOT_FOUND`、`NOT_INITIALIZED`、`CONNECTION_ERROR`、`BUFFER_NOT_REGISTERED`、`RESOURCE_BUSY`、`CQE_RESOURCE_BUSY`、`CQE_WRITE_FAULT` | `DFS_SERVICE_UNAVAILABLE` |
| `ENTRY_DELETE_FAILED`、`ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` |
| `ENTRY_KEY_NOT_FOUND`、`ENTRY_DATA_NOT_EXIST`、`CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` |
| `ENTRY_NO_RETRY_ADVISED`、`IO_ERROR`、`INTERNAL_ERROR`、`UNSUPPORTED`、`BUFFER_NOT_SUPPORTED`、`CQE_INTERNAL_ERROR`、`CQE_INVALID_COMMAND_OPCODE`、`CQE_INVALID_FIELD_IN_COMMAND`、`CQE_CHECK_RESULT_BUFFER`、`CQE_KEY_ALREADY_EXISTED`、其他 | `INTERNAL_ERROR` |

- `NOT_FOUND` 是路由/视图错误，不是对象 miss；不得映射为 `OBJECT_NOT_FOUND`。
- 写方向的 store 专用码由 `PutBatch` 内的局部 lambda `to_error` 覆盖，不进入本函数。

### 5.4 waitForCompletion

```cpp
kv::TaskResult result;
const auto wait_status = kv_client_->Wait(task_id, 0, result);
const auto code = wait_status.ok() ? result.status.code : wait_status.code;
const kv::Status& task_status = wait_status.ok() ? result.status : wait_status;

Completion completion;
if (code == kv::StatusCode::OK || code == kv::StatusCode::PARTIAL_FAILED) {
    if (result.entryStatus.size() != entry_count) {
        completion.entryStatus.assign(entry_count,
            kv::Status::Error(kv::StatusCode::INTERNAL_ERROR,
                              "entry count mismatch"));
        return completion;
    }
    completion.entryStatus = std::move(result.entryStatus);
    return completion;
}
// Wait 在任何结果下都消费 task；非 OK 的 task 级错误逐项填充
completion.entryStatus.assign(entry_count, task_status);
return completion;
```

- 只有 `OK` / `PARTIAL_FAILED` 读取 `result.entryStatus`；其余 task 级错误逐项传播。

### 5.5 删除

`DeleteBatch`：

1. `!initialized_ || !kv_client_` → 全批 `DFS_SERVICE_UNAVAILABLE`；
2. 空输入 → 空结果；
3. 任一 key 为空 → 全批 `INVALID_PARAMS`；
4. `kv::CacheKey::FromString(key)`；
5. `DeleteAsync` 提交失败 → 全批 `ToErrorCode(submit)`；
6. `waitForCompletion` 后逐项回填；`OK` 或 `CQE_KEY_NOT_EXIST` 视为成功。

`Delete`：

```cpp
std::array<std::string, 1> keys{key};
auto results = DeleteBatch(keys);
return results.empty() ? tl::make_unexpected(ErrorCode::INVALID_PARAMS)
                       : std::move(results.front());
```

### 5.6 占位方法

`Put`、`PutV`、`PutBatch`、`Get`、`GetBatch`、`Exists`、`ListKeys` 返回按请求数填充的 `NOT_SUPPORTED`；PR2 替换数据路径。

### 5.7 工厂

```cpp
tl::expected<std::unique_ptr<ObjectStorageAdapter>, ErrorCode>
CreateKvClientObjectStorageAdapter() {
    auto config = KvClientAdapterConfig::FromEnvironment();
    if (!config) return tl::make_unexpected(config.error());
    return std::make_unique<KvClientObjectStorageAdapter>(*config);
}
```

工厂返回 `unique_ptr<ObjectStorageAdapter>`；调用方必须包装进 `DistributedStorageBackend`。

---

## 6. 步骤 5：配置、工厂与注入

### 6.1 `mooncake-store/include/config/distributed_storage_config.h`

```cpp
bool UsesObjectStorage() const {
    return fs_adapter_type == "oss" || fs_adapter_type == "s3" ||
           fs_adapter_type == "kvcs-lowlevel" ||
           fs_adapter_type == "kvclient";
}
bool UsesKvcs() const { return fs_adapter_type == "kvcs-lowlevel"; }
bool UsesKvClient() const { return fs_adapter_type == "kvclient"; }
```

### 6.2 `mooncake-store/src/config/distributed_storage_config.cpp`

在 KVCS 分支旁新增，放在 `fsdir` 检查之前：

```cpp
if (UsesKvClient()) {
    if (!single_tenant) {
        // 原始 user key 不经 TenantId 作用域化；多租户会跨租户碰撞
        LOG(ERROR) << "DistributedStorageConfig: KVClient requires "
                      "single_tenant=true";
        return false;
    }
    // KVClient 没有 capacity API，不要求 eviction_check_interval
    return true;
}
```

### 6.3 `mooncake-store/src/config/file_storage_config.cpp`

只对 KVCS / KVClient 跳过本地目录校验；不要放宽到 `UsesObjectStorage()`，否则会改变 oss/s3 行为。

```cpp
bool uses_remote_object_storage = false;
if (storage_backend_type == StorageBackendType::kDistributed) {
    const auto distributed_config =
        DistributedStorageConfig::FromEnvironment();
    uses_remote_object_storage = distributed_config.UsesKvcs() ||
                                 distributed_config.UsesKvClient();
}
if (!uses_remote_object_storage) {
```

### 6.4 `mooncake-store/include/storage/distributed/distributed_storage_backend.h`

```cpp
bool UsesKvClient() const {
    return UsesObjectStorage() && distributed_config_.UsesKvClient();
}
```

### 6.5 `mooncake-store/src/storage_backend.cpp`

- 只在 `#ifdef MOONCAKE_HAVE_KVCLIENT_SDK` 内包含 `kvclient_adapter_factory.h`；
- 不包含 `kvclient_object_storage_adapter.h`；
- 在 `UsesKvcs()` 分支后新增：

```cpp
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
```

### 6.6 `mooncake-store/src/file_storage.cpp`

```cpp
config_.enable_dfs = !distributed_backend->UsesObjectStorage() ||
                     distributed_backend->UsesKvcs() ||
                     distributed_backend->UsesKvClient();
```

### 6.7 `mooncake-store/src/real_client.cpp`

```cpp
const bool enable_kvcs = distributed_config.UsesKvcs();
const bool enable_kvclient = distributed_config.UsesKvClient();
if (enable_ssd_offload || enable_kvcs || enable_kvclient) {
    auto file_storage_config = FileStorageConfig::FromEnvironment();
    if (enable_kvcs || enable_kvclient) {
        file_storage_config.storage_backend_type =
            StorageBackendType::kDistributed;
    }
    // ...
}
```

两个 `if` 必须同时覆盖 `enable_kvclient`；漏掉强制 `kDistributed` 会静默回落到 bucket 后端。

---

## 7. 步骤 6：CMake

文件：`mooncake-store/src/CMakeLists.txt`

### 7.1 检测

| 变量 / 目标 | 作用 |
| --- | --- |
| `MOONCAKE_KVCLIENT_SDK_FOUND` | 结果；`PARENT_SCOPE` 传出 |
| `MOONCAKE_KVCLIENT_SDK_ROOT` | 源码树或安装前缀；同时读取同名环境变量 |
| `MOONCAKE_KVCLIENT_REQUIRED` | `ON` 时缺失即 `FATAL_ERROR` |
| `MOONCAKE_KVCLIENT_INCLUDE_DIR` / `_LIBRARY` / `_TRANSPORT_LIBRARY` | 显式覆盖 |
| `Mooncake::kvclient` | 导入目标（pkg-config `kvclient` 或 `UNKNOWN IMPORTED`） |

检测顺序：pkg-config → `find_path(kv_client.h)` + `find_library(kv_client[, kv_transport])`。

- SDK 不生成 `kvclient.pc`；主路径是 `MOONCAKE_KVCLIENT_SDK_ROOT`（`kv_semantics/include`、`build/src`）。
- `REQUIRED=ON` 或显式设置 `SDK_ROOT` 时缺失 → configure 失败；否则只禁用适配器并打印提示。

### 7.2 条件源（必须在 `add_library(mooncake_store_client_objects ...)` 之前）

```cmake
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  list(APPEND MOONCAKE_STORE_CLIENT_SOURCES
       storage/distributed/kvclient/kvclient_object_storage_adapter.cpp)
endif()
```

### 7.3 define / link

```cmake
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  target_compile_definitions(mooncake_store_client_objects
                             PRIVATE MOONCAKE_HAVE_KVCLIENT_SDK=1)
  target_link_libraries(mooncake_store_client_objects
                        PRIVATE Mooncake::kvclient)
  # OBJECT-library PRIVATE links do not propagate to the final link.
  target_link_libraries(mooncake_store PRIVATE Mooncake::kvclient)
endif()
```

- `mooncake_store_master` 不链接 KVClient SDK。
- 适配器源不得放入 `MOONCAKE_STORE_SHARED_SOURCES`（该对象库进入 master）。
- SDK 缺失时适配器 TU 不编译，工厂 `#else` 分支不引用任何 SDK 符号。

---

## 8. 步骤 7：测试

### 8.1 PR1 必带（不依赖 SDK）

`mooncake-store/tests/distributed_storage_config_test.cpp`：

| 用例 | 预期 |
| --- | --- |
| `fs_adapter_type = "kvclient"` | `Validate()` 通过；`UsesObjectStorage()` 与 `UsesKvClient()` 为真 |
| `kvclient` + `single_tenant=false` | `Validate()` 失败 |
| `kvclient` + 空/相对 `fsdir` | 不被拒绝 |
| `kvclient` + `ValidateForAllocator()` | 返回 false |
| 默认配置 | `UsesKvClient()` 为假，既有断言不变 |

SDK 缺失构建中，`tests/CMakeLists.txt` 给 `distributed_storage_config_test` 定义 `MOONCAKE_KVCLIENT_TEST_NO_SDK=1`；用例设置 `MOONCAKE_DFS_FS_ADAPTER=kvclient`，断言 `CreateStorageBackend` 返回 `NOT_SUPPORTED`。

### 8.2 留 PR3（需 SDK）

`kvclient_object_storage_adapter_test.cpp`：`Wait` 传 0、entry 数不匹配、task 级错误逐项传播、`DeleteBatch` 守卫、错误映射。测试目标只在 SDK 存在时创建。

---

## 9. 步骤 8：构建验证

### 9.1 SDK 缺失构建（PR1 主门槛）

```bash
cmake -S . -B build -DWITH_STORE=ON -DBUILD_UNIT_TESTS=ON
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
```

必须确认：

- 适配器 TU 未编译；
- `mooncake_store_master` 无 kvclient 依赖；
- 既有后端测试全绿；
- `MOONCAKE_DFS_FS_ADAPTER=kvclient` 时工厂返回 `NOT_SUPPORTED`。

### 9.2 SDK 存在构建

```bash
cmake -S . -B build-sdk -DWITH_STORE=ON -DBUILD_UNIT_TESTS=ON \
  -DMOONCAKE_KVCLIENT_SDK_ROOT=/path/to/kv_semantics \
  -DMOONCAKE_KVCLIENT_REQUIRED=ON
cmake --build build-sdk -j"$(nproc)"
```

确认 `MOONCAKE_HAVE_KVCLIENT_SDK` 生效、`mooncake_store_client_objects` 与 `mooncake_store` 都链到 `Mooncake::kvclient`。

### 9.3 提交前格式检查

```bash
pre-commit run --files <本次改动文件>
```

不要使用 `pre-commit run --all-files`。

---

## 10. 步骤 9：PR 提交

- 标题：`[Store] Add kvclient backend wiring and adapter control plane`
- PR 描述写清：
  - Master 未改，端到端读写不可用；
  - `Put/PutV/PutBatch/Get/GetBatch/Exists/ListKeys` 返回 `NOT_SUPPORTED`；
  - SDK 缺失时工厂返回 `NOT_SUPPORTED`；
  - `MOONCAKE_ENABLE_DFS=1` + oplog/snapshot 不适用于 kvclient；
  - 适配器不设独立 `Wait` 超时。
- 使用 `.github/pull_request_template.md`，人工逐行审阅。

---

## 11. 验收清单

| 项 | 通过标准 |
| --- | --- |
| 配置可达 | `fs_adapter_type=kvclient` 通过 `DistributedStorageConfig::Validate()` |
| 工厂可达 | 有 SDK 时创建 adapter；无 SDK 时 `NOT_SUPPORTED` |
| CMake 检测 | 无 `kvclient.pc` 时仍可经 `SDK_ROOT` / include / library 编译适配器 |
| 注入可达 | `FileStorage::enable_dfs` 为真并调用 `SetDfsStorageBackend` |
| Init 门禁 | 非 GENERIC 或未启用 batch 协议 → `INVALID_PARAMS`；SDK Init 失败 → `DFS_SERVICE_UNAVAILABLE` |
| 错误映射 | `NOT_FOUND` → `DFS_SERVICE_UNAVAILABLE`；entry 级 key-not-found → `OBJECT_NOT_FOUND` |
| 删除 | `Delete` / `DeleteBatch` 可用；未 Init 时全批 `DFS_SERVICE_UNAVAILABLE` |
| 读写 | 七个数据入口返回 `NOT_SUPPORTED` |
| CMake | define/link 在 client objects；最终库再链；master 不链 |
| 回归 | 既有后端与单测全绿；SDK 缺失构建无未定义符号 |

---

## 12. 已知风险

| 风险 | 处理 |
| --- | --- |
| SDK 未打包，无 `kvclient.pc` 且头文件未安装 | 用 `MOONCAKE_KVCLIENT_SDK_ROOT` 指向源码树/安装前缀，或显式 include/library；`REQUIRED=ON` 或显式 `SDK_ROOT` 让缺失在 configure 失败 |
| SDK `Wait` 默认超时较短 | 在 SDK client 配置中提高 `waitTimeoutMs` / `timeoutMs`；适配器不覆盖 |
| `MOONCAKE_DISTRIBUTED_HEALTH_CHECK=1` | PR1 未实现 `CheckHealth`，返回 `NOT_SUPPORTED`；必须关闭 |
| Master 未识别 kvclient | PR1 不要启用 `MOONCAKE_ENABLE_DFS=1`；端到端等 PR2 |
| `DeleteBatch` 在 PR1 生产路径不可达 | Client 删除路径到 PR2/PR3 才接入；PR1 通过直接调用后端/适配器验收 |
