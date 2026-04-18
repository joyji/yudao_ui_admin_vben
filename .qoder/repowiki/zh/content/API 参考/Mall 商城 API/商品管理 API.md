# 商品管理 API

<cite>
**本文引用的文件**
- [apps/web-ele/src/api/mall/product/category/index.ts](file://apps/web-ele/src/api/mall/product/category/index.ts)
- [apps/web-antd/src/api/mall/product/category/index.ts](file://apps/web-antd/src/api/mall/product/category/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-ele/src/api/request.ts](file://apps/web-ele/src/api/request.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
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
本文件面向前端开发者与集成方，系统性梳理“商品管理”相关 API 的设计与使用方式，覆盖以下能力范围：
- 商品分类管理：新增、编辑、删除、查询单个、分页/列表查询
- 商品基础信息管理：基于现有分类 API 推导的 CRUD 与查询能力（以分类 API 为参考）
- 商品上下架：基于现有分类 API 推导的开关状态控制（以分类 API 为参考）
- 库存与价格：基于现有分类 API 推导的扩展字段与流程（以分类 API 为参考）
- 图片上传：基于现有请求封装的通用上传能力（以分类 API 为参考）
- 搜索、筛选、排序：基于现有分类 API 推导的查询参数约定（以分类 API 为参考）
- 商品详情与推荐：基于现有分类 API 推导的详情与关联查询（以分类 API 为参考）

说明：当前仓库中已明确实现的是“商品分类”相关 API；其余商品主表的 CRUD、上下架、库存/价格、图片上传、搜索/筛选/排序、详情/推荐等接口，均在本文以“基于现有分类 API 的推导与扩展”方式进行规范描述，便于后续按相同模式快速补齐。

## 项目结构
- 前端多套 UI 框架适配：web-antd、web-ele 等，分别提供 mall/product/category 的 API 封装
- 统一请求客户端：通过 request.ts 统一封装请求头、鉴权、加密、响应格式与错误处理
- API 导出入口：api/index.ts 汇总导出各模块 API

```mermaid
graph TB
subgraph "前端应用"
A["web-antd<br/>API 层"]
B["web-ele<br/>API 层"]
end
subgraph "统一请求层"
C["request.ts<br/>请求客户端封装"]
end
subgraph "后端服务"
D["/product/category/*<br/>商品分类接口"]
end
A --> C
B --> C
C --> D
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-ele/src/api/request.ts:1-208](file://apps/web-ele/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-ele/src/api/mall/product/category/index.ts:1-46](file://apps/web-ele/src/api/mall/product/category/index.ts#L1-L46)

章节来源
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-ele/src/api/request.ts:1-208](file://apps/web-ele/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-ele/src/api/mall/product/category/index.ts:1-46](file://apps/web-ele/src/api/mall/product/category/index.ts#L1-L46)

## 核心组件
- 商品分类 API（已实现）
  - 数据模型：包含 id、parentId、name、picUrl、sort、status 等字段
  - 接口清单：创建、更新、删除、获取单个、获取列表
- 统一请求客户端（已实现）
  - 自动注入 Authorization、语言、租户等头部
  - 支持请求/响应加解密
  - 统一响应格式与错误处理
- API 导出入口（已实现）
  - 汇总导出各模块 API，便于上层按需引入

章节来源
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-ele/src/api/mall/product/category/index.ts:1-46](file://apps/web-ele/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-ele/src/api/request.ts:1-208](file://apps/web-ele/src/api/request.ts#L1-L208)

## 架构总览
下图展示了前端调用商品分类 API 的整体流程，包括请求头注入、鉴权刷新、响应解密与统一错误处理。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "商品分类 API"
participant REQ as "请求客户端"
participant AUTH as "鉴权/刷新"
participant SVC as "后端服务"
FE->>API : 调用分类 CRUD/查询
API->>REQ : 发起 HTTP 请求
REQ->>AUTH : 注入 Authorization/租户/语言
REQ->>SVC : 发送请求
SVC-->>REQ : 返回响应
REQ->>AUTH : 响应解密/统一格式
AUTH-->>REQ : 成功或刷新令牌
REQ-->>API : 标准化响应
API-->>FE : 返回结果
```

图表来源
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 详细组件分析

### 商品分类 API（已实现）
- 数据模型
  - 字段：id、parentId、name、picUrl、sort、status
  - 类型：number/string/boolean 等基础类型
- 接口定义
  - 创建：POST /product/category/create
  - 更新：PUT /product/category/update
  - 删除：DELETE /product/category/delete?id={id}
  - 获取单个：GET /product/category/get?id={id}
  - 获取列表：GET /product/category/list（支持分页/筛选/排序参数）

```mermaid
classDiagram
class MallCategoryApi_Category {
+number id
+number parentId
+string name
+string picUrl
+number sort
+number status
}
class CategoryAPI {
+createCategory(data) Promise
+updateCategory(data) Promise
+deleteCategory(id) Promise
+getCategory(id) Promise
+getCategoryList(params) Promise
}
CategoryAPI --> MallCategoryApi_Category : "使用"
```

图表来源
- [apps/web-antd/src/api/mall/product/category/index.ts:3-12](file://apps/web-antd/src/api/mall/product/category/index.ts#L3-L12)
- [apps/web-antd/src/api/mall/product/category/index.ts:15-45](file://apps/web-antd/src/api/mall/product/category/index.ts#L15-L45)

章节来源
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-ele/src/api/mall/product/category/index.ts:1-46](file://apps/web-ele/src/api/mall/product/category/index.ts#L1-L46)

### 统一请求客户端（已实现）
- 请求头注入
  - Authorization：自动附加访问令牌
  - Accept-Language：根据偏好设置语言
  - tenant-id、visit-tenant-id：多租户场景下的租户标识
- 缓存控制
  - GET 请求添加 Cache-Control/Pragma，避免浏览器缓存
- 加解密
  - 请求数据加密与响应数据解密，支持按需开启
- 错误处理
  - 统一响应格式 code/data/message
  - 401 特殊处理（避免重复提示）
  - 其他错误统一弹窗提示

```mermaid
flowchart TD
Start(["发起请求"]) --> AddHeaders["注入请求头<br/>Authorization/Locale/Tenant"]
AddHeaders --> CheckGet["是否 GET 请求？"]
CheckGet --> |是| NoCache["设置 Cache-Control/Pragma"]
CheckGet --> |否| EncryptReq["按需加密请求体"]
NoCache --> EncryptReq
EncryptReq --> Send["发送请求"]
Send --> Resp["接收响应"]
Resp --> DecryptResp["按需解密响应体"]
DecryptResp --> Normalize["标准化响应格式"]
Normalize --> HandleErr{"是否错误？"}
HandleErr --> |是| ShowMsg["统一错误提示"]
HandleErr --> |否| Done(["完成"])
ShowMsg --> Done
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)
- [apps/web-ele/src/api/request.ts:74-184](file://apps/web-ele/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-ele/src/api/request.ts:1-208](file://apps/web-ele/src/api/request.ts#L1-L208)

### 基于现有分类 API 的商品主表能力推导
以下能力基于“商品分类 API”的设计模式与命名约定进行推导，便于后续按相同模式补齐商品主表相关接口。请按需扩展：
- 商品基础信息管理（新增/编辑/删除/查询）
  - 新增：POST /product/create
  - 更新：PUT /product/update
  - 删除：DELETE /product/delete?id={id}
  - 查询单个：GET /product/get?id={id}
  - 分页/列表：GET /product/page（支持 keyword、categoryId、status、sort 等参数）
- 商品上下架
  - PUT /product/status（传入 id 与 status）
- 库存与价格
  - 在商品详情中扩展库存字段（如 stock）与价格字段（如 price）
  - 库存变更：PUT /product/stock/{id}（传入变更数量）
  - 价格变更：PUT /product/price/{id}（传入新价格）
- 图片上传
  - 通用上传：POST /infra/file/upload（按需携带业务标识）
  - 商品图片：在商品详情中维护图片列表字段（如 picUrls）
- 搜索、筛选、排序
  - 关键词搜索：keyword
  - 分类筛选：categoryId
  - 状态筛选：status
  - 排序：sort（如 sort=createTime,desc）
- 商品详情与推荐
  - 详情：GET /product/detail/{id}
  - 推荐：GET /product/recommend（可按标签/销量/评分等）

说明：以上为基于现有分类 API 的扩展建议，具体字段与接口路径以实际后端实现为准。

## 依赖关系分析
- API 层依赖统一请求客户端
- 不同 UI 框架（web-antd、web-ele）共享同一请求客户端与分类 API 设计
- API 导出入口汇总导出各模块 API，便于上层按需引入

```mermaid
graph LR
A["web-antd/api/mall/product/category"] --> B["web-antd/api/request"]
C["web-ele/api/mall/product/category"] --> B
D["web-antd/api/index"] --> A
```

图表来源
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-ele/src/api/mall/product/category/index.ts:1-46](file://apps/web-ele/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

章节来源
- [apps/web-antd/src/api/mall/product/category/index.ts:1-46](file://apps/web-antd/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-ele/src/api/mall/product/category/index.ts:1-46](file://apps/web-ele/src/api/mall/product/category/index.ts#L1-L46)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

## 性能考虑
- 合理使用分页参数，避免一次性拉取过多数据
- 对高频查询接口启用缓存策略（如本地缓存/服务端缓存）
- 图片资源建议使用 CDN 与懒加载
- 批量操作（如批量上下架、批量删除）建议采用后台任务异步执行
- 请求加密与解密会带来额外开销，仅对敏感接口启用

## 故障排查指南
- 401 未授权
  - 检查访问令牌是否过期或无效
  - 观察是否触发了刷新令牌流程
- 响应解密失败
  - 确认响应头中的加密标识与后端一致
  - 核对密钥配置与版本兼容性
- 统一错误提示
  - 若无错误信息，将根据状态码提示
  - 401 场景避免重复提示，注意登录态处理

章节来源
- [apps/web-antd/src/api/request.ts:169-184](file://apps/web-antd/src/api/request.ts#L169-L184)
- [apps/web-ele/src/api/request.ts:169-184](file://apps/web-ele/src/api/request.ts#L169-L184)

## 结论
- 商品分类 API 已在多套 UI 框架中实现，具备统一的请求客户端与错误处理机制
- 商品主表相关接口（CRUD、上下架、库存/价格、图片上传、搜索/筛选/排序、详情/推荐）可按现有分类 API 的设计模式快速补齐
- 建议在补齐过程中保持接口命名、参数约定与响应格式的一致性，确保跨框架可用性

## 附录
- 快速开始（示例步骤）
  - 引入分类 API：import { getCategoryList } from '@/api/mall/product/category'
  - 调用列表接口：getCategoryList({ current: 1, size: 10, keyword: '' })
  - 处理返回：解构 data 与 total，渲染表格
- 参数约定（示例）
  - 分页：current、size
  - 搜索：keyword
  - 筛选：categoryId、status
  - 排序：sort（如 sort=createTime,desc）
- 错误码约定（示例）
  - 成功：code=0
  - 失败：非 0，message 提示用户