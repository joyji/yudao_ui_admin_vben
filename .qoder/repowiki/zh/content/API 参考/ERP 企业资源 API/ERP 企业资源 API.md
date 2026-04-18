# ERP 企业资源 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-antd/src/api/erp/finance/payment/index.ts](file://apps/web-antd/src/api/erp/finance/payment/index.ts)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts](file://apps/web-antd/src/api/erp/finance/receipt/index.ts)
- [packages/constants/src/biz-erp-enum.ts](file://packages/constants/src/biz-erp-enum.ts)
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
本文件为 ERP（企业资源计划）模块的 API 文档，聚焦于采购管理、销售管理、库存管理、财务管理等核心业务的接口定义与使用说明。文档覆盖以下主题：
- 采购相关：采购订单、采购入库、采购退货
- 销售相关：销售订单、销售出库、销售退货
- 财务相关：收款单、付款单、结算账户
- 报表与导出：Excel 导出接口
- 系统集成：统一请求客户端、鉴权与加密机制、租户隔离

本仓库前端采用统一的请求客户端封装，后端接口通过约定的路径前缀组织（如 /erp/account、/erp/finance-payment 等），便于前后端协作与扩展。

## 项目结构
ERP API 主要位于前端应用的 API 层中，按业务域划分：
- 统一请求客户端：负责请求头注入、鉴权刷新、响应解密、错误处理等
- 业务域 API：finance（收款/付款/账户）、purchase/sale/stock（后续视具体实现补充）

```mermaid
graph TB
subgraph "前端应用"
RC["请求客户端<br/>apps/web-antd/src/api/request.ts"]
IDX["API 导出入口<br/>apps/web-antd/src/api/index.ts"]
subgraph "ERP 业务域"
ACC["账户 API<br/>apps/web-antd/src/api/erp/finance/account/index.ts"]
PAY["付款 API<br/>apps/web-antd/src/api/erp/finance/payment/index.ts"]
REC["收款 API<br/>apps/web-antd/src/api/erp/finance/receipt/index.ts"]
end
end
IDX --> RC
ACC --> RC
PAY --> RC
REC --> RC
```

**图表来源**
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/erp/finance/account/index.ts:1-62](file://apps/web-antd/src/api/erp/finance/account/index.ts#L1-L62)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)

**章节来源**
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

## 核心组件
- 统一请求客户端：负责基础配置、鉴权头注入、租户头注入、GET 缓存控制、请求/响应加解密、统一错误提示等
- ERP 业务 API：以命名空间区分数据模型，提供分页查询、详情查询、新增、修改、删除、导出等标准 CRUD 接口

**章节来源**
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)
- [apps/web-antd/src/api/erp/finance/account/index.ts:1-62](file://apps/web-antd/src/api/erp/finance/account/index.ts#L1-L62)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)

## 架构总览
前端通过统一请求客户端发起 HTTP 请求，后端按业务域提供 RESTful 接口。请求头包含鉴权令牌、语言、租户信息；支持对请求体与响应体进行加解密；响应遵循统一的数据结构（code/data/message）。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant RC as "请求客户端<br/>request.ts"
participant AUTH as "鉴权/刷新<br/>request.ts"
participant API as "ERP 接口<br/>/erp/*"
participant BE as "后端服务"
FE->>RC : 发起请求(携带业务参数)
RC->>AUTH : 注入 Authorization/租户/语言头
RC->>BE : 发送 HTTP 请求
BE-->>RC : 返回响应(含 code/data/message)
RC->>RC : 响应解密/统一错误处理
RC-->>FE : 返回标准化数据
```

**图表来源**
- [apps/web-antd/src/api/request.ts:75-184](file://apps/web-antd/src/api/request.ts#L75-L184)

## 详细组件分析

### 财务模块 API
财务模块包含收款单、付款单与结算账户三类核心接口，均遵循统一的分页查询、详情、新增、修改、批量删除、导出等规范。

```mermaid
classDiagram
class ErpAccountApi_Account {
+number id
+string no
+string remark
+number status
+number sort
+boolean defaultStatus
+string name
}
class ErpFinancePaymentApi_FinancePayment {
+number id
+string no
+number supplierId
+string supplierName
+Date paymentTime
+number totalPrice
+number discountPrice
+number paymentPrice
+number status
+string remark
+string fileUrl
+number accountId
+string accountName
+number financeUserId
+string financeUserName
+string creator
+string creatorName
+FinancePaymentItem[] items
+string bizNo
}
class ErpFinancePaymentApi_FinancePaymentItem {
+number id
+number row_id
+number bizId
+number bizType
+string bizNo
+number totalPrice
+number paidPrice
+number paymentPrice
+string remark
}
class ErpFinanceReceiptApi_FinanceReceipt {
+number id
+string no
+number customerId
+string customerName
+Date receiptTime
+number totalPrice
+number discountPrice
+number receiptPrice
+number status
+string remark
+string fileUrl
+number accountId
+string accountName
+number financeUserId
+string financeUserName
+string creator
+string creatorName
+FinanceReceiptItem[] items
+string bizNo
}
class ErpFinanceReceiptApi_FinanceReceiptItem {
+number id
+number row_id
+number bizId
+number bizType
+string bizNo
+number totalPrice
+number receiptedPrice
+number receiptPrice
+string remark
}
```

**图表来源**
- [apps/web-antd/src/api/erp/finance/account/index.ts:5-16](file://apps/web-antd/src/api/erp/finance/account/index.ts#L5-L16)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:5-41](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L5-L41)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:5-41](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L5-L41)

#### 收款单接口
- 分页查询：GET /erp/finance-receipt/page
- 详情查询：GET /erp/finance-receipt/get?id=...
- 新增收款单：POST /erp/finance-receipt/create
- 修改收款单：PUT /erp/finance-receipt/update
- 更新状态：PUT /erp/finance-receipt/update-status
- 批量删除：DELETE /erp/finance-receipt/delete?ids=...
- 导出 Excel：DOWNLOAD /erp/finance-receipt/export-excel

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant API as "收款单 API"
participant RC as "请求客户端"
participant BE as "后端服务"
UI->>API : 调用分页查询
API->>RC : requestClient.get("/erp/finance-receipt/page", params)
RC->>BE : GET /erp/finance-receipt/page
BE-->>RC : {code, data, message}
RC-->>UI : 返回分页结果
```

**图表来源**
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:43-51](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L43-L51)

