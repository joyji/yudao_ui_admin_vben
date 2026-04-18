# Member 会员 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-ele/src/api/member/user/index.ts](file://apps/web-ele/src/api/member/user/index.ts)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)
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
本文件为 Member（会员）模块的 API 文档，覆盖会员管理、积分系统、等级体系、标签/分组管理、地址管理、经验值记录、配置管理以及会员统计等能力。文档面向前端开发者与后端对接人员，提供接口定义、请求参数、返回结构与调用流程说明，并给出与商城、营销等模块的集成建议。

## 项目结构
Member 模块在多套前端应用中均有实现，主要位于各应用的 api/member 子目录下，按功能域拆分接口文件，便于维护与扩展。以下为关键目录与文件概览：

- 用户域：用户列表、详情、更新、等级与积分调整
- 地址域：地址列表查询
- 配置域：会员配置获取与保存
- 经验值记录域：经验值记录分页、详情
- 分组/标签域：分组的增删改查与简单列表
- 等级域：等级列表、详情、简单列表、增删改
- 积分记录域：积分记录分页、详情
- 统计域：会员相关统计接口（汇总、分析、地区、性别、终端、对比、注册趋势）

```mermaid
graph TB
subgraph "前端应用"
A["apps/web-antd/src/api/member/*"]
B["apps/web-ele/src/api/member/*"]
end
subgraph "会员模块接口"
U["用户接口<br/>user/index.ts"]
AD["地址接口<br/>address/index.ts"]
C["配置接口<br/>config/index.ts"]
ER["经验值记录接口<br/>experience-record/index.ts"]
G["分组接口<br/>group/index.ts"]
L["等级接口<br/>level/index.ts"]
PR["积分记录接口<br/>point/record/index.ts"]
end
subgraph "统计接口"
S["会员统计接口<br/>mall/statistics/member.ts"]
end
A --> U
A --> AD
A --> C
A --> ER
A --> G
A --> L
A --> PR
A --> S
B --> U
B --> AD
B --> C
B --> ER
B --> G
B --> L
B --> PR
B --> S
```

