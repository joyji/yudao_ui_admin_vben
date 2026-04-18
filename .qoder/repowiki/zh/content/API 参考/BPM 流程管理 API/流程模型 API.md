# 流程模型 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts)
- [apps/web-antd/src/api/bpm/definition/index.ts](file://apps/web-antd/src/api/bpm/definition/index.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/api/bpm/task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/api/bpm/category/index.ts](file://apps/web-antd/src/api/bpm/category/index.ts)
- [apps/web-antd/src/views/bpm/model/data.ts](file://apps/web-antd/src/views/bpm/model/data.ts)
- [apps/web-antd/src/router/routes/modules/bpm.ts](file://apps/web-antd/src/router/routes/modules/bpm.ts)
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
本文件系统化梳理“流程模型管理 API”的接口规范与使用指南，覆盖流程模型的创建、编辑、删除、查询、部署、清理等全生命周期管理；明确模型与流程定义之间的关联关系、模型数据结构、状态与版本管理策略；并提供模型导入导出、复制、预览等高级能力的使用建议与最佳实践。

## 项目结构
围绕 BPM（业务流程管理）相关模块，前端在多套 UI 框架适配下提供统一的 API 封装，核心文件分布如下：
- 流程模型 API：封装模型的 CRUD、排序、状态变更、BPMN 更新、部署、清理等接口
- 流程定义 API：封装流程定义的查询、分页、列表、简单列表等接口
- 流程实例 API：封装流程实例的查询、创建、取消、审批详情、打印数据等接口
- 流程任务 API：封装任务的待办分页等接口
- 表单 API：封装流程表单的分页、详情、创建、更新、删除、简单列表等接口
- 分类 API：封装流程分类的分页、详情、创建、更新、删除、排序等接口
- 视图与路由：提供模型列表列配置与路由跳转配置，支撑模型管理页面

```mermaid
graph TB
subgraph "前端 API 层"
M["模型 API<br/>/bpm/model/*"]
D["定义 API<br/>/bpm/process-definition/*"]
I["实例 API<br/>/bpm/process-instance/*"]
T["任务 API<br/>/bpm/task/*"]
F["表单 API<br/>/bpm/form/*"]
C["分类 API<br/>/bpm/category/*"]
end
subgraph "视图与路由"
V["模型列表列配置<br/>views/bpm/model/data.ts"]
R["BPM 路由配置<br/>router/routes/modules/bpm.ts"]
end
M --> D
M --> F
M --> C
I --> M
T --> I
V --> M
R --> M
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-41](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:1-48](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:1-60](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L60)
- [apps/web-antd/src/views/bpm/model/data.ts:1-50](file://apps/web-antd/src/views/bpm/model/data.ts#L1-L50)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-41](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:1-48](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:1-60](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L60)
- [apps/web-antd/src/views/bpm/model/data.ts:1-50](file://apps/web-antd/src/views/bpm/model/data.ts#L1-L50)
- [apps/web-antd/src/router/routes/modules/bpm.ts:1-100](file://apps/web-antd/src/router/routes/modules/bpm.ts#L1-L100)

## 核心组件
- 流程模型 API：提供模型的列表、详情、创建、更新、批量排序、BPMN 更新、状态更新、删除、部署、清理等接口
- 流程定义 API：提供流程定义的查询、分页、列表、简单列表等接口
- 流程实例 API：提供流程实例的查询、创建、取消、审批详情、打印数据等接口
- 流程任务 API：提供任务的待办分页等接口
- 表单 API：提供流程表单的分页、详情、创建、更新、删除、简单列表等接口
- 分类 API：提供流程分类的分页、详情、创建、更新、删除、排序等接口
- 视图与路由：提供模型列表列配置与路由跳转配置

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/api/bpm/task/index.ts:36-41](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)
- [apps/web-antd/src/views/bpm/model/data.ts:6-49](file://apps/web-antd/src/views/bpm/model/data.ts#L6-L49)
- [apps/web-antd/src/router/routes/modules/bpm.ts:47-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L47-L82)

## 架构总览
流程模型管理涉及“模型—定义—实例—任务—表单—分类”多层协作，模型通过流程定义与流程实例产生闭环，任务驱动实例流转，表单承载业务数据，分类与字典支撑展示与筛选。

```mermaid
graph TB
U["调用方/页面"] --> API["前端 API 封装"]
API --> S["后端服务接口"]
subgraph "模型域"
M_API["模型 API<br/>/bpm/model/*"]
D_API["定义 API<br/>/bpm/process-definition/*"]
F_API["表单 API<br/>/bpm/form/*"]
C_API["分类 API<br/>/bpm/category/*"]
end
subgraph "运行域"
I_API["实例 API<br/>/bpm/process-instance/*"]
T_API["任务 API<br/>/bpm/task/*"]
end
M_API --> D_API
M_API --> F_API
M_API --> C_API
I_API --> M_API
T_API --> I_API
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-41](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:1-48](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:1-60](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L60)

## 详细组件分析

### 流程模型 API
- 接口清单
  - 列表查询：GET /bpm/model/list（支持按名称过滤）
  - 详情查询：GET /bpm/model/get
  - 创建：POST /bpm/model/create
  - 更新：PUT /bpm/model/update
  - 批量排序：PUT /bpm/model/update-sort-batch
  - 更新 BPMN：PUT /bpm/model/update-bpmn
  - 更新状态：PUT /bpm/model/update-state
  - 删除：DELETE /bpm/model/delete
  - 部署：POST /bpm/model/deploy
  - 清理：DELETE /bpm/model/clean

- 数据结构
  - 模型 Model
    - 关键字段：id、key、name、icon、description、category、formName、formType、formId、formCustomCreatePath、formCustomViewPath、status、remark、createTime、bpmnXml、startUsers
    - 关联对象：processDefinition（流程定义）、startUsers（发起用户）
  - 流程定义 ProcessDefinition
    - 关键字段：id、key、version、deploymentTime、suspensionState、formType、formCustomCreatePath、formCustomViewPath、formFields
  - 用户信息 UserInfo
    - 关键字段：id、nickname、avatar、deptId、deptName

- 版本与状态
  - 版本：由流程定义中的 version 字段体现
  - 状态：由模型或流程定义中的 suspensionState、status 字段控制

- 高级能力
  - 导入/导出：可通过 BPMN XML 的更新与查询实现模型的导入导出
  - 复制：通过复制 ID 参数在表单设计器中实现模型复制
  - 预览：通过流程实例的 BPMN 模型视图接口进行预览

```mermaid
classDiagram
class 模型 {
+id : number
+key : string
+name : string
+icon : string
+description : string
+category : string
+formName : string
+formType : number
+formId : number
+formCustomCreatePath : string
+formCustomViewPath : string
+status : number
+remark : string
+createTime : string
+bpmnXml : string
+processDefinition : 流程定义
+startUsers : 用户信息[]
}
class 流程定义 {
+id : string
+key : string
+version : number
+deploymentTime : number
+suspensionState : number
+formType : number
+formCustomCreatePath : string
+formCustomViewPath : string
+formFields : string[]
}
class 用户信息 {
+id : number
+nickname : string
+avatar : string
+deptId : number
+deptName : string
}
模型 --> 流程定义 : "关联"
模型 --> 用户信息 : "发起用户"
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:3-46](file://apps/web-antd/src/api/bpm/model/index.ts#L3-L46)

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)

### 流程定义 API
- 接口清单
  - 单条查询：GET /bpm/process-definition/get
  - 分页查询：GET /bpm/process-definition/page
  - 列表查询：GET /bpm/process-definition/list
  - 简单列表：GET /bpm/process-definition/simple-list

- 数据结构
  - 流程定义 ProcessDefinition
    - 关键字段：id、key、version、name、category、description、deploymentTime、suspensionState、modelType、modelId、formType、formId、formName、formCustomCreatePath、bpmnXml、simpleModel、formFields、icon、startUsers

```mermaid
sequenceDiagram
participant C as "调用方"
participant API as "定义 API"
participant S as "后端服务"
C->>API : GET /bpm/process-definition/page(params)
API->>S : 请求分页查询
S-->>API : 返回 PageResult<ProcessDefinition>
API-->>C : 返回数据
```

图表来源
- [apps/web-antd/src/api/bpm/definition/index.ts:42-47](file://apps/web-antd/src/api/bpm/definition/index.ts#L42-L47)

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)

### 流程实例 API
- 接口清单
  - 我的实例分页：GET /bpm/process-instance/my-page
  - 管理员分页：GET /bpm/process-instance/manager-page
  - 实例详情：GET /bpm/process-instance/get
  - 实例创建：POST /bpm/process-instance/create
  - 主动取消：DELETE /bpm/process-instance/cancel-by-start-user
  - 管理员取消：DELETE /bpm/process-instance/cancel-by-admin
  - 审批详情：GET /bpm/process-instance/get-approval-detail
  - 下一审批节点：GET /bpm/process-instance/get-next-approval-nodes
  - BPMN 模型视图：GET /bpm/process-instance/get-bpmn-model-view
  - 打印数据：GET /bpm/process-instance/get-print-data

- 数据结构
  - 流程实例 ProcessInstance
    - 关键字段：businessKey、category、categoryName、createTime、endTime、fields、formVariables、id、name、processDefinitionId、remark、result、startTime、startUser、status、summary、tasks
  - 审批详情 ApprovalDetailRespVO
    - 关键字段：activityNodes、formFieldsPermission、processDefinition、processInstance、status、todoTask

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "前端页面"
participant I as "实例 API"
participant D as "定义 API"
participant S as "后端服务"
U->>V : 发起流程实例
V->>I : POST /bpm/process-instance/create
I->>S : 提交表单与参数
S-->>I : 返回实例信息
I-->>V : 返回实例
V->>D : 查询流程定义
D->>S : 查询定义
S-->>D : 返回定义
D-->>V : 返回定义
V-->>U : 展示流程实例与定义
```

图表来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:137-143](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L137-L143)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-40](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L40)

