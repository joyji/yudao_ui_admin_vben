# 采购管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/erp/purchase/order/index.ts](file://apps/web-antd/src/api/erp/purchase/order/index.ts)
- [apps/web-antd/src/api/erp/purchase/in/index.ts](file://apps/web-antd/src/api/erp/purchase/in/index.ts)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts)
- [apps/web-antd/src/views/erp/purchase/order/index.vue](file://apps/web-antd/src/views/erp/purchase/order/index.vue)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts)
- [apps/web-ele/src/api/erp/purchase/order/index.ts](file://apps/web-ele/src/api/erp/purchase/order/index.ts)
- [apps/web-ele/src/api/erp/purchase/in/index.ts](file://apps/web-ele/src/api/erp/purchase/in/index.ts)
- [apps/web-ele/src/api/erp/purchase/supplier/index.ts](file://apps/web-ele/src/api/erp/purchase/supplier/index.ts)
- [apps/web-ele/src/api/erp/statistics/purchase/index.ts](file://apps/web-ele/src/api/erp/statistics/purchase/index.ts)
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
本文件为采购管理模块的 API 文档，覆盖以下核心业务域：
- 采购订单管理：创建、编辑、删除、分页查询、详情查询、状态更新、导出
- 采购入库管理：创建、编辑、删除、分页查询、详情查询、状态更新、导出
- 供应商管理：分页查询、精简列表、详情查询、新增、修改、删除、导出
- 采购统计与报表：全局统计、时间段统计
- 权限控制与状态流转：基于权限标识的按钮可见性与操作校验，订单审批/反审批、入库状态变更等

本文件以仓库中实际存在的前端 API 文件为依据，结合视图层对权限与状态控制的使用，系统化梳理各接口的用途、参数、返回与调用流程，并提供可视化图示帮助理解。

## 项目结构
采购相关 API 主要位于多套前端工程的同一路径下，采用一致的命名空间与接口组织方式，便于跨框架复用与统一维护。

```mermaid
graph TB
subgraph "Web Antd 前端"
A1["apps/web-antd/src/api/erp/purchase/order/index.ts"]
A2["apps/web-antd/src/api/erp/purchase/in/index.ts"]
A3["apps/web-antd/src/api/erp/purchase/supplier/index.ts"]
A4["apps/web-antd/src/api/erp/statistics/purchase/index.ts"]
V1["apps/web-antd/src/views/erp/purchase/order/index.vue"]
end
subgraph "Web Ele 前端"
E1["apps/web-ele/src/api/erp/purchase/order/index.ts"]
E2["apps/web-ele/src/api/erp/purchase/in/index.ts"]
E3["apps/web-ele/src/api/erp/purchase/supplier/index.ts"]
E4["apps/web-ele/src/api/erp/statistics/purchase/index.ts"]
end
A1 --> V1
A2 --> V1
A3 --> V1
A4 --> V1
E1 --> V1
E2 --> V1
E3 --> V1
E4 --> V1
```

图表来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:1-98](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L1-L98)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:1-101](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L1-L101)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:1-67](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L1-L67)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L31)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:48-226](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L48-L226)
- [apps/web-ele/src/api/erp/purchase/order/index.ts:1-98](file://apps/web-ele/src/api/erp/purchase/order/index.ts#L1-L98)
- [apps/web-ele/src/api/erp/purchase/in/index.ts:1-101](file://apps/web-ele/src/api/erp/purchase/in/index.ts#L1-L101)
- [apps/web-ele/src/api/erp/purchase/supplier/index.ts:1-67](file://apps/web-ele/src/api/erp/purchase/supplier/index.ts#L1-L67)
- [apps/web-ele/src/api/erp/statistics/purchase/index.ts:1-31](file://apps/web-ele/src/api/erp/statistics/purchase/index.ts#L1-L31)

章节来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:1-98](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L1-L98)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:1-101](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L1-L101)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:1-67](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L1-L67)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-31](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L31)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:48-226](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L48-L226)
- [apps/web-ele/src/api/erp/purchase/order/index.ts:1-98](file://apps/web-ele/src/api/erp/purchase/order/index.ts#L1-L98)
- [apps/web-ele/src/api/erp/purchase/in/index.ts:1-101](file://apps/web-ele/src/api/erp/purchase/in/index.ts#L1-L101)
- [apps/web-ele/src/api/erp/purchase/supplier/index.ts:1-67](file://apps/web-ele/src/api/erp/purchase/supplier/index.ts#L1-L67)
- [apps/web-ele/src/api/erp/statistics/purchase/index.ts:1-31](file://apps/web-ele/src/api/erp/statistics/purchase/index.ts#L1-L31)

## 核心组件
- 采购订单 API：提供订单 CRUD、状态变更、分页查询、详情查询、导出 Excel 等能力
- 采购入库 API：提供入库单 CRUD、状态变更、分页查询、详情查询、导出 Excel 等能力
- 供应商 API：提供供应商 CRUD、分页查询、精简列表、详情查询、导出 Excel 等能力
- 采购统计 API：提供全局统计与时间段统计查询能力
- 视图层权限与状态控制：通过权限标识控制按钮可见性与可操作性，支持审批/反审批、状态切换等

章节来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:5-53](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L5-L53)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:5-47](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L5-L47)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:5-24](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L5-L24)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:3-17](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L3-L17)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:180-221](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L180-L221)

