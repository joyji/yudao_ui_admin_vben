# 促销活动 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts)
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts)
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts)
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts)
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts)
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
本文件系统性梳理并规范“促销活动”相关 API，覆盖以下营销玩法：
- 限时秒杀：活动管理、商品配置、时段配置
- 组合购（拼团）：活动管理、拼团记录统计
- 限时折扣：活动管理
- 满减送（满赠）：活动管理与规则配置
- 折扣券与优惠券：模板管理、发放与查询
- 砍价：活动与砍价记录管理

文档包含接口定义、数据模型、调用流程、最佳实践与排错建议，帮助前后端协同开发与上线。

## 项目结构
促销相关 API 均位于前端应用的 mall/promotion 目录下，按玩法拆分子模块，每个模块包含活动与记录两类接口文件，便于维护与扩展。

```mermaid
graph TB
subgraph "促销模块"
A["限时秒杀<br/>seckillActivity.ts / seckillConfig.ts"]
B["组合购拼团<br/>combinationActivity.ts / combinationRecord.ts"]
C["限时折扣<br/>discountActivity.ts"]
D["满减送<br/>rewardActivity.ts"]
E["折扣券/优惠券<br/>coupon.ts / couponTemplate.ts"]
F["砍价<br/>bargainActivity.ts / bargainRecord.ts"]
end
A --> |"活动管理/商品配置/时段"| A
B --> |"活动管理/拼团记录"| B
C --> |"活动管理"| C
D --> |"活动管理/规则"| D
E --> |"模板/发放/查询"| E
F --> |"活动/记录"| F
```

图表来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:1-83](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L1-L83)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:1-61](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L1-L61)
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:1-81](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L1-L81)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:1-45](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L1-L45)
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:1-65](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L1-L65)
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:1-73](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L1-L73)
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:1-50](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L1-L50)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:1-79](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L1-L79)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:1-73](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L1-L73)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:1-28](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L1-L28)

章节来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:1-83](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L1-L83)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:1-61](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L1-L61)
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:1-81](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L1-L81)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:1-45](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L1-L45)
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:1-65](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L1-L65)
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:1-73](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L1-L73)
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:1-50](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L1-L50)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:1-79](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L1-L79)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:1-73](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L1-L73)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:1-28](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L1-L28)

## 核心组件
- 限时秒杀：活动、商品、时段三类接口，支持分页、详情、创建、更新、关闭、删除；支持按活动 ID 批量查询。
- 组合购（拼团）：活动与记录两类接口，支持分页、详情、批量查询、创建、更新、关闭、删除；提供拼团记录概要统计。
- 限时折扣：活动管理接口，支持分页、详情、创建、更新、关闭、删除。
- 满减送：活动管理接口，支持分页、详情、创建、更新、关闭、删除；规则字段用于配置满额条件与优惠策略。
- 折扣券/优惠券：模板管理（创建、更新、状态变更、删除、详情、分页、批量查询）；优惠券发放与查询。
- 砍价：活动与记录管理接口，支持分页、详情、创建、更新、关闭、删除；记录包含砍价过程与订单关联。

章节来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:38-82](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L38-L82)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:17-60](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L17-L60)
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:35-80](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L35-L80)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:32-44](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L32-L44)
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:28-64](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L28-L64)
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:35-72](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L35-L72)
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:33-49](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L33-L49)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:31-78](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L31-L78)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:35-72](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L35-L72)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:21-27](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L21-L27)

## 架构总览
促销模块采用“按玩法分层”的组织方式，每个玩法独立模块，内部以“活动/记录”维度划分接口，统一通过请求客户端发起 HTTP 请求，返回分页或实体对象。

```mermaid
graph TB
FE["前端应用<br/>mall/promotion/*"] --> API["后端接口<br/>/promotion/*"]
subgraph "请求客户端"
RC["requestClient<br/>封装 GET/POST/PUT/DELETE"]
end
FE --> RC --> API
```

图表来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:3-4](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:3-4](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:3-4](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:3-4](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:3-4](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L3-L4)

## 详细组件分析

### 限时秒杀
- 数据模型
  - 活动实体：包含活动基础信息、时间范围、限购数量、库存、商品列表等。
  - 商品实体：包含 SKU/SPU、秒杀价格、库存等。
  - 时段实体：包含时段名称、起止时间、轮播图、状态等。
- 接口清单
  - 分页查询活动列表
  - 按 ID 数组批量查询活动
  - 获取活动详情
  - 创建活动
  - 更新活动
  - 关闭活动
  - 删除活动
  - 分页查询时段列表
  - 获取时段详情
  - 创建时段
  - 更新时段
  - 删除时段
  - 更新时段状态
