# Mooncake + KVClient L3 接入设计方案

版本：v8.0（文件名沿用 v3）　更新日期：2026-12-04
代码基线：`Mooncake_l3_pr3` @ `d8436df5`（已推送 `origin/PR3`），基于 `pr2-on-feat` @ `6512481e`。行号以此为准，换基线须重新 grep。

PR1 配置与控制面、PR2 数据面与内存注册、PR3 删除语义均已落地。全文 10 张图经 mermaid 解析器校验通过。

---

# 1 概述

## 1.1 需求分析

L3 的 `DistributedStorageBackend` 已支持 `hf3fs` / `posix` / `oss` / `s3` / `kvcs-lowlevel`。对象存储类后端只依赖 `UsesObjectStorage()`，经 `ObjectStorageAdapter` 按逻辑 key 读写，Master 只维护「key → 逻辑 DFS 副本」目录。本方案把 KVClient SDK（Host RDMA 直连）接入为共享 L3。

关键约束：

| 约束 | 落点 |
| --- | --- |
| key 映射 `kv::CacheKey::FromString`，SDK GENERIC resolver 以 XXH64（seed 5381）哈希为 8B 小端 key | §3.1 |
| 零拷贝：调用方**预注册**内存，适配器 `FindHandle` 查表取 handle，不注册不拷贝 | §3.2 |
| 写路径 iov 必须**物理连续**（SDK 每 entry 只接受一段连续 region） | §3.2 |
| 单 key 也走 batch 协议（`Init` 要求 `useBatchIoForSingleKey`） | §3.3 |
| 只增平级 `UsesKvClient()` / `use_kvclient_`，不引入合并谓词 | §3.3、§3.5 |
| GPU 写先 D2H 拷入已注册 arena 块；无块则该 key 失败 | §3.2 |
| value 长度须 512B 对齐（调用方契约，裁决 D-1） | §3.4 |
| `MOONCAKE_DISTRIBUTED_HEALTH_CHECK` 须为 false（裁决 D-2） | §3.4 |
| 不支持 snapshot / OpLog 恢复，启动期 `throw` | §3.5 |
| 删除 value-first（kvclient）；KVCS 仍 metadata-first | §3.6 |

**已裁决**：D-1 512B 对齐由调用方保证，适配器不校验不补齐；D-2 不 override `CheckHealth()`，靠部署关闭开关。两者代码均保持现状。

## 1.2 用户使用场景分析

| 编号 | 场景 | 副本配置 |
| --- | --- | --- |
| S1 | 两副本写 + 跨 Client 读 L3 | `replica_num=1, dfs=1` |
| S2 | DFS-only 写读 | `replica_num=0, dfs=1` |
| S3 | 显式删除（value-first） | — |
| S4 | 整值替换 Upsert | — |
| S5 | 读 miss 自愈 | — |
| S6 | 批量读写删 | — |
| S7 | 存在性查询 | — |

**不支持**：范围读 / `GetRange`（对象路径按 `object_size` 整读）、key 枚举（`ListKeys` → `NOT_SUPPORTED`）、`RemoveAll` / `RemoveByRegex`（kvclient → `NOT_SUPPORTED`）、元数据恢复、容量水位淘汰、多租户（要求 `single_tenant=true`）、多 slice 读与非连续多 host slice 写（未注册 / 连续性校验拒绝）。

---

# 2 设计描述

## 2.1 设计

### 2.1.1 逻辑模型

`KvClientObjectStorageAdapter` 与 `KvcsObjectStorageAdapter` 平级，同实现 `ObjectStorageAdapter`，由工厂按 `fs_adapter_type` 创建。实线=调用与 I/O，虚线=元数据交互；灰=复用，黄=修改，绿=新增。

```mermaid
flowchart TB
    subgraph Request["请求端进程"]
        A["应用<br/>CPU buffer / slices"]
        R["RealClient<br/>应用 API、buffer 注册"]
        C["Client<br/>副本读写、逐 key 收尾<br/>GPU staging、删除路由"]
        RPC["MasterClient<br/>元数据 RPC"]
        TE["TransferWrite / TransferRead"]
        B["DistributedStorageBackend<br/>BatchWrite / BatchRead / BatchDeleteObjects<br/>长度校验、多切片 staging"]
        O["ObjectStorageAdapter<br/>按逻辑 key 读写"]
        K["KvClientObjectStorageAdapter<br/>CacheKey、regions_ + FindHandle<br/>零拷贝 I/O、结果映射"]
        SDK["KVClient<br/>CacheKey 路由、Host RDMA"]

        A <-->|"Put / Get / Remove"| R
        R <--> C
        C -.-> RPC
        C <-->|"MEMORY 副本"| TE
        C <-->|"key + 描述符 + CPU slices"| B
        B <-->|"PutBatch / GetBatch / DeleteBatch"| O
        O <--> K
        K <-->|"RegisterRegions / 提交 / Wait / UnregisterRegions"| SDK
    end

    subgraph Master["Master 进程（不接 SDK）"]
        M["MasterService<br/>申请、发布、查询、元数据删除<br/>use_kvclient_ 分支"]
        META["对象目录<br/>key、长度、ReplicaID、状态、读取租约"]

        M -.->|"查询与更新"| META
    end

    RAM["Mooncake 内存池<br/>L2"]
    S["远端 KV 存储<br/>L3"]

    RPC -.->|"PutStart / PutEnd / PutRevoke<br/>GetReplicaList / Remove<br/>EvictDiskReplicaIfCurrent"| M
    M -.->|"副本描述符、租约、操作结果"| RPC
    TE <-->|"数据传输"| RAM
    SDK <-->|"KV 协议与 value 数据"| S

    classDef existing fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef changed fill:#fff4cc,stroke:#b58105,color:#111827;
    classDef added fill:#e3f5e8,stroke:#28864b,color:#111827;
    class A,RPC,TE,O,META,RAM,S,SDK existing;
    class R,C,B,M changed;
    class K added;
```

### 2.1.2 Client 侧类图

适配器只做 key 编码、Region 查表与结果映射；内存注册由调用方经 `Client` 转发。

```mermaid
classDiagram
    direction TB

    class DistributedStorageConfig["DistributedStorageConfig"] {
        +fs_adapter_type
        +object_storage_config_path
        +UsesObjectStorage()
        +UsesKvcs()
        +UsesKvClient()
        +Validate()
    }
    class KvClientAdapterConfig["KvClientAdapterConfig"] {
        +config_path
        +FromEnvironment()
        +Validate()
    }
    class FileStorage {
        -storage_backend_
        -client_
        +FileStorage(config, client, local_rpc_addr, ...)
        +Init()
    }
    class Client {
        -dfs_storage_backend_
        -dfs_staging_allocator_
        +SetDfsStorageBackend(backend)
        +SetDfsStagingAllocator(allocator)
        +RegisterDfsMemory(ptr, size, permanent)
        +UnregisterDfsMemory(ptr)
        -WriteDfsReplicas(keys, slice_lists, descriptors)
        +BatchRemove(keys, force)
        -ReconcileMissingKvReplica(key, query_result, replica_descriptor)
    }
    class DistributedStorageBackend {
        -object_storage_adapter_
        -distributed_config_
        +Init()
        +BatchWrite(requests)
        +BatchRead(requests)
        +BatchDeleteObjects(keys)
        +UsesObjectStorage()
        +UsesKvcs()
        +UsesKvClient()
        +RegisterObjectMemory(ptr, size, permanent)
        +UnregisterObjectMemory(ptr)
    }
    class ObjectStorageAdapter {
        +Put(key, data)
        +PutV(key, iov, iovcnt)
        +PutBatch(requests)
        +Get(key, buf, len)
        +GetBatch(requests)
        +Delete(key)
        +DeleteBatch(keys)
        +Exists(key)
        +ListKeys()
        +Init()
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        +CheckHealth()
        +GetName()
    }
    class KvClientObjectStorageAdapter {
        -config_
        -kv_client_
        -initialized_
        -regions_mutex_
        -regions_
        +Put(key, data)
        +PutV(key, iov, iovcnt)
        +PutBatch(requests)
        +Get(key, buf, len)
        +GetBatch(requests)
        +Exists(key)
        +Delete(key)
        +DeleteBatch(keys)
        +ListKeys()
        +Init()
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        +GetName()
        +~KvClientObjectStorageAdapter()
        -FindHandle(ptr, size)
        -waitForCompletion(task_id, entry_count)
        -ToErrorCode(status)
    }
    class Region {
        +base
        +size
        +handle
        +permanent
    }
    class SdkKvClient["kv::KvClient"] {
        +Init(config)
        +StoreAsync(entries, task_id, options)
        +LoadAsync(entries, task_id, options)
        +DeleteAsync(keys, task_id, options)
        +QueryAsync(keys, task_id, options)
        +Wait(task_id, timeout, result)
        +RegisterRegions(regions, out)
        +UnregisterRegions(handles)
        +Shutdown()
    }
    class SdkKvClientConfig["kv::KvClientConfig"] {
        +LoadFromFile(path, config)
        +keyResolution
        +useBatchIoForSingleKey
    }

    FileStorage o-- DistributedStorageBackend : "storage_backend_（dynamic_cast）"
    FileStorage --> Client : "注入 DFS 后端"
    Client o-- DistributedStorageBackend : "共享持有"
    DistributedStorageBackend *-- DistributedStorageConfig : "保存配置"
    DistributedStorageBackend *-- ObjectStorageAdapter : "持有对象适配器"
    ObjectStorageAdapter <|-- KvClientObjectStorageAdapter
    KvClientObjectStorageAdapter *-- KvClientAdapterConfig : "保存配置"
    KvClientObjectStorageAdapter *-- SdkKvClient : "持有 SDK 实例"
    KvClientObjectStorageAdapter *-- Region : "regions_"
    KvClientObjectStorageAdapter ..> SdkKvClientConfig : "LoadFromFile"
    KvClientObjectStorageAdapter ..> SdkKvClient : "Init(cfg)"
    DistributedStorageConfig ..> KvClientObjectStorageAdapter : "工厂按配置创建"

    style DistributedStorageConfig fill:#fff4cc,stroke:#b58105,color:#111827
    style FileStorage fill:#fff4cc,stroke:#b58105,color:#111827
    style Client fill:#fff4cc,stroke:#b58105,color:#111827
    style KvClientObjectStorageAdapter fill:#e3f5e8,stroke:#28864b,color:#111827
    style KvClientAdapterConfig fill:#e3f5e8,stroke:#28864b,color:#111827
    style Region fill:#e3f5e8,stroke:#28864b,color:#111827
    style DistributedStorageBackend fill:#fff4cc,stroke:#b58105,color:#111827
    style ObjectStorageAdapter fill:#fff4cc,stroke:#b58105,color:#111827
    style SdkKvClient fill:#f3f4f6,stroke:#6b7280,color:#111827
    style SdkKvClientConfig fill:#f3f4f6,stroke:#6b7280,color:#111827
```

