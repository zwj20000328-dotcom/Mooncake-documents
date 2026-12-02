# Mooncake + KVClient L3 接入设计方案

版本：v6.0（文件名沿用 v3）　更新日期：2026-12-01

代码核对基线：分支 `Mooncake_l3_pr2` @ `4b7c5e12` + 工作区未提交改动。全文行号以该状态为准，升级基线后需重新锚定。

标注约定：**【PR3】** = 未落地；**【未实现】** = 设计目标；**裁决 D-n** = 已拍板且代码保持现状（§0.2）。

---

# 0 实现状态总览

## 0.1 PR 边界与进度

| PR | 范围 | 状态 |
| --- | --- | --- |
| **PR1** | 配置与构建接线 + 适配器控制面（`Init` / `Delete` / `DeleteBatch` / `ToErrorCode` / `waitForCompletion`） | 已提交 |
| **PR2** | 适配器数据面（`PutBatch` / `GetBatch` / `Exists`）+ 内存注册（`RegisterMemory` / `UnregisterMemory`）+ GPU 写 staging + 单元测试（Master 门控已随 PR1 同步） | 工作区已实现，未提交 |
| **PR3** | 删除语义（value-first） | 部分落地 |

**PR3 现状**（`client_service.cpp`）：

| 项 | 现值 | 状态 |
| --- | --- | --- |
| `ReconcileMissingKvcsReplica` 改名 | `ReconcileMissingKvReplica`（`:5585-5611`） | 已落地 |
| miss 清理门控 | `UsesObjectStorage()`（`:5588`） | 已落地 |
| `Remove` 单 key | 走 `BatchRemove`（`:3929-3936`） | 已落地 |
| `RemoveAll` / `RemoveByRegex` | kvclient 返回 `NOT_SUPPORTED`（`:3954-3960`、`:3979-3982`） | 已落地 |
| `AttachHostId` | kvclient 下夹 `dfs_replica_num = 1`（`:602-611`） | 已落地 |
| **`BatchRemove` 删除顺序** | **先删元数据，再删 value**（`:3996-4037`） | **未落地** |

`BatchRemove` 当前对 KVCS 与 kvclient 共用 metadata-first：先 `master_client_.BatchRemove`，成功项再 `BatchDeleteObjects`。kvclient 下 value 删除失败时元数据已删、value 永久泄漏且无法重试。

## 0.2 已裁决事项

| # | 议题 | 裁决 |
| --- | --- | --- |
| D-1 | SDK 协议逐 entry 要求 `length % 512 == 0` | 512B 对齐是**调用方契约**。适配器不校验、不补齐，Master 不对齐 descriptor；违约由 SDK 判定 |
| D-2 | 适配器未 override `CheckHealth()`，基类返回 `NOT_SUPPORTED` | **不 override**。kvclient 后端下 `MOONCAKE_DISTRIBUTED_HEALTH_CHECK` 必须为 false（默认值） |

---

# 1 概述

## 1.1 需求分析

### 1.1.1 背景

L3 的 `DistributedStorageBackend` 已支持 `hf3fs` / `posix` / `oss` / `s3` / `kvcs-lowlevel`。对象存储类后端（oss / s3 / kvcs-lowlevel）只依赖 `UsesObjectStorage()`，通过 `ObjectStorageAdapter` 按逻辑 key 读写；Master 只维护「key → 逻辑 DFS 副本」目录，不做字节级 offset 分配。

本方案把远端 KV 存储（KVClient SDK，Host RDMA 直连）接入为共享 L3。

### 1.1.2 要点

| 内容 | 落点 |
| --- | --- |
| key 映射：`kv::CacheKey::FromString(logical_key)`，SDK GENERIC resolver 以 XXH64（seed 5381）哈希为 8B 小端 key | §3.1 |
| 数据面零拷贝：调用方**预注册**内存；适配器 `FindHandle` 查表取 handle，不注册、不拷贝 | §2.3、§3.2 |
| 写路径 iov 必须**物理连续**（SDK 每 entry 只接受一段连续 region） | §2.3.2 |
| 单 key 也走 batch 协议：`Init` 要求 `useBatchIoForSingleKey == true` | §3.3 |
| 只增加平级的 `UsesKvClient()` / `use_kvclient_`，不引入合并谓词 | §3.3、§3.5 |
| GPU 写：kvclient 设备切片先 D2H 拷入一个已注册 arena 块；无块则该 key 失败 | §2.3.2、§3.2.4 |
| 双副本硬逻辑：DFS 失败即整 Put 失败并 revoke memory | §3.5 |
| 不支持 snapshot / OpLog 恢复：启动期 `LOG(ERROR)` + `throw std::invalid_argument` | §3.5 |
| 删除顺序 value-first | **【PR3】未落地**，当前 metadata-first |
| 请求 value 长度必须 512B 对齐 | §6.1（D-1） |
| `MOONCAKE_DISTRIBUTED_HEALTH_CHECK` 必须为 false | §6.2（D-2） |
| 多 slice 读：后端 staging 是未注册的普通内存，`FindHandle` 拒绝 | §5 |

## 1.2 用户场景

### 1.2.1 支持的场景

| 编号 | 场景 | 副本配置 | 状态 |
| --- | --- | --- | --- |
| S1 | 两副本写 + 跨 Client 读 L3 | `replica_num=1, nof=0, dfs=1` | 数据面已落地 |
| S2 | DFS-only 写读 | `replica_num=0, nof=0, dfs=1` | 数据面已落地 |
| S3 | 显式删除 | — | 适配器已落地；Client value-first **【PR3】** |
| S4 | 整值替换（Upsert） | — | Master 门控已落地 |
| S5 | 读 miss 自愈 | — | 适配器映射 + Master 白名单 + Client 触发已落地 |
| S6 | 批量读写删 | — | 已落地 |
| S7 | 存在性查询 | — | 已落地 |

### 1.2.2 不支持的场景

| 场景 | 行为 |
| --- | --- |
| 范围读 / 前缀读 | 对象路径按 `object_size` 整读 |
| `GetRange` | 基类默认 `NOT_SUPPORTED` |
| key 枚举 | `ListKeys` → `NOT_SUPPORTED` |
| `RemoveAll` / `RemoveByRegex` | kvclient → `NOT_SUPPORTED`，元数据不删（已落地） |
| 元数据恢复 | `enable_oplog=true` + kvclient 启动期 `throw std::invalid_argument`（`master_service.cpp:916-928`） |
| 容量水位淘汰 | Master 不建 capacity provider、不启淘汰 |
| 多租户 | `DistributedStorageConfig::Validate()` 要求 `single_tenant=true`（`distributed_storage_config.cpp:78-92`） |
| 多 slice 读 | 后端 staging 未注册，`FindHandle` 拒绝（§5） |
| 非连续多 host slice 写 | 适配器连续性校验拒绝 |

