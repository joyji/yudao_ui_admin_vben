# 产品管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/product/index.ts](file://apps/web-antd/src/api/crm/product/index.ts)
- [apps/web-ele/src/api/crm/product/index.ts](file://apps/web-ele/src/api/crm/product/index.ts)
- [apps/web-antd/src/api/crm/product/category/index.ts](file://apps/web-antd/src/api/crm/product/category/index.ts)
- [apps/web-ele/src/api/crm/product/category/index.ts](file://apps/web-ele/src/api/crm/product/category/index.ts)
- [apps/web-antd/src/api/erp/product/unit/index.ts](file://apps/web-antd/src/api/erp/product/unit/index.ts)
- [apps/web-ele/src/api/erp/product/unit/index.ts](file://apps/web-ele/src/api/erp/product/unit/index.ts)
- [apps/web-antd/src/api/erp/product/product/index.ts](file://apps/web-antd/src/api/erp/product/product/index.ts)
- [apps/web-ele/src/api/erp/product/product/index.ts](file://apps/web-ele/src/api/erp/product/product/index.ts)
- [apps/web-antd/src/views/erp/product/product/data.ts](file://apps/web-antd/src/views/erp/product/product/data.ts)
- [apps/web-ele/src/views/erp/product/product/data.ts](file://apps/web-ele/src/views/erp/product/product/data.ts)
- [apps/web-antd/src/views/erp/product/unit/modules/form.vue](file://apps/web-antd/src/views/erp/product/unit/modules/form.vue)
- [apps/web-ele/src/views/erp/product/unit/modules/form.vue](file://apps/web-ele/src/views/erp/product/unit/modules/form.vue)
- [apps/web-antd/src/views/erp/product/unit/index.vue](file://apps/web-antd/src/views/erp/product/unit/index.vue)
- [apps/web-ele/src/views/erp/product/unit/index.vue](file://apps/web-ele/src/views/erp/product/unit/index.vue)
- [apps/web-antd/src/views/crm/product/index.vue](file://apps/web-antd/src/views/crm/product/index.vue)
- [apps/web-ele/src/views/crm/product/index.vue](file://apps/web-ele/src/views/crm/product/index.vue)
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
本文件面向前端开发者与集成方，系统化梳理“产品管理”相关 API，覆盖以下能力域：
- 产品分类管理：分类层级查询、新增、修改、删除、列表
- 产品信息管理：产品档案的分页、详情、创建、更新、删除、导出
- 计量单位管理：单位的分页、详情、创建、更新、删除、导出、精简列表
- 规格参数与价格体系：在产品表单中支持规格、保质期、重量、采购/销售/最低价等字段
- 基础数据同步：通过“精简列表”接口实现前端缓存与后端数据对齐
- 权限与操作：基于权限点的按钮级控制与二次确认交互

本说明以实际源码为依据，避免臆测，确保接口定义、调用方式与前端使用一致。

## 项目结构
产品管理 API 分布于 CRM 与 ERP 两大业务域，分别对应客户关系与企业资源规划场景下的产品管理需求；同时提供多套 UI 框架适配（Ant Design Vue、Element Plus），便于在不同前端应用中复用。

```mermaid
graph TB
subgraph "CRM 产品"
A1["/api/crm/product/index.ts<br/>产品 CRUD 与导出"]
A2["/api/crm/product/category/index.ts<br/>分类 CRUD 与列表"]
V1["/views/crm/product/index.vue<br/>产品页面与权限控制"]
end
subgraph "ERP 产品"
B1["/api/erp/product/product/index.ts<br/>产品 CRUD 与导出"]
B2["/api/erp/product/unit/index.ts<br/>单位 CRUD 与导出"]
V2["/views/erp/product/product/data.ts<br/>产品表单字段与校验"]
V3["/views/erp/product/unit/modules/form.vue<br/>单位表单与提交"]
V4["/views/erp/product/unit/index.vue<br/>单位列表与权限控制"]
end
A1 --> V1
A2 --> V1
B1 --> V2
B2 --> V3
B2 --> V4
```

图示来源
- [apps/web-antd/src/api/crm/product/index.ts:1-57](file://apps/web-antd/src/api/crm/product/index.ts#L1-L57)
- [apps/web-ele/src/api/crm/product/index.ts:1-57](file://apps/web-ele/src/api/crm/product/index.ts#L1-L57)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-ele/src/api/crm/product/category/index.ts:1-44](file://apps/web-ele/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/erp/product/product/index.ts:1-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-ele/src/api/erp/product/product/index.ts:1-61](file://apps/web-ele/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-antd/src/api/erp/product/unit/index.ts:1-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-ele/src/api/erp/product/unit/index.ts:1-55](file://apps/web-ele/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)
- [apps/web-antd/src/views/erp/product/unit/modules/form.vue:1-39](file://apps/web-antd/src/views/erp/product/unit/modules/form.vue#L1-L39)
- [apps/web-ele/src/views/erp/product/unit/modules/form.vue:1-39](file://apps/web-ele/src/views/erp/product/unit/modules/form.vue#L1-L39)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-ele/src/views/erp/product/unit/index.vue:134-149](file://apps/web-ele/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-ele/src/views/crm/product/index.vue:142-157](file://apps/web-ele/src/views/crm/product/index.vue#L142-L157)

章节来源
- [apps/web-antd/src/api/crm/product/index.ts:1-57](file://apps/web-antd/src/api/crm/product/index.ts#L1-L57)
- [apps/web-ele/src/api/crm/product/index.ts:1-57](file://apps/web-ele/src/api/crm/product/index.ts#L1-L57)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-ele/src/api/crm/product/category/index.ts:1-44](file://apps/web-ele/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/erp/product/product/index.ts:1-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-ele/src/api/erp/product/product/index.ts:1-61](file://apps/web-ele/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-antd/src/api/erp/product/unit/index.ts:1-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-ele/src/api/erp/product/unit/index.ts:1-55](file://apps/web-ele/src/api/erp/product/unit/index.ts#L1-L55)

## 核心组件
- CRM 产品模块
  - 产品：分页查询、精简列表、详情、创建、更新、删除、导出 Excel
  - 产品分类：详情、创建、更新、删除、列表
- ERP 产品模块
  - 产品：分页查询、精简列表、详情、创建、更新、删除、导出 Excel
  - 产品单位：分页查询、精简列表、详情、创建、更新、删除、导出 Excel

章节来源
- [apps/web-antd/src/api/crm/product/index.ts:1-57](file://apps/web-antd/src/api/crm/product/index.ts#L1-L57)
- [apps/web-ele/src/api/crm/product/index.ts:1-57](file://apps/web-ele/src/api/crm/product/index.ts#L1-L57)
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-ele/src/api/crm/product/category/index.ts:1-44](file://apps/web-ele/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-antd/src/api/erp/product/product/index.ts:1-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-ele/src/api/erp/product/product/index.ts:1-61](file://apps/web-ele/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-antd/src/api/erp/product/unit/index.ts:1-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-ele/src/api/erp/product/unit/index.ts:1-55](file://apps/web-ele/src/api/erp/product/unit/index.ts#L1-L55)

## 架构总览
前端通过统一请求客户端调用后端接口，UI 层根据权限点渲染操作按钮，并在删除等危险操作前进行二次确认。产品与单位的表单采用统一 Schema 驱动，保证跨框架一致性。

```mermaid
sequenceDiagram
participant U as "用户"
participant UI as "前端页面"
participant API as "产品/分类/单位 API"
participant S as "后端服务"
U->>UI : 打开产品/分类/单位页面
UI->>API : 发起分页/列表/详情请求
API->>S : 调用后端接口
S-->>API : 返回数据
API-->>UI : 渲染表格/表单
U->>UI : 点击新增/编辑/删除
UI->>API : 提交变更
API->>S : 写入/删除数据
S-->>API : 返回结果
API-->>UI : 刷新列表或提示成功
```

图示来源
- [apps/web-antd/src/api/crm/product/index.ts:21-57](file://apps/web-antd/src/api/crm/product/index.ts#L21-L57)
- [apps/web-ele/src/api/crm/product/index.ts:21-57](file://apps/web-ele/src/api/crm/product/index.ts#L21-L57)
- [apps/web-antd/src/api/crm/product/category/index.ts:12-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L12-L44)
- [apps/web-ele/src/api/crm/product/category/index.ts:12-44](file://apps/web-ele/src/api/crm/product/category/index.ts#L12-L44)
- [apps/web-antd/src/api/erp/product/product/index.ts:25-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L25-L61)
- [apps/web-ele/src/api/erp/product/product/index.ts:25-61](file://apps/web-ele/src/api/erp/product/product/index.ts#L25-L61)
- [apps/web-antd/src/api/erp/product/unit/index.ts:14-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L14-L55)
- [apps/web-ele/src/api/erp/product/unit/index.ts:14-55](file://apps/web-ele/src/api/erp/product/unit/index.ts#L14-L55)

## 详细组件分析

### CRM 产品 API
- 数据模型要点
  - 产品包含：名称、编号、单位、单价、状态、分类、描述、负责人等字段
- 主要接口
  - 分页查询：GET /crm/product/page
  - 精简列表：GET /crm/product/simple-list
  - 详情：GET /crm/product/get?id=...
  - 创建：POST /crm/product/create
  - 更新：PUT /crm/product/update
  - 删除：DELETE /crm/product/delete?id=...
  - 导出 Excel：DOWNLOAD /crm/product/export-excel

```mermaid
sequenceDiagram
participant UI as "CRM 产品页面"
participant API as "CrmProductApi"
participant S as "后端"
UI->>API : getProductPage(params)
API->>S : GET /crm/product/page
S-->>API : PageResult<Product>
API-->>UI : 渲染分页表格
UI->>API : createProduct(data)
API->>S : POST /crm/product/create
S-->>API : 成功/失败
API-->>UI : 刷新列表并提示
```

图示来源
- [apps/web-antd/src/api/crm/product/index.ts:21-57](file://apps/web-antd/src/api/crm/product/index.ts#L21-L57)
- [apps/web-ele/src/api/crm/product/index.ts:21-57](file://apps/web-ele/src/api/crm/product/index.ts#L21-L57)

章节来源
- [apps/web-antd/src/api/crm/product/index.ts:1-57](file://apps/web-antd/src/api/crm/product/index.ts#L1-L57)
- [apps/web-ele/src/api/crm/product/index.ts:1-57](file://apps/web-ele/src/api/crm/product/index.ts#L1-L57)
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-ele/src/views/crm/product/index.vue:142-157](file://apps/web-ele/src/views/crm/product/index.vue#L142-L157)

### CRM 产品分类 API
- 数据模型要点
  - 分类包含：名称、父级 ID
- 主要接口
  - 详情：GET /crm/product-category/get?id=...
  - 创建：POST /crm/product-category/create
  - 更新：PUT /crm/product-category/update
  - 删除：DELETE /crm/product-category/delete?id=...
  - 列表：GET /crm/product-category/list

```mermaid
flowchart TD
Start(["进入分类管理"]) --> List["获取分类列表"]
List --> Detail{"选择分类？"}
Detail --> |是| GetDetail["获取详情"]
Detail --> |否| Oper{"操作？"}
GetDetail --> Oper
Oper --> |新增| Create["POST /crm/product-category/create"]
Oper --> |修改| Update["PUT /crm/product-category/update"]
Oper --> |删除| Delete["DELETE /crm/product-category/delete?id=..."]
Create --> Refresh["刷新列表"]
Update --> Refresh
Delete --> Confirm{"二次确认？"}
Confirm --> |是| Refresh
Confirm --> |否| End(["结束"])
Refresh --> End
```

图示来源
- [apps/web-antd/src/api/crm/product/category/index.ts:12-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L12-L44)
- [apps/web-ele/src/api/crm/product/category/index.ts:12-44](file://apps/web-ele/src/api/crm/product/category/index.ts#L12-L44)

章节来源
- [apps/web-antd/src/api/crm/product/category/index.ts:1-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L1-L44)
- [apps/web-ele/src/api/crm/product/category/index.ts:1-44](file://apps/web-ele/src/api/crm/product/category/index.ts#L1-L44)

### ERP 产品 API
- 数据模型要点
  - 产品包含：名称、条码、分类、单位、状态、规格、备注、保质期、重量、采购/销售/最低价等
- 主要接口
  - 分页查询：GET /erp/product/page
  - 精简列表：GET /erp/product/simple-list
  - 详情：GET /erp/product/get?id=...
  - 创建：POST /erp/product/create
  - 更新：PUT /erp/product/update
  - 删除：DELETE /erp/product/delete?id=...
  - 导出 Excel：DOWNLOAD /erp/product/export-excel

```mermaid
sequenceDiagram
participant UI as "ERP 产品页面"
participant API as "ErpProductApi"
participant S as "后端"
UI->>API : getProductSimpleList()
API->>S : GET /erp/product/simple-list
S-->>API : Product[]
API-->>UI : 下拉/联动数据
UI->>API : getProductPage(params)
API->>S : GET /erp/product/page
S-->>API : PageResult<Product>
API-->>UI : 渲染表格
```

图示来源
- [apps/web-antd/src/api/erp/product/product/index.ts:25-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L25-L61)
- [apps/web-ele/src/api/erp/product/product/index.ts:25-61](file://apps/web-ele/src/api/erp/product/product/index.ts#L25-L61)

章节来源
- [apps/web-antd/src/api/erp/product/product/index.ts:1-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-ele/src/api/erp/product/product/index.ts:1-61](file://apps/web-ele/src/api/erp/product/product/index.ts#L1-L61)
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)

### ERP 产品单位 API
- 数据模型要点
  - 单位包含：名称、状态
- 主要接口
  - 分页查询：GET /erp/product-unit/page
  - 精简列表：GET /erp/product-unit/simple-list
  - 详情：GET /erp/product-unit/get?id=...
  - 创建：POST /erp/product-unit/create
  - 更新：PUT /erp/product-unit/update
  - 删除：DELETE /erp/product-unit/delete?id=...
  - 导出 Excel：DOWNLOAD /erp/product-unit/export-excel

```mermaid
sequenceDiagram
participant F as "单位表单"
participant API as "ErpProductUnitApi"
participant S as "后端"
F->>API : getProductUnitSimpleList()
API->>S : GET /erp/product-unit/simple-list
S-->>API : Unit[]
API-->>F : 绑定下拉选项
F->>API : createProductUnit(data)/updateProductUnit(data)
API->>S : POST/PUT /erp/product-unit/*
S-->>API : 成功/失败
API-->>F : 关闭弹窗并刷新列表
```

图示来源
- [apps/web-antd/src/api/erp/product/unit/index.ts:14-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L14-L55)
- [apps/web-ele/src/api/erp/product/unit/index.ts:14-55](file://apps/web-ele/src/api/erp/product/unit/index.ts#L14-L55)
- [apps/web-antd/src/views/erp/product/unit/modules/form.vue:1-39](file://apps/web-antd/src/views/erp/product/unit/modules/form.vue#L1-L39)
- [apps/web-ele/src/views/erp/product/unit/modules/form.vue:1-39](file://apps/web-ele/src/views/erp/product/unit/modules/form.vue#L1-L39)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-ele/src/views/erp/product/unit/index.vue:134-149](file://apps/web-ele/src/views/erp/product/unit/index.vue#L134-L149)

章节来源
- [apps/web-antd/src/api/erp/product/unit/index.ts:1-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-ele/src/api/erp/product/unit/index.ts:1-55](file://apps/web-ele/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-antd/src/views/erp/product/unit/modules/form.vue:1-39](file://apps/web-antd/src/views/erp/product/unit/modules/form.vue#L1-L39)
- [apps/web-ele/src/views/erp/product/unit/modules/form.vue:1-39](file://apps/web-ele/src/views/erp/product/unit/modules/form.vue#L1-L39)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-ele/src/views/erp/product/unit/index.vue:134-149](file://apps/web-ele/src/views/erp/product/unit/index.vue#L134-L149)

### 表单字段与规格参数
- 产品表单关键字段
  - 分类：树形选择（联动 childrenField）
  - 单位：下拉选择（绑定单位精简列表）
  - 状态：单选/按钮样式
  - 规格：文本输入
  - 保质期天数：数值输入
  - 重量（kg）：数值输入
- 价格体系字段
  - 采购价格、销售价格、最低价格（单位：元）

```mermaid
flowchart TD
Form["产品表单"] --> Category["分类 ApiTreeSelect"]
Form --> Unit["单位 ApiSelect<br/>绑定单位精简列表"]
Form --> Status["状态 RadioGroup"]
Form --> Standard["规格 Input"]
Form --> Expiry["保质期天数 InputNumber"]
Form --> Weight["重量kg InputNumber"]
Form --> Prices["价格字段<br/>采购/销售/最低价"]
```

图示来源
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)

章节来源
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)

### 权限与操作流程
- 权限点
  - CRM：产品删除权限点为 crm:product:delete
  - ERP：单位删除权限点为 erp:product-unit:delete
- 操作流程
  - 列表页按钮按权限显示
  - 删除操作前弹出二次确认对话框
  - 成功后刷新列表并提示

```mermaid
flowchart TD
Enter["进入列表页"] --> CheckAuth{"是否具备权限？"}
CheckAuth --> |是| ShowBtn["显示删除按钮"]
CheckAuth --> |否| HideBtn["隐藏删除按钮"]
ShowBtn --> ClickDel["点击删除"]
ClickDel --> Confirm{"二次确认？"}
Confirm --> |是| CallAPI["调用删除接口"]
Confirm --> |否| End["结束"]
CallAPI --> Success{"成功？"}
Success --> |是| Toast["提示成功并刷新"]
Success --> |否| Error["提示错误"]
Toast --> End
Error --> End
```

图示来源
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-ele/src/views/crm/product/index.vue:142-157](file://apps/web-ele/src/views/crm/product/index.vue#L142-L157)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-ele/src/views/erp/product/unit/index.vue:134-149](file://apps/web-ele/src/views/erp/product/unit/index.vue#L134-L149)

章节来源
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-ele/src/views/crm/product/index.vue:142-157](file://apps/web-ele/src/views/crm/product/index.vue#L142-L157)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-ele/src/views/erp/product/unit/index.vue:134-149](file://apps/web-ele/src/views/erp/product/unit/index.vue#L134-L149)

## 依赖关系分析
- API 层
  - CRM 产品与分类：独立接口集合，分别服务于 CRM 场景
  - ERP 产品与单位：独立接口集合，服务于 ERP 场景
- UI 层
  - 产品表单依赖单位精简列表进行联动
  - 分类树形选择依赖分类列表作为数据源
- 权限层
  - 列表按钮与删除动作受权限点控制

```mermaid
graph LR
UI_Form["产品表单"] --> UnitAPI["单位精简列表 API"]
UI_Tree["分类树"] --> CatAPI["分类列表 API"]
UI_List["列表页"] --> DelPerm["删除权限点"]
UI_List --> DelAPI["删除接口"]
```

图示来源
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)
- [apps/web-antd/src/api/erp/product/unit/index.ts:22-27](file://apps/web-antd/src/api/erp/product/unit/index.ts#L22-L27)
- [apps/web-antd/src/api/crm/product/category/index.ts:39-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L39-L44)
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)

章节来源
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)
- [apps/web-antd/src/api/erp/product/unit/index.ts:22-27](file://apps/web-antd/src/api/erp/product/unit/index.ts#L22-L27)
- [apps/web-antd/src/api/crm/product/category/index.ts:39-44](file://apps/web-antd/src/api/crm/product/category/index.ts#L39-L44)
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)

## 性能考虑
- 使用“精简列表”接口作为联动数据源，减少传输体积与解析成本
- 分页查询配合筛选条件，避免一次性加载全量数据
- 导出 Excel 采用下载方式，避免阻塞主线程
- 表单字段按需渲染，减少不必要的组件初始化

## 故障排查指南
- 删除失败
  - 检查权限点是否正确配置（CRM: crm:product:delete；ERP: erp:product-unit:delete）
  - 确认二次确认弹窗已触发并返回成功
- 单位/分类下拉为空
  - 确认精简列表接口已调用且返回非空数组
  - 检查树形选择的 childrenField 是否与后端返回结构一致
- 表单提交报错
  - 校验规则：分类、单位、状态必填；数值类字段范围合理
  - 查看网络面板中的请求体与响应状态码

章节来源
- [apps/web-antd/src/views/crm/product/index.vue:142-157](file://apps/web-antd/src/views/crm/product/index.vue#L142-L157)
- [apps/web-ele/src/views/crm/product/index.vue:142-157](file://apps/web-ele/src/views/crm/product/index.vue#L142-L157)
- [apps/web-antd/src/views/erp/product/unit/index.vue:134-149](file://apps/web-antd/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-ele/src/views/erp/product/unit/index.vue:134-149](file://apps/web-ele/src/views/erp/product/unit/index.vue#L134-L149)
- [apps/web-antd/src/views/erp/product/product/data.ts:51-106](file://apps/web-antd/src/views/erp/product/product/data.ts#L51-L106)
- [apps/web-ele/src/views/erp/product/product/data.ts:51-104](file://apps/web-ele/src/views/erp/product/product/data.ts#L51-L104)

## 结论
本产品管理 API 以清晰的领域划分（CRM/ERP）、稳定的接口契约与完善的权限控制，满足产品分类、产品档案、计量单位等核心业务诉求。通过精简列表与分页查询的组合，兼顾易用性与性能；表单 Schema 的统一设计，降低跨框架迁移成本。建议在集成时优先使用精简列表进行联动，严格遵循权限点配置，并结合导出能力完成批量数据治理。

## 附录
- 常用接口一览
  - CRM 产品：分页、详情、创建、更新、删除、导出
  - CRM 分类：详情、创建、更新、删除、列表
  - ERP 产品：分页、详情、创建、更新、删除、导出、精简列表
  - ERP 单位：分页、详情、创建、更新、删除、导出、精简列表