| 类 | 接口与改动 | 状态 |
| --- | --- | --- |
| `DistributedStorageConfig` | `UsesObjectStorage()` 加入 `"kvclient"`；新增平级 `UsesKvClient()`（`distributed_storage_config.h:27-33`）；`Validate()` 增加 kvclient 分支（`distributed_storage_config.cpp:78-92`） | PR1 |
| `KvClientAdapterConfig` | header-only，不含 SDK 头（`kvclient_config.h`，31 行）；只有 `config_path` | PR1 |
| `CreateStorageBackend` | `UsesKvClient()` 分支包在 `#ifdef MOONCAKE_HAVE_KVCLIENT_SDK`（`storage_backend.cpp:7220-7229`） | PR1 |
| `FileStorage` | `enable_dfs` 加入 `UsesKvClient()` 并注入后端（`file_storage.cpp:164-166`） | PR1 |
| `DistributedStorageBackend` | 新增 `UsesKvClient()` 与注册转发（`distributed_storage_backend.h:78-96`） | PR2 |
| `ObjectStorageAdapter` | 新增 `RegisterMemory` / `UnregisterMemory` 虚函数，默认 `NOT_SUPPORTED`（`object_storage_adapter.h:136-145`） | PR2 |
| `KvClientObjectStorageAdapter` | 新增；控制面 PR1，数据面与 Region 表 PR2（§3.2） | PR1+PR2 |
| `Client` | 新增 `RegisterDfsMemory` / `UnregisterDfsMemory` / `SetDfsStagingAllocator`；`WriteDfsReplicas` arena staging | PR2 |
| `Client` 删除语义 | `BatchRemove` value-first | 已落地 |
| `kv::KvClient` | SDK 不改。使用 `StoreAsync` / `LoadAsync` / `DeleteAsync` / `QueryAsync` / `Wait` / `RegisterRegions` / `UnregisterRegions` / `Shutdown` | — |

### 2.1.3 Master 侧类图

Master 管理逻辑 DFS 副本，**不接 SDK**、不做容量淘汰。kvclient 下 descriptor 的 `file_path` 空、`offset=0`、`shard_idx=-1`、`object_size=aligned_size=N`。

```mermaid
classDiagram
    direction TB

    class MasterService["MasterService"] {
        -use_kvcs_
        -use_kvclient_
        -enable_dfs_
        +PutStart(...)
        +PutEnd(...)
        +PutRevoke(...)
        +GetReplicaList(...)
        +Remove(...)
        +BatchRemove(...)
        +EvictDiskReplicaIfCurrent(...)
        -InitDfsAllocatorFromEnvironment(config)
        -PrepareWriteStart(...)
        -AllocateReplicas(...)
        -EvictDiskReplicaImpl(...)
    }
    class DistributedStorageConfig["DistributedStorageConfig"] {
        +UsesKvcs()
        +UsesKvClient()
        +FromEnvironment()
    }
    class ObjectMetadata["ObjectMetadata"] {
        +client_id
        +VisitReplicas(...)
        +GrantReadLease(...)
        +IsLeaseExpired(now)
    }
    class Replica["Replica"] {
        +id()
        +status()
        +is_dfs_replica()
        +get_dfs_descriptor()
    }
    class ReplicaDescriptor["Replica::Descriptor"] {
        +id
        +status
        +get_dfs_descriptor()
    }
    class DistributedFSDescriptor["DistributedFSDescriptor"] {
        +file_path
        +offset
        +object_size
        +aligned_size
        +shard_idx
    }

    MasterService ..> DistributedStorageConfig : "配置与后端选择"
    MasterService --> ObjectMetadata : "查询与更新对象目录"
    ObjectMetadata *-- Replica : "保存各类副本"
    MasterService ..> ReplicaDescriptor : "返回副本描述符"
    Replica ..> ReplicaDescriptor : "生成描述符"
    ReplicaDescriptor *-- DistributedFSDescriptor : "DFS 描述信息"

    style MasterService fill:#fff4cc,stroke:#b58105,color:#111827
    style DistributedStorageConfig fill:#fff4cc,stroke:#b58105,color:#111827
    style ObjectMetadata fill:#f3f4f6,stroke:#6b7280,color:#111827
    style Replica fill:#f3f4f6,stroke:#6b7280,color:#111827
    style ReplicaDescriptor fill:#f3f4f6,stroke:#6b7280,color:#111827
    style DistributedFSDescriptor fill:#f3f4f6,stroke:#6b7280,color:#111827
```

## 2.2 业务交互流程

### 2.2.1 写入流程

```mermaid
flowchart TB
    C1["① Client::Put<br/>key、CPU slices、replica config"]

    subgraph MasterStart["Master：申请"]
        START["② PutStart / PrepareWriteStart<br/>参数校验、准入"]
        ALLOC["分配 MEMORY 副本<br/>铸造逻辑 DFS 描述符"]
        META["记录写入 Client、长度、ReplicaID<br/>状态 PROCESSING"]
        START --> ALLOC --> META
    end

    subgraph Request["请求端：数据写入与汇总"]
        C2["③ 接收 PROCESSING 描述符"]
        T["④ TransferWrite<br/>MEMORY 传输"]
        GATE{"⑤ NonDfsTransfersSucceeded?"}
        W["⑥ WriteDfsReplicas<br/>key + 描述符 + CPU slices<br/>设备切片 D2H 进已注册 arena"]
        B["DistributedStorageBackend::BatchWrite<br/>校验总长 == object_size<br/>slice → iovec"]
        O["KvClientObjectStorageAdapter::PutBatch<br/>守卫 + 连续性校验 + FindHandle"]
        D["⑦ StoreAsync → Wait<br/>逐项 to_error"]
        J{"⑧ memory 与 dfs 全部成功<br/>且分配数量符合配置?"}
        END["⑨ PutEnd(ALL)"]
        REVOKE["⑨ PutRevoke(ALL)"]

        C2 --> T --> GATE
        GATE -->|"是"| W
        GATE -->|"否：跳过 DFS"| J
        W --> B
        B -->|"参数错误"| J
        B -->|"key + iov"| O --> D --> J
        J -->|"成功"| END
        J -->|"失败"| REVOKE
    end

    OK["⑩ 返回成功"]
    FAIL["⑩ 返回失败"]
    S["远端 KV 存储 L3"]

    C1 -->|"PutStart"| START
    START -->|"申请失败"| FAIL
    META -->|"描述符、PROCESSING"| C2
    T <-->|"读写"| RAM["Mooncake 内存池 L2"]
    D <-->|"零拷贝读写"| S
    END --> OK
    REVOKE --> FAIL
```

