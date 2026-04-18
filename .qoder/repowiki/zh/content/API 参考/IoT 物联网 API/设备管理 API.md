# 设备管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/iot/device/device/index.ts](file://apps/web-antd/src/api/iot/device/device/index.ts)
- [apps/web-antd/src/api/iot/device/group/index.ts](file://apps/web-antd/src/api/iot/device/group/index.ts)
- [packages/constants/src/biz-iot-enum.ts](file://packages/constants/src/biz-iot-enum.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为设备管理 API 的权威技术文档，覆盖设备全生命周期管理（新增、删除、修改、查询）、设备状态监控、设备配置管理、设备分组管理、设备控制与消息通信等能力。同时，结合物联网协议方法枚举，明确设备接入认证、设备心跳与离线处理等核心接口规范，帮助开发者快速集成与扩展。

## 项目结构
设备管理 API 主要位于前端应用层的 IoT 设备模块与设备分组模块，配合通用常量包中的设备状态与消息方法枚举，形成清晰的职责边界与可复用的数据契约。

```mermaid
graph TB
subgraph "前端应用层"
A["设备 API<br/>apps/web-antd/src/api/iot/device/device/index.ts"]
B["分组 API<br/>apps/web-antd/src/api/iot/device/group/index.ts"]
end
subgraph "通用常量层"
C["IoT 枚举常量<br/>packages/constants/src/biz-iot-enum.ts"]
end
A --> C
B --> C
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/device/group/index.ts:1-52](file://apps/web-antd/src/api/iot/device/group/index.ts#L1-L52)
- [packages/constants/src/biz-iot-enum.ts:1-131](file://packages/constants/src/biz-iot-enum.ts#L1-L131)

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/device/group/index.ts:1-52](file://apps/web-antd/src/api/iot/device/group/index.ts#L1-L52)
- [packages/constants/src/biz-iot-enum.ts:1-131](file://packages/constants/src/biz-iot-enum.ts#L1-L131)

## 核心组件
- 设备 API 套件：提供设备分页查询、详情查询、新增、修改、删除、导出、统计、精简列表、位置列表、导入模板、导入、属性读取（最新/历史）、认证信息、消息分页与发送、网关子设备绑定/解绑与查询、未绑定子设备分页等能力。
- 设备分组 API 套件：提供分组分页查询、详情查询、新增、修改、删除、精简列表等能力。
- IoT 枚举常量：统一设备状态（在线/离线/未激活）、设备类型（直连/网关/网关子设备）、消息方法（注册、属性、事件、服务、配置、OTA、拓扑、状态更新等）与方向性（上行/下行）定义。

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:5-74](file://apps/web-antd/src/api/iot/device/device/index.ts#L5-L74)
- [apps/web-antd/src/api/iot/device/group/index.ts:5-14](file://apps/web-antd/src/api/iot/device/group/index.ts#L5-L14)
- [packages/constants/src/biz-iot-enum.ts:5-130](file://packages/constants/src/biz-iot-enum.ts#L5-L130)

## 架构总览
设备管理 API 采用“请求客户端封装 + 接口函数 + 类型定义 + 枚举常量”的分层设计：
- 请求客户端封装：统一处理下载、上传、分页参数等。
- 接口函数：按资源域划分（设备、设备分组），每个函数对应一个 REST 路由。
- 类型定义：使用命名空间聚合 VO/DTO，确保前后端契约一致。
- 枚举常量：集中管理设备状态、设备类型、消息方法等业务语义。

```mermaid
graph TB
RC["请求客户端<br/>requestClient"] --> DAPI["设备 API 函数集"]
RC --> GAPI["分组 API 函数集"]
DAPI --> DTypes["设备类型定义<br/>Device/Property/MessageSendReq 等"]
GAPI --> GTypes["分组类型定义<br/>DeviceGroup"]
DTypes --> ENUM["IoT 枚举常量"]
GTypes --> ENUM
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/device/group/index.ts:1-52](file://apps/web-antd/src/api/iot/device/group/index.ts#L1-L52)
- [packages/constants/src/biz-iot-enum.ts:1-131](file://packages/constants/src/biz-iot-enum.ts#L1-L131)

## 详细组件分析

### 设备 API 组件分析
设备 API 提供完整的设备生命周期与运行态管理能力，包括基础 CRUD、分页与统计、导入导出、属性读取、认证信息、消息通信、网关子设备管理等。

```mermaid
classDiagram
class 设备API {
+分页查询()
+详情查询()
+新增()
+修改()
+删除()
+删除多个()
+导出()
+数量统计()
+精简列表()
+位置列表()
+导入模板()
+导入()
+最新属性()
+历史属性()
+认证信息()
+消息分页()
+消息配对分页()
+发送消息()
+绑定网关()
+解绑网关()
+子设备列表()
+未绑定子设备分页()
}
class 设备类型 {
+id
+deviceName
+serialNumber
+picUrl
+groupIds
+productId
+deviceType
+gatewayId
+state
+onlineTime
+offlineTime
+activeTime
+deviceSecret
+config
+latitude
+longitude
+createTime
}
class 认证信息 {
+clientId
+username
+password
}
class 属性详情 {
+identifier
+value
+updateTime
+name
+dataType
+dataSpecs
+dataSpecsList
}
class 消息发送请求 {
+deviceId
+method
+params
}
设备API --> 设备类型 : "使用"
设备API --> 认证信息 : "使用"
设备API --> 属性详情 : "使用"
设备API --> 消息发送请求 : "使用"
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:5-74](file://apps/web-antd/src/api/iot/device/device/index.ts#L5-L74)

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:76-234](file://apps/web-antd/src/api/iot/device/device/index.ts#L76-L234)

#### 设备生命周期流程（新增/删除/修改/查询）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 设备API as "设备 API"
participant 后端 as "后端服务"
客户端->>设备API : "新增设备(设备对象)"
设备API->>后端 : "POST /iot/device/create"
后端-->>设备API : "返回设备编号"
设备API-->>客户端 : "新增成功"
客户端->>设备API : "修改设备(设备对象)"
设备API->>后端 : "PUT /iot/device/update"
后端-->>设备API : "布尔结果"
设备API-->>客户端 : "修改成功"
客户端->>设备API : "删除设备(单个/多个)"
设备API->>后端 : "DELETE /iot/device/delete 或 /delete-list"
后端-->>设备API : "布尔结果"
设备API-->>客户端 : "删除成功"
客户端->>设备API : "分页/详情/精简列表/统计"
设备API->>后端 : "GET /iot/device/*"
后端-->>设备API : "分页结果/详情/列表/数值"
设备API-->>客户端 : "数据响应"
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:76-124](file://apps/web-antd/src/api/iot/device/device/index.ts#L76-L124)

#### 设备属性读取流程（最新/历史）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 设备API as "设备 API"
participant 后端 as "后端服务"
客户端->>设备API : "获取最新属性(参数)"
设备API->>后端 : "GET /iot/device/property/get-latest"
后端-->>设备API : "属性详情列表"
设备API-->>客户端 : "最新属性"
客户端->>设备API : "获取历史属性(分页参数)"
设备API->>后端 : "GET /iot/device/property/history-list"
后端-->>设备API : "分页属性列表"
设备API-->>客户端 : "历史属性"
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:161-175](file://apps/web-antd/src/api/iot/device/device/index.ts#L161-L175)

#### 设备消息通信流程（发送/分页/配对）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 设备API as "设备 API"
participant 后端 as "后端服务"
客户端->>设备API : "发送设备消息(设备ID+方法+参数)"
设备API->>后端 : "POST /iot/device/message/send"
后端-->>设备API : "执行结果"
设备API-->>客户端 : "发送完成"
客户端->>设备API : "消息分页/配对分页(分页参数)"
设备API->>后端 : "GET /iot/device/message/page 或 /pair-page"
后端-->>设备API : "分页消息结果"
设备API-->>客户端 : "消息列表"
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:185-202](file://apps/web-antd/src/api/iot/device/device/index.ts#L185-L202)

#### 网关子设备管理流程（绑定/解绑/查询）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 设备API as "设备 API"
participant 后端 as "后端服务"
客户端->>设备API : "绑定子设备到网关(网关ID+子设备ID列表)"
设备API->>后端 : "PUT /iot/device/bind-gateway"
后端-->>设备API : "布尔结果"
设备API-->>客户端 : "绑定成功"
客户端->>设备API : "解绑子设备(网关ID+子设备ID列表)"
设备API->>后端 : "PUT /iot/device/unbind-gateway"
后端-->>设备API : "布尔结果"
设备API-->>客户端 : "解绑成功"
客户端->>设备API : "查询子设备列表(网关ID)"
设备API->>后端 : "GET /iot/device/sub-device-list"
后端-->>设备API : "子设备列表"
设备API-->>客户端 : "子设备集合"
客户端->>设备API : "查询未绑定子设备分页(分页参数)"
设备API->>后端 : "GET /iot/device/unbound-sub-device-page"
后端-->>设备API : "分页结果"
设备API-->>客户端 : "未绑定子设备列表"
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:204-234](file://apps/web-antd/src/api/iot/device/device/index.ts#L204-L234)

### 设备分组 API 组件分析
设备分组 API 提供分组的全生命周期管理与精简列表能力，便于在设备管理界面进行分组筛选与批量操作。

```mermaid
classDiagram
class 分组API {
+分页查询()
+详情查询()
+新增()
+修改()
+删除()
+精简列表()
}
class 分组类型 {
+id
+name
+status
+description
+deviceCount
}
分组API --> 分组类型 : "使用"
```

图表来源
- [apps/web-antd/src/api/iot/device/group/index.ts:5-51](file://apps/web-antd/src/api/iot/device/group/index.ts#L5-L51)

章节来源
- [apps/web-antd/src/api/iot/device/group/index.ts:16-51](file://apps/web-antd/src/api/iot/device/group/index.ts#L16-L51)

#### 设备分组生命周期流程（新增/删除/修改/查询）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 分组API as "分组 API"
participant 后端 as "后端服务"
客户端->>分组API : "新增分组(分组对象)"
分组API->>后端 : "POST /iot/device-group/create"
后端-->>分组API : "执行结果"
分组API-->>客户端 : "新增成功"
客户端->>分组API : "修改分组(分组对象)"
分组API->>后端 : "PUT /iot/device-group/update"
后端-->>分组API : "执行结果"
分组API-->>客户端 : "修改成功"
客户端->>分组API : "删除分组(单个/多个)"
分组API->>后端 : "DELETE /iot/device-group/delete"
后端-->>分组API : "执行结果"
分组API-->>客户端 : "删除成功"
客户端->>分组API : "分页/详情/精简列表"
分组API->>后端 : "GET /iot/device-group/*"
后端-->>分组API : "分页结果/详情/列表"
分组API-->>客户端 : "数据响应"
```

图表来源
- [apps/web-antd/src/api/iot/device/group/index.ts:16-51](file://apps/web-antd/src/api/iot/device/group/index.ts#L16-L51)

### 概念性总览
以下为概念性工作流图，展示设备管理在业务层面的典型交互路径（概念示意，非特定源码映射）。

```mermaid
flowchart TD
Start(["开始"]) --> 登录["用户登录"]
登录 --> 进入设备管理["进入设备管理页面"]
进入设备管理 --> 列表加载["加载设备分页/精简列表"]
列表加载 --> 选择操作{"选择操作"}
选择操作 --> |新增| 新增流程["新增设备流程"]
选择操作 --> |修改| 修改流程["修改设备流程"]
选择操作 --> |删除| 删除流程["删除设备流程"]
选择操作 --> |分组| 分组流程["分组管理流程"]
选择操作 --> |属性| 属性流程["属性读取/历史查询"]
选择操作 --> |消息| 消息流程["消息发送/分页"]
选择操作 --> |网关| 网关流程["子设备绑定/解绑/查询"]
新增流程 --> End(["结束"])
修改流程 --> End
删除流程 --> End
分组流程 --> End
属性流程 --> End
消息流程 --> End
网关流程 --> End
```

## 依赖分析
- 设备 API 与分组 API 均依赖请求客户端封装，统一处理分页、下载、上传等通用能力。
- 设备 API 使用设备类型定义与认证信息类型，保证接口参数与返回值一致性。
- 设备分组 API 使用分组类型定义，确保分组相关接口的契约稳定。
- IoT 枚举常量为设备状态、设备类型与消息方法提供统一语义，贯穿设备与分组 API 的业务逻辑。

```mermaid
graph LR
RC["请求客户端"] --> DAPI["设备 API"]
RC --> GAPI["分组 API"]
DTypes["设备类型定义"] --> DAPI
GTypes["分组类型定义"] --> GAPI
ENUM["IoT 枚举常量"] --> DAPI
ENUM --> GAPI
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-3](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L3)
- [apps/web-antd/src/api/iot/device/group/index.ts:1-3](file://apps/web-antd/src/api/iot/device/group/index.ts#L1-L3)
- [packages/constants/src/biz-iot-enum.ts:1-131](file://packages/constants/src/biz-iot-enum.ts#L1-L131)

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-3](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L3)
- [apps/web-antd/src/api/iot/device/group/index.ts:1-3](file://apps/web-antd/src/api/iot/device/group/index.ts#L1-L3)
- [packages/constants/src/biz-iot-enum.ts:1-131](file://packages/constants/src/biz-iot-enum.ts#L1-L131)

## 性能考虑
- 分页查询优先：设备与分组均支持分页接口，建议在大数据量场景下使用分页参数，避免一次性传输过多数据。
- 批量操作：删除设备支持批量删除，减少多次往返；设备分组批量更新可结合批量接口降低网络开销。
- 属性读取：优先使用“最新属性”接口获取实时状态，历史属性查询建议限定时间范围与分页大小。
- 导入导出：导入模板与 Excel 导出接口适合批量数据迁移，注意文件大小与并发限制。
- 网关子设备：绑定/解绑与查询接口建议按需调用，避免频繁刷新导致不必要的请求。

## 故障排查指南
- 设备认证信息缺失：通过“获取设备认证信息”接口确认 clientId/username/password 是否正确下发。
- 设备状态异常：结合设备状态枚举核对在线/离线/未激活状态，排查设备心跳与离线阈值配置。
- 消息发送失败：检查消息方法是否符合枚举定义，确认上行/下行方向与设备端协议一致。
- 网关子设备异常：确认网关 ID 与子设备 ID 列表参数，检查绑定/解绑接口返回结果。
- 导入失败：根据导入响应中的失败项定位具体设备名称与原因，修正模板或数据格式后重试。

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:177-183](file://apps/web-antd/src/api/iot/device/device/index.ts#L177-L183)
- [packages/constants/src/biz-iot-enum.ts:5-19](file://packages/constants/src/biz-iot-enum.ts#L5-L19)
- [packages/constants/src/biz-iot-enum.ts:39-130](file://packages/constants/src/biz-iot-enum.ts#L39-L130)

## 结论
本文件系统化梳理了设备管理 API 的接口规范与实现要点，涵盖设备生命周期、状态监控、配置管理、分组管理、消息通信与网关子设备管理，并结合 IoT 枚举常量明确了设备状态与消息方法的统一语义。建议在实际开发中严格遵循接口契约与分页策略，以获得更优的性能与可维护性。

## 附录

### 设备接入认证与心跳离线处理
- 设备接入认证：通过“获取设备认证信息”接口获取 clientId/username/password，用于设备端 MQTT/TCP 等协议鉴权。
- 心跳检测：设备应定期上报状态或属性，保持在线状态；若超过阈值未上报，则标记为离线。
- 离线处理：后端根据设备最后活跃时间判定离线，前端可在设备列表中展示离线状态并提供重连提示。

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:177-183](file://apps/web-antd/src/api/iot/device/device/index.ts#L177-L183)
- [packages/constants/src/biz-iot-enum.ts:5-9](file://packages/constants/src/biz-iot-enum.ts#L5-L9)