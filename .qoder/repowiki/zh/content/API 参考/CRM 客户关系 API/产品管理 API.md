# 产品管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/crm/product/category/index.ts](file://apps/web-antd/src/api/crm/product/category/index.ts)
- [apps/web-antd/src/api/crm/business/index.ts](file://apps/web-antd/src/api/crm/business/index.ts)
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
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
本文件为 CRM 业务中“产品管理”相关 API 的权威说明，覆盖产品分类、产品基础信息、产品与商机/合同的关联关系、产品配置与报价流程等关键能力。文档以接口定义、参数说明、调用流程与集成建议为主，帮助前后端协同开发与集成测试。

## 项目结构
- 产品分类 API：位于 CRM 模块下，提供产品分类的增删改查与列表查询。
- 产品与商机关联：通过商机模块中的产品明细结构实现产品在商机中的引用与报价。
- 产品与客户关联：通过客户模块的接口体现客户维度下的产品相关操作入口。
- 请求客户端：统一的请求封装与拦截器，负责鉴权、加密、响应格式化与错误处理。

```mermaid
graph TB
subgraph "前端 API 层"
REQ["请求客户端<br/>apps/web-antd/src/api/request.ts"]
CAT["产品分类 API<br/>apps/web-antd/src/api/crm/product/category/index.ts"]
BUS["商机 API<br/>apps/web-antd/src/api/crm/business/index.ts"]
CUS["客户 API<br/>apps/web-antd/src/api/crm/customer/index.ts"]
end
subgraph "后端服务层"
API["CRM 产品分类服务接口"]
CRM_BUS["CRM 商机服务接口"]
CRM_CUS["CRM 客户服务接口"]
end
CAT --> API
BUS --> CRM_BUS
CUS --> CRM_CUS
REQ --> CAT
REQ --> BUS
REQ --> CUS
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

## 核心组件
- 请求客户端：负责统一注入鉴权头、租户头、加密/解密、响应格式化与错误提示。
- 产品分类 API：提供产品分类的新增、修改、删除、详情查询与列表查询。
- 商机 API：提供商机的分页、详情、新增、修改、删除、导出、状态变更、转移等；其中商机对象包含产品明细字段，用于产品与商机的关联。
- 客户 API：提供客户管理相关接口，便于从客户视角发起产品相关操作或查询。

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

## 架构总览
产品管理在前端通过统一请求客户端访问后端服务，产品分类由独立模块提供 CRUD 能力；产品与商机的关联通过商机对象中的产品明细字段实现；产品与客户的关联通过客户模块的接口实现。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant REQ as "请求客户端"
participant CAT as "产品分类 API"
participant BUS as "商机 API"
participant CUS as "客户 API"
FE->>REQ : 发起请求
REQ->>REQ : 注入鉴权/租户/加密头
REQ->>CAT : 产品分类 CRUD 请求
CAT-->>REQ : 返回数据
REQ->>BUS : 商机 CRUD/导出/状态变更
BUS-->>REQ : 返回数据
REQ->>CUS : 客户 CRUD/转移/导入
CUS-->>REQ : 返回数据
REQ-->>FE : 统一响应格式化
```

图表来源
- [apps/web-antd/src/api/request.ts:74-112](file://apps/web-antd/src/api/request.ts#L74-L112)
- [apps/web-antd/src/api/crm/product/category/index.ts:12-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L12-L44)
- [apps/web-antd/src/api/crm/business/index.ts:60-129](file://apps/web-antd/src/api/crm/business/index.ts#L60-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:49-155](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L155)

## 详细组件分析

### 产品分类 API
- 接口目标：提供产品分类的增删改查与列表查询，支撑产品目录管理。
- 关键接口
  - 查询产品分类详情：GET /crm/product-category/get
  - 新增产品分类：POST /crm/product-category/create
  - 修改产品分类：PUT /crm/product-category/update
  - 删除产品分类：DELETE /crm/product-category/delete
  - 产品分类列表：GET /crm/product-category/list

- 数据模型（产品分类）
  - 字段：id、name、parentId
  - 说明：支持树形结构的父子关系，parentId=0 表示根节点

- 典型调用流程
  - 新增/修改：构造分类对象，调用对应接口完成持久化
  - 列表查询：可传入筛选参数获取树形或扁平列表
  - 删除：按 id 删除，注意级联影响

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant REQ as "请求客户端"
participant API as "产品分类服务"
FE->>REQ : createProductCategory(data)
REQ->>API : POST /crm/product-category/create
API-->>REQ : { code, data }
REQ-->>FE : Promise.resolve(data)
FE->>REQ : getProductCategoryList(params)
REQ->>API : GET /crm/product-category/list
API-->>REQ : { code, data : ProductCategory[] }
REQ-->>FE : Promise.resolve(data)
```

图表来源
- [apps/web-antd/src/api/crm/product/category/index.ts:12-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L12-L44)

章节来源
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)

### 商机与产品关联 API
- 接口目标：支撑产品在商机中的引用、报价与统计。
- 关键接口
  - 商机分页列表：GET /crm/business/page
  - 商机详情：GET /crm/business/get
  - 新增/修改/删除商机：POST/PUT/DELETE /crm/business/{create|update|delete}
  - 商机导出：GET /crm/business/export-excel
  - 商机状态变更：PUT /crm/business/update-status
  - 商机转移：PUT /crm/business/transfer

- 数据模型（商机与产品）
  - 商机对象 Business：包含产品数组 BusinessProduct[]
  - 产品明细 BusinessProduct：包含 productId、productName、productNo、productUnit、productPrice、businessPrice、count、totalPrice 等字段
  - 说明：产品价格与数量在商机中可独立报价，便于生成报价单与合同

- 典型调用流程
  - 新建/编辑商机时，填充 BusinessProduct[] 完成产品配置与报价
  - 导出商机时，后端按业务规则输出包含产品明细的报表
  - 状态变更与转移用于业务流程推进与权限管理

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant REQ as "请求客户端"
participant BUS as "商机服务"
participant CAT as "产品分类服务"
FE->>REQ : getBusinessPage(params)
REQ->>BUS : GET /crm/business/page
BUS-->>REQ : { code, data : PageResult<Business> }
REQ-->>FE : Promise.resolve(data)
FE->>REQ : getBusiness(id)
REQ->>BUS : GET /crm/business/get
BUS-->>REQ : { code, data : Business }
REQ-->>FE : Promise.resolve(data)
FE->>REQ : updateBusinessStatus({id,statusId})
REQ->>BUS : PUT /crm/business/update-status
BUS-->>REQ : { code, data }
REQ-->>FE : Promise.resolve(data)
FE->>REQ : getProductCategoryList()
REQ->>CAT : GET /crm/product-category/list
CAT-->>REQ : { code, data }
REQ-->>FE : Promise.resolve(data)
```

图表来源
- [apps/web-antd/src/api/crm/business/index.ts:60-129](file://apps/web-antd/src/api/crm/business/index.ts#L60-L129)
- [apps/web-antd/src/api/crm/product/category/index.ts:38-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L38-L44)

章节来源
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)

### 客户与产品关联 API
- 接口目标：支撑从客户维度发起产品相关操作，如查询、导入、转移等。
- 关键接口
  - 客户分页列表：GET /crm/customer/page
  - 客户详情：GET /crm/customer/get
  - 新增/修改/删除客户：POST/PUT/DELETE /crm/customer/{create|update|delete}
  - 客户导出：GET /crm/customer/export-excel
  - 客户导入模板下载：GET /crm/customer/get-import-template
  - 客户导入：POST /crm/customer/import
  - 客户转移：PUT /crm/customer/transfer
  - 客户锁定/解锁：PUT /crm/customer/lock
  - 公海客户领取/分配/放入公海：PUT /crm/customer/{receive|distribute|put-pool}

- 典型调用流程
  - 通过客户导入模板导入客户数据，后续在商机中引用其购买的产品
  - 客户转移与锁定用于权限与合规管理
  - 公海相关接口用于客户资源的回收与再分配

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant REQ as "请求客户端"
participant CUS as "客户服务"
FE->>REQ : importCustomerTemplate()
REQ->>CUS : GET /crm/customer/get-import-template
CUS-->>REQ : { code, data : Blob }
REQ-->>FE : Promise.resolve(blob)
FE->>REQ : importCustomer(req)
REQ->>CUS : POST /crm/customer/import
CUS-->>REQ : { code, data }
REQ-->>FE : Promise.resolve(data)
FE->>REQ : transferCustomer({ids,ownerUserId})
REQ->>CUS : PUT /crm/customer/transfer
CUS-->>REQ : { code, data }
REQ-->>FE : Promise.resolve(data)
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:84-119](file://apps/web-antd/src/api/crm/customer/index.ts#L84-L119)

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

### 请求客户端与拦截器
- 统一请求头
  - Authorization：Bearer Token
  - Accept-Language：语言
  - tenant-id / visit-tenant-id：多租户标识
- 请求加密
  - 支持对请求体进行加密，并设置加密头
- 响应解密
  - 对响应体进行解密处理
- 响应格式化
  - 默认响应格式：{ code, data }，成功码为 0
- 认证与刷新
  - 401 时触发重新认证或刷新 Token 流程
- 错误处理
  - 通用错误提示，支持根据后端返回字段定制提示

```mermaid
flowchart TD
Start(["请求发起"]) --> AddHeaders["注入鉴权/租户/语言头"]
AddHeaders --> EncryptReq{"是否加密请求?"}
EncryptReq --> |是| DoEncrypt["加密请求体并设置加密头"]
EncryptReq --> |否| SendReq["发送请求"]
DoEncrypt --> SendReq
SendReq --> Resp["接收响应"]
Resp --> DecryptResp{"是否加密响应?"}
DecryptResp --> |是| DoDecrypt["解密响应体"]
DecryptResp --> |否| FormatResp["格式化响应"]
DoDecrypt --> FormatResp
FormatResp --> AuthCheck{"是否需要刷新Token?"}
AuthCheck --> |是| Refresh["刷新Token并重试"]
AuthCheck --> |否| ErrorCheck{"是否错误?"}
Refresh --> ErrorCheck
ErrorCheck --> |是| ShowMsg["显示错误提示"]
ErrorCheck --> |否| Done(["返回数据"])
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 依赖分析
- 组件耦合
  - 产品分类 API 与请求客户端强耦合，依赖统一的请求封装
  - 商机 API 与产品分类 API 在数据层面存在间接耦合（商机引用产品分类）
  - 客户 API 与商机 API 在业务层面存在间接耦合（客户与商机关联）
- 外部依赖
  - 后端服务接口：/crm/product-category/*、/crm/business/*、/crm/customer/*
  - 多租户与鉴权：通过请求头传递 tenant-id/visit-tenant-id 与 Authorization
- 循环依赖
  - 当前文件间无循环依赖，职责清晰

```mermaid
graph LR
REQ["请求客户端"] --> CAT["产品分类 API"]
REQ --> BUS["商机 API"]
REQ --> CUS["客户 API"]
CAT --> API["后端产品分类服务"]
BUS --> CRM_BUS["后端商机服务"]
CUS --> CRM_CUS["后端客户服务"]
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

## 性能考虑
- 请求缓存控制：GET 请求默认添加防缓存头，避免浏览器缓存导致的数据陈旧
- 加密开销：仅在需要加密的场景启用，避免不必要的加解密成本
- 分页查询：优先使用分页接口，减少一次性传输数据量
- 批量操作：在导入/导出等场景，尽量采用批量接口，降低网络往返次数

## 故障排查指南
- 401 未授权
  - 触发重新认证或刷新 Token 流程，检查刷新接口返回值
- 响应解密失败
  - 检查响应头中的加密标识与后端加密策略是否一致
- 错误提示
  - 通用错误拦截器会读取后端返回的 error/message/msg 字段进行提示，若为空则按状态码提示

章节来源
- [apps/web-antd/src/api/request.ts:169-184](file://apps/web-antd/src/api/request.ts#L169-L184)

## 结论
本文档梳理了 CRM 产品管理相关的 API，包括产品分类、产品与商机的关联、产品与客户的关联以及统一请求客户端的能力。通过清晰的接口定义与调用流程，可快速完成产品目录管理、产品配置与报价、商机与合同集成等业务场景。

## 附录
- 术语
  - 产品分类：用于组织产品目录的树形结构
  - 商机：销售过程中的潜在交易机会，包含产品明细与报价
  - 客户：销售对象，与商机存在业务关联
- 最佳实践
  - 在新增/修改产品分类时，确保 parentId 正确指向父节点
  - 在商机中维护产品明细时，保持产品单价、数量与总价一致性
  - 使用分页查询与条件筛选，提升查询性能
  - 对敏感数据使用加密请求头，确保传输安全