章节来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)

### 流程任务 API
- 接口清单
  - 待办任务分页：GET /bpm/task/todo-page

- 数据结构
  - 任务 Task
    - 关键字段：id、name、status、createTime、endTime、durationInMillis、reason、ownerUser、assigneeUser、taskDefinitionKey、processInstanceId、processInstance、parentTaskId、children、formId、formName、formConf、formFields、formVariables、buttonsSetting、signEnable、reasonRequire、nodeType

```mermaid
flowchart TD
Start(["进入待办任务"]) --> Fetch["调用 GET /bpm/task/todo-page"]
Fetch --> Resp{"返回成功?"}
Resp --> |是| Render["渲染任务列表"]
Resp --> |否| Error["错误处理"]
Render --> End(["完成"])
Error --> End
```

图表来源
- [apps/web-antd/src/api/bpm/task/index.ts:36-41](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L41)

章节来源
- [apps/web-antd/src/api/bpm/task/index.ts:1-41](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L41)

### 表单 API
- 接口清单
  - 分页查询：GET /bpm/form/page
  - 详情查询：GET /bpm/form/get
  - 创建：POST /bpm/form/create
  - 更新：PUT /bpm/form/update
  - 删除：DELETE /bpm/form/delete
  - 简单列表：GET /bpm/form/simple-list

