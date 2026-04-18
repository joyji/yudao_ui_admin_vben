# 物模型 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/views/iot/utils/constants.ts](file://apps/web-antd/src/views/iot/utils/constants.ts)
- [apps/web-antd/src/api/iot/alert/config/index.ts](file://apps/web-antd/src/api/iot/alert/config/index.ts)
- [apps/web-antd/src/api/iot/alert/record/index.ts](file://apps/web-antd/src/api/iot/alert/record/index.ts)
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向物联网设备物模型 API 的使用与集成，聚焦以下能力：
- 设备属性：属性定义、访问模式（只读/只写/读写）、数据类型映射、属性模板管理与参数校验。
- 设备服务：服务调用方式（同步/异步）、输入参数结构、参数示例与校验。
- 设备事件：事件类型（信息/告警/故障）、输出参数结构、事件上报与处理。
- 规则联动：基于设备状态、属性、事件、服务调用与定时器的触发与执行。
- 告警配置与记录：告警配置的查询与列表、告警记录的分页与处理。

本文件以仓库现有代码为依据，梳理物模型相关枚举、类型、API 接口与前端交互逻辑，帮助开发者快速理解并正确使用物模型 API。

## 项目结构
物模型 API 相关代码主要分布在前端应用层的 IoT 模块中，包括：
- 常量与枚举：统一定义物模型类型、访问模式、数据类型、事件类型、服务调用方式等。
- 告警模块：告警配置与告警记录的查询、详情与处理。
- 规则联动：场景联动中对设备属性设置与服务调用的参数生成与校验。

```mermaid
graph TB
subgraph "物模型常量与枚举"
C1["IoTThingModelTypeEnum<br/>属性/服务/事件"]
C2["IoTThingModelAccessModeEnum<br/>rw/r/w"]
C3["IoTDataSpecsDataTypeEnum<br/>int/float/double/enum/bool/text/date/struct/array"]
C4["IoTThingModelEventTypeEnum<br/>info/alert/error"]
C5["IoTThingModelServiceCallTypeEnum<br/>async/sync"]
end
subgraph "告警模块"
A1["AlertConfigApi<br/>分页/详情/列表"]
A2["AlertRecordApi<br/>分页/详情/处理"]
end
subgraph "规则联动"
R1["device-control-config.vue<br/>属性设置/服务调用参数生成"]
end
C1 --> R1
C2 --> R1
C3 --> R1
C4 --> R1
C5 --> R1
A1 --> R1
A2 --> R1
```

**图表来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:20-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L20-L105)
- [apps/web-antd/src/api/iot/alert/config/index.ts:37-57](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L57)
- [apps/web-antd/src/api/iot/alert/record/index.ts:41-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L41-L62)
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)

**章节来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:1-657](file://apps/web-antd/src/views/iot/utils/constants.ts#L1-L657)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-62](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L62)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L62)
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)

## 核心组件
本节从“物模型类型”“访问模式”“数据类型”“事件类型”“服务调用方式”五个维度，系统化梳理物模型 API 的基础能力。

- 物模型类型
  - 属性（PROPERTY）
  - 服务（SERVICE）
  - 事件（EVENT）

- 访问模式
  - 读写（rw）
  - 只读（r）
  - 只写（w）

- 数据类型
  - 整数（int）、单精度浮点（float）、双精度浮点（double）、枚举（enum）、布尔（bool）、文本（text）、日期（date）、结构体（struct）、数组（array）

- 事件类型
  - 信息（info）
  - 告警（alert）
  - 故障（error）

- 服务调用方式
  - 异步（async）
  - 同步（sync）

以上枚举与工具函数在前端常量文件中集中定义，便于全局复用与一致性展示。

