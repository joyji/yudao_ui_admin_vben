# 流程定义 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/definition/index.ts](file://apps/web-antd/src/api/bpm/definition/index.ts)
- [apps/web-ele/src/api/bpm/definition/index.ts](file://apps/web-ele/src/api/bpm/definition/index.ts)
- [apps/web-antd/src/views/bpm/model/definition/data.ts](file://apps/web-antd/src/views/bpm/model/definition/data.ts)
- [apps/web-ele/src/views/bpm/model/definition/data.ts](file://apps/web-ele/src/views/bpm/model/definition/data.ts)
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/router/routes/modules/bpm.ts](file://apps/web-antd/src/router/routes/modules/bpm.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向流程定义管理 API 的使用者与维护者，系统性梳理流程定义的全生命周期管理能力，覆盖以下主题：
- 流程定义列表查询、详情查询、分页查询、简单列表查询
- 流程模型与流程定义的关系、模型导入导出、版本管理、部署
- 表单关联、流程设计器集成、权限配置等业务场景的使用指南
- 基于现有前端 API 的调用规范与数据结构说明

说明：当前仓库前端仅提供流程定义查询相关 API 与页面列展示配置；流程定义的创建、更新、发布、停用等写操作未在前端暴露对应 API。本文将基于已存在的 API 进行规范说明，并对缺失的能力提出建议。

## 项目结构
围绕“流程定义”相关的前端模块主要分布在以下位置：
- API 层：流程定义、流程模型、流程表单、流程实例等
- 视图层：流程定义列表页面的列配置
- 路由层：流程定义页面路由与流程设计器相关路由

```mermaid
graph TB
subgraph "前端应用"
A["流程定义 API<br/>apps/web-antd/src/api/bpm/definition/index.ts"]
B["流程模型 API<br/>apps/web-antd/src/api/bpm/model/index.ts"]
C["流程表单 API<br/>apps/web-antd/src/api/bpm/form/index.ts"]
D["流程实例 API<br/>apps/web-antd/src/api/bpm/processInstance/index.ts"]
E["流程定义视图列配置<br/>apps/web-antd/src/views/bpm/model/definition/data.ts"]
F["BPM 路由<br/>apps/web-antd/src/router/routes/modules/bpm.ts"]
end
A --> E
B --> A
C --> B
D --> A
F --> A
```

图表来源
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/views/bpm/model/definition/data.ts:1-73](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L1-L73)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/views/bpm/model/definition/data.ts:1-73](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L1-L73)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)

## 核心组件
- 流程定义 API：提供流程定义的查询类接口，包括按 id/key 查询、分页查询、列表查询、简单列表查询。
- 流程模型 API：提供模型的 CRUD、部署、清理、状态变更、BPMN XML 更新等能力，是流程定义的上游来源。
- 流程表单 API：提供表单的 CRUD、分页、简单列表等能力，用于与流程定义进行表单关联。
- 流程实例 API：提供流程实例的查询、创建、取消、审批详情、BPMN 模型视图、打印数据等能力。
- 视图列配置：定义流程定义列表页面的列字段、渲染方式与格式化逻辑。
- 路由：定义流程定义页面、流程模型编辑、流程表单设计器等路由入口。

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/views/bpm/model/definition/data.ts:6-72](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L6-L72)
- [apps/web-antd/src/router/routes/modules/bpm.ts:72-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L72-L82)

## 架构总览
下图展示了“流程模型 → 流程定义 → 流程实例”的典型流转关系，以及与表单、路由的交互：