---

# 2 设计描述

## 2.1 设计

### 2.1.1 逻辑模型

`KvClientObjectStorageAdapter` 与 `KvcsObjectStorageAdapter` 平级，同实现 `ObjectStorageAdapter`，由工厂按 `fs_adapter_type` 创建。

实线为调用与 I/O，虚线为元数据交互。灰色为复用，黄色为修改，绿色为新增。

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

| 层 | 职责 | 改动 |
| --- | --- | --- |
| `Client` | 副本编排、GPU staging、删除路由、miss 清理 | 新增 `RegisterDfsMemory` / `UnregisterDfsMemory` / `SetDfsStagingAllocator`；`WriteDfsReplicas` 增加 arena 分支；删除语义 **【PR3】** |
| `DistributedStorageBackend` | slices → 对象请求、长度校验、多 slice staging | 新增 `UsesKvClient()` 与 `RegisterObjectMemory` / `UnregisterObjectMemory`；对象分支与 KVCS/OSS/S3 共用 |
| `ObjectStorageAdapter` | 对象存储契约 | 新增 `RegisterMemory` / `UnregisterMemory` 默认实现；其余未改 |
| `KvClientObjectStorageAdapter` | key 编码、Region 表、零拷贝 I/O、结果映射 | 新增 |
| `MasterService` | 申请、发布、查询、删除 | 新增平级 `use_kvclient_`；6 处门控放宽；启动期拒绝恢复 |

### 2.1.2 Client 侧类图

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
        +WriteDfsReplicas(keys, slice_lists, descriptors)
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
        +PutBatch(requests)
        +GetBatch(requests)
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
        +Init()
        +PutBatch(requests)
        +GetBatch(requests)
        +Exists(key)
        +DeleteBatch(keys)
        +RegisterMemory(ptr, size, permanent)
        +UnregisterMemory(ptr)
        -FindHandle(ptr, size)
        -waitForCompletion(task_id, entry_count)
        -ToErrorCode(status)
        -ToWriteErrorCode(status)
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
    SdkKvClientConfig ..> SdkKvClient : "Init(config)"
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
| `CreateStorageBackend` | `UsesKvClient()` 分支包在 `#ifdef MOONCAKE_HAVE_KVCLIENT_SDK`（`storage_backend.cpp:6783-6792`） | PR1 |
| `FileStorage` | `enable_dfs` 加入 `UsesKvClient()` 并注入后端（`file_storage.cpp:162-166`） | PR1 |
| `DistributedStorageBackend` | 新增 `UsesKvClient()` 与注册转发（`distributed_storage_backend.h:70-98`） | PR2 |
| `ObjectStorageAdapter` | 新增 `RegisterMemory` / `UnregisterMemory` 虚函数，默认 `NOT_SUPPORTED`（`object_storage_adapter.h:115-125`） | PR2 |
| `KvClientObjectStorageAdapter` | 新增；控制面 PR1，数据面与 Region 表 PR2（§3.2） | PR1+PR2 |
| `Client` | 新增 `RegisterDfsMemory` / `UnregisterDfsMemory` / `SetDfsStagingAllocator`；`WriteDfsReplicas` arena staging | PR2 |
| `Client` 删除语义 | `BatchRemove` value-first | **【PR3】** |
| `kv::KvClient` | SDK 不改。使用 `StoreAsync` / `LoadAsync` / `DeleteAsync` / `QueryAsync` / `Wait` / `RegisterRegions` / `UnregisterRegions` / `Shutdown` | — |

### 2.1.3 Master 侧类图

Master 管理逻辑 DFS 副本，**不接 SDK**，不做容量淘汰。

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
        +user_key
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

| 类 | 改动与职责 | 状态 |
| --- | --- | --- |
| `MasterService` | 新增私有 `use_kvclient_`（`master_service.h:2070`）。改动：`enable_dfs_`（`:853-854`）、初始化分支（`:916-928`）、descriptor 铸造（`:5078-5082`）、`PrepareWriteStart`（`:5236-5244`）、`EvictDiskReplicaImpl` 白名单（`:6437-6441`、`:6455-6458`） | PR1（同步） |
| `DistributedStorageConfig` | 提供平级谓词 | PR1 |
| `ObjectMetadata` / `Replica` | 保存副本身份、状态与读取租约 | 复用 |
| `Replica::Descriptor` | kvclient 下 `file_path` 空、`offset=0`、`shard_idx=-1`、`object_size=aligned_size=N` | PR1（同步） |

## 2.2 业务交互流程

### 2.2.1 写入流程

```mermaid
flowchart TB
    C1["① Client::Put<br/>key、CPU slices、replica config"]

    subgraph MasterStart["Master：申请"]
        START["② PutStart / PrepareWriteStart<br/>不预检请求参数"]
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
        D["⑦ StoreAsync → Wait<br/>逐项 ToWriteErrorCode"]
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

`Client::Query` 用本地查询起始时间 + `lease_ttl_ms` 计算截止时间，`GetBatch` 返回后检查有效期。

多 slice 读时后端分配的 staging 是普通内存，未注册；`FindHandle` 会返回 `INVALID_PARAMS`（§5）。

### 2.2.3 删除流程（S3）

当前实现 **metadata-first**：

| 步骤 | 代码 | 结果 |
| --- | --- | --- |
| 1 | `Client::BatchRemove` → `master_client_.BatchRemove`（`:4002`） | 成功项元数据已删 |
| 2 | 对成功项 `BatchDeleteObjects`（`:4016-4031`） | 调 `DeleteBatch` |
| 3 | value 删除失败 | 仅覆盖该 key 结果；元数据已删，**value 永久泄漏** |

**适配器 `DeleteBatch` 契约**（`:280-311`）：只传 key，不注册；任一空 key 使**整批**返回 `INVALID_PARAMS`；成功 = `OK` 或 `CQE_KEY_NOT_EXIST`。

**PR3 目标**：先删 value，仅成功项（含幂等 not-found）删元数据；失败项 value 与元数据同时保留，可重试。

### 2.2.4 Upsert 流程（S4）

Upsert 与 Put 共用 `PrepareWriteStart`（`:5236-5244`）和 `AllocateReplicas`（`:5077-5083`），无需额外门控。

```mermaid
flowchart TB
    C1["① Upsert"]
    START["② UpsertStart / PrepareWriteStart"]
    BRANCH{"③ 对象已存在且尺寸相同?"}
    REUSE["原地复用：旧 COMPLETED → PROCESSING<br/>返回旧描述符"]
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

**唯一注册入口**：`KvClientObjectStorageAdapter::RegisterMemory(ptr, size, permanent)`。`Init` 不注册内存。

两个调用方走同一路径：

