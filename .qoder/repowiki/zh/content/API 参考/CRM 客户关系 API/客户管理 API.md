# 客户管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
- [apps/web-ele/src/api/crm/customer/index.ts](file://apps/web-ele/src/api/crm/customer/index.ts)
- [apps/web-antd/src/api/crm/business/index.ts](file://apps/web-antd/src/api/crm/business/index.ts)
- [apps/web-ele/src/api/crm/business/index.ts](file://apps/web-ele/src/api/crm/business/index.ts)
- [apps/web-antd/src/api/crm/clue/index.ts](file://apps/web-antd/src/api/crm/clue/index.ts)
- [apps/web-ele/src/api/crm/clue/index.ts](file://apps/web-ele/src/api/crm/clue/index.ts)
- [apps/web-antd/src/api/crm/statistics/customer.ts](file://apps/web-antd/src/api/crm/statistics/customer.ts)
- [apps/web-ele/src/api/crm/statistics/customer.ts](file://apps/web-ele/src/api/crm/statistics/customer.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可扩展性](#性能与可扩展性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：接口清单与字段说明](#附录接口清单与字段说明)

## 简介
本文件为“客户管理”模块的 API 文档，覆盖客户信息的增删改查、客户池配置与公海管理、客户导入导出与批量操作、客户状态变更、客户统计分析等能力。同时给出数据模型、调用流程、错误处理与最佳实践建议，帮助前后端协同开发与集成。

## 项目结构
- 前端多套 UI 框架适配：同一业务 API 在不同应用中存在两套实现（如 web-antd 与 web-ele），但接口路径与语义保持一致，便于切换 UI 框架时复用逻辑。
- 客户相关 API 主要位于 crm/customer、crm/business、crm/clue、crm/statistics/customer 四个模块文件中。
- 统一通过 requestClient 发起请求，支持分页、下载、上传等通用能力。

```mermaid
graph TB
subgraph "前端应用"
A["web-antd<br/>CRM 客户 API"]
B["web-ele<br/>CRM 客户 API"]
C["web-antd<br/>CRM 商机 API"]
D["web-ele<br/>CRM 商机 API"]
E["web-antd<br/>CRM 线索 API"]
F["web-ele<br/>CRM 线索 API"]
G["web-antd<br/>CRM 客户统计 API"]
H["web-ele<br/>CRM 客户统计 API"]
end
subgraph "请求客户端"
R["requestClient<br/>统一请求封装"]
end
A --> R
B --> R
C --> R
D --> R
E --> R
F --> R
G --> R
H --> R
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-ele/src/api/crm/customer/index.ts:1-155](file://apps/web-ele/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-ele/src/api/crm/business/index.ts:1-129](file://apps/web-ele/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/clue/index.ts:1-87](file://apps/web-antd/src/api/crm/clue/index.ts#L1-L87)
- [apps/web-ele/src/api/crm/clue/index.ts:1-87](file://apps/web-ele/src/api/crm/clue/index.ts#L1-L87)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-ele/src/api/crm/statistics/customer.ts:1-278](file://apps/web-ele/src/api/crm/statistics/customer.ts#L1-L278)

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-ele/src/api/crm/customer/index.ts:1-155](file://apps/web-ele/src/api/crm/customer/index.ts#L1-L155)

## 核心组件
- 客户模块（CrmCustomerApi）
  - 数据模型：Customer、CustomerImportReqVO
  - 常用接口：分页查询、详情、新增、修改、删除、导出、导入模板下载、导入、客户转移、锁定/解锁、领取公海、分配公海、放入公海、成交状态更新、公海提醒分页与计数、今日联系数、待跟进数等
- 商机模块（CrmBusinessApi）
  - 数据模型：Business、BusinessProduct、BusinessUpdateStatusReqVO
  - 常用接口：分页查询、详情、新增、修改、删除、导出、转移、状态更新等
- 线索模块（CrmClueApi）
  - 数据模型：Clue
  - 常用接口：分页查询、详情、新增、修改、删除、导出、转移、线索转客户、待跟进数等
- 客户统计模块（CrmStatisticsCustomerApi）
  - 数据模型：多种统计响应对象
  - 常用接口：按日期/用户/地区/产品维度的客户总量、跟进次数、合同摘要、公海分析、成交周期等

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:7-47](file://apps/web-antd/src/api/crm/customer/index.ts#L7-L47)
- [apps/web-antd/src/api/crm/business/index.ts:7-58](file://apps/web-antd/src/api/crm/business/index.ts#L7-L58)
- [apps/web-antd/src/api/crm/clue/index.ts:7-39](file://apps/web-antd/src/api/crm/clue/index.ts#L7-L39)
- [apps/web-antd/src/api/crm/statistics/customer.ts:3-103](file://apps/web-antd/src/api/crm/statistics/customer.ts#L3-L103)

## 架构总览
- 前端通过 requestClient 封装的 HTTP 方法（GET/POST/PUT/DELETE/UPLOAD/DOWNLOAD）访问后端接口。
- 接口路径以 /crm/* 开头，区分 customer、business、clue、statistics-customer 等域。
- 客户池相关操作（领取公海、分配公海、放入公海、成交状态更新、提醒分页与计数）集中于客户模块。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "CrmCustomerApi"
participant REQ as "requestClient"
participant BE as "后端服务"
FE->>API : 调用 getCustomerPage(params)
API->>REQ : GET /crm/customer/page
REQ->>BE : 发送请求
BE-->>REQ : 返回分页结果
REQ-->>API : 返回 PageResult<Customer>
API-->>FE : 渲染表格/列表
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:49-55](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L55)

## 详细组件分析

### 客户管理 API
- 数据模型
  - Customer：包含基础信息、联系信息、负责人信息、跟进信息、锁定/成交状态、来源/等级、区域/行业、备注、创建者与时间戳、距离进入公海天数等
  - CustomerImportReqVO：导入请求体，包含负责人 ID、文件、是否更新已存在记录
- 关键接口
  - 列表/详情/新增/修改/删除：分页查询、详情获取、新增、修改、删除
  - 导出/导入：导出 Excel、下载导入模板、上传导入
  - 公海与状态：领取公海、分配公海、放入公海、成交状态更新、锁定/解锁
  - 提醒与统计：进入公海提醒分页与计数、今日联系数、待跟进数、精简列表
  - 转移：客户转移

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "CrmCustomerApi"
participant REQ as "requestClient"
participant BE as "后端服务"
FE->>API : 调用 importCustomer({ownerUserId, file, updateSupport})
API->>REQ : UPLOAD /crm/customer/import
REQ->>BE : 发送 multipart/form-data
BE-->>REQ : 返回导入结果
REQ-->>API : 返回导入结果
API-->>FE : 展示导入进度/结果
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:89-92](file://apps/web-antd/src/api/crm/customer/index.ts#L89-L92)

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:7-155](file://apps/web-antd/src/api/crm/customer/index.ts#L7-L155)
- [apps/web-ele/src/api/crm/customer/index.ts:7-155](file://apps/web-ele/src/api/crm/customer/index.ts#L7-L155)

### 商机管理 API
- 数据模型
  - Business：包含商机基本信息、客户/负责人信息、状态类型/状态、成交时间、金额、折扣、备注、创建/更新信息、产品明细
  - BusinessProduct：产品明细项
  - BusinessUpdateStatusReqVO：状态更新请求体
- 关键接口
  - 列表/详情/新增/修改/删除：分页查询、详情获取、新增、修改、删除
  - 导出：导出 Excel
  - 状态与转移：状态更新、商机转移

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "CrmBusinessApi"
participant REQ as "requestClient"
participant BE as "后端服务"
FE->>API : 调用 updateBusinessStatus({id, statusId, endStatus})
API->>REQ : PUT /crm/business/update-status
REQ->>BE : 发送状态更新参数
BE-->>REQ : 返回更新结果
REQ-->>API : 返回状态更新结果
API-->>FE : 刷新商机状态
```

图表来源
- [apps/web-antd/src/api/crm/business/index.ts:100-105](file://apps/web-antd/src/api/crm/business/index.ts#L100-L105)

章节来源
- [apps/web-antd/src/api/crm/business/index.ts:7-129](file://apps/web-antd/src/api/crm/business/index.ts#L7-L129)
- [apps/web-ele/src/api/crm/business/index.ts:7-129](file://apps/web-ele/src/api/crm/business/index.ts#L7-L129)

### 线索管理 API
- 数据模型
  - Clue：包含线索基本信息、联系信息、负责人信息、转化状态、客户关联、跟进时间/内容、来源/等级、区域/行业、备注、创建者与时间戳
- 关键接口
  - 列表/详情/新增/修改/删除：分页查询、详情获取、新增、修改、删除
  - 导出：导出 Excel
  - 转移与转化：线索转移、线索转客户
  - 待跟进数：获取分配给当前用户且待跟进的线索数量

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "CrmClueApi"
participant REQ as "requestClient"
participant BE as "后端服务"
FE->>API : 调用 transformClue(id)
API->>REQ : PUT /crm/clue/transform?id={id}
REQ->>BE : 发送转换请求
BE-->>REQ : 返回转换结果
REQ-->>API : 返回转换结果
API-->>FE : 刷新线索状态并提示成功
```

图表来源
- [apps/web-antd/src/api/crm/clue/index.ts:78-81](file://apps/web-antd/src/api/crm/clue/index.ts#L78-L81)

章节来源
- [apps/web-antd/src/api/crm/clue/index.ts:7-87](file://apps/web-antd/src/api/crm/clue/index.ts#L7-L87)
- [apps/web-ele/src/api/crm/clue/index.ts:7-87](file://apps/web-ele/src/api/crm/clue/index.ts#L7-L87)

### 客户统计 API
- 数据模型
  - 请求：CustomerSummaryReqVO（时间范围、间隔、部门/用户/用户集合）
  - 响应：按日期/用户/地区/产品的客户总量、跟进次数、合同摘要、公海分析、成交周期等
- 关键接口
  - 按日期/用户/地区/产品维度的客户总量、跟进次数、合同摘要、公海分析、成交周期等
  - 动态路由：根据 activeTabName 选择具体统计维度

```mermaid
flowchart TD
Start(["开始"]) --> Choose["根据 activeTabName 选择统计维度"]
Choose --> ByDate["按日期统计"]
Choose --> ByUser["按用户统计"]
Choose --> ByArea["按地区统计"]
Choose --> ByProduct["按产品统计"]
ByDate --> FetchDate["调用对应 GET 接口"]
ByUser --> FetchUser["调用对应 GET 接口"]
ByArea --> FetchArea["调用对应 GET 接口"]
ByProduct --> FetchProduct["调用对应 GET 接口"]
FetchDate --> Resp["返回统计结果"]
FetchUser --> Resp
FetchArea --> Resp
FetchProduct --> Resp
Resp --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-167](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L167)

章节来源
- [apps/web-antd/src/api/crm/statistics/customer.ts:3-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L3-L278)
- [apps/web-ele/src/api/crm/statistics/customer.ts:3-278](file://apps/web-ele/src/api/crm/statistics/customer.ts#L3-L278)

## 依赖关系分析
- 模块内聚性
  - 客户、商机、线索、统计模块职责清晰，接口命名与路径统一，便于维护与扩展
- 模块间耦合
  - 客户与商机、线索存在业务关联（客户可转商机/线索，线索可转客户），但接口层面通过 ID 关联，避免强耦合
- 外部依赖
  - 统一使用 requestClient，支持分页、下载、上传等通用能力，减少重复代码

```mermaid
graph LR
CustomerAPI["客户 API"] --> BusinessAPI["商机 API"]
CustomerAPI --> ClueAPI["线索 API"]
CustomerAPI --> StatAPI["客户统计 API"]
BusinessAPI --> StatAPI
ClueAPI --> StatAPI
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/clue/index.ts:1-87](file://apps/web-antd/src/api/crm/clue/index.ts#L1-L87)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

## 性能与可扩展性
- 分页与懒加载
  - 列表接口均支持分页参数，建议前端采用虚拟滚动或分页加载，降低首屏压力
- 导入导出
  - 导入采用上传流式处理，建议后端对文件大小与格式进行严格校验；导出采用服务端生成，前端触发下载
- 公海批量操作
  - 领取公海、分配公海、放入公海支持批量 ID 传参，建议前端做去重与数量限制，避免超大请求体
- 统计接口
  - 按日期/用户/地区/产品多维聚合，建议后端缓存热点区间与聚合结果，前端设置合理的时间粒度与上限

## 故障排查指南
- 常见问题
  - 导入失败：检查文件格式、大小限制、是否勾选“更新已存在记录”、负责人是否存在
  - 公海操作异常：确认客户是否已进入公海、是否具备领取/分配权限
  - 导出为空：检查筛选条件与时间范围是否过窄
- 建议
  - 对所有写操作增加幂等与回滚策略
  - 对批量操作增加进度反馈与失败重试
  - 对关键接口增加限流与白名单校验

## 结论
本客户管理 API 体系以清晰的数据模型与统一的接口风格支撑了客户全生命周期管理，涵盖基础 CRUD、公海管理、导入导出、批量操作与统计分析。建议在实际接入时结合业务场景完善权限控制与数据校验，并关注性能与可运维性。

## 附录：接口清单与字段说明

### 客户管理接口
- 列表/详情/新增/修改/删除
  - GET /crm/customer/page
  - GET /crm/customer/get?id=...
  - POST /crm/customer/create
  - PUT /crm/customer/update
  - DELETE /crm/customer/delete?id=...
- 导出/导入
  - GET /crm/customer/export-excel
  - GET /crm/customer/get-import-template
  - POST /crm/customer/import
- 公海与状态
  - PUT /crm/customer/lock
  - PUT /crm/customer/receive
  - PUT /crm/customer/distribute
  - PUT /crm/customer/put-pool?id=...
  - PUT /crm/customer/update-deal-status?id=...&dealStatus=...
- 提醒与统计
  - GET /crm/customer/put-pool-remind-page
  - GET /crm/customer/put-pool-remind-count
  - GET /crm/customer/today-contact-count
  - GET /crm/customer/follow-count
  - GET /crm/customer/simple-list
- 转移
  - PUT /crm/customer/transfer

字段说明（节选）
- 客户 Customer
  - 基础信息：id、name、mobile、telephone、email、qq、wechat
  - 负责人：ownerUserId、ownerUserName、ownerUserDept、ownerUserDeptName
  - 跟进：followUpStatus、contactLastTime、contactLastContent、contactNextTime
  - 来源/等级/行业/区域：source、level、industryId、areaId、areaName、detailAddress
  - 状态：lockStatus、dealStatus、poolDay
  - 备注与时间：remark、creator、creatorName、createTime、updateTime

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:7-155](file://apps/web-antd/src/api/crm/customer/index.ts#L7-L155)

### 商机管理接口
- 列表/详情/新增/修改/删除
  - GET /crm/business/page
  - GET /crm/business/get?id=...
  - POST /crm/business/create
  - PUT /crm/business/update
  - DELETE /crm/business/delete?id=...
- 导出/转移/状态
  - GET /crm/business/export-excel
  - PUT /crm/business/transfer
  - PUT /crm/business/update-status

字段说明（节选）
- 商机 Business
  - 基础信息：id、name、customerId、customerName、remark、creator、creatorName、createTime、updateTime
  - 负责人：ownerUserId、ownerUserName、ownerUserDept
  - 状态：statusTypeId、statusTypeName、statusId、statusName、endStatus、endRemark、dealTime
  - 金额：totalProductPrice、totalPrice、discountPercent
  - 产品明细：products（BusinessProduct）

章节来源
- [apps/web-antd/src/api/crm/business/index.ts:7-129](file://apps/web-antd/src/api/crm/business/index.ts#L7-L129)

### 线索管理接口
- 列表/详情/新增/修改/删除
  - GET /crm/clue/page
  - GET /crm/clue/get?id=...
  - POST /crm/clue/create
  - PUT /crm/clue/update
  - DELETE /crm/clue/delete?id=...
- 导出/转移/转化/待跟进
  - GET /crm/clue/export-excel
  - PUT /crm/clue/transfer
  - PUT /crm/clue/transform?id=...
  - GET /crm/clue/follow-count

字段说明（节选）
- 线索 Clue
  - 基础信息：id、name、mobile、telephone、email、qq、wechat、detailAddress、areaId、areaName
  - 负责人：ownerUserId、ownerUserName、ownerUserDept
  - 跟进：followUpStatus、contactLastTime、contactLastContent、contactNextTime
  - 来源/等级/行业：source、level、industryId、remark
  - 客户关联：customerId、customerName

章节来源
- [apps/web-antd/src/api/crm/clue/index.ts:7-87](file://apps/web-antd/src/api/crm/clue/index.ts#L7-L87)

### 客户统计接口
- 按日期/用户/地区/产品维度的客户总量、跟进次数、合同摘要、公海分析、成交周期等
  - GET /crm/statistics-customer/get-customer-summary-by-date
  - GET /crm/statistics-customer/get-customer-summary-by-user
  - GET /crm/statistics-customer/get-follow-up-summary-by-date
  - GET /crm/statistics-customer/get-follow-up-summary-by-user
  - GET /crm/statistics-customer/get-follow-up-summary-by-type
  - GET /crm/statistics-customer/get-contract-summary
  - GET /crm/statistics-customer/get-pool-summary-by-date
  - GET /crm/statistics-customer/get-pool-summary-by-user
  - GET /crm/statistics-customer/get-customer-deal-cycle-by-date
  - GET /crm/statistics-customer/get-customer-deal-cycle-by-user
  - GET /crm/statistics-customer/get-customer-deal-cycle-by-area
  - GET /crm/statistics-customer/get-customer-deal-cycle-by-product

字段说明（节选）
- 请求 CustomerSummaryReqVO：times、interval、deptId、userId、userIds
- 响应（示例）：按日期/用户/地区/产品维度的统计对象数组

章节来源
- [apps/web-antd/src/api/crm/statistics/customer.ts:3-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L3-L278)