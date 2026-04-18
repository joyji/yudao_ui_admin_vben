# 任务管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts)
- [apps/web-antd/src/api/bpm/category/index.ts](file://apps/web-antd/src/api/bpm/category/index.ts)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/router/routes/modules/bpm.ts](file://apps/web-antd/src/router/routes/modules/bpm.ts)
- [packages/constants/src/biz-bpm-enum.ts](file://packages/constants/src/biz-bpm-enum.ts)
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
本文件面向“任务管理 API”的使用与集成，覆盖流程任务的查询（待办、已办、管理）、任务处理（审批、驳回、退回、撤回）、任务委派与转办、加减签、抄送、任务统计与流程实例联动等能力。同时给出任务状态管理、权限控制、超时处理与统计分析的接口规范建议，并说明任务与用户角色的关联方式以及任务提醒通知的业务对接要点。

## 项目结构
后端服务通过统一请求客户端发起 HTTP 请求，前端在各模块下按功能域组织 API 文件：
- 任务域：查询待办/已办/管理分页、任务处理、退回、委派、转办、加减签、抄送、撤回、按流程实例/父任务查询等
- 流程实例域：我的流程实例分页、管理员分页、详情、审批详情、下一节点、BPMN 模型视图、打印数据等
- 流程模型/分类/表单域：模型列表/详情/更新/部署/清理；分类分页/详情/新增/修改/删除/排序；表单分页/详情/新增/修改/删除/简单列表

```mermaid
graph TB
subgraph "前端 API 模块"
T["任务模块<br/>task/index.ts"]
P["流程实例模块<br/>processInstance/index.ts"]
M["模型模块<br/>model/index.ts"]
C["分类模块<br/>category/index.ts"]
F["表单模块<br/>form/index.ts"]
end
subgraph "路由模块"
R["BPM 路由<br/>router/routes/modules/bpm.ts"]
end
subgraph "常量/枚举"
E["BPM 枚举<br/>biz-bpm-enum.ts"]
end
T --> P
T --> M
P --> M
M --> C
M --> F
R --> T
R --> P
R --> M
R --> C
R --> F
T --> E
P --> E
```

**图表来源**
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)
- [packages/constants/src/biz-bpm-enum.ts:1-100](file://packages/constants/src/biz-bpm-enum.ts#L1-L100)

**章节来源**
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)
- [packages/constants/src/biz-bpm-enum.ts:1-100](file://packages/constants/src/biz-bpm-enum.ts#L1-L100)

## 核心组件
- 任务模块（task）：提供任务查询与操作的完整集合，包括分页查询、审批/驳回、退回、委派、转办、加减签、抄送、撤回、按流程实例/父任务查询等
- 流程实例模块（processInstance）：提供流程实例的分页、详情、审批详情、下一节点、BPMN 模型视图、打印数据等
- 模型/分类/表单模块（model/category/form）：提供模型的 CRUD、部署、清理；分类的分页与排序；表单的分页与简单列表

**章节来源**
- [apps/web-antd/src/api/bpm/task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)
- [apps/web-antd/src/api/bpm/model/index.ts:55-113](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:17-61](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:18-49](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L49)

## 架构总览
前端通过统一请求客户端调用后端接口，任务与流程实例紧密耦合：任务属于流程实例，流程实例承载表单与审批历史；模型/分类/表单为流程的基础设施。

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant TaskAPI as "任务模块 API"
participant ProcInstAPI as "流程实例模块 API"
participant ModelAPI as "模型/分类/表单 API"
UI->>TaskAPI : 查询待办/已办/管理分页
UI->>TaskAPI : 审批/驳回/退回/委派/转办/加签/减签/抄送/撤回
UI->>ProcInstAPI : 查询流程实例详情/审批详情/下一节点
UI->>ModelAPI : 获取模型/分类/表单数据
TaskAPI-->>UI : 返回任务分页与详情
ProcInstAPI-->>UI : 返回流程实例与审批信息
ModelAPI-->>UI : 返回模型/分类/表单列表
```

**图表来源**
- [apps/web-antd/src/api/bpm/task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)
- [apps/web-antd/src/api/bpm/model/index.ts:55-113](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:17-61](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:18-49](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L49)

## 详细组件分析

### 任务模块 API
- 分页查询
  - 待办任务分页：GET /bpm/task/todo-page
  - 已办任务分页：GET /bpm/task/done-page
  - 任务管理分页：GET /bpm/task/manager-page
- 任务详情与列表
  - 根据流程实例 ID 查询任务列表：GET /bpm/task/list-by-process-instance-id?processInstanceId=...
  - 获取所有可退回的节点：GET /bpm/task/list-by-return?id=...
  - 获取加签任务列表：GET /bpm/task/list-by-parent-task-id?parentTaskId=...
- 任务处理
  - 审批任务：PUT /bpm/task/approve
  - 驳回任务：PUT /bpm/task/reject
  - 退回任务：PUT /bpm/task/return
  - 委派任务：PUT /bpm/task/delegate
  - 转派任务：PUT /bpm/task/transfer
  - 加签任务：PUT /bpm/task/create-sign
  - 减签任务：DELETE /bpm/task/delete-sign
  - 抄送任务：PUT /bpm/task/copy
  - 撤回任务：PUT /bpm/task/withdraw?taskId=...

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant TaskAPI as "任务模块 API"
participant Backend as "后端服务"
UI->>TaskAPI : approveTask(data)
TaskAPI->>Backend : PUT /bpm/task/approve
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : rejectTask(data)
TaskAPI->>Backend : PUT /bpm/task/reject
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : returnTask(data)
TaskAPI->>Backend : PUT /bpm/task/return
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : delegateTask(data)
TaskAPI->>Backend : PUT /bpm/task/delegate
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : transferTask(data)
TaskAPI->>Backend : PUT /bpm/task/transfer
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : signCreateTask(data)
TaskAPI->>Backend : PUT /bpm/task/create-sign
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : signDeleteTask(data)
TaskAPI->>Backend : DELETE /bpm/task/delete-sign
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : copyTask(data)
TaskAPI->>Backend : PUT /bpm/task/copy
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
UI->>TaskAPI : withdrawTask(taskId)
TaskAPI->>Backend : PUT /bpm/task/withdraw?taskId=...
Backend-->>TaskAPI : {success : true}
TaskAPI-->>UI : Promise.resolve()
```

**图表来源**
- [apps/web-antd/src/api/bpm/task/index.ts:58-123](file://apps/web-antd/src/api/bpm/task/index.ts#L58-L123)

**章节来源**
- [apps/web-antd/src/api/bpm/task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)

### 流程实例模块 API
- 我的流程实例分页：GET /bpm/process-instance/my-page
- 管理员流程实例分页：GET /bpm/process-instance/manager-page
- 新增流程实例：POST /bpm/process-instance/create
- 申请人主动取消：DELETE /bpm/process-instance/cancel-by-start-user
- 管理员取消：DELETE /bpm/process-instance/cancel-by-admin
- 查询流程实例详情：GET /bpm/process-instance/get?id=...
- 查询复制流程实例分页：GET /bpm/process-instance/copy/page
- 更新流程实例：PUT /bpm/process-instance/update
- 获取审批详情：GET /bpm/process-instance/get-approval-detail
- 获取下一审批节点：GET /bpm/process-instance/get-next-approval-nodes
- 获取 BPMN 模型视图：GET /bpm/process-instance/get-bpmn-model-view?id=...
- 获取打印数据：GET /bpm/process-instance/get-print-data?processInstanceId=...

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant ProcInstAPI as "流程实例模块 API"
participant Backend as "后端服务"
UI->>ProcInstAPI : getProcessInstanceMyPage(params)
ProcInstAPI->>Backend : GET /bpm/process-instance/my-page
Backend-->>ProcInstAPI : PageResult
ProcInstAPI-->>UI : 返回我的流程实例分页
UI->>ProcInstAPI : getProcessInstanceManagerPage(params)
ProcInstAPI->>Backend : GET /bpm/process-instance/manager-page
Backend-->>ProcInstAPI : PageResult
ProcInstAPI-->>UI : 返回管理员流程实例分页
UI->>ProcInstAPI : getProcessInstance(id)
ProcInstAPI->>Backend : GET /bpm/process-instance/get?id=...
Backend-->>ProcInstAPI : ProcessInstance
ProcInstAPI-->>UI : 返回流程实例详情
UI->>ProcInstAPI : getApprovalDetail(params)
ProcInstAPI->>Backend : GET /bpm/process-instance/get-approval-detail
Backend-->>ProcInstAPI : ApprovalDetailRespVO
ProcInstAPI-->>UI : 返回审批详情
```

**图表来源**
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)

**章节来源**
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)

### 模型/分类/表单模块 API
- 模型
  - 列表/详情/更新/批量排序/更新 BPMN/XML/状态/创建/删除/部署/清理
- 分类
  - 分页/详情/新增/修改/删除/简单列表/批量排序
- 表单
  - 分页/详情/新增/修改/删除/简单列表

```mermaid
flowchart TD
Start(["开始"]) --> List["获取模型列表"]
List --> Detail["获取模型详情"]
Detail --> Update["更新模型/状态/BPMN/XML"]
Update --> Deploy["部署模型"]
Deploy --> Clean["清理模型"]
Start --> CatPage["获取分类分页/详情/新增/修改/删除/排序"]
Start --> FormPage["获取表单分页/详情/新增/修改/删除/简单列表"]
Clean --> End(["结束"])
CatPage --> End
FormPage --> End
```

**图表来源**
- [apps/web-antd/src/api/bpm/model/index.ts:55-113](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:17-61](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:18-49](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L49)

**章节来源**
- [apps/web-antd/src/api/bpm/model/index.ts:55-113](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:17-61](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:18-49](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L49)

## 依赖关系分析
- 任务模块依赖流程实例模块以获取任务所属流程实例与上下文
- 流程实例模块依赖模型模块以获取流程定义与表单信息
- 模型模块依赖分类与表单模块以建立流程与表单/分类的关系
- 路由模块承载任务与流程实例相关页面的导航与参数传递

```mermaid
graph LR
TaskAPI["任务模块 API"] --> ProcInstAPI["流程实例模块 API"]
ProcInstAPI --> ModelAPI["模型模块 API"]
ModelAPI --> CatAPI["分类模块 API"]
ModelAPI --> FormAPI["表单模块 API"]
Routes["BPM 路由"] --> TaskAPI
Routes --> ProcInstAPI
Routes --> ModelAPI
Routes --> CatAPI
Routes --> FormAPI
```

**图表来源**
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)

**章节来源**
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)

## 性能考量
- 分页查询：优先使用分页接口（如待办/已办/管理分页），避免一次性加载大量数据
- 并发控制：对同一流程实例的多次任务操作应串行化，防止并发冲突
- 缓存策略：对不频繁变动的数据（如模型/分类/表单）可采用本地缓存或请求层缓存
- 网络优化：合理设置请求超时与重试策略，避免阻塞 UI

## 故障排查指南
- 接口返回错误码与错误消息：检查请求参数是否正确（如流程实例 ID、任务 ID、用户 ID）
- 权限不足：确认当前用户是否具备任务处理权限（审批人/委托人/转办人/抄送人等）
- 任务状态异常：退回/撤回后需重新计算下一节点，确保流程定义正确
- 超时处理：长时间无操作的任务应触发超时回调，及时通知相关人员
- 统计分析：核对统计数据的时间范围与过滤条件，确保与业务口径一致

## 结论
本文档系统梳理了任务管理 API 的查询、处理、委派、转办、退回、加减签、抄送、撤回等核心能力，并给出了与流程实例、模型、分类、表单的依赖关系与路由映射。结合权限控制、超时处理与统计分析建议，可支撑企业级工作流的高效运行与可观测性。

## 附录

### 任务状态管理与权限控制
- 任务状态：参考节点类型与候选人策略枚举，明确任务在流程中的角色与处理路径
- 权限控制：审批人/委托人/转办人/抄送人等角色在不同节点具备不同操作权限
- 超时处理：对长时间未处理的任务进行告警与自动流转
- 统计分析：按发起人、部门、节点、耗时等维度生成统计报表

**章节来源**
- [packages/constants/src/biz-bpm-enum.ts:1-100](file://packages/constants/src/biz-bpm-enum.ts#L1-L100)

### 任务与用户角色关联
- 候选人策略：支持指定角色、部门成员、部门负责人、岗位、用户组、表单字段等多种策略
- 任务分配：根据策略动态选择处理人，支持多人会签/或签/顺序审批
- 任务代理：委托/转办/加签/减签满足复杂协作场景

**章节来源**
- [packages/constants/src/biz-bpm-enum.ts:1-100](file://packages/constants/src/biz-bpm-enum.ts#L1-L100)

### 任务提醒通知
- 事件驱动：任务创建、审批、退回、超时、完成等关键节点触发通知
- 通知渠道：站内信、邮件、短信、企业微信等
- 通知内容：包含流程名称、任务名称、处理时限、链接直达等

[本节为概念性说明，无需列出具体文件来源]