**关键判定**：`dfs > 0` 时写模式为 `RELIABLE_MULTI_REPLICA`，`DetermineFinalizeDecision` 要求 `HasExpectedReplicaAllocation` 与 `AllAllocatedTransfersSucceeded` 同时成立；否则 `PutRevoke(ALL)`。

### 2.2.2 读取流程（S1 / S5）

```mermaid
flowchart TB
    Q["① Client::Get → Query"]

    subgraph MasterQuery["Master：查询"]
        GET["② GetReplicaList<br/>筛选 COMPLETE 副本"]
        LEASE["GrantReadLease"]
        GET -->|"存在可读副本"| LEASE
    end

    subgraph Request["请求端：读取与校验"]
        QR["③ QueryResult<br/>副本、租约截止、可选校验和"]
        SELECT["④ 选择 COMPLETE DFS"]
        READ["⑤ ReadDfsReplica<br/>key + 描述符 + CPU slices"]
        B["BatchReadOnce<br/>单 slice 直读调用方 buffer<br/>多 slice 分配 staging"]
        D["⑥ GetBatch<br/>守卫 + FindHandle → LoadAsync<br/>→ Wait → 逐项映射"]
        VERIFY["⑦ 后端比对 *result == N<br/>多 slice memcpy 散回"]
        CHECK["⑧ 校验和、IsLeaseExpired"]
        MISS["⑨ OBJECT_NOT_FOUND<br/>ReconcileMissingKvReplica"]

        QR --> SELECT --> READ --> B
        B -->|"logical_key + buffer + N"| D
        D -->|"成功"| VERIFY
        D -->|"entry 级 key-not-found"| MISS
        VERIFY --> CHECK
    end

    subgraph MasterCleanup["Master：miss 清理"]
        EVICT["⑩ EvictDiskReplicaIfCurrent<br/>按 ReplicaID 条件清理"]
    end

    RETURN["⑪ 成功 / 错误"]
    S["远端 KV 存储 L3"]

    Q -->|"GetReplicaList"| GET
    GET -->|"查询错误"| RETURN
    LEASE -->|"描述符、lease_ttl"| QR
    D <-->|"零拷贝"| S
    MISS -->|"条件清理"| EVICT
    EVICT --> RETURN
    CHECK --> RETURN
```

`Client::Query` 用本地查询起始时间 + `lease_ttl_ms` 计算截止，`GetBatch` 返回后检查有效期。

### 2.2.3 删除流程（S3）

kvclient **value-first**，KVCS 保持 metadata-first。

```mermaid
flowchart TB
    A["Client::BatchRemove(keys, force)"] --> B{"UsesKvClient()"}
    B -->|否| OLD["先 master_client_.BatchRemove<br/>成功项再 BatchDeleteObjects"]
    B -->|是| C["BatchDeleteObjects(keys)"]
    C --> N{"返回条数 == keys.size()"}
    N -->|否| E["全项 INTERNAL_ERROR"]
    N -->|是| D["收集 value 已删项<br/>removed_keys / removed_indices"]
    D --> F["master_client_.BatchRemove(removed_keys, force)"]
    F --> G["按原下标回填结果"]
    G --> H["RemoveHotKeys(removed_keys)"]
```

value 删除失败的 key 不进第二段，两侧保留可重试。幂等 not-found 由适配器折叠为成功（`kvclient_object_storage_adapter.cpp:306`），Client 不再判断。

**代价**：lease 拒绝或并发 in-flight Put 时 value 先毁、元数据保留，靠读 miss 自愈（§2.3.5）。详见 §3.6。

### 2.2.4 Upsert 流程（S4）

Upsert 与 Put 共用 `PrepareWriteStart`（`master_service.cpp:5225`）和 `AllocateReplicas`（`master_service.cpp:4858`），无需额外门控。

```mermaid
flowchart TB
    C1["① Upsert"]
    START["② UpsertStart / PrepareWriteStart"]
    BRANCH{"③ 对象已存在且尺寸相同?"}
    REUSE["原地复用：旧 COMPLETE → PROCESSING<br/>返回旧描述符"]
    ALLOC["分配新副本并铸造描述符"]
    W["④ 写 MEMORY 与 DFS（同 Put）"]
    J{"⑤ 全部成功?"}
    END["⑥ UpsertEnd"]
    REVOKE["⑥ UpsertRevoke"]
    TOPO["拓扑不符：仅 MEMORY 对象无法补 DFS"]

    C1 --> START --> BRANCH
    BRANCH -->|"是"| REUSE
    BRANCH -->|"否"| ALLOC
    BRANCH -->|"已有对象无 DFS 且请求 dfs=1"| TOPO
    REUSE --> W
    ALLOC --> W
    W --> J
    J -->|"成功"| END
    J -->|"失败"| REVOKE
```

仅 MEMORY 的对象需先 Remove 再 Put。

## 2.3 运行设计

### 2.3.1 初始化与内存注册

**唯一注册入口** `RegisterMemory(ptr, size, permanent)`，`Init` 不注册内存。两个调用方走同一路径：

| 调用方 | 时机 | `permanent` | 失败处理 |
| --- | --- | --- | --- |
| arena（`client_buffer_allocator_`） | `RealClient::setup_internal`，`file_storage_->Init()` 成功后（`real_client.cpp:1661-1670`），门控 `enable_kvclient && client_buffer_allocator_` | true | `LOG(ERROR)` 并返回错误，**setup 失败** |
| 用户 buffer | `register_buffer_internal`（`:4895-4899`） | false | 仅 `VLOG(1)`；TE 注册仍成功，后续对该 buffer 的写被拒绝 |

```mermaid
sequenceDiagram
    autonumber
    participant RC as RealClient
    participant FS as FileStorage
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    RC->>C: SetDfsStagingAllocator(client_buffer_allocator_)<br/>real_client.cpp:1271
    RC->>FS: 构造 FileStorage（enable_kvclient 强制 kDistributed）<br/>real_client.cpp:1652-1654
    RC->>FS: file_storage_->Init()（:1655）
    FS->>FS: RegisterLocalMemory
    FS->>BE: Init()
    BE->>AD: Init()
    AD->>AD: config_.Validate()
    AD->>SDK: CreateKvClient / LoadFromFile
    AD->>AD: 要求 engine==GENERIC 且 useBatchIoForSingleKey
    AD->>SDK: Init(cfg)
    AD->>AD: 提交 kv_client_ 并置 initialized_ = true
    BE->>AD: enable_health_check 为真时调 CheckHealth<br/>未 override 返回 NOT_SUPPORTED
    Note over RC: file_storage_->Init() 成功后注册 arena
    RC->>C: RegisterDfsMemory(base, size, true)
    C->>BE: RegisterObjectMemory(ptr, size, true)
    BE->>AD: RegisterMemory(ptr, size, true)
    AD->>AD: 已初始化检查；拒绝空指针 / size==0 / 设备指针
    AD->>SDK: RegisterRegions({HOST, ptr, size, -1, -1}, out)
    alt 失败、out.size()!=1 或 handle 无效
        AD-->>RC: DFS_SERVICE_UNAVAILABLE
        Note over RC: LOG(ERROR)，setup 返回错误
    else 成功
        AD->>AD: regions_.push_back({base, size, handle, permanent})
        AD-->>RC: OK
    end
```

配置类失败（`config_path` 空、`LoadFromFile` 失败、engine 非 GENERIC、非 batch 协议）→ `INVALID_PARAMS`；`CreateKvClient` 空或 SDK `Init` 失败 → `DFS_SERVICE_UNAVAILABLE`。失败不提交 `kv_client_`，重试从新 client 开始。注入 client 的测试构造只校验适配器配置。