| 调用方 | 时机 | `permanent` | 失败处理 |
| --- | --- | --- | --- |
| arena（`client_buffer_allocator_`） | `RealClient::setup_internal`，`file_storage_->Init()` 成功后（`real_client.cpp:1660-1669`），门控 `enable_kvclient && client_buffer_allocator_` | true | `LOG(ERROR)` 并返回错误，**setup 失败** |
| 用户 buffer | `register_buffer_internal`（`:4892-4897`） | false | 仅 `VLOG(1)`；TE 注册仍成功，后续对该 buffer 的写被拒绝 |

```mermaid
sequenceDiagram
    autonumber
    participant RC as RealClient
    participant FS as FileStorage
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    RC->>C: SetDfsStagingAllocator(client_buffer_allocator_)<br/>real_client.cpp:1270
    RC->>FS: 构造 FileStorage（enable_kvclient 强制 kDistributed）<br/>real_client.cpp:1641-1653
    RC->>FS: file_storage_->Init()（:1654）
    FS->>FS: RegisterLocalMemory
    FS->>BE: Init()
    BE->>AD: Init()
    AD->>AD: config_.Validate()
    AD->>SDK: CreateKvClient / LoadFromFile
    AD->>AD: 要求 engine==GENERIC 且 useBatchIoForSingleKey
    AD->>SDK: Init(cfg)
    AD->>AD: kv_client_ = move(client); initialized_ = true
    BE->>AD: enable_health_check? CheckHealth（未 override → NOT_SUPPORTED）
    Note over RC: file_storage_->Init() 成功后注册 arena
    RC->>C: RegisterDfsMemory(base, size, true)
    C->>BE: RegisterObjectMemory(ptr, size, true)
    BE->>AD: RegisterMemory(ptr, size, true)
    AD->>AD: 拒绝空指针 / size==0 / 设备指针
    AD->>SDK: RegisterRegions({HOST, ptr, size}, out)
    alt 失败、out.size()!=1 或 handle 无效
        AD-->>RC: DFS_SERVICE_UNAVAILABLE
        Note over RC: LOG(ERROR)，setup 返回错误
    else 成功
        AD->>AD: regions_.push_back({base, size, handle, permanent})
        AD-->>RC: OK
    end
```

**错误映射**：`config_path` 空、`LoadFromFile` 失败、engine 非 GENERIC、`useBatchIoForSingleKey=false` → `INVALID_PARAMS`；`CreateKvClient` 空或 SDK `Init` 失败 → `DFS_SERVICE_UNAVAILABLE`。`Init` 失败不提交 `kv_client_`，重试从新 client 开始。

注入 client 的测试构造路径只校验适配器配置，跳过 SDK 创建与 `Init`。

### 2.3.2 写入阶段

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    C->>C: 预扫描 total_bytes / has_device_slice
    alt kvclient 且含设备切片
        C->>C: 分配一个连续 arena 块，逐切片 CopyToHost<br/>失败 → TRANSFER_FAIL；无块 → NO_AVAILABLE_HANDLE
    end
    C->>BE: BatchWrite(DfsWriteRequest{key, descriptor, slices})
    BE->>BE: total == object_size；slices → iovec（:774-812）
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
            AD->>AD: 参与项 ToWriteErrorCode(submit)
        else 已受理
            AD->>SDK: Wait(task_id, 0, result)
            AD->>AD: OK/PARTIAL_FAILED → 读 entryStatus<br/>其余 → task 状态填满每项
            AD->>AD: 逐项 ToWriteErrorCode；按 indices 回填
        end
    end
    AD-->>BE: 逐项 expected
    BE-->>C: 按 request_indices 回填
```

**校验顺序**：空 key / iov 形状 → 同批重复 key → 逐段连续性与溢出 → `FindHandle` → 占位 `seen.insert`。重复 key 用 logical key 字符串比较；第一项被接受后，第二项才判重。

**GPU staging**（`client_service.cpp:3202-3237`）：仅 `has_device_slice && dfs_staging_allocator_ && UsesKvClient() && total_bytes>0` 时分配**每 key 一个连续 arena 块**，逐 slice `CopyToHost` 到递增偏移（host slice memcpy，设备 slice D2H），`host_slices` 指向块内。`arena_handles` 声明在函数作用域，保证块存活到 `BatchWrite` 之后。无块且为 kvclient 设备写 → `NO_AVAILABLE_HANDLE`，**无 pinned-pool 回退**。其余情况（含 kvclient host-only）走原路径：host slice 透传，设备 slice 经 pinned-pool。

### 2.3.3 读取阶段

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant BE as DistributedStorageBackend
    participant AD as KvClientObjectStorageAdapter
    participant SDK as kv::KvClient

    C->>BE: BatchRead(key, descriptor, slices)
    BE->>BE: ValidateReadRequest；单 slice 用 slices[0].ptr<br/>多 slice 分配 staging（:1052-1068）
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

不注册、不注销。

- 适配器 `DeleteBatch`（`:280-311`）：未初始化 → 逐项 `DFS_SERVICE_UNAVAILABLE`；空 key → **整批** `INVALID_PARAMS`；`DeleteAsync` → `Wait`；`OK` / `CQE_KEY_NOT_EXIST` → 成功；其余 `ToErrorCode`（`ENTRY_DELETE_FAILED` → `DFS_SERVICE_UNAVAILABLE`）。
- `Delete` 单 key（`:272-278`）包装成长度 1 的 `DeleteBatch`。
- Client 编排见 §2.2.3；value-first 属 **【PR3】**。

### 2.3.5 miss 清理

仅 entry 级 key-not-found（映射为 `OBJECT_NOT_FOUND`）触发。

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant MC as MasterClient
    participant M as MasterService

    Note over C: GetBatch 逐项返回 OBJECT_NOT_FOUND
    C->>C: ReconcileMissingKvReplica<br/>门控 UsesObjectStorage && is_dfs_replica && 已解析 tenant<br/>client_service.cpp:5585-5591
    C->>MC: EvictDiskReplicaIfCurrent(key, tenant, DFS, ReplicaID)
    MC->>M: RPC
    M->>M: 白名单：DFS && expected_replica_id != nullptr<br/>&& (use_kvcs_ || use_kvclient_)<br/>master_service.cpp:6437-6456
    alt ReplicaID 匹配
        M->>M: 删除该 DFS 记录
        M-->>C: true
    else 不匹配
        M-->>C: false（记录保留）
    end
    C->>C: 记录日志，本次读取仍返回 miss
```

task 级 `NOT_FOUND` 映射为 `DFS_SERVICE_UNAVAILABLE`，不触发清理。

### 2.3.6 关闭阶段

