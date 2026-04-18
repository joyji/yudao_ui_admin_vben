# Infra 基础设施 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/infra/codegen/index.ts](file://apps/web-antd/src/api/infra/codegen/index.ts)
- [apps/web-antd/src/api/infra/job/index.ts](file://apps/web-antd/src/api/infra/job/index.ts)
- [apps/web-antd/src/api/infra/redis/index.ts](file://apps/web-antd/src/api/infra/redis/index.ts)
- [apps/web-antd/src/api/infra/file/index.ts](file://apps/web-antd/src/api/infra/file/index.ts)
- [apps/web-antd/src/api/infra/config/index.ts](file://apps/web-antd/src/api/infra/config/index.ts)
- [apps/web-antd/src/api/infra/data-source-config/index.ts](file://apps/web-antd/src/api/infra/data-source-config/index.ts)
- [apps/web-antd/src/api/infra/file-config/index.ts](file://apps/web-antd/src/api/infra/file-config/index.ts)
- [apps/web-antd/src/api/infra/api-access-log/index.ts](file://apps/web-antd/src/api/infra/api-access-log/index.ts)
- [apps/web-antd/src/api/infra/api-error-log/index.ts](file://apps/web-antd/src/api/infra/api-error-log/index.ts)
- [apps/web-antd/src/api/infra/job-log/index.ts](file://apps/web-antd/src/api/infra/job-log/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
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
本文件面向 Infra（基础设施）模块的前端 API 层，系统性梳理与基础设施相关的核心能力，包括：
- 代码自动生成：表结构与字段定义、预览与下载、从数据库同步、批量创建与删除
- 文件管理：文件上传、下载、预签名直传、分页查询与删除
- 定时任务：任务的增删改查、状态切换、立即执行、导出与下 N 次执行时间
- 系统配置：参数配置的分页、新增、更新、删除、导出与按键取值
- 数据源配置：数据库连接配置的增删改查与列表
- Redis 管理：Redis 监控信息获取
- 日志监控：API 访问日志、API 错误日志、定时任务日志的查询与导出

同时给出调用流程图、类图与数据模型图，帮助开发者快速理解与正确使用这些接口。

## 项目结构
基础设施 API 主要位于前端应用的 API 目录中，采用按功能域划分的组织方式，便于维护与扩展。

```mermaid
graph TB
subgraph "基础设施 API"
CG["代码生成<br/>/infra/codegen/*"]
JOB["定时任务<br/>/infra/job/*"]
REDIS["Redis 管理<br/>/infra/redis/*"]
FILE["文件管理<br/>/infra/file/*"]
FCFG["文件配置<br/>/infra/file-config/*"]
CFG["系统配置<br/>/infra/config/*"]
DSCFG["数据源配置<br/>/infra/data-source-config/*"]
AAL["访问日志<br/>/infra/api-access-log/*"]
AEL["错误日志<br/>/infra/api-error-log/*"]
JLOG["任务日志<br/>/infra/job-log/*"]
end
REQ["请求客户端<br/>/api/request.ts"] --> CG
REQ --> JOB
REQ --> REDIS
REQ --> FILE
REQ --> FCFG
REQ --> CFG
REQ --> DSCFG
REQ --> AAL
REQ --> AEL
REQ --> JLOG
```

图表来源
- [apps/web-antd/src/api/infra/codegen/index.ts:1-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-antd/src/api/infra/job/index.ts:1-78](file://apps/web-antd/src/api/infra/job/index.ts#L1-L78)
- [apps/web-antd/src/api/infra/redis/index.ts:1-191](file://apps/web-antd/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-antd/src/api/infra/file/index.ts:1-79](file://apps/web-antd/src/api/infra/file/index.ts#L1-L79)
- [apps/web-antd/src/api/infra/file-config/index.ts:1-85](file://apps/web-antd/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-antd/src/api/infra/config/index.ts:1-68](file://apps/web-antd/src/api/infra/config/index.ts#L1-L68)
- [apps/web-antd/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-antd/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-antd/src/api/infra/job-log/index.ts:1-42](file://apps/web-antd/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

章节来源
- [apps/web-antd/src/api/infra/codegen/index.ts:1-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-antd/src/api/infra/job/index.ts:1-78](file://apps/web-antd/src/api/infra/job/index.ts#L1-L78)
- [apps/web-antd/src/api/infra/redis/index.ts:1-191](file://apps/web-antd/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-antd/src/api/infra/file/index.ts:1-79](file://apps/web-antd/src/api/infra/file/index.ts#L1-L79)
- [apps/web-antd/src/api/infra/file-config/index.ts:1-85](file://apps/web-antd/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-antd/src/api/infra/config/index.ts:1-68](file://apps/web-antd/src/api/infra/config/index.ts#L1-L68)
- [apps/web-antd/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-antd/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-antd/src/api/infra/job-log/index.ts:1-42](file://apps/web-antd/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 核心组件
- 请求客户端：统一注入鉴权、多语言、租户、防缓存、加解密等横切能力，所有 Infra API 均通过该客户端发起请求。
- 代码生成：围绕表与字段的 CRUD、预览与下载、从数据库同步、批量操作。
- 文件管理：支持直传预签名、上传、分页查询、删除；配合文件配置实现多种存储后端。
- 定时任务：任务的生命周期管理、状态控制、立即执行、导出与下 N 次执行时间计算。
- 系统配置：参数配置的分页查询、新增、更新、删除、导出与按键取值。
- 数据源配置：数据库连接配置的增删改查与列表。
- Redis 管理：获取 Redis 监控信息（含命令统计、DB 大小等）。
- 日志监控：API 访问日志、API 错误日志、定时任务日志的查询与导出。

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/infra/codegen/index.ts:1-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-antd/src/api/infra/file/index.ts:1-79](file://apps/web-antd/src/api/infra/file/index.ts#L1-L79)
- [apps/web-antd/src/api/infra/file-config/index.ts:1-85](file://apps/web-antd/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-antd/src/api/infra/job/index.ts:1-78](file://apps/web-antd/src/api/infra/job/index.ts#L1-L78)
- [apps/web-antd/src/api/infra/config/index.ts:1-68](file://apps/web-antd/src/api/infra/config/index.ts#L1-L68)
- [apps/web-antd/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-antd/src/api/infra/redis/index.ts:1-191](file://apps/web-antd/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-antd/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-antd/src/api/infra/job-log/index.ts:1-42](file://apps/web-antd/src/api/infra/job-log/index.ts#L1-L42)

## 架构总览
基础设施 API 的调用链路遵循“请求客户端 -> 后端服务”的标准模式，请求头携带鉴权与租户信息，响应统一走默认拦截器与错误处理。

```mermaid
sequenceDiagram
participant FE as "前端页面"
participant RC as "请求客户端<br/>/api/request.ts"
participant API as "基础设施 API<br/>/infra/*"
participant S as "后端服务"
FE->>RC : 发起请求(带鉴权/租户/加密等)
RC->>API : 统一前缀 /infra/*
API->>S : 转发请求
S-->>API : 返回数据(含 code/data)
API-->>RC : 标准化响应
RC-->>FE : 解密/解包后的结果或错误提示
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/infra/codegen/index.ts:1-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-antd/src/api/infra/job/index.ts:1-78](file://apps/web-antd/src/api/infra/job/index.ts#L1-L78)
- [apps/web-antd/src/api/infra/redis/index.ts:1-191](file://apps/web-antd/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-antd/src/api/infra/file/index.ts:1-79](file://apps/web-antd/src/api/infra/file/index.ts#L1-L79)
- [apps/web-antd/src/api/infra/file-config/index.ts:1-85](file://apps/web-antd/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-antd/src/api/infra/config/index.ts:1-68](file://apps/web-antd/src/api/infra/config/index.ts#L1-L68)
- [apps/web-antd/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-antd/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-antd/src/api/infra/job-log/index.ts:1-42](file://apps/web-antd/src/api/infra/job-log/index.ts#L1-L42)

## 详细组件分析

### 代码生成 API
- 功能要点
  - 表与字段模型定义：包含表基本信息、字段属性、字典类型、HTML 类型、操作权限等
  - 列表与分页：按数据源配置筛选表列表，支持分页
  - 详情与更新：获取表与字段详情，支持批量更新
  - 同步与预览：从数据库同步表结构，预览生成代码
  - 下载与创建：打包下载生成代码；基于数据库表批量创建代码生成定义
  - 删除：单个与批量删除
- 关键接口
  - 查询表列表：GET /infra/codegen/table/list
  - 分页查询：GET /infra/codegen/table/page
  - 获取详情：GET /infra/codegen/detail
  - 更新：PUT /infra/codegen/update
  - 同步：PUT /infra/codegen/sync-from-db
  - 预览：GET /infra/codegen/preview
  - 下载：GET /infra/codegen/download
  - 批量创建：POST /infra/codegen/create-list
  - 删除：DELETE /infra/codegen/delete
  - 批量删除：DELETE /infra/codegen/delete-list

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant RC as "请求客户端"
participant CG as "代码生成 API"
participant S as "后端服务"
UI->>RC : 调用 getCodegenTableList / getPage
RC->>CG : GET /infra/codegen/table/page
CG->>S : 转发请求
S-->>CG : 返回分页数据
CG-->>RC : 标准化响应
RC-->>UI : 渲染表格
UI->>RC : 调用 previewCodegen / downloadCodegen
RC->>CG : GET /infra/codegen/preview / GET /infra/codegen/download
CG->>S : 转发请求
S-->>CG : 返回预览内容/文件流
CG-->>RC : 返回二进制/文本
RC-->>UI : 触发下载/展示预览
```

图表来源
- [apps/web-antd/src/api/infra/codegen/index.ts:80-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L80-L169)

章节来源
- [apps/web-antd/src/api/infra/codegen/index.ts:1-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L1-L169)

### 文件管理 API
- 功能要点
  - 文件分页查询、删除与批量删除
  - 预签名直传：获取上传 URL 与最终访问 URL，支持目录参数
  - 上传：支持进度回调
  - 创建文件记录：用于非直传场景
- 关键接口
  - 分页：GET /infra/file/page
  - 删除：DELETE /infra/file/delete
  - 批量删除：DELETE /infra/file/delete-list
  - 预签名：GET /infra/file/presigned-url
  - 上传：POST /infra/file/upload
  - 创建：POST /infra/file/create

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant RC as "请求客户端"
participant FC as "文件 API"
participant S as "后端服务"
UI->>RC : 调用 getFilePage
RC->>FC : GET /infra/file/page
FC->>S : 转发请求
S-->>FC : 返回分页数据
FC-->>RC : 标准化响应
RC-->>UI : 渲染文件列表
UI->>RC : 调用 getFilePresignedUrl
RC->>FC : GET /infra/file/presigned-url
FC->>S : 转发请求
S-->>FC : 返回预签名信息
FC-->>RC : 返回结果
RC-->>UI : 返回上传/访问地址
UI->>RC : 调用 uploadFile(onUploadProgress)
RC->>FC : POST /infra/file/upload
FC->>S : 转发请求
S-->>FC : 返回结果
FC-->>RC : 标准化响应
RC-->>UI : 上传完成/进度回调
```

图表来源
- [apps/web-antd/src/api/infra/file/index.ts:36-79](file://apps/web-antd/src/api/infra/file/index.ts#L36-L79)

章节来源
- [apps/web-antd/src/api/infra/file/index.ts:1-79](file://apps/web-antd/src/api/infra/file/index.ts#L1-L79)

### 文件配置 API
- 功能要点
  - 文件配置的分页、详情、主配置切换
  - 新增、更新、删除、批量删除
  - 测试配置连通性
- 关键接口
  - 分页：GET /infra/file-config/page
  - 详情：GET /infra/file-config/get
  - 切换主配置：PUT /infra/file-config/update-master
  - 新增：POST /infra/file-config/create
  - 更新：PUT /infra/file-config/update
  - 删除：DELETE /infra/file-config/delete
  - 批量删除：DELETE /infra/file-config/delete-list
  - 测试：GET /infra/file-config/test

章节来源
- [apps/web-antd/src/api/infra/file-config/index.ts:1-85](file://apps/web-antd/src/api/infra/file-config/index.ts#L1-L85)

### 定时任务 API
- 功能要点
  - 任务的分页、详情、新增、更新、删除、批量删除
  - 状态切换、立即执行一次、导出、查询下 N 次执行时间
- 关键接口
  - 分页：GET /infra/job/page
  - 详情：GET /infra/job/get
  - 新增：POST /infra/job/create
  - 更新：PUT /infra/job/update
  - 删除：DELETE /infra/job/delete
  - 批量删除：DELETE /infra/job/delete-list
  - 导出：GET /infra/job/export-excel
  - 状态更新：PUT /infra/job/update-status
  - 立即执行：PUT /infra/job/trigger
  - 下次执行时间：GET /infra/job/get_next_times

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant RC as "请求客户端"
participant JOB as "定时任务 API"
participant S as "后端服务"
UI->>RC : 调用 getJobPage
RC->>JOB : GET /infra/job/page
JOB->>S : 转发请求
S-->>JOB : 返回分页数据
JOB-->>RC : 标准化响应
RC-->>UI : 渲染任务列表
UI->>RC : 调用 updateJobStatus(id, status)
RC->>JOB : PUT /infra/job/update-status
JOB->>S : 转发请求
S-->>JOB : 返回成功
JOB-->>RC : 标准化响应
RC-->>UI : 刷新状态
```

图表来源
- [apps/web-antd/src/api/infra/job/index.ts:22-78](file://apps/web-antd/src/api/infra/job/index.ts#L22-L78)

章节来源
- [apps/web-antd/src/api/infra/job/index.ts:1-78](file://apps/web-antd/src/api/infra/job/index.ts#L1-L78)

### 定时任务日志 API
- 功能要点
  - 任务日志分页、详情、导出
- 关键接口
  - 分页：GET /infra/job-log/page
  - 详情：GET /infra/job-log/get
  - 导出：GET /infra/job-log/export-excel

章节来源
- [apps/web-antd/src/api/infra/job-log/index.ts:1-42](file://apps/web-antd/src/api/infra/job-log/index.ts#L1-L42)

### 系统配置 API
- 功能要点
  - 参数配置的分页、详情、按键取值
  - 新增、更新、删除、批量删除、导出
- 关键接口
  - 分页：GET /infra/config/page
  - 详情：GET /infra/config/get
  - 按键取值：GET /infra/config/get-value-by-key
  - 新增：POST /infra/config/create
  - 更新：PUT /infra/config/update
  - 删除：DELETE /infra/config/delete
  - 批量删除：DELETE /infra/config/delete-list
  - 导出：GET /infra/config/export-excel

章节来源
- [apps/web-antd/src/api/infra/config/index.ts:1-68](file://apps/web-antd/src/api/infra/config/index.ts#L1-L68)

### 数据源配置 API
- 功能要点
  - 数据源配置的列表、详情、新增、更新、删除、批量删除
- 关键接口
  - 列表：GET /infra/data-source-config/list
  - 详情：GET /infra/data-source-config/get
  - 新增：POST /infra/data-source-config/create
  - 更新：PUT /infra/data-source-config/update
  - 删除：DELETE /infra/data-source-config/delete
  - 批量删除：DELETE /infra/data-source-config/delete-list

章节来源
- [apps/web-antd/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L1-L54)

### Redis 管理 API
- 功能要点
  - 获取 Redis 监控信息（含 RedisInfo、DB Size、命令统计）
- 关键接口
  - 监控信息：GET /infra/redis/get-monitor-info

```mermaid
flowchart TD
Start(["调用 getRedisMonitorInfo"]) --> Req["发送 GET /infra/redis/get-monitor-info"]
Req --> Resp{"响应成功？"}
Resp --> |是| Parse["解析 Redis 监控信息"]
Resp --> |否| Err["错误处理/提示"]
Parse --> Render["渲染监控面板"]
Err --> End(["结束"])
Render --> End
```

图表来源
- [apps/web-antd/src/api/infra/redis/index.ts:185-191](file://apps/web-antd/src/api/infra/redis/index.ts#L185-L191)

章节来源
- [apps/web-antd/src/api/infra/redis/index.ts:1-191](file://apps/web-antd/src/api/infra/redis/index.ts#L1-L191)

### 日志监控 API
- 访问日志
  - 分页：GET /infra/api-access-log/page
  - 导出：GET /infra/api-access-log/export-excel
- 错误日志
  - 分页：GET /infra/api-error-log/page
  - 更新处理状态：PUT /infra/api-error-log/update-status
  - 导出：GET /infra/api-error-log/export-excel

章节来源
- [apps/web-antd/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)

## 依赖关系分析
- 组件内聚与耦合
  - 各模块相对独立，仅通过请求客户端与后端交互
  - 代码生成与数据源配置存在间接关联（通过数据源 ID 关联）
  - 文件管理与文件配置强关联（通过配置 ID 关联）
- 外部依赖
  - 请求客户端负责统一拦截、鉴权、租户、加解密与错误提示
  - 导出类接口统一使用二进制响应类型，由请求客户端自动识别并返回

```mermaid
graph LR
RC["请求客户端"] --> CG["代码生成"]
RC --> JOB["定时任务"]
RC --> REDIS["Redis 管理"]
RC --> FILE["文件管理"]
RC --> FCFG["文件配置"]
RC --> CFG["系统配置"]
RC --> DSCFG["数据源配置"]
RC --> AAL["访问日志"]
RC --> AEL["错误日志"]
RC --> JLOG["任务日志"]
FCFG -.-> FILE
DSCFG -.-> CG
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/infra/codegen/index.ts:1-169](file://apps/web-antd/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-antd/src/api/infra/file/index.ts:1-79](file://apps/web-antd/src/api/infra/file/index.ts#L1-L79)
- [apps/web-antd/src/api/infra/file-config/index.ts:1-85](file://apps/web-antd/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-antd/src/api/infra/job/index.ts:1-78](file://apps/web-antd/src/api/infra/job/index.ts#L1-L78)
- [apps/web-antd/src/api/infra/config/index.ts:1-68](file://apps/web-antd/src/api/infra/config/index.ts#L1-L68)
- [apps/web-antd/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-antd/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-antd/src/api/infra/job-log/index.ts:1-42](file://apps/web-antd/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-antd/src/api/infra/redis/index.ts:1-191](file://apps/web-antd/src/api/infra/redis/index.ts#L1-L191)

## 性能考量
- 上传优化
  - 使用预签名直传可降低服务端压力，提升大文件上传效率
  - 上传进度回调可用于用户体验优化
- 分页与缓存
  - 列表接口统一使用分页，避免一次性加载过多数据
  - GET 请求已添加防缓存头，确保数据实时性
- 导出与二进制响应
  - 导出接口返回二进制数据，请求客户端自动识别并处理，减少额外转换开销
- 加解密
  - 对敏感接口启用请求/响应加解密，保障传输安全的同时注意加解密成本

## 故障排查指南
- 常见问题
  - 401 未授权：检查鉴权头与刷新策略，必要时触发重新认证
  - 403 权限不足：确认用户角色与菜单权限
  - 上传失败：检查预签名 URL 有效期与存储配置
  - 导出无响应：确认后端是否正确返回二进制流
- 建议步骤
  - 查看网络面板与后端日志
  - 使用错误日志模块定位异常堆栈
  - 核对租户与访问租户头是否正确
  - 对加密接口核对加解密开关与头部标识

章节来源
- [apps/web-antd/src/api/request.ts:150-184](file://apps/web-antd/src/api/request.ts#L150-L184)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L1-L56)

## 结论
Infra 基础设施 API 以清晰的功能域划分与统一的请求客户端为基础，覆盖了代码生成、文件管理、定时任务、系统配置、数据源配置、Redis 管理与日志监控等运维与自动化关键能力。通过标准化的接口设计与完善的错误处理机制，能够满足日常开发与运维场景下的高效协作需求。

## 附录
- API 使用建议
  - 优先使用预签名直传进行大文件上传
  - 对涉及敏感数据的接口开启加解密
  - 合理使用分页与过滤条件，避免全量拉取
  - 定时任务状态变更与立即执行需谨慎评估影响范围
- 数据模型概览

```mermaid
erDiagram
CODEGEN_TABLE {
number id PK
number tableId
boolean isParentMenuIdValid
number dataSourceConfigId
number scene
string tableName
string tableComment
string remark
string moduleName
string businessName
string className
string classComment
string author
datetime createTime
datetime updateTime
number templateType
number parentMenuId
}
CODEGEN_COLUMN {
number id PK
number tableId
string columnName
string dataType
string columnComment
number nullable
number primaryKey
number ordinalPosition
string javaType
string javaField
string dictType
string example
number createOperation
number updateOperation
number listOperation
string listOperationCondition
number listOperationResult
string htmlType
}
FILE {
number id PK
number configId
string path
string name
string url
number size
string type
datetime createTime
}
FILE_CONFIG {
number id PK
string name
number storage
boolean master
boolean visible
string remark
datetime createTime
}
JOB {
number id PK
string name
number status
string handlerName
string handlerParam
string cronExpression
number retryCount
number retryInterval
number monitorTimeout
datetime createTime
json nextTimes
}
CONFIG {
number id PK
string category
string name
string key
string value
number type
boolean visible
string remark
datetime createTime
}
DATA_SOURCE_CONFIG {
number id PK
string name
string url
string username
string password
datetime createTime
}
API_ACCESS_LOG {
number id PK
string traceId
number userId
number userType
string applicationName
string requestMethod
string requestParams
string responseBody
string requestUrl
string userIp
string userAgent
string operateModule
string operateName
number operateType
string beginTime
string endTime
number duration
number resultCode
string resultMsg
string createTime
}
API_ERROR_LOG {
number id PK
string traceId
number userId
number userType
string applicationName
string requestMethod
string requestParams
string requestUrl
string userIp
string userAgent
string exceptionTime
string exceptionName
string exceptionMessage
string exceptionRootCauseMessage
string exceptionStackTrace
string exceptionClassName
string exceptionFileName
string exceptionMethodName
number exceptionLineNumber
number processUserId
number processStatus
string processTime
number resultCode
string createTime
}
JOB_LOG {
number id PK
number jobId
string handlerName
string handlerParam
string cronExpression
string executeIndex
datetime beginTime
datetime endTime
string duration
number status
datetime createTime
string result
}
REDIS_INFO {
string uptime_in_seconds
string used_memory
string used_memory_human
string used_cpu_user
string used_cpu_sys
string connected_clients
string total_system_memory_human
string mem_fragmentation_ratio
string allocator_frag_ratio
string allocator_rss_ratio
string used_memory_peak
string used_memory_peak_human
string used_memory_overhead
string used_memory_startup
string used_memory_dataset
string used_memory_dataset_perc
string used_memory_scripts
string used_memory_scripts_human
string mem_fragmentation_bytes
string mem_allocator
string number_of_cached_scripts
string rdb_bgsave_in_progress
string rdb_last_save_time
string rdb_last_bgsave_status
string rdb_changes_since_last_save
string aof_enabled
string aof_rewrite_in_progress
string aof_last_rewrite_time_sec
string aof_current_rewrite_time_sec
string aof_last_bgrewrite_status
string aof_last_cow_size
string aof_current_size
string aof_buffer_length
string aof_pending_rewrite
string aof_delayed_fsync
string aof_pending_bio_fsync
string aof_rewrite_scheduled
string total_net_input_bytes
string total_net_output_bytes
string total_commands_processed
string total_connections_received
string instantaneous_input_kbps
string instantaneous_output_kbps
string instantaneous_ops_per_sec
string total_error_replies
string total_writes_processed
string total_reads_processed
string rejected_connections
string sync_full
string sync_partial_ok
string sync_partial_err
string expired_keys
string expired_stale_perc
string expired_time_cap_reached_count
string evicted_keys
string keyspace_hits
string keyspace_misses
string role
string redis_version
string redis_mode
string os
string arch_bits
string process_id
string hz
string configured_hz
string tcp_port
string uptime_in_days
string lru_clock
string execve
string executable
string server_time_usec
string gcc_version
string process_supervised
string run_id
string redis_build_id
string redis_git_sha1
string redis_git_dirty
string mem_aof_buffer
string mem_clients_normal
string mem_clients_slaves
string mem_not_counted_for_evict
string mem_replication_backlog
string mem_allocator
string module_fork_in_progress
string module_fork_last_cow_size
string module_fork_cow_size
string latest_fork_usec
string allocator_active
string allocator_rss_bytes
string allocator_frag_bytes
string allocator_resident
string current_cow_size
string current_cow_size_age
string current_save_keys_processed
string current_save_keys_total
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory
string total_system_memory_human
string total_writes_processed
string total_reads_processed
string total_net_input_bytes
string total_net_output_bytes
string total_error_replies
string total_commands_processed
string total_connections_received
string total_forks
string total_system_memory......
}
CODEGEN_TABLE ||--o{ CODEGEN_COLUMN : "包含"
FILE_CONFIG ||--o{ FILE : "管理"
DATA_SOURCE_CONFIG ||--o{ CODEGEN_TABLE : "提供元数据"
JOB ||--o{ JOB_LOG : "产生日志"
```

图表来源
- [apps/web-antd/src/api/infra/codegen/index.ts:5-78](file://apps/web-antd/src/api/infra/codegen/index.ts#L5-L78)
- [apps/web-antd/src/api/infra/file/index.ts:8-34](file://apps/web-antd/src/api/infra/file/index.ts#L8-L34)
- [apps/web-antd/src/api/infra/file-config/index.ts:5-35](file://apps/web-antd/src/api/infra/file-config/index.ts#L5-L35)
- [apps/web-antd/src/api/infra/job/index.ts:5-20](file://apps/web-antd/src/api/infra/job/index.ts#L5-L20)
- [apps/web-antd/src/api/infra/config/index.ts:5-18](file://apps/web-antd/src/api/infra/config/index.ts#L5-L18)
- [apps/web-antd/src/api/infra/data-source-config/index.ts:3-13](file://apps/web-antd/src/api/infra/data-source-config/index.ts#L3-L13)
- [apps/web-antd/src/api/infra/api-access-log/index.ts:5-29](file://apps/web-antd/src/api/infra/api-access-log/index.ts#L5-L29)
- [apps/web-antd/src/api/infra/api-error-log/index.ts:5-32](file://apps/web-antd/src/api/infra/api-error-log/index.ts#L5-L32)
- [apps/web-antd/src/api/infra/job-log/index.ts:5-21](file://apps/web-antd/src/api/infra/job-log/index.ts#L5-L21)
- [apps/web-antd/src/api/infra/redis/index.ts:3-183](file://apps/web-antd/src/api/infra/redis/index.ts#L3-L183)