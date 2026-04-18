# 业务 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)
- [apps/web-antd/src/api/ai/chat/conversation/index.ts](file://apps/web-antd/src/api/ai/chat/conversation/index.ts)
- [apps/web-antd/src/api/ai/chat/message/index.ts](file://apps/web-antd/src/api/ai/chat/message/index.ts)
- [apps/web-antd/src/api/ai/image/index.ts](file://apps/web-antd/src/api/ai/image/index.ts)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts](file://apps/web-antd/src/api/ai/knowledge/document/index.ts)
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts)
- [apps/web-antd/src/api/ai/mindmap/index.ts](file://apps/web-antd/src/api/ai/mindmap/index.ts)
- [apps/web-antd/src/api/ai/model/apiKey/index.ts](file://apps/web-antd/src/api/ai/model/apiKey/index.ts)
- [apps/web-antd/src/api/ai/model/chatRole/index.ts](file://apps/web-antd/src/api/ai/model/chatRole/index.ts)
- [apps/web-antd/src/api/ai/model/model/index.ts](file://apps/web-antd/src/api/ai/model/model/index.ts)
- [apps/web-antd/src/api/ai/model/tool/index.ts](file://apps/web-antd/src/api/ai/model/tool/index.ts)
- [apps/web-antd/src/api/ai/music/index.ts](file://apps/web-antd/src/api/ai/music/index.ts)
- [apps/web-antd/src/api/ai/workflow/index.ts](file://apps/web-antd/src/api/ai/workflow/index.ts)
- [apps/web-antd/src/api/ai/write/index.ts](file://apps/web-antd/src/api/ai/write/index.ts)
- [apps/web-antd/src/api/bpm/category/index.ts](file://apps/web-antd/src/api/bpm/category/index.ts)
- [apps/web-antd/src/api/bpm/definition/index.ts](file://apps/web-antd/src/api/bpm/definition/index.ts)
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/api/bpm/model/index.ts](file://apps/web-antd/src/api/bpm/model/index.ts)
- [apps/web-antd/src/api/bpm/processInstance/index.ts](file://apps/web-antd/src/api/bpm/processInstance/index.ts)
- [apps/web-antd/src/api/bpm/task/index.ts](file://apps/web-antd/src/api/bpm/task/index.ts)
- [apps/web-antd/src/api/crm/business/index.ts](file://apps/web-antd/src/api/crm/business/index.ts)
- [apps/web-antd/src/api/crm/clue/index.ts](file://apps/web-antd/src/api/crm/clue/index.ts)
- [apps/web-antd/src/api/crm/contact/index.ts](file://apps/web-antd/src/api/crm/contact/index.ts)
- [apps/web-antd/src/api/crm/contract/index.ts](file://apps/web-antd/src/api/crm/contract/index.ts)
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
- [apps/web-antd/src/api/crm/followup/index.ts](file://apps/web-antd/src/api/crm/followup/index.ts)
- [apps/web-antd/src/api/crm/operateLog/index.ts](file://apps/web-antd/src/api/crm/operateLog/index.ts)
- [apps/web-antd/src/api/crm/product/index.ts](file://apps/web-antd/src/api/crm/product/index.ts)
- [apps/web-antd/src/api/crm/receivable/index.ts](file://apps/web-antd/src/api/crm/receivable/index.ts)
- [apps/web-antd/src/api/crm/statistics/index.ts](file://apps/web-antd/src/api/crm/statistics/index.ts)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-antd/src/api/erp/finance/subject/index.ts](file://apps/web-antd/src/api/erp/finance/subject/index.ts)
- [apps/web-antd/src/api/erp/product/index.ts](file://apps/web-antd/src/api/erp/product/index.ts)
- [apps/web-antd/src/api/erp/purchase/order/index.ts](file://apps/web-antd/src/api/erp/purchase/order/index.ts)
- [apps/web-antd/src/api/erp/purchase/plan/index.ts](file://apps/web-antd/src/api/erp/purchase/plan/index.ts)
- [apps/web-antd/src/api/erp/sale/order/index.ts](file://apps/web-antd/src/api/erp/sale/order/index.ts)
- [apps/web-antd/src/api/erp/sale/plan/index.ts](file://apps/web-antd/src/api/erp/sale/plan/index.ts)
- [apps/web-antd/src/api/erp/stock/in/index.ts](file://apps/web-antd/src/api/erp/stock/in/index.ts)
- [apps/web-antd/src/api/erp/stock/out/index.ts](file://apps/web-antd/src/api/erp/stock/out/index.ts)
- [apps/web-antd/src/api/erp/stock/transfer/index.ts](file://apps/web-antd/src/api/erp/stock/transfer/index.ts)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts)
- [apps/web-antd/src/api/member/user/index.ts](file://apps/web-antd/src/api/member/user/index.ts)
- [apps/web-antd/src/api/mp/mpAccount/index.ts](file://apps/web-antd/src/api/mp/mpAccount/index.ts)
- [apps/web-antd/src/api/mp/mpArticle/index.ts](file://apps/web-antd/src/api/mp/mpArticle/index.ts)
- [apps/web-antd/src/api/mp/mpMenu/index.ts](file://apps/web-antd/src/api/mp/mpMenu/index.ts)
- [apps/web-antd/src/api/mp/mpMaterial/index.ts](file://apps/web-antd/src/api/mp/mpMaterial/index.ts)
- [apps/web-antd/src/api/pay/payOrder/index.ts](file://apps/web-antd/src/api/pay/payOrder/index.ts)
- [apps/web-antd/src/api/system/dict/index.ts](file://apps/web-antd/src/api/system/dict/index.ts)
- [apps/web-antd/src/api/system/menu/index.ts](file://apps/web-antd/src/api/system/menu/index.ts)
- [apps/web-antd/src/api/system/role/index.ts](file://apps/web-antd/src/api/system/role/index.ts)
- [apps/web-antd/src/api/system/user/index.ts](file://apps/web-antd/src/api/system/user/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/dept/index.ts](file://apps/web-antd/src/api/system/dept/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/datascope/index.ts](file://apps/web-antd/src/api/system/datascope/index.ts)
- [apps/web-antd/src/api/system/notice/index.ts](file://apps/web-antd/src/api/system/notice/index.ts)
- [apps/web-antd/src/api/system/operlog/index.ts](file://apps/web-antd/src/api/system/operlog/index.ts)
- [apps/web-antd/src/api/system/tenant/index.ts](file://apps/web-antd/src/api/system/tenant/index.ts)
- [apps/web-antd/src/api/system/tenantPackage/index.ts](file://apps/web-antd/src/api/system/tenantPackage/index.ts)
- [apps/web-antd/src/api/system/codegen/index.ts](file://apps/web-antd/src/api/system/codegen/index.ts)
- [apps/web-antd/src/api/system/job/index.ts](file://apps/web-antd/src/api/system/job/index.ts)
- [apps/web-antd/src/api/system/jobLog/index.ts](file://apps/web-antd/src/api/system/jobLog/index.ts)
- [apps/web-antd/src/api/system/file/index.ts](file://apps/web-antd/src/api/system/file/index.ts)
- [apps/web-antd/src/api/system/redis/index.ts](file://apps/web-antd/src/api/system/redis/index.ts)
- [apps/web-antd/src/api/system/apiAccessLog/index.ts](file://apps/web-antd/src/api/system/apiAccessLog/index.ts)
- [apps/web-antd/src/api/system/apiErrorLog/index.ts](file://apps/web-antd/src/api/system/apiErrorLog/index.ts)
- [apps/web-antd/src/api/system/dataSourceConfig/index.ts](file://apps/web-antd/src/api/system/dataSourceConfig/index.ts)
- [apps/web-antd/src/api/system/demo/index.ts](file://apps/web-antd/src/api/system/demo/index.ts)
- [apps/web-antd/src/api/system/fileConfig/index.ts](file://apps/web-antd/src/api/system/fileConfig/index.ts)
- [apps/web-antd/src/api/system/oss/index.ts](file://apps/web-antd/src/api/system/oss/index.ts)
- [apps/web-antd/src/api/system/tenant/index.ts](file://apps/web-antd/src/api/system/tenant/index.ts)
- [apps/web-antd/src/api/system/tenantPackage/index.ts](file://apps/web-antd/src/api/system/tenantPackage/index.ts)
- [apps/web-antd/src/api/system/codegen/index.ts](file://apps/web-antd/src/api/system/codegen/index.ts)
- [apps/web-antd/src/api/system/job/index.ts](file://apps/web-antd/src/api/system/job/index.ts)
- [apps/web-antd/src/api/system/jobLog/index.ts](file://apps/web-antd/src/api/system/jobLog/index.ts)
- [apps/web-antd/src/api/system/file/index.ts](file://apps/web-antd/src/api/system/file/index.ts)
- [apps/web-antd/src/api/system/redis/index.ts](file://apps/web-antd/src/api/system/redis/index.ts)
- [apps/web-antd/src/api/system/apiAccessLog/index.ts](file://apps/web-antd/src/api/system/apiAccessLog/index.ts)
- [apps/web-antd/src/api/system/apiErrorLog/index.ts](file://apps/web-antd/src/api/system/apiErrorLog/index.ts)
- [apps/web-antd/src/api/system/dataSourceConfig/index.ts](file://apps/web-antd/src/api/system/dataSourceConfig/index.ts)
- [apps/web-antd/src/api/system/demo/index.ts](file://apps/web-antd/src/api/system/demo/index.ts)
- [apps/web-antd/src/api/system/fileConfig/index.ts](file://apps/web-antd/src/api/system/fileConfig/index.ts)
- [apps/web-antd/src/api/system/oss/index.ts](file://apps/web-antd/src/api/system/oss/index.ts)
- [apps/web-antd/src/api/system/tenant/index.ts](file://apps/web-antd/src/api/system/tenant/index.ts)
- [apps/web-antd/src/api/system/tenantPackage/index.ts](file://apps/web-antd/src/api/system/tenantPackage/index.ts)
- [apps/web-antd/src/api/system/codegen/index.ts](file://apps/web-antd/src/api/system/codegen/index.ts)
- [apps/web-antd/src/api/system/job/index.ts](file://apps/web-antd/src/api/system/job/index.ts)
- [apps/web-antd/src/api/system/jobLog/index.ts](file://apps/web-antd/src/api/system/jobLog/index.ts)
- [apps/web-antd/src/api/system/file/index.ts](file://apps/web-antd/src/api/system/file/index.ts)
- [apps/web-antd/src/api/system/redis/index.ts](file://apps/web-antd/src/api/system/redis/index.ts)
- [apps/web-antd/src/api/system/apiAccessLog/index.ts](file://apps/web-antd/src/api/system/apiAccessLog/index.ts)
- [apps/web-antd/src/api/system/apiErrorLog/index.ts](file://apps/web-antd/src/api/system/apiErrorLog/index.ts)
- [apps/web-antd/src/api/system/dataSourceConfig/index.ts](file://apps/web-antd/src/api/system/dataSourceConfig/index.ts)
- [apps/web-antd/src/api/system/demo/index.ts](file://apps/web-antd/src/api/system/demo/index.ts)
- [apps/web-antd/src/api/system/fileConfig/index.ts](file://apps/web-antd/src/api/system/fileConfig/index.ts)
- [apps/web-antd/src/api/system/oss/index.ts](file://apps/web-antd/src/api/system/oss/index.ts)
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
本文件面向 Element Plus 应用中的业务 API 模块，系统性梳理并说明各业务模块的接口设计原则、统一请求封装、接口规范与使用方法。涵盖以下业务域：
- AI 智能助手：聊天、知识库、模型、图像、音乐、思维导图、工作流、写作等
- BPM 工作流：流程分类、定义、表单、实例、任务、监听器、表达式、OA 请假等
- CRM 客户关系：线索、客户、联系人、商机、合同、回款、产品、跟进、统计、操作日志等
- ERP 企业资源：财务、采购、销售、库存、产品等
- 会员管理：用户等
- 小程序：公众号账号、素材、文章、菜单等
- 支付系统：支付订单等
- 系统管理：字典、菜单、角色、用户、配置、日志、部门、岗位、数据范围、通知、租户、代码生成、定时任务、文件、Redis、API 访问/错误日志、数据源配置、演示、文件配置、对象存储等

本文件同时提供调用流程图、类图与常见问题排查建议，帮助开发者快速理解与集成。

## 项目结构
业务 API 模块采用按“领域+功能”分层组织，统一通过请求客户端封装，实现鉴权、加密、响应标准化与错误处理。

```mermaid
graph TB
subgraph "前端应用"
A["apps/web-antd/src/api/request.ts<br/>统一请求客户端与拦截器"]
B["apps/web-antd/src/api/core/*<br/>核心能力：鉴权、索引等"]
C["apps/web-antd/src/api/*/index.ts<br/>各业务模块 API"]
end
subgraph "后端服务"
S["后端接口服务"]
end
A --> S
B --> A
C --> A
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

## 核心组件
- 统一请求客户端与拦截器
  - 请求头注入：Authorization、Accept-Language、tenant-id、visit-tenant-id
  - GET 请求防缓存：Cache-Control、Pragma
  - 请求体加密：按 isEncrypt 头决定是否加密请求体
  - 响应解密：根据加密头自动解密字符串响应
  - 响应标准化：默认 code/data 字段映射，成功码为 0
  - 认证与刷新：支持刷新令牌与重新认证
  - 错误提示：统一错误消息提示，避免重复提示 401
- 核心能力
  - 鉴权：刷新令牌接口用于续期
  - 索引：导出各模块 API 的聚合入口

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)

## 架构总览
下图展示了前端业务 API 的调用链路与关键交互点。

```mermaid
sequenceDiagram
participant V as "视图/页面"
participant M as "业务模块API"
participant R as "请求客户端"
participant S as "后端服务"
V->>M : 调用业务方法(传入参数)
M->>R : 发起HTTP请求(携带头 : 租户/语言/鉴权/加密)
R->>S : 发送请求(含防缓存/加密)
S-->>R : 返回响应(含加密头/标准结构)
R->>R : 响应解密/标准化/错误处理
R-->>M : 返回标准化数据
M-->>V : 返回业务结果
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

## 详细组件分析

### AI 智能助手
- 设计原则
  - 模块化：聊天、知识库、模型、图像、音乐、思维导图、工作流、写作等子模块独立封装
  - 统一请求：各子模块均通过统一请求客户端发起请求
  - 数据标准化：遵循统一响应结构与错误处理
- 关键接口（示例）
  - 聊天对话：查询、创建、删除、分页等
  - 聊天消息：发送、历史、分页等
  - 知识库：文档、知识条目、分段等
  - 模型：API Key、聊天角色、模型、工具等
  - 图像、音乐、思维导图、工作流、写作：对应具体业务能力
- 使用方法
  - 在页面中导入对应模块 API 方法，传入参数并处理返回结果
  - 对于需要加密的敏感数据，可在请求头设置加密标志
- 典型调用序列（以“聊天对话”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant Conv as "AI聊天对话API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>Conv : 查询对话列表(params)
Conv->>Req : 发起请求(带租户/语言/鉴权)
Req->>S : GET /ai/chat/conversation
S-->>Req : 返回标准化数据
Req-->>Conv : 解密/标准化
Conv-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-50](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L50)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-50](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-50](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-50](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:1-50](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:1-50](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/model/apiKey/index.ts:1-50](file://apps/web-antd/src/api/ai/model/apiKey/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/model/chatRole/index.ts:1-50](file://apps/web-antd/src/api/ai/model/chatRole/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/model/model/index.ts:1-50](file://apps/web-antd/src/api/ai/model/model/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/model/tool/index.ts:1-50](file://apps/web-antd/src/api/ai/model/tool/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/image/index.ts:1-50](file://apps/web-antd/src/api/ai/image/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/music/index.ts:1-50](file://apps/web-antd/src/api/ai/music/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-50](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/workflow/index.ts:1-50](file://apps/web-antd/src/api/ai/workflow/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/write/index.ts:1-50](file://apps/web-antd/src/api/ai/write/index.ts#L1-L50)

### BPM 工作流
- 设计原则
  - 分层清晰：分类、定义、表单、模型、实例、任务、监听器、表达式、OA 请假等
  - 统一请求：所有接口通过统一客户端
  - 响应一致：遵循统一结构与错误处理
- 关键接口（示例）
  - 流程分类：增删改查、启用/停用
  - 流程定义：部署、挂起/激活、导出/导入
  - 表单：自定义表单管理
  - 实例：启动、查询、流转、终止
  - 任务：签收、委派、转办、完成、撤回
  - 监听器、表达式、OA 请假等
- 使用方法
  - 页面导入对应模块 API，按需调用；注意流程实例与任务状态流转的前置条件
- 典型调用序列（以“流程实例”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant Inst as "BPM流程实例API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>Inst : 启动流程(流程Key, 表单数据)
Inst->>Req : 发起请求
Req->>S : POST /bpm/processInstance/start
S-->>Req : 返回实例ID/状态
Req-->>Inst : 标准化响应
Inst-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-120](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/bpm/category/index.ts:1-50](file://apps/web-antd/src/api/bpm/category/index.ts#L1-L50)
- [apps/web-antd/src/api/bpm/definition/index.ts:1-50](file://apps/web-antd/src/api/bpm/definition/index.ts#L1-L50)
- [apps/web-antd/src/api/bpm/form/index.ts:1-50](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L50)
- [apps/web-antd/src/api/bpm/model/index.ts:1-50](file://apps/web-antd/src/api/bpm/model/index.ts#L1-L50)
- [apps/web-antd/src/api/bpm/processInstance/index.ts:1-120](file://apps/web-antd/src/api/bpm/processInstance/index.ts#L1-L120)
- [apps/web-antd/src/api/bpm/task/index.ts:1-50](file://apps/web-antd/src/api/bpm/task/index.ts#L1-L50)

### CRM 客户关系
- 设计原则
  - 以客户为中心：线索、客户、联系人、商机、合同、回款、产品、跟进、统计、操作日志
  - 统一请求与响应
- 关键接口（示例）
  - 线索：新建、分配、转化、跟进
  - 客户：建档、变更、合并、标签
  - 联系人：主联系人、多联系人管理
  - 商机：阶段推进、报价、成交/流失
  - 合同：签署、生效、执行、结算
  - 回款：计划、实收、核销
  - 产品：价格、库存联动
  - 跟进：记录、提醒、分享
  - 统计：漏斗、排行、趋势
  - 操作日志：审计追踪
- 使用方法
  - 根据业务流程依次调用相关接口；注意数据一致性与权限控制
- 典型调用序列（以“客户”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant Cust as "CRM客户API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>Cust : 新建客户(基础信息)
Cust->>Req : 发起请求
Req->>S : POST /crm/customer
S-->>Req : 返回客户ID/状态
Req-->>Cust : 标准化响应
Cust-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-120](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/crm/clue/index.ts:1-50](file://apps/web-antd/src/api/crm/clue/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/customer/index.ts:1-120](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L120)
- [apps/web-antd/src/api/crm/contact/index.ts:1-50](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/business/index.ts:1-50](file://apps/web-antd/src/api/crm/business/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/contract/index.ts:1-50](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/receivable/index.ts:1-50](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/product/index.ts:1-50](file://apps/web-antd/src/api/crm/product/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/followup/index.ts:1-50](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/statistics/index.ts:1-50](file://apps/web-antd/src/api/crm/statistics/index.ts#L1-L50)
- [apps/web-antd/src/api/crm/operateLog/index.ts:1-50](file://apps/web-antd/src/api/crm/operateLog/index.ts#L1-L50)

### ERP 企业资源
- 设计原则
  - 财务、采购、销售、库存、产品等模块职责清晰
  - 统一请求与响应
- 关键接口（示例）
  - 财务：会计科目、账户
  - 采购：请购、订单、入库
  - 销售：报价、订单、出库
  - 库存：入库、出库、调拨、盘点、仓库
  - 产品：档案、价格、成本
- 使用方法
  - 严格遵循业务流程与审批流；注意期初期末结转与反记账
- 典型调用序列（以“采购订单”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant PO as "ERP采购订单API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>PO : 创建订单(供应商/明细/金额)
PO->>Req : 发起请求
Req->>S : POST /erp/purchase/order
S-->>Req : 返回订单号/状态
Req-->>PO : 标准化响应
PO-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/erp/purchase/order/index.ts:1-120](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/erp/finance/account/index.ts:1-50](file://apps/web-antd/src/api/erp/finance/account/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/finance/subject/index.ts:1-50](file://apps/web-antd/src/api/erp/finance/subject/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/purchase/order/index.ts:1-120](file://apps/web-antd/src/api/erp/purchase/order/index.ts#L1-L120)
- [apps/web-antd/src/api/erp/purchase/plan/index.ts:1-50](file://apps/web-antd/src/api/erp/purchase/plan/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/sale/order/index.ts:1-120](file://apps/web-antd/src/api/erp/sale/order/index.ts#L1-L120)
- [apps/web-antd/src/api/erp/sale/plan/index.ts:1-50](file://apps/web-antd/src/api/erp/sale/plan/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/stock/in/index.ts:1-50](file://apps/web-antd/src/api/erp/stock/in/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/stock/out/index.ts:1-50](file://apps/web-antd/src/api/erp/stock/out/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/stock/transfer/index.ts:1-50](file://apps/web-antd/src/api/erp/stock/transfer/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/stock/warehouse/index.ts:1-50](file://apps/web-antd/src/api/erp/stock/warehouse/index.ts#L1-L50)
- [apps/web-antd/src/api/erp/product/index.ts:1-50](file://apps/web-antd/src/api/erp/product/index.ts#L1-L50)

### 会员管理
- 设计原则
  - 用户维度：用户信息、等级、权益、积分、账户等
  - 统一请求与响应
- 关键接口（示例）
  - 用户：注册、登录、资料、等级、积分、账户
- 使用方法
  - 结合系统登录态与权限体系使用
- 典型调用序列（以“用户”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant User as "会员用户API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>User : 更新用户资料(昵称/头像/手机)
User->>Req : 发起请求
Req->>S : PUT /member/user
S-->>Req : 返回更新结果
Req-->>User : 标准化响应
User-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/member/user/index.ts:1-120](file://apps/web-antd/src/api/member/user/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/member/user/index.ts:1-120](file://apps/web-antd/src/api/member/user/index.ts#L1-L120)

### 小程序
- 设计原则
  - 公众号账号、素材、文章、菜单等模块职责清晰
  - 统一请求与响应
- 关键接口（示例）
  - 公众号账号：配置、授权
  - 素材：上传、管理
  - 文章：发布、编辑
  - 菜单：创建、同步
- 使用方法
  - 注意微信平台的限制与回调校验
- 典型调用序列（以“公众号账号”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant Acc as "小程序账号API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>Acc : 配置公众号(名称/AppID/AppSecret)
Acc->>Req : 发起请求
Req->>S : POST /mp/mpAccount
S-->>Req : 返回配置结果
Req-->>Acc : 标准化响应
Acc-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/mp/mpAccount/index.ts:1-120](file://apps/web-antd/src/api/mp/mpAccount/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/mp/mpAccount/index.ts:1-120](file://apps/web-antd/src/api/mp/mpAccount/index.ts#L1-L120)
- [apps/web-antd/src/api/mp/mpArticle/index.ts:1-50](file://apps/web-antd/src/api/mp/mpArticle/index.ts#L1-L50)
- [apps/web-antd/src/api/mp/mpMenu/index.ts:1-50](file://apps/web-antd/src/api/mp/mpMenu/index.ts#L1-L50)
- [apps/web-antd/src/api/mp/mpMaterial/index.ts:1-50](file://apps/web-antd/src/api/mp/mpMaterial/index.ts#L1-L50)

### 支付系统
- 设计原则
  - 支付订单：创建、查询、回调、退款、关闭
  - 统一请求与响应
- 关键接口（示例）
  - 支付订单：下单、支付、查询、关闭、退款
- 使用方法
  - 注意回调签名验证与幂等处理
- 典型调用序列（以“支付订单”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant Pay as "支付订单API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>Pay : 创建支付订单(金额/商品/渠道)
Pay->>Req : 发起请求
Req->>S : POST /pay/payOrder
S-->>Req : 返回支付链接/二维码
Req-->>Pay : 标准化响应
Pay-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/pay/payOrder/index.ts:1-120](file://apps/web-antd/src/api/pay/payOrder/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/pay/payOrder/index.ts:1-120](file://apps/web-antd/src/api/pay/payOrder/index.ts#L1-L120)

### 系统管理
- 设计原则
  - 字典、菜单、角色、用户、配置、日志、部门、岗位、数据范围、通知、租户、代码生成、定时任务、文件、Redis、API 访问/错误日志、数据源配置、演示、文件配置、对象存储等
  - 统一请求与响应
- 关键接口（示例）
  - 字典：字典类型、字典数据
  - 菜单：路由菜单、按钮权限
  - 角色：角色管理、权限分配
  - 用户：用户管理、状态变更
  - 配置：参数配置、动态配置
  - 日志：登录日志、操作日志、异常日志
  - 部门、岗位、数据范围、通知
  - 租户：租户管理、套餐
  - 代码生成：表结构生成、模板
  - 定时任务：任务管理、日志
  - 文件：文件上传、下载、删除
  - Redis：键值管理
  - API 访问/错误日志：审计
  - 数据源配置、演示、文件配置、对象存储
- 使用方法
  - 严格遵循权限与审计要求
- 典型调用序列（以“用户”为例）

```mermaid
sequenceDiagram
participant Page as "页面"
participant User as "系统用户API"
participant Req as "请求客户端"
participant S as "后端服务"
Page->>User : 创建用户(用户名/角色/部门)
User->>Req : 发起请求
Req->>S : POST /system/user
S-->>Req : 返回用户ID/状态
Req-->>User : 标准化响应
User-->>Page : 返回结果
```

图表来源
- [apps/web-antd/src/api/system/user/index.ts:1-120](file://apps/web-antd/src/api/system/user/index.ts#L1-L120)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/system/dict/index.ts:1-50](file://apps/web-antd/src/api/system/dict/index.ts#L1-L50)
- [apps/web-antd/src/api/system/menu/index.ts:1-50](file://apps/web-antd/src/api/system/menu/index.ts#L1-L50)
- [apps/web-antd/src/api/system/role/index.ts:1-50](file://apps/web-antd/src/api/system/role/index.ts#L1-L50)
- [apps/web-antd/src/api/system/user/index.ts:1-120](file://apps/web-antd/src/api/system/user/index.ts#L1-L120)
- [apps/web-antd/src/api/system/config/index.ts:1-50](file://apps/web-antd/src/api/system/config/index.ts#L1-L50)
- [apps/web-antd/src/api/system/log/index.ts:1-50](file://apps/web-antd/src/api/system/log/index.ts#L1-L50)
- [apps/web-antd/src/api/system/dept/index.ts:1-50](file://apps/web-antd/src/api/system/dept/index.ts#L1-L50)
- [apps/web-antd/src/api/system/post/index.ts:1-50](file://apps/web-antd/src/api/system/post/index.ts#L1-L50)
- [apps/web-antd/src/api/system/datascope/index.ts:1-50](file://apps/web-antd/src/api/system/datascope/index.ts#L1-L50)
- [apps/web-antd/src/api/system/notice/index.ts:1-50](file://apps/web-antd/src/api/system/notice/index.ts#L1-L50)
- [apps/web-antd/src/api/system/operlog/index.ts:1-50](file://apps/web-antd/src/api/system/operlog/index.ts#L1-L50)
- [apps/web-antd/src/api/system/tenant/index.ts:1-50](file://apps/web-antd/src/api/system/tenant/index.ts#L1-L50)
- [apps/web-antd/src/api/system/tenantPackage/index.ts:1-50](file://apps/web-antd/src/api/system/tenantPackage/index.ts#L1-L50)
- [apps/web-antd/src/api/system/codegen/index.ts:1-50](file://apps/web-antd/src/api/system/codegen/index.ts#L1-L50)
- [apps/web-antd/src/api/system/job/index.ts:1-50](file://apps/web-antd/src/api/system/job/index.ts#L1-L50)
- [apps/web-antd/src/api/system/jobLog/index.ts:1-50](file://apps/web-antd/src/api/system/jobLog/index.ts#L1-L50)
- [apps/web-antd/src/api/system/file/index.ts:1-50](file://apps/web-antd/src/api/system/file/index.ts#L1-L50)
- [apps/web-antd/src/api/system/redis/index.ts:1-50](file://apps/web-antd/src/api/system/redis/index.ts#L1-L50)
- [apps/web-antd/src/api/system/apiAccessLog/index.ts:1-50](file://apps/web-antd/src/api/system/apiAccessLog/index.ts#L1-L50)
- [apps/web-antd/src/api/system/apiErrorLog/index.ts:1-50](file://apps/web-antd/src/api/system/apiErrorLog/index.ts#L1-L50)
- [apps/web-antd/src/api/system/dataSourceConfig/index.ts:1-50](file://apps/web-antd/src/api/system/dataSourceConfig/index.ts#L1-L50)
- [apps/web-antd/src/api/system/demo/index.ts:1-50](file://apps/web-antd/src/api/system/demo/index.ts#L1-L50)
- [apps/web-antd/src/api/system/fileConfig/index.ts:1-50](file://apps/web-antd/src/api/system/fileConfig/index.ts#L1-L50)
- [apps/web-antd/src/api/system/oss/index.ts:1-50](file://apps/web-antd/src/api/system/oss/index.ts#L1-L50)

## 依赖分析
- 组件耦合
  - 各业务模块仅依赖统一请求客户端与核心能力
  - 核心能力依赖鉴权与配置
- 外部依赖
  - @vben/request：请求客户端与拦截器
  - @vben/hooks、@vben/preferences、@vben/stores、@vben/utils：环境、偏好、状态与工具
  - UI 框架的消息组件：Ant Design Vue 或 Element Plus
- 循环依赖
  - 通过模块化与导出聚合避免循环依赖

```mermaid
graph LR
A["apps/web-antd/src/api/request.ts"] --> B["@vben/request"]
A --> C["@vben/hooks"]
A --> D["@vben/preferences"]
A --> E["@vben/stores"]
A --> F["@vben/utils"]
G["apps/web-antd/src/api/core/*"] --> A
H["apps/web-antd/src/api/*/index.ts"] --> A
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)

## 性能考虑
- 请求缓存控制：GET 请求强制禁用缓存，确保数据实时性
- 响应类型优化：对二进制响应（如导出）直接透传，减少不必要的 JSON 解析
- 加密开销：仅在必要时启用请求/响应加密，避免影响性能
- 统一错误处理：集中处理错误消息，减少重复判断与提示

## 故障排查指南
- 401 未登录
  - 现象：出现“账号未登录”提示且自动跳转登录
  - 处理：检查鉴权状态与刷新令牌逻辑；避免重复提示
- 刷新令牌失败
  - 现象：刷新失败导致重新认证
  - 处理：确认刷新令牌可用与网络连通；检查后端返回结构
- 响应解密失败
  - 现象：响应数据解密报错
  - 处理：确认加密头与密钥配置；检查后端加密策略
- 请求加密失败
  - 现象：请求数据加密异常
  - 处理：检查 isEncrypt 头与加密参数；确认密钥与算法

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 结论
本业务 API 模块通过统一请求客户端与拦截器，实现了跨业务域的一致性与可维护性。各模块遵循相同的接口规范与错误处理策略，便于扩展与集成。建议在新增模块时复用现有封装，保持风格一致。

## 附录
- 接口规范摘要
  - 响应结构：统一 code/data 字段，成功码为 0
  - 请求头：Authorization、Accept-Language、tenant-id、visit-tenant-id
  - 加密：按需启用请求/响应加密
  - 错误处理：统一错误消息提示，避免重复提示 401
- 常见业务场景
  - 登录与鉴权：通过核心鉴权接口完成
  - 数据查询：GET 请求，禁用缓存
  - 文件导出：设置二进制响应类型，直接接收文件流
  - 敏感数据传输：启用请求加密并在响应解密