### 2.3.2 写入阶段

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    C->>C: 预扫描 total_bytes / has_device_slice
    alt has_device_slice && dfs_staging_allocator_ && UsesKvClient() && total_bytes>0
        C->>C: 分配一个连续 arena 块，逐切片 CopyToHost<br/>失败 → TRANSFER_FAIL；无块 → NO_AVAILABLE_HANDLE
    end
    C->>BE: BatchWrite(DfsWriteRequest{key, descriptor, slices})
    BE->>BE: total == object_size；slices → iovec（:776-815）
    BE->>AD: PutBatch(requests)
    loop 每条
        AD->>AD: 守卫：空 key / iov 空 / iovcnt<=0 / 同批重复 key
        AD->>AD: 逐段：非空、非零、无溢出、物理连续；累加 total
        AD->>AD: FindHandle(iov[0].base, total)
        alt 未命中
            AD->>AD: INVALID_PARAMS，不进 entries
        else 命中
            AD->>AD: KVBuffer{FromString(key), {HOST, base, total}, handle, offset=0}
        end
    end
    alt entries 非空
        AD->>SDK: StoreAsync(entries, task_id)
        alt 提交失败
            AD->>AD: 参与项 to_error(submit)
        else 已受理
            AD->>SDK: Wait(task_id, 0, result)
            AD->>AD: OK/PARTIAL_FAILED → 读 entryStatus<br/>其余 → task 状态填满每项
            AD->>AD: 逐项 to_error；按 indices 回填
        end
    end
    AD-->>BE: 逐项 expected
    BE-->>C: 按 request_indices 回填
```

重复 key 用 logical key 比较；通过首道结构守卫即占 `seen` 槽位（`:361`，在连续性校验与 `FindHandle` 之前），故首个同 key 请求即使随后被拒， 后续同 key 仍判重复。

**GPU staging**（`client_service.cpp:3121-3166`）：仅 `has_device_slice && dfs_staging_allocator_ && UsesKvClient() && total_bytes>0` 时分配**每 key 一个连续 arena 块**；无块且为 kvclient 设备写 → `NO_AVAILABLE_HANDLE`，无 pinned-pool 回退。详见 §3.2.4。

### 2.3.3 读取阶段

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    C->>BE: BatchRead(key, descriptor, slices)
    BE->>BE: ValidateReadRequest；单 slice 用 slices[0].ptr<br/>多 slice 分配 staging（:1063-1113）
    BE->>AD: GetBatch({key, buffer, size=N})
    loop 每条
        AD->>AD: 守卫：空 key / buffer 空 / size==0
        AD->>AD: FindHandle(buffer, size)
        alt 未命中
            AD->>AD: INVALID_PARAMS，不进 entries
        else 命中
            AD->>AD: KVBuffer{FromString(key), {HOST, buffer, N}, handle}
        end
    end
    alt entries 非空
        AD->>SDK: LoadAsync(entries, task_id)
        alt 提交失败
            AD->>AD: 参与项 ToErrorCode(submit)
        else 已受理
            AD->>SDK: Wait(task_id, 0, result)
            AD->>AD: 终态逐项映射：成功 → 请求长度 N<br/>ENTRY_KEY_NOT_FOUND / ENTRY_DATA_NOT_EXIST → OBJECT_NOT_FOUND<br/>其余 → ToErrorCode
            AD->>AD: 非终态 → task 状态填满每项，绝不返回 OK
        end
    end
    AD-->>BE: 逐项结果
    BE->>BE: *result != N → FILE_READ_FAIL；多 slice memcpy 散回
```

SDK 不暴露实际传输字节数，成功项返回**请求长度**；截断读只能由上层 checksum 发现。

### 2.3.4 删除阶段

不注册、不注销内存。适配器 `DeleteBatch`（`:280-311`）：未初始化 → 逐项 `DFS_SERVICE_UNAVAILABLE`；任一空 key → **整批** `INVALID_PARAMS`；`DeleteAsync` → `Wait`；`OK` / `CQE_KEY_NOT_EXIST` → 成功；其余经 `ToErrorCode`。`Delete` 单 key（`:272-278`）包装成长度 1 的批。

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient
    participant MC as MasterClient

    C->>BE: BatchDeleteObjects(keys)
    BE->>BE: ReadInvalidation 退休在读请求
    BE->>AD: DeleteBatch(keys)
    AD->>AD: 空 key 检查，整批拒绝
    AD->>SDK: DeleteAsync(CacheKey[])
    AD->>SDK: Wait
    SDK-->>AD: entryStatus[]
    AD-->>C: 逐项 OK / 错误
    C->>C: 条数校验，收集成功项
    C->>MC: BatchRemove(removed_keys, force)
    MC-->>C: 逐项结果
    C->>C: 按 removed_indices 回填，清热缓存
```

### 2.3.5 miss 清理

仅 entry 级 key-not-found（映射为 `OBJECT_NOT_FOUND`）触发。

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant MC as MasterClient
    participant M as MasterService

    Note over C: GetBatch 逐项返回 OBJECT_NOT_FOUND
    C->>C: ReconcileMissingKvReplica<br/>门控 UsesObjectStorage && is_dfs_replica && 已解析 tenant<br/>client_service.cpp:5517-5528
    C->>MC: EvictDiskReplicaIfCurrent(key, tenant, DFS, ReplicaID)
    MC->>M: RPC
    M->>M: 白名单：DFS && expected_replica_id != nullptr<br/>&& (use_kvcs_ || use_kvclient_)<br/>master_service.cpp:6424-6445
    alt ReplicaID 匹配
        M->>M: 删除该 DFS 记录
        M-->>MC: true
    else 不匹配
        M-->>MC: false（记录保留）
    end
    C->>C: 记录日志，本次读取仍返回 miss
```

task 级 `NOT_FOUND` 映射为 `DFS_SERVICE_UNAVAILABLE`，不触发清理。

### 2.3.6 关闭阶段

析构函数（`:54-72`）：取走全部 `regions_`，一次 `UnregisterRegions(handles)`（失败仅 `LOG(WARNING)`），然后 `Shutdown()`。无独立 `Shutdown()` 方法。同步 I/O 在返回前已结束，析构时没有在途 batch。

`RealClient` teardown 先 `SetDfsStagingAllocator(nullptr)`（`real_client.cpp:2024`），再注销 TE 本地内存。

## 2.4 SFMEA 分析

「是否涉及」指本方案是否引入或改变该失效模式；「故障注入方法」给出可复现手段。