```mermaid
graph TB
M["流程模型 API<br/>创建/更新/部署/清理/状态变更/BPMN 更新"]
D["流程定义 API<br/>查询/分页/列表/简单列表"]
F["流程表单 API<br/>表单 CRUD/分页/简单列表"]
I["流程实例 API<br/>创建/查询/取消/审批详情/BPMN 视图/打印数据"]
R["BPM 路由<br/>流程定义/模型/表单设计器页面"]
M --> D
F --> M
D --> I
R --> D
R --> M
R --> F
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/router/routes/modules/bpm.ts:72-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L72-L82)

## 详细组件分析

### 流程定义 API 组件
- 接口职责
  - 单条流程定义查询：支持通过 id 或 key 查询。
  - 分页查询：支持分页参数，返回分页结果。
  - 列表查询：支持传入过滤参数，返回列表。
  - 简单列表：返回简化版流程定义列表。
- 数据结构
  - 流程定义对象包含标识、键、版本、名称、分类、描述、部署时间、挂起状态、模型类型、模型 ID、表单类型/ID/名称、自定义创建路径、BPMN XML、简要模型、表单字段、图标、起始用户等字段。

```mermaid
classDiagram
class 流程定义 {
+字符串 标识
+字符串 键
+整数 版本
+字符串 名称
+字符串 分类
+字符串 描述
+数值 部署时间
+数值 挂起状态
+数值 模型类型
+字符串 模型ID
+数值 可选 表单类型
+数值 可选 表单ID
+字符串 可选 表单名称
+字符串 可选 自定义创建路径
+字符串 可选 BPMN XML
+字符串 可选 简要模型
+数组 可选 表单字段
+字符串 可选 图标
+数组 可选 起始用户
}
```

图表来源
- [apps/web-antd/src/api/bpm/definition/index.ts:9-29](file://apps/web-antd/src/api/bpm/definition/index.ts#L9-L29)

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-ele/src/api/bpm/definition/index.ts:32-64](file://apps/web-ele/src/api/bpm/definition/index.ts#L32-L64)

### 流程模型 API 组件
- 接口职责
  - 模型 CRUD：创建、更新、删除。
  - 部署与清理：将模型部署为流程定义，或清理模型。
  - 状态变更：更新模型状态。
  - BPMN XML 更新：更新模型的 BPMN XML。
  - 排序批量更新：批量修改模型排序。
  - 查询：列表、详情。
- 关系说明
  - 流程模型包含流程定义信息，流程定义由模型部署产生。

```mermaid
sequenceDiagram
participant U as "用户"
participant M as "流程模型 API"
participant D as "流程定义 API"
U->>M : "创建/更新/删除 模型"
U->>M : "部署模型"
M-->>D : "生成/更新 流程定义"
U->>D : "查询流程定义(分页/列表/简单)"
D-->>U : "返回流程定义列表/详情"
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)

### 流程表单 API 组件
- 接口职责
  - 表单 CRUD：创建、更新、删除。
  - 分页查询与简单列表：支持分页与简单列表。
- 关联说明
  - 流程模型与表单存在关联关系，模型中包含表单类型、ID、名称及自定义创建/查看路径等字段。

