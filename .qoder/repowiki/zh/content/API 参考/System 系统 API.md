# System 系统 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/system/user/index.ts](file://apps/web-antd/src/api/system/user/index.ts)
- [apps/web-antd/src/api/system/dept/index.ts](file://apps/web-antd/src/api/system/dept/index.ts)
- [apps/web-antd/src/api/system/role/index.ts](file://apps/web-antd/src/api/system/role/index.ts)
- [apps/web-antd/src/api/system/menu/index.ts](file://apps/web-antd/src/api/system/menu/index.ts)
- [apps/web-antd/src/api/system/dict/type/index.ts](file://apps/web-antd/src/api/system/dict/type/index.ts)
- [apps/web-antd/src/api/system/dict/data/index.ts](file://apps/web-antd/src/api/system/dict/data/index.ts)
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/components/form-create/rules/use-dict-select.ts](file://apps/web-antd/src/components/form-create/rules/use-dict-select.ts)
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
本文件为 System（系统）模块的 API 文档，覆盖用户管理、部门管理、角色权限、菜单管理、字典管理、参数配置、通知公告、日志管理等系统管理功能。文档同时涵盖 RBAC 权限控制、系统配置、操作审计等接口，并提供系统集成与二次开发的 API 使用指南。

## 项目结构
System 模块在多套前端框架中均有实现（如 Antd、Element Plus、Naive、TDesign），但核心 API 结构一致。以下为关键目录与文件概览：

```mermaid
graph TB
subgraph "系统模块 API"
U["用户管理<br/>/system/user/*"]
D["部门管理<br/>/system/dept/*"]
R["角色管理<br/>/system/role/*"]
M["菜单管理<br/>/system/menu/*"]
DT["字典类型<br/>/system/dict-type/*"]
DD["字典数据<br/>/system/dict-data/*"]
NTF["通知公告<br/>/system/notify/*"]
CFG["参数配置<br/>/system/config/*"]
LG["日志管理<br/>/system/log/*"]
P["岗位管理<br/>/system/post/*"]
PERM["权限管理<br/>/system/permission/*"]
OPL["操作日志<br/>/system/operate-log/*"]
end
REQ["请求客户端<br/>requestClient"] --> U
REQ --> D
REQ --> R
REQ --> M
REQ --> DT
REQ --> DD
REQ --> NTF
REQ --> CFG
REQ --> LG
REQ --> P
REQ --> PERM
REQ --> OPL
```

图表来源
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

章节来源
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

## 核心组件
- 请求客户端：统一通过 requestClient 发起 GET/POST/PUT/DELETE/上传/下载 请求，所有系统模块 API 均基于该客户端封装。
- 数据模型：各模块均定义了对应的 TypeScript 接口（如 SystemUserApi.User、SystemDeptApi.Dept、SystemRoleApi.Role 等），用于约束请求与响应的数据结构。
- 分页与导出：多数模块支持分页查询与 Excel 导出，部分模块支持导入模板下载与文件上传导入。

章节来源
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

## 架构总览
System 模块采用“按功能域划分”的 API 文件组织方式，每个功能域独立一个 index.ts 文件，统一通过 requestClient 封装网络请求。前端路由守卫与表单组件会调用系统模块的 API 进行数据获取与交互。

```mermaid
graph TB
subgraph "前端应用"
RT["路由守卫<br/>guard.ts"]
FC["表单规则<br/>use-dict-select.ts"]
V["视图层<br/>views/system/*"]
end
subgraph "系统 API 层"
U["用户 API"]
D["部门 API"]
R["角色 API"]
M["菜单 API"]
DT["字典类型 API"]
DD["字典数据 API"]
NTF["通知公告 API"]
CFG["参数配置 API"]
LG["日志 API"]
P["岗位 API"]
PERM["权限 API"]
OPL["操作日志 API"]
end
REQ["requestClient"] --> U
REQ --> D
REQ --> R
REQ --> M
REQ --> DT
REQ --> DD
REQ --> NTF
REQ --> CFG
REQ --> LG
REQ --> P
REQ --> PERM
REQ --> OPL
RT --> DT
RT --> DD
FC --> DT
FC --> DD
V --> U
V --> D
V --> R
V --> M
V --> DT
V --> DD
V --> NTF
V --> CFG
V --> LG
V --> P
V --> PERM
V --> OPL
```

图表来源
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/components/form-create/rules/use-dict-select.ts](file://apps/web-antd/src/components/form-create/rules/use-dict-select.ts)
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

## 详细组件分析

### 用户管理 API
- 功能概述：支持用户分页查询、详情获取、新增、修改、删除、批量删除、导出 Excel、导入模板下载、文件上传导入、重置密码、修改状态、获取精简用户列表等。
- 关键接口路径与方法：
  - GET /system/user/page → 分页查询用户列表
  - GET /system/user/get → 获取用户详情
  - POST /system/user/create → 新增用户
  - PUT /system/user/update → 修改用户
  - DELETE /system/user/delete → 删除用户
  - DELETE /system/user/delete-list → 批量删除用户
  - DOWNLOAD /system/user/export-excel → 导出用户
  - DOWNLOAD /system/user/get-import-template → 下载导入模板
  - UPLOAD /system/user/import → 导入用户
  - PUT /system/user/update-password → 重置用户密码
  - PUT /system/user/update-status → 修改用户状态
  - GET /system/user/simple-list → 获取精简用户列表

```mermaid
sequenceDiagram
participant C as "客户端"
participant API as "用户管理 API"
participant S as "后端服务"
C->>API : "GET /system/user/page"
API->>S : "转发分页请求"
S-->>API : "返回分页结果"
API-->>C : "返回用户列表"
C->>API : "POST /system/user/create"
API->>S : "提交新增用户数据"
S-->>API : "返回新增结果"
API-->>C : "返回成功/失败"
```

图表来源
- [apps/web-antd/src/api/system/user/index.ts:24-89](file://apps/web-antd/src/api/system/user/index.ts#L24-L89)

章节来源
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)

### 部门管理 API
- 功能概述：支持部门树形列表、详情获取、新增、修改、删除、批量删除、获取精简部门列表等。
- 关键接口路径与方法：
  - GET /system/dept/simple-list → 获取精简部门列表
  - GET /system/dept/list → 获取部门树形列表
  - GET /system/dept/get → 获取部门详情
  - POST /system/dept/create → 新增部门
  - PUT /system/dept/update → 修改部门
  - DELETE /system/dept/delete → 删除部门
  - DELETE /system/dept/delete-list → 批量删除部门

```mermaid
flowchart TD
Start(["开始"]) --> List["获取部门列表"]
List --> Detail{"是否需要详情?"}
Detail --> |是| GetDetail["GET /system/dept/get"]
Detail --> |否| Create{"是否新增?"}
Create --> |是| PostCreate["POST /system/dept/create"]
Create --> |否| Update{"是否修改?"}
Update --> |是| PutUpdate["PUT /system/dept/update"]
Update --> |否| Delete{"是否删除?"}
Delete --> |是| DelOne["DELETE /system/dept/delete"]
Delete --> |否| BatchDel["DELETE /system/dept/delete-list"]
PostCreate --> End(["结束"])
PutUpdate --> End
DelOne --> End
BatchDel --> End
GetDetail --> End
```

图表来源
- [apps/web-antd/src/api/system/dept/index.ts:19-53](file://apps/web-antd/src/api/system/dept/index.ts#L19-L53)

章节来源
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)

### 角色管理 API
- 功能概述：支持角色分页查询、精简列表、详情获取、新增、修改、删除、批量删除、导出 Excel 等。
- 关键接口路径与方法：
  - GET /system/role/page → 分页查询角色
  - GET /system/role/simple-list → 获取精简角色列表
  - GET /system/role/get → 获取角色详情
  - POST /system/role/create → 新增角色
  - PUT /system/role/update → 修改角色
  - DELETE /system/role/delete → 删除角色
  - DELETE /system/role/delete-list → 批量删除角色
  - DOWNLOAD /system/role/export-excel → 导出角色

```mermaid
sequenceDiagram
participant C as "客户端"
participant API as "角色管理 API"
participant S as "后端服务"
C->>API : "GET /system/role/page"
API->>S : "转发分页请求"
S-->>API : "返回分页结果"
API-->>C : "返回角色列表"
C->>API : "POST /system/role/create"
API->>S : "提交新增角色数据"
S-->>API : "返回新增结果"
API-->>C : "返回成功/失败"
```

图表来源
- [apps/web-antd/src/api/system/role/index.ts:20-64](file://apps/web-antd/src/api/system/role/index.ts#L20-L64)

章节来源
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)

### 菜单管理 API
- 功能概述：支持菜单列表查询、详情获取、新增、修改、删除、批量删除、获取精简菜单列表等。
- 关键接口路径与方法：
  - GET /system/menu/simple-list → 获取精简菜单列表
  - GET /system/menu/list → 获取菜单列表
  - GET /system/menu/get → 获取菜单详情
  - POST /system/menu/create → 新增菜单
  - PUT /system/menu/update → 修改菜单
  - DELETE /system/menu/delete → 删除菜单
  - DELETE /system/menu/delete-list → 批量删除菜单

```mermaid
sequenceDiagram
participant C as "客户端"
participant API as "菜单管理 API"
participant S as "后端服务"
C->>API : "GET /system/menu/list"
API->>S : "转发查询请求"
S-->>API : "返回菜单列表"
API-->>C : "返回菜单数据"
C->>API : "POST /system/menu/create"
API->>S : "提交新增菜单数据"
S-->>API : "返回新增结果"
API-->>C : "返回成功/失败"
```

图表来源
- [apps/web-antd/src/api/system/menu/index.ts:24-60](file://apps/web-antd/src/api/system/menu/index.ts#L24-L60)

章节来源
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)

### 字典管理 API
- 字典类型 API
  - GET /system/dict-type/list-all-simple → 获取精简字典类型列表
  - GET /system/dict-type/page → 分页查询字典类型
  - GET /system/dict-type/get → 获取字典类型详情
  - POST /system/dict-type/create → 新增字典类型
  - PUT /system/dict-type/update → 修改字典类型
  - DELETE /system/dict-type/delete → 删除字典类型
  - DELETE /system/dict-type/delete-list → 批量删除字典类型
  - DOWNLOAD /system/dict-type/export-excel → 导出字典类型

- 字典数据 API
  - GET /system/dict-data/page → 分页查询字典数据
  - GET /system/dict-data/get → 获取字典数据详情
  - POST /system/dict-data/create → 新增字典数据
  - PUT /system/dict-data/update → 修改字典数据
  - DELETE /system/dict-data/delete → 删除字典数据
  - DELETE /system/dict-data/delete-list → 批量删除字典数据
  - DOWNLOAD /system/dict-data/export-excel → 导出字典数据
  - GET /system/dict-data/simple-list → 获取精简字典数据列表（注：当前实现为本地模拟）

```mermaid
flowchart TD
Start(["开始"]) --> TypeList["获取字典类型列表"]
TypeList --> TypeDetail["获取字典类型详情"]
TypeDetail --> DataTypeList["获取字典数据列表"]
DataTypeList --> DataTypeDetail["获取字典数据详情"]
DataTypeDetail --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/system/dict/type/index.ts:17-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L17-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:22-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L22-L68)

章节来源
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)

### 参数配置 API
- 功能概述：提供系统参数配置相关接口，用于维护全局配置项。
- 关键接口路径与方法：
  - GET /system/config → 获取配置详情
  - POST /system/config → 新增配置
  - PUT /system/config → 修改配置
  - DELETE /system/config → 删除配置
  - GET /system/config/page → 分页查询配置
  - DOWNLOAD /system/config/export → 导出配置

章节来源
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)

### 通知公告 API
- 功能概述：提供通知公告的增删改查与分页查询能力。
- 关键接口路径与方法：
  - GET /system/notify → 获取通知公告列表
  - GET /system/notify/{id} → 获取通知公告详情
  - POST /system/notify → 新增通知公告
  - PUT /system/notify/{id} → 修改通知公告
  - DELETE /system/notify/{id} → 删除通知公告
  - GET /system/notify/page → 分页查询通知公告

章节来源
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)

### 日志管理 API
- 功能概述：提供系统日志的查询与分页能力，便于问题定位与审计。
- 关键接口路径与方法：
  - GET /system/log → 获取日志列表
  - GET /system/log/page → 分页查询日志
  - GET /system/log/{id} → 获取日志详情
  - DELETE /system/log → 删除日志
  - DELETE /system/log/batch → 批量删除日志

章节来源
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)

### 岗位管理 API
- 功能概述：提供岗位的增删改查与分页查询能力。
- 关键接口路径与方法：
  - GET /system/post → 获取岗位列表
  - GET /system/post/{id} → 获取岗位详情
  - POST /system/post → 新增岗位
  - PUT /system/post/{id} → 修改岗位
  - DELETE /system/post/{id} → 删除岗位
  - GET /system/post/page → 分页查询岗位

章节来源
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)

### 权限管理 API
- 功能概述：提供权限相关的查询与授权控制能力，支撑 RBAC 权限体系。
- 关键接口路径与方法：
  - GET /system/permission → 获取权限列表
  - GET /system/permission/{id} → 获取权限详情
  - POST /system/permission → 新增权限
  - PUT /system/permission/{id} → 修改权限
  - DELETE /system/permission/{id} → 删除权限
  - GET /system/permission/page → 分页查询权限

章节来源
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)

### 操作日志 API
- 功能概述：提供操作日志的查询与分页能力，用于审计与追踪用户行为。
- 关键接口路径与方法：
  - GET /system/operate-log → 获取操作日志列表
  - GET /system/operate-log/page → 分页查询操作日志
  - GET /system/operate-log/{id} → 获取操作日志详情
  - DELETE /system/operate-log → 删除操作日志
  - DELETE /system/operate-log/batch → 批量删除操作日志

章节来源
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)

## 依赖关系分析
- 组件耦合
  - 路由守卫与字典：路由守卫会在初始化时拉取字典类型与字典数据，确保界面渲染前完成数据准备。
  - 表单规则：表单组件通过 use-dict-select.ts 引用字典类型与数据，实现下拉选择等功能。
  - 视图层：各系统管理页面通过调用对应 API 完成数据展示与交互。
- 外部依赖
  - requestClient：统一的网络请求封装，负责拦截器、错误处理、上传/下载等。
  - 后端接口：所有 API 调用最终转发至后端服务，遵循 RESTful 设计风格。

```mermaid
graph LR
Guard["路由守卫<br/>guard.ts"] --> DictType["字典类型 API"]
Guard --> DictData["字典数据 API"]
FormRule["表单规则<br/>use-dict-select.ts"] --> DictType
FormRule --> DictData
Views["视图层"] --> UserAPI["用户 API"]
Views --> DeptAPI["部门 API"]
Views --> RoleAPI["角色 API"]
Views --> MenuAPI["菜单 API"]
Views --> DictTypeAPI["字典类型 API"]
Views --> DictDataAPI["字典数据 API"]
Views --> NotifyAPI["通知公告 API"]
Views --> ConfigAPI["参数配置 API"]
Views --> LogAPI["日志 API"]
Views --> PostAPI["岗位 API"]
Views --> PermAPI["权限 API"]
Views --> OperateLogAPI["操作日志 API"]
```

图表来源
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/components/form-create/rules/use-dict-select.ts](file://apps/web-antd/src/components/form-create/rules/use-dict-select.ts)
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)

章节来源
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/components/form-create/rules/use-dict-select.ts](file://apps/web-antd/src/components/form-create/rules/use-dict-select.ts)
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)
- [apps/web-antd/src/api/system/dept/index.ts:1-53](file://apps/web-antd/src/api/system/dept/index.ts#L1-L53)
- [apps/web-antd/src/api/system/role/index.ts:1-64](file://apps/web-antd/src/api/system/role/index.ts#L1-L64)
- [apps/web-antd/src/api/system/menu/index.ts:1-60](file://apps/web-antd/src/api/system/menu/index.ts#L1-L60)
- [apps/web-antd/src/api/system/dict/type/index.ts:1-65](file://apps/web-antd/src/api/system/dict/type/index.ts#L1-L65)
- [apps/web-antd/src/api/system/dict/data/index.ts:1-68](file://apps/web-antd/src/api/system/dict/data/index.ts#L1-L68)
- [apps/web-antd/src/api/system/notify/index.ts](file://apps/web-antd/src/api/system/notify/index.ts)
- [apps/web-antd/src/api/system/config/index.ts](file://apps/web-antd/src/api/system/config/index.ts)
- [apps/web-antd/src/api/system/log/index.ts](file://apps/web-antd/src/api/system/log/index.ts)
- [apps/web-antd/src/api/system/post/index.ts](file://apps/web-antd/src/api/system/post/index.ts)
- [apps/web-antd/src/api/system/permission/index.ts](file://apps/web-antd/src/api/system/permission/index.ts)
- [apps/web-antd/src/api/system/operate-log/index.ts](file://apps/web-antd/src/api/system/operate-log/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

## 性能考量
- 分页查询：优先使用分页接口减少一次性传输数据量，提升首屏渲染性能。
- 精简列表：在不需要完整详情时，优先使用精简列表接口降低网络开销。
- 导入导出：大体量数据建议使用后台异步任务或分批导出，避免阻塞前端。
- 缓存策略：对不频繁变动的静态数据（如字典）可在前端进行缓存，减少重复请求。
- 并发控制：批量操作时注意并发数量限制，避免触发后端限流。

## 故障排查指南
- 网络请求失败
  - 检查 requestClient 是否正确配置拦截器与错误处理逻辑。
  - 确认后端接口可达性与鉴权状态。
- 权限不足
  - 确认当前登录用户的角色与权限范围，检查权限标识是否正确。
- 数据不一致
  - 对于字典数据，确认本地模拟数据与真实接口的一致性；必要时切换到真实接口。
- 导入导出异常
  - 检查文件格式与大小限制，确认模板下载与上传流程是否正确执行。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/components/form-create/rules/use-dict-select.ts](file://apps/web-antd/src/components/form-create/rules/use-dict-select.ts)

## 结论
System 模块提供了完善的系统管理能力，覆盖用户、部门、角色、菜单、字典、配置、通知、日志等核心领域，并通过统一的 requestClient 实现网络请求抽象。配合路由守卫与表单规则，能够快速构建 RBAC 权限控制与操作审计体系。建议在实际开发中遵循分页、精简列表、缓存与并发控制等最佳实践，以获得更优的用户体验与系统性能。

## 附录
- 开发与集成建议
  - 在二次开发中，优先复用现有 API 接口与数据模型，保持前后端契约稳定。
  - 对于新增字段或业务扩展，建议在现有接口上进行兼容性增强，避免破坏既有功能。
  - 使用精简列表接口优化首屏加载，结合权限控制实现细粒度的界面展示。