析构函数（`:41-59`）：取走全部 `regions_`，一次 `UnregisterRegions(handles)`（失败仅 `LOG(WARNING)`），然后 `Shutdown()`。无独立 `Shutdown()` 方法。同步 I/O 在返回前已结束，析构时没有在途 batch。

`RealClient` teardown 先 `SetDfsStagingAllocator(nullptr)`（`real_client.cpp:2023`），再注销 TE 本地内存。

## 2.4 SFMEA

只列会改变设计或需要专门用例的失效模式。状态列表示容错措施是否已落地。

| 编号 | 故障模式 | 影响 | 措施 / 状态 |
| --- | --- | --- | --- |
| SFMEA-01 | key 碰撞：两个 logical key 映射到同一 8B key | 数据损坏，后写覆盖 | SDK XXH64 单 hash，无 fingerprint；概率约 n²/2^65。部署限定 key 数量级 |
| SFMEA-02 | 空 key、同批重复、N==0、iov 不连续 | 编码/协议拒绝，可能中止整个 transport task | 适配器拒空 key、空/零长段、溢出、物理不连续、同批重复；其余由 SDK 判定。已落地 |
| SFMEA-03 | 适配器越权校验或拷贝 | 与 SDK 重复；零拷贝退化 | 只做结构性守卫，payload 不拷贝不补齐。已落地 |
| SFMEA-04 | 初始化失败：`CreateKvClient` 空、`LoadFromFile` 失败、SDK `Init` 失败 | 适配器不可用 | `Init` 失败不提交 `kv_client_`；已初始化幂等返回。已落地 |
| SFMEA-05 | handle 无效、已注销或与 buffer 不匹配 | `Wait` 时 `BUFFER_NOT_REGISTERED`，连坐整 task | 注册由适配器持有；`FindHandle` 在提交前拒绝未注册/越界 range，该条不进 entries。已落地 |
| SFMEA-06 | `Wait` 返回 task 级错误，`entryStatus` 仍是初值 OK | 把未落盘数据报成功 | 只有 `OK` / `PARTIAL_FAILED` 读逐项状态；其余用 task 状态填满每项。已落地 |
| SFMEA-07 | `PARTIAL_FAILED`、提交后取消、路由失败 | 部分成功部分失败 | 逐项映射并按 `indices` 回填；提交失败只覆盖参与项，守卫错误保留。已落地 |
| SFMEA-08 | `CQE_OUT_OF_CREATE_SIZE` / `RESOURCE_BUSY` / `CONNECTION_ERROR` / `IO_ERROR` | 写读失败 | `CQE_OUT_OF_CREATE_SIZE` → `NO_AVAILABLE_HANDLE`；`RESOURCE_BUSY`/`CQE_RESOURCE_BUSY`/`CONNECTION_ERROR`/`NOT_FOUND`/`BUFFER_NOT_REGISTERED` → `DFS_SERVICE_UNAVAILABLE`；`IO_ERROR` → `INTERNAL_ERROR`。已落地 |
| SFMEA-09 | 读 entry 级 key-not-found | 对象不存在 | `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` / `CQE_KEY_NOT_EXIST` → `OBJECT_NOT_FOUND`；**task 级 `NOT_FOUND` 不映射**（路由/视图错误 → `DFS_SERVICE_UNAVAILABLE`）。已落地 |
| SFMEA-10 | 删除中间态 | 已发布对象不可读或 value 泄漏 | 当前 metadata-first：value 删除失败 → 元数据已删、value 泄漏。value-first **【PR3】** |
| SFMEA-11 | 迟到 Delete 误删同 key 新 value | 读到错数据 | 无专门机制；调用方串行化同 key 删除/重建。`StoreAsync` 覆盖写不预删 |
| SFMEA-12 | `RemoveAll` / `RemoveByRegex` | 只删元数据会泄漏整个 L3 | kvclient 返回 `NOT_SUPPORTED`，元数据不删（`:3954-3960`、`:3979-3982`）。已落地 |
| SFMEA-13 | `enable_oplog=true` + kvclient | 目录不可恢复 | 启动期 `LOG(ERROR)` + `throw std::invalid_argument`（`:916-928`）。已落地 |
| SFMEA-14 | miss 清理 CAS 不匹配（读到 R1，目录已是 R2） | 无 | `EvictDiskReplicaIfCurrent` 返回 false，R2 保留。已落地 |
| SFMEA-15 | 注销失败 | SDK 仍映射该 buffer | Region 保留、错误上报，可重试；调用方不得释放/重映射。已落地（测试 `FailedUnregisterKeepsRegionAndIsRetryable`） |
| SFMEA-16 | 读回长度不足 | 数据不完整 | 适配器成功项返回请求长度；SDK 无实际字节数，**截断不可检测**，靠上层 checksum |
| SFMEA-17 | SDK 配置的 key 解析引擎非 GENERIC | key 语义变化 | `Init` 校验 `engine==GENERIC`，否则 `INVALID_PARAMS`。已落地 |
| SFMEA-18 | 注册失败、空 key、N==0、同批重复 | 整批未提交或单条失败 | 注册失败只拒该条；第一项成功后才占重复槽。已落地 |
| SFMEA-19 | 调用方在返回前释放或改写 buffer | use-after-free / 数据错位 | 基类契约要求 buffer 与 iovec 在同步调用返回前保持有效且不变 |
| SFMEA-20 | 调用方未注册就 Put/Get | I/O 失败 | `FindHandle` 未命中 → `INVALID_PARAMS`，不提交。已落地 |
| SFMEA-21 | value 长度不满足 SDK 协议（512B 对齐、非 0、≤0xFFFFFF） | SDK 拒绝；大批次可能假 OK | 裁决 D-1：适配器不校验不补齐。部署由调用方保证（§6.1） |
| SFMEA-22 | `enable_health_check=true` | 后端 `Init` 失败 | 裁决 D-2：不 override；保持开关为 false（§6.2） |
| SFMEA-23 | 写路径把 entry miss 码当对象不存在 | 写失败被误分类 | `ToWriteErrorCode` 把 `CQE_WRITE_FAULT` / `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` → `FILE_WRITE_FAIL`，其余委托 `ToErrorCode`。已落地 |
| SFMEA-24 | SDK 空视图返回 OK 但零注册 | 以为注册成功 | 校验 `registered.size()==1` 且 handle 有效，否则 `DFS_SERVICE_UNAVAILABLE`。已落地 |

## 2.5 日志与可观测性（现状）

| 位置 | 内容 |
| --- | --- |
| `Init` 成功（`:92`） | `LOG(INFO)`，不含 SDK 版本 |
| 单条注销失败（`:53-56`、`:260-262`） | `LOG(WARNING/ERROR)`，含句柄数或指针与 error message |
| 批量注销失败（析构） | `LOG(WARNING)` |
| 启动期 arena 注册失败（`real_client.cpp:1665`） | `LOG(ERROR)`，setup 失败 |
| 用户 buffer 注册失败（`real_client.cpp:4894`） | `VLOG(1)` |

