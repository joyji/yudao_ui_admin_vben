# 流程实例 API

<cite>
**本文引用的文件**
- [processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts)
- [simple-bpm-viewer.vue](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue)
- [userGroup/index.ts](file://apps/web-antd/src/api/bpm/userGroup/index.ts)
- [request.ts](file://apps/web-antd/src/api/request.ts)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)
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
本文件系统化梳理“流程实例管理 API”的设计与使用规范，覆盖流程实例的启动、查询、终止、监控等管理能力，以及实例任务查询、实例历史记录、实例统计分析等扩展能力。文档同时说明实例与用户权限关联、实例数据隔离等业务场景的 API 规范，帮助前后端协同开发与集成。

## 项目结构
围绕流程实例管理的核心文件组织如下：
- API 层：提供流程实例与任务的 REST 接口封装，统一通过请求客户端发起 HTTP 请求。
- 视图层：提供流程实例详情可视化组件，用于渲染 BPMN 模型视图与任务状态映射。
- 权限与用户组：提供用户组相关接口，支撑流程实例的审批人、抄送人等权限控制。

```mermaid
graph TB
subgraph "前端 API 层"
PI["流程实例 API<br/>processInstance/index.ts"]
TK["流程任务 API<br/>task/index.ts"]
UG["用户组 API<br/>userGroup/index.ts"]
REQ["请求客户端<br/>request.ts"]
end
subgraph "视图层"
VIEW["流程实例可视化组件<br/>simple-bpm-viewer.vue"]
CONSTS["常量与枚举<br/>consts.ts"]
end
PI --> REQ
TK --> REQ
UG --> REQ
VIEW --> CONSTS
VIEW --> PI
VIEW --> TK
```

图表来源
- [processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [userGroup/index.ts:1-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L53)
- [request.ts](file://apps/web-antd/src/api/request.ts)
- [simple-bpm-viewer.vue:1-179](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L1-L179)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)

章节来源
- [processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [userGroup/index.ts:1-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L53)
- [simple-bpm-viewer.vue:1-179](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L1-L179)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)

## 核心组件
- 流程实例 API：提供实例分页查询（我的/管理员）、实例详情、实例创建、实例取消（申请人/管理员）、实例更新、审批详情、下一审批节点、BPMN 模型视图、打印数据等接口。
- 流程任务 API：提供待办/已办/管理分页、审批/驳回、退回、委派、转派、加签/减签、抄送、撤回、按实例 ID 查询任务列表等接口。
- 视图组件：根据模型视图与任务状态，动态计算并渲染流程节点的执行状态（未开始/运行中/已批准/已拒绝等）。
- 用户组 API：提供用户组的分页、详情、新增、修改、删除、简单列表等接口，支撑流程实例的审批人/抄送人等权限配置。

章节来源
- [processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)
- [task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)
- [simple-bpm-viewer.vue:71-168](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L71-L168)
- [userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)

## 架构总览
下图展示流程实例管理在前端的调用链路与数据流：

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant PI as "流程实例 API"
participant TK as "流程任务 API"
participant VIEW as "流程实例可视化组件"
participant REQ as "请求客户端"
UI->>PI : "查询我的/管理员实例分页"
PI->>REQ : "GET /bpm/process-instance/my-page 或 manager-page"
REQ-->>PI : "返回分页结果"
PI-->>UI : "实例列表"
UI->>PI : "创建实例"
PI->>REQ : "POST /bpm/process-instance/create"
REQ-->>PI : "返回实例详情"
PI-->>UI : "实例详情"
UI->>PI : "查询实例详情"
PI->>REQ : "GET /bpm/process-instance/get?id=..."
REQ-->>PI : "返回实例详情"
PI-->>UI : "实例详情"
UI->>TK : "按实例 ID 查询任务列表"
TK->>REQ : "GET /bpm/task/list-by-process-instance-id?processInstanceId=..."
REQ-->>TK : "返回任务列表"
TK-->>UI : "任务列表"
UI->>VIEW : "传入模型视图与任务状态"
VIEW-->>UI : "渲染流程节点状态"
```

图表来源
- [processInstance/index.ts:121-173](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L173)
- [task/index.ts:68-73](file://apps/web-antd/src/api/bpm/task/index.ts#L68-L73)
- [simple-bpm-viewer.vue:29-59](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L29-L59)
- [request.ts](file://apps/web-antd/src/api/request.ts)

## 详细组件分析

### 流程实例 API 组件
- 实例分页查询
  - 我的实例分页：GET /bpm/process-instance/my-page
  - 管理员实例分页：GET /bpm/process-instance/manager-page
- 实例详情
  - GET /bpm/process-instance/get?id={id}
- 实例创建
  - POST /bpm/process-instance/create
- 实例取消
  - 申请人取消：DELETE /bpm/process-instance/cancel-by-start-user
  - 管理员取消：DELETE /bpm/process-instance/cancel-by-admin
- 实例更新
  - PUT /bpm/process-instance/update
- 实例复制分页
  - GET /bpm/process-instance/copy/page
- 审批详情
  - GET /bpm/process-instance/get-approval-detail
- 下一审批节点
  - GET /bpm/process-instance/get-next-approval-nodes
- BPMN 模型视图
  - GET /bpm/process-instance/get-bpmn-model-view?id={id}
- 打印数据
  - GET /bpm/process-instance/get-print-data?processInstanceId={id}

```mermaid
flowchart TD
Start(["调用流程实例 API"]) --> MyPage["查询我的实例分页"]
Start --> ManagerPage["查询管理员实例分页"]
Start --> Create["创建实例"]
Start --> GetDetail["查询实例详情"]
Start --> CancelStart["申请人取消"]
Start --> CancelAdmin["管理员取消"]
Start --> Update["更新实例"]
Start --> CopyPage["查询复制实例分页"]
Start --> ApprovalDetail["获取审批详情"]
Start --> NextNodes["获取下一审批节点"]
Start --> BpmnView["获取 BPMN 模型视图"]
Start --> PrintData["获取打印数据"]
MyPage --> End(["结束"])
ManagerPage --> End
Create --> End
GetDetail --> End
CancelStart --> End
CancelAdmin --> End
Update --> End
CopyPage --> End
ApprovalDetail --> End
NextNodes --> End
BpmnView --> End
PrintData --> End
```

图表来源
- [processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)

章节来源
- [processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)

### 流程任务 API 组件
- 待办任务分页：GET /bpm/task/todo-page
- 已办任务分页：GET /bpm/task/done-page
- 任务管理分页：GET /bpm/task/manager-page
- 审批任务：PUT /bpm/task/approve
- 驳回任务：PUT /bpm/task/reject
- 退回任务：PUT /bpm/task/return
- 委派任务：PUT /bpm/task/delegate
- 转派任务：PUT /bpm/task/transfer
- 加签任务：PUT /bpm/task/create-sign
- 减签任务：DELETE /bpm/task/delete-sign
- 抄送任务：PUT /bpm/task/copy
- 撤回任务：PUT /bpm/task/withdraw?taskId={id}
- 按实例 ID 查询任务列表：GET /bpm/task/list-by-process-instance-id?processInstanceId={id}
- 获取可退回节点列表：GET /bpm/task/list-by-return?id={id}
- 获取加签任务列表：GET /bpm/task/list-by-parent-task-id?parentTaskId={id}

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant TK as "流程任务 API"
participant REQ as "请求客户端"
UI->>TK : "按实例 ID 查询任务列表"
TK->>REQ : "GET /bpm/task/list-by-process-instance-id?processInstanceId=..."
REQ-->>TK : "返回任务列表"
TK-->>UI : "任务列表"
UI->>TK : "审批/驳回/退回/委派/转派/加签/减签/抄送/撤回"
TK->>REQ : "PUT/DELETE 对应路径"
REQ-->>TK : "返回处理结果"
TK-->>UI : "处理结果"
```

图表来源
- [task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)
- [request.ts](file://apps/web-antd/src/api/request.ts)

章节来源
- [task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)

### 流程实例可视化组件
该组件根据传入的模型视图与任务状态，为不同类型的流程节点设置执行状态（未开始/运行中/已批准/已拒绝），并支持网关节点的条件子节点状态递归计算。

```mermaid
flowchart TD
A["接收模型视图与任务状态"] --> B["初始化状态集合<br/>已拒绝/未完成/已完成/已完成连线"]
B --> C["遍历节点并设置状态"]
C --> D{"节点类型"}
D --> |开始/审批/办理/子流程| E["根据状态集合设置为未开始/运行中/已批准/已拒绝"]
D --> |抄送/延迟器/触发器| F["仅通过或未执行"]
D --> |条件节点| G["依据连线完成情况设置"]
D --> |网关节点| H["依据活动完成情况设置，并递归处理条件子节点"]
E --> I["递归处理子节点"]
F --> I
G --> I
H --> I
I --> J["输出带状态的简单模型"]
```

图表来源
- [simple-bpm-viewer.vue:71-168](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L71-L168)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)

章节来源
- [simple-bpm-viewer.vue:71-168](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L71-L168)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)

### 用户组 API 组件
- 分页查询：GET /bpm/user-group/page
- 详情查询：GET /bpm/user-group/get?id={id}
- 新增：POST /bpm/user-group/create
- 修改：PUT /bpm/user-group/update
- 删除：DELETE /bpm/user-group/delete?id={id}
- 简单列表：GET /bpm/user-group/simple-list

章节来源
- [userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)

## 依赖关系分析
- API 层依赖请求客户端进行网络通信，统一处理参数与响应。
- 视图层依赖常量与枚举（如节点类型、任务状态）进行节点状态计算与渲染。
- 流程实例与任务 API 之间存在数据耦合：实例详情与任务列表相互补充，共同构成流程实例的完整视图。

```mermaid
graph LR
REQ["请求客户端"] --> PI["流程实例 API"]
REQ --> TK["流程任务 API"]
REQ --> UG["用户组 API"]
PI --> VIEW["流程实例可视化组件"]
TK --> VIEW
CONSTS["常量与枚举"] --> VIEW
```

图表来源
- [request.ts](file://apps/web-antd/src/api/request.ts)
- [processInstance/index.ts:1-11](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L11)
- [task/index.ts:1-5](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L5)
- [userGroup/index.ts:1-3](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L3)
- [simple-bpm-viewer.vue:6](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L6)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)

章节来源
- [processInstance/index.ts:1-11](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L11)
- [task/index.ts:1-5](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L5)
- [userGroup/index.ts:1-3](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L3)
- [simple-bpm-viewer.vue:6](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L6)
- [constants.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/consts.ts)

## 性能考量
- 分页查询：优先使用分页接口（我的/管理员实例分页、任务分页）以降低一次性传输的数据量。
- 按实例 ID 查询任务列表：在进入实例详情时再拉取任务列表，避免不必要的全量请求。
- 可视化渲染：组件内部对节点状态进行本地计算，减少重复网络请求；建议在模型视图变化时才重新计算。
- 批量操作：审批/退回/委派/转派等操作建议合并为批量接口（若后端支持），以减少往返次数。

## 故障排查指南
- 网络错误
  - 检查请求客户端配置与后端服务连通性。
  - 关注接口返回的状态码与错误信息，定位具体失败原因。
- 数据不一致
  - 实例与任务状态不一致：检查模型视图与任务状态集合是否同步更新。
  - 节点状态异常：核对节点类型与状态映射逻辑，确保网关节点的条件子节点递归处理正确。
- 权限问题
  - 用户组接口返回权限不足：确认当前用户角色与流程实例的审批/抄送权限配置。
- 性能问题
  - 大数据量分页：确认分页参数合理，避免一次性请求过多数据。
  - 视图渲染卡顿：减少不必要的 watch 触发，优化模型视图的深度与复杂度。

章节来源
- [request.ts](file://apps/web-antd/src/api/request.ts)
- [simple-bpm-viewer.vue:29-59](file://apps/web-antd/src/views/bpm/processInstance/detail/modules/simple-bpm-viewer.vue#L29-L59)
- [userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)

## 结论
流程实例管理 API 提供了从实例创建、查询、取消到任务审批、退回、委派、转派、加减签、抄送、撤回的完整能力，并通过可视化组件实现流程节点状态的直观呈现。结合用户组接口，可有效支撑流程实例的权限控制与数据隔离。建议在实际集成中遵循分页与按需加载原则，确保良好的用户体验与系统性能。

## 附录
- API 使用示例（路径）
  - 查询我的实例分页：GET /bpm/process-instance/my-page
  - 查询管理员实例分页：GET /bpm/process-instance/manager-page
  - 创建实例：POST /bpm/process-instance/create
  - 查询实例详情：GET /bpm/process-instance/get?id={id}
  - 申请人取消实例：DELETE /bpm/process-instance/cancel-by-start-user
  - 管理员取消实例：DELETE /bpm/process-instance/cancel-by-admin
  - 更新实例：PUT /bpm/process-instance/update
  - 查询复制实例分页：GET /bpm/process-instance/copy/page
  - 获取审批详情：GET /bpm/process-instance/get-approval-detail
  - 获取下一审批节点：GET /bpm/process-instance/get-next-approval-nodes
  - 获取 BPMN 模型视图：GET /bpm/process-instance/get-bpmn-model-view?id={id}
  - 获取打印数据：GET /bpm/process-instance/get-print-data?processInstanceId={id}
  - 按实例 ID 查询任务列表：GET /bpm/task/list-by-process-instance-id?processInstanceId={id}
  - 审批任务：PUT /bpm/task/approve
  - 驳回任务：PUT /bpm/task/reject
  - 退回任务：PUT /bpm/task/return
  - 委派任务：PUT /bpm/task/delegate
  - 转派任务：PUT /bpm/task/transfer
  - 加签任务：PUT /bpm/task/create-sign
  - 减签任务：DELETE /bpm/task/delete-sign
  - 抄送任务：PUT /bpm/task/copy
  - 撤回任务：PUT /bpm/task/withdraw?taskId={id}
  - 用户组分页：GET /bpm/user-group/page
  - 用户组详情：GET /bpm/user-group/get?id={id}
  - 用户组新增：POST /bpm/user-group/create
  - 用户组修改：PUT /bpm/user-group/update
  - 用户组删除：DELETE /bpm/user-group/delete?id={id}
  - 用户组简单列表：GET /bpm/user-group/simple-list

章节来源
- [processInstance/index.ts:121-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L222)
- [task/index.ts:36-123](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L123)
- [userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)