**章节来源**
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)

#### 付款单接口
- 分页查询：GET /erp/finance-payment/page
- 详情查询：GET /erp/finance-payment/get?id=...
- 新增付款单：POST /erp/finance-payment/create
- 修改付款单：PUT /erp/finance-payment/update
- 更新状态：PUT /erp/finance-payment/update-status
- 批量删除：DELETE /erp/finance-payment/delete?ids=...
- 导出 Excel：DOWNLOAD /erp/finance-payment/export-excel

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant API as "付款单 API"
participant RC as "请求客户端"
participant BE as "后端服务"
UI->>API : 调用新增付款单
API->>RC : requestClient.post("/erp/finance-payment/create", data)
RC->>BE : POST /erp/finance-payment/create
BE-->>RC : {code, data, message}
RC-->>UI : 返回创建结果
```

**图表来源**
- [apps/web-antd/src/api/erp/finance/payment/index.ts:60-65](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L60-L65)

**章节来源**
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)

#### 结算账户接口
- 分页查询：GET /erp/account/page
- 精简列表：GET /erp/account/simple-list
- 详情查询：GET /erp/account/get?id=...
- 新增账户：POST /erp/account/create
- 修改账户：PUT /erp/account/update
- 更新默认状态：PUT /erp/account/update-default-status
- 删除账户：DELETE /erp/account/delete?id=...
- 导出 Excel：DOWNLOAD /erp/account/export-excel

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant API as "账户 API"
participant RC as "请求客户端"
participant BE as "后端服务"
UI->>API : 调用更新默认状态
API->>RC : requestClient.put("/erp/account/update-default-status", null, {params})
RC->>BE : PUT /erp/account/update-default-status
BE-->>RC : {code, data, message}
RC-->>UI : 返回更新结果
```

