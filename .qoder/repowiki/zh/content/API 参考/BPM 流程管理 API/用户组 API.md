# 用户组 API

<cite>
**本文档引用的文件**
- [apps/web-antd/src/api/bpm/userGroup/index.ts](file://apps/web-antd/src/api/bpm/userGroup/index.ts)
- [apps/web-ele/src/api/bpm/userGroup/index.ts](file://apps/web-ele/src/api/bpm/userGroup/index.ts)
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-ele/src/api/member/group/index.ts](file://apps/web-ele/src/api/member/group/index.ts)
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
本文件面向 BPM 流程中的“用户组”能力，系统化梳理用户组管理 API 的接口定义、数据模型、调用流程与在流程节点中的应用方式。重点覆盖以下方面：
- 用户组的创建、查询、更新、删除与列表获取
- 用户组与流程节点候选人的关联策略（含“用户组”策略）
- 用户组与组织架构（部门、岗位、角色、用户）的集成思路
- 用户组权限配置、继承关系与动态成员的扩展建议
- 常见问题定位与优化建议

## 项目结构
用户组相关能力主要分布在前端 API 层与流程设计器视图层：
- API 层：提供用户组 CRUD 与分页查询接口
- 视图层：流程设计器中对用户组的注入、展示与参数序列化/反序列化

```mermaid
graph TB
subgraph "前端应用"
A["BPM 用户组 API<br/>apps/web-*/src/api/bpm/userGroup/index.ts"]
B["成员分组 API<br/>apps/web-*/src/api/member/group/index.ts"]
C["流程设计器助手<br/>apps/web-*/src/views/bpm/components/simple-process-design/helpers.ts"]
end
subgraph "后端服务"
S["BPM 用户组服务接口"]
end
A --> S
B --> S
C --> A
C --> B
```

图表来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:1-752](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L1-L752)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:1-794](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L1-L794)

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:1-54](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L1-L54)
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:1-752](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L1-L752)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:1-794](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L1-L794)

## 核心组件
- 用户组 API 模块：提供分页查询、详情获取、创建、更新、删除、简单列表等接口
- 成员分组 API 模块：提供成员分组的 CRUD 与分页查询（与 BPM 用户组不同域）
- 流程设计器助手：负责在流程节点配置中注入用户组选项、序列化/反序列化候选人参数（含用户组）

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:223-553](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L223-L553)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:265-595](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L265-L595)

## 架构总览
用户组 API 在前端以模块形式暴露，供流程设计器与业务页面调用；流程设计器通过注入用户组列表，支持在节点配置中选择“用户组”作为候选人策略，并将所选用户组 ID 序列化为候选参数。

```mermaid
sequenceDiagram
participant UI as "流程设计器界面"
participant Helper as "helpers.ts"
participant API as "BpmUserGroupApi"
participant Svc as "后端服务"
UI->>Helper : 打开节点配置抽屉
Helper->>API : 获取用户组简单列表
API->>Svc : GET /bpm/user-group/simple-list
Svc-->>API : 返回用户组列表
API-->>Helper : 用户组选项
Helper-->>UI : 渲染用户组下拉/标签
UI->>Helper : 选择“用户组”候选策略并勾选若干用户组
Helper->>Helper : 序列化候选参数逗号分隔的用户组ID
Helper-->>UI : 展示候选策略文本如“指定用户组 : A,B,C”
```

图表来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:223-553](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L223-L553)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:265-595](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L265-L595)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:49-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L49-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:49-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L49-L53)

## 详细组件分析

### 数据模型与接口定义
- 用户组数据模型包含标识、名称、描述、成员 ID 列表、状态、备注、创建时间等字段
- 接口清单
  - 分页查询：GET /bpm/user-group/page
  - 详情获取：GET /bpm/user-group/get?id={id}
  - 创建：POST /bpm/user-group/create
  - 更新：PUT /bpm/user-group/update
  - 删除：DELETE /bpm/user-group/delete?id={id}
  - 简单列表：GET /bpm/user-group/simple-list

```mermaid
classDiagram
class BpmUserGroupApi_UserGroup {
+number id
+string name
+string description
+number[] userIds
+number status
+string remark
+string createTime
}
class BpmUserGroupApi {
+getUserGroupPage(params) PageResult<UserGroup>
+getUserGroup(id) UserGroup
+createUserGroup(data) number
+updateUserGroup(data) boolean
+deleteUserGroup(id) boolean
+getUserGroupSimpleList() UserGroup[]
}
BpmUserGroupApi --> BpmUserGroupApi_UserGroup : "使用"
```

图表来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:5-16](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L5-L16)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:5-16](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L5-L16)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:5-16](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L5-L16)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:5-16](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L5-L16)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)