无 metric，无 `cache_key` / `task_id` / `buffer_addr` 结构化字段。key 碰撞在生产上不可事后诊断，只能开 `MOONCAKE_STORE_CHECKSUM` 间接发现。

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

适配器不引用 SDK 内部行号。

## 3.2 shard-2：适配器

文件：

- `mooncake-store/include/storage/distributed/kvclient/kvclient_object_storage_adapter.h`（77 行）
- `mooncake-store/src/storage/distributed/kvclient/kvclient_object_storage_adapter.cpp`（529 行）
- `kvclient_config.h`（31 行）
- `kvclient_adapter_factory.h`（15 行）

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
    static ErrorCode ToWriteErrorCode(const kv::Status& status);
    tl::expected<kv::MRHandle, ErrorCode> FindHandle(void* ptr,
                                                     size_t size) const;

    KvClientAdapterConfig config_;
    std::unique_ptr<kv::KvClient> kv_client_;
    bool initialized_ = false;

    mutable std::mutex regions_mutex_;
    std::vector<Region> regions_;
};
```

无 `OpKind`、`arena_`、`PendingBuffers`、`ReclaimBuffers`、`quarantined_`、`RegisterBuffers` / `UnregisterBuffers`。

### 3.2.2 内存注册模型

| 项 | 规则 |
| --- | --- |
| 注册入口 | 只有 `RegisterMemory(ptr, size, permanent)`；`Init` 不注册 |
| 校验 | `kv_client_` 非空、`ptr` 非空、`size > 0`；设备指针（`FindDeviceForPointer` 命中）→ `NOT_SUPPORTED` |
| SDK 调用 | 一次 `RegisterRegions({{HOST, ptr, size, -1, -1}}, out)` |
| 成功判定 | `status.ok() && out.size()==1 && handle != kInvalidMRHandle`；空视图返回 OK 但零注册视为失败 |
| 写入表 | 追加 `Region{base, size, handle, permanent}`；**不去重**，同地址可注册多次 |
| 查找 | `FindHandle` 纯查表：`offset = addr - base`，`offset <= region.size && size_req <= region.size - offset`；未命中 → `INVALID_PARAMS` |
| 注销 | 只找 `!permanent && base == ptr`；未找到 → 成功（幂等）；先调 SDK，成功后才删表；失败保留 Region 并返回 `DFS_SERVICE_UNAVAILABLE` |
| permanent | arena 专用，`UnregisterMemory` 永不删除 |
| 析构 | 一次批量注销 `regions_` 中全部 handle，再 `Shutdown()` |

**arena 注册者**是 `RealClient`：`client_buffer_allocator_->getBase()/size()`，`permanent=true`。适配器只持有 handle。GPU staging 与普通写都落在这块已注册内存上。

### 3.2.3 数据路径

| 操作 | 守卫 | SDK | 结果 |
| --- | --- | --- | --- |
| `Put` | 包装 `PutV` → `PutBatch` | `StoreAsync` | 逐项 `ToWriteErrorCode` |
| `PutV` | 包装 `PutBatch` | 同上 | 同上 |
| `PutBatch` | 空 key、`iov==nullptr`、`iovcnt<=0`、同批重复 key、每段非空/非零/无溢出/**物理连续**、total>0、`FindHandle` | 整批一次 `StoreAsync` | 按 `indices` 回填；提交失败只覆盖参与项 |
| `Get` | 包装 `GetBatch` | `LoadAsync` | 成功返回请求长度 |
| `GetBatch` | 空 key、`buffer==nullptr`、`size==0`、`FindHandle` | 整批一次 `LoadAsync` | 逐项映射 |
| `Delete` | 包装 `DeleteBatch` | `DeleteAsync` | 结果取首项 |
| `DeleteBatch` | 未初始化逐项失败；空 key → 整批 `INVALID_PARAMS` | 整批一次 `DeleteAsync` | `OK`/`CQE_KEY_NOT_EXIST` 成功 |
| `Exists` | 空 key | `QueryAsync` | `ENTRY_KEY_EXIST` → true；`ENTRY_KEY_NOT_EXIST` → false；其余错误 |

**完成路径**：`Wait(task_id, 0, result)`。`0` 用 SDK 默认超时。`code = wait_status.ok() ? result.status.code : wait_status.code`；只有 `OK` / `PARTIAL_FAILED` 且 `entryStatus.size()==entry_count` 时使用逐项状态，否则用 task 级状态填满每项。

**错误映射**：

| SDK 码 | 读/通用 | 写 |
| --- | --- | --- |
| `TIMEOUT` / `CQE_IO_TIMEOUT` | `RPC_TIMEOUT` | 同左 |
| `CANCELED` | `TASK_CANCELED` | 同左 |
| `NOT_FOUND` / `NOT_INITIALIZED` / `CONNECTION_ERROR` / `BUFFER_NOT_REGISTERED` / `RESOURCE_BUSY` / `CQE_RESOURCE_BUSY` / `ENTRY_DELETE_FAILED` / `ENTRY_RETRY_ADVISED` | `DFS_SERVICE_UNAVAILABLE` | 同左 |
| `CQE_OUT_OF_CREATE_SIZE` | `NO_AVAILABLE_HANDLE` | 同左 |
| `CQE_WRITE_FAULT` | `DFS_SERVICE_UNAVAILABLE` | `FILE_WRITE_FAIL` |
| `CQE_UNRECOVERED_READ_ERROR` | `FILE_READ_FAIL` | 同左 |
| `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` | `OBJECT_NOT_FOUND` | `FILE_WRITE_FAIL` |
| `CQE_KEY_NOT_EXIST` | `OBJECT_NOT_FOUND` | `OBJECT_NOT_FOUND`（委托 `ToErrorCode`） |
| `ENTRY_NO_RETRY_ADVISED` / `IN_PROGRESS` / `TASK_NOT_FOUND` / 未知码 | `INTERNAL_ERROR` | 同左 |
| `INVALID_ARGUMENT` | `INVALID_PARAMS` | 同左 |

### 3.2.4 GPU 写 staging

`Client::WriteDfsReplicas`（`client_service.cpp:3135-3333`）：

1. 预扫描每个 key：`total_bytes`、`has_device_slice`。
2. 满足 `has_device_slice && dfs_staging_allocator_ && UsesKvClient() && total_bytes>0`：从 arena 分配**一个连续块**，逐 slice `CopyToHost` 到递增偏移；失败 → `TRANSFER_FAIL`。
3. 分配不到且是 kvclient 设备写 → `NO_AVAILABLE_HANDLE`，无回退。
4. 其余情况（含 kvclient host-only、其他后端）：host slice 直接透传，设备 slice 经 pinned-pool 逐 slice D2H。
5. `arena_handles` 保持到函数结束，块在 `BatchWrite` 期间有效。

写提交要求所有 iovec 物理连续，arena 块天然满足；host-only 写则要求调用方 buffer 已通过 `register_buffer` 注册。

### 3.2.5 拷贝与生命周期

| 路径 | 拷贝 |
| --- | --- |
| host-only 写 | 0（调用方 buffer 预注册） |
| kvclient 设备写 | 1 次（逐 slice D2H 进 arena） |
| 其他后端设备写 | 1 次（pinned-pool） |
| 单 slice 读 | 0（直接写调用方 buffer） |
| 多 slice 读 | 1 次（后端 staging + memcpy 散回）；staging 未注册，当前被拒绝 |
| 删除 / Exists | 0 |

## 3.3 shard-3：配置

环境变量（`environment_variables.h:177`）：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `MOONCAKE_KVCLIENT_CONFIG` | 无（必填） | SDK 配置文件路径，传给 `KvClientConfig::LoadFromFile` |

`KvClientAdapterConfig` header-only、不含 SDK 头，只有 `config_path`，`Validate()` 只要求非空。

`Init` 对 SDK 配置的硬性要求：

| 项 | 要求 | 不满足 |
| --- | --- | --- |
| `keyResolution.engine` | `GENERIC` | `INVALID_PARAMS` |
| `useBatchIoForSingleKey` | true | `INVALID_PARAMS` |

`DistributedStorageConfig::Validate()` 的 kvclient 分支（`distributed_storage_config.cpp:78-92`）：要求 `single_tenant=true`；不要求 `eviction_check_interval`；验证通过后提前 `return true`，跳过 filesystem 校验。

谓词（`distributed_storage_config.h:27-33`）：

```cpp
bool UsesObjectStorage() const {
    return fs_adapter_type == "oss" || fs_adapter_type == "s3" ||
           fs_adapter_type == "kvcs-lowlevel" ||
           fs_adapter_type == "kvclient";
}
bool UsesKvcs() const { return fs_adapter_type == "kvcs-lowlevel"; }
bool UsesKvClient() const { return fs_adapter_type == "kvclient"; }
```

`UsesKvClient()` 与 `UsesKvcs()` 平级且互斥。

**超时归属**：适配器不设超时；`Wait(task_id, 0, result)` 用 SDK 默认超时。

## 3.4 shard-4：零拷贝与错误归属

`object_size = N`；适配器提交的 `region.size` 就是 N。

- 注册由调用方完成；适配器只查表，不拷贝、不补齐、不 staging。
- 适配器只做结构性守卫（key、iov 形状、连续性、总长、重复 key）；协议、超时、设备错误由 SDK 判定。
- 读成功返回请求长度 N；后端比对 `*result == request.size`（`distributed_storage_backend.cpp:1078-1079`），不符 → `FILE_READ_FAIL`。
- 写错误走 `ToWriteErrorCode`；读/通用错误走 `ToErrorCode`。

**注册粒度**：每个已注册 Region 被后续所有 I/O 复用；同一请求多次提交不重复注册。注销只在 `UnregisterMemory` 或析构。

## 3.5 shard-5：Master 集成

| 位置 | 改动 |
| --- | --- |
| `master_service.h:2070` | 新增 `bool use_kvclient_{false};` |
| `master_service.cpp:853-854` | `enable_dfs_ = ... \|\| UsesKvcs() \|\| UsesKvClient();` |
| `:916-928` | kvclient 分支：拒绝 `recovery_enabled`；置位；不建 EFC target、不启淘汰 |
| `:5078-5082` | descriptor 铸造：`use_kvcs_ \|\| use_kvclient_`，`object_size=aligned_size=value_length`、`shard_idx=-1` |
| `:5236-5244` | `PrepareWriteStart` 门：`!use_kvcs_ && !use_kvclient_ && (!dfs_allocator_ \|\| ...)` |
| `:6437-6456` | `EvictDiskReplicaImpl` 白名单两处 `(use_kvcs_ \|\| use_kvclient_)` |

恢复门保持 `!use_kvcs_`；kvclient 与恢复的组合已在启动期拒绝，运行期走不到恢复路径。

**不新增 nof 拒绝**：NOF 副本由 `nof_segment_manager_` 独立分配，从不进对象存储后端；`dfs_replica_num>0` 的写模式已由 `RELIABLE_MULTI_REPLICA` 逐层校验。

**`InitDfsAllocatorFromEnvironment` kvclient 分支**（`:916-928`）：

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
| 接线 | `real_client.cpp:1641-1653` 强制 `kDistributed`；`file_storage.cpp:162-166` 的 `enable_dfs` 与后端注入；`file_storage_config.cpp:238-245` 跳过本地目录校验 | PR1 |
| 内存 | `Client::RegisterDfsMemory` / `UnregisterDfsMemory`（`:4622-4633`）+ `RealClient` 两处调用 | PR2 |
| GPU 写 | `SetDfsStagingAllocator`（`real_client.cpp:1270`、teardown `:2023`）+ `WriteDfsReplicas` arena 分支（`:3202-3237`） | PR2 |
| 删除语义 | `BatchRemove` value-first | **【PR3】** 未落地 |

`DistributedStorageBackend` 的对象分支（`BatchWrite:774-812`、`BatchReadOnce:1052-1089`、`BatchDeleteObjects:1122-1133`）与 KVCS/OSS/S3 共用，无 kvclient 特化。

**用户 buffer 注册**（`real_client.cpp:4892-4897`）：TE 注册成功后 `RegisterDfsMemory(buffer, registration_size)`，`permanent=false`；失败只记 `VLOG(1)`，不阻断 `register_buffer`。

**注销**（`:4919-4925`）：先 `UnregisterDfsMemory`；失败且不是 `NOT_SUPPORTED` 时 `LOG(ERROR)` 并返回错误，buffer 不得释放或重映射。

**PR3 剩余**：`BatchRemove`（`:3996-4037`）改为先 `BatchDeleteObjects`，仅删 value 成功（含幂等 not-found）的 key 进入 `master_client_.BatchRemove`；失败项 value 与元数据同时保留。

## 3.7 shard-7：构建与可选依赖

### 3.7.1 SDK 检测（`mooncake-store/src/CMakeLists.txt:224-302`）

- 先 pkg-config `kvclient`；否则 `find_path(kv_client.h)` + `find_library(kv_client/kv_transport)`，共用 `MOONCAKE_KVCLIENT_SDK_ROOT` hints。
- `kv_transport` 可选。
- 显式表达意图（`MOONCAKE_KVCLIENT_REQUIRED=ON` 或设置 `MOONCAKE_KVCLIENT_SDK_ROOT`）而找不到 → `FATAL_ERROR`；否则仅 `STATUS` 跳过。
- `MOONCAKE_KVCLIENT_SDK_FOUND` 通过 `PARENT_SCOPE` 导出给 tests。

> **静默跳过陷阱**：SDK 未检出时适配器 TU 完全不编译，构建仍成功。本地验证必须带 `-DMOONCAKE_KVCLIENT_SDK_ROOT=... -DMOONCAKE_KVCLIENT_REQUIRED=ON`。

### 3.7.2 源文件与链接

```cmake
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  list(APPEND MOONCAKE_STORE_CLIENT_SOURCES
       storage/distributed/kvclient/kvclient_object_storage_adapter.cpp)