**章节来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:20-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L20-L105)
- [apps/web-antd/src/views/iot/utils/constants.ts:107-167](file://apps/web-antd/src/views/iot/utils/constants.ts#L107-L167)

## 架构总览
物模型 API 的调用链路通常由“前端视图组件 -> API 层 -> 后端服务”构成。以规则联动中的设备控制为例，当用户选择产品与动作类型后，前端会加载该产品的属性或服务列表，并根据所选服务动态生成参数结构；同时，告警模块通过分页查询与处理接口实现告警生命周期管理。

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "视图组件<br/>device-control-config.vue"
participant A as "API 层<br/>AlertConfigApi/AlertRecordApi"
participant S as "后端服务"
U->>V : 选择产品与动作类型
V->>V : 加载属性/服务列表
V->>V : 生成默认参数结构(JSON)
U->>V : 提交执行
V->>S : 调用设备属性设置/服务调用
S-->>V : 返回执行结果
U->>V : 查看告警记录
V->>A : 分页查询告警记录
A->>S : GET /iot/alert-record/page
S-->>A : PageResult
A-->>V : 返回分页数据
U->>V : 处理告警记录
V->>A : PUT /iot/alert-record/process
A->>S : 更新处理状态
S-->>A : 成功响应
A-->>V : 返回处理结果
```

**图表来源**
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)
- [apps/web-antd/src/api/iot/alert/record/index.ts:41-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L41-L62)
- [apps/web-antd/src/api/iot/alert/config/index.ts:37-57](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L57)

## 详细组件分析

### 告警配置 API
- 分页查询告警配置
  - 方法：GET
  - 路径：/iot/alert-config/page
  - 请求参数：分页参数（PageParam）
  - 响应：分页结果（PageResult<AlertConfig>）
- 查询告警配置详情
  - 方法：GET
  - 路径：/iot/alert-config/get?id={id}
  - 响应：AlertConfig 对象
- 查询告警配置列表
  - 方法：GET
  - 路径：/iot/alert-config/list
  - 响应：AlertConfig 数组

典型用途：在规则联动中选择“触发告警/恢复告警”动作时，需要先拉取可用的告警配置列表。

**章节来源**
- [apps/web-antd/src/api/iot/alert/config/index.ts:37-57](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L57)

### 告警记录 API
- 分页查询告警记录
  - 方法：GET
  - 路径：/iot/alert-record/page
  - 请求参数：分页参数（PageParam）
  - 响应：分页结果（PageResult<AlertRecord>）
- 查询告警记录详情
  - 方法：GET
  - 路径：/iot/alert-record/get?id={id}
  - 响应：AlertRecord 对象
- 处理告警记录
  - 方法：PUT
  - 路径：/iot/alert-record/process
  - 请求体：{ id, remark? }
  - 响应：处理结果

典型用途：在运维界面查看历史告警并进行人工处理与备注。

**章节来源**
- [apps/web-antd/src/api/iot/alert/record/index.ts:41-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L41-L62)

### 规则联动中的设备控制
- 加载产品物模型属性或服务列表
  - 当动作类型为“设备属性设置”时，加载属性列表
  - 当动作类型为“设备服务调用”时，加载服务列表
- 服务变化时生成默认参数结构
  - 根据服务的输入参数生成默认 JSON 结构，供用户编辑
  - 参数值按数据类型提供示例值，提升易用性

```mermaid
flowchart TD
Start(["进入规则联动配置"]) --> ChooseAction["选择动作类型"]
ChooseAction --> IsProperty{"是否为属性设置?"}
IsProperty --> |是| LoadProperties["加载产品属性列表"]
IsProperty --> |否| IsService{"是否为服务调用?"}
IsService --> |是| LoadServices["加载产品服务列表"]
IsService --> |否| End(["结束"])
LoadProperties --> End
LoadServices --> OnServiceChange["服务变化事件"]
OnServiceChange --> GenDefaultParams["生成默认参数结构(JSON)"]
GenDefaultParams --> End
```

**图表来源**
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)

**章节来源**
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)

### 物模型数据类型与参数示例
- 数据类型映射
  - int、float、double、enum、bool、text、date、struct、array
- 参数示例值
  - 针对不同数据类型提供示例显示值与实际值，便于快速填充
- 标签类型与显示名称
  - 不同数据类型映射到不同的标签类型与显示名称，便于 UI 呈现

```mermaid
classDiagram
class IoTDataSpecsDataTypeEnum {
+INT
+FLOAT
+DOUBLE
+ENUM
+BOOL
+TEXT
+DATE
+STRUCT
+ARRAY
}
class JSON_PARAMS_EXAMPLE_VALUES {
+示例值映射
}
IoTDataSpecsDataTypeEnum --> JSON_PARAMS_EXAMPLE_VALUES : "提供示例值"
```

**图表来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:94-119](file://apps/web-antd/src/views/iot/utils/constants.ts#L94-L119)
- [apps/web-antd/src/views/iot/utils/constants.ts:513-524](file://apps/web-antd/src/views/iot/utils/constants.ts#L513-L524)

**章节来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:94-167](file://apps/web-antd/src/views/iot/utils/constants.ts#L94-L167)
- [apps/web-antd/src/views/iot/utils/constants.ts:513-524](file://apps/web-antd/src/views/iot/utils/constants.ts#L513-L524)

## 依赖关系分析
- 常量与枚举作为全局契约，被视图组件与 API 层共同依赖。
- 规则联动视图组件依赖物模型常量与 API 层，完成属性/服务参数的动态生成与提交。
- 告警模块独立于物模型常量，但与规则联动存在动作类型上的耦合（触发/恢复告警）。

```mermaid
graph LR
CONST["物模型常量与枚举<br/>constants.ts"] --> VIEW["规则联动视图组件<br/>device-control-config.vue"]
CONST --> API_ALERT["告警 API 层<br/>alert/config & alert/record"]
VIEW --> API_ALERT
```

**图表来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:20-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L20-L105)
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)
- [apps/web-antd/src/api/iot/alert/config/index.ts:37-57](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L57)
- [apps/web-antd/src/api/iot/alert/record/index.ts:41-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L41-L62)

**章节来源**
- [apps/web-antd/src/views/iot/utils/constants.ts:1-657](file://apps/web-antd/src/views/iot/utils/constants.ts#L1-L657)
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-62](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L62)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L62)

## 性能考量
- 参数生成与校验
  - 在服务变化时生成默认参数结构，建议仅在必要时触发，避免频繁序列化与渲染。
- 分页查询
  - 告警记录与配置均采用分页接口，建议合理设置分页大小与查询条件，减少一次性传输数据量。
- 数据类型示例
  - 使用预置示例值可降低用户输入成本，但需注意示例值与真实业务约束的一致性，避免额外校验开销。

## 故障排查指南
- 告警记录处理失败
  - 检查请求体字段是否包含 id，remark 可选；确认后端返回状态码与错误信息。
- 规则联动参数无效
  - 确认服务输入参数结构是否为有效 JSON 对象；检查必填参数是否缺失；核对数据类型与示例值是否一致。
- 设备属性设置/服务调用异常
  - 确认产品与设备上下文是否正确；检查动作类型与目标资源是否匹配；关注后端返回的错误提示。

**章节来源**
- [apps/web-antd/src/api/iot/alert/record/index.ts:56-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L56-L62)
- [apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:117-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L117-L135)

## 结论
本文基于仓库现有代码，系统梳理了物模型 API 的核心能力与调用路径，覆盖属性、服务、事件、告警与规则联动的关键接口与数据模型。建议在实际开发中：
- 严格遵循物模型类型、访问模式与数据类型的约定；
- 在规则联动中充分利用默认参数生成与示例值，提升用户体验；
- 通过分页接口与合理的查询条件优化性能；
- 在告警处理流程中完善错误提示与日志记录。

## 附录
- 物模型类型与枚举定义参考：[apps/web-antd/src/views/iot/utils/constants.ts:20-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L20-L105)
- 告警配置与记录接口参考：
  - [apps/web-antd/src/api/iot/alert/config/index.ts:37-57](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L57)
  - [apps/web-antd/src/api/iot/alert/record/index.ts:41-62](file://apps/web-antd/src/api/iot/alert/record/index.ts#L41-L62)
- 规则联动设备控制参数生成参考：[apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue:92-135](file://apps/web-antd/src/views/iot/rule/scene/form/configs/device-control-config.vue#L92-L135)