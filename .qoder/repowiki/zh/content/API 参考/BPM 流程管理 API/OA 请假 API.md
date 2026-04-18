# OA 请假 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts)
- [apps/web-ele/src/api/bpm/oa/leave/index.ts](file://apps/web-ele/src/api/bpm/oa/leave/index.ts)
- [apps/web-antd/src/views/bpm/oa/leave/create.vue](file://apps/web-antd/src/views/bpm/oa/leave/create.vue)
- [apps/web-ele/src/views/bpm/oa/leave/create.vue](file://apps/web-ele/src/views/bpm/oa/leave/create.vue)
- [apps/web-antd/src/views/bpm/oa/leave/data.ts](file://apps/web-antd/src/views/bpm/oa/leave/data.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/views/bpm/processInstance/detail/modules/operation-button.vue](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/operation-button.vue)
- [apps/web-ele/src/views/bpm/processInstance/detail/modules/operation-button.vue](file://apps/web-ele/src/views/bpm/processInstance/detail/modules/operation-button.vue)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-ele/src/api/request.ts](file://apps/web-ele/src/api/request.ts)
- [apps/web-naive/src/api/request.ts](file://apps/web-naive/src/api/request.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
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
本文件面向 OA 请假流程 API 的使用与集成，覆盖以下能力：
- 请假申请创建与更新
- 请假状态查询与分页查询
- 请假审批流程对接（审批详情、审批节点、审批操作）
- 请假类型配置、请假时长计算、审批流配置、统计分析等扩展点说明
- 与考勤系统的集成与数据同步建议

本 API 基于前端请求封装统一管理，后端接口路径以 /bpm/oa/leave 开头，同时与 BPM 流程实例 API 协同完成审批链路。

## 项目结构
围绕 OA 请假功能，前端主要涉及以下模块：
- API 层：封装请假与流程实例相关接口
- 视图层：请假申请页面、表单与列表展示
- 配置层：请假类型字典、表单与列配置

```mermaid
graph TB
subgraph "前端应用"
FE_API["API 封装<br/>apps/web-*/src/api/*"]
FE_VIEW["视图组件<br/>apps/web-*/src/views/bpm/oa/leave/*"]
FE_REQ["请求客户端<br/>apps/web-*/src/api/request.ts"]
end
subgraph "后端服务"
OA_LEAVE["OA 请假接口<br/>/bpm/oa/leave/*"]
BPM_PROC["流程实例接口<br/>/bpm/process-instance/*"]
end
FE_VIEW --> FE_API
FE_API --> FE_REQ
FE_API --> OA_LEAVE
FE_API --> BPM_PROC
```

图表来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/request.ts:167-188](file://apps/web-antd/src/api/request.ts#L167-L188)

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:1-103](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L1-L103)
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:1-206](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L1-L206)

## 核心组件
- 请假 API 封装：提供创建、更新、查询、分页等方法
- 流程实例 API 封装：提供流程实例查询、审批详情、审批节点等方法
- 请假视图组件：负责表单渲染、校验、提交、审批流展示
- 请求客户端：统一封装请求与响应格式

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:1-103](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L1-L103)
- [apps/web-antd/src/api/request.ts:167-188](file://apps/web-antd/src/api/request.ts#L167-L188)

## 架构总览
请假流程从前端视图发起，调用请假 API 完成申请或更新；审批阶段通过流程实例 API 获取审批详情与节点信息，并在审批操作按钮处完成审批动作。

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "请假视图组件"
participant L as "请假 API"
participant P as "流程实例 API"
participant S as "后端服务"
U->>V : 打开请假申请页面
V->>L : createLeave()/updateLeave()
L->>S : POST /bpm/oa/leave/create 或 /bpm/oa/leave/update
S-->>L : 返回申请结果
L-->>V : 成功/失败
V-->>U : 显示操作结果
U->>V : 查看审批详情
V->>P : getApprovalDetail()
P->>S : GET /bpm/process-instance/get-approval-detail
S-->>P : 返回审批详情
P-->>V : 审批节点与表单变量
V-->>U : 展示审批流程与节点
```

图表来源
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:58-103](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L58-L103)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-27](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L27)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:193-199](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L193-L199)

## 详细组件分析

### 请假 API 接口定义
- 接口命名空间：BpmOALeaveApi
- 数据模型：Leave
  - 字段说明（关键字段）：
    - id：申请编号
    - status：审批状态
    - type：请假类型（字典：BPM_OA_LEAVE_TYPE）
    - reason：请假原因
    - processInstanceId：关联流程实例 ID
    - startTime：开始时间（毫秒时间戳）
    - endTime：结束时间（毫秒时间戳）
    - createTime：创建时间
    - startUserSelectAssignees：指定审批人映射（可选）
- 方法：
  - createLeave(data)：创建请假申请
  - updateLeave(data)：更新请假申请
  - getLeave(id)：按 id 查询
  - getLeavePage(params)：分页查询

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:5-17](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L5-L17)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L40)
- [apps/web-ele/src/api/bpm/oa/leave/index.ts:5-17](file://apps/web-ele/src/api/bpm/oa/leave/index.ts#L5-L17)
- [apps/web-ele/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-ele/src/api/bpm/oa/leave/index.ts#L19-L40)

### 请假视图与表单配置
- 表单字段：
  - type：请假类型（下拉选择，来源于字典）
  - startTime / endTime：日期时间选择器（valueFormat 为毫秒时间戳）
  - reason：文本域
- 列表字段与筛选：
  - 列表字段包含：申请编号、状态、开始/结束时间、请假类型、原因、申请时间
  - 支持按请假类型、创建时间范围、审批结果、原因进行筛选
- 详情展示：
  - 使用字典标签渲染请假类型与状态

章节来源
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:15-71](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L15-L71)
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:74-118](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L74-L118)
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:121-176](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L121-L176)
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:179-206](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L179-L206)

### 请假申请提交流程
- 表单校验与指定审批人校验
- 数据格式化：将 startTime、endTime 转换为数值
- 调用 createLeave 或 updateLeave
- 成功后关闭当前标签并跳转到列表页

```mermaid
flowchart TD
Start(["进入请假申请页"]) --> LoadData["加载表单数据/流程定义"]
LoadData --> Validate["表单校验"]
Validate --> HasAssignees{"是否需要指定审批人？"}
HasAssignees --> |是| CheckAssignees["校验每个节点的审批人是否选择"]
HasAssignees --> |否| FormatData["格式化开始/结束时间"]
CheckAssignees --> FormatData
FormatData --> Submit{"新增还是编辑？"}
Submit --> |新增| Create["调用 createLeave"]
Submit --> |编辑| Update["调用 updateLeave"]
Create --> Success["提示成功并返回列表"]
Update --> Success
```

图表来源
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:58-103](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L58-L103)
- [apps/web-ele/src/views/bpm/oa/leave/create.vue:65-110](file://apps/web-ele/src/views/bpm/oa/leave/create.vue#L65-L110)

章节来源
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:1-103](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L1-L103)
- [apps/web-ele/src/views/bpm/oa/leave/create.vue:1-110](file://apps/web-ele/src/views/bpm/oa/leave/create.vue#L1-L110)

### 流程实例与审批对接
- 获取审批详情：getApprovalDetail
- 获取下一个审批节点：getNextApprovalNodes
- 审批操作按钮：approveTask（在审批详情页中触发）
- 流程实例数据模型：包含流程定义、表单变量、任务列表、节点信息等

```mermaid
sequenceDiagram
participant V as "审批详情页"
participant P as "流程实例 API"
participant S as "后端服务"
V->>P : getApprovalDetail(params)
P->>S : GET /bpm/process-instance/get-approval-detail
S-->>P : 返回审批详情
P-->>V : 包含节点、表单变量、任务
V->>P : getNextApprovalNodes(params)
P->>S : GET /bpm/process-instance/get-next-approval-nodes
S-->>P : 返回下一节点集合
P-->>V : 节点信息
```

图表来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:193-207](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L193-L207)
- [apps/web-antd/src/views/bpm/processInstance/detail/modules/operation-button.vue:364-403](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/operation-button.vue#L364-L403)
- [apps/web-ele/src/views/bpm/processInstance/detail/modules/operation-button.vue:372-403](file://apps/web-ele/src/views/bpm/processInstance/detail/modules/operation-button.vue#L372-L403)

章节来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:13-119](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L13-L119)
- [apps/web-antd/src/views/bpm/processInstance/detail/modules/operation-button.vue:364-403](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/operation-button.vue#L364-L403)
- [apps/web-ele/src/views/bpm/processInstance/detail/modules/operation-button.vue:372-403](file://apps/web-ele/src/views/bpm/processInstance/detail/modules/operation-button.vue#L372-L403)

### 请假类型配置、时长计算与审批流配置
- 请假类型配置：通过字典类型 BPM_OA_LEAVE_TYPE 提供选项
- 请假时长计算：前端以毫秒时间戳存储 startTime 与 endTime，具体计算逻辑由后端或业务规则决定（前端仅负责传参）
- 审批流配置：可通过流程设计器配置多实例审批策略（如任意通过、按比例通过、顺序审批），并与 startUserSelectAssignees 字段配合实现“指定审批人”节点

章节来源
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:26-35](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L26-L35)
- [apps/web-antd/src/views/bpm/oa/leave/data.ts:96-107](file://apps/web-antd/src/views/bpm/oa/leave/data.ts#L96-L107)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L15)
- [apps/web-antd/src/views/bpm/components/bpmn-process-designer/package/penal/multi-instance/ElementMultiInstance.vue:333-355](file://apps/web-antd/src/views/bpm/components/bpmn-process-designer/package/penal/multi-instance/ElementMultiInstance.vue#L333-L355)

### 统计分析与报表
- 当前仓库未提供 OA 请假统计分析的专用接口
- 可基于请假分页查询结果进行二次统计（例如按类型、时间维度汇总）

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:34-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L34-L40)

### 与考勤系统集成与数据同步
- 建议在请假审批完成后，通过回调或定时任务将审批结果同步至考勤系统
- 同步内容可包括：员工工号、请假类型、起止时间、审批状态、流程实例 ID 等
- 考勤系统应支持幂等处理与对账机制，避免重复或遗漏

[本节为通用实践建议，不直接分析具体源码文件]

## 依赖关系分析
- 请假 API 依赖请求客户端 requestClient，后者统一处理响应格式与租户头信息
- 请假视图组件依赖请假 API 与流程实例 API
- 流程实例 API 提供审批详情与节点查询能力，支撑审批操作

```mermaid
graph LR
CreateVue["create.vue"] --> LeaveAPI["leave/index.ts"]
CreateVue --> ProcAPI["processInstance/index.ts"]
LeaveAPI --> ReqClient["request.ts"]
ProcAPI --> ReqClient
```

图表来源
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:16-21](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L16-L21)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L3)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L11)
- [apps/web-antd/src/api/request.ts:170-172](file://apps/web-antd/src/api/request.ts#L170-L172)

章节来源
- [apps/web-antd/src/api/request.ts:167-188](file://apps/web-antd/src/api/request.ts#L167-L188)
- [apps/web-ele/src/api/request.ts:168-189](file://apps/web-ele/src/api/request.ts#L168-L189)
- [apps/web-naive/src/api/request.ts:168-189](file://apps/web-naive/src/api/request.ts#L168-L189)
- [apps/web-tdesign/src/api/request.ts:168-189](file://apps/web-tdesign/src/api/request.ts#L168-L189)

## 性能考虑
- 表单字段采用毫秒时间戳传输，减少前端解析成本
- 分页查询接口支持大数据量场景下的懒加载与筛选
- 审批详情与节点查询按需调用，避免一次性加载过多数据

[本节提供通用指导，不直接分析具体源码文件]

## 故障排查指南
- 请求拦截与租户头
  - 确认请求客户端已正确注入 tenant-id 与 visit-tenant-id
- 审批节点为空或审批按钮不可用
  - 检查 getApprovalDetail 与 getNextApprovalNodes 的返回
  - 确认运行中的任务与候选策略配置
- 指定审批人未生效
  - 确认 startUserSelectAssignees 是否随表单提交
  - 检查流程设计中是否启用“指定审批人”节点

章节来源
- [apps/web-antd/src/api/request.ts:175-187](file://apps/web-antd/src/api/request.ts#L175-L187)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:193-207](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L193-L207)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L15)
- [apps/web-antd/src/views/bpm/oa/leave/create.vue:66-75](file://apps/web-antd/src/views/bpm/oa/leave/create.vue#L66-L75)

## 结论
本文档梳理了 OA 请假流程的前端 API 使用方式与审批对接要点，明确了请假申请、查询、分页与审批详情的关键接口与参数。对于请假类型配置、时长计算、审批流配置与统计分析等扩展能力，建议结合后端业务规则与流程设计进行落地。同时，建议在审批完成后与考勤系统建立稳定的数据同步机制，确保数据一致性。

[本节为总结性内容，不直接分析具体源码文件]

## 附录

### API 定义与参数说明（请假）
- createLeave(data: BpmOALeaveApi.Leave)
  - 请求体：Leave 对象（包含 type、startTime、endTime、reason 等）
  - 返回：申请结果
- updateLeave(data: BpmOALeaveApi.Leave)
  - 请求体：Leave 对象（包含 id 与更新字段）
  - 返回：更新结果
- getLeave(id: number)
  - 查询参数：id
  - 返回：单条请假记录
- getLeavePage(params: PageParam)
  - 查询参数：分页参数
  - 返回：分页结果（包含列表与总数）

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L40)
- [apps/web-ele/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-ele/src/api/bpm/oa/leave/index.ts#L19-L40)

### API 定义与参数说明（流程实例）
- getApprovalDetail(params: any)
  - 查询参数：流程实例相关标识
  - 返回：审批详情（节点、表单变量、任务）
- getNextApprovalNodes(params: any)
  - 查询参数：流程实例相关标识
  - 返回：下一审批节点集合
- getProcessInstance(id: number)
  - 查询参数：流程实例 ID
  - 返回：流程实例详情

章节来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:193-207](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L193-L207)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:168-173](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L168-L173)