### 流程节点与用户组的关联
- 注入用户组列表：在流程节点配置中，通过注入用户组列表实现下拉选择
- 候选策略：支持“用户组”策略，候选参数为逗号分隔的用户组 ID
- 参数序列化/反序列化：根据候选策略将用户组 ID 列表序列化为字符串或从字符串解析回 ID 列表
- 文本展示：根据所选策略与选项，生成可读的候选策略文本（如“指定用户组: A,B,C”）

```mermaid
flowchart TD
Start(["进入节点配置"]) --> Inject["注入用户组选项"]
Inject --> Choose{"选择候选策略"}
Choose --> |用户组| Serialize["序列化用户组ID为逗号分隔字符串"]
Choose --> |其他策略| Other["序列化其他策略参数"]
Serialize --> Show["生成候选策略文本"]
Other --> Show
Show --> End(["完成"])
```

图表来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:223-553](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L223-L553)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:265-595](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L265-L595)

章节来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:223-553](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L223-L553)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:265-595](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L265-L595)

### 成员分组 API（与 BPM 用户组的区别）
- 成员分组 API 提供成员分组的 CRUD 与分页查询，适用于成员管理场景，与 BPM 用户组属于不同领域
- 若业务需要将成员分组与流程节点候选人关联，可在流程设计器中按相同模式注入并序列化

章节来源
- [apps/web-antd/src/api/member/group/index.ts:15-50](file://apps/web-antd/src/api/member/group/index.ts#L15-L50)
- [apps/web-ele/src/api/member/group/index.ts:15-50](file://apps/web-ele/src/api/member/group/index.ts#L15-L50)

## 依赖分析
- helpers.ts 依赖用户组 API 模块以获取用户组列表，并在节点配置中使用
- 用户组 API 模块依赖统一请求客户端封装，对外暴露标准 HTTP 接口
- 成员分组 API 与用户组 API 独立存在，分别服务于不同业务域

```mermaid
graph LR
Helpers["helpers.ts"] --> UserGroupAPI["BpmUserGroupApi"]
Helpers --> MemberGroupAPI["MemberGroupApi"]
UserGroupAPI --> Request["requestClient 封装"]
MemberGroupAPI --> Request
```

图表来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:223-553](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L223-L553)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:265-595](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L265-L595)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-antd/src/api/member/group/index.ts:15-50](file://apps/web-antd/src/api/member/group/index.ts#L15-L50)
- [apps/web-ele/src/api/member/group/index.ts:15-50](file://apps/web-ele/src/api/member/group/index.ts#L15-L50)

章节来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:223-553](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L223-L553)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:265-595](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L265-L595)
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-antd/src/api/member/group/index.ts:15-50](file://apps/web-antd/src/api/member/group/index.ts#L15-L50)
- [apps/web-ele/src/api/member/group/index.ts:15-50](file://apps/web-ele/src/api/member/group/index.ts#L15-L50)

## 性能考虑
- 列表加载：优先使用“简单列表”接口减少传输体积，仅在详情页再请求完整对象
- 参数序列化：候选参数为逗号分隔的 ID 列表，避免复杂嵌套结构带来的序列化成本
- 缓存策略：在前端可对用户组列表进行短期缓存，降低重复请求次数
- 分页查询：在大量用户组场景下，使用分页接口避免一次性加载过多数据

## 故障排查指南
- 接口 404/500：确认后端服务已部署并开放对应路径
- 用户组列表为空：检查“简单列表”接口是否正确返回；核对注入逻辑与响应数据结构
- 候选参数异常：检查序列化/反序列化逻辑，确保用户组 ID 列表与字符串格式一致
- 文本展示不正确：核对候选策略与选项映射，确保名称拼接逻辑正确

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts:439-501](file://apps/web-antd/src/views/bpm/components/simple-process-design/helpers.ts#L439-L501)
- [apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts:439-501](file://apps/web-ele/src/views/bpm/components/simple-process-design/helpers.ts#L439-L501)

## 结论
- 用户组 API 提供了完整的 CRUD 与分页能力，满足流程节点候选人的“用户组”策略需求
- 流程设计器通过注入用户组列表与参数序列化/反序列化，实现了直观的用户组选择与展示
- 成员分组 API 与用户组 API 独立存在，分别服务于不同业务域；若需跨域联动，可在前端按相同模式扩展
- 建议在生产环境中结合缓存与分页策略，提升交互性能与稳定性

## 附录

### 接口一览（HTTP 方法与路径）
- GET /bpm/user-group/page
- GET /bpm/user-group/get?id={id}
- POST /bpm/user-group/create
- PUT /bpm/user-group/update
- DELETE /bpm/user-group/delete?id={id}
- GET /bpm/user-group/simple-list

章节来源
- [apps/web-antd/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-antd/src/api/bpm/userGroup/index.ts#L18-L53)
- [apps/web-ele/src/api/bpm/userGroup/index.ts:18-53](file://apps/web-ele/src/api/bpm/userGroup/index.ts#L18-L53)