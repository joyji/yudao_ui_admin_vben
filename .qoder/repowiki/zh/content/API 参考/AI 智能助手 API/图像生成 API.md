# 图像生成 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/image/index.ts](file://apps/web-antd/src/api/ai/image/index.ts)
- [apps/web-ele/src/api/ai/image/index.ts](file://apps/web-ele/src/api/ai/image/index.ts)
- [apps/web-antd/src/views/ai/image/index/index.vue](file://apps/web-antd/src/views/ai/image/index/index.vue)
- [apps/web-ele/src/views/ai/image/index/index.vue](file://apps/web-ele/src/views/ai/image/index/index.vue)
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue)
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue)
- [apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue](file://apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue)
- [apps/web-antd/src/views/ai/image/index/modules/detail.vue](file://apps/web-antd/src/views/ai/image/index/modules/detail.vue)
- [apps/web-ele/src/views/ai/image/index/modules/detail.vue](file://apps/web-ele/src/views/ai/image/index/modules/detail.vue)
- [packages/constants/src/biz-ai-enum.ts](file://packages/constants/src/biz-ai-enum.ts)
- [packages/@core/base/shared/src/cache/types.ts](file://packages/@core/base/shared/src/cache/types.ts)
- [packages/@core/base/shared/src/cache/storage-manager.ts](file://packages/@core/base/shared/src/cache/storage-manager.ts)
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
本文件为图像生成 API 的完整技术文档，覆盖以下能力：
- 文本到图像生成（支持多平台：通用、OpenAI DALL·E 3、Midjourney、Stable Diffusion）
- 图像编辑与风格转换（通过平台特定参数与操作）
- 图片管理与下载（查看、分页、删除、公开状态更新）
- 生成参数配置（尺寸、采样器、步数、引导系数、随机因子等）
- 批量生成与重新生成流程
- 性能优化、缓存策略与错误处理机制

该文档面向前端与后端开发者，既提供接口规范，也给出前端页面与组件的交互流程，便于快速集成高质量的图像生成功能。

## 项目结构
图像生成相关代码主要分布在以下位置：
- 前端 API 层：统一在各 UI 框架适配层的 ai/image 接口模块中定义
- 前端视图层：按平台拆分模块，统一入口路由组织
- 常量与枚举：平台类型、采样器与风格预设等
- 缓存层：本地存储与过期管理抽象

```mermaid
graph TB
subgraph "前端"
A["入口视图<br/>image/index/index.vue"]
B["通用模块<br/>modules/common/index.vue"]
C["DALL·E 3 模块<br/>modules/dall3/index.vue"]
D["Midjourney 模块<br/>modules/midjourney/index.vue"]
E["Stable Diffusion 模块<br/>modules/stable-diffusion/index.vue"]
F["图像列表模块<br/>modules/list.vue"]
G["图像详情模块<br/>modules/detail.vue"]
H["API 定义<br/>api/ai/image/index.ts"]
end
subgraph "常量与枚举"
K["biz-ai-enum.ts<br/>平台/采样器/风格枚举"]
end
subgraph "缓存"
L["cache/types.ts<br/>IStorageCache 抽象"]
M["storage-manager.ts<br/>本地存储实现"]
end
A --> B
A --> C
A --> D
A --> E
A --> F
A --> G
B --> H
C --> H
D --> H
E --> H
F --> H
G --> H
H --> K
H --> L
L --> M
```

图表来源
- [apps/web-antd/src/views/ai/image/index/index.vue:1-135](file://apps/web-antd/src/views/ai/image/index/index.vue#L1-L135)
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue:162-218](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue#L162-L218)
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue:129-301](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue#L129-L301)
- [apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue:88-136](file://apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue#L88-L136)
- [apps/web-antd/src/api/ai/image/index.ts:1-115](file://apps/web-antd/src/api/ai/image/index.ts#L1-L115)
- [packages/constants/src/biz-ai-enum.ts:70-242](file://packages/constants/src/biz-ai-enum.ts#L70-L242)
- [packages/@core/base/shared/src/cache/types.ts:1-17](file://packages/@core/base/shared/src/cache/types.ts#L1-L17)

章节来源
- [apps/web-antd/src/views/ai/image/index/index.vue:1-135](file://apps/web-antd/src/views/ai/image/index/index.vue#L1-L135)
- [apps/web-ele/src/views/ai/image/index/index.vue:1-132](file://apps/web-ele/src/views/ai/image/index/index.vue#L1-L132)
- [apps/web-antd/src/api/ai/image/index.ts:1-115](file://apps/web-antd/src/api/ai/image/index.ts#L1-L115)
- [apps/web-ele/src/api/ai/image/index.ts:1-115](file://apps/web-ele/src/api/ai/image/index.ts#L1-L115)
- [packages/constants/src/biz-ai-enum.ts:70-242](file://packages/constants/src/biz-ai-enum.ts#L70-L242)
- [packages/@core/base/shared/src/cache/types.ts:1-17](file://packages/@core/base/shared/src/cache/types.ts#L1-L17)

## 核心组件
- 图像生成 API 定义：统一在各 UI 框架的 ai/image 接口模块中，包含生成、分页、删除、更新公开状态、Midjourney 专属接口等。
- 平台模块：通用、DALL·E 3、Midjourney、Stable Diffusion 四大模块，分别负责参数收集与调用后端接口。
- 图像列表与详情：支持分页查询、查看详情、重新生成、删除等。
- 常量与枚举：平台类型、采样器、风格预设、热词等。
- 缓存：本地存储抽象与实现，支持过期时间控制。

章节来源
- [apps/web-antd/src/api/ai/image/index.ts:57-115](file://apps/web-antd/src/api/ai/image/index.ts#L57-L115)
- [apps/web-ele/src/api/ai/image/index.ts:57-115](file://apps/web-ele/src/api/ai/image/index.ts#L57-L115)
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue:162-218](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue#L162-L218)
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue:129-301](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue#L129-L301)
- [apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue:88-136](file://apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue#L88-L136)
- [packages/constants/src/biz-ai-enum.ts:70-242](file://packages/constants/src/biz-ai-enum.ts#L70-L242)
- [packages/@core/base/shared/src/cache/types.ts:1-17](file://packages/@core/base/shared/src/cache/types.ts#L1-L17)

## 架构总览
前端采用“入口视图 + 多平台模块 + API 调用 + 列表/详情展示”的分层设计。用户在入口视图选择平台，平台模块收集参数并通过 API 调用后端；生成完成后刷新图像列表。

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "入口视图<br/>index.vue"
participant M as "平台模块<br/>common/dall3/mj/sd"
participant A as "API 层<br/>ai/image/index.ts"
participant S as "后端服务"
U->>V : 选择平台/填写参数
V->>M : 触发生成事件
M->>A : 调用生成接口
A->>S : 发送请求含参数
S-->>A : 返回结果任务/图片链接
A-->>M : 返回数据
M-->>V : 通知完成
V->>A : 刷新图像列表
A->>S : 分页查询
S-->>A : 返回列表
A-->>V : 渲染列表
```

图表来源
- [apps/web-antd/src/views/ai/image/index/index.vue:48-83](file://apps/web-antd/src/views/ai/image/index/index.vue#L48-L83)
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue:214-225](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue#L214-L225)
- [apps/web-antd/src/api/ai/image/index.ts:76-79](file://apps/web-antd/src/api/ai/image/index.ts#L76-L79)
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue:288-300](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue#L288-L300)
- [apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue:88-114](file://apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue#L88-L114)

## 详细组件分析

### 通用图像生成接口
- 接口职责
  - 生成图片：提交提示词、模型、风格、尺寸与扩展参数
  - 我的记录：分页查询、详情、批量查询、删除
  - 管理端：分页查询、更新公开状态、删除
- 关键字段
  - 生成请求：提示词、模型 ID、风格、宽高、扩展参数
  - 图片记录：平台、模型、提示词、宽高、状态、公开状态、图片地址、错误信息、任务 ID、按钮集合、创建/完成时间
- 平台专属
  - Midjourney：额外版本、参考图等参数；支持 Action 二次生成

章节来源
- [apps/web-antd/src/api/ai/image/index.ts:5-55](file://apps/web-antd/src/api/ai/image/index.ts#L5-L55)
- [apps/web-antd/src/api/ai/image/index.ts:57-115](file://apps/web-antd/src/api/ai/image/index.ts#L57-L115)
- [apps/web-ele/src/api/ai/image/index.ts:5-55](file://apps/web-ele/src/api/ai/image/index.ts#L5-L55)
- [apps/web-ele/src/api/ai/image/index.ts:57-115](file://apps/web-ele/src/api/ai/image/index.ts#L57-L115)

### 平台模块与参数配置

#### 通用模块（common）
- 功能点
  - 选择模型、设置宽高、点击生成
- 交互流程
  - 收集参数 -> 调用生成接口 -> 刷新列表

章节来源
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue:162-218](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue#L162-L218)
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue:214-225](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue#L214-L225)

#### Stable Diffusion 模块（sd）
- 功能点
  - 画面描述、热词、采样器、尺寸、步数、引导系数、随机因子
- 交互流程
  - 选择参数 -> 生成 -> 刷新列表

章节来源
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue:129-301](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue#L129-L301)
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue:226-301](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue#L226-L301)
- [packages/constants/src/biz-ai-enum.ts:98-139](file://packages/constants/src/biz-ai-enum.ts#L98-L139)
- [packages/constants/src/biz-ai-enum.ts:141-242](file://packages/constants/src/biz-ai-enum.ts#L141-L242)

#### Midjourney 模块（mj）
- 功能点
  - 尺寸选择、版本选择、参考图上传、二次操作按钮
- 交互流程
  - 二次确认 -> 组装请求 -> 调用 Midjourney 专属接口 -> 刷新列表

章节来源
- [apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue:88-136](file://apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue#L88-L136)

### 图像列表与详情
- 列表：分页查询、重新生成（回填参数）、删除
- 详情：显示模型、提示词、图片地址、平台专属参数（如采样器）

章节来源
- [apps/web-antd/src/views/ai/image/index/modules/detail.vue:61-101](file://apps/web-antd/src/views/ai/image/index/modules/detail.vue#L61-L101)
- [apps/web-ele/src/views/ai/image/index/modules/detail.vue:61-101](file://apps/web-ele/src/views/ai/image/index/modules/detail.vue#L61-L101)

### 数据模型与枚举
- 平台类型：通用、OpenAI、Midjourney、Stable Diffusion
- 采样器：多种采样算法预设
- 风格预设：多种艺术风格
- 热词：中英双语热词集合

章节来源
- [packages/constants/src/biz-ai-enum.ts:70-96](file://packages/constants/src/biz-ai-enum.ts#L70-L96)
- [packages/constants/src/biz-ai-enum.ts:98-139](file://packages/constants/src/biz-ai-enum.ts#L98-L139)
- [packages/constants/src/biz-ai-enum.ts:141-242](file://packages/constants/src/biz-ai-enum.ts#L141-L242)

### 类图（数据模型）
```mermaid
classDiagram
class Image {
+number id
+number userId
+string platform
+string model
+string prompt
+number width
+number height
+number status
+boolean publicStatus
+string picUrl
+string errorMessage
+any options
+number taskId
+ImageMidjourneyButtons[] buttons
+Date createTime
+Date finishTime
}
class ImageMidjourneyButtons {
+string customId
+string emoji
+string label
+number style
}
class ImageDrawReqVO {
+string prompt
+number modelId
+string style
+string width
+string height
+object options
}
class ImageMidjourneyImagineReqVO {
+string prompt
+number modelId
+string[] base64Array
+string width
+string height
+string version
}
class ImageMidjourneyAction {
+number id
+string customId
}
Image --> ImageMidjourneyButtons : "包含"
```

图表来源
- [apps/web-antd/src/api/ai/image/index.ts:5-55](file://apps/web-antd/src/api/ai/image/index.ts#L5-L55)

## 依赖关系分析
- 入口视图依赖平台模块与 API 层，负责切换平台与回调刷新
- 平台模块依赖 API 层进行请求，依赖常量与枚举进行参数校验与展示
- 列表与详情模块依赖 API 层进行数据获取与操作
- 缓存层为可选增强，用于本地参数持久化与过期清理

```mermaid
graph LR
V["入口视图 index.vue"] --> C["通用模块 common"]
V --> D["DALL·E 3 模块"]
V --> M["Midjourney 模块"]
V --> SD["Stable Diffusion 模块"]
C --> API["ai/image/index.ts"]
D --> API
M --> API
SD --> API
API --> ENUM["biz-ai-enum.ts"]
API --> CACHE["cache/types.ts / storage-manager.ts"]
```

图表来源
- [apps/web-antd/src/views/ai/image/index/index.vue:1-135](file://apps/web-antd/src/views/ai/image/index/index.vue#L1-L135)
- [apps/web-antd/src/api/ai/image/index.ts:1-115](file://apps/web-antd/src/api/ai/image/index.ts#L1-L115)
- [packages/constants/src/biz-ai-enum.ts:70-242](file://packages/constants/src/biz-ai-enum.ts#L70-L242)
- [packages/@core/base/shared/src/cache/types.ts:1-17](file://packages/@core/base/shared/src/cache/types.ts#L1-L17)
- [packages/@core/base/shared/src/cache/storage-manager.ts](file://packages/@core/base/shared/src/cache/storage-manager.ts)

章节来源
- [apps/web-antd/src/views/ai/image/index/index.vue:1-135](file://apps/web-antd/src/views/ai/image/index/index.vue#L1-L135)
- [apps/web-antd/src/api/ai/image/index.ts:1-115](file://apps/web-antd/src/api/ai/image/index.ts#L1-L115)
- [packages/constants/src/biz-ai-enum.ts:70-242](file://packages/constants/src/biz-ai-enum.ts#L70-L242)
- [packages/@core/base/shared/src/cache/types.ts:1-17](file://packages/@core/base/shared/src/cache/types.ts#L1-L17)

## 性能考虑
- 生成流程
  - 使用加载态避免重复提交
  - 生成完成后统一刷新列表，减少多次轮询
- 参数持久化
  - 可利用本地缓存保存最近一次参数，提升用户体验
- 列表渲染
  - 分页加载，避免一次性渲染过多节点
- 图片加载
  - 使用懒加载与占位符，降低首屏压力

## 故障排查指南
- 常见问题
  - 生成失败：检查提示词是否为空、模型是否可用、尺寸是否符合平台限制
  - 列表不刷新：确认回调是否触发、分页参数是否正确
  - Midjourney 二次操作：确认 customId 是否有效、任务状态是否完成
- 建议步骤
  - 打开网络面板查看请求与响应
  - 在详情页核对平台、模型、参数
  - 清理本地缓存后重试

章节来源
- [apps/web-antd/src/views/ai/image/index/modules/detail.vue:61-101](file://apps/web-antd/src/views/ai/image/index/modules/detail.vue#L61-L101)
- [apps/web-ele/src/views/ai/image/index/modules/detail.vue:61-101](file://apps/web-ele/src/views/ai/image/index/modules/detail.vue#L61-L101)

## 结论
本方案以清晰的模块划分与统一的 API 设计，覆盖了文本到图像生成、平台专属参数与操作、图片管理与下载等核心需求。通过参数持久化与分页加载等手段，兼顾易用性与性能。建议在生产环境中结合后端队列与缓存策略进一步优化吞吐与稳定性。

## 附录

### 接口清单与参数说明

- 生成图片
  - 方法：POST
  - 路径：/ai/image/draw
  - 请求体字段：提示词、模型 ID、风格、宽、高、扩展参数
  - 用途：通用/平台通用生成

- Midjourney 专属
  - 生成：POST /ai/image/midjourney/imagine
    - 字段：提示词、模型 ID、宽、高、版本、参考图（可选）
  - 操作：POST /ai/image/midjourney/action
    - 字段：图片 ID、动作标识 customId

- 我的记录
  - 分页：GET /ai/image/my-page
  - 详情：GET /ai/image/get-my
  - 批量：GET /ai/image/my-list-by-ids
  - 删除：DELETE /ai/image/delete-my

- 管理端
  - 分页：GET /ai/image/page
  - 更新公开状态：PUT /ai/image/update
  - 删除：DELETE /ai/image/delete

章节来源
- [apps/web-antd/src/api/ai/image/index.ts:57-115](file://apps/web-antd/src/api/ai/image/index.ts#L57-L115)
- [apps/web-ele/src/api/ai/image/index.ts:57-115](file://apps/web-ele/src/api/ai/image/index.ts#L57-L115)

### 生成参数配置速查
- 通用：提示词、模型、风格、宽、高、扩展参数
- Stable Diffusion：采样器、步数、引导系数、随机因子、尺寸
- Midjourney：尺寸、版本、参考图、customId 动作

章节来源
- [apps/web-antd/src/views/ai/image/index/modules/common/index.vue:162-218](file://apps/web-antd/src/views/ai/image/index/modules/common/index.vue#L162-L218)
- [apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue:162-301](file://apps/web-antd/src/views/ai/image/index/modules/stable-diffusion/index.vue#L162-L301)
- [apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue:88-136](file://apps/web-antd/src/views/ai/image/index/modules/midjourney/index.vue#L88-L136)
- [packages/constants/src/biz-ai-enum.ts:98-139](file://packages/constants/src/biz-ai-enum.ts#L98-L139)
- [packages/constants/src/biz-ai-enum.ts:141-242](file://packages/constants/src/biz-ai-enum.ts#L141-L242)

### 缓存策略与实现
- 抽象接口：IStorageCache，支持设置/获取/移除/清空，以及过期时间
- 实现：storage-manager.ts 提供本地存储封装
- 建议：将最近一次生成参数持久化，过期时间根据业务设定

章节来源
- [packages/@core/base/shared/src/cache/types.ts:1-17](file://packages/@core/base/shared/src/cache/types.ts#L1-L17)
- [packages/@core/base/shared/src/cache/storage-manager.ts](file://packages/@core/base/shared/src/cache/storage-manager.ts)