- 数据结构
  - 表单 Form
    - 关键字段：id、name、conf、fields、status、remark、createTime

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

### 分类 API
- 接口清单
  - 分页查询：GET /bpm/category/page
  - 详情查询：GET /bpm/category/get
  - 创建：POST /bpm/category/create
  - 更新：PUT /bpm/category/update
  - 删除：DELETE /bpm/category/delete
  - 简单列表：GET /bpm/category/simple-list
  - 批量排序：PUT /bpm/category/update-sort-batch

- 数据结构
  - 分类 Category
    - 关键字段：id、name、code、status、description、sort

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)

### 视图与路由
- 模型列表列配置：提供名称、可见范围、流程类型、表单信息、最后发布、操作等列定义
- BPM 路由配置：包含模型创建、模型编辑、流程定义、流程实例报告等路由与元信息

章节来源
- [apps/web-antd/src/views/bpm/model/data.ts:6-49](file://apps/web-antd/src/views/bpm/model/data.ts#L6-L49)
- [apps/web-antd/src/router/routes/modules/bpm.ts:47-82](file://apps/web-antd/src/router/routes/modules/bpm.ts#L47-L82)

## 依赖分析
- 组件耦合
  - 模型 API 依赖流程定义 API（查询定义）、表单 API（绑定表单）、分类 API（分类筛选）
  - 实例 API 依赖模型 API（获取定义与模型信息）
  - 任务 API 依赖实例 API（任务归属实例）
- 外部依赖
  - 统一请求客户端封装（requestClient），用于 HTTP 请求
  - 字典类型常量（如 BPM_MODEL_TYPE）用于类型渲染

```mermaid
graph LR
M["模型 API"] --> D["定义 API"]
M --> F["表单 API"]
M --> C["分类 API"]
I["实例 API"] --> M
T["任务 API"] --> I
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-41](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:1-48](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:1-60](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L60)

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-41](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:1-48](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:1-60](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L60)

## 性能考虑
- 列表分页：优先使用分页接口，避免一次性加载大量数据
- 批量操作：使用批量排序接口减少多次往返
- 缓存策略：对只读数据（如简单列表、字典）可做本地缓存
- 请求合并：在页面初始化时尽量合并多个小请求
- 图片与资源：图标与静态资源应按需加载，避免阻塞首屏

## 故障排查指南
- 常见问题
  - 404/路径错误：确认接口路径与实际后端一致
  - 400/参数错误：检查必填参数（如 id、ids、状态值）是否正确传递
  - 403/权限不足：确认登录态与角色权限
  - 500/服务异常：查看后端日志与网络面板
- 排查步骤
  - 使用浏览器开发者工具 Network 面板观察请求与响应
  - 校验请求头与请求体格式
  - 对比接口文档与实际返回结构
- 相关接口定位
  - 模型 CRUD、部署、清理：参见模型 API
  - 实例查询与取消：参见实例 API
  - 任务待办：参见任务 API

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/api/bpm/task/index.ts:36-41](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L41)

## 结论
流程模型管理 API 提供了从模型到定义、实例、任务、表单、分类的完整链路支持。通过统一的数据结构与清晰的接口规范，能够高效支撑流程设计、发布、运行与治理。建议在实际开发中遵循分页与批量操作原则，结合路由与视图配置，构建稳定可靠的流程管理界面。

## 附录

### 接口一览与规范要点
- 模型管理
  - 列表：GET /bpm/model/list（name 可选）
  - 详情：GET /bpm/model/get（id 必填）
  - 创建：POST /bpm/model/create
  - 更新：PUT /bpm/model/update
  - 批量排序：PUT /bpm/model/update-sort-batch（ids 逗号分隔）
  - 更新 BPMN：PUT /bpm/model/update-bpmn
  - 更新状态：PUT /bpm/model/update-state（id、state）
  - 删除：DELETE /bpm/model/delete（id）
  - 部署：POST /bpm/model/deploy（id）
  - 清理：DELETE /bpm/model/clean（id）

- 定义管理
  - 查询：GET /bpm/process-definition/get（id 或 key 二选一）
  - 分页：GET /bpm/process-definition/page
  - 列表：GET /bpm/process-definition/list
  - 简单列表：GET /bpm/process-definition/simple-list

- 实例管理
  - 我的分页：GET /bpm/process-instance/my-page
  - 管理员分页：GET /bpm/process-instance/manager-page
  - 详情：GET /bpm/process-instance/get（id）
  - 创建：POST /bpm/process-instance/create
  - 主动取消：DELETE /bpm/process-instance/cancel-by-start-user（id、reason）
  - 管理员取消：DELETE /bpm/process-instance/cancel-by-admin（id、reason）
  - 审批详情：GET /bpm/process-instance/get-approval-detail
  - 下一节点：GET /bpm/process-instance/get-next-approval-nodes
  - BPMN 视图：GET /bpm/process-instance/get-bpmn-model-view（id）
  - 打印数据：GET /bpm/process-instance/get-print-data（processInstanceId）

- 任务管理
  - 待办分页：GET /bpm/task/todo-page

- 表单管理
  - 分页：GET /bpm/form/page
  - 详情：GET /bpm/form/get（id）
  - 创建：POST /bpm/form/create
  - 更新：PUT /bpm/form/update
  - 删除：DELETE /bpm/form/delete（id）
  - 简单列表：GET /bpm/form/simple-list

- 分类管理
  - 分页：GET /bpm/category/page
  - 详情：GET /bpm/category/get（id）
  - 创建：POST /bpm/category/create
  - 更新：PUT /bpm/category/update
  - 删除：DELETE /bpm/category/delete（id）
  - 简单列表：GET /bpm/category/simple-list
  - 批量排序：PUT /bpm/category/update-sort-batch（ids 逗号分隔）

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/api/bpm/task/index.ts:36-41](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L41)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)