| 用例编号 | 故障模式 | 是否涉及 | 故障影响 | 容错措施 | 故障注入方法 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| SFMEA-01 | 两个 logical key 哈希到同一 8B key | 是 | 数据损坏，后写覆盖 | 无专门机制；部署限定 key 数量级 | 构造 XXH64 碰撞 key 对 | 概率约 n²/2^65；无 fingerprint，生产不可事后诊断 |
| SFMEA-02 | 空 key / 同批重复 / N==0 / iov 不连续 | 是 | 协议拒绝，可能中止整个 transport task | 适配器提交前逐项拒绝 | 直接构造非法 `ObjectPutRequest` | 已落地 |
| SFMEA-03 | 初始化失败（`CreateKvClient` 空、配置非法、SDK `Init` 失败） | 是 | 适配器不可用 | 失败不提交 `kv_client_`，重试从新 client 开始 | 指向不存在 / 非法的 config 文件 | 已落地 |
| SFMEA-04 | handle 无效、已注销或 range 越界 | 是 | `BUFFER_NOT_REGISTERED` 连坐整 task | `FindHandle` 提交前拒绝，该条不进 entries | 用未注册 buffer 或跨 region 末尾的 range | 已落地 |
| SFMEA-05 | `Wait` 返 task 级错误但 `entryStatus` 仍是初值 OK | 是 | 把未落盘数据报成功 | 仅 `OK` / `PARTIAL_FAILED` 读逐项；其余用 task 状态填满 | FakeKvClient 注入 task 错误 + 空 entryStatus | 已落地 |
| SFMEA-06 | 部分成功 / 提交失败 / 路由失败 | 是 | 部分 key 失败 | 逐项映射按 `indices` 回填；守卫错误保留 | 注入 `PARTIAL_FAILED` 与逐项错误 | 已落地 |
| SFMEA-07 | 设备容量不足 / 资源忙 / 连接错误 | 是 | 写读失败 | `CQE_OUT_OF_CREATE_SIZE` → `NO_AVAILABLE_HANDLE`；忙 / 连接类 → `DFS_SERVICE_UNAVAILABLE` | 注入对应 StatusCode | 已落地 |
| SFMEA-08 | 读 entry 级 key-not-found | 是 | 对象不存在 | 三个 entry 码 → `OBJECT_NOT_FOUND`；**task 级 `NOT_FOUND` 不映射** | 抹掉 value 后读 | 已落地；task 级是路由错误，映射会误删活副本 |
| SFMEA-09 | 写路径把 entry miss 当对象不存在 | 是 | 写失败被误分类 | `PutBatch` 内 `to_error` 把 `CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` → `FILE_WRITE_FAIL` | 注入写向 miss 码 | 已落地 |
| SFMEA-10 | 删除中途失败 | 是 | 已发布对象不可读 | value-first：value 删除失败则两侧保留可重试 | 注入 `DeleteBatch` 逐项错误 | 已落地，用例 `ValueDeleteFailureKeepsBoth` |
| SFMEA-11 | lease 未过期时删除 | 是 | **value 已毁、元数据保留**，lease 持有者读失败 | 读 miss 自愈；无阻断机制 | `Query` 授 lease 后 `BatchRemove(force=false)` | **设计取舍**，用例 `ValueFirstDeleteOrder` |
| SFMEA-12 | remove 撞上 in-flight Put | 是 | value 先毁，Put 随后发布空副本 | 读 miss 自愈 | 在写与 `PutEnd` 之间插入 remove | **设计取舍**；`force=true` 不能规避 |
| SFMEA-13 | 迟到 Delete 误删同 key 新 value | 是 | 读到错数据 | 无专门机制，调用方串行化同 key 删除/重建 | 并发 delete + put | 覆盖写不预删 |
| SFMEA-14 | `RemoveAll` / `RemoveByRegex` | 是 | 只删元数据会泄漏整个 L3 | kvclient 返回 `NOT_SUPPORTED` | 直接调两接口 | 已落地；**Master 侧与 admin HTTP 仍无守卫**，见 §3.6 |
| SFMEA-15 | kvclient + `enable_oplog=true` | 是 | 目录不可恢复 | 启动期 `LOG(ERROR)` + `throw` | 设 HA+oplog 构造 `MasterService` | 已落地，用例 `KvClientObjectStorageRejectsRecovery` |
| SFMEA-16 | miss 清理 CAS 不匹配（读到 R1，目录已 R2） | 是 | 无 | `EvictDiskReplicaIfCurrent` 返 false，R2 保留 | 读后替换副本再触发 reconcile | 已落地 |
| SFMEA-17 | 注销失败 | 是 | SDK 仍映射该 buffer | Region 保留、错误上报可重试；调用方不得释放 | 注入 `UnregisterRegions` 失败 | 已落地，用例 `ArenaIsPermanentAndUnregisterFailureIsRetryable` |
| SFMEA-18 | 读回长度不足 | 是 | 数据不完整 | 成功项返回请求长度，**截断不可检测** | 让 SDK 少写字节 | SDK 不暴露实际字节数，靠上层 checksum |
| SFMEA-19 | SDK key 解析引擎非 GENERIC | 是 | key 语义变化 | `Init` 校验 `engine==GENERIC` | 配置 `inference.engine` 为其他值 | 已落地 |
| SFMEA-20 | SDK 返回 OK 但零注册 | 是 | 误以为注册成功 | 校验 `registered.size()==1` 且 handle 有效 | FakeKvClient 返回空 out | 已落地 |
| SFMEA-21 | 调用方返回前释放或改写 buffer | 是 | use-after-free / 数据错位 | 基类契约要求同步调用返回前 buffer 有效且不变 | 提前 free | 契约约束，无代码守卫 |
| SFMEA-22 | value 长度不满足 512B 对齐 / 非 0 / >0xFFFFFF | 是 | SDK 拒绝；大批次可能假 OK | 裁决 D-1：不校验不补齐 | 传非 512B 倍数长度 | 调用方契约 |
| SFMEA-23 | `enable_health_check=true` | 是 | 后端 `Init` 失败 | 裁决 D-2：不 override，部署关闭 | 设 `MOONCAKE_DISTRIBUTED_HEALTH_CHECK=1` | 启动即失败，不带病运行 |
| SFMEA-24 | provider 返回条数 ≠ 入参条数 | 是 | 尾部 key 被静默跳过 | 归一化为全项 `INTERNAL_ERROR` | fake 适配器少返一条 | 已落地，用例 `ShortProviderResultFailsEveryKey` |

## 2.5 可定位设计

**现状**：适配器只有 3 个日志点，无 metric、无结构化字段。

| 位置 | 级别 | 内容 |
| --- | --- | --- |
| `kvclient_object_storage_adapter.cpp:105` | INFO | 初始化成功（不含 SDK 版本） |
| `:67`（析构批量注销失败） | WARNING | handle 数 |
| `:260`（单条注销失败） | ERROR | 指针 + error message |
| `real_client.cpp:1666`（arena 注册失败） | ERROR | setup 失败 |
| `real_client.cpp:4897`（用户 buffer 注册失败） | VLOG(1) | 不阻断 `register_buffer` |

**后果**：key 碰撞（SFMEA-01）在生产上不可事后诊断，只能开 `MOONCAKE_STORE_CHECKSUM` 间接发现；批量错位无 `task_id` / `batch_index` 可关联。

**建议方案（未实现）**：

| 方案 | 作用 |
| --- | --- |
| 全流程生命周期 Debug 日志：以 `logical_key` + `cache_key` + `task_id` + `buffer_addr` + `batch_index` 为关联字段，贯穿注册 → 提交 → Wait → 回填 | 定位碰撞、错位、handle 失配 |
| 提交前 VLOG(2) 打印每 entry 的 `(key, addr, size, handle)` | 复现零拷贝路径 |
| 失败路径统一带 `ToErrorCode` 前后的原始 StatusCode | 区分 SDK 语义与 Mooncake 映射 |
| 注册/注销计数器与失败计数 metric | 发现泄漏与重试风暴 |

---

# 3 shard 设计

## 3.1 shard-1：key 编码

适配器不自行哈希，直接构造 SDK 的 string key：

```cpp
entry.key = kv::CacheKey::FromString(logical_key);
```

SDK 的 GENERIC resolver 在 `Resolve()` 时执行 `XXH64(identity, seed=5381)`，按小端写满 8 字节 `BinaryKey`。因此：

- wire key 只由 logical key 决定，跨 Client 稳定。
- `Init` 强制 `cfg.keyResolution.engine == GENERIC`，否则 `INVALID_PARAMS`；不做运行时复位。
- SDK 不映射全零 hash（概率 2^-64），适配器也不处理。
- 碰撞无 fingerprint；诊断依赖上层 checksum。

## 3.2 shard-2：适配器

文件：`kvclient_object_storage_adapter.{h,cpp}`、`kvclient_config.h`、`kvclient_adapter_factory.h`。

### 3.2.1 类定义

```cpp
class KvClientObjectStorageAdapter final : public ObjectStorageAdapter {
   public:
    explicit KvClientObjectStorageAdapter(KvClientAdapterConfig config = {});
    KvClientObjectStorageAdapter(KvClientAdapterConfig config,
                                 std::unique_ptr<kv::KvClient> client);
    ~KvClientObjectStorageAdapter() override;

    // Put / PutV / PutBatch / Get / GetBatch / Exists / Delete / DeleteBatch
    // ListKeys / Init / GetName，与基类一致
    tl::expected<void, ErrorCode> RegisterMemory(void* ptr, size_t size,
                                                 bool permanent) override;
    tl::expected<void, ErrorCode> UnregisterMemory(void* ptr) override;

   private:
    struct Completion {
        std::vector<kv::Status> entryStatus;
    };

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
};
```

### 3.2.2 内存注册模型

| 项 | 规则 |
| --- | --- |
| 注册入口 | 只有 `RegisterMemory(ptr, size, permanent)`；`Init` 不注册 |
| 校验 | 已初始化且 `kv_client_` 非空、`ptr` 非空、`size > 0`；设备指针（`FindDeviceForPointer` 命中）→ `NOT_SUPPORTED` |
| SDK 调用 | 一次 `RegisterRegions({{HOST, ptr, size, -1, -1}}, out)` |
| 成功判定 | `status.ok() && out.size()==1 && handle != kInvalidMRHandle`；空视图返回 OK 但零注册视为失败 |
| 写入表 | 追加 `Region{base, size, handle, permanent}`；**不去重**，同地址可注册多次 |
| 查找 | `FindHandle` 纯查表：`offset = addr - base`，`offset <= region.size && size_req <= region.size - offset`；未命中 → `INVALID_PARAMS` |
| 注销 | `ptr` 空或未初始化 → `INVALID_PARAMS`；只找 `!permanent && base == ptr`，未找到 → 成功（幂等）；先调 SDK，成功后才删表；失败保留 Region 并返回 `DFS_SERVICE_UNAVAILABLE` |
| permanent | arena 专用，`UnregisterMemory` 永不删除 |
| 析构 | 一次批量注销 `regions_` 中全部 handle，再 `Shutdown()` |

**arena 注册者**是 `RealClient`（`client_buffer_allocator_` 的 base/size，`permanent=true`）；适配器只持有 handle。

### 3.2.3 数据路径