```mermaid
flowchart TD
Start(["开始"]) --> Create["创建表单"]
Create --> Update["更新表单"]
Update --> Delete["删除表单"]
Delete --> List["分页查询/简单列表"]
List --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

### 流程实例 API 组件
- 接口职责
  - 我的流程实例分页、管理员分页、详情查询、复制流程实例分页。
  - 新增流程实例、取消流程实例（申请人/管理员）、更新流程实例。
  - 审批详情、下一个审批节点、流程实例 BPMN 模型视图、打印数据。
- 关联说明
  - 流程实例与流程定义存在强关联，实例中包含流程定义信息与任务信息。

```mermaid
sequenceDiagram
participant U as "用户"
participant I as "流程实例 API"
participant D as "流程定义 API"
U->>I : "创建流程实例"
I-->>D : "关联流程定义信息"
U->>I : "查询审批详情/下一个节点/BPMN 视图"
I-->>U : "返回审批详情/节点/视图"
```

图表来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)

章节来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)

### 流程定义列表视图组件
- 列字段与渲染
  - 字段包括：定义编号、流程名称、流程图标、可见范围、流程类型、表单信息、流程版本、部署时间、操作。
  - 渲染方式：图标使用图片渲染、字典值使用字典组件、标签使用标签组件、日期使用时间格式化器。
- 作用
  - 为流程定义列表页面提供列配置与插槽渲染逻辑。

```mermaid
flowchart TD
A["列配置函数"] --> B["定义编号"]
A --> C["流程名称"]
A --> D["流程图标(图片渲染)"]
A --> E["可见范围(插槽)"]
A --> F["流程类型(字典渲染)"]
A --> G["表单信息(插槽)"]
A --> H["流程版本(标签渲染)"]
A --> I["部署时间(时间格式化)"]
A --> J["操作(固定右侧插槽)"]
```

图表来源
- [apps/web-antd/src/views/bpm/model/definition/data.ts:6-72](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L6-L72)
- [apps/web-ele/src/views/bpm/model/definition/data.ts:6-73](file://apps/web-ele/src/views/bpm/model/definition/data.ts#L6-L73)

章节来源
- [apps/web-antd/src/views/bpm/model/definition/data.ts:6-72](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L6-L72)
- [apps/web-ele/src/views/bpm/model/definition/data.ts:6-73](file://apps/web-ele/src/views/bpm/model/definition/data.ts#L6-L73)

### 路由与页面集成
- 路由包含流程定义页面、流程模型创建/更新页面、流程表单设计器页面等。
- 页面与 API 的集成体现在：流程定义列表页面通过定义 API 获取数据，流程模型页面通过模型 API 进行模型管理，流程表单设计器通过表单 API 进行表单管理。

```mermaid
graph TB
R["BPM 路由"] --> V1["流程定义页面"]
R --> V2["流程模型创建/更新页面"]
R --> V3["流程表单设计器页面"]
V1 --> A1["流程定义 API"]
V2 --> A2["流程模型 API"]
V3 --> A3["流程表单 API"]
```

图表来源
- [apps/web-antd/src/router/routes/modules/bpm.ts:72-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L72-L82)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

章节来源
- [apps/web-antd/src/router/routes/modules/bpm.ts:72-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L72-L82)

## 依赖关系分析
- 流程模型对流程定义的依赖：模型部署后生成/更新流程定义。
- 流程表单对流程模型的依赖：模型中包含表单相关信息，便于流程启动时绑定表单。
- 流程实例对流程定义的依赖：实例运行时依赖流程定义的节点与规则。
- 视图层对 API 的依赖：列表页面依赖流程定义 API，模型/表单页面依赖各自 API。

```mermaid
graph LR
F["流程表单 API"] --> M["流程模型 API"]
M --> D["流程定义 API"]
D --> I["流程实例 API"]
E["流程定义视图列配置"] --> D
R["BPM 路由"] --> D
R --> M
R --> F
```

图表来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/views/bpm/model/definition/data.ts:6-72](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L6-L72)
- [apps/web-antd/src/router/routes/modules/bpm.ts:72-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L72-L82)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/views/bpm/model/definition/data.ts:6-72](file://apps/web-antd/src/views/bpm/model/definition/data.ts#L6-L72)
- [apps/web-antd/src/router/routes/modules/bpm.ts:72-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L72-L82)

## 性能考虑
- 列表查询优化
  - 使用分页查询替代全量列表，避免一次性传输大量数据。
  - 对高频字段（如部署时间、版本）采用轻量渲染（标签/字典），减少复杂组件开销。
- 请求合并
  - 在视图层尽量合并多次请求，减少网络往返。
- 缓存策略
  - 对不频繁变动的数据（如流程类型字典）可采用本地缓存，降低重复请求。
- 大数据量场景
  - 列表页面应限制默认每页数量，提供筛选条件以缩小数据集。

## 故障排查指南
- 常见问题
  - 查询不到流程定义：确认传参是否包含 id 或 key，检查分页参数是否正确。
  - 部署后流程定义未更新：确认模型已成功部署，检查模型状态与 BPMN XML 是否有效。
  - 表单关联异常：确认模型中的表单类型/ID/名称与表单 API 返回一致。
- 排查步骤
  - 使用浏览器开发者工具查看网络请求与响应状态码。
  - 核对请求 URL、方法与参数是否符合接口规范。
  - 检查后端服务日志，定位错误原因。
- 建议
  - 在前端增加统一的错误提示与重试机制。
  - 对关键接口增加超时控制与降级策略。

## 结论
- 当前前端已提供流程定义的查询能力与视图列配置，能够满足流程定义列表的展示需求。
- 流程模型与表单的 API 已完备，可支撑从模型到定义再到实例的完整链路。
- 若需实现流程定义的创建、更新、发布、停用等写操作，可在现有 API 基础上扩展相应接口，并配套前端页面与权限控制。

## 附录

### API 接口规范（基于现有实现）
- 流程定义查询
  - GET /bpm/process-definition/get?id=&key=
  - GET /bpm/process-definition/page
  - GET /bpm/process-definition/list
  - GET /bpm/process-definition/simple-list
- 流程模型管理
  - GET /bpm/model/list
  - GET /bpm/model/get?id=
  - POST /bpm/model/create
  - PUT /bpm/model/update
  - PUT /bpm/model/update-bpmn
  - PUT /bpm/model/update-state
  - DELETE /bpm/model/delete?id=
  - POST /bpm/model/deploy?id=
  - DELETE /bpm/model/clean?id=
- 流程表单管理
  - GET /bpm/form/page
  - GET /bpm/form/get?id=
  - POST /bpm/form/create
  - PUT /bpm/form/update
  - DELETE /bpm/form/delete?id=
  - GET /bpm/form/simple-list
- 流程实例管理
  - GET /bpm/process-instance/my-page
  - GET /bpm/process-instance/manager-page
  - POST /bpm/process-instance/create
  - DELETE /bpm/process-instance/cancel-by-start-user
  - DELETE /bpm/process-instance/cancel-by-admin
  - GET /bpm/process-instance/get?id=
  - GET /bpm/process-instance/copy/page
  - PUT /bpm/process-instance/update
  - GET /bpm/process-instance/get-approval-detail
  - GET /bpm/process-instance/get-next-approval-nodes
  - GET /bpm/process-instance/get-bpmn-model-view?id=
  - GET /bpm/process-instance/get-print-data?processInstanceId=

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)