## 架构总览
采购管理 API 的调用链路通常由视图层发起请求，经由统一的请求客户端封装后，调用后端服务接口；部分接口支持下载导出。

```mermaid
sequenceDiagram
participant View as "视图层<br/>index.vue"
participant API as "API 层<br/>order/in/supplier"
participant Client as "请求客户端<br/>requestClient"
participant Server as "后端服务"
View->>API : 调用具体 API 方法
API->>Client : 组装请求参数/URL
Client->>Server : 发送 HTTP 请求
Server-->>Client : 返回响应数据
Client-->>API : 解析响应
API-->>View : 返回结果供页面渲染或跳转
```

图表来源
- [apps/web-antd/src/views/erp/purchase/order/index.vue:48-226](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L48-L226)
- [apps/web-antd/src/api/erp/purchase/order/index.ts:55-97](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L55-L97)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:49-100](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L49-L100)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:26-66](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L26-L66)

## 详细组件分析

### 采购订单 API
- 功能范围
  - 分页查询：支持按条件分页获取订单列表
  - 详情查询：根据订单 ID 获取订单详情
  - 新增/修改：提交订单主体与明细
  - 状态更新：支持审批/反审批等状态变更
  - 删除：批量删除订单
  - 导出 Excel：按筛选条件导出订单数据
- 关键接口
  - 分页查询：GET /erp/purchase-order/page
  - 详情查询：GET /erp/purchase-order/get
  - 新增：POST /erp/purchase-order/create
  - 修改：PUT /erp/purchase-order/update
  - 状态更新：PUT /erp/purchase-order/update-status
  - 删除：DELETE /erp/purchase-order/delete
  - 导出：GET /erp/purchase-order/export-excel
- 数据模型要点
  - 订单主体包含编号、供应商、时间、数量、金额、状态、备注、附件等
  - 订单明细包含产品、单价、数量、含税价、税率、库存等
- 权限与状态控制
  - 视图层通过权限标识控制“查看/编辑/审批/删除”按钮的可见性与可点击性
  - 审批/反审批按钮根据当前状态动态显示“审批/反审批”，并进行二次确认

```mermaid
sequenceDiagram
participant View as "视图层"
participant API as "采购订单 API"
participant Client as "请求客户端"
participant Server as "后端服务"
View->>API : 调用 updatePurchaseOrderStatus(id, status)
API->>Client : PUT /erp/purchase-order/update-status?{id,status}
Client->>Server : 发送请求
Server-->>Client : 返回状态更新结果
Client-->>API : 返回响应
API-->>View : 刷新表格/提示成功
```

图表来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:80-85](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L80-L85)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:68-84](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L68-L84)

章节来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:5-53](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L5-L53)
- [apps/web-antd/src/api/erp/purchase/order/index.ts:55-97](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L55-L97)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:48-226](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L48-L226)

### 采购入库 API
- 功能范围
  - 分页查询、详情查询、新增、修改、删除、状态更新、导出 Excel
- 关键接口
  - 分页查询：GET /erp/purchase-in/page
  - 详情查询：GET /erp/purchase-in/get
  - 新增：POST /erp/purchase-in/create
  - 修改：PUT /erp/purchase-in/update
  - 状态更新：PUT /erp/purchase-in/update-status
  - 删除：DELETE /erp/purchase-in/delete
  - 导出：GET /erp/purchase-in/export-excel
- 数据模型要点
  - 入库单主体包含供应商、入库时间、数量、金额、状态、折扣、税额、其他费用等
  - 明细包含产品、单价、数量、含税价、税率、仓库等

```mermaid
sequenceDiagram
participant View as "视图层"
participant API as "采购入库 API"
participant Client as "请求客户端"
participant Server as "后端服务"
View->>API : 调用 updatePurchaseInStatus(id, status)
API->>Client : PUT /erp/purchase-in/update-status?{id,status}
Client->>Server : 发送请求
Server-->>Client : 返回状态更新结果
Client-->>API : 返回响应
API-->>View : 刷新表格/提示成功
```

图表来源
- [apps/web-antd/src/api/erp/purchase/in/index.ts:76-84](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L76-L84)

