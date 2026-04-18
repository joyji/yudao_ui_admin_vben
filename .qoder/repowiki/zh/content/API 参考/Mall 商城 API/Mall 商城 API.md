# Mall 商城 API

<cite>
**本文引用的文件**
- [biz-mall-enum.ts](file://packages/constants/src/biz-mall-enum.ts)
- [dict-enum.ts](file://packages/constants/src/dict-enum.ts)
- [request.ts](file://apps/web-antd/src/api/request.ts)
- [index.ts](file://apps/web-antd/src/api/mall/trade/config/index.ts)
- [index.ts](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts)
- [index.ts](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts)
- [index.ts](file://apps/web-antd/src/api/mall/promotion/point/index.ts)
- [index.ts](file://apps/web-antd/src/router/routes/modules/mall.ts)
- [kefu.ts](file://apps/web-antd/src/store/mall/kefu.ts)
- [data.ts](file://apps/web-antd/src/views/mall/product/spu/data.ts)
- [data.ts](file://apps/web-antd/src/views/mall/product/category/data.ts)
- [data.ts](file://apps/web-antd/src/views/mall/product/comment/data.ts)
- [data.ts](file://apps/web-antd/src/views/mall/product/property/data.ts)
- [index.ts](file://apps/web-antd/src/views/mall/product/spu/components/type.ts)
- [index.ts](file://apps/web-antd/src/views/mall/product/spu/components/property-util.ts)
- [index.ts](file://apps/web-antd/src/views/mall/product/spu/components/spu-select-data.ts)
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
本文件为 Mall（商城）模块的 API 文档，聚焦于商品管理、促销活动、订单管理、会员系统、支付管理等电商核心能力，并覆盖商品展示、购物车、下单支付、物流配送、评价管理等业务流程。文档同时提供电商业务接口、营销活动接口、数据分析接口的说明与最佳实践，帮助开发者快速集成与使用。

## 项目结构
Mall 模块在前端以“按功能域划分”的方式组织，核心 API 位于各应用的 api 目录下，路由与视图分别在 router 与 views 中定义，常量与枚举统一在 packages/constants 下维护，便于跨应用共享。

```mermaid
graph TB
subgraph "前端应用"
A["web-antd<br/>API 层"]
B["web-ele<br/>API 层"]
C["web-antdv-next<br/>API 层"]
D["web-tdesign<br/>API 层"]
end
subgraph "Mall 功能域"
P["商品域<br/>product/*"]
T["交易域<br/>trade/*"]
M["营销域<br/>promotion/*"]
S["会员域<br/>member/*"]
Y["支付域<br/>pay/*"]
end
subgraph "常量与枚举"
E["biz-mall-enum.ts"]
F["dict-enum.ts"]
end
A --> P
A --> T
A --> M
A --> S
A --> Y
P --- E
T --- E
M --- E
S --- E
Y --- E
P --- F
T --- F
M --- F
S --- F
Y --- F
```

图表来源
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [biz-mall-enum.ts:100-200](file://packages/constants/src/biz-mall-enum.ts#L100-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)

章节来源
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [biz-mall-enum.ts:100-200](file://packages/constants/src/biz-mall-enum.ts#L100-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)

## 核心组件
- 交易中心配置：提供快递计费、售后原因、分销开关与参数等配置读取与保存接口。
- 分销用户管理：支持创建分销用户、修改推广员、清除推广员、启用/禁用分销资格等。
- 售后管理：覆盖售后申请、审核、退款/退货处理等流程接口。
- 积分营销：提供积分相关配置与活动接口。
- 商品与分类：SPU/SKU、属性、品牌、分类等商品基础数据接口。
- 路由与视图：Mall 模块路由集中定义，支撑商品、订单、售后、装修等页面。

章节来源
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [index.ts:1-120](file://apps/web-antd/src/router/routes/modules/mall.ts#L1-L120)

## 架构总览
Mall 前端 API 通过统一的请求客户端封装 HTTP 调用，各功能域以命名空间形式组织接口方法，常量与枚举在 packages/constants 下集中维护，确保跨应用一致性与可维护性。

```mermaid
sequenceDiagram
participant V as "视图层"
participant R as "路由模块"
participant A as "API 客户端"
participant S as "服务端"
V->>R : 导航到 Mall 页面
R-->>V : 加载对应视图
V->>A : 调用 Mall API 方法
A->>S : 发起 HTTP 请求
S-->>A : 返回响应数据
A-->>V : 解析并传递给视图
```

图表来源
- [request.ts:1-200](file://apps/web-antd/src/api/request.ts#L1-L200)
- [index.ts:1-120](file://apps/web-antd/src/router/routes/modules/mall.ts#L1-L120)

章节来源
- [request.ts:1-200](file://apps/web-antd/src/api/request.ts#L1-L200)
- [index.ts:1-120](file://apps/web-antd/src/router/routes/modules/mall.ts#L1-L120)

## 详细组件分析

### 交易中心配置 API
- 接口职责：查询与保存交易中心配置，包括快递计费、售后原因、分销参数、LBS Key 等。
- 关键点：配置项涵盖免费门槛、自提开关、分销开关与条件、海报链接、分佣比例、提现最小金额与冻结天数、提现方式集合等。
- 使用建议：在后台管理端进行配置变更时，需注意字段含义与业务规则的一致性；前端展示时应根据开关状态动态渲染。

```mermaid
sequenceDiagram
participant UI as "管理界面"
participant API as "getTradeConfig/saveTradeConfig"
participant SVC as "服务端"
UI->>API : 调用 getTradeConfig()
API->>SVC : GET /trade/config/get
SVC-->>API : 返回配置对象
API-->>UI : 渲染表单
UI->>API : 调用 saveTradeConfig(配置)
API->>SVC : PUT /trade/config/save
SVC-->>API : 返回保存结果
API-->>UI : 提示保存成功
```

图表来源
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)

章节来源
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)

### 分销用户管理 API
- 接口职责：创建分销用户、修改推广员、清除推广员、启用/禁用分销资格。
- 数据模型：包含用户编号、推广员编号、绑定时间、分销启用状态、分销资格时间、可提现与冻结金额、用户昵称与头像等。
- 使用建议：在用户绑定推广员时，需结合分销绑定模式与启用条件进行校验；提现前应检查冻结期与最低金额。

```mermaid
sequenceDiagram
participant UI as "分销管理界面"
participant API as "createBrokerageUser/*"
participant SVC as "服务端"
UI->>API : createBrokerageUser({userId, bindUserId})
API->>SVC : POST /trade/brokerage-user/create
SVC-->>API : 返回创建结果
API-->>UI : 刷新列表/提示成功
```

图表来源
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)

章节来源
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)

### 售后管理 API
- 接口职责：覆盖售后申请、审核、退款/退货处理等流程。
- 关键点：售后状态、类型、方式等字典由常量与枚举统一管理，确保前后端一致。
- 使用建议：在不同状态下限制操作按钮与字段编辑；退款/退货流程需与订单状态联动。

```mermaid
flowchart TD
Start(["进入售后管理"]) --> Load["加载售后列表/详情"]
Load --> Action{"选择操作"}
Action --> |申请| Apply["提交售后申请"]
Action --> |审核| Audit["审核通过/拒绝"]
Action --> |处理| Process["退款/退货处理"]
Apply --> Next["更新状态并通知用户"]
Audit --> Next
Process --> Done["完成并归档"]
Next --> End(["结束"])
Done --> End
```

图表来源
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)

章节来源
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)

### 积分营销 API
- 接口职责：提供积分相关配置与活动接口。
- 关键点：与营销域其他模块协同，如拼团、满减等，统一使用营销字典与枚举。
- 使用建议：积分活动需与订单结算流程集成，确保积分抵扣与核销逻辑清晰。

章节来源
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [dict-enum.ts:99-120](file://packages/constants/src/dict-enum.ts#L99-L120)

### 商品与分类相关接口
- SPUDATA：商品 SPU/SKU、属性、品牌、分类等基础数据接口，配合视图层进行增删改查与表单校验。
- 视图与组件：SPU 表单、属性工具、选择数据等组件与 API 协同，保证数据一致性与交互体验。

```mermaid
classDiagram
class SpuApi {
+获取SPU列表()
+获取SPU详情()
+创建/更新SPU()
+删除SPU()
}
class CategoryApi {
+获取分类列表()
+创建/更新分类()
+删除分类()
}
class PropertyApi {
+获取属性简单列表()
+获取属性值()
}
class CommentApi {
+获取评论列表()
+审核评论()
}
SpuApi --> CategoryApi : "关联"
SpuApi --> PropertyApi : "关联"
SpuApi --> CommentApi : "关联"
```

图表来源
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/spu/data.ts#L1-L120)
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/category/data.ts#L1-L120)
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/property/data.ts#L1-L120)
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/comment/data.ts#L1-L120)

章节来源
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/spu/data.ts#L1-L120)
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/category/data.ts#L1-L120)
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/property/data.ts#L1-L120)
- [data.ts:1-120](file://apps/web-antd/src/views/mall/product/comment/data.ts#L1-L120)
- [index.ts:1-120](file://apps/web-antd/src/views/mall/product/spu/components/type.ts#L1-L120)
- [index.ts:1-120](file://apps/web-antd/src/views/mall/product/spu/components/property-util.ts#L1-L120)
- [index.ts:1-120](file://apps/web-antd/src/views/mall/product/spu/components/spu-select-data.ts#L1-L120)

### 聊天客服与会话存储
- kefu 存储：引入聊天会话与消息 API 类型，用于客服功能的数据结构与调用。
- 使用建议：在客服页面中，按需加载会话列表与消息历史，避免一次性拉取过多数据导致卡顿。

章节来源
- [kefu.ts:1-40](file://apps/web-antd/src/store/mall/kefu.ts#L1-L40)

## 依赖分析
- 常量与枚举：biz-mall-enum.ts 与 dict-enum.ts 统一管理 Mall 模块的业务枚举与字典键，确保跨模块一致性。
- API 客户端：所有 Mall 接口通过 request.ts 封装的请求客户端发起，便于统一拦截、错误处理与日志记录。
- 路由与视图：mall.ts 路由集中定义了商品、订单、售后、装修等页面的导航路径，视图层通过 API 进行数据交互。

```mermaid
graph LR
REQ["request.ts"] --> CFG["/trade/config/*"]
REQ --> BRO["/trade/brokerage-user/*"]
REQ --> AS["/trade/after-sale/*"]
REQ --> PT["/promotion/point/*"]
ENUM["biz-mall-enum.ts"] --> CFG
ENUM --> BRO
ENUM --> AS
ENUM --> PT
DICT["dict-enum.ts"] --> AS
DICT --> PT
ROUTE["router/mall.ts"] --> VIEW["views/mall/*"]
VIEW --> API["api/mall/*"]
```

图表来源
- [request.ts:1-200](file://apps/web-antd/src/api/request.ts#L1-L200)
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [biz-mall-enum.ts:100-200](file://packages/constants/src/biz-mall-enum.ts#L100-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)
- [index.ts:1-120](file://apps/web-antd/src/router/routes/modules/mall.ts#L1-L120)

章节来源
- [request.ts:1-200](file://apps/web-antd/src/api/request.ts#L1-L200)
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [biz-mall-enum.ts:100-200](file://packages/constants/src/biz-mall-enum.ts#L100-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)
- [index.ts:1-120](file://apps/web-antd/src/router/routes/modules/mall.ts#L1-L120)

## 性能考虑
- 分页与懒加载：商品与订单列表建议采用分页或虚拟滚动，减少首屏渲染压力。
- 缓存策略：对静态配置（如售后原因、字典枚举）进行本地缓存，降低重复请求。
- 并发控制：批量操作（如批量审核售后）应限制并发数量，避免服务端过载。
- 图片与资源：商品图片使用懒加载与合适的尺寸，减少带宽占用。

## 故障排查指南
- 常见问题
  - 接口 401/403：检查登录态与权限，确认请求头携带正确 Token。
  - 接口 500：查看服务端日志，定位具体异常；前端打印完整请求与响应体。
  - 参数校验失败：核对请求体字段类型与范围，参考接口定义与常量枚举。
- 建议流程
  - 打开浏览器网络面板，复现问题并截图请求/响应。
  - 对照接口定义与常量枚举，确认字段与取值是否符合规范。
  - 在测试环境先验证，再回归生产。

章节来源
- [index.ts:1-33](file://apps/web-antd/src/api/mall/trade/config/index.ts#L1-L33)
- [index.ts:1-48](file://apps/web-antd/src/api/mall/trade/brokerage/user/index.ts#L1-L48)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/trade/afterSale/index.ts#L1-L200)
- [index.ts:1-200](file://apps/web-antd/src/api/mall/promotion/point/index.ts#L1-L200)
- [dict-enum.ts:80-120](file://packages/constants/src/dict-enum.ts#L80-L120)

## 结论
Mall 模块通过清晰的功能域划分与统一的常量/枚举体系，提供了覆盖商品、交易、营销、会员与支付的完整电商能力。建议在集成过程中严格遵循接口定义与枚举约定，结合性能优化与故障排查流程，确保系统稳定与用户体验。

## 附录
- 术语说明
  - SPU：标准产品单元，SKU：库存量单位。
  - 售后：包含退款与退货两种方式，状态与类型由字典统一管理。
- 最佳实践
  - 在前端对关键字段进行默认值与边界校验。
  - 对高频接口增加本地缓存与节流。
  - 对复杂流程（如售后）提供明确的状态机与回退机制。