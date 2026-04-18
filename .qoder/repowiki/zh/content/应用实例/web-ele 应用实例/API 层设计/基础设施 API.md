# 基础设施 API

<cite>
**本文引用的文件**
- [apps/web-ele/src/api/infra/api-access-log/index.ts](file://apps/web-ele/src/api/infra/api-access-log/index.ts)
- [apps/web-ele/src/api/infra/api-error-log/index.ts](file://apps/web-ele/src/api/infra/api-error-log/index.ts)
- [apps/web-ele/src/api/infra/codegen/index.ts](file://apps/web-ele/src/api/infra/codegen/index.ts)
- [apps/web-ele/src/api/infra/config/index.ts](file://apps/web-ele/src/api/infra/config/index.ts)
- [apps/web-ele/src/api/infra/file/index.ts](file://apps/web-ele/src/api/infra/file/index.ts)
- [apps/web-ele/src/api/infra/file-config/index.ts](file://apps/web-ele/src/api/infra/file-config/index.ts)
- [apps/web-ele/src/api/infra/job/index.ts](file://apps/web-ele/src/api/infra/job/index.ts)
- [apps/web-ele/src/api/infra/job-log/index.ts](file://apps/web-ele/src/api/infra/job-log/index.ts)
- [apps/web-ele/src/api/infra/redis/index.ts](file://apps/web-ele/src/api/infra/redis/index.ts)
- [apps/web-ele/src/api/infra/data-source-config/index.ts](file://apps/web-ele/src/api/infra/data-source-config/index.ts)
- [apps/web-ele/src/api/request.ts](file://apps/web-ele/src/api/request.ts)
- [apps/web-ele/src/router/routes/modules/infra.ts](file://apps/web-ele/src/router/routes/modules/infra.ts)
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
本文件面向 Element Plus 应用中的“基础设施”模块，系统性梳理与基础设施相关的 API 接口设计与实现要点，覆盖以下能力域：
- API 访问日志与导出
- API 错误日志与处理状态更新
- 代码生成（表/列定义、预览、下载、同步）
- 系统参数配置（分页、新增、修改、删除、导出、按键取值）
- 文件管理（分页、删除、批量删除、预签名、上传、创建）
- 文件存储配置（分页、主配置切换、新增、修改、删除、批量删除、测试）
- 定时任务（分页、新增、修改、删除、批量删除、导出、启停、立即执行、下 N 次执行时间）
- 定时任务日志（分页、详情、导出）
- Redis 监控（监控信息聚合）
- 数据源配置（列表、详情、新增、修改、删除、批量删除）

同时给出 API 的调用流程、关键数据模型、错误处理策略以及常见运维场景下的配置与使用建议。

## 项目结构
基础设施 API 位于 Element Plus 应用的前端模块中，采用按功能域划分的目录组织方式，每个子模块对应一个领域 API 文件，统一通过请求客户端封装进行网络访问。

```mermaid
graph TB
subgraph "基础设施 API 模块"
A["api-access-log<br/>API 访问日志"]
B["api-error-log<br/>API 错误日志"]
C["codegen<br/>代码生成"]
D["config<br/>系统配置"]
E["file<br/>文件管理"]
F["file-config<br/>文件存储配置"]
G["job<br/>定时任务"]
H["job-log<br/>定时任务日志"]
I["redis<br/>Redis 监控"]
J["data-source-config<br/>数据源配置"]
end
K["request.ts<br/>请求客户端封装"] --> A
K --> B
K --> C
K --> D
K --> E
K --> F
K --> G
K --> H
K --> I
K --> J
```

图表来源
- [apps/web-ele/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-ele/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-ele/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-ele/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-ele/src/api/infra/codegen/index.ts:1-169](file://apps/web-ele/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-ele/src/api/infra/config/index.ts:1-68](file://apps/web-ele/src/api/infra/config/index.ts#L1-L68)
- [apps/web-ele/src/api/infra/file/index.ts:1-79](file://apps/web-ele/src/api/infra/file/index.ts#L1-L79)
- [apps/web-ele/src/api/infra/file-config/index.ts:1-85](file://apps/web-ele/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-ele/src/api/infra/job/index.ts:1-78](file://apps/web-ele/src/api/infra/job/index.ts#L1-L78)
- [apps/web-ele/src/api/infra/job-log/index.ts:1-42](file://apps/web-ele/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-ele/src/api/infra/redis/index.ts:1-191](file://apps/web-ele/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-ele/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-ele/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-ele/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-ele/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-ele/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-ele/src/api/infra/codegen/index.ts:1-169](file://apps/web-ele/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-ele/src/api/infra/config/index.ts:1-68](file://apps/web-ele/src/api/infra/config/index.ts#L1-L68)
- [apps/web-ele/src/api/infra/file/index.ts:1-79](file://apps/web-ele/src/api/infra/file/index.ts#L1-L79)
- [apps/web-ele/src/api/infra/file-config/index.ts:1-85](file://apps/web-ele/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-ele/src/api/infra/job/index.ts:1-78](file://apps/web-ele/src/api/infra/job/index.ts#L1-L78)
- [apps/web-ele/src/api/infra/job-log/index.ts:1-42](file://apps/web-ele/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-ele/src/api/infra/redis/index.ts:1-191](file://apps/web-ele/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-ele/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-ele/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

## 核心组件
- 请求客户端封装：统一注入鉴权头、语言、租户头；支持请求/响应加解密；统一响应格式与错误提示；提供下载/上传辅助方法。
- 基础设施 API 模块：按功能域拆分，每个模块导出类型定义与一组 CRUD/查询/导出等方法，统一以“/infra/{domain}/{action}”路径访问。

章节来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

## 架构总览
基础设施 API 的调用链路如下：前端组件通过各模块 API 方法发起请求，请求经由请求客户端封装统一处理，最终落到后端服务。

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "基础设施 API 模块"
participant Req as "请求客户端(request.ts)"
participant Srv as "后端服务"
UI->>API : 调用具体 API 方法
API->>Req : 发起 HTTP 请求(带鉴权/租户/加密头)
Req->>Srv : 发送请求
Srv-->>Req : 返回响应(统一格式)
Req-->>API : 解密/解析响应
API-->>UI : 返回业务数据或触发下载/上传
```

图表来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-ele/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-ele/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-ele/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-ele/src/api/infra/codegen/index.ts:1-169](file://apps/web-ele/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-ele/src/api/infra/config/index.ts:1-68](file://apps/web-ele/src/api/infra/config/index.ts#L1-L68)
- [apps/web-ele/src/api/infra/file/index.ts:1-79](file://apps/web-ele/src/api/infra/file/index.ts#L1-L79)
- [apps/web-ele/src/api/infra/file-config/index.ts:1-85](file://apps/web-ele/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-ele/src/api/infra/job/index.ts:1-78](file://apps/web-ele/src/api/infra/job/index.ts#L1-L78)
- [apps/web-ele/src/api/infra/job-log/index.ts:1-42](file://apps/web-ele/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-ele/src/api/infra/redis/index.ts:1-191](file://apps/web-ele/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-ele/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-ele/src/api/infra/data-source-config/index.ts#L1-L54)

## 详细组件分析

### API 访问日志
- 功能要点
  - 分页查询访问日志列表
  - 导出 Excel
- 关键数据模型
  - 访问日志实体包含请求/响应关键字段、耗时、结果等
- 典型调用流程
  - 组件发起分页查询，后端返回分页结果
  - 用户点击导出，前端触发下载请求

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "API 访问日志 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getApiAccessLogPage(params)
API->>Req : GET /infra/api-access-log/page
Req->>Srv : 发送请求
Srv-->>Req : 返回分页数据
Req-->>API : 解析响应
API-->>UI : 返回 PageResult
UI->>API : exportApiAccessLog(params)
API->>Req : GET /infra/api-access-log/export-excel
Req->>Srv : 发送下载请求
Srv-->>Req : 返回 Excel 文件流
Req-->>API : 触发浏览器下载
```

图表来源
- [apps/web-ele/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-ele/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-ele/src/api/infra/api-access-log/index.ts#L1-L45)

### API 错误日志
- 功能要点
  - 分页查询错误日志列表
  - 更新处理状态
  - 导出 Excel
- 关键数据模型
  - 错误日志实体包含异常堆栈、处理状态、处理人等
- 典型调用流程
  - 组件发起分页查询
  - 用户更新处理状态，后端持久化
  - 用户导出错误日志

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "API 错误日志 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getApiErrorLogPage(params)
API->>Req : GET /infra/api-error-log/page
Req->>Srv : 发送请求
Srv-->>Req : 返回分页数据
Req-->>API : 解析响应
API-->>UI : 返回 PageResult
UI->>API : updateApiErrorLogStatus(id, status)
API->>Req : PUT /infra/api-error-log/update-status
Req->>Srv : 发送更新请求
Srv-->>Req : 返回成功
Req-->>API : 解析响应
API-->>UI : 刷新列表
UI->>API : exportApiErrorLog(params)
API->>Req : GET /infra/api-error-log/export-excel
Req->>Srv : 发送下载请求
Srv-->>Req : 返回 Excel 文件流
Req-->>API : 触发浏览器下载
```

图表来源
- [apps/web-ele/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-ele/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-ele/src/api/infra/api-error-log/index.ts#L1-L56)

### 代码生成
- 功能要点
  - 表定义列表/分页/详情
  - 修改表定义
  - 同步数据库表结构
  - 预览生成代码
  - 下载生成代码
  - 基于数据库批量创建表定义
  - 删除/批量删除
- 关键数据模型
  - 表定义、列定义、数据库表、生成详情、预览结果、更新/创建请求体
- 典型调用流程
  - 选择数据源，列出可选表，批量创建表定义
  - 编辑表/列定义，同步数据库结构
  - 预览生成代码，确认后下载压缩包

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "代码生成 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getCodegenTableList(dataSourceConfigId)
API->>Req : GET /infra/codegen/table/list
Req->>Srv : 发送请求
Srv-->>Req : 返回表列表
Req-->>API : 解析响应
API-->>UI : 渲染可选表
UI->>API : createCodegenList(req)
API->>Req : POST /infra/codegen/create-list
Req->>Srv : 发送批量创建请求
Srv-->>Req : 返回成功
Req-->>API : 解析响应
API-->>UI : 刷新列表
UI->>API : syncCodegenFromDB(tableId)
API->>Req : PUT /infra/codegen/sync-from-db
Req->>Srv : 发送同步请求
Srv-->>Req : 返回成功
Req-->>API : 解析响应
API-->>UI : 刷新列定义
UI->>API : previewCodegen(tableId)
API->>Req : GET /infra/codegen/preview
Req->>Srv : 发送请求
Srv-->>Req : 返回预览代码
Req-->>API : 解析响应
API-->>UI : 展示预览
UI->>API : downloadCodegen(tableId)
API->>Req : GET /infra/codegen/download
Req->>Srv : 发送下载请求
Srv-->>Req : 返回压缩包
Req-->>API : 触发浏览器下载
```

图表来源
- [apps/web-ele/src/api/infra/codegen/index.ts:1-169](file://apps/web-ele/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/codegen/index.ts:1-169](file://apps/web-ele/src/api/infra/codegen/index.ts#L1-L169)

### 系统配置
- 功能要点
  - 分页查询参数配置
  - 详情查询
  - 新增/修改/删除/批量删除
  - 导出 Excel
  - 按键取值
- 关键数据模型
  - 参数配置实体包含分类、名称、键、值、类型、可见性等
- 典型调用流程
  - 列表分页查询
  - 新增/修改后刷新列表
  - 按键取值用于运行时读取配置

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "系统配置 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getConfigPage(params)
API->>Req : GET /infra/config/page
Req->>Srv : 发送请求
Srv-->>Req : 返回分页数据
Req-->>API : 解析响应
API-->>UI : 渲染列表
UI->>API : getConfigKey(key)
API->>Req : GET /infra/config/get-value-by-key
Req->>Srv : 发送请求
Srv-->>Req : 返回字符串值
Req-->>API : 解析响应
API-->>UI : 使用配置值
```

图表来源
- [apps/web-ele/src/api/infra/config/index.ts:1-68](file://apps/web-ele/src/api/infra/config/index.ts#L1-L68)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/config/index.ts:1-68](file://apps/web-ele/src/api/infra/config/index.ts#L1-L68)

### 文件管理
- 功能要点
  - 分页查询文件列表
  - 删除/批量删除
  - 预签名地址获取
  - 上传文件（支持进度回调）
  - 创建文件记录
- 关键数据模型
  - 文件实体、预签名响应、上传请求体
- 典型调用流程
  - 上传前获取预签名地址，直传对象存储
  - 上传完成后创建文件记录

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "文件管理 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getFilePresignedUrl(name, directory?)
API->>Req : GET /infra/file/presigned-url
Req->>Srv : 发送请求
Srv-->>Req : 返回预签名地址
Req-->>API : 解析响应
API-->>UI : 调用直传 SDK
UI->>API : uploadFile(file, onUploadProgress?)
API->>Req : UPLOAD /infra/file/upload
Req->>Srv : 发送上传请求
Srv-->>Req : 返回成功
Req-->>API : 解析响应
API-->>UI : 刷新列表
UI->>API : createFile(fileInfo)
API->>Req : POST /infra/file/create
Req->>Srv : 发送创建请求
Srv-->>Req : 返回成功
Req-->>API : 解析响应
API-->>UI : 刷新列表
```

图表来源
- [apps/web-ele/src/api/infra/file/index.ts:1-79](file://apps/web-ele/src/api/infra/file/index.ts#L1-L79)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/file/index.ts:1-79](file://apps/web-ele/src/api/infra/file/index.ts#L1-L79)

### 文件存储配置
- 功能要点
  - 分页查询文件配置
  - 详情查询
  - 切换主配置
  - 新增/修改/删除/批量删除
  - 测试连接
- 关键数据模型
  - 存储配置实体（本地/FTP/OSS/S3 等字段）
- 典型调用流程
  - 新建/修改配置后进行连通性测试
  - 切换主配置后影响默认上传行为

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "文件存储配置 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : testFileConfig(id)
API->>Req : GET /infra/file-config/test
Req->>Srv : 发送测试请求
Srv-->>Req : 返回测试结果
Req-->>API : 解析响应
API-->>UI : 展示测试状态
```

图表来源
- [apps/web-ele/src/api/infra/file-config/index.ts:1-85](file://apps/web-ele/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/file-config/index.ts:1-85](file://apps/web-ele/src/api/infra/file-config/index.ts#L1-L85)

### 定时任务
- 功能要点
  - 分页查询任务
  - 详情查询
  - 新增/修改/删除/批量删除
  - 导出 Excel
  - 启停控制
  - 立即执行一次
  - 获取下 N 次执行时间
- 关键数据模型
  - 任务实体包含处理器名称/参数、Cron 表达式、重试策略、监控超时等
- 典型调用流程
  - 新建任务后启用，观察下 N 次执行时间
  - 手动触发一次验证处理器逻辑

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "定时任务 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getJobNextTimes(id)
API->>Req : GET /infra/job/get_next_times
Req->>Srv : 发送请求
Srv-->>Req : 返回下 N 次时间
Req-->>API : 解析响应
API-->>UI : 展示下次执行时间
UI->>API : runJob(id)
API->>Req : PUT /infra/job/trigger
Req->>Srv : 发送触发请求
Srv-->>Req : 返回成功
Req-->>API : 解析响应
API-->>UI : 刷新状态
```

图表来源
- [apps/web-ele/src/api/infra/job/index.ts:1-78](file://apps/web-ele/src/api/infra/job/index.ts#L1-L78)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/job/index.ts:1-78](file://apps/web-ele/src/api/infra/job/index.ts#L1-L78)

### 定时任务日志
- 功能要点
  - 分页查询任务日志
  - 详情查询
  - 导出 Excel
- 关键数据模型
  - 任务日志实体包含执行时间、耗时、状态、结果等
- 典型调用流程
  - 查看某次执行的详细结果与耗时

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "定时任务日志 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getJobLogPage(params)
API->>Req : GET /infra/job-log/page
Req->>Srv : 发送请求
Srv-->>Req : 返回分页数据
Req-->>API : 解析响应
API-->>UI : 渲染日志列表
UI->>API : getJobLog(id)
API->>Req : GET /infra/job-log/get
Req->>Srv : 发送请求
Srv-->>Req : 返回日志详情
Req-->>API : 解析响应
API-->>UI : 展示执行详情
```

图表来源
- [apps/web-ele/src/api/infra/job-log/index.ts:1-42](file://apps/web-ele/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/job-log/index.ts:1-42](file://apps/web-ele/src/api/infra/job-log/index.ts#L1-L42)

### Redis 监控
- 功能要点
  - 获取 Redis 监控信息（包含信息、DB 大小、命令统计）
- 关键数据模型
  - RedisInfo、RedisCommandStats、RedisMonitorInfo
- 典型调用流程
  - 页面加载时拉取监控信息，展示内存、连接、命令统计等

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "Redis 监控 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getRedisMonitorInfo()
API->>Req : GET /infra/redis/get-monitor-info
Req->>Srv : 发送请求
Srv-->>Req : 返回监控聚合信息
Req-->>API : 解析响应
API-->>UI : 渲染监控面板
```

图表来源
- [apps/web-ele/src/api/infra/redis/index.ts:1-191](file://apps/web-ele/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/redis/index.ts:1-191](file://apps/web-ele/src/api/infra/redis/index.ts#L1-L191)

### 数据源配置
- 功能要点
  - 列表/详情查询
  - 新增/修改/删除/批量删除
- 关键数据模型
  - 数据源配置实体包含连接信息、凭据等
- 典型调用流程
  - 新建数据源配置后用于代码生成等场景

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "数据源配置 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : getDataSourceConfigList()
API->>Req : GET /infra/data-source-config/list
Req->>Srv : 发送请求
Srv-->>Req : 返回配置列表
Req-->>API : 解析响应
API-->>UI : 渲染选择器
```

图表来源
- [apps/web-ele/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-ele/src/api/infra/data-source-config/index.ts#L1-L54)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

章节来源
- [apps/web-ele/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-ele/src/api/infra/data-source-config/index.ts#L1-L54)

## 依赖关系分析
基础设施 API 模块之间存在清晰的职责边界，但都共享同一请求客户端封装，具备统一的鉴权、租户、加密、错误处理等横切能力。

```mermaid
graph LR
Req["请求客户端(request.ts)"] --> ACC["api-access-log"]
Req --> ERR["api-error-log"]
Req --> GEN["codegen"]
Req --> CFG["config"]
Req --> FIL["file"]
Req --> FCFG["file-config"]
Req --> JOB["job"]
Req --> JLOG["job-log"]
Req --> REDIS["redis"]
Req --> DSC["data-source-config"]
```

图表来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/api/infra/api-access-log/index.ts:1-45](file://apps/web-ele/src/api/infra/api-access-log/index.ts#L1-L45)
- [apps/web-ele/src/api/infra/api-error-log/index.ts:1-56](file://apps/web-ele/src/api/infra/api-error-log/index.ts#L1-L56)
- [apps/web-ele/src/api/infra/codegen/index.ts:1-169](file://apps/web-ele/src/api/infra/codegen/index.ts#L1-L169)
- [apps/web-ele/src/api/infra/config/index.ts:1-68](file://apps/web-ele/src/api/infra/config/index.ts#L1-L68)
- [apps/web-ele/src/api/infra/file/index.ts:1-79](file://apps/web-ele/src/api/infra/file/index.ts#L1-L79)
- [apps/web-ele/src/api/infra/file-config/index.ts:1-85](file://apps/web-ele/src/api/infra/file-config/index.ts#L1-L85)
- [apps/web-ele/src/api/infra/job/index.ts:1-78](file://apps/web-ele/src/api/infra/job/index.ts#L1-L78)
- [apps/web-ele/src/api/infra/job-log/index.ts:1-42](file://apps/web-ele/src/api/infra/job-log/index.ts#L1-L42)
- [apps/web-ele/src/api/infra/redis/index.ts:1-191](file://apps/web-ele/src/api/infra/redis/index.ts#L1-L191)
- [apps/web-ele/src/api/infra/data-source-config/index.ts:1-54](file://apps/web-ele/src/api/infra/data-source-config/index.ts#L1-L54)

章节来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

## 性能考量
- 分页查询：优先使用分页接口，避免一次性加载大量数据。
- 导出功能：导出接口通常返回大体量数据，建议在后台异步生成并提供下载链接，前端通过轮询或通知机制获取。
- 上传优化：直传对象存储时结合断点续传与并发策略，减少失败重传成本。
- 缓存与监控：Redis 监控信息可用于评估缓存命中率与内存压力，指导容量规划。
- 定时任务：合理设置 Cron 表达式与重试间隔，避免热点时段集中执行。

## 故障排查指南
- 鉴权失败
  - 现象：出现 401 或自动跳转登录
  - 排查：检查请求头 Authorization 是否正确；刷新令牌流程是否成功
- 响应解密失败
  - 现象：提示响应数据解密失败
  - 排查：确认响应头加密标识与本地解密配置一致
- 下载/上传异常
  - 现象：下载无响应或上传中断
  - 排查：检查预签名地址有效期、网络稳定性、对象存储权限
- 导出失败
  - 现象：导出接口报错或无文件
  - 排查：确认后台导出任务状态与磁盘空间

章节来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

## 结论
Element Plus 应用中的基础设施 API 以模块化方式组织，围绕访问日志、错误日志、代码生成、配置、文件、定时任务、Redis 监控与数据源配置等能力域提供统一的前端接口层。通过请求客户端封装，实现了鉴权、租户、加密、错误处理等横切能力，保障了系统的安全性与可维护性。建议在生产环境中配合后台异步导出、直传优化与合理的任务调度策略，持续提升用户体验与系统稳定性。

## 附录
- 路由模块
  - 基础设施路由模块文件用于导航到各功能页面，便于在 UI 中快速定位与访问相关功能。

章节来源
- [apps/web-ele/src/router/routes/modules/infra.ts](file://apps/web-ele/src/router/routes/modules/infra.ts)