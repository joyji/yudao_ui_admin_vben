# 会员系统 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/tag/index.ts](file://apps/web-antd/src/api/member/tag/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/router/routes/modules/member.ts](file://apps/web-antd/src/router/routes/modules/member.ts)
- [apps/web-antd/src/views/member/user/index.vue](file://apps/web-antd/src/views/member/user/index.vue)
- [apps/web-antd/src/views/mall/statistics/member/index.vue](file://apps/web-antd/src/views/mall/statistics/member/index.vue)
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
本文件为会员系统相关 API 的权威技术文档，覆盖会员注册、登录、个人信息管理、收货地址管理、会员等级管理、积分管理、优惠券管理、会员统计分析、会员标签与分组管理、会员权益配置等能力。文档以接口清单、数据模型、调用流程和最佳实践为核心，帮助前后端协同开发与集成。

## 项目结构
会员系统前端模块主要位于 web-antd 应用中，API 定义集中在 apps/web-antd/src/api/member 下，路由模块位于 apps/web-antd/src/router/routes/modules/member.ts，业务页面位于 apps/web-antd/src/views/member 下；统计分析位于 mall 统计模块下。

```mermaid
graph TB
subgraph "前端应用(web-antd)"
R["路由模块<br/>apps/web-antd/src/router/routes/modules/member.ts"]
V["视图页面<br/>apps/web-antd/src/views/member/user/index.vue"]
API_USER["会员用户API<br/>apps/web-antd/src/api/member/user/index.ts"]
API_ADDR["收货地址API<br/>apps/web-antd/src/api/member/address/index.ts"]
API_LEVEL["会员等级API<br/>apps/web-antd/src/api/member/level/index.ts"]
API_POINT["积分记录API<br/>apps/web-antd/src/api/member/point/record/index.ts"]
API_CONFIG["权益配置API<br/>apps/web-antd/src/api/member/config/index.ts"]
API_TAG["标签API<br/>apps/web-antd/src/api/member/tag/index.ts"]
API_GROUP["分组API<br/>apps/web-antd/src/api/member/group/index.ts"]
API_EXP["经验记录API<br/>apps/web-antd/src/api/member/experience-record/index.ts"]
STAT_API["统计API<br/>apps/web-antd/src/api/mall/statistics/member.ts"]
STAT_VIEW["统计页面<br/>apps/web-antd/src/views/mall/statistics/member/index.vue"]
end
R --> V
V --> API_USER
V --> API_ADDR
V --> API_LEVEL
V --> API_POINT
V --> API_CONFIG
V --> API_TAG
V --> API_GROUP
V --> API_EXP
V --> STAT_VIEW
STAT_VIEW --> STAT_API
```

**图表来源**
- [apps/web-antd/src/router/routes/modules/member.ts](file://apps/web-antd/src/router/routes/modules/member.ts)
- [apps/web-antd/src/views/member/user/index.vue](file://apps/web-antd/src/views/member/user/index.vue)
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/tag/index.ts](file://apps/web-antd/src/api/member/tag/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)
- [apps/web-antd/src/views/mall/statistics/member/index.vue](file://apps/web-antd/src/views/mall/statistics/member/index.vue)

**章节来源**
- [apps/web-antd/src/router/routes/modules/member.ts](file://apps/web-antd/src/router/routes/modules/member.ts)
- [apps/web-antd/src/views/member/user/index.vue](file://apps/web-antd/src/views/member/user/index.vue)

## 核心组件
- 会员用户管理：提供会员信息查询、详情、更新、等级与积分调整等接口。
- 收货地址管理：提供地址列表查询等基础能力。
- 会员等级管理：提供等级列表、详情、新增、更新、删除及精简列表等接口。
- 积分管理：提供积分记录分页查询等接口。
- 权益配置：提供积分抵扣开关、单价、上限、交易送积分等配置的查询与保存。
- 标签与分组：提供标签与用户分组的增删改查与精简列表。
- 经验记录：提供经验记录的分页与详情查询。
- 统计分析：提供会员概览、分析、地区分布、性别分布、终端分布、对比与注册趋势等统计接口。

**章节来源**
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)
- [apps/web-antd/src/api/member/tag/index.ts](file://apps/web-antd/src/api/member/tag/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)

## 架构总览
会员系统采用“前端路由 + 模块化 API + 视图组件”的分层设计。页面通过路由进入，调用对应模块的 API 获取或提交数据，完成会员信息管理、等级权益配置、积分与经验记录、标签分组以及统计分析等操作。

```mermaid
sequenceDiagram
participant U as "用户界面"
participant R as "路由模块"
participant V as "会员用户视图"
participant API as "会员用户API"
participant S as "后端服务"
U->>R : 访问会员管理页面
R-->>V : 加载视图组件
V->>API : 调用用户分页查询
API->>S : GET /member/user/page
S-->>API : 返回分页数据
API-->>V : 渲染表格与操作
V->>API : 更新用户/等级/积分
API->>S : PUT /member/user/update | /update-level | /update-point
S-->>API : 返回成功状态
API-->>V : 刷新列表或提示
```

**图表来源**
- [apps/web-antd/src/router/routes/modules/member.ts](file://apps/web-antd/src/router/routes/modules/member.ts)
- [apps/web-antd/src/views/member/user/index.vue](file://apps/web-antd/src/views/member/user/index.vue)
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)

## 详细组件分析

### 会员用户管理
- 功能要点
  - 分页查询会员列表
  - 查询会员详情
  - 更新会员信息
  - 更新会员等级
  - 更新会员积分

- 接口清单
  - GET /member/user/page → 返回分页结果
  - GET /member/user/get?id=... → 返回单个会员详情
  - PUT /member/user/update → 提交更新数据
  - PUT /member/user/update-level → 提交等级变更数据
  - PUT /member/user/update-point → 提交积分变更数据

- 数据模型
  - 用户信息字段包含头像、生日、注册/登录IP、手机号、昵称、性别、状态、地区、等级名称、当前积分/累计积分、经验值等。
  - 等级更新请求包含会员ID与目标等级ID。
  - 积分更新请求包含会员ID与积分值（可正可负）。

- 处理逻辑
  - 前端在用户管理页面加载时触发分页查询，支持筛选条件传参。
  - 更新等级与积分时，建议进行二次确认与权限校验，避免误操作。
  - 后端应保证幂等性与一致性，确保积分/等级变更后的缓存或统计同步。

```mermaid
sequenceDiagram
participant V as "用户视图"
participant API as "用户API"
participant S as "后端服务"
V->>API : getUserPage(params)
API->>S : GET /member/user/page
S-->>API : PageResult<User>
API-->>V : 渲染列表
V->>API : updateUserLevel({id, levelId})
API->>S : PUT /member/user/update-level
S-->>API : OK
API-->>V : 刷新列表/提示成功
```

**图表来源**
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)

### 收货地址管理
- 功能要点
  - 查询用户收件地址列表
  - 支持按参数过滤（如默认地址、区域等）

- 接口清单
  - GET /member/address/list → 返回地址数组

- 数据模型
  - 地址包含收件人姓名、手机号、区域ID、详细地址、默认状态等字段。

- 处理逻辑
  - 列表展示时可标记默认地址，新增/编辑后需刷新列表。
  - 建议在提交前进行必填校验与格式校验。

```mermaid
sequenceDiagram
participant V as "用户视图"
participant API as "地址API"
participant S as "后端服务"
V->>API : getAddressList(params)
API->>S : GET /member/address/list
S-->>API : Address[]
API-->>V : 渲染地址卡片/选择器
```

**图表来源**
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/address/index.ts](file://apps/web-antd/src/api/member/address/index.ts)

### 会员等级管理
- 功能要点
  - 查询等级列表与详情
  - 获取精简等级列表（仅名称/ID）
  - 新增、更新、删除等级

- 接口清单
  - GET /member/level/list
  - GET /member/level/get?id=...
  - GET /member/level/list-all-simple
  - POST /member/level/create
  - PUT /member/level/update
  - DELETE /member/level/delete?id=...

- 数据模型
  - 等级包含名称、所需经验值、排序值、折扣百分比、图标、背景图、状态等字段。

- 处理逻辑
  - 新增/更新时需校验经验值与折扣范围。
  - 删除等级前需检查是否被会员引用，避免破坏数据完整性。

```mermaid
flowchart TD
Start(["开始"]) --> List["查询等级列表"]
List --> Detail{"需要详情?"}
Detail --> |是| GetDetail["GET /member/level/get?id=..."]
Detail --> |否| Simple["GET /member/level/list-all-simple"]
GetDetail --> Edit{"需要编辑?"}
Simple --> Edit
Edit --> |新增| Create["POST /member/level/create"]
Edit --> |更新| Update["PUT /member/level/update"]
Edit --> |删除| Delete["DELETE /member/level/delete?id=..."]
Create --> End(["结束"])
Update --> End
Delete --> End
```

**图表来源**
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)

### 积分管理（积分记录）
- 功能要点
  - 查询用户积分记录分页列表
  - 展示业务类型、标题、描述、积分变动、累计积分等

- 接口清单
  - GET /member/point/record/page → 返回分页结果

- 数据模型
  - 记录包含业务ID、业务类型、标题、描述、积分、累计积分、用户ID、创建时间等。

- 处理逻辑
  - 支持按时间区间、业务类型筛选。
  - 建议对“累计积分”进行一致性校验，防止异常波动。

```mermaid
sequenceDiagram
participant V as "用户视图"
participant API as "积分记录API"
participant S as "后端服务"
V->>API : getRecordPage(params)
API->>S : GET /member/point/record/page
S-->>API : PageResult<Record>
API-->>V : 渲染明细与汇总
```

**图表来源**
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/point/record/index.ts](file://apps/web-antd/src/api/member/point/record/index.ts)

### 权益配置（积分抵扣与赠送）
- 功能要点
  - 查询积分抵扣配置（开关、单价、最大抵扣金额、交易送积分比例）
  - 保存配置

- 接口清单
  - GET /member/config/get → 返回配置对象
  - PUT /member/config/save → 提交配置更新

- 数据模型
  - 配置包含积分抵扣启用标志、抵扣单价、最大抵扣金额、交易送积分比例等字段。

- 处理逻辑
  - 保存前需校验数值范围与互斥关系（如单价与上限）。
  - 建议记录变更日志，便于审计。

```mermaid
sequenceDiagram
participant V as "配置视图"
participant API as "权益配置API"
participant S as "后端服务"
V->>API : getConfig()
API->>S : GET /member/config/get
S-->>API : Config
API-->>V : 渲染表单
V->>API : saveConfig(data)
API->>S : PUT /member/config/save
S-->>API : OK
API-->>V : 提示保存成功
```

**图表来源**
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/config/index.ts](file://apps/web-antd/src/api/member/config/index.ts)

### 标签与分组管理
- 功能要点
  - 标签：分页查询、详情、新增、更新、删除、精简列表
  - 分组：分页查询、详情、新增、更新、删除、精简列表

- 接口清单
  - 标签：/member/tag/page、/member/tag/get?id=...、/member/tag/create、/member/tag/update、/member/tag/delete?id=...、/member/tag/list-all-simple
  - 分组：/member/group/page、/member/group/get?id=...、/member/group/create、/member/group/update、/member/group/delete?id=...、/member/group/list-all-simple

- 数据模型
  - 标签包含ID、名称
  - 分组包含ID、名称、备注、状态

- 处理逻辑
  - 删除前需检查是否被会员引用。
  - 精简列表用于下拉选择与快速绑定。

```mermaid
classDiagram
class 标签API {
+分页查询()
+详情()
+新增()
+更新()
+删除()
+精简列表()
}
class 分组API {
+分页查询()
+详情()
+新增()
+更新()
+删除()
+精简列表()
}
```

**图表来源**
- [apps/web-antd/src/api/member/tag/index.ts](file://apps/web-antd/src/api/member/tag/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/tag/index.ts](file://apps/web-antd/src/api/member/tag/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)

### 经验记录管理
- 功能要点
  - 查询会员经验记录分页列表
  - 查询经验记录详情

- 接口清单
  - GET /member/experience-record/page → 分页
  - GET /member/experience-record/get?id=... → 详情

- 数据模型
  - 记录包含用户ID、业务ID、业务类型、标题、描述、经验、累计经验等。

- 处理逻辑
  - 与等级联动：累计经验达到某阈值自动升级。
  - 建议对异常波动进行预警与审核。

```mermaid
sequenceDiagram
participant V as "经验视图"
participant API as "经验记录API"
participant S as "后端服务"
V->>API : getExperienceRecordPage(params)
API->>S : GET /member/experience-record/page
S-->>API : PageResult<ExperienceRecord>
API-->>V : 渲染记录列表
```

**图表来源**
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)

**章节来源**
- [apps/web-antd/src/api/member/experience-record/index.ts](file://apps/web-antd/src/api/member/experience-record/index.ts)

### 会员统计分析
- 功能要点
  - 会员概览、分析、地区分布、性别分布、终端分布、对比与注册趋势等

- 接口清单
  - /statistics/member/summary
  - /statistics/member/analyse
  - /statistics/member/area-statistics-list
  - /statistics/member/sex-statistics-list
  - /statistics/member/terminal-statistics-list
  - /statistics/member/user-count-comparison
  - /statistics/member/register-count-list

- 处理逻辑
  - 统一时间维度与口径，确保多图表数据一致。
  - 对异常数据进行清洗与标注。

```mermaid
sequenceDiagram
participant V as "统计页面"
participant API as "统计API"
participant S as "后端服务"
V->>API : summary/analyse/area/sex/terminal/user-count-comparison/register-count-list
API->>S : GET /statistics/member/*
S-->>API : 统计结果
API-->>V : 渲染卡片/图表
```

**图表来源**
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)
- [apps/web-antd/src/views/mall/statistics/member/index.vue](file://apps/web-antd/src/views/mall/statistics/member/index.vue)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)
- [apps/web-antd/src/views/mall/statistics/member/index.vue](file://apps/web-antd/src/views/mall/statistics/member/index.vue)

## 依赖关系分析
- 模块内聚与耦合
  - 各功能模块相对独立，通过统一的 requestClient 发起 HTTP 请求，降低耦合度。
  - 用户管理与等级/积分/经验存在强关联，更新任一维度可能影响其他维度，需注意事务一致性。

- 外部依赖
  - 路由模块负责页面入口与导航。
  - 视图组件依赖对应 API 模块与通用 UI 组件库。

```mermaid
graph LR
ROUTE["路由模块"] --> VIEW["用户视图"]
VIEW --> API_USER["用户API"]
VIEW --> API_ADDR["地址API"]
VIEW --> API_LEVEL["等级API"]
VIEW --> API_POINT["积分记录API"]
VIEW --> API_CONFIG["权益配置API"]
VIEW --> API_TAG["标签API"]
VIEW --> API_GROUP["分组API"]
VIEW --> API_EXP["经验记录API"]
VIEW --> STAT_VIEW["统计视图"]
STAT_VIEW --> STAT_API["统计API"]
```

**图表来源**
- [apps/web-antd/src/router/routes/modules/member.ts](file://apps/web-antd/src/router/routes/modules/member.ts)
- [apps/web-antd/src/views/member/user/index.vue](file://apps/web-antd/src/views/member/user/index.vue)
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)

**章节来源**
- [apps/web-antd/src/router/routes/modules/member.ts](file://apps/web-antd/src/router/routes/modules/member.ts)
- [apps/web-antd/src/views/member/user/index.vue](file://apps/web-antd/src/views/member/user/index.vue)

## 性能考虑
- 分页与筛选
  - 所有列表接口均支持分页参数，建议前端实现合理的分页策略与本地缓存，减少重复请求。
- 幂等性
  - 更新类接口（等级、积分、配置）建议支持幂等，避免重复提交导致的数据不一致。
- 缓存与预取
  - 精简列表（如等级、标签、分组）可做本地缓存，提升交互响应速度。
- 错峰请求
  - 统计接口数据量较大，建议在页面进入时异步加载，并提供加载状态与错误重试。

## 故障排查指南
- 常见问题
  - 无数据或空列表：检查分页参数、筛选条件与网络状态。
  - 更新失败：核对请求体字段与后端校验规则，确认权限与业务限制。
  - 删除报错：确认是否存在引用关系（标签/分组被使用、等级被会员持有）。

- 排查步骤
  - 使用浏览器开发者工具查看网络请求与响应。
  - 核对请求路径、方法与参数是否符合接口定义。
  - 关注后端返回的状态码与错误信息，定位具体原因。

**章节来源**
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-antd/src/api/member/level/index.ts](file://apps/web-antd/src/api/member/level/index.ts)
- [apps/web-antd/src/api/member/tag/index.ts](file://apps/web-antd/src/api/member/tag/index.ts)
- [apps/web-antd/src/api/member/group/index.ts](file://apps/web-antd/src/api/member/group/index.ts)

## 结论
本文档梳理了会员系统的完整 API 能力，明确了各模块的职责边界、数据模型与调用流程。建议在实际开发中遵循接口规范、做好参数校验与错误处理，并结合统计分析持续优化会员体验与运营效率。

## 附录
- 快速索引
  - 会员用户：GET /member/user/page、GET /member/user/get、PUT /member/user/update、PUT /member/user/update-level、PUT /member/user/update-point
  - 收货地址：GET /member/address/list
  - 会员等级：GET /member/level/*、POST /member/level/create、PUT /member/level/update、DELETE /member/level/delete
  - 积分记录：GET /member/point/record/page
  - 权益配置：GET /member/config/get、PUT /member/config/save
  - 标签：GET /member/tag/*、POST /member/tag/create、PUT /member/tag/update、DELETE /member/tag/delete
  - 分组：GET /member/group/*、POST /member/group/create、PUT /member/group/update、DELETE /member/group/delete
  - 经验记录：GET /member/experience-record/page、GET /member/experience-record/get
  - 统计分析：/statistics/member/*