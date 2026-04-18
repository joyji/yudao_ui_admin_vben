# 库存管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/erp/stock/in/index.ts](file://apps/web-antd/src/api/erp/stock/in/index.ts)
- [apps/web-antd/src/api/erp/stock/out/index.ts](file://apps/web-antd/src/api/erp/stock/out/index.ts)
- [apps/web-antd/src/api/erp/stock/check/index.ts](file://apps/web-antd/src/api/erp/stock/check/index.ts)
- [apps/web-antd/src/api/erp/stock/move/index.ts](file://apps/web-antd/src/api/erp/stock/move/index.ts)
- [apps/web-antd/src/api/erp/stock/record/index.ts](file://apps/web-antd/src/api/erp/stock/record/index.ts)
- [apps/web-antd/src/api/erp/stock/stock/index.ts](file://apps/web-antd/src/api/erp/stock/stock/index.ts)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts)
- [apps/web-antd/src/views/erp/stock/in/data.ts](file://apps/web-antd/src/views/erp/stock/in/data.ts)
- [apps/web-antd/src/views/erp/stock/out/data.ts](file://apps/web-antd/src/views/erp/stock/out/data.ts)
- [apps/web-antd/src/views/erp/stock/check/data.ts](file://apps/web-antd/src/views/erp/stock/check/data.ts)
- [apps/web-antd/src/views/erp/stock/move/data.ts](file://apps/web-antd/src/views/erp/stock/move/data.ts)
- [apps/web-antd/src/views/erp/stock/record/data.ts](file://apps/web-antd/src/views/erp/stock/record/data.ts)
- [apps/web-antd/src/views/erp/stock/stock/data.ts](file://apps/web-antd/src/views/erp/stock/stock/data.ts)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts)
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
本文件为库存管理模块的 API 文档，覆盖以下核心功能：
- 库存出入库（入库、出库）
- 库存盘点
- 库存调拨
- 库存记录与查询
- 仓库信息维护
- 批次管理、保质期控制、货位管理等高级能力的接口设计指引

文档同时提供各业务流程的端到端 API 调用序列图，并对数据模型、参数与返回结构进行说明，便于前后端协同开发与集成。

## 项目结构
库存管理相关 API 位于前端应用的 ERP 模块下，按“出入库、盘点、调拨、记录、库存、仓库”维度组织，每个模块均提供统一的 CRUD 与导出能力；配套的视图层定义了表单、表格列与筛选条件，确保前后端一致的交互体验。

```mermaid
graph TB
subgraph "库存管理 API"
IN["入库 API<br/>/erp/stock-in/*"]
OUT["出库 API<br/>/erp/stock-out/*"]
CHECK["盘点 API<br/>/erp/stock-check/*"]
MOVE["调拨 API<br/>/erp/stock-move/*"]
RECORD["库存记录 API<br/>/erp/stock-record/*"]
STOCK["库存查询 API<br/>/erp/stock/*"]
WAREHOUSE["仓库 API<br/>/erp/warehouse/*"]
end
subgraph "视图层表单/表格"
IN_VIEW["入库视图<br/>in/data.ts"]
OUT_VIEW["出库视图<br/>out/data.ts"]
CHECK_VIEW["盘点视图<br/>check/data.ts"]
MOVE_VIEW["调拨视图<br/>move/data.ts"]
RECORD_VIEW["库存记录视图<br/>record/data.ts"]
STOCK_VIEW["库存视图<br/>stock/data.ts"]
WAREHOUSE_VIEW["仓库视图<br/>warehouse/data.ts"]
end
IN --> IN_VIEW
OUT --> OUT_VIEW
CHECK --> CHECK_VIEW
MOVE --> MOVE_VIEW
RECORD --> RECORD_VIEW
STOCK --> STOCK_VIEW
WAREHOUSE --> WAREHOUSE_VIEW
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts:1-87](file://apps/web-antd/src/api/erp/stock/in/index.ts#L1-L87)
- [apps/web-antd/src/api/erp/stock/out/index.ts:1-86](file://apps/web-antd/src/api/erp/stock/out/index.ts#L1-L86)
- [apps/web-antd/src/api/erp/stock/check/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/check/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/move/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/move/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/record/index.ts:1-32](file://apps/web-antd/src/api/erp/stock/record/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/stock/stock/index.ts:1-52](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L1-L52)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:1-72](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L1-L72)
- [apps/web-antd/src/views/erp/stock/in/data.ts:1-333](file://apps/web-antd/src/views/erp/stock/in/data.ts#L1-L333)
- [apps/web-antd/src/views/erp/stock/out/data.ts:1-343](file://apps/web-antd/src/views/erp/stock/out/data.ts#L1-L343)
- [apps/web-antd/src/views/erp/stock/check/data.ts:1-308](file://apps/web-antd/src/views/erp/stock/check/data.ts#L1-L308)
- [apps/web-antd/src/views/erp/stock/move/data.ts:1-319](file://apps/web-antd/src/views/erp/stock/move/data.ts#L1-L319)
- [apps/web-antd/src/views/erp/stock/record/data.ts:1-134](file://apps/web-antd/src/views/erp/stock/record/data.ts#L1-L134)
- [apps/web-antd/src/views/erp/stock/stock/data.ts:1-70](file://apps/web-antd/src/views/erp/stock/stock/data.ts#L1-L70)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts:1-206](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts#L1-L206)

**章节来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts:1-87](file://apps/web-antd/src/api/erp/stock/in/index.ts#L1-L87)
- [apps/web-antd/src/api/erp/stock/out/index.ts:1-86](file://apps/web-antd/src/api/erp/stock/out/index.ts#L1-L86)
- [apps/web-antd/src/api/erp/stock/check/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/check/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/move/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/move/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/record/index.ts:1-32](file://apps/web-antd/src/api/erp/stock/record/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/stock/stock/index.ts:1-52](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L1-L52)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:1-72](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L1-L72)

## 核心组件
- 入库管理：提供入库单的分页查询、详情、新增、修改、状态更新、删除与导出能力。
- 出库管理：提供出库单的分页查询、详情、新增、修改、状态更新、删除与导出能力。
- 盘点管理：提供盘点单的分页查询、详情、新增、修改、状态更新、删除与导出能力。
- 调拨管理：提供调拨单的分页查询、详情、新增、修改、状态更新、删除与导出能力。
- 库存记录：提供库存明细的分页查询与导出能力。
- 库存查询：提供库存分页、库存数量查询与导出能力。
- 仓库管理：提供仓库分页、精简列表、详情、新增、修改、默认状态切换、删除与导出能力。

以上组件均通过统一的请求客户端发起 HTTP 请求，遵循 REST 风格路径与参数约定。

**章节来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts:40-87](file://apps/web-antd/src/api/erp/stock/in/index.ts#L40-L87)
- [apps/web-antd/src/api/erp/stock/out/index.ts:37-86](file://apps/web-antd/src/api/erp/stock/out/index.ts#L37-L86)
- [apps/web-antd/src/api/erp/stock/check/index.ts:39-88](file://apps/web-antd/src/api/erp/stock/check/index.ts#L39-L88)
- [apps/web-antd/src/api/erp/stock/move/index.ts:41-88](file://apps/web-antd/src/api/erp/stock/move/index.ts#L41-L88)
- [apps/web-antd/src/api/erp/stock/record/index.ts:20-32](file://apps/web-antd/src/api/erp/stock/record/index.ts#L20-L32)
- [apps/web-antd/src/api/erp/stock/stock/index.ts:21-52](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L21-L52)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:21-72](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L21-L72)

## 架构总览
库存管理 API 的调用链路由前端视图层触发，经由各模块 API 层封装请求，最终落到后端服务端点。所有请求使用统一的下载/上传与分页参数格式，便于扩展与维护。

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant VIEW as "视图层(data.ts)"
participant API as "库存 API 模块"
participant SVC as "后端服务"
UI->>VIEW : 用户操作新增/编辑/查询/导出
VIEW->>API : 调用对应 API 方法
API->>SVC : 发起 HTTP 请求GET/POST/PUT/DELETE
SVC-->>API : 返回数据或状态
API-->>VIEW : 统一响应包装
VIEW-->>UI : 渲染结果/提示
```

**图表来源**
- [apps/web-antd/src/views/erp/stock/in/data.ts:1-333](file://apps/web-antd/src/views/erp/stock/in/data.ts#L1-L333)
- [apps/web-antd/src/views/erp/stock/out/data.ts:1-343](file://apps/web-antd/src/views/erp/stock/out/data.ts#L1-L343)
- [apps/web-antd/src/views/erp/stock/check/data.ts:1-308](file://apps/web-antd/src/views/erp/stock/check/data.ts#L1-L308)
- [apps/web-antd/src/views/erp/stock/move/data.ts:1-319](file://apps/web-antd/src/views/erp/stock/move/data.ts#L1-L319)
- [apps/web-antd/src/views/erp/stock/record/data.ts:1-134](file://apps/web-antd/src/views/erp/stock/record/data.ts#L1-L134)
- [apps/web-antd/src/views/erp/stock/stock/data.ts:1-70](file://apps/web-antd/src/views/erp/stock/stock/data.ts#L1-L70)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts:1-206](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts#L1-L206)
- [apps/web-antd/src/api/erp/stock/in/index.ts:1-87](file://apps/web-antd/src/api/erp/stock/in/index.ts#L1-L87)
- [apps/web-antd/src/api/erp/stock/out/index.ts:1-86](file://apps/web-antd/src/api/erp/stock/out/index.ts#L1-L86)
- [apps/web-antd/src/api/erp/stock/check/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/check/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/move/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/move/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/record/index.ts:1-32](file://apps/web-antd/src/api/erp/stock/record/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/stock/stock/index.ts:1-52](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L1-L52)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:1-72](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L1-L72)

## 详细组件分析

### 入库管理 API
- 功能要点
  - 分页查询：支持按单号、产品、时间范围、供应商、仓库、创建人、状态等条件过滤。
  - 详情查询：获取入库单及明细。
  - 新增/修改：提交入库单主体与明细。
  - 状态变更：支持审核/作废等状态流转。
  - 删除：批量删除。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/stock-in/page
  - GET /erp/stock-in/get
  - POST /erp/stock-in/create
  - PUT /erp/stock-in/update
  - PUT /erp/stock-in/update-status
  - DELETE /erp/stock-in/delete
  - GET /erp/stock-in/export-excel

```mermaid
sequenceDiagram
participant UI as "入库界面"
participant API as "stock-in API"
participant SVC as "后端服务"
UI->>API : 调用 createStockIn(data)
API->>SVC : POST /erp/stock-in/create
SVC-->>API : 返回入库单ID/状态
API-->>UI : 提示成功并刷新列表
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts:55-58](file://apps/web-antd/src/api/erp/stock/in/index.ts#L55-L58)
- [apps/web-antd/src/views/erp/stock/in/data.ts:14-100](file://apps/web-antd/src/views/erp/stock/in/data.ts#L14-L100)

**章节来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts:40-87](file://apps/web-antd/src/api/erp/stock/in/index.ts#L40-L87)
- [apps/web-antd/src/views/erp/stock/in/data.ts:1-333](file://apps/web-antd/src/views/erp/stock/in/data.ts#L1-L333)

### 出库管理 API
- 功能要点
  - 分页查询：支持按单号、产品、时间范围、客户、仓库、创建人、状态等条件过滤。
  - 详情查询：获取出库单及明细。
  - 新增/修改：提交出库单主体与明细。
  - 状态变更：支持审核/作废等状态流转。
  - 删除：批量删除。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/stock-out/page
  - GET /erp/stock-out/get
  - POST /erp/stock-out/create
  - PUT /erp/stock-out/update
  - PUT /erp/stock-out/update-status
  - DELETE /erp/stock-out/delete
  - GET /erp/stock-out/export-excel

```mermaid
sequenceDiagram
participant UI as "出库界面"
participant API as "stock-out API"
participant SVC as "后端服务"
UI->>API : 调用 updateStockOutStatus(id, status)
API->>SVC : PUT /erp/stock-out/update-status
SVC-->>API : 返回状态更新结果
API-->>UI : 刷新状态显示
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/out/index.ts:64-69](file://apps/web-antd/src/api/erp/stock/out/index.ts#L64-L69)
- [apps/web-antd/src/views/erp/stock/out/data.ts:175-275](file://apps/web-antd/src/views/erp/stock/out/data.ts#L175-L275)

**章节来源**
- [apps/web-antd/src/api/erp/stock/out/index.ts:37-86](file://apps/web-antd/src/api/erp/stock/out/index.ts#L37-L86)
- [apps/web-antd/src/views/erp/stock/out/data.ts:1-343](file://apps/web-antd/src/views/erp/stock/out/data.ts#L1-L343)

### 盘点管理 API
- 功能要点
  - 分页查询：支持按单号、产品、时间范围、仓库、创建人、状态等条件过滤。
  - 详情查询：获取盘点单及明细（含账面库存、实际库存、盈亏数量、单价、金额）。
  - 新增/修改：提交盘点单主体与明细。
  - 状态变更：支持审核/作废等状态流转。
  - 删除：批量删除。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/stock-check/page
  - GET /erp/stock-check/get
  - POST /erp/stock-check/create
  - PUT /erp/stock-check/update
  - PUT /erp/stock-check/update-status
  - DELETE /erp/stock-check/delete
  - GET /erp/stock-check/export-excel

```mermaid
sequenceDiagram
participant UI as "盘点界面"
participant API as "stock-check API"
participant SVC as "后端服务"
UI->>API : 调用 createStockCheck(data)
API->>SVC : POST /erp/stock-check/create
SVC-->>API : 返回盘点单ID/状态
API-->>UI : 提示成功并进入待审
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/check/index.ts:56-59](file://apps/web-antd/src/api/erp/stock/check/index.ts#L56-L59)
- [apps/web-antd/src/views/erp/stock/check/data.ts:12-84](file://apps/web-antd/src/views/erp/stock/check/data.ts#L12-L84)

**章节来源**
- [apps/web-antd/src/api/erp/stock/check/index.ts:39-88](file://apps/web-antd/src/api/erp/stock/check/index.ts#L39-L88)
- [apps/web-antd/src/views/erp/stock/check/data.ts:1-308](file://apps/web-antd/src/views/erp/stock/check/data.ts#L1-L308)

### 调拨管理 API
- 功能要点
  - 分页查询：支持按单号、产品、时间范围、调出/调入仓库、创建人、状态等条件过滤。
  - 详情查询：获取调拨单及明细。
  - 新增/修改：提交调拨单主体与明细。
  - 状态变更：支持审核/作废等状态流转。
  - 删除：批量删除。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/stock-move/page
  - GET /erp/stock-move/get
  - POST /erp/stock-move/create
  - PUT /erp/stock-move/update
  - PUT /erp/stock-move/update-status
  - DELETE /erp/stock-move/delete
  - GET /erp/stock-move/export-excel

```mermaid
sequenceDiagram
participant UI as "调拨界面"
participant API as "stock-move API"
participant SVC as "后端服务"
UI->>API : 调用 updateStockMoveStatus(id, status)
API->>SVC : PUT /erp/stock-move/update-status
SVC-->>API : 返回状态更新结果
API-->>UI : 刷新状态显示
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/move/index.ts:68-73](file://apps/web-antd/src/api/erp/stock/move/index.ts#L68-L73)
- [apps/web-antd/src/views/erp/stock/move/data.ts:164-256](file://apps/web-antd/src/views/erp/stock/move/data.ts#L164-L256)

**章节来源**
- [apps/web-antd/src/api/erp/stock/move/index.ts:41-88](file://apps/web-antd/src/api/erp/stock/move/index.ts#L41-L88)
- [apps/web-antd/src/views/erp/stock/move/data.ts:1-319](file://apps/web-antd/src/views/erp/stock/move/data.ts#L1-L319)

### 库存记录 API
- 功能要点
  - 分页查询：支持按产品、仓库、业务类型、业务单号、时间范围等条件过滤。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/stock-record/page
  - GET /erp/stock-record/export-excel

```mermaid
sequenceDiagram
participant UI as "库存记录界面"
participant API as "stock-record API"
participant SVC as "后端服务"
UI->>API : 调用 getStockRecordPage(params)
API->>SVC : GET /erp/stock-record/page
SVC-->>API : 返回分页数据
API-->>UI : 渲染明细列表
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/record/index.ts:20-26](file://apps/web-antd/src/api/erp/stock/record/index.ts#L20-L26)
- [apps/web-antd/src/views/erp/stock/record/data.ts:11-68](file://apps/web-antd/src/views/erp/stock/record/data.ts#L11-L68)

**章节来源**
- [apps/web-antd/src/api/erp/stock/record/index.ts:1-32](file://apps/web-antd/src/api/erp/stock/record/index.ts#L1-L32)
- [apps/web-antd/src/views/erp/stock/record/data.ts:1-134](file://apps/web-antd/src/views/erp/stock/record/data.ts#L1-L134)

### 库存查询 API
- 功能要点
  - 库存分页：按产品与仓库维度分页展示。
  - 库存数量查询：支持按产品与可选仓库查询当前库存数量。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/stock/page
  - GET /erp/stock/get-count
  - GET /erp/stock/export-excel

```mermaid
flowchart TD
Start(["开始"]) --> Params["构造查询参数<br/>productId, warehouseId?"]
Params --> Call["调用 getStockCount(...)"]
Call --> Resp{"返回库存数量"}
Resp --> |成功| Render["渲染页面/统计"]
Resp --> |失败| Error["错误处理"]
Render --> End(["结束"])
Error --> End
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/stock/index.ts:28-37](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L28-L37)
- [apps/web-antd/src/views/erp/stock/stock/data.ts:7-36](file://apps/web-antd/src/views/erp/stock/stock/data.ts#L7-L36)

**章节来源**
- [apps/web-antd/src/api/erp/stock/stock/index.ts:1-52](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L1-L52)
- [apps/web-antd/src/views/erp/stock/stock/data.ts:1-70](file://apps/web-antd/src/views/erp/stock/stock/data.ts#L1-L70)

### 仓库管理 API
- 功能要点
  - 分页查询：支持按名称、状态等条件过滤。
  - 精简列表：获取可用仓库列表。
  - 详情查询：获取仓库详情。
  - 新增/修改：提交仓库信息（名称、地址、负责人、费用、排序、状态等）。
  - 默认状态切换：设置默认仓库。
  - 删除：删除指定仓库。
  - 导出：Excel 导出。
- 关键接口
  - GET /erp/warehouse/page
  - GET /erp/warehouse/simple-list
  - GET /erp/warehouse/get
  - POST /erp/warehouse/create
  - PUT /erp/warehouse/update
  - PUT /erp/warehouse/update-default-status
  - DELETE /erp/warehouse/delete
  - GET /erp/warehouse/export-excel

```mermaid
sequenceDiagram
participant UI as "仓库界面"
participant API as "warehouse API"
participant SVC as "后端服务"
UI->>API : 调用 updateWarehouseDefaultStatus(id, flag)
API->>SVC : PUT /erp/warehouse/update-default-status
SVC-->>API : 返回切换结果
API-->>UI : 刷新默认标记
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:53-61](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L53-L61)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts:124-204](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts#L124-L204)

**章节来源**
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:1-72](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L1-L72)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts:1-206](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts#L1-L206)

## 依赖关系分析
- 视图层依赖 API 层：表单 Schema、表格列与筛选条件均基于 API 数据模型与字典类型。
- API 层依赖统一请求客户端：所有模块共享请求封装，保证参数与响应格式一致性。
- 业务模块之间弱耦合：出入库、盘点、调拨各自独立，通过库存记录与库存查询形成数据关联。

```mermaid
graph LR
IN_API["stock-in API"] --> REQ["requestClient"]
OUT_API["stock-out API"] --> REQ
CHECK_API["stock-check API"] --> REQ
MOVE_API["stock-move API"] --> REQ
RECORD_API["stock-record API"] --> REQ
STOCK_API["stock API"] --> REQ
WAREHOUSE_API["warehouse API"] --> REQ
IN_VIEW["in/data.ts"] --> IN_API
OUT_VIEW["out/data.ts"] --> OUT_API
CHECK_VIEW["check/data.ts"] --> CHECK_API
MOVE_VIEW["move/data.ts"] --> MOVE_API
RECORD_VIEW["record/data.ts"] --> RECORD_API
STOCK_VIEW["stock/data.ts"] --> STOCK_API
WAREHOUSE_VIEW["warehouse/data.ts"] --> WAREHOUSE_API
```

**图表来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts](file://apps/web-antd/src/api/erp/stock/in/index.ts#L3)
- [apps/web-antd/src/api/erp/stock/out/index.ts](file://apps/web-antd/src/api/erp/stock/out/index.ts#L3)
- [apps/web-antd/src/api/erp/stock/check/index.ts](file://apps/web-antd/src/api/erp/stock/check/index.ts#L3)
- [apps/web-antd/src/api/erp/stock/move/index.ts](file://apps/web-antd/src/api/erp/stock/move/index.ts#L3)
- [apps/web-antd/src/api/erp/stock/record/index.ts](file://apps/web-antd/src/api/erp/stock/record/index.ts#L3)
- [apps/web-antd/src/api/erp/stock/stock/index.ts](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L3)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L3)
- [apps/web-antd/src/views/erp/stock/in/data.ts:1-333](file://apps/web-antd/src/views/erp/stock/in/data.ts#L1-L333)
- [apps/web-antd/src/views/erp/stock/out/data.ts:1-343](file://apps/web-antd/src/views/erp/stock/out/data.ts#L1-L343)
- [apps/web-antd/src/views/erp/stock/check/data.ts:1-308](file://apps/web-antd/src/views/erp/stock/check/data.ts#L1-L308)
- [apps/web-antd/src/views/erp/stock/move/data.ts:1-319](file://apps/web-antd/src/views/erp/stock/move/data.ts#L1-L319)
- [apps/web-antd/src/views/erp/stock/record/data.ts:1-134](file://apps/web-antd/src/views/erp/stock/record/data.ts#L1-L134)
- [apps/web-antd/src/views/erp/stock/stock/data.ts:1-70](file://apps/web-antd/src/views/erp/stock/stock/data.ts#L1-L70)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts:1-206](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts#L1-L206)

**章节来源**
- [apps/web-antd/src/api/erp/stock/in/index.ts:1-87](file://apps/web-antd/src/api/erp/stock/in/index.ts#L1-L87)
- [apps/web-antd/src/api/erp/stock/out/index.ts:1-86](file://apps/web-antd/src/api/erp/stock/out/index.ts#L1-L86)
- [apps/web-antd/src/api/erp/stock/check/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/check/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/move/index.ts:1-88](file://apps/web-antd/src/api/erp/stock/move/index.ts#L1-L88)
- [apps/web-antd/src/api/erp/stock/record/index.ts:1-32](file://apps/web-antd/src/api/erp/stock/record/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/stock/stock/index.ts:1-52](file://apps/web-antd/src/api/erp/stock/stock/index.ts#L1-L52)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:1-72](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L1-L72)

## 性能考虑
- 分页查询：建议在大数据量场景下使用分页接口，避免一次性加载过多数据。
- 导出能力：导出接口应限制导出范围与并发，防止内存压力过大。
- 字典与下拉：视图层使用远程下拉时，建议缓存常用选项，减少重复请求。
- 状态变更：批量状态更新建议采用后台任务或异步处理，避免阻塞主线程。

## 故障排查指南
- 常见问题
  - 参数缺失：检查必填字段（如产品、仓库、数量、单价等）是否正确传入。
  - 时间格式：日期/时间字段需符合接口要求的时间格式。
  - 权限不足：状态变更与删除需具备相应权限。
  - 导出异常：确认导出范围与网络环境，必要时缩小导出范围重试。
- 排查步骤
  - 使用浏览器开发者工具查看请求与响应。
  - 核对视图层表单校验规则与 API 参数映射。
  - 检查后端日志与错误码，定位具体失败环节。

**章节来源**
- [apps/web-antd/src/views/erp/stock/in/data.ts:14-100](file://apps/web-antd/src/views/erp/stock/in/data.ts#L14-L100)
- [apps/web-antd/src/views/erp/stock/out/data.ts:14-102](file://apps/web-antd/src/views/erp/stock/out/data.ts#L14-L102)
- [apps/web-antd/src/views/erp/stock/check/data.ts:12-84](file://apps/web-antd/src/views/erp/stock/check/data.ts#L12-L84)
- [apps/web-antd/src/views/erp/stock/move/data.ts:12-84](file://apps/web-antd/src/views/erp/stock/move/data.ts#L12-L84)
- [apps/web-antd/src/views/erp/stock/record/data.ts:11-68](file://apps/web-antd/src/views/erp/stock/record/data.ts#L11-L68)
- [apps/web-antd/src/views/erp/stock/stock/data.ts:7-36](file://apps/web-antd/src/views/erp/stock/stock/data.ts#L7-L36)
- [apps/web-antd/src/views/erp/stock/warehouse/data.ts:10-95](file://apps/web-antd/src/views/erp/stock/warehouse/data.ts#L10-L95)

## 结论
本文档系统梳理了库存管理模块的 API 能力与调用方式，明确了出入库、盘点、调拨、记录、查询与仓库维护的端到端流程，并提供了视图层与 API 层的对应关系与故障排查建议。建议在实际开发中严格遵循参数规范与状态流转，结合分页与导出能力优化用户体验。

## 附录
- 批次管理、保质期控制、货位管理等高级功能的接口设计建议
  - 扩展库存明细模型：在库存记录与出入库明细中增加批次号、生产日期、有效期、货位编码等字段。
  - 保质期预警：在库存查询与报表中增加临近过期提醒逻辑，结合定时任务或后端计算。
  - 货位管理：在仓库 API 中扩展货位维度，出入库明细支持货位选择与调整。
  - 批次追踪：在库存记录中保留批次与有效期信息，支持按批次查询与追溯。