**图表来源**
- [apps/web-antd/src/api/erp/finance/account/index.ts:46-51](file://apps/web-antd/src/api/erp/finance/account/index.ts#L46-L51)

**章节来源**
- [apps/web-antd/src/api/erp/finance/account/index.ts:1-62](file://apps/web-antd/src/api/erp/finance/account/index.ts#L1-L62)

### 采购/销售/库存枚举与业务类型
系统通过统一的业务类型枚举标识不同业务单据类型，便于财务结算与对账。

```mermaid
flowchart TD
Start(["开始"]) --> Enum["读取业务类型枚举"]
Enum --> PO["采购订单: 10"]
Enum --> PIN["采购入库: 11"]
Enum --> PRET["采购退货: 12"]
Enum --> SO["销售订单: 20"]
Enum --> SOUT["销售出库: 21"]
Enum --> SRET["销售退货: 22"]
PO --> End(["结束"])
PIN --> End
PRET --> End
SO --> End
SOUT --> End
SRET --> End
```

**图表来源**
- [packages/constants/src/biz-erp-enum.ts:1-9](file://packages/constants/src/biz-erp-enum.ts#L1-L9)

**章节来源**
- [packages/constants/src/biz-erp-enum.ts:1-9](file://packages/constants/src/biz-erp-enum.ts#L1-L9)

## 依赖关系分析
- API 入口导出：通过统一入口导出各业务模块 API
- 请求客户端依赖：各业务 API 仅依赖统一请求客户端，确保一致性
- 数据模型：各业务模块以命名空间定义数据模型，避免命名冲突

```mermaid
graph LR
IDX["apps/web-antd/src/api/index.ts"] --> RC["apps/web-antd/src/api/request.ts"]
ACC["apps/web-antd/src/api/erp/finance/account/index.ts"] --> RC
PAY["apps/web-antd/src/api/erp/finance/payment/index.ts"] --> RC
REC["apps/web-antd/src/api/erp/finance/receipt/index.ts"] --> RC
```

**图表来源**
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/request.ts:3-3](file://apps/web-antd/src/api/request.ts#L3-L3)
- [apps/web-antd/src/api/erp/finance/account/index.ts:3-3](file://apps/web-antd/src/api/erp/finance/account/index.ts#L3-L3)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:3-3](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L3-L3)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:3-3](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L3-L3)

**章节来源**
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/request.ts:3-3](file://apps/web-antd/src/api/request.ts#L3-L3)

## 性能考虑
- GET 请求缓存控制：统一在请求头添加禁用缓存策略，避免浏览器缓存导致数据不一致
- 二进制响应处理：对 blob/arraybuffer 类型响应直接透传，减少不必要的解析开销
- 加解密优化：仅在启用加密时对请求体与响应体进行加解密，避免无谓的 CPU 消耗

**章节来源**
- [apps/web-antd/src/api/request.ts:90-147](file://apps/web-antd/src/api/request.ts#L90-L147)

## 故障排查指南
- 鉴权失败/过期
  - 现象：401 未授权或频繁跳转登录
  - 处理：检查访问令牌与刷新令牌状态；确认刷新逻辑是否成功；必要时手动登出并重新登录
- 响应解密失败
  - 现象：提示响应数据解密失败
  - 处理：确认后端是否正确设置加密响应头；检查本地加密配置；核对响应数据格式
- 导出异常
  - 现象：下载文件为空或非预期格式
  - 处理：确认导出接口返回的是二进制流；检查 responseType 是否为 blob；核对后端导出逻辑

**章节来源**
- [apps/web-antd/src/api/request.ts:159-184](file://apps/web-antd/src/api/request.ts#L159-L184)
- [apps/web-antd/src/api/request.ts:114-147](file://apps/web-antd/src/api/request.ts#L114-L147)

## 结论
本 ERP API 文档基于现有前端实现，梳理了财务模块的核心接口与统一请求客户端能力。建议后续补充采购、销售、库存等模块的具体接口定义，并完善业务流程（如审批、对账、报表）相关的接口说明，以便与后端形成完整的联调闭环。

## 附录
- 统一请求客户端能力概览
  - 请求头：Authorization、Accept-Language、tenant-id、visit-tenant-id
  - 行为：GET 禁用缓存、请求/响应加解密、统一错误提示、鉴权刷新
- 命名规范
  - 接口函数命名：动词+名词（如 getAccountPage、createFinancePayment）
  - 数据模型命名：命名空间+实体名（如 ErpAccountApi.Account）