- 典型流程（创建活动）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 活动API as "秒杀活动API"
participant 时段API as "秒杀时段API"
客户端->>时段API : 获取可用时段列表
时段API-->>客户端 : 返回时段列表
客户端->>活动API : 创建活动(携带时段ID/时间范围/商品配置)
活动API-->>客户端 : 返回创建结果
```

图表来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:38-82](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L38-L82)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:17-60](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L17-L60)

章节来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:5-36](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L5-L36)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:5-15](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L5-L15)

### 组合购（拼团）
- 数据模型
  - 活动实体：包含活动基础信息、时间范围、限购数量、成团条件、价格、商品列表等。
  - 商品实体：包含 SPU/SKU、拼团价格等。
  - 记录实体：包含拼团基本信息、状态、过期时间、成团/失败时间等。
  - 概要实体：待成团、已成团、已失败数量。
- 接口清单
  - 分页查询活动列表
  - 按 ID 数组批量查询活动
  - 获取活动详情
  - 创建活动
  - 更新活动
  - 关闭活动
  - 删除活动
  - 分页查询拼团记录
  - 获取拼团记录概要
- 典型流程（活动管理）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 活动API as "拼团活动API"
participant 记录API as "拼团记录API"
客户端->>活动API : 创建/更新活动
活动API-->>客户端 : 返回活动状态
客户端->>记录API : 查询拼团记录分页
记录API-->>客户端 : 返回记录列表与概要
```

图表来源
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:35-80](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L35-L80)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:32-44](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L32-L44)

章节来源
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:5-33](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L5-L33)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:5-30](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L5-L30)

### 限时折扣
- 数据模型
  - 活动实体：包含活动基础信息、时间范围、商品列表（含折扣类型/比例/价格）。
- 接口清单
  - 分页查询活动列表
  - 获取活动详情
  - 创建活动
  - 更新活动
  - 关闭活动
  - 删除活动
- 典型流程（活动管理）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 活动API as "限时折扣活动API"
客户端->>活动API : 创建/更新活动
活动API-->>客户端 : 返回活动状态
客户端->>活动API : 查询活动分页/详情
活动API-->>客户端 : 返回活动数据
```

图表来源
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:28-64](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L28-L64)

章节来源
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:5-26](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L5-L26)

### 满减送（满赠）
- 数据模型
  - 活动实体：包含活动基础信息、时间范围、商品范围、规则列表（满额、优惠金额、包邮、积分、赠送优惠券数量映射）。
- 接口清单
  - 创建活动
  - 更新活动
  - 分页查询活动列表
  - 获取活动详情
  - 删除活动
  - 关闭活动
- 典型流程（活动管理）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 活动API as "满减送活动API"
客户端->>活动API : 创建/更新活动(含多条规则)
活动API-->>客户端 : 返回活动状态
客户端->>活动API : 查询活动分页/详情
活动API-->>客户端 : 返回活动数据
```

图表来源
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:35-72](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L35-L72)

章节来源
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:5-33](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L5-L33)

### 折扣券与优惠券
- 数据模型
  - 优惠券实体：包含名称、状态、类型、金额、门槛、商品范围、有效期、限领数量、可用标识、商品分类等。
  - 发送请求实体：包含模板编号、用户编号数组。
  - 优惠券模板实体：包含模板基础信息、发放数量、限领数量、领取方式、使用门槛、商品范围、有效期、折扣类型/比例/金额/上限、已领取/已使用数量等。
- 接口清单
  - 删除优惠券
  - 分页查询优惠券
  - 发送优惠券
  - 创建优惠券模板
  - 更新优惠券模板
  - 更新优惠券模板状态
  - 删除优惠券模板
  - 获取优惠券模板详情
  - 分页查询优惠券模板
  - 按 ID 数组批量查询模板
- 典型流程（模板发放）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 模板API as "优惠券模板API"
participant 优惠券API as "优惠券API"
客户端->>模板API : 创建/更新模板
模板API-->>客户端 : 返回模板状态
客户端->>优惠券API : 发送优惠券(模板ID+用户列表)
优惠券API-->>客户端 : 返回发放结果
客户端->>优惠券API : 查询优惠券分页
优惠券API-->>客户端 : 返回优惠券列表
```

图表来源
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:33-49](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L33-L49)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:31-78](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L31-L78)

章节来源
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:5-31](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L5-L31)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:5-29](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L5-L29)

### 砍价
- 数据模型
  - 活动实体：包含活动基础信息、时间范围、状态、最大购买次数、商品 SPU/SKU、起始/底价、活动库存、随机砍价区间等。
  - 记录实体：包含活动编号、用户编号、商品 SPU/SKU、起始/砍价价格、状态、订单编号、结束时间等。
- 接口清单
  - 分页查询活动列表
  - 获取活动详情
  - 创建活动
  - 更新活动
  - 关闭活动
  - 删除活动
  - 分页查询砍价记录
- 典型流程（活动管理）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 活动API as "砍价活动API"
participant 记录API as "砍价记录API"
客户端->>活动API : 创建/更新活动
活动API-->>客户端 : 返回活动状态
客户端->>记录API : 查询砍价记录分页
记录API-->>客户端 : 返回记录列表
```

