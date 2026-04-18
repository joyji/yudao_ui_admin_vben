# 销售管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/erp/sale/order/index.ts](file://apps/web-antd/src/api/erp/sale/order/index.ts)
- [apps/web-antd/src/api/erp/sale/out/index.ts](file://apps/web-antd/src/api/erp/sale/out/index.ts)
- [apps/web-antd/src/api/erp/sale/return/index.ts](file://apps/web-antd/src/api/erp/sale/return/index.ts)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts](file://apps/web-antd/src/api/erp/statistics/sale/index.ts)
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
- [apps/web-antd/src/views/erp/sale/order/modules/form.vue](file://apps/web-antd/src/views/erp/sale/order/modules/form.vue)
- [apps/web-antd/src/views/erp/sale/out/modules/form.vue](file://apps/web-antd/src/views/erp/sale/out/modules/form.vue)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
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
本文件为销售管理模块的 API 文档，覆盖销售订单管理、销售出库、销售退货、客户管理与销售统计等核心能力。文档基于前端 API 层定义，梳理了各模块的接口清单、数据模型、调用流程与关键业务逻辑（如状态变更、价格计算、库存扣减、财务结算等）在前端层的呈现方式与集成点，并提供可视化图示帮助理解。

## 项目结构
销售管理 API 主要位于 ERP 子系统下，按功能拆分为“订单”“出库”“退货”“统计”四个模块；同时，客户管理（CRM）与统一请求封装（Request）位于独立文件中，供销售模块复用。

```mermaid
graph TB
subgraph "销售模块(API)"
A["销售订单<br/>/erp/sale-order/*"]
B["销售出库<br/>/erp/sale-out/*"]
C["销售退货<br/>/erp/sale-return/*"]
D["销售统计<br/>/erp/sale-statistics/*"]
end
subgraph "客户模块(API)"
E["客户管理<br/>/crm/customer/*"]
end
subgraph "基础设施"
F["统一请求封装<br/>/api/request.ts"]
end
A --> F
B --> F
C --> F
D --> F
E --> F
```

图表来源
- [apps/web-antd/src/api/erp/sale/order/index.ts:1-99](file://apps/web-antd/src/api/erp/sale/order/index.ts#L1-L99)
- [apps/web-antd/src/api/erp/sale/out/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/out/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/sale/return/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/return/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L31)
- [apps/web-antd/src/api/crm/customer/index.ts:94-139](file://apps/web-antd/src/api/crm/customer/index.ts#L94-L139)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/erp/sale/order/index.ts:1-99](file://apps/web-antd/src/api/erp/sale/order/index.ts#L1-L99)
- [apps/web-antd/src/api/erp/sale/out/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/out/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/sale/return/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/return/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L31)
- [apps/web-antd/src/api/crm/customer/index.ts:94-139](file://apps/web-antd/src/api/crm/customer/index.ts#L94-L139)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 核心组件
- 销售订单 API：提供订单的分页查询、详情获取、新增、修改、状态更新、删除、导出等能力。
- 销售出库 API：提供出库单据的分页查询、详情获取、新增、修改、状态更新、删除、导出等能力。
- 销售退货 API：提供退货单据的分页查询、详情获取、新增、修改、状态更新、删除、导出等能力。
- 销售统计 API：提供全局销售汇总与时间段销售汇总。
- 客户管理 API：提供客户精简列表、转移、锁定/解锁、领取公海、分配公海、放入公海、成交状态更新、提醒列表等能力。
- 统一请求封装：负责鉴权头注入、租户头注入、响应格式标准化、错误提示、加密/解密等。

章节来源
- [apps/web-antd/src/api/erp/sale/order/index.ts:1-99](file://apps/web-antd/src/api/erp/sale/order/index.ts#L1-L99)
- [apps/web-antd/src/api/erp/sale/out/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/out/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/sale/return/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/return/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L31)
- [apps/web-antd/src/api/crm/customer/index.ts:94-139](file://apps/web-antd/src/api/crm/customer/index.ts#L94-L139)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 架构总览
销售管理 API 的调用链路遵循“视图层 -> API 层 -> 统一请求封装 -> 后端服务”的模式。视图层通过表单组件提交数据，API 层以命名空间形式组织请求方法，统一请求封装负责鉴权与响应处理。

```mermaid
sequenceDiagram
participant V as "视图组件<br/>form.vue"
participant API as "销售API模块<br/>order/out/return"
participant REQ as "统一请求封装<br/>request.ts"
participant S as "后端服务"
V->>API : 调用 create/update/get/delete 等方法
API->>REQ : 发起HTTP请求(带鉴权/租户头)
REQ->>S : 请求发送
S-->>REQ : 返回标准化响应
REQ-->>API : 解析响应/错误处理
API-->>V : 返回结果或抛出错误
```

图表来源
- [apps/web-antd/src/views/erp/sale/order/modules/form.vue:96-140](file://apps/web-antd/src/views/erp/sale/order/modules/form.vue#L96-L140)
- [apps/web-antd/src/views/erp/sale/out/modules/form.vue:152-196](file://apps/web-antd/src/views/erp/sale/out/modules/form.vue#L152-L196)
- [apps/web-antd/src/api/erp/sale/order/index.ts:71-79](file://apps/web-antd/src/api/erp/sale/order/index.ts#L71-L79)
- [apps/web-antd/src/api/erp/sale/out/index.ts:64-72](file://apps/web-antd/src/api/erp/sale/out/index.ts#L64-L72)
- [apps/web-antd/src/api/erp/sale/return/index.ts:65-73](file://apps/web-antd/src/api/erp/sale/return/index.ts#L65-L73)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 详细组件分析

### 销售订单 API
- 数据模型
  - 订单对象：包含编号、编号、客户编号、收款账户、下单时间、数量与金额合计、状态、备注、出库数量、入库数量、退货数量、商品金额、折扣率/金额、定金、明细项等。
  - 订单项对象：包含订单项编号、产品编号/名称/条码、单位编号/名称、单价、数量、含税单价、含税总价、税率、税额、备注、库存数量等。
- 关键接口
  - 分页查询：GET /erp/sale-order/page
  - 详情获取：GET /erp/sale-order/get?id=...
  - 新增：POST /erp/sale-order/create
  - 修改：PUT /erp/sale-order/update
  - 状态更新：PUT /erp/sale-order/update-status（参数 id、status）
  - 删除：DELETE /erp/sale-order/delete（参数 ids=...）
  - 导出：GET /erp/sale-order/export-excel
  - 订单项列表：GET /erp/sale-order/item/list-by-order-id?orderId=...

```mermaid
classDiagram
class 销售订单 {
+编号
+订单号
+客户编号
+收款账户
+下单时间
+合计数量
+合计金额
+状态
+备注
+出库数量
+入库数量
+退货数量
+商品金额
+折扣率
+折扣金额
+定金
+明细项[]
}
class 订单项 {
+订单项编号
+产品编号
+产品名称
+产品条码
+单位编号
+单位名称
+单价
+数量
+含税单价
+含税总价
+税率
+税额
+备注
+库存数量
}
销售订单 --> 订单项 : "包含"
```

图表来源
- [apps/web-antd/src/api/erp/sale/order/index.ts:5-47](file://apps/web-antd/src/api/erp/sale/order/index.ts#L5-L47)

章节来源
- [apps/web-antd/src/api/erp/sale/order/index.ts:1-99](file://apps/web-antd/src/api/erp/sale/order/index.ts#L1-L99)

### 销售出库 API
- 数据模型
  - 出库对象：包含编号、出库号、客户编号、经手人、出库时间、数量与金额合计、状态、备注、折扣率/金额、其他费用、商品金额、税额、含税总价、附件、明细项等。
  - 出库项对象：包含出库项编号、订单项编号、产品编号/名称/条码、单位编号/名称、单价、数量、含税单价、含税总价、税率、税额、仓库编号、备注、库存数量等。
- 关键接口
  - 分页查询：GET /erp/sale-out/page
  - 详情获取：GET /erp/sale-out/get?id=...
  - 新增：POST /erp/sale-out/create
  - 修改：PUT /erp/sale-out/update
  - 状态更新：PUT /erp/sale-out/update-status（参数 id、status）
  - 删除：DELETE /erp/sale-out/delete（参数 ids=...）
  - 导出：GET /erp/sale-out/export-excel

```mermaid
classDiagram
class 销售出库 {
+编号
+出库号
+客户编号
+经手人
+出库时间
+合计数量
+合计金额
+状态
+备注
+折扣率
+折扣金额
+其他费用
+商品金额
+税额
+含税总价
+附件
+明细项[]
}
class 出库项 {
+出库项编号
+订单项编号
+产品编号
+产品名称
+产品条码
+单位编号
+单位名称
+单价
+数量
+含税单价
+含税总价
+税率
+税额
+仓库编号
+备注
+库存数量
}
销售出库 --> 出库项 : "包含"
```

图表来源
- [apps/web-antd/src/api/erp/sale/out/index.ts:5-47](file://apps/web-antd/src/api/erp/sale/out/index.ts#L5-L47)

章节来源
- [apps/web-antd/src/api/erp/sale/out/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/out/index.ts#L1-L96)

### 销售退货 API
- 数据模型
  - 退货对象：包含编号、退货号、客户编号、退货时间、数量与金额合计、状态、备注、折扣率/金额、其他费用、商品金额、税额、含税总价、附件、明细项等。
  - 退货项对象：包含退货项编号、订单项编号、产品编号/名称/条码、单位编号/名称、单价、数量、含税单价、含税总价、税率、税额、仓库编号、退货数量、备注、库存数量等。
- 关键接口
  - 分页查询：GET /erp/sale-return/page
  - 详情获取：GET /erp/sale-return/get?id=...
  - 新增：POST /erp/sale-return/create
  - 修改：PUT /erp/sale-return/update
  - 状态更新：PUT /erp/sale-return/update-status（参数 id、status）
  - 删除：DELETE /erp/sale-return/delete（参数 ids=...）
  - 导出：GET /erp/sale-return/export-excel

```mermaid
classDiagram
class 销售退货 {
+编号
+退货号
+客户编号
+退货时间
+合计数量
+合计金额
+状态
+备注
+折扣率
+折扣金额
+其他费用
+商品金额
+税额
+含税总价
+附件
+明细项[]
}
class 退货项 {
+退货项编号
+订单项编号
+产品编号
+产品名称
+产品条码
+单位编号
+单位名称
+单价
+数量
+含税单价
+含税总价
+税率
+税额
+仓库编号
+退货数量
+备注
+库存数量
}
销售退货 --> 退货项 : "包含"
```

图表来源
- [apps/web-antd/src/api/erp/sale/return/index.ts:5-46](file://apps/web-antd/src/api/erp/sale/return/index.ts#L5-L46)

章节来源
- [apps/web-antd/src/api/erp/sale/return/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/return/index.ts#L1-L96)

### 销售统计 API
- 全局统计：GET /erp/sale-statistics/summary（返回今日/昨日/本月/本年销售金额）
- 时间段统计：GET /erp/sale-statistics/time-summary（返回时间段与对应销售金额）

```mermaid
flowchart TD
Start(["请求入口"]) --> Summary["GET /erp/sale-statistics/summary"]
Summary --> Resp1["返回今日/昨日/本月/本年金额"]
Start --> TimeSummary["GET /erp/sale-statistics/time-summary"]
TimeSummary --> Resp2["返回时间段与金额数组"]
Resp1 --> End(["结束"])
Resp2 --> End
```

图表来源
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:19-31](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L19-L31)

章节来源
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L31)

### 客户管理 API
- 客户精简列表：GET /crm/customer/simple-list
- 客户转移：PUT /crm/customer/transfer
- 锁定/解锁：PUT /crm/customer/lock
- 领取公海：PUT /crm/customer/receive
- 分配公海：PUT /crm/customer/distribute
- 放入公海：PUT /crm/customer/put-pool
- 更新成交状态：PUT /crm/customer/update-deal-status
- 公海提醒列表：GET /crm/customer/put-pool-remind-page

```mermaid
flowchart TD
A["选择客户"] --> B{"操作类型"}
B --> |转移| T["PUT /crm/customer/transfer"]
B --> |锁定/解锁| L["PUT /crm/customer/lock"]
B --> |领取公海| R["PUT /crm/customer/receive"]
B --> |分配公海| D["PUT /crm/customer/distribute"]
B --> |放入公海| P["PUT /crm/customer/put-pool"]
B --> |更新成交状态| U["PUT /crm/customer/update-deal-status"]
B --> |公海提醒列表| M["GET /crm/customer/put-pool-remind-page"]
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:94-139](file://apps/web-antd/src/api/crm/customer/index.ts#L94-L139)

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:94-139](file://apps/web-antd/src/api/crm/customer/index.ts#L94-L139)

### 视图层与 API 的交互
- 销售订单表单：在打开时根据类型加载默认值与禁用状态，提交时区分新增/编辑并调用对应 API，成功后关闭弹窗并提示。
- 销售出库表单：在打开时根据类型加载默认值与禁用状态，提交时区分新增/编辑并调用对应 API，成功后关闭弹窗并提示。

```mermaid
sequenceDiagram
participant Form as "订单/出库表单<br/>form.vue"
participant API as "销售API模块"
participant REQ as "统一请求封装"
participant S as "后端服务"
Form->>Form : 打开时加载默认值/禁用态
Form->>API : create/update(...)
API->>REQ : 发送请求
REQ->>S : 提交数据
S-->>REQ : 返回结果
REQ-->>API : 标准化响应
API-->>Form : 返回结果
Form->>Form : 关闭弹窗并提示
```

图表来源
- [apps/web-antd/src/views/erp/sale/order/modules/form.vue:96-140](file://apps/web-antd/src/views/erp/sale/order/modules/form.vue#L96-L140)
- [apps/web-antd/src/views/erp/sale/out/modules/form.vue:152-196](file://apps/web-antd/src/views/erp/sale/out/modules/form.vue#L152-L196)
- [apps/web-antd/src/api/erp/sale/order/index.ts:71-79](file://apps/web-antd/src/api/erp/sale/order/index.ts#L71-L79)
- [apps/web-antd/src/api/erp/sale/out/index.ts:64-72](file://apps/web-antd/src/api/erp/sale/out/index.ts#L64-L72)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/views/erp/sale/order/modules/form.vue:96-140](file://apps/web-antd/src/views/erp/sale/order/modules/form.vue#L96-L140)
- [apps/web-antd/src/views/erp/sale/out/modules/form.vue:152-196](file://apps/web-antd/src/views/erp/sale/out/modules/form.vue#L152-L196)
- [apps/web-antd/src/api/erp/sale/order/index.ts:71-79](file://apps/web-antd/src/api/erp/sale/order/index.ts#L71-L79)
- [apps/web-antd/src/api/erp/sale/out/index.ts:64-72](file://apps/web-antd/src/api/erp/sale/out/index.ts#L64-L72)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 依赖分析
- 模块内聚性：销售订单/出库/退货/统计 API 以命名空间隔离，职责清晰，内聚度高。
- 模块耦合性：均依赖统一请求封装，统一处理鉴权、租户、加密/解密与错误提示，降低重复逻辑。
- 外部依赖：通过统一请求封装与后端服务交互，无循环依赖风险。

```mermaid
graph LR
Order["销售订单API"] --> Req["统一请求封装"]
Out["销售出库API"] --> Req
Return["销售退货API"] --> Req
Stat["销售统计API"] --> Req
Cust["客户管理API"] --> Req
```

图表来源
- [apps/web-antd/src/api/erp/sale/order/index.ts:1-99](file://apps/web-antd/src/api/erp/sale/order/index.ts#L1-L99)
- [apps/web-antd/src/api/erp/sale/out/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/out/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/sale/return/index.ts:1-96](file://apps/web-antd/src/api/erp/sale/return/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L31)
- [apps/web-antd/src/api/crm/customer/index.ts:94-139](file://apps/web-antd/src/api/crm/customer/index.ts#L94-L139)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 性能考虑
- 请求头优化：GET 请求显式添加防缓存头，减少无效缓存带来的数据不一致。
- 租户头注入：自动附加租户与访问租户 ID，避免跨租户数据泄露。
- 响应标准化：统一 code/data 字段与成功码，便于前端快速判断与错误处理。
- 加密/解密：支持请求体加密与响应解密，保障敏感数据传输安全。

章节来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 故障排查指南
- 401 未授权：统一拦截器会触发重新认证或登出流程，避免重复提示。
- 错误消息：通用错误拦截器会从响应体提取错误信息并提示，若为空则按状态码提示。
- Token 刷新：当启用刷新机制时，会在认证失败时尝试刷新令牌并重试请求。
- 下载导出：导出接口采用下载方式，确保二进制数据正确返回。

章节来源
- [apps/web-antd/src/api/request.ts:150-184](file://apps/web-antd/src/api/request.ts#L150-L184)

## 结论
销售管理 API 以清晰的命名空间划分模块职责，统一请求封装提供一致的鉴权、租户与错误处理策略。通过标准的数据模型与接口设计，能够支撑销售订单、出库、退货、统计与客户管理的完整业务闭环。建议在后续迭代中补充后端服务端的业务规则约束与校验，以进一步提升系统的健壮性与一致性。

## 附录
- 销售流程中的价格计算、库存扣减、财务结算等业务逻辑在前端以数据模型与接口调用体现，具体实现细节需结合后端服务端逻辑进行完善与联调。