章节来源
- [apps/web-antd/src/api/erp/purchase/in/index.ts:5-47](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L5-L47)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:49-101](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L49-L101)

### 供应商 API
- 功能范围
  - 分页查询、精简列表、详情查询、新增、修改、删除、导出 Excel
- 关键接口
  - 分页查询：GET /erp/supplier/page
  - 精简列表：GET /erp/supplier/simple-list
  - 详情查询：GET /erp/supplier/get
  - 新增：POST /erp/supplier/create
  - 修改：PUT /erp/supplier/update
  - 删除：DELETE /erp/supplier/delete
  - 导出：GET /erp/supplier/export-excel
- 数据模型要点
  - 包含供应商基础信息、联系人、银行账户、税务信息、排序、状态等

章节来源
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:5-24](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L5-L24)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:26-67](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L26-L67)

### 采购统计 API
- 功能范围
  - 全局统计：今日/昨日/本月/本年采购金额
  - 时间段统计：按时间维度聚合采购金额
- 关键接口
  - 全局统计：GET /erp/purchase-statistics/summary
  - 时间段统计：GET /erp/purchase-statistics/time-summary
- 数据模型要点
  - 全局统计返回今日、昨日、月度、年度采购金额
  - 时间段统计返回时间与对应金额数组

章节来源
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:3-17](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L3-L17)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:19-31](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L19-L31)

## 依赖关系分析
- 模块内聚性
  - 采购订单、入库、供应商、统计 API 均采用统一的命名空间与请求客户端封装，内聚度高，职责清晰
- 跨框架一致性
  - Web Antd 与 Web Ele 前端工程在路径与命名上保持一致，便于共享与迁移
- 视图层耦合
  - 视图层通过权限标识与状态判断控制按钮行为，降低直接耦合于后端逻辑的风险

```mermaid
graph LR
OrderAPI["采购订单 API"] --> RequestClient["请求客户端"]
InAPI["采购入库 API"] --> RequestClient
SupplierAPI["供应商 API"] --> RequestClient
StatAPI["采购统计 API"] --> RequestClient
View["视图层"] --> OrderAPI
View --> InAPI
View --> SupplierAPI
View --> StatAPI
```

图表来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:1-3](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L1-L3)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:1-3](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L1-L3)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:1-3](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L1-L3)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-1](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L1)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:180-221](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L180-L221)

章节来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:1-3](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L1-L3)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:1-3](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L1-L3)
- [apps/web-antd/src/api/erp/purchase/supplier/index.ts:1-3](file://apps/web-antd/src/api/erp/purchase/supplier/index.ts#L1-L3)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-1](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L1)
- [apps/web-antd/src/views/erp/purchase/order/index.vue:180-221](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L180-L221)

## 性能考量
- 分页查询与导出
  - 使用分页接口避免一次性加载大量数据，提升首屏性能
  - 导出接口建议在服务端进行数据聚合与压缩，减少前端内存压力
- 状态批量更新
  - 批量删除与状态更新应尽量合并请求，减少网络往返
- 前端缓存与去抖
  - 对高频查询（如分页）可引入本地缓存与去抖策略，降低重复请求

## 故障排查指南
- 常见问题
  - 权限不足导致按钮不可见或操作失败：检查权限标识是否正确配置
  - 状态更新失败：确认目标状态值与当前状态之间的转换规则
  - 导出失败：检查导出参数与服务端下载接口实现
- 排查步骤
  - 在视图层确认按钮的权限标识与状态判断逻辑
  - 检查 API 层请求参数与 URL 是否正确
  - 查看浏览器网络面板与后端日志定位错误

章节来源
- [apps/web-antd/src/views/erp/purchase/order/index.vue:180-221](file://apps/web-antd/src/views/erp/purchase/order/index.vue#L180-L221)
- [apps/web-antd/src/api/erp/purchase/order/index.ts:80-85](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L80-L85)
- [apps/web-antd/src/api/erp/purchase/in/index.ts:76-84](file://apps/web-antd/src/api/erp/purchase/in/index.ts#L76-L84)

## 结论
本文档基于仓库中实际存在的前端 API 文件，系统梳理了采购订单、采购入库、供应商与统计相关的接口定义与调用流程，并结合视图层的权限控制与状态管理，提供了可视化图示与排障建议。建议在后续开发中保持接口命名与路径的一致性，完善错误处理与导出性能优化，持续提升用户体验与系统稳定性。

## 附录
- 权限标识参考
  - erp:purchase-order:query
  - erp:purchase-order:update
  - erp:purchase-order:update-status
  - erp:purchase-order:delete
- 状态值参考（示例）
  - 订单：草稿/已审批（例如 10/20）
  - 入库：待入库/已完成（例如 10/20）