图表来源
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:35-72](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L35-L72)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:21-27](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L21-L27)

章节来源
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:5-33](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L5-L33)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:5-19](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L5-L19)

## 依赖关系分析
- 模块内聚：各玩法模块内部职责清晰，活动与记录分离，便于扩展与维护。
- 模块耦合：模块间无直接依赖，通过统一的请求客户端与后端接口交互。
- 外部依赖：依赖请求客户端封装的 HTTP 方法与分页参数类型。

```mermaid
graph LR
subgraph "请求客户端"
RC["requestClient"]
end
A1["秒杀活动API"] --> RC
A2["秒杀时段API"] --> RC
B1["拼团活动API"] --> RC
B2["拼团记录API"] --> RC
C1["限时折扣API"] --> RC
D1["满减送API"] --> RC
E1["优惠券模板API"] --> RC
E2["优惠券API"] --> RC
F1["砍价活动API"] --> RC
F2["砍价记录API"] --> RC
```

图表来源
- [apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts:3-4](file://apps/web-antd/src/api/mall/promotion/seckill/seckillConfig.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts:3-4](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/coupon/coupon.ts:3-4](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts:3-4](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts:3-4](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L3-L4)
- [apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts:3-4](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L3-L4)

## 性能考量
- 分页查询：优先使用分页接口，避免一次性加载大量数据。
- 批量查询：对活动列表可使用按 ID 数组批量查询，减少多次请求。
- 并发控制：在前端进行必要的并发控制，避免短时间内大量请求导致抖动。
- 缓存策略：对不频繁变动的数据（如时段配置）可在前端做短期缓存。
- 网络优化：合理设置超时与重试策略，提升弱网环境下的稳定性。

## 故障排查指南
- 常见问题
  - 参数校验失败：确认必填字段与格式（如时间范围、限购数量、价格等）。
  - 权限不足：确认登录态与权限位是否满足接口要求。
  - 数据冲突：如活动时间重叠、库存不足等，需根据后端提示调整。
- 排查步骤
  - 使用浏览器开发者工具查看网络请求与响应。
  - 对照接口定义核对请求体与查询参数。
  - 查看后端日志定位异常原因。
- 建议
  - 在前端增加输入校验与提示。
  - 对关键操作增加二次确认。
  - 记录常见错误码与处理方案，沉淀知识库。

## 结论
本文件对促销活动相关 API 进行了系统化梳理，明确了各玩法的数据模型与接口边界，并提供了典型流程与时序图。建议在实际开发中严格遵循接口契约，结合分页与批量查询能力提升性能，并建立完善的测试与排错机制，确保促销活动的稳定运行。

## 附录
- 使用示例（路径指引）
  - 创建限时秒杀活动：[创建活动函数:60-72](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L60-L72)
  - 查询秒杀活动分页：[分页查询函数:38-44](file://apps/web-antd/src/api/mall/promotion/seckill/seckillActivity.ts#L38-L44)
  - 创建拼团活动：[创建活动函数:56-68](file://apps/web-antd/src/api/mall/promotion/combination/combinationActivity.ts#L56-L68)
  - 查询拼团记录分页：[分页查询函数:32-37](file://apps/web-antd/src/api/mall/promotion/combination/combinationRecord.ts#L32-L37)
  - 创建限时折扣活动：[创建活动函数:42-54](file://apps/web-antd/src/api/mall/promotion/discount/discountActivity.ts#L42-L54)
  - 创建满减送活动：[创建活动函数:35-47](file://apps/web-antd/src/api/mall/promotion/reward/rewardActivity.ts#L35-L47)
  - 创建优惠券模板：[创建模板函数:31-43](file://apps/web-antd/src/api/mall/promotion/coupon/couponTemplate.ts#L31-L43)
  - 发放优惠券：[发送优惠券函数:46-49](file://apps/web-antd/src/api/mall/promotion/coupon/coupon.ts#L46-L49)
  - 创建砍价活动：[创建活动函数:50-62](file://apps/web-antd/src/api/mall/promotion/bargain/bargainActivity.ts#L50-L62)
  - 查询砍价记录分页：[分页查询函数:21-27](file://apps/web-antd/src/api/mall/promotion/bargain/bargainRecord.ts#L21-L27)
- 最佳实践
  - 活动时间与库存：创建前校验时间范围与库存，避免无效活动。
  - 规则配置：满减送规则应明确满额与优惠边界，防止歧义。
  - 模板与发放：模板创建后及时校验有效期与商品范围，发放前确认用户白名单。
  - 日志与监控：对关键操作（创建/更新/关闭/删除）埋点，便于追踪与审计。