endif()
```

适配器进 `MOONCAKE_STORE_CLIENT_SOURCES`，不进 `MOONCAKE_STORE_SHARED_SOURCES`（后者喂给 `mooncake_store_master`，必须厂商无关）。

宏与链接（`:762-769`）：

```cmake
target_compile_definitions(mooncake_store_client_objects
                           PRIVATE MOONCAKE_HAVE_KVCLIENT_SDK=1)
target_link_libraries(mooncake_store_client_objects
                      PRIVATE Mooncake::kvclient)
```

最终库再链一次（`:885-888`），因为 OBJECT 库 PRIVATE 链接不传递。KVClient 只需两处；`mooncake_store_master` 不链 SDK。

### 3.7.3 厂商类型隔离

| 头文件 | 含 SDK 头 | 可包含者 |
| --- | --- | --- |
| `kvclient_adapter_factory.h` | 否 | 任何 TU；`storage_backend.cpp` 唯一可包含的 kvclient 头 |
| `kvclient_config.h` | 否 | 任何 TU |
| `kvclient_object_storage_adapter.h` | 是 | 仅 SDK-enabled TU |

工厂分支（`storage_backend.cpp:6783-6792`）在 `#ifdef MOONCAKE_HAVE_KVCLIENT_SDK` 内创建适配器，`#else` 返回 `NOT_SUPPORTED`。

