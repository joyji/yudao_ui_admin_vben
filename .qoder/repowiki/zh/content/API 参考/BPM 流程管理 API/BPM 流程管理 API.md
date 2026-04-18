# BPM 流程管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/category/index.ts](file://apps/web-antd/src/api/bpm/category/index.ts)
- [apps/web-antd/src/api/bpm/definition/index.ts](file://apps/web-antd/src/api/bpm/definition/index.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/api/bpm/task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts)
- [apps/web-antd/src/api/bpm/userGroup/index.ts](file://apps/web-antd/src/api/bpm/userGroup/index.ts)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts)
- [apps/web-antd/src/api/bpm/processListener/index.ts](file://apps/web-antd/src/api/bpm/processListener/index.ts)
- [apps/web-antd/src/api/bpm/processExpression/index.ts](file://apps/web-antd/src/api/bpm/processExpression/index.ts)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全考虑](#性能与安全考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 BPM（业务流程管理）模块的 API 文档，覆盖流程分类、流程定义、流程实例、任务管理、用户组、流程表单、流程模型、流程监听器、流程表达式以及 OA 请假等接口规范。文档同时提供流程设计、流程启动、任务审批、流程监控等关键场景的 API 使用说明，并对增删改查、状态变更、权限控制、租户隔离、请求加密与响应统一格式等进行系统性说明。

## 项目结构
BPM API 位于前端应用的 API 层中，按功能域划分文件夹，每个域暴露一组标准的 CRUD 与业务方法。请求客户端在统一入口封装了鉴权、语言、租户、加密、响应格式等横切能力。

```mermaid
graph TB
subgraph "BPM API 域"
CAT["流程分类<br/>category/index.ts"]
DEF["流程定义<br/>definition/index.ts"]
INST["流程实例<br/>processInstance/index.ts"]
TASK["任务管理<br/>task/index.ts"]
UGRP["用户组<br/>userGroup/index.ts"]
FORM["流程表单<br/>form/index.ts"]
MDL["流程模型<br/>model/index.ts"]
LSN["流程监听器<br/>processListener/index.ts"]
EXP["流程表达式<br/>processExpression/index.ts"]
OA["OA 请假<br/>oa/leave/index.ts"]
end
REQ["请求客户端<br/>api/request.ts"]
CAT --> REQ
DEF --> REQ
INST --> REQ
TASK --> REQ
UGRP --> REQ
FORM --> REQ
MDL --> REQ
LSN --> REQ
EXP --> REQ
OA --> REQ
```

图表来源
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/processListener/index.ts:1-51](file://apps/web-antd/src/api/bpm/processListener/index.ts#L1-L51)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/processListener/index.ts:1-51](file://apps/web-antd/src/api/bpm/processListener/index.ts#L1-L51)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 核心组件
- 请求客户端：统一封装鉴权头、语言、租户、加密、响应格式与错误处理。
- BPM 功能域：以命名空间与函数形式暴露各模块的 CRUD 与业务接口。
- 数据模型：通过 TypeScript 命名空间定义实体结构，便于前后端契约一致。

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/bpm/category/index.ts:5-15](file://apps/web-antd/src/api/bpm/category/index.ts#L5-L15)
- [apps/web-antd/src/api/bpm/definition/index.ts:7-30](file://apps/web-antd/src/api/bpm/definition/index.ts#L7-L30)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:13-119](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L13-L119)
- [apps/web-antd/src/api/bpm/task/index.ts:7-34](file://apps/web-antd/src/api/bpm/task/index.ts#L7-L34)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:5-16](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L5-L16)
- [apps/web-antd/src/api/bpm/form/index.ts:5-16](file://apps/web-antd/src/api/bpm/form/index.ts#L5-L16)
- [apps/web-antd/src/api/bpm/model/index.ts:3-46](file://apps/web-antd/src/api/bpm/model/index.ts#L3-L46)
- [apps/web-antd/src/api/bpm/processListener/index.ts:5-16](file://apps/web-antd/src/api/bpm/processListener/index.ts#L5-L16)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:5-13](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L5-L13)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:5-17](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L5-L17)

## 架构总览
BPM API 的调用链路如下：前端组件调用对应模块的 API 方法，这些方法内部通过请求客户端发起 HTTP 请求；请求客户端负责添加鉴权、语言、租户、加密等头部，并统一处理响应格式与错误提示。

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "BPM API 方法"
participant REQ as "请求客户端"
participant SVC as "后端服务"
UI->>API : 调用具体 API 方法
API->>REQ : 发起 HTTP 请求(含参数/体)
REQ->>REQ : 注入鉴权/语言/租户/加密头
REQ->>SVC : 发送请求
SVC-->>REQ : 返回响应(统一格式)
REQ-->>API : 解密/格式化响应
API-->>UI : 返回业务结果
```

图表来源
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)
- [apps/web-antd/src/api/bpm/category/index.ts:18-30](file://apps/web-antd/src/api/bpm/category/index.ts#L18-L30)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:138-143](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L138-L143)

章节来源
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)

## 详细组件分析

### 流程分类 API
- 接口范围：分页查询、详情查询、新增、修改、删除、简单列表、批量排序更新。
- 关键点：支持分页参数与简单列表；批量排序通过逗号拼接传参。
- 典型用途：流程分类的维护与下拉选择。

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)

### 流程定义 API
- 接口范围：按 id/key 查询、分页、列表、简单列表。
- 关键点：返回结构包含流程定义元信息、关联模型、表单信息、图标等。
- 典型用途：流程定义的检索与展示。

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)

### 流程实例 API
- 接口范围：我的实例分页、管理员分页、新增、取消（申请人/管理员）、详情、复制分页、更新、审批详情、下一审批节点、BPMN 模型视图、打印数据。
- 关键点：审批详情包含节点与任务明细；打印数据包含模板启用与 HTML。
- 典型用途：流程启动、监控、审批、撤销、打印。

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant INST as "流程实例 API"
participant TASK as "任务 API"
participant REQ as "请求客户端"
participant SVC as "后端服务"
UI->>INST : createProcessInstance(提交表单数据)
INST->>REQ : POST /bpm/process-instance/create
REQ->>SVC : 发送请求
SVC-->>REQ : 返回实例信息
REQ-->>INST : 返回结果
INST-->>UI : 显示实例
UI->>TASK : getTaskTodoPage(待办分页)
TASK->>REQ : GET /bpm/task/todo-page
REQ->>SVC : 发送请求
SVC-->>REQ : 返回任务列表
REQ-->>TASK : 返回结果
TASK-->>UI : 展示待办
```

图表来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:137-173](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L137-L173)
- [apps/web-antd/src/api/bpm/task/index.ts:36-56](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L56)
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)

章节来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)

### 任务管理 API
- 接口范围：待办分页、已办分页、任务管理分页、审批、驳回、按实例查询任务、退回相关、委派/转派、加签/减签、抄送、撤回、子任务列表。
- 关键点：审批/驳回/退回/委派/转派/加签/减签/抄送/撤回均通过 PUT/DELETE/POST 发起。
- 典型用途：审批操作、任务流转、协作与监督。

```mermaid
flowchart TD
Start(["开始"]) --> ChooseOp{"选择操作"}
ChooseOp --> |审批| Approve["approveTask(审批)"]
ChooseOp --> |驳回| Reject["rejectTask(驳回)"]
ChooseOp --> |退回| Return["returnTask(退回)"]
ChooseOp --> |委派| Delegate["delegateTask(委派)"]
ChooseOp --> |转派| Transfer["transferTask(转派)"]
ChooseOp --> |加签| SignCreate["signCreateTask(加签)"]
ChooseOp --> |减签| SignDelete["signDeleteTask(减签)"]
ChooseOp --> |抄送| Copy["copyTask(抄送)"]
ChooseOp --> |撤回| Withdraw["withdrawTask(撤回)"]
Approve --> End(["结束"])
Reject --> End
Return --> End
Delegate --> End
Transfer --> End
SignCreate --> End
SignDelete --> End
Copy --> End
Withdraw --> End
```

图表来源
- [apps/web-antd/src/api/bpm/task/index.ts:58-122](file://apps/web-antd/src/api/bpm/task/index.ts#L58-L122)

章节来源
- [apps/web-antd/src/api/bpm/task/index.ts:36-122](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L122)

### 用户组 API
- 接口范围：分页、详情、新增、修改、删除、简单列表。
- 关键点：包含成员列表与状态字段。
- 典型用途：为流程角色或候选者提供用户集合。

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)

### 流程表单 API
- 接口范围：分页、详情、创建、更新、删除、简单列表。
- 关键点：表单配置与字段列表用于驱动动态表单渲染。
- 典型用途：流程表单的设计与复用。

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

### 流程模型 API
- 接口范围：列表、详情、更新、批量排序、更新 BPMN、更新状态、创建、删除、部署、清理。
- 关键点：模型包含 BPMN XML 与表单绑定信息；部署后生成流程定义。
- 典型用途：流程设计器产出模型并发布。

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)

### 流程监听器 API
- 接口范围：分页、详情、新增、修改、删除。
- 关键点：监听器类型、事件、值类型与值字段构成监听规则。
- 典型用途：流程生命周期事件的扩展点。

章节来源
- [apps/web-antd/src/api/bpm/processListener/index.ts:18-50](file://apps/web-antd/src/api/bpm/processListener/index.ts#L18-L50)

### 流程表达式 API
- 接口范围：分页、详情、新增、修改、删除、导出 Excel。
- 关键点：表达式用于流程中的条件判断与动态计算。
- 典型用途：流程规则的集中管理与导出。

章节来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)

### OA 请假 API
- 接口范围：创建、更新、详情、分页。
- 关键点：与流程实例关联，支持流程驱动的审批。
- 典型用途：基于 BPM 的请假审批流。

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L40)

## 依赖关系分析
- 统一请求客户端：所有 BPM API 通过同一请求客户端发起 HTTP 请求，确保鉴权、语言、租户、加密、响应格式的一致性。
- 横切能力：
  - 鉴权：自动注入 Authorization 头。
  - 语言：注入 Accept-Language。
  - 租户：在多租户开启时注入 tenant-id 与 visit-tenant-id。
  - 加密：按请求头标记决定是否加密请求体与解密响应体。
  - 错误处理：统一响应格式与错误消息提示。

```mermaid
graph LR
API_CAT["category/index.ts"] --> REQ["request.ts"]
API_DEF["definition/index.ts"] --> REQ
API_INST["processInstance/index.ts"] --> REQ
API_TASK["task/index.ts"] --> REQ
API_UGRP["userGroup/index.ts"] --> REQ
API_FORM["form/index.ts"] --> REQ
API_MDL["model/index.ts"] --> REQ
API_LSN["processListener/index.ts"] --> REQ
API_EXP["processExpression/index.ts"] --> REQ
API_OA["oa/leave/index.ts"] --> REQ
```

图表来源
- [apps/web-antd/src/api/bpm/category/index.ts](file://apps/web-antd/src/api/bpm/category/index.ts#L3)
- [apps/web-antd/src/api/bpm/definition/index.ts](file://apps/web-antd/src/api/bpm/definition/index.ts#L5)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L11)
- [apps/web-antd/src/api/bpm/task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts#L5)
- [apps/web-antd/src/api/bpm/userGroup/index.ts](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L3)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts#L3)
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts#L1)
- [apps/web-antd/src/api/bpm/processListener/index.ts](file://apps/web-antd/src/api/bpm/processListener/index.ts#L3)
- [apps/web-antd/src/api/bpm/processExpression/index.ts](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L3)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L3)
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)

章节来源
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)

## 性能与安全考虑
- 性能
  - 分页接口：优先使用分页查询，避免一次性加载大量数据。
  - 简单列表：仅需基础字段时使用简单列表接口，减少传输开销。
  - 批量操作：批量排序等接口合并参数，降低请求次数。
- 安全
  - 鉴权：请求自动附加 Bearer Token，避免手动拼接。
  - 租户隔离：多租户场景下自动注入租户头，防止越权。
  - 加密：按需开启请求体加密与响应解密，保护敏感数据。
- 响应一致性
  - 统一响应格式：后端返回 code/data/msg，前端统一解析与错误提示。

章节来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 故障排查指南
- 401 未授权
  - 现象：出现“账号未登录”提示且仅提示一次。
  - 处理：检查登录态与刷新策略，必要时重新登录。
- 响应解密失败
  - 现象：响应头标记加密但解密异常。
  - 处理：确认后端加密开关与密钥配置一致，检查网络传输完整性。
- 导出接口
  - 现象：导出 Excel 返回二进制数据。
  - 处理：确保 responseType 为 blob 并正确处理下载。

章节来源
- [apps/web-antd/src/api/request.ts:114-184](file://apps/web-antd/src/api/request.ts#L114-L184)

## 结论
本文档系统梳理了 BPM 模块的 API 能力与调用方式，涵盖流程设计、流程启动、任务审批、流程监控等关键场景。通过统一请求客户端与标准化的数据模型，前端可稳定地对接后端服务，实现从流程建模到运行监控的全流程闭环。

## 附录

### API 使用示例（流程启动与审批）
- 启动流程
  - 步骤：准备表单数据 → 调用新增流程实例 → 成功后进入待办列表。
  - 参考路径：
    - [新增流程实例:137-143](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L137-L143)
    - [待办分页:36-41](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L41)
- 审批任务
  - 步骤：获取待办 → 选择审批/驳回/退回/委派/转派/加签/减签/抄送/撤回 → 提交。
  - 参考路径：
    - [审批任务:58-61](file://apps/web-antd/src/api/bpm/task/index.ts#L58-L61)
    - [驳回任务:63-66](file://apps/web-antd/src/api/bpm/task/index.ts#L63-L66)
    - [退回任务:75-83](file://apps/web-antd/src/api/bpm/task/index.ts#L75-L83)
    - [委派任务:85-88](file://apps/web-antd/src/api/bpm/task/index.ts#L85-L88)
    - [转派任务:89-93](file://apps/web-antd/src/api/bpm/task/index.ts#L89-L93)
    - [加签任务:95-98](file://apps/web-antd/src/api/bpm/task/index.ts#L95-L98)
    - [减签任务:100-103](file://apps/web-antd/src/api/bpm/task/index.ts#L100-L103)
    - [抄送任务:105-108](file://apps/web-antd/src/api/bpm/task/index.ts#L105-L108)
    - [撤回任务:117-122](file://apps/web-antd/src/api/bpm/task/index.ts#L117-L122)

### 权限与租户
- 鉴权头：Authorization: Bearer <token>
- 语言头：Accept-Language: zh-CN 或 en-US
- 租户头：tenant-id、visit-tenant-id（多租户开启时）

章节来源
- [apps/web-antd/src/api/request.ts:74-94](file://apps/web-antd/src/api/request.ts#L74-L94)