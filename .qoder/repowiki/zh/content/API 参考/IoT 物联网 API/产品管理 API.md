# 产品管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/iot/product/product/index.ts](file://apps/web-antd/src/api/iot/product/product/index.ts)
- [apps/web-antd/src/api/iot/product/category/index.ts](file://apps/web-antd/src/api/iot/product/category/index.ts)
- [apps/web-antd/src/api/crm/product/index.ts](file://apps/web-antd/src/api/crm/product/index.ts)
- [apps/web-antd/src/api/erp/product/product/index.ts](file://apps/web-antd/src/api/erp/product/product/index.ts)
- [apps/web-antd/src/api/erp/product/category/index.ts](file://apps/web-antd/src/api/erp/product/category/index.ts)
- [apps/web-antd/src/api/erp/product/unit/index.ts](file://apps/web-antd/src/api/erp/product/unit/index.ts)
- [apps/web-antd/src/api/mall/product/spu/index.ts](file://apps/web-antd/src/api/mall/product/spu/index.ts)
- [apps/web-antd/src/api/mall/product/property/index.ts](file://apps/web-antd/src/api/mall/product/property/index.ts)
- [apps/web-antd/src/api/mall/product/brand/index.ts](file://apps/web-antd/src/api/mall/product/brand/index.ts)
- [apps/web-antd/src/views/mall/product/spu/data.ts](file://apps/web-antd/src/views/mall/product/spu/data.ts)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件面向产品管理 API 的使用与集成，覆盖以下业务域与能力：
- 物联网产品线管理：产品分类、产品定义、产品配置、产品版本控制（通过状态与关键标识）、设备接入协议与序列化类型等
- CRM 产品：产品基础信息、状态、所有者、分类等
- ERP 产品：产品条码、规格、单位、价格体系、有效期、重量体积等
- 商城 SPU/SKU/属性：商品 SPU 定义、SKU 组合、属性与属性值、品牌与分类联动
- 产品标准化与配置管理：统一的分页查询、详情获取、新增/修改/删除、导出、状态切换等

目标是为前端与后端提供一致的接口契约说明，便于快速集成与扩展。

## 项目结构
产品管理 API 在多业务模块中分布如下：
- 物联网（IOT）：产品与产品分类 API
- 客户关系管理（CRM）：产品 API
- 企业资源计划（ERP）：产品、产品分类、产品单位 API
- 商城（MALL）：SPU、属性、品牌 API

```mermaid
graph TB
subgraph "物联网(IOT)"
IOTP["产品 API<br/>/iot/product/*"]
IOTC["产品分类 API<br/>/iot/product-category/*"]
end
subgraph "客户关系管理(CRM)"
CRMP["产品 API<br/>/crm/product/*"]
end
subgraph "企业资源计划(ERP)"
ERPP["产品 API<br/>/erp/product/*"]
ERPC["产品分类 API<br/>/erp/product-category/*"]
ERPU["产品单位 API<br/>/erp/product-unit/*"]
end
subgraph "商城(MALL)"
MALLSPU["SPU API<br/>/product/spu/*"]
MALLPROP["属性 API<br/>/product/property/*"]
MALLBRAND["品牌 API<br/>/product/brand/*"]
end
IOTP --> IOTC
ERPP --> ERPC
ERPP --> ERPU
MALLSPU --> MALLPROP
MALLSPU --> MALLBRAND
```

图表来源
- [apps/web-antd/src/api/iot/product/product/index.ts:50-105](file://apps/web-antd/src/api/iot/product/product/index.ts#L50-L105)
- [apps/web-antd/src/api/iot/product/category/index.ts:18-57](file://apps/web-antd/src/api/iot/product/category/index.ts#L18-L57)
- [apps/web-antd/src/api/crm/product/index.ts:21-57](file://apps/web-antd/src/api/crm/product/index.ts#L21-L57)
- [apps/web-antd/src/api/erp/product/product/index.ts:25-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L25-L61)
- [apps/web-antd/src/api/erp/product/category/index.ts:16-62](file://apps/web-antd/src/api/erp/product/category/index.ts#L16-L62)
- [apps/web-antd/src/api/erp/product/unit/index.ts:14-54](file://apps/web-antd/src/api/erp/product/unit/index.ts#L14-L54)
- [apps/web-antd/src/api/mall/product/spu/index.ts:72-122](file://apps/web-antd/src/api/mall/product/spu/index.ts#L72-L122)
- [apps/web-antd/src/api/mall/product/property/index.ts:22-97](file://apps/web-antd/src/api/mall/product/property/index.ts#L22-L97)
- [apps/web-antd/src/api/mall/product/brand/index.ts:17-52](file://apps/web-antd/src/api/mall/product/brand/index.ts#L17-L52)

章节来源
- [apps/web-antd/src/api/iot/product/product/index.ts:1-106](file://apps/web-antd/src/api/iot/product/product/index.ts#L1-L106)
- [apps/web-antd/src/api/iot/product/category/index.ts:1-58](file://apps/web-antd/src/api/iot/product/category/index.ts#L1-L58)
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)
- [apps/web-antd/src/api/erp/product/product/index.ts:1-62](file://apps/web-antd/src/api/erp/product/product/index.ts#L1-L62)
- [apps/web-antd/src/api/erp/product/category/index.ts:1-63](file://apps/web-antd/src/api/erp/product/category/index.ts#L1-L63)
- [apps/web-antd/src/api/erp/product/unit/index.ts:1-55](file://apps/web-antd/src/api/erp/product/unit/index.ts#L1-L55)
- [apps/web-antd/src/api/mall/product/spu/index.ts:1-123](file://apps/web-antd/src/api/mall/product/spu/index.ts#L1-L123)
- [apps/web-antd/src/api/mall/product/property/index.ts:1-98](file://apps/web-antd/src/api/mall/product/property/index.ts#L1-L98)
- [apps/web-antd/src/api/mall/product/brand/index.ts:1-53](file://apps/web-antd/src/api/mall/product/brand/index.ts#L1-L53)

## 核心组件
- 物联网产品 API：提供分页查询、详情、新增、修改、删除、导出、状态更新、精简列表、按标识查询等能力
- 物联网产品分类 API：提供分页查询、详情、新增、修改、删除、精简列表
- CRM 产品 API：提供分页查询、精简列表、详情、新增、修改、删除、导出
- ERP 产品 API：提供分页查询、精简列表、详情、新增、修改、删除、导出
- ERP 产品分类 API：提供列表、精简列表、详情、新增、修改、删除、导出
- ERP 产品单位 API：提供分页查询、精简列表、详情、新增、修改、删除、导出
- 商城 SPU API：提供分页查询、状态更新、详情、新增、修改、删除、导出、精简列表
- 商城属性 API：提供属性项与属性值的 CRUD、分页、精简列表
- 商城品牌 API：提供品牌 CRUD、分页、精简列表

章节来源
- [apps/web-antd/src/api/iot/product/product/index.ts:50-105](file://apps/web-antd/src/api/iot/product/product/index.ts#L50-L105)
- [apps/web-antd/src/api/iot/product/category/index.ts:18-57](file://apps/web-antd/src/api/iot/product/category/index.ts#L18-L57)
- [apps/web-antd/src/api/crm/product/index.ts:21-57](file://apps/web-antd/src/api/crm/product/index.ts#L21-L57)
- [apps/web-antd/src/api/erp/product/product/index.ts:25-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L25-L61)
- [apps/web-antd/src/api/erp/product/category/index.ts:16-62](file://apps/web-antd/src/api/erp/product/category/index.ts#L16-L62)
- [apps/web-antd/src/api/erp/product/unit/index.ts:14-54](file://apps/web-antd/src/api/erp/product/unit/index.ts#L14-L54)
- [apps/web-antd/src/api/mall/product/spu/index.ts:72-122](file://apps/web-antd/src/api/mall/product/spu/index.ts#L72-L122)
- [apps/web-antd/src/api/mall/product/property/index.ts:22-97](file://apps/web-antd/src/api/mall/product/property/index.ts#L22-L97)
- [apps/web-antd/src/api/mall/product/brand/index.ts:17-52](file://apps/web-antd/src/api/mall/product/brand/index.ts#L17-L52)

## 架构总览
产品管理 API 采用模块化组织，每个模块提供一组标准的 REST 接口，遵循统一的命名与参数约定：
- 分页查询：GET /module/resource/page（支持分页参数）
- 精简列表：GET /module/resource/simple-list 或 /module/resource/list-all-simple
- 详情：GET /module/resource/get?id=...
- 新增：POST /module/resource/create
- 修改：PUT /module/resource/update
- 删除：DELETE /module/resource/delete?id=...
- 导出：DOWNLOAD /module/resource/export-excel（参数随接口而定）
- 状态更新：PUT /module/resource/update-status（部分模块）

```mermaid
sequenceDiagram
participant FE as "前端"
participant API as "产品管理 API"
participant SPU as "SPU 接口"
participant PROP as "属性接口"
participant BRAND as "品牌接口"
FE->>SPU : GET /product/spu/page(params)
SPU-->>FE : PageResult<SPU[]>
FE->>SPU : GET /product/spu/get-detail?id=...
SPU-->>FE : SPU
FE->>SPU : POST /product/spu/create(data)
SPU-->>FE : SPU
FE->>SPU : PUT /product/spu/update(data)
SPU-->>FE : SPU
FE->>SPU : DELETE /product/spu/delete?id=...
SPU-->>FE : OK
FE->>SPU : PUT /product/spu/update-status(req)
SPU-->>FE : OK
FE->>PROP : CRUD 属性/属性值
FE->>BRAND : CRUD 品牌
```

图表来源
- [apps/web-antd/src/api/mall/product/spu/index.ts:72-122](file://apps/web-antd/src/api/mall/product/spu/index.ts#L72-L122)
- [apps/web-antd/src/api/mall/product/property/index.ts:22-97](file://apps/web-antd/src/api/mall/product/property/index.ts#L22-L97)
- [apps/web-antd/src/api/mall/product/brand/index.ts:17-52](file://apps/web-antd/src/api/mall/product/brand/index.ts#L17-L52)

## 详细组件分析

### 物联网产品 API
- 数据模型要点：产品编号、名称、标识、密钥、协议类型与编号、分类、图标/图片、描述、状态、设备类型、联网方式、序列化类型、数据格式、认证方式、动态注册开关、设备数量、创建时间等
- 关键接口：
  - 分页查询：GET /iot/product/page
  - 详情：GET /iot/product/get?id=...
  - 新增：POST /iot/product/create
  - 修改：PUT /iot/product/update
  - 删除：DELETE /iot/product/delete?id=...
  - 导出：DOWNLOAD /iot/product/export-excel
  - 状态更新：PUT /iot/product/update-status?id=&status=
  - 精简列表：GET /iot/product/simple-list（可带设备类型筛选）
  - 按标识查询：GET /iot/product/get-by-key

```mermaid
sequenceDiagram
participant FE as "前端"
participant IOT as "IOT 产品接口"
FE->>IOT : GET /iot/product/page(params)
IOT-->>FE : PageResult<Product[]>
FE->>IOT : GET /iot/product/get-by-key?productKey=...
IOT-->>FE : Product
FE->>IOT : PUT /iot/product/update-status?id=...&status=...
IOT-->>FE : OK
```

图表来源
- [apps/web-antd/src/api/iot/product/product/index.ts:50-105](file://apps/web-antd/src/api/iot/product/product/index.ts#L50-L105)

章节来源
- [apps/web-antd/src/api/iot/product/product/index.ts:5-29](file://apps/web-antd/src/api/iot/product/product/index.ts#L5-L29)
- [apps/web-antd/src/api/iot/product/product/index.ts:50-105](file://apps/web-antd/src/api/iot/product/product/index.ts#L50-L105)

### 物联网产品分类 API
- 数据模型要点：分类 ID、名称、父级 ID、排序、状态、描述、创建时间
- 关键接口：
  - 分页查询：GET /iot/product-category/page
  - 详情：GET /iot/product-category/get?id=...
  - 新增：POST /iot/product-category/create
  - 修改：PUT /iot/product-category/update
  - 删除：DELETE /iot/product-category/delete?id=...
  - 精简列表：GET /iot/product-category/simple-list

```mermaid
flowchart TD
Start(["调用产品分类接口"]) --> List["GET /iot/product-category/page(params)"]
List --> Detail["GET /iot/product-category/get?id=..."]
Detail --> Create["POST /iot/product-category/create(data)"]
Create --> Update["PUT /iot/product-category/update(data)"]
Update --> Delete["DELETE /iot/product-category/delete?id=..."]
Delete --> Simple["GET /iot/product-category/simple-list"]
Simple --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/iot/product/category/index.ts:18-57](file://apps/web-antd/src/api/iot/product/category/index.ts#L18-L57)

章节来源
- [apps/web-antd/src/api/iot/product/category/index.ts:5-16](file://apps/web-antd/src/api/iot/product/category/index.ts#L5-L16)
- [apps/web-antd/src/api/iot/product/category/index.ts:18-57](file://apps/web-antd/src/api/iot/product/category/index.ts#L18-L57)

### CRM 产品 API
- 数据模型要点：产品编号、名称、编号、单位、单价、状态、分类、描述、所有者用户 ID
- 关键接口：
  - 分页查询：GET /crm/product/page
  - 精简列表：GET /crm/product/simple-list
  - 详情：GET /crm/product/get?id=...
  - 新增：POST /crm/product/create
  - 修改：PUT /crm/product/update
  - 删除：DELETE /crm/product/delete?id=...
  - 导出：DOWNLOAD /crm/product/export-excel

章节来源
- [apps/web-antd/src/api/crm/product/index.ts:5-19](file://apps/web-antd/src/api/crm/product/index.ts#L5-L19)
- [apps/web-antd/src/api/crm/product/index.ts:21-57](file://apps/web-antd/src/api/crm/product/index.ts#L21-L57)

### ERP 产品 API
- 数据模型要点：产品编号、名称、条码、分类、单位、状态、规格、备注、保质期、重量、采购/销售/最低价格
- 关键接口：
  - 分页查询：GET /erp/product/page
  - 精简列表：GET /erp/product/simple-list
  - 详情：GET /erp/product/get?id=...
  - 新增：POST /erp/product/create
  - 修改：PUT /erp/product/update
  - 删除：DELETE /erp/product/delete?id=...
  - 导出：DOWNLOAD /erp/product/export-excel

章节来源
- [apps/web-antd/src/api/erp/product/product/index.ts:5-23](file://apps/web-antd/src/api/erp/product/product/index.ts#L5-L23)
- [apps/web-antd/src/api/erp/product/product/index.ts:25-61](file://apps/web-antd/src/api/erp/product/product/index.ts#L25-L61)

### ERP 产品分类 API
- 数据模型要点：分类编号、父分类编号、名称、编码、排序、状态、子分类
- 关键接口：
  - 列表：GET /erp/product-category/list
  - 精简列表：GET /erp/product-category/simple-list
  - 详情：GET /erp/product-category/get?id=...
  - 新增：POST /erp/product-category/create
  - 修改：PUT /erp/product-category/update
  - 删除：DELETE /erp/product-category/delete?id=...
  - 导出：DOWNLOAD /erp/product-category/export-excel

章节来源
- [apps/web-antd/src/api/erp/product/category/index.ts:3-14](file://apps/web-antd/src/api/erp/product/category/index.ts#L3-L14)
- [apps/web-antd/src/api/erp/product/category/index.ts:16-62](file://apps/web-antd/src/api/erp/product/category/index.ts#L16-L62)

### ERP 产品单位 API
- 数据模型要点：单位编号、名称、状态
- 关键接口：
  - 分页查询：GET /erp/product-unit/page
  - 精简列表：GET /erp/product-unit/simple-list
  - 详情：GET /erp/product-unit/get?id=...
  - 新增：POST /erp/product-unit/create
  - 修改：PUT /erp/product-unit/update
  - 删除：DELETE /erp/product-unit/delete?id=...
  - 导出：DOWNLOAD /erp/product-unit/export-excel

章节来源
- [apps/web-antd/src/api/erp/product/unit/index.ts:5-12](file://apps/web-antd/src/api/erp/product/unit/index.ts#L5-L12)
- [apps/web-antd/src/api/erp/product/unit/index.ts:14-54](file://apps/web-antd/src/api/erp/product/unit/index.ts#L14-L54)

### 商城 SPU API
- 数据模型要点：SPU 基础信息、SKU 数组、属性数组、配送方式、运费模板、品牌、规格类型、分销类型、价格、库存、销量、浏览量、状态、排序等；SKU 包含价格、成本、条码、图片、库存、重量、体积、佣金等
- 关键接口：
  - 分页查询：GET /product/spu/page
  - tabs 计数：GET /product/spu/get-count
  - 新增：POST /product/spu/create
  - 修改：PUT /product/spu/update
  - 状态更新：PUT /product/spu/update-status
  - 详情：GET /product/spu/get-detail?id=...
  - 批量详情：GET /product/spu/list?spuIds=...
  - 删除：DELETE /product/spu/delete?id=...
  - 导出：DOWNLOAD /product/spu/export-excel
  - 精简列表：GET /product/spu/list-all-simple

```mermaid
classDiagram
class Spu {
+number id
+string name
+number categoryId
+string picUrl
+boolean specType
+number[] deliveryTypes
+number deliveryTemplateId
+number brandId
+Sku[] skus
+number status
+number price
+number stock
}
class Sku {
+number id
+number spuId
+Property[] properties
+number|string price
+number stock
+number weight
+number volume
}
class Property {
+number propertyId
+string propertyName
+number valueId
+string valueName
}
Spu "1" o-- "*" Sku : "包含"
Sku "1" o-- "*" Property : "包含"
```

图表来源
- [apps/web-antd/src/api/mall/product/spu/index.ts:5-70](file://apps/web-antd/src/api/mall/product/spu/index.ts#L5-L70)

章节来源
- [apps/web-antd/src/api/mall/product/spu/index.ts:5-70](file://apps/web-antd/src/api/mall/product/spu/index.ts#L5-L70)
- [apps/web-antd/src/api/mall/product/spu/index.ts:72-122](file://apps/web-antd/src/api/mall/product/spu/index.ts#L72-L122)

### 商城属性 API
- 数据模型要点：属性项（属性编号、名称、备注）、属性值（属性值编号、属性项编号、名称、备注）
- 关键接口：
  - 属性项 CRUD、分页、精简列表
  - 属性值 CRUD、分页、精简列表（支持按属性项筛选）

章节来源
- [apps/web-antd/src/api/mall/product/property/index.ts:5-20](file://apps/web-antd/src/api/mall/product/property/index.ts#L5-L20)
- [apps/web-antd/src/api/mall/product/property/index.ts:22-97](file://apps/web-antd/src/api/mall/product/property/index.ts#L22-L97)

### 商城品牌 API
- 数据模型要点：品牌编号、名称、图片、排序、描述、状态
- 关键接口：
  - CRUD、分页、精简列表

章节来源
- [apps/web-antd/src/api/mall/product/brand/index.ts:5-15](file://apps/web-antd/src/api/mall/product/brand/index.ts#L5-L15)
- [apps/web-antd/src/api/mall/product/brand/index.ts:17-52](file://apps/web-antd/src/api/mall/product/brand/index.ts#L17-L52)

## 依赖关系分析
- 视图层对 API 的依赖：商城 SPU 视图在初始化时拉取分类树并缓存，用于表格列渲染与搜索表单
- 模块内依赖：SPU 与属性、品牌存在逻辑关联（属性用于 SKU 维度组合，品牌用于 SPU 基础信息）
- 外部依赖：统一通过 requestClient 发起请求，支持分页、下载等通用能力

```mermaid
graph LR
View["视图层<br/>views/mall/product/spu/data.ts"] --> API_SPU["API 层<br/>/product/spu/*"]
View --> API_PROP["API 层<br/>/product/property/*"]
View --> API_BRAND["API 层<br/>/product/brand/*"]
API_SPU --> API_PROP
API_SPU --> API_BRAND
```

图表来源
- [apps/web-antd/src/views/mall/product/spu/data.ts:10-14](file://apps/web-antd/src/views/mall/product/spu/data.ts#L10-L14)
- [apps/web-antd/src/api/mall/product/spu/index.ts:72-122](file://apps/web-antd/src/api/mall/product/spu/index.ts#L72-L122)
- [apps/web-antd/src/api/mall/product/property/index.ts:22-97](file://apps/web-antd/src/api/mall/product/property/index.ts#L22-L97)
- [apps/web-antd/src/api/mall/product/brand/index.ts:17-52](file://apps/web-antd/src/api/mall/product/brand/index.ts#L17-L52)

章节来源
- [apps/web-antd/src/views/mall/product/spu/data.ts:1-163](file://apps/web-antd/src/views/mall/product/spu/data.ts#L1-L163)

## 性能考量
- 分页查询：优先使用分页接口，避免一次性加载全量数据
- 精简列表：在仅需展示列表或选择器场景使用精简接口，减少传输与渲染压力
- 导出：批量导出建议在服务端异步处理并提供下载链接
- 状态切换：批量状态更新可通过后端聚合处理，降低前端轮询成本
- 图片与富文本：注意 SPU 图片与详情字段的大小，必要时进行懒加载与裁剪

## 故障排查指南
- 请求失败：检查请求路径是否正确、参数是否完整（如 id、productKey、params）
- 权限不足：确认登录态与角色权限，确保具备对应模块的访问权限
- 数据异常：核对字段类型与必填项，特别是价格、库存、状态等数值型字段
- 导出失败：确认导出接口参数与后端导出策略，检查文件生成与下载链接有效性
- 状态更新无效：确认状态枚举与后端状态机规则，避免非法状态转换

## 结论
本文档梳理了产品管理相关 API 的接口规范与数据模型，覆盖物联网、CRM、ERP、商城四大模块。通过统一的 CRUD、分页、导出与状态管理能力，能够支撑产品分类、产品定义、产品配置与标准化管理等核心场景。建议在集成过程中严格遵循接口契约，并结合视图层的数据依赖关系进行联调测试。

## 附录
- 统一约定
  - 分页参数：通常包含页码与每页条数
  - 精简列表：返回最小必要字段集合
  - 导出：使用下载接口，参数随具体模块而定
  - 状态：以数值枚举表示，前后端保持一致