### 3.7.4 测试目标（`tests/CMakeLists.txt:502-509`）

```cmake
if(MOONCAKE_KVCLIENT_SDK_FOUND)
  add_store_test(kvclient_object_storage_adapter_test
                 kvclient_object_storage_adapter_test.cpp)
  target_link_libraries(kvclient_object_storage_adapter_test
                        PRIVATE Mooncake::kvclient)
endif()
```

无 SDK 时 `distributed_storage_config_test` 定义 `MOONCAKE_KVCLIENT_TEST_NO_SDK=1`（`:417-421`），激活 `KvClientFactoryReturnsNotSupportedWithoutSdk`。

> CI 不设置 `MOONCAKE_KVCLIENT_SDK_ROOT`，适配器 TU 在 CI 中永不编译。

---

# 4 开发自验证

层级：**单元** = fake SDK；**集成** = Mooncake 端到端；**真机** = 需硬件。

## 4.1 适配器单元测试（20 个，已落地）

基建：`FakeKvClient` 继承 `kv::KvClient`，记录 `query/load/store/delete/wait/register/unregister/shutdown` 调用与参数，可注入 submit / task / entry / register / unregister 失败。`Harness` 用注入构造函数创建适配器，并注册 4 KiB arena（`permanent=true`）；`Init()` 只校验配置。

| 测试 | 断言要点 |
| --- | --- |
| `InitRegistersArenaOnce` | 两条 Put 共用一次注册、同一 handle；`mrKey` 为空 |
| `UnregisteredBufferIsRejected` | 未注册 buffer 的 Put/Get → `INVALID_PARAMS`；不提交 |
| `StraddlingRangeIsRejected` | 跨越 region 末尾的 range → `INVALID_PARAMS` |
| `MixedBatchSubmitsOnlyRegisteredEntries` | 已注册条目成功，未注册条目拒绝且不进 entries |
| `RejectsEmptyKeyZeroLengthAndDuplicate` | 6 条混合请求；首项成功，重复/零长/空段/无 iov 全拒绝 |
| `RejectsNonContiguousSegments` | 两段不连续 → `INVALID_PARAMS`，不提交 |
| `AcceptsContiguousSegments` | 同一 buffer 切两段 → 合并为一个 32B region |
| `ReadSucceeds` | 返回请求长度；handle 来自注册；不重复注册 |
| `ReadMissIsObjectNotFound` | `PARTIAL_FAILED` + `ENTRY_KEY_NOT_FOUND` → `OBJECT_NOT_FOUND` |
| `ExistsReturnsEntryCode` | `ENTRY_KEY_EXIST` → true；`ENTRY_KEY_NOT_EXIST` → false |
| `UninitializedBatchFailsSafely` | Init 前 Put/Get/Exists 全失败且零 SDK 调用 |
| `WaitTimeoutKeepsArenaRegistered` | `TIMEOUT` → `RPC_TIMEOUT`；不注销 |
| `WithoutArenaEveryWriteIsRejected` | 无注册 Region → `INVALID_PARAMS`，不注册不提交 |
| `ArenaRegistrationFailureRejectsWrites` | 注册失败 → 后续写拒绝 |
| `ExternalRegionRegisteredOnceReusedAcrossBatches` | 外部 Region 注册一次，跨 3 批复用；注销一次 |
| `ArenaCannotBeUnregisteredByCaller` | 对 permanent Region 调 `UnregisterMemory` 不调 SDK，区域仍可用 |
| `ExternalRegistrationFailureRejectsWrites` | 外部注册失败 → 后续写拒绝 |
| `UnregisteredRegionRejectsLaterWrites` | 注销后写 → `INVALID_PARAMS` |
| `FailedUnregisterKeepsRegionAndIsRetryable` | 注销失败仍可用；重试成功（`unregister_calls_==2`） |
| `DestructorUnregistersArena` | 析构批量注销一次，随后 `Shutdown` |

## 4.2 配置测试（3 个，已落地）

| 用例 | 断言 |
| --- | --- |
| `ExplicitKvClientAdapterSelectsObjectStorage`（`:194-205`） | `fs_adapter_type=="kvclient"`、`UsesObjectStorage()`、`UsesKvClient()`、`!UsesKvcs()`、`Validate()` |
| 默认配置（`:83`） | `!UsesKvClient()` |
| `KvClientFactoryReturnsNotSupportedWithoutSdk`（`:207+`） | 无 SDK 构建下 `CreateStorageBackend` 返回 `NOT_SUPPORTED` |

## 4.3 待补用例

