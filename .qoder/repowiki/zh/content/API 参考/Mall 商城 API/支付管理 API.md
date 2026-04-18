# 支付管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/pay/app/index.ts](file://apps/web-antd/src/api/pay/app/index.ts)
- [apps/web-antd/src/api/pay/channel/index.ts](file://apps/web-antd/src/api/pay/channel/index.ts)
- [apps/web-antd/src/views/pay/app/index.vue](file://apps/web-antd/src/views/pay/app/index.vue)
- [apps/web-antd/src/views/pay/cashier/index.vue](file://apps/web-antd/src/views/pay/cashier/index.vue)
- [apps/web-antd/src/views/pay/refund/index.vue](file://apps/web-antd/src/views/pay/refund/index.vue)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)
- [apps/web-antd/src/views/pay/app/modules/channel-form.vue](file://apps/web-antd/src/views/pay/app/modules/channel-form.vue)
- [apps/web-antd/src/views/pay/cashier/data.ts](file://apps/web-antd/src/views/pay/cashier/data.ts)
- [apps/web-antd/src/views/pay/refund/modules/detail.vue](file://apps/web-antd/src/views/pay/refund/modules/detail.vue)
- [apps/web-antd/src/api/erp/finance/payment/index.ts](file://apps/web-antd/src/api/erp/finance/payment/index.ts)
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
本文件面向支付管理相关 API 的技术文档与集成方案，覆盖支付渠道配置、支付订单创建与查询、支付回调处理、退款申请与审核、转账管理等能力。文档基于仓库中的前端支付模块与 API 定义，梳理接口规范、数据模型、交互流程与安全建议，并提供可视化图示帮助理解。

## 项目结构
支付功能主要分布在以下位置：
- 前端 API 模块：apps/web-antd/src/api/pay 下按业务域划分（app、channel、order、refund 等）
- 前端视图模块：apps/web-antd/src/views/pay 下按页面划分（app 应用管理、cashier 收银台、refund 退款管理等）
- ERP 财务付款管理：apps/web-antd/src/api/erp/finance/payment/index.ts（用于企业内部财务付款）

```mermaid
graph TB
subgraph "前端视图"
V_App["视图: 支付应用管理<br/>apps/web-antd/src/views/pay/app/index.vue"]
V_Cashier["视图: 收银台<br/>apps/web-antd/src/views/pay/cashier/index.vue"]
V_Refund["视图: 退款管理<br/>apps/web-antd/src/views/pay/refund/index.vue"]
end
subgraph "前端 API"
A_App["API: 支付应用<br/>apps/web-antd/src/api/pay/app/index.ts"]
A_Channel["API: 支付渠道<br/>apps/web-antd/src/api/pay/channel/index.ts"]
A_Order["API: 支付订单<br/>apps/web-antd/src/api/pay/order/index.ts"]
A_Refund["API: 退款<br/>apps/web-antd/src/api/pay/refund/index.ts"]
end
subgraph "ERP 财务"
ERP_Payment["API: 财务付款<br/>apps/web-antd/src/api/erp/finance/payment/index.ts"]
end
V_App --> A_App
V_App --> A_Channel
V_Cashier --> A_Order
V_Refund --> A_Refund
V_Cashier --> A_Order
V_App --> ERP_Payment
```

图表来源
- [apps/web-antd/src/views/pay/app/index.vue:1-265](file://apps/web-antd/src/views/pay/app/index.vue#L1-L265)
- [apps/web-antd/src/views/pay/cashier/index.vue:1-398](file://apps/web-antd/src/views/pay/cashier/index.vue#L1-L398)
- [apps/web-antd/src/views/pay/refund/index.vue:1-125](file://apps/web-antd/src/views/pay/refund/index.vue#L1-L125)
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L91)

章节来源
- [apps/web-antd/src/views/pay/app/index.vue:1-265](file://apps/web-antd/src/views/pay/app/index.vue#L1-L265)
- [apps/web-antd/src/views/pay/cashier/index.vue:1-398](file://apps/web-antd/src/views/pay/cashier/index.vue#L1-L398)
- [apps/web-antd/src/views/pay/refund/index.vue:1-125](file://apps/web-antd/src/views/pay/refund/index.vue#L1-L125)
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L91)

## 核心组件
- 支付应用管理：提供应用的增删改查、状态变更、渠道配置入口
- 支付渠道配置：按应用维度配置不同支付渠道（如支付宝、微信、钱包、模拟等）
- 收银台：支付订单提交、支付方式选择、支付结果轮询与跳转
- 退款管理：退款订单分页查询、导出、详情查看
- 财务付款管理：ERP 场景下的付款单据管理（创建、更新、分页、导出等）

章节来源
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/views/pay/cashier/index.vue:1-398](file://apps/web-antd/src/views/pay/cashier/index.vue#L1-L398)
- [apps/web-antd/src/views/pay/refund/index.vue:1-125](file://apps/web-antd/src/views/pay/refund/index.vue#L1-L125)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L91)

## 架构总览
支付系统从前端视图发起请求，调用对应 API 模块，最终由后端服务处理业务逻辑并返回结果。收银台通过轮询查询支付状态，完成后根据 returnUrl 进行跳转或关闭标签页。

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "收银台视图<br/>cashier/index.vue"
participant A as "支付订单API<br/>pay/order/index.ts"
participant S as "后端服务"
U->>V : 打开收银台并选择支付方式
V->>A : submitOrder(订单号, 渠道编码, returnUrl, 额外参数)
A->>S : 提交支付请求
S-->>A : 返回支付展示模式与内容
A-->>V : 返回响应
alt 直接已支付
V->>V : 成功提示并跳转 returnUrl
else 需要展示支付界面
V->>V : 显示二维码/跳转URL/唤起APP
V->>A : 轮询查询订单状态
A->>S : 查询订单
S-->>A : 订单状态
A-->>V : 返回状态
V->>V : 达成条件后跳转 returnUrl
end
```

图表来源
- [apps/web-antd/src/views/pay/cashier/index.vue:133-173](file://apps/web-antd/src/views/pay/cashier/index.vue#L133-L173)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)

## 详细组件分析

### 支付应用管理
- 功能点
  - 分页查询、详情查询、新增、修改、删除、状态变更
  - 渠道配置入口：为每个应用启用/配置具体支付渠道（如 alipay_app、wx_app 等）
- 关键接口
  - 分页查询：GET /pay/app/page
  - 详情查询：GET /pay/app/get?id={id}
  - 新增：POST /pay/app/create
  - 修改：PUT /pay/app/update
  - 状态变更：PUT /pay/app/update-status
  - 删除：DELETE /pay/app/delete?id={id}
  - 列表查询：GET /pay/app/list
- 视图交互
  - 表格列包含各渠道的“配置”按钮，点击进入渠道配置弹窗
  - 支持启用/停用应用状态切换

```mermaid
flowchart TD
Start(["进入应用管理"]) --> Query["分页查询应用列表"]
Query --> Actions{"操作"}
Actions --> |新增| Create["打开新增弹窗并提交"]
Actions --> |编辑| Edit["打开编辑弹窗并提交"]
Actions --> |删除| Delete["确认删除并提交"]
Actions --> |启用/停用| Status["提交状态变更"]
Actions --> |配置渠道| Channel["打开渠道配置弹窗"]
Channel --> SubmitCfg["提交渠道配置"]
SubmitCfg --> Refresh["刷新列表"]
Create --> Refresh
Edit --> Refresh
Delete --> Refresh
Status --> Refresh
```

图表来源
- [apps/web-antd/src/views/pay/app/index.vue:18-87](file://apps/web-antd/src/views/pay/app/index.vue#L18-L87)
- [apps/web-antd/src/api/pay/app/index.ts:29-64](file://apps/web-antd/src/api/pay/app/index.ts#L29-L64)

章节来源
- [apps/web-antd/src/views/pay/app/index.vue:1-265](file://apps/web-antd/src/views/pay/app/index.vue#L1-L265)
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)

### 支付渠道配置
- 功能点
  - 为指定应用配置不同支付渠道，支持设置费率、备注、渠道配置参数
  - 不同渠道类型（如 alipay_app、wx_app、wx_native、wx_wap、alipay_wap、alipay_qr、alipay_bar、wallet、mock）分别维护配置
- 关键接口
  - 获取渠道详情：GET /pay/channel/get?appId={}&code={}
  - 新增渠道：POST /pay/channel/create
  - 修改渠道：PUT /pay/channel/update
- 视图交互
  - 在应用列表中针对每个渠道显示“配置”按钮，点击后打开配置表单
  - 表单默认填充基础字段，按渠道类型预置部分配置项

```mermaid
sequenceDiagram
participant U as "管理员"
participant V as "应用视图<br/>app/index.vue"
participant F as "渠道配置表单<br/>app/modules/channel-form.vue"
participant A as "渠道API<br/>pay/channel/index.ts"
U->>V : 点击某渠道的配置按钮
V->>F : 打开配置弹窗并传入 appId+code
F->>F : 初始化表单数据与默认配置
U->>F : 填写配置并提交
F->>A : createChannel 或 updateChannel
A-->>F : 提交成功
F-->>V : 关闭弹窗并刷新列表
```

图表来源
- [apps/web-antd/src/views/pay/app/index.vue:43-46](file://apps/web-antd/src/views/pay/app/index.vue#L43-L46)
- [apps/web-antd/src/views/pay/app/modules/channel-form.vue:37-88](file://apps/web-antd/src/views/pay/app/modules/channel-form.vue#L37-L88)
- [apps/web-antd/src/api/pay/channel/index.ts:17-32](file://apps/web-antd/src/api/pay/channel/index.ts#L17-L32)

章节来源
- [apps/web-antd/src/views/pay/app/modules/channel-form.vue:37-88](file://apps/web-antd/src/views/pay/app/modules/channel-form.vue#L37-L88)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)

### 收银台与支付流程
- 功能点
  - 支付订单详情展示（标题、金额、创建/过期时间等）
  - 支付方式选择（支付宝、微信、其它）
  - 条形码支付（需输入 authCode）
  - 支付结果轮询与跳转（success/close/cancel）
- 关键接口
  - 提交支付：POST /pay/order/submit（参数包含订单号、渠道编码、returnUrl、额外参数）
  - 查询订单：GET /pay/order/get?id={id}
- 视图交互
  - 选择支付方式后构建提交参数并调用提交接口
  - 若返回已支付则直接跳转；否则根据展示模式（APP/二维码/URL）执行相应动作
  - 启动轮询任务每 2 秒查询一次订单状态，直至成功或关闭

```mermaid
sequenceDiagram
participant C as "收银台视图<br/>cashier/index.vue"
participant O as "订单API<br/>pay/order/index.ts"
C->>C : 读取路由参数 id、returnUrl
C->>O : getOrder(id)
O-->>C : 订单详情
C->>C : 判断状态已支付/已关闭
C->>O : submitOrder({id, channelCode, returnUrl, ...})
O-->>C : 返回展示模式与内容
alt 展示二维码
C->>C : 显示二维码并启动轮询
else 展示URL
C->>C : 跳转URL
else APP
C->>C : 提示不支持网页支付
end
loop 每2秒
C->>O : getOrder(id)
O-->>C : 订单状态
alt 已支付
C->>C : 跳转 returnUrl?payResult=success
else 已关闭
C->>C : 跳转 returnUrl?payResult=close
end
end
```

图表来源
- [apps/web-antd/src/views/pay/cashier/index.vue:60-91](file://apps/web-antd/src/views/pay/cashier/index.vue#L60-L91)
- [apps/web-antd/src/views/pay/cashier/index.vue:133-173](file://apps/web-antd/src/views/pay/cashier/index.vue#L133-L173)
- [apps/web-antd/src/views/pay/cashier/index.vue:227-247](file://apps/web-antd/src/views/pay/cashier/index.vue#L227-L247)
- [apps/web-antd/src/views/pay/cashier/index.vue:274-294](file://apps/web-antd/src/views/pay/cashier/index.vue#L274-L294)

章节来源
- [apps/web-antd/src/views/pay/cashier/index.vue:1-398](file://apps/web-antd/src/views/pay/cashier/index.vue#L1-L398)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)

### 退款管理
- 功能点
  - 退款订单分页查询、导出 Excel、查看详情
  - 支持按多维条件筛选（由表单 schema 控制）
- 关键接口
  - 分页查询：GET /pay/refund/page
  - 导出：POST /pay/refund/export-excel
  - 详情：GET /pay/refund/get?id={id}
- 视图交互
  - 表格工具栏提供“导出退款订单”
  - 操作列提供“查看详情”，打开详情弹窗

```mermaid
flowchart TD
R_Start["进入退款管理"] --> R_Query["分页查询退款订单"]
R_Query --> R_Export["导出退款订单"]
R_Query --> R_Detail["查看详情"]
R_Export --> Download["下载Excel文件"]
R_Detail --> Modal["打开详情弹窗"]
```

图表来源
- [apps/web-antd/src/views/pay/refund/index.vue:27-36](file://apps/web-antd/src/views/pay/refund/index.vue#L27-L36)
- [apps/web-antd/src/views/pay/refund/index.vue:71-124](file://apps/web-antd/src/views/pay/refund/index.vue#L71-L124)

章节来源
- [apps/web-antd/src/views/pay/refund/index.vue:1-125](file://apps/web-antd/src/views/pay/refund/index.vue#L1-L125)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)

### 财务付款管理（ERP 场景）
- 功能点
  - 付款单据的分页查询、详情、新增、修改、状态更新、删除、导出 Excel
- 关键接口
  - 分页查询：GET /erp/finance-payment/page
  - 详情：GET /erp/finance-payment/get?id={id}
  - 新增：POST /erp/finance-payment/create
  - 修改：PUT /erp/finance-payment/update
  - 状态更新：PUT /erp/finance-payment/update-status
  - 删除：DELETE /erp/finance-payment/delete
  - 导出：GET /erp/finance-payment/export-excel

```mermaid
flowchart TD
ERP_Start["进入财务付款管理"] --> ERP_Page["分页查询付款单据"]
ERP_Page --> ERP_Create["新增付款单据"]
ERP_Page --> ERP_Update["修改付款单据"]
ERP_Page --> ERP_Status["更新状态"]
ERP_Page --> ERP_Delete["删除付款单据"]
ERP_Page --> ERP_Export["导出Excel"]
```

图表来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L91)

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L91)

## 依赖关系分析
- 组件耦合
  - 视图层仅通过 API 模块发起请求，职责清晰
  - 收银台依赖订单 API 与轮询机制，避免阻塞主线程
- 数据流
  - 应用管理 -> 渠道配置：先创建应用，再为应用配置渠道
  - 收银台 -> 订单查询：提交支付后轮询查询，确保状态一致性
- 外部依赖
  - 支付渠道类型枚举与展示模式由常量定义驱动（如 PayChannelEnum、PayDisplayModeEnum）
  - 退款与财务付款独立模块，便于扩展与隔离

```mermaid
graph LR
V_App["应用视图"] --> A_App["应用API"]
V_App --> A_Channel["渠道API"]
V_Cashier["收银台视图"] --> A_Order["订单API"]
V_Refund["退款视图"] --> A_Refund["退款API"]
V_App --> ERP_Payment["财务付款API"]
```

图表来源
- [apps/web-antd/src/views/pay/app/index.vue:1-265](file://apps/web-antd/src/views/pay/app/index.vue#L1-L265)
- [apps/web-antd/src/views/pay/cashier/index.vue:1-398](file://apps/web-antd/src/views/pay/cashier/index.vue#L1-L398)
- [apps/web-antd/src/views/pay/refund/index.vue:1-125](file://apps/web-antd/src/views/pay/refund/index.vue#L1-L125)
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L91)

## 性能考量
- 轮询策略
  - 收银台采用固定间隔轮询，建议结合业务场景调整频率，避免频繁请求造成压力
- 数据缓存
  - 对于不频繁变动的数据（如应用列表、渠道配置），可在前端做轻量缓存以减少重复请求
- 导出与大列表
  - 退款导出与财务付款导出建议服务端分批处理并支持断点续传，前端做好进度提示

## 故障排查指南
- 支付失败/长时间未到账
  - 检查订单状态轮询是否正常，确认 returnUrl 是否正确配置
  - 核对渠道配置参数（如 appId、公钥/私钥、证书等）
- 二维码/链接无法打开
  - 确认展示模式与渠道类型匹配（APP 不支持网页端唤起）
  - 检查网络环境与跨域配置
- 退款导出失败
  - 确认导出参数与权限，检查服务端日志与 Excel 生成状态

章节来源
- [apps/web-antd/src/views/pay/cashier/index.vue:227-247](file://apps/web-antd/src/views/pay/cashier/index.vue#L227-L247)
- [apps/web-antd/src/views/pay/cashier/index.vue:274-294](file://apps/web-antd/src/views/pay/cashier/index.vue#L274-L294)
- [apps/web-antd/src/views/pay/refund/index.vue:27-31](file://apps/web-antd/src/views/pay/refund/index.vue#L27-L31)

## 结论
该支付模块以清晰的视图与 API 分层实现了从应用与渠道配置到支付下单、轮询与退款管理的完整闭环，并提供了 ERP 场景下的财务付款能力。通过标准化接口与轮询机制，保障了支付流程的稳定性与可运维性。建议在生产环境中配合完善的监控、告警与安全校验机制，持续优化用户体验与安全性。

## 附录

### 接口清单与规范摘要
- 支付应用
  - GET /pay/app/page
  - GET /pay/app/get?id={id}
  - POST /pay/app/create
  - PUT /pay/app/update
  - PUT /pay/app/update-status
  - DELETE /pay/app/delete?id={id}
  - GET /pay/app/list
- 支付渠道
  - GET /pay/channel/get?appId={}&code={}
  - POST /pay/channel/create
  - PUT /pay/channel/update
- 支付订单
  - POST /pay/order/submit
  - GET /pay/order/get?id={id}
- 退款
  - GET /pay/refund/page
  - POST /pay/refund/export-excel
  - GET /pay/refund/get?id={id}
- 财务付款（ERP）
  - GET /erp/finance-payment/page
  - GET /erp/finance-payment/get?id={id}
  - POST /erp/finance-payment/create
  - PUT /erp/finance-payment/update
  - PUT /erp/finance-payment/update-status
  - DELETE /erp/finance-payment/delete
  - GET /erp/finance-payment/export-excel

章节来源
- [apps/web-antd/src/api/pay/app/index.ts:29-64](file://apps/web-antd/src/api/pay/app/index.ts#L29-L64)
- [apps/web-antd/src/api/pay/channel/index.ts:17-32](file://apps/web-antd/src/api/pay/channel/index.ts#L17-L32)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-91](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L91)