图表来源
- [apps/web-antd/src/api/member/user/index.ts:1-71](file://apps/web-antd/src/api/member/user/index.ts#L1-L71)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)

章节来源
- [apps/web-antd/src/api/member/user/index.ts:1-71](file://apps/web-antd/src/api/member/user/index.ts#L1-L71)
- [apps/web-ele/src/api/member/user/index.ts:1-71](file://apps/web-ele/src/api/member/user/index.ts#L1-L71)

## 核心组件
- 用户接口：提供会员用户列表分页、详情查询、更新、等级调整、积分调整等能力。
- 地址接口：提供会员收货地址列表查询。
- 配置接口：提供会员系统配置的获取与保存。
- 经验值记录接口：提供经验值变更记录的分页查询与详情。
- 分组/标签接口：提供会员分组的增删改查与简单列表。
- 等级接口：提供会员等级的列表、详情、简单列表、增删改。
- 积分记录接口：提供积分变动记录的分页查询与详情。
- 统计接口：提供会员维度的汇总、分析、地区分布、性别分布、终端分布、同比/环比对比、注册趋势等统计。

章节来源
- [apps/web-antd/src/api/member/user/index.ts:1-71](file://apps/web-antd/src/api/member/user/index.ts#L1-L71)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)

## 架构总览
Member 模块通过统一的请求客户端封装 HTTP 调用，所有接口以命名空间与函数形式暴露，便于类型约束与 IDE 提示。接口路径遵循 REST 风格，参数与响应结构在对应文件中定义。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "Member 接口层"
participant SVC as "后端服务"
FE->>API : 调用用户分页接口
API->>SVC : GET /member/user/page
SVC-->>API : 返回分页数据
API-->>FE : 解析并返回结果
FE->>API : 调用更新用户等级
API->>SVC : PUT /member/user/update-level
SVC-->>API : 返回成功/失败
API-->>FE : 返回操作结果
```

图表来源
- [apps/web-antd/src/api/member/user/index.ts:42-70](file://apps/web-antd/src/api/member/user/index.ts#L42-L70)

## 详细组件分析

### 用户接口（MemberUserApi）
- 功能概述
  - 列表分页：支持分页参数，返回用户列表与分页信息。
  - 详情查询：根据用户 ID 获取用户详情。
  - 更新用户：修改用户基础信息。
  - 更新等级：对指定用户进行等级调整。
  - 更新积分：对指定用户进行积分调整。

- 数据模型
  - 用户信息字段包含头像、生日、创建时间、登录时间与 IP、备注、手机号、姓名、昵称、注册 IP、性别、状态、地区 ID/名称、等级名称、当前积分、累计积分、经验值等。
  - 等级更新请求包含用户 ID 与目标等级 ID。
  - 积分更新请求包含用户 ID 与积分数值（可正可负）。

- 关键接口
  - 列表分页：GET /member/user/page
  - 详情查询：GET /member/user/get?id={id}
  - 更新用户：PUT /member/user/update
  - 更新等级：PUT /member/user/update-level
  - 更新积分：PUT /member/user/update-point

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberUserApi"
participant SVC as "后端服务"
FE->>API : getUserPage(params)
API->>SVC : GET /member/user/page
SVC-->>API : PageResult<User>
API-->>FE : 返回用户分页数据
FE->>API : updateUserLevel({id, levelId})
API->>SVC : PUT /member/user/update-level
SVC-->>API : 成功/失败
API-->>FE : 返回结果
```

图表来源
- [apps/web-antd/src/api/member/user/index.ts:42-70](file://apps/web-antd/src/api/member/user/index.ts#L42-L70)

章节来源
- [apps/web-antd/src/api/member/user/index.ts:1-71](file://apps/web-antd/src/api/member/user/index.ts#L1-L71)
- [apps/web-ele/src/api/member/user/index.ts:1-71](file://apps/web-ele/src/api/member/user/index.ts#L1-L71)

### 地址接口（MemberAddressApi）
- 功能概述
  - 地址列表查询：返回当前会员的收货地址集合。

- 关键接口
  - 地址列表：GET /member/address/list

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberAddressApi"
participant SVC as "后端服务"
FE->>API : getAddressList()
API->>SVC : GET /member/address/list
SVC-->>API : Address[]
API-->>FE : 返回地址列表
```

图表来源
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)

章节来源
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)

### 配置接口（MemberConfigApi）
- 功能概述
  - 获取配置：读取会员系统配置。
  - 保存配置：提交配置更新。

- 关键接口
  - 获取配置：GET /member/config/get
  - 保存配置：PUT /member/config/save

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberConfigApi"
participant SVC as "后端服务"
FE->>API : getConfig()
API->>SVC : GET /member/config/get
SVC-->>API : Config
API-->>FE : 返回配置
FE->>API : saveConfig(data)
API->>SVC : PUT /member/config/save
SVC-->>API : 成功/失败
API-->>FE : 返回保存结果
```

图表来源
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)

章节来源
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)

### 经验值记录接口（MemberExperienceRecordApi）
- 功能概述
  - 分页查询：按条件分页查询经验值记录。
  - 详情查询：根据 ID 查询记录详情。

- 关键接口
  - 记录分页：GET /member/experience-record/page
  - 记录详情：GET /member/experience-record/get?id={id}

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberExperienceRecordApi"
participant SVC as "后端服务"
FE->>API : getExperienceRecordPage(params)
API->>SVC : GET /member/experience-record/page
SVC-->>API : PageResult<Record>
API-->>FE : 返回记录分页
FE->>API : getExperienceRecordDetail(id)
API->>SVC : GET /member/experience-record/get?id=id
SVC-->>API : Record
API-->>FE : 返回记录详情
```

图表来源
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)

章节来源
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)

### 分组接口（MemberGroupApi）
- 功能概述
  - 分页查询：分页列出会员分组。
  - 详情查询：根据 ID 查询分组详情。
  - 创建分组：新增分组。
  - 简单列表：获取全部分组的简单列表。
  - 更新分组：修改分组信息。
  - 删除分组：删除指定分组。

- 关键接口
  - 分页：GET /member/group/page
  - 详情：GET /member/group/get?id={id}
  - 创建：POST /member/group/create
  - 简单列表：GET /member/group/list-all-simple
  - 更新：PUT /member/group/update
  - 删除：DELETE /member/group/delete?id={id}

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberGroupApi"
participant SVC as "后端服务"
FE->>API : createGroup(data)
API->>SVC : POST /member/group/create
SVC-->>API : Group
API-->>FE : 返回新建分组
FE->>API : updateGroup(data)
API->>SVC : PUT /member/group/update
SVC-->>API : Group
API-->>FE : 返回更新分组
FE->>API : deleteGroup(id)
API->>SVC : DELETE /member/group/delete?id=id
SVC-->>API : 成功/失败
API-->>FE : 返回删除结果
```

图表来源
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)

章节来源
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)

### 等级接口（MemberLevelApi）
- 功能概述
  - 等级列表：获取等级列表。
  - 等级详情：根据 ID 查询等级详情。
  - 简单列表：获取全部等级的简单列表。
  - 创建等级：新增等级。
  - 更新等级：修改等级信息。
  - 删除等级：删除指定等级。

- 关键接口
  - 列表：GET /member/level/list
  - 详情：GET /member/level/get?id={id}
  - 简单列表：GET /member/level/list-all-simple
  - 创建：POST /member/level/create
  - 更新：PUT /member/level/update
  - 删除：DELETE /member/level/delete?id={id}

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberLevelApi"
participant SVC as "后端服务"
FE->>API : getLevelList()
API->>SVC : GET /member/level/list
SVC-->>API : Level[]
API-->>FE : 返回等级列表
FE->>API : createLevel(data)
API->>SVC : POST /member/level/create
SVC-->>API : Level
API-->>FE : 返回新建等级
FE->>API : updateLevel(data)
API->>SVC : PUT /member/level/update
SVC-->>API : Level
API-->>FE : 返回更新等级
FE->>API : deleteLevel(id)
API->>SVC : DELETE /member/level/delete?id=id
SVC-->>API : 成功/失败
API-->>FE : 返回删除结果
```

图表来源
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)

章节来源
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)

### 积分记录接口（MemberPointRecordApi）
- 功能概述
  - 分页查询：按条件分页查询积分记录。
  - 详情查询：根据 ID 查询记录详情。

- 关键接口
  - 记录分页：GET /member/point/record/page
  - 记录详情：GET /member/point/record/get?id={id}

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MemberPointRecordApi"
participant SVC as "后端服务"
FE->>API : getPointRecordPage(params)
API->>SVC : GET /member/point/record/page
SVC-->>API : PageResult<Record>
API-->>FE : 返回记录分页
FE->>API : getPointRecordDetail(id)
API->>SVC : GET /member/point/record/get?id=id
SVC-->>API : Record
API-->>FE : 返回记录详情
```

图表来源
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)

章节来源
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)

### 会员统计接口（MallMemberStatisticsApi）
- 功能概述
  - 会员汇总：获取会员相关汇总数据。
  - 会员分析：按条件分析会员数据。
  - 地区统计：获取会员地区分布列表。
  - 性别统计：获取会员性别分布列表。
  - 终端统计：获取会员终端分布列表。
  - 用户数对比：获取用户数量对比数据。
  - 注册趋势：按时间段获取注册数量列表。

- 关键接口
  - 汇总：GET /statistics/member/summary
  - 分析：GET /statistics/member/analyse
  - 地区统计：GET /statistics/member/area-statistics-list
  - 性别统计：GET /statistics/member/sex-statistics-list
  - 终端统计：GET /statistics/member/terminal-statistics-list
  - 用户数对比：GET /statistics/member/user-count-comparison
  - 注册趋势：GET /statistics/member/register-count-list

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "MallMemberStatisticsApi"
participant SVC as "后端服务"
FE->>API : getMemberSummary()
API->>SVC : GET /statistics/member/summary
SVC-->>API : SummaryRespVO
API-->>FE : 返回汇总数据
FE->>API : getMemberAnalyse(params)
API->>SVC : GET /statistics/member/analyse
SVC-->>API : AnalyseRespVO
API-->>FE : 返回分析数据
```

图表来源
- [apps/web-antd/src/api/mall/statistics/member.ts:74-128](file://apps/web-antd/src/api/mall/statistics/member.ts#L74-L128)

章节来源
- [apps/web-antd/src/api/mall/statistics/member.ts:1-130](file://apps/web-antd/src/api/mall/statistics/member.ts#L1-L130)

## 依赖关系分析
- 前端应用与接口层：各前端应用通过统一的请求客户端发起调用，接口层负责封装路径与参数。
- 接口层与后端服务：接口层以 REST 风格向后端服务发起请求，后端服务返回结构化数据。
- 模块内聚性：每个接口文件聚焦单一职责，降低耦合度，便于独立演进。
- 外部依赖：接口层依赖统一的请求客户端与类型定义，确保一致的错误处理与类型安全。

```mermaid
graph LR
FE["前端应用"] --> API["接口层命名空间+函数"]
API --> SVC["后端服务"]
API --> Types["类型定义接口/请求/响应"]
```

图表来源
- [apps/web-antd/src/api/member/user/index.ts:1-71](file://apps/web-antd/src/api/member/user/index.ts#L1-L71)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)

## 性能考虑
- 分页查询：优先使用分页接口，避免一次性加载大量数据。
- 缓存策略：对不频繁变动的数据（如等级、分组简单列表）可采用本地缓存或请求层缓存。
- 并发控制：批量操作时注意并发限制，避免对后端造成压力。
- 错误重试：在网络不稳定场景下，对幂等请求可增加有限重试机制。
- 参数校验：前端对必填参数进行校验，减少无效请求。

## 故障排查指南
- 请求失败
  - 检查网络连通性与代理设置。
  - 查看接口返回的状态码与错误信息。
- 参数异常
  - 确认分页参数、ID 参数是否正确传递。
  - 核对请求体字段是否符合接口定义。
- 权限问题
  - 确认登录态有效，必要时刷新令牌。
- 数据不一致
  - 对关键写操作（等级/积分调整）进行二次确认与回读验证。
- 接口变更
  - 若出现 404/405 等错误，检查接口路径是否与最新版本一致。

## 结论
Member 模块通过清晰的接口分层与类型约束，提供了完善的会员生命周期管理能力，涵盖用户、地址、配置、等级、积分、经验值记录与统计等核心场景。结合本文档的接口说明与集成建议，可快速完成前后端对接与业务集成。

## 附录
- 集成指南（概念性说明）
  - 与商城模块集成：在下单流程中读取会员等级与积分余额，用于折扣计算与抵扣；在订单完成后触发积分与经验值入账。
  - 与营销模块集成：基于会员等级与标签（分组）进行活动筛选与推送；在促销活动中依据经验值与积分发放优惠券。
  - 与支付模块集成：在支付成功回调中同步会员等级与积分变动，保证数据一致性。
  - 与通知模块集成：在等级升级、积分变动、经验值变更时发送站内信或短信提醒。