| 用例 | 预期 | 归属 |
| --- | --- | --- |
| `WriteDfsReplicas` arena staging / 耗尽 | 设备切片落入已注册块；无块 → `NO_AVAILABLE_HANDLE` | 缺口 |
| Client 转发方法（`RegisterDfsMemory` / `UnregisterDfsMemory`） | 后端为空 → `NOT_SUPPORTED`；否则透传 | 缺口 |
| 多 slice 读 | 当前 staging 未注册 → 预期失败，需决定修复方案 | 缺口 |
| `TASK_NOT_FOUND` / entry 数不匹配 | 逐项 `INTERNAL_ERROR` | 缺口 |
| 写路径 `ENTRY_KEY_NOT_FOUND` / `ENTRY_DATA_NOT_EXIST` | `FILE_WRITE_FAIL` | 缺口 |
| 求和溢出 | `INVALID_PARAMS`，不注册不提交 | 缺口 |
| Master 门控：`enable_oplog=true` | 启动期 `throw` | 缺口 |
| `EvictDiskReplicaIfCurrent` 白名单 | ReplicaID 匹配清理，不匹配 false | 缺口 |
| 集成：两副本 Put → 淘汰 memory → 跨 Client Get；DFS-only | 数据一致 | 【PR3】 |
| 集成：删除失败 / lease / 部分成功 | 失败项两者保留 | 【PR3】 |
| 真机：512B 对齐违约、跨节点合批、覆盖写 | 确认失败形态 | 未开始 |

## 4.4 验收

- §4.1 / §4.2 在 fake SDK 与无 SDK 两种构建下全部通过。
- §4.3 单元缺口在 PR2 合入前补齐；集成用例随 PR3。
- 既有 KVCS / oss / s3 / hf3fs / posix 回归通过。
- 本地确认适配器 TU 真实编译（§3.7.1、§6.4）。

---

# 5 已知限制

| 限制 | 说明 | 缓解 |
| --- | --- | --- |
| key 碰撞 | SDK XXH64 单 hash，无 fingerprint；n²/2^65 | 部署限定 key 数量级；开 checksum 可发现读错 |
| 无可观测字段 | 无 `cache_key` / `task_id` 日志与 metric | 碰撞与批量错位暂不可诊断 |
| 512B 对齐 | 调用方契约，适配器不校验 | 部署前由调用方保证（§6.1） |
| `enable_health_check` | 开启会使后端 `Init` 失败 | 保持 false（§6.2） |
| 删除 value 泄漏 | 当前 metadata-first；value 删除失败后元数据已删 | value-first 【PR3】 |
| 无容量管理 | SDK 无容量查询 | Master 不启淘汰 |
| 不支持恢复 | Master 重启目录全丢 | 启动期拒绝 `enable_oplog` |
| 无 key 枚举 | `ListKeys` / `RemoveAll` / `RemoveByRegex` 拒绝 | 不支持 |
| 无范围读 | 对象路径整读 | 上层截取 |
| 多 slice 读失败 | 后端 staging 是普通 vector，未注册 → `FindHandle` 拒绝 | 使用单 slice；或后续把 staging 放入已注册内存 |
| 非连续 host slice 写失败 | 适配器要求物理连续 | 调用方聚合为连续 buffer |
| 截断读不可检测 | SDK 不暴露传输字节数 | 上层 checksum |
| Upsert 无法补 DFS | 仅 MEMORY 对象拓扑不符 | 先 Remove 再 Put |
| namespace 预留 | `IoOptions.kvns` 无消费方 | 不填；要求 `single_tenant=true` |
| SDK 引擎配置 | 非 GENERIC 时 `Init` 失败 | 配置 `inference.engine=generic` |
| 单 key 必须 batch 协议 | 非 batch 无逐项结果 | `useBatchIoForSingleKey=true` |

---

# 6 契约、部署约束与本地验证

## 6.1 512B 对齐：调用方契约（D-1）

适配器不校验、不补齐，Master 不对齐 descriptor。

SDK 协议逐 entry 要求：`buffer_length != 0`、`buffer_length % 512 == 0`、`buffer_length <= 0xFFFFFF`、`offset % 512 == 0`；违反即 `INVALID_ARGUMENT`。

| 环节 | 行为 |
| --- | --- |
| Master descriptor（`master_service.cpp:5080-5082`） | `object_size = aligned_size = value_length`，不对齐 |
| 适配器 `RegisterMemory`（`:225-226`） | `region.size = 注册长度`，不补齐 |
| 适配器提交（`:387-390`） | `region.size = N`，不补齐 |

对象路径不读取 `aligned_size`，所以对齐 descriptor 不会改变 wire 上的 `length`。

**违约后果**：`PackSqe` 阶段中止整个 transport task。批次 >110 条跨子批时，先前子批可能报假 OK；≤110 条整批报错。部署前由调用方保证对齐；真机验证违约表现。

## 6.2 `CheckHealth` 不 override（D-2）

- 基类默认返回 `NOT_SUPPORTED`（`object_storage_adapter.h:132-134`）。
- 后端 `Init` 在 `enable_health_check` 为真时调用 `CheckHealth()`，失败即初始化失败（`distributed_storage_backend.cpp:255-265`）。
- 开关默认 false（`MOONCAKE_DISTRIBUTED_HEALTH_CHECK`）。

kvclient 后端下必须保持 false。适配器没有可上报的健康信息；伪造成 OK 会让开关变成假开关。

## 6.3 SDK 基线

- 必须使用：`D:\xiaojun\work\tmp_pr1641\ucm-pr\kv_semantics`，分支 `feat/kvclient-typed-keys-namespaces`，commit `0149f2b`。提供 `kv::BinaryKey`、`CacheKey::FromString`、`keyResolution`。
- 不使用旧版 `D:\xiaojun\work\DramPool\unified-cache-management\kv_semantics`（无 `BinaryKey`、无 `keyResolution`）。
- 该分支会 force-push；本文不引用 SDK 内部行号。

## 6.4 本地构建与验证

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
  | grep -E "RegisterMemory|FindHandle|ToWriteErrorCode"
```

跑单测：第 3 步加 `-DBUILD_UNIT_TESTS=ON`，然后 `ninja kvclient_object_storage_adapter_test && ctest -R KvClientAdapterTest`。

**环境陷阱**：

| 陷阱 | 现象 | 解法 |
| --- | --- | --- |
| 构建目录放 `/tmp` | WSL 空闲后 tmpfs 清空 | 放家目录 |
| CRLF | WSL 执行脚本报 `$'\r'` | 取 LF 版或 `sed -i 's/\r$//'` |
| WSL git autocrlf 未对齐 | 同一工作区 Windows/WSL 的 diff 文件数不同 | `git config --global core.autocrlf true` 后 `git update-index --refresh` |
| 后台命令用 `\| tail` | 输出缓冲、退出码来自 tail | 重定向到文件后单独读 |
