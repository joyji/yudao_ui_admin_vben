# 工作流 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/category/index.ts](file://apps/web-antd/src/api/bpm/category/index.ts)
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts)
- [apps/web-antd/src/api/bpm/definition/index.ts](file://apps/web-antd/src/api/bpm/definition/index.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/api/bpm/task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/api/bpm/processExpression/index.ts](file://apps/web-antd/src/api/bpm/processExpression/index.ts)
- [apps/web-antd/src/api/bpm/processListener/index.ts](file://apps/web-antd/src/api/bpm/processListener/index.ts)
- [apps/web-antd/src/api/bpm/userGroup/index.ts](file://apps/web-antd/src/api/bpm/userGroup/index.ts)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts](file://apps/web-antd/src/api/bpm/oa/leave/index.ts)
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
本文件为工作流 API 的权威参考，覆盖流程设计、执行管理与状态控制等关键能力。内容基于前端 API 层实现，聚焦以下主题：
- 流程定义与模型：流程模型创建、部署、状态管理与 BPMN XML 维护
- 流程实例：发起、查询、撤销、审批详情与下一节点决策
- 任务管理：待办/已办/管理分页、审批、退回、委派、转派、加减签、撤回与抄送
- 表单与模板：表单定义、字段与权限、打印数据
- 高级能力：流程表达式、流程监听器、用户组、OA 示例（如请假）
- 并发控制、状态持久化与性能监控建议

## 项目结构
工作流相关 API 主要位于前端应用的 BPM 模块中，按“领域/功能”组织，便于扩展与维护。

```mermaid
graph TB
subgraph "BPM API 模块"
CAT["分类 API<br/>category/index.ts"]
MDL["模型 API<br/>model/index.ts"]
DEF["定义 API<br/>definition/index.ts"]
INST["实例 API<br/>processInstance/index.ts"]
TASK["任务 API<br/>task/index.ts"]
FORM["表单 API<br/>form/index.ts"]
EXPR["表达式 API<br/>processExpression/index.ts"]
LIST["监听器 API<br/>processListener/index.ts"]
UGRP["用户组 API<br/>userGroup/index.ts"]
OA["OA 示例 API<br/>oa/leave/index.ts"]
end
CAT --> MDL
MDL --> DEF
DEF --> INST
INST --> TASK
INST --> FORM
INST --> EXPR
INST --> LIST
INST --> UGRP
OA --> INST
```

图表来源
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/api/bpm/processListener/index.ts:1-51](file://apps/web-antd/src/api/bpm/processListener/index.ts#L1-L51)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:1-61](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L61)
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/api/bpm/processListener/index.ts:1-51](file://apps/web-antd/src/api/bpm/processListener/index.ts#L1-L51)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)

## 核心组件
- 流程分类：分页查询、详情、新增、修改、删除、简单列表、批量排序
- 流程模型：列表、详情、更新、排序、更新 BPMN、状态变更、创建、删除、部署、清理
- 流程定义：按 id/key 查询、分页、列表、简单列表
- 流程实例：我的/管理分页、创建、取消（申请人/管理员）、详情、复制分页、更新、审批详情、下一审批节点、BPMN 视图、打印数据
- 任务：待办/已办/管理分页、审批、驳回、按实例查询任务、可退回节点、退回、委派、转派、加签、减签、抄送、加签子任务、撤回
- 表单：分页、详情、创建、更新、删除、简单列表
- 流程表达式：分页、详情、创建、更新、删除、导出 Excel
- 流程监听器：分页、详情、创建、更新、删除
- 用户组：分页、详情、创建、更新、删除、简单列表
- OA 示例（请假）：创建、更新、详情、分页

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)
- [apps/web-antd/src/api/bpm/task/index.ts:36-122](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L122)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)
- [apps/web-antd/src/api/bpm/processListener/index.ts:18-50](file://apps/web-antd/src/api/bpm/processListener/index.ts#L18-L50)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L40)

## 架构总览
下图展示从前端 API 到后端服务的关键交互路径，以及各模块之间的依赖关系。

```mermaid
graph TB
UI["前端页面/组件"] --> API_CAT["分类 API"]
UI --> API_MDL["模型 API"]
UI --> API_DEF["定义 API"]
UI --> API_INST["实例 API"]
UI --> API_TASK["任务 API"]
UI --> API_FORM["表单 API"]
UI --> API_EXPR["表达式 API"]
UI --> API_LIST["监听器 API"]
UI --> API_UGRP["用户组 API"]
UI --> API_OA["OA 请假 API"]
API_MDL --> API_DEF
API_DEF --> API_INST
API_INST --> API_TASK
API_INST --> API_FORM
API_INST --> API_EXPR
API_INST --> API_LIST
API_INST --> API_UGRP
API_OA --> API_INST
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/api/bpm/processListener/index.ts:1-51](file://apps/web-antd/src/api/bpm/processListener/index.ts#L1-L51)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:1-41](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L1-L41)

## 详细组件分析

### 流程分类 API
- 功能要点
  - 支持分页查询、详情获取、新增、修改、删除
  - 提供简单列表与批量排序接口
- 典型调用序列
  - 分页查询 -> 详情 -> 更新 -> 批量排序

```mermaid
sequenceDiagram
participant C as "调用方"
participant API as "分类 API"
C->>API : "分页查询"
API-->>C : "返回分页结果"
C->>API : "详情/更新/删除"
API-->>C : "返回详情/布尔结果"
C->>API : "批量排序"
API-->>C : "返回布尔结果"
```

图表来源
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:17-60](file://apps/web-antd/src/api/bpm/category/index.ts#L17-L60)

### 流程模型 API
- 功能要点
  - 列表/详情、更新、排序、更新 BPMN、状态变更、创建、删除
  - 部署与清理模型
- 关键流程
  - 设计完成后部署模型，使其可被流程定义引用
  - 变更状态用于启用/禁用模型

```mermaid
sequenceDiagram
participant C as "调用方"
participant M as "模型 API"
C->>M : "创建/更新"
M-->>C : "返回结果"
C->>M : "更新 BPMN"
M-->>C : "返回结果"
C->>M : "部署"
M-->>C : "返回结果"
C->>M : "状态变更/删除/清理"
M-->>C : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)

章节来源
- [apps/web-antd/src/api/bpm/model/index.ts:55-112](file://apps/web-antd/src/api/bpm/model/index.ts#L55-L112)

### 流程定义 API
- 功能要点
  - 支持按 id/key 查询、分页、列表、简单列表
- 使用场景
  - 在流程实例创建时选择流程定义
  - 与模型关联以获取表单与节点信息

```mermaid
sequenceDiagram
participant C as "调用方"
participant D as "定义 API"
C->>D : "按 key/id 查询"
D-->>C : "返回定义详情"
C->>D : "分页/列表/简单列表"
D-->>C : "返回列表结果"
```

图表来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)

章节来源
- [apps/web-antd/src/api/bpm/definition/index.ts:32-64](file://apps/web-antd/src/api/bpm/definition/index.ts#L32-L64)

### 流程实例 API
- 功能要点
  - 我的/管理分页、创建、取消（申请人/管理员）、详情、复制分页、更新
  - 审批详情、下一审批节点、BPMN 视图、打印数据
- 关键流程
  - 发起流程实例 -> 获取审批详情 -> 审批/退回 -> 完成或回退

```mermaid
sequenceDiagram
participant C as "调用方"
participant I as "实例 API"
C->>I : "创建"
I-->>C : "返回实例"
C->>I : "审批详情"
I-->>C : "返回审批详情"
C->>I : "下一节点"
I-->>C : "返回候选节点"
C->>I : "取消/更新"
I-->>C : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:137-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L137-L221)

章节来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:121-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L121-L221)

### 任务 API
- 功能要点
  - 待办/已办/管理分页、审批、驳回、退回、委派、转派、加签、减签、抄送、撤回
  - 查询某实例的任务列表、可退回节点、加签子任务
- 关键流程
  - 处理人登录 -> 查看待办 -> 审批/退回 -> 委派/转派 -> 加签/减签 -> 完成

```mermaid
sequenceDiagram
participant T as "任务 API"
participant U as "处理人"
U->>T : "待办分页"
T-->>U : "返回待办列表"
U->>T : "审批/驳回"
T-->>U : "返回结果"
U->>T : "退回/委派/转派"
T-->>U : "返回结果"
U->>T : "加签/减签/撤回"
T-->>U : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/task/index.ts:36-122](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L122)

章节来源
- [apps/web-antd/src/api/bpm/task/index.ts:36-122](file://apps/web-antd/src/api/bpm/task/index.ts#L36-L122)

### 表单 API
- 功能要点
  - 分页、详情、创建、更新、删除、简单列表
- 使用场景
  - 与流程定义绑定，用于实例表单字段与权限控制

```mermaid
sequenceDiagram
participant F as "表单 API"
participant C as "调用方"
C->>F : "分页/详情"
F-->>C : "返回结果"
C->>F : "创建/更新/删除"
F-->>C : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

### 流程表达式 API
- 功能要点
  - 分页、详情、创建、更新、删除、导出 Excel
- 使用场景
  - 动态计算候选人策略、节点属性等

```mermaid
sequenceDiagram
participant E as "表达式 API"
participant C as "调用方"
C->>E : "分页/详情"
E-->>C : "返回结果"
C->>E : "创建/更新/删除"
E-->>C : "返回结果"
C->>E : "导出 Excel"
E-->>C : "返回下载"
```

图表来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)

章节来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)

### 流程监听器 API
- 功能要点
  - 分页、详情、创建、更新、删除
- 使用场景
  - 在流程生命周期事件触发自定义逻辑

```mermaid
sequenceDiagram
participant L as "监听器 API"
participant C as "调用方"
C->>L : "分页/详情"
L-->>C : "返回结果"
C->>L : "创建/更新/删除"
L-->>C : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/processListener/index.ts:18-50](file://apps/web-antd/src/api/bpm/processListener/index.ts#L18-L50)

章节来源
- [apps/web-antd/src/api/bpm/processListener/index.ts:18-50](file://apps/web-antd/src/api/bpm/processListener/index.ts#L18-L50)

### 用户组 API
- 功能要点
  - 分页、详情、创建、更新、删除、简单列表
- 使用场景
  - 为流程节点指定候选人员集合

```mermaid
sequenceDiagram
participant G as "用户组 API"
participant C as "调用方"
C->>G : "分页/详情"
G-->>C : "返回结果"
C->>G : "创建/更新/删除"
G-->>C : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)

### OA 示例（请假）API
- 功能要点
  - 创建、更新、详情、分页
- 使用场景
  - 将业务实体与流程实例关联，支持业务字段存储与查询

```mermaid
sequenceDiagram
participant O as "请假 API"
participant C as "调用方"
C->>O : "创建/更新"
O-->>C : "返回结果"
C->>O : "详情/分页"
O-->>C : "返回结果"
```

图表来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L40)

章节来源
- [apps/web-antd/src/api/bpm/oa/leave/index.ts:19-40](file://apps/web-antd/src/api/bpm/oa/leave/index.ts#L19-L40)

## 依赖分析
- 模块内聚与耦合
  - 模型依赖定义；定义驱动实例；实例驱动任务；实例与表单、表达式、监听器、用户组存在弱耦合（通过配置/引用）
- 外部依赖
  - 请求客户端封装统一的 HTTP 访问与下载能力
- 潜在循环依赖
  - 当前文件间无直接循环导入，但业务上存在“定义 -> 实例 -> 任务”的线性依赖链

```mermaid
graph LR
MDL["模型"] --> DEF["定义"]
DEF --> INST["实例"]
INST --> TASK["任务"]
INST --> FORM["表单"]
INST --> EXPR["表达式"]
INST --> LIST["监听器"]
INST --> UGRP["用户组"]
```

图表来源
- [apps/web-antd/src/api/bpm/model/index.ts:1-113](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L113)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-65](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L65)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-222](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L222)
- [apps/web-antd/src/api/bpm/task/index.ts:1-123](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L123)
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/api/bpm/processListener/index.ts:1-51](file://apps/web-antd/src/api/bpm/processListener/index.ts#L1-L51)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)

## 性能考虑
- 分页与筛选
  - 优先使用分页接口，避免一次性加载大量数据
- 批量操作
  - 使用批量排序与批量状态变更减少请求次数
- 下载与大对象
  - 导出/打印数据采用下载方式，注意前端内存占用与超时处理
- 并发控制
  - 对同一实例/任务的并发操作应进行互斥控制（如按钮置灰、防重复提交）
- 状态持久化
  - 前端缓存关键列表与详情，结合后端实时刷新策略降低网络压力
- 监控建议
  - 记录关键接口耗时与错误码，结合业务埋点评估用户体验

## 故障排查指南
- 常见问题定位
  - 404/403：确认资源是否存在与权限是否足够
  - 400：检查请求参数格式与必填项
  - 5xx：关注后端日志与队列/定时任务状态
- 任务相关
  - 无法退回：检查“可退回节点”接口返回与流程图配置
  - 委派/转派失败：确认目标用户存在且有相应权限
- 实例相关
  - 审批详情为空：确认实例 ID 正确与当前节点存在审批任务
  - 打印数据缺失：检查打印模板开关与实例状态
- 表单与模板
  - 表单字段不显示：核对表单配置与字段权限
- 表达式与监听器
  - 表达式不生效：检查表达式语法与状态
  - 监听器未触发：核对事件类型与值配置

章节来源
- [apps/web-antd/src/api/bpm/task/index.ts:75-122](file://apps/web-antd/src/api/bpm/task/index.ts#L75-L122)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:193-221](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L193-L221)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)
- [apps/web-antd/src/api/bpm/processListener/index.ts:18-50](file://apps/web-antd/src/api/bpm/processListener/index.ts#L18-L50)

## 结论
本文档梳理了工作流 API 的核心接口与典型流程，明确了从模型到定义、从实例到任务的完整链路，并提供了并发控制、状态持久化与性能监控的实践建议。建议在实际开发中遵循“先模型后定义、先实例后任务”的设计原则，结合表单、表达式、监听器与用户组实现灵活的业务编排。

## 附录
- 快速索引
  - 分类：分页、详情、新增、修改、删除、简单列表、批量排序
  - 模型：列表、详情、更新、排序、更新 BPMN、状态变更、创建、删除、部署、清理
  - 定义：按 id/key 查询、分页、列表、简单列表
  - 实例：我的/管理分页、创建、取消、详情、复制分页、更新、审批详情、下一节点、BPMN 视图、打印数据
  - 任务：待办/已办/管理分页、审批、驳回、退回、委派、转派、加签、减签、抄送、撤回、按实例/父任务查询
  - 表单：分页、详情、创建、更新、删除、简单列表
  - 表达式：分页、详情、创建、更新、删除、导出 Excel
  - 监听器：分页、详情、创建、更新、删除
  - 用户组：分页、详情、创建、更新、删除、简单列表
  - OA 请假：创建、更新、详情、分页