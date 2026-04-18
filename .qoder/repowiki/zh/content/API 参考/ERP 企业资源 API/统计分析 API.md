# 统计分析 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/mp/statistics/index.ts](file://apps/web-antd/src/api/mp/statistics/index.ts)
- [apps/web-antd/src/api/iot/statistics/index.ts](file://apps/web-antd/src/api/iot/statistics/index.ts)
- [apps/web-ele/src/api/mp/statistics/index.ts](file://apps/web-ele/src/api/mp/statistics/index.ts)
- [apps/web-antd/src/views/iot/home/data.ts](file://apps/web-antd/src/views/iot/home/data.ts)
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
本文件为 ERP 统计分析模块的 API 文档，聚焦于采购统计、销售统计、库存周转、财务收支等核心分析能力，覆盖多维度数据聚合、时间序列分析与趋势预测等场景。文档同时说明统计图表数据生成、报表导出、实时数据更新的技术实现要点，并给出业务决策支持所需的 KPI 指标计算与数据可视化接口建议。

## 项目结构
统计分析相关 API 分布在前端应用的多套 UI 框架适配中，核心请求客户端统一由公共请求封装提供，各业务域的统计接口以命名空间形式组织，便于跨框架复用。

```mermaid
graph TB
subgraph "前端应用"
A["apps/web-antd/src/api/index.ts"]
B["apps/web-antd/src/api/request.ts"]
C["apps/web-antd/src/api/mp/statistics/index.ts"]
D["apps/web-antd/src/api/iot/statistics/index.ts"]
E["apps/web-ele/src/api/mp/statistics/index.ts"]
F["apps/web-antd/src/views/iot/home/data.ts"]
end
A --> B
C --> B
D --> B
E --> B
F --> D
```

图示来源
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/mp/statistics/index.ts:1-83](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)
- [apps/web-ele/src/api/mp/statistics/index.ts:1-83](file://apps/web-ele/src/api/mp/statistics/index.ts#L1-L83)
- [apps/web-antd/src/views/iot/home/data.ts:1-20](file://apps/web-antd/src/views/iot/home/data.ts#L1-L20)

章节来源
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 核心组件
- 请求客户端与拦截器
  - 统一注入鉴权头、语言、租户信息，支持请求/响应加解密，以及刷新令牌与错误提示策略。
  - 支持二进制响应（如报表导出）透传。
- 业务域统计 API
  - 微信生态统计：消息发送概况、用户增减与累计、接口分析。
  - 物联网统计：设备与产品概览、设备消息时间序列统计。
- 视图层对接
  - 统一通过命名空间 VO 定义请求与响应模型，便于跨框架共享。

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/mp/statistics/index.ts:1-83](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)
- [apps/web-ele/src/api/mp/statistics/index.ts:1-83](file://apps/web-ele/src/api/mp/statistics/index.ts#L1-L83)
- [apps/web-antd/src/views/iot/home/data.ts:1-20](file://apps/web-antd/src/views/iot/home/data.ts#L1-L20)

## 架构总览
前端通过统一请求客户端发起统计类请求，后端返回标准化数据结构；视图层按需渲染图表或表格，支持导出与实时刷新。

```mermaid
sequenceDiagram
participant V as "视图组件"
participant API as "统计API模块"
participant REQ as "请求客户端"
participant S as "后端服务"
V->>API : "调用统计接口(传入查询条件)"
API->>REQ : "构造请求(含鉴权/租户/加密头)"
REQ->>S : "HTTP 请求"
S-->>REQ : "返回标准化数据/二进制流"
REQ-->>API : "响应拦截与解密"
API-->>V : "返回数据模型"
V->>V : "渲染图表/表格/导出"
```

图示来源
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)
- [apps/web-antd/src/api/mp/statistics/index.ts:43-83](file://apps/web-antd/src/api/mp/statistics/index.ts#L43-L83)
- [apps/web-antd/src/api/iot/statistics/index.ts:46-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L46-L62)

## 详细组件分析

### 微信生态统计 API
- 接口范围
  - 消息发送概况
  - 用户增减数据
  - 用户累计数据
  - 接口分析数据
- 查询参数
  - 账号标识与日期区间
- 返回模型
  - 概况、用户、累计、接口分析等结构化数组
- 典型流程
  - 前端传入查询条件，后端按日/时段聚合返回时间序列

```mermaid
sequenceDiagram
participant UI as "统计页面"
participant MP as "微信统计API"
participant RC as "请求客户端"
participant BE as "后端服务"
UI->>MP : "获取消息发送概况(账号+日期区间)"
MP->>RC : "GET /mp/statistics/upstream-message"
RC->>BE : "带鉴权与租户头"
BE-->>RC : "返回消息发送概况数组"
RC-->>MP : "解密/拦截处理"
MP-->>UI : "返回数据用于图表渲染"
```

图示来源
- [apps/web-antd/src/api/mp/statistics/index.ts:43-51](file://apps/web-antd/src/api/mp/statistics/index.ts#L43-L51)
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)

章节来源
- [apps/web-antd/src/api/mp/statistics/index.ts:1-83](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L83)
- [apps/web-ele/src/api/mp/statistics/index.ts:1-83](file://apps/web-ele/src/api/mp/statistics/index.ts#L1-L83)

### 物联网统计 API
- 接口范围
  - 统计摘要：品类/产品/设备/消息总量与今日增量、在线/离线/待激活设备分布
  - 设备消息统计（按日期）：上行/下行消息数量时间序列
- 查询参数
  - 时间间隔与可选时间点集合
- 返回模型
  - 摘要对象与按日期聚合的键值对数组
- 典型流程
  - 摘要用于仪表盘卡片，时间序列用于折线图展示

```mermaid
sequenceDiagram
participant UI as "IoT首页"
participant ST as "IoT统计API"
participant RC as "请求客户端"
participant BE as "后端服务"
UI->>ST : "获取统计摘要"
ST->>RC : "GET /iot/statistics/get-summary"
RC->>BE : "带鉴权与租户头"
BE-->>RC : "返回摘要对象"
RC-->>ST : "解密/拦截处理"
ST-->>UI : "渲染设备/产品/消息概览"
UI->>ST : "按日期获取设备消息统计"
ST->>RC : "GET /iot/statistics/get-device-message-summary-by-date"
RC->>BE : "带查询参数"
BE-->>RC : "返回时间序列数组"
RC-->>ST : "解密/拦截处理"
ST-->>UI : "渲染消息趋势图"
```

图示来源
- [apps/web-antd/src/api/iot/statistics/index.ts:46-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L46-L62)
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)
- [apps/web-antd/src/views/iot/home/data.ts:1-20](file://apps/web-antd/src/views/iot/home/data.ts#L1-L20)

章节来源
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)
- [apps/web-antd/src/views/iot/home/data.ts:1-20](file://apps/web-antd/src/views/iot/home/data.ts#L1-L20)

### 请求客户端与拦截器
- 请求阶段
  - 注入 Authorization、Accept-Language、tenant-id、visit-tenant-id
  - GET 请求添加防缓存头
  - 条件性启用请求体加密并设置加密头
- 响应阶段
  - 二进制响应透传（Excel 导出等）
  - 条件性解密响应字符串
  - 统一响应结构标准化
  - 自动刷新令牌与重新认证
  - 通用错误提示与 401 特殊处理

```mermaid
flowchart TD
Start(["请求发起"]) --> AddHeaders["注入鉴权/租户/语言头<br/>GET 防缓存"]
AddHeaders --> EncryptCheck{"是否启用请求加密?"}
EncryptCheck --> |是| EncryptReq["加密请求体并设置加密头"]
EncryptCheck --> |否| SendReq["发送请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> BinaryCheck{"响应类型为二进制?"}
BinaryCheck --> |是| ReturnBinary["直接返回二进制数据"]
BinaryCheck --> |否| DecryptCheck{"是否启用响应解密?"}
DecryptCheck --> |是| DecryptResp["解密响应字符串"]
DecryptCheck --> |否| Normalize["标准化响应结构"]
DecryptResp --> Normalize
Normalize --> TokenCheck{"是否需要刷新令牌?"}
TokenCheck --> |是| Refresh["刷新令牌并重试"]
TokenCheck --> |否| ErrorCheck{"是否发生错误?"}
Refresh --> ErrorCheck
ErrorCheck --> |是| ShowMsg["通用错误提示"]
ErrorCheck --> |否| Done(["返回数据"])
```

图示来源
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 依赖分析
- 组件耦合
  - 统计 API 模块仅依赖统一请求客户端，保持低耦合与高内聚
  - 视图层通过命名空间 VO 与 API 解耦，便于跨框架共享
- 外部依赖
  - 鉴权与租户头由应用配置与访问存储提供
  - 错误提示依赖 UI 组件库的消息组件

```mermaid
graph LR
MP["微信统计API"] --> REQ["请求客户端"]
IOT["物联网统计API"] --> REQ
VIEW["视图层(IoT首页)"] --> IOT
REQ --> AUTH["鉴权/租户/语言头"]
REQ --> ERR["错误提示"]
```

图示来源
- [apps/web-antd/src/api/mp/statistics/index.ts:1-83](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)
- [apps/web-antd/src/views/iot/home/data.ts:1-20](file://apps/web-antd/src/views/iot/home/data.ts#L1-L20)

章节来源
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 性能考虑
- 请求优化
  - 对 GET 请求添加防缓存头，确保统计结果实时性
  - 合理控制查询时间跨度，避免一次性拉取过长序列导致内存压力
- 响应优化
  - 二进制导出直接透传，减少中间处理开销
  - 响应解密仅在必要时执行，避免重复解密
- 图表渲染
  - 时间序列数据建议分页或采样，降低前端渲染压力
  - 使用虚拟滚动与懒加载提升大数据量列表性能

## 故障排查指南
- 401 未授权
  - 刷新令牌失败或为空时，自动触发重新认证流程
  - 建议检查刷新接口返回与本地存储状态
- 加解密异常
  - 请求加密失败或响应解密失败时，拦截器会抛出错误
  - 建议核对加密头与密钥配置
- 导出异常
  - 二进制响应非 JSON 时直接透传
  - 若下载失败，检查后端导出接口与浏览器下载策略

章节来源
- [apps/web-antd/src/api/request.ts:159-184](file://apps/web-antd/src/api/request.ts#L159-L184)
- [apps/web-antd/src/api/request.ts:114-147](file://apps/web-antd/src/api/request.ts#L114-L147)

## 结论
本统计分析 API 通过统一请求客户端与清晰的命名空间模型，实现了微信生态与物联网领域的关键指标可视化与报表导出能力。建议在 ERP 场景下扩展采购、销售、库存与财务相关接口时，遵循现有命名规范与拦截器约定，确保一致性与可维护性。

## 附录
- 报表导出
  - 建议后端以二进制流返回，前端通过响应拦截器透传并触发下载
- 实时更新
  - 前端轮询或 WebSocket 推送结合，配合缓存与去抖策略
- KPI 指标
  - 可基于现有时间序列与汇总接口扩展计算，如转化率、客单价、库存周转天数等