| 操作 | 守卫 | SDK | 结果 |
| --- | --- | --- | --- |
| `Put` | 包装 `PutV` → `PutBatch` | `StoreAsync` | 逐项 `to_error` |
| `PutV` | 包装 `PutBatch` | 同上 | 同上 |
| `PutBatch` | 空 key、`iov==nullptr`、`iovcnt<=0`、同批重复 key、每段非空/非零/无溢出/**物理连续**、total>0、`FindHandle` | 整批一次 `StoreAsync` | 按 `indices` 回填；提交失败只覆盖参与项（`to_error`） |
| `Get` | 包装 `GetBatch` | `LoadAsync` | 成功返回请求长度 |
| `GetBatch` | 空 key、`buffer==nullptr`、`size==0`、`FindHandle` | 整批一次 `LoadAsync` | 逐项映射 |
| `Delete` | 包装 `DeleteBatch` | `DeleteAsync` | 结果取首项 |
| `DeleteBatch` | 未初始化逐项失败；空 key → 整批 `INVALID_PARAMS` | 整批一次 `DeleteAsync` | `OK`/`CQE_KEY_NOT_EXIST` 成功 |
| `Exists` | 空 key | `QueryAsync` | `ENTRY_KEY_EXIST` → true；`ENTRY_KEY_NOT_EXIST` → false；其余错误 |

**完成路径**：`Wait(task_id, 0, result)` 用 SDK 默认超时；仅 `OK` / `PARTIAL_FAILED` 且 `entryStatus.size()==entry_count` 用逐项状态，否则用 task 状态填满每项。

**错误映射**：

| SDK 码 | 读/通用 | 写 |
| --- | --- | --- |
| `TIMEOUT` / `CQE_IO_TIMEOUT` | `RPC_TIMEOUT` | 同左 |
| `NOT_FOUND` / `NOT_INITIALIZED` / `CONNECTION_ERROR` / `BUFFER_NOT_REGISTERED` / `RESOURCE_BUSY` / `CQE_RESOURCE_BUSY` / `ENTRY_DELETE_FAILED` / `ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` | 同左 |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` | 同左 |
| `CQE_WRITE_FAULT` | `DFS_SERVICE_UNAVAILABLE` | `FILE_WRITE_FAIL` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` | 同左 |
| `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` | `OBJECT_NOT_FOUND` | `FILE_WRITE_FAIL` |
| `CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` | `OBJECT_NOT_FOUND`（委托 `ToErrorCode`） |
| `CANCELED` / `ENTRY_NO_RETRY_ADVISED` / `IN_PROGRESS` / `TASK_NOT_FOUND` / 未知码 | `INTERNAL_ERROR` | 同左 |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` | 同左 |

### 3.2.4 GPU 写 staging

`Client::WriteDfsReplicas`（`client_service.cpp:3064-3262`）：

预扫描每 key 的 `total_bytes` 与 `has_device_slice`。满足 `has_device_slice && dfs_staging_allocator_ && UsesKvClient() && total_bytes>0` 时从 arena 分配**一个连续块**，逐 slice `CopyToHost` 到递增偏移（失败 → `TRANSFER_FAIL`）；分配不到且是 kvclient 设备写 → `NO_AVAILABLE_HANDLE`，**无 pinned-pool 回退**。其余情况 host slice 直接透传、设备 slice 经 pinned-pool D2H。`arena_handles` 持有到函数结束，块在 `BatchWrite` 期间有效。

arena 块天然满足物理连续；host-only 写要求调用方 buffer 已 `register_buffer`。

**拷贝次数**：host-only 写 0；kvclient 设备写 1（D2H 进 arena）；其他后端设备写 1（pinned-pool）；单 slice 读 0；多 slice 读 1（staging 未注册，当前被拒）；删除 / Exists 0。

## 3.3 shard-3：配置

唯一环境变量 `MOONCAKE_KVCLIENT_CONFIG`（`environment_variables.h:180`，必填）指向 SDK 配置文件。`KvClientAdapterConfig` header-only、不含 SDK 头，`Validate()` 只要求 `config_path` 非空。

`Init` 对 SDK 配置硬性要求 `keyResolution.engine == GENERIC` 且 `useBatchIoForSingleKey == true`，否则 `INVALID_PARAMS`。`DistributedStorageConfig::Validate()` 的 kvclient 分支（`distributed_storage_config.cpp:78-92`）要求 `single_tenant=true`，不要求 `eviction_check_interval`，通过后提前返回、跳过 filesystem 校验。

谓词（`distributed_storage_config.h:27-33`）平级且互斥：

```cpp
bool UsesObjectStorage() const {
    return fs_adapter_type == "oss" || fs_adapter_type == "s3" ||
           fs_adapter_type == "kvcs-lowlevel" ||
           fs_adapter_type == "kvclient";
}
bool UsesKvcs() const { return fs_adapter_type == "kvcs-lowlevel"; }
bool UsesKvClient() const { return fs_adapter_type == "kvclient"; }
```

## 3.4 shard-4：零拷贝与错误归属

`object_size = N`，适配器提交的 `region.size` 就是 N。注册由调用方完成，适配器只查表——不拷贝、不补齐、不 staging，只做结构性守卫（key、iov 形状、连续性、总长、重复 key）；协议、超时、设备错误交 SDK 判定。适配器不设超时，`Wait(task_id, 0, result)` 用 SDK 默认值。

读成功返回请求长度 N，后端比对 `*result == request.size`（`distributed_storage_backend.cpp:1086-1087`），不符 → `FILE_READ_FAIL`。写错误走 `PutBatch` 局部 `to_error`，读/通用走 `ToErrorCode`。

每个 Region 被后续所有 I/O 复用，同一请求多次提交不重复注册；注销只在 `UnregisterMemory` 或析构。

## 3.5 shard-5：Master 集成

| 位置 | 改动 |
| --- | --- |
| `master_service.h:2089` | 新增 `bool use_kvclient_{false};` |
| `master_service.cpp:844-845` | `enable_dfs_ = ... \|\| UsesKvcs() \|\| UsesKvClient();` |
| `:907-919` | kvclient 分支：拒绝 `recovery_enabled`；置位；不建 EFC target、不启淘汰 |
| `:5059-5064` | descriptor 铸造：`use_kvcs_ \|\| use_kvclient_`，`object_size=aligned_size=value_length`、`shard_idx=-1` |
| `:5225` | `PrepareWriteStart` 门：`!use_kvcs_ && !use_kvclient_ && (!dfs_allocator_ \|\| ...)` |
| `:6424-6445` | `EvictDiskReplicaImpl` 白名单两处 `(use_kvcs_ \|\| use_kvclient_)` |

standby 恢复门保持 `!use_kvcs_`（`:3793`、`:4081`）；kvclient 与恢复的组合已在启动期拒绝，运行期走不到恢复路径。

**不新增 nof 拒绝**：NOF 副本由 `nof_segment_manager_` 独立分配，从不进对象存储后端；`dfs_replica_num>0` 的写模式已由 `RELIABLE_MULTI_REPLICA` 逐层校验。

**`InitDfsAllocatorFromEnvironment` kvclient 分支**（`:907-919`）：

```cpp
if (dfs_config.UsesKvClient()) {
    if (recovery_enabled) {
        LOG(ERROR) << "KVClient DFS cannot be enabled with snapshot or "
                      "oplog recovery because metadata restoration is not "
                      "supported";
        throw std::invalid_argument(
            "KVClient DFS is incompatible with snapshot/oplog recovery");
    }
    use_kvclient_ = true;
    LOG(INFO) << "KVClient distributed object storage initialized, config={"
              << dfs_config.FormatStr() << "}";
    return;
}
```

## 3.6 shard-6：Client 集成

| 层 | 改动 | 状态 |
| --- | --- | --- |
| 接线 | `real_client.cpp:1652-1654` 强制 `kDistributed`；`file_storage.cpp:164-166` 的 `enable_dfs` 与后端注入；`file_storage_config.cpp:244-250` 跳过本地目录校验 | PR1 |
| 内存 | `Client::RegisterDfsMemory` / `UnregisterDfsMemory`（`:4567-4578`）+ `RealClient` 两处调用 | PR2 |
| GPU 写 | `SetDfsStagingAllocator`（`real_client.cpp:1271`、teardown `:2024`）+ `WriteDfsReplicas` arena 分支（`:3131-3167`） | PR2 |
| 删除语义 | `BatchRemove` value-first | 已落地 |

`DistributedStorageBackend` 的对象分支（`BatchWrite:776-815`、`BatchReadOnce:1063-1113`、`BatchDeleteObjects:1146-1157`）与 KVCS/OSS/S3 共用，无 kvclient 特化。

**用户 buffer 注册**（`real_client.cpp:4895-4899`）：TE 注册成功后 `RegisterDfsMemory(buffer, registration_size)`，`permanent=false`；失败只记 `VLOG(1)`，不阻断 `register_buffer`。

**注销**（`:4922-4927`）：先 `UnregisterDfsMemory`；失败且不是 `NOT_SUPPORTED` 时 `LOG(ERROR)` 并返回错误，buffer 不得释放或重映射。

**已落地**：`BatchRemove`（`:3925-3976`）先 `BatchDeleteObjects`，仅删 value 成功的 key 进入 `master_client_.BatchRemove`；失败项两侧保留。条数不符全项 `INTERNAL_ERROR`。

## 3.7 shard-7：构建与可选依赖

**SDK 检测**（`src/CMakeLists.txt:225-306`）：先 pkg-config `kvclient`，否则 `find_path(kv_client.h)` + `find_library(kv_client/kv_transport)`，共用 `MOONCAKE_KVCLIENT_SDK_ROOT` hints；`kv_transport` 可选。显式表达意图（`REQUIRED=ON` 或设了 `SDK_ROOT`）却找不到 → `FATAL_ERROR`，否则仅 `STATUS` 跳过。`MOONCAKE_KVCLIENT_SDK_FOUND` 经 `PARENT_SCOPE` 导出给 tests。

> **静默跳过陷阱**：SDK 未检出时适配器 TU 完全不编译，构建照样成功。本地验证必须带 `-DMOONCAKE_KVCLIENT_SDK_ROOT=... -DMOONCAKE_KVCLIENT_REQUIRED=ON`。

**源文件与链接**：适配器进 `MOONCAKE_STORE_CLIENT_SOURCES`，**不进** `MOONCAKE_STORE_SHARED_SOURCES`（后者喂 `mooncake_store_master`，必须厂商无关）。

```cmake
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  list(APPEND MOONCAKE_STORE_CLIENT_SOURCES
       storage/distributed/kvclient/kvclient_object_storage_adapter.cpp)
endif()
target_compile_definitions(mooncake_store_client_objects
                           PRIVATE MOONCAKE_HAVE_KVCLIENT_SDK=1)
target_link_libraries(mooncake_store_client_objects PRIVATE Mooncake::kvclient)
```

最终库再链一次（`:886-889`），因 OBJECT 库 PRIVATE 链接不传递。`mooncake_store_master` 不链 SDK。

**厂商类型隔离**：`kvclient_adapter_factory.h` 与 `kvclient_config.h` 不含 SDK 头，任何 TU 可包含（前者是 `storage_backend.cpp` 唯一可包含的 kvclient 头）；`kvclient_object_storage_adapter.h` 含 SDK 头，仅 SDK-enabled TU 可用。工厂分支（`storage_backend.cpp:7220-7229`）在 `#ifdef MOONCAKE_HAVE_KVCLIENT_SDK` 内创建，`#else` 返 `NOT_SUPPORTED`。

**测试目标**：适配器测试受 `if(MOONCAKE_KVCLIENT_SDK_FOUND)` 门控并需 `target_link_libraries(... Mooncake::kvclient)`（PRIVATE 链接不传播 include 目录）。**Client / Master 级测试必须放在门控之外**，见 §4.1。

## 3.8 契约、部署约束与已知限制

**D-1　512B 对齐属调用方契约。** SDK 逐 entry 要求 `length != 0`、`length % 512 == 0`、`length <= 0xFFFFFF`、`offset % 512 == 0`，违反即 `INVALID_ARGUMENT`。适配器不校验不补齐，Master 的 `object_size = aligned_size = value_length` 也不对齐；对象路径根本不读 `aligned_size`，对齐 descriptor 不改变 wire 上的 `length`。违约在 `PackSqe` 阶段中止整个 transport task，批次 >110 条跨子批时先前子批可能报**假 OK**。

**D-2　不 override `CheckHealth()`。** 基类默认 `NOT_SUPPORTED`；后端 `Init` 在 `enable_health_check` 为真时调它并把失败当初始化失败。kvclient 部署必须保持 `MOONCAKE_DISTRIBUTED_HEALTH_CHECK=false`（默认值）。误设为 true 时启动即失败，不带病运行。

**SDK 基线**：`tmp_pr1641/ucm-pr/kv_semantics` @ `0149f2b`（分支 `feat/kvclient-typed-keys-namespaces`），提供 `kv::BinaryKey`、`CacheKey::FromString`、`keyResolution`。旧版 `DramPool/...` 缺这些，不可用。该分支会 force-push，本文不引用 SDK 内部行号。

| 限制 | 说明 | 缓解 |
| --- | --- | --- |
| **lease 不再保护 value** | value-first 下 lease 拒绝时 value 已毁、元数据保留，对 lease 持有者是契约违约 | 读 miss 自愈；已拍板接受 |
| **并发 Put 窗口** | remove 撞上 in-flight put，value 先毁、put 随后发布空副本；`force=true` 不能规避 | 读 miss 自愈 |
| **Master 侧删除无守卫** | Master `RemoveAll` / admin `POST /api/v1/remove_all` / `PutRevoke` / stale-handle 清理均无 provider 删除，仍可泄漏整个 L3 | 需 Master 侧 provider 钩子，属独立 RFC |
| key 碰撞 | XXH64 单 hash 无 fingerprint，n²/2^65 | 限定 key 数量级；开 checksum |
| 无可观测字段 | 无 `cache_key` / `task_id` 日志与 metric | 见 §2.5 建议 |
| 多 slice 读 | 后端 staging 是未注册普通 vector，`FindHandle` 拒绝 | 用单 slice |
| 非连续 host slice 写 | 适配器要求物理连续 | 调用方聚合 |
| 截断读不可检测 | SDK 不暴露传输字节数 | 上层 checksum |
| 无容量管理 / 无淘汰 / 无 key 枚举 / 无范围读 | SDK 无容量查询，`ListKeys` 拒绝，对象路径整读 | 不支持 |
| 不支持恢复 | Master 重启目录全丢 | 启动期拒绝 `enable_oplog` |
| Upsert 无法补 DFS | 仅 MEMORY 对象拓扑不符 | 先 Remove 再 Put |
| 单租户 / GENERIC / batch 协议 | `IoOptions.kvns` 无消费方；非 GENERIC 或非 batch 时 `Init` 失败 | `single_tenant=true`、`inference.engine=generic`、`useBatchIoForSingleKey=true` |

## 3.9 本地构建与验证

```bash
# WSL 内执行
SDK=/mnt/d/xiaojun/work/tmp_pr1641/ucm-pr/kv_semantics
SDK_BUILD=$HOME/kv/sdk_build; SDK_PREFIX=$HOME/kv/prefix
REPO=/mnt/d/xiaojun/work/Mooncake/Mooncake; MC_BUILD=$HOME/kv/mc_build
mkdir -p "$HOME/kv"

# 1) 构建 SDK（simu，无需 Ascend 硬件）
cmake -S "$SDK" -B "$SDK_BUILD" -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DRUNTIME_ENVIRONMENT=simu -DBUILD_UNIT_TESTS=OFF -DDOWNLOAD_DEPENDENCE=ON \
  -DBUILD_KV_CLIENT_PROVIDER_FAKE=ON -DBUILD_KV_CLIENT_PROVIDER_AICPU=OFF \
  -DBUILD_KV_CLIENT_PROVIDER_AIV=OFF -DCMAKE_INSTALL_PREFIX="$SDK_PREFIX" \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache
cmake --build "$SDK_BUILD" --target kv_client kv_transport --parallel 8

# 2) 组装 prefix（install 只装 .so，头文件手工拷）
mkdir -p "$SDK_PREFIX/include" "$SDK_PREFIX/src"
cp "$SDK"/include/kv_client.h "$SDK"/include/kv_types.h "$SDK_PREFIX/include/"
cp "$SDK_BUILD"/src/libkv_{client,transport}.so \
   "$SDK_BUILD"/metrics/libkv_metrics.so "$SDK_PREFIX/src/"

# 3) 配置 Mooncake（无 CUDA）
cmake -S "$REPO" -B "$MC_BUILD" -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DUSE_HTTP=ON -DUSE_ETCD=OFF -DUSE_CXL=ON -DUSE_REDIS=ON \
  -DUSE_CUDA=OFF -DUSE_MNNVL=OFF -DUSE_UB=OFF -DWITH_P2P_STORE=OFF -DWITH_STORE_GO=OFF \
  -DWITH_STORE_RUST=OFF -DBUILD_UNIT_TESTS=OFF -DBUILD_EXAMPLES=OFF -DENABLE_DEBUG_SYMBOLS=OFF \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache \
  -DMOONCAKE_KVCLIENT_SDK_ROOT="$SDK_PREFIX" -DMOONCAKE_KVCLIENT_REQUIRED=ON

# 4) 只编适配器 TU
cd "$MC_BUILD" && ninja mooncake-store/src/CMakeFiles/mooncake_store_client_objects.dir/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp.o

# 5) 确认编出的是当前代码
nm -C "$MC_BUILD"/mooncake-store/src/CMakeFiles/mooncake_store_client_objects.dir/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp.o \
  | grep -E "RegisterMemory|FindHandle|UnregisterMemory"
```

跑单测：第 3 步加 `-DBUILD_UNIT_TESTS=ON`，然后 `ninja kvclient_object_storage_adapter_test && ctest -R KvClientAdapterTest`。

**环境陷阱**：

| 陷阱 | 现象 | 解法 |
| --- | --- | --- |
| 构建目录放 `/tmp` | WSL 空闲后 tmpfs 清空 | 放家目录 |
| CRLF | WSL 执行脚本报 `$'\r'` | 取 LF 版或 `sed -i 's/\r$//'` |
| WSL git autocrlf 未对齐 | 同一工作区 Windows/WSL 的 diff 文件数不同 | `git config --global core.autocrlf true` 后 `git update-index --refresh` |
| 后台命令用 `\| tail` | 输出缓冲、退出码来自 tail | 重定向到文件后单独读 |

---

# 4 开发自验证用例

## 4.1 用例总览

| 文件 | 用例数 | CI 执行 |
| --- | ---: | --- |
| `kvclient_client_remove_test.cpp` | 9 | 是 |
| `kvclient_object_storage_adapter_test.cpp` | 5 | **否**（SDK 门控） |
| `distributed_storage_config_test.cpp`（kvclient 部分） | 4 | 是 |
| `master_service_test.cpp`（kvclient 部分） | 2 | 是 |
| `file_storage_config_test.cpp`（远端存储） | 1 | 是 |
| **合计** | **21** | **16 个在 CI 跑** |

**CI 从不设 `MOONCAKE_KVCLIENT_SDK_ROOT`**（`.github/` 中 `KVCLIENT` 命中 0），故 `MOONCAKE_KVCLIENT_SDK_FOUND` 恒 OFF，适配器 TU 与其测试被排除。**Client / Master 级测试必须放在 SDK 门控之外**，否则等于没写。

无 SDK 也能测 kvclient：`MOONCAKE_DFS_FS_ADAPTER=kvclient` 让 Master 走零 SDK 依赖的分支；直接构造 `DistributedStorageBackend`（`fs_adapter_type="kvclient"` + fake `ObjectStorageAdapter`）并 `SetDfsStorageBackend` 注入，绕过工厂。

## 4.2 Client 删除用例（9 个）

基建 `RecordingObjectAdapter`：内存 map 存 value，记录每次 `DeleteBatch` 入参，可按 key 注入错误、可少返结果。顺序判定不打桩不拦 RPC——先 `Query` 授 lease 使元数据删除必失败，再断言适配器已收到删除。元数据探测用 `ProbeKey`（不授 lease）。

| 用例 | 断言 |
| --- | --- |
| `ValueFirstDeleteOrder` | 返 `OBJECT_HAS_LEASE`；value 已删；元数据保留 |
| `ValueDeleteFailureKeepsBoth` | 注入失败后两侧保留；清注入重试成功 |
| `MixedBatchRetiresOnlyDeletedKeys` | provider 收全部 3 个、master 只收 2 个；下标回填正确 |
| `RemoveAllAndRegexAreNotSupported` | 两接口 `NOT_SUPPORTED`；适配器零调用 |
| `DuplicateKeysKeepPerKeyResults` | 3 个相同 key：第 1 成功，第 2/3 `OBJECT_NOT_FOUND` |
| `EmptyBatchReturnsNoResults` | 返空；第一段仍调一次空批 |
| `ShortProviderResultFailsEveryKey` | 少返一条 ⇒ 全项 `INTERNAL_ERROR`，元数据全保留 |
| `MissReconcileEvictsDfsReplica` | 抹掉 value 后 `Get` 返 `OBJECT_NOT_FOUND`，元数据被清除 |
| `KvcsKeepsMetadataFirst` | KVCS 下 provider **零调用**，value 未删（与第 1 条相反） |

## 4.3 Master 与配置用例（3 + 4 个）

| 用例 | 断言 |
| --- | --- |
| `MasterServiceTest.KvClientObjectStorageRejectsRecovery` | kvclient + oplog 构造 `MasterService` 抛 `std::invalid_argument` |
| `MasterServiceTest.KvClientAdapterAloneEnablesDfs` | 不设 `MOONCAKE_ENABLE_DFS`，仅设 adapter ⇒ `EnableDfs` 为真 |
| `FileStorageConfigTest.RemoteObjectStorageSkipsLocalPathChecks` | kvclient 下空路径 `Validate()` 通过；换 posix 同配置失败 |
| `ExplicitKvClientAdapterSelectsObjectStorage` | `UsesObjectStorage()` / `UsesKvClient()` 真，`UsesKvcs()` 假 |
| `KvClientFactoryReturnsNotSupportedWithoutSdk` | 无 SDK 构建下工厂返 `NOT_SUPPORTED` |
| `KvClientRejectsMultiTenant` | `single_tenant=false` 时 `Validate()` 假 |
| `KvClientSkipsFilesystemRootChecks` | 空 / 相对 fsdir 仍 `Validate()` 真；`ValidateForAllocator()` 假 |

## 4.4 适配器用例（5 个，需 SDK）

`FakeKvClient` 继承 `kv::KvClient`，记录各调用与参数，可注入 submit / task / entry / register / unregister 失败。

| 用例 | 断言 |
| --- | --- |
| `ArenaRegisteredOnceAndReusedByPut` | 两条 Put 共用一次注册、同一 handle；`mrKey` 空 |
| `UnregisteredRangeIsRejected` | 未注册 buffer 与跨 region 末尾 range → `INVALID_PARAMS`，不提交 |
| `MixedBatchSubmitsOnlyRegisteredEntries` | 已注册项成功，未注册项拒绝且不进 entries |
| `ExternalRegionLifecycle` | 外部 region 注册一次跨批复用；注销后写被拒 |
| `ArenaIsPermanentAndUnregisterFailureIsRetryable` | permanent 不可注销；注销失败仍可用且重试成功 |

## 4.5 有效性与实测

对生产代码做临时改动后重跑，确认用例能拦回退：

| 临时改动 | 失败用例 |
| --- | --- |
| 改回 metadata-first | `ValueFirstDeleteOrder` 等 5 个 |
| 去掉条数守卫 | 仅 `ShortProviderResultFailsEveryKey` |
| 删掉 Master oplog `throw` | 仅 `KvClientObjectStorageRejectsRecovery` |
| 删掉 `enable_dfs_` 的 `UsesKvClient()` | 仅 `KvClientAdapterAloneEnablesDfs` |

**实测（2026-12-04）**：`kvclient_client_remove_test` 9/9（带 SDK 与无 SDK 各一次）、`master_service_test` 133/133、`distributed_storage_config_test` 16/16、`file_storage_config_test` 15/15、既有 `batch_remove_test` 7/7；clang-format-20 零违规；PR 范围 pre-commit 全 Passed。

## 4.6 未覆盖

- **适配器 10 项**（`GetBatch` 快乐路径与错误映射、`Exists` 三分支、`DeleteBatch` 折叠、`PutV` 多 iovec 合并、写向错误覆盖、提交失败、`RegisterMemory` 结果校验、`waitForCompletion` 异常、析构注销）——需 `FakeKvClient`，**CI 不执行**，应单独立项。
- **arena staging 与 RealClient buffer 钩子**——可无 SDK 测（`FakeAcceleratorDevice` 经 `AcceleratorDeviceRegistrar` 全局注册），但需新建 fixture。
- `force=true` 删除、删除与并发写同时发生（SFMEA-12）、真机 512B 违约与跨节点合批。

**明确不补**：`RegisterDfsMemory` / `UnregisterDfsMemory` 转发（6 行 pass-through，同义反复）；kvclient 版 `EvictDiskReplicaIfCurrent` 白名单（与 KVCS 共用同一 or 表达式，已覆盖）；`DeleteBatch` 空 key 与 `PutBatch` 重复 key（feature 前既有，PR1~3 未改）。

---

