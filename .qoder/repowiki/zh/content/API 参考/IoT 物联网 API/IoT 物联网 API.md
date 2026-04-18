# IoT 物联网 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/iot/device/device/index.ts](file://apps/web-antd/src/api/iot/device/device/index.ts)
- [apps/web-antd/src/api/iot/alert/config/index.ts](file://apps/web-antd/src/api/iot/alert/config/index.ts)
- [apps/web-antd/src/api/iot/alert/record/index.ts](file://apps/web-antd/src/api/iot/alert/record/index.ts)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts](file://apps/web-antd/src/api/iot/ota/firmware/index.ts)
- [apps/web-antd/src/api/iot/ota/task/index.ts](file://apps/web-antd/src/api/iot/ota/task/index.ts)
- [apps/web-antd/src/api/iot/thingmodel/index.ts](file://apps/web-antd/src/api/iot/thingmodel/index.ts)
- [packages/constants/src/dict-enum.ts](file://packages/constants/src/dict-enum.ts)
- [packages/constants/src/biz-iot-enum.ts](file://packages/constants/src/biz-iot-enum.ts)
- [apps/web-antd/src/views/iot/utils/constants.ts](file://apps/web-antd/src/views/iot/utils/constants.ts)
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
本文件为物联网（IoT）模块的 API 文档，覆盖设备管理、告警管理、OTA 升级、物模型、规则引擎等能力。文档面向前后端开发者与集成方，提供接口规范、数据模型、调用流程与协议说明，并给出常见问题排查建议与最佳实践。

## 项目结构
IoT 相关 API 主要位于前端应用的统一请求封装之上，按功能域划分在 iot 子目录中，包括：
- 设备管理：设备分页、详情、导入导出、属性查询、消息收发、网关子设备管理等
- 告警管理：告警配置与记录的分页、新增、修改、启用/禁用、处理与批量处理
- OTA 升级：固件管理与升级任务管理（创建、启动、暂停、恢复、取消）
- 物模型：物模型分页、详情、按产品查询、属性/事件/服务定义、TS L导入导出占位
- 规则引擎：通过“业务方法”常量与物模型解析联动，支持基于属性/事件/服务的规则触发

```mermaid
graph TB
subgraph "前端 API 层"
REQ["请求客户端<br/>apps/web-antd/src/api/request.ts"]
DEV["设备 API<br/>apps/web-antd/src/api/iot/device/device/index.ts"]
ALERT_CFG["告警配置 API<br/>apps/web-antd/src/api/iot/alert/config/index.ts"]
ALERT_REC["告警记录 API<br/>apps/web-antd/src/api/iot/alert/record/index.ts"]
OTA_FW["OTA 固件 API<br/>apps/web-antd/src/api/iot/ota/firmware/index.ts"]
OTA_TASK["OTA 任务 API<br/>apps/web-antd/src/api/iot/ota/task/index.ts"]
TM["物模型 API<br/>apps/web-antd/src/api/iot/thingmodel/index.ts"]
end
REQ --> DEV
REQ --> ALERT_CFG
REQ --> ALERT_REC
REQ --> OTA_FW
REQ --> OTA_TASK
REQ --> TM
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/thingmodel/index.ts:1-187](file://apps/web-antd/src/api/iot/thingmodel/index.ts#L1-L187)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/thingmodel/index.ts:1-187](file://apps/web-antd/src/api/iot/thingmodel/index.ts#L1-L187)

## 核心组件
- 请求客户端：统一封装鉴权头、多租户头、响应解密、错误提示与刷新 Token 机制
- 设备 API：设备 CRUD、分组、认证信息、导入导出、属性查询、消息收发、网关子设备
- 告警 API：配置与记录的分页、新增、修改、启停、处理与批量处理
- OTA API：固件与任务管理，含状态变更与任务控制
- 物模型 API：物模型分页、详情、按产品查询、TSL 导入导出占位
- 枚举与字典：设备状态、告警级别、协议类型、规则触发类型等

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/thingmodel/index.ts:1-187](file://apps/web-antd/src/api/iot/thingmodel/index.ts#L1-L187)
- [packages/constants/src/dict-enum.ts:149-168](file://packages/constants/src/dict-enum.ts#L149-L168)
- [packages/constants/src/biz-iot-enum.ts:69-130](file://packages/constants/src/biz-iot-enum.ts#L69-L130)
- [apps/web-antd/src/views/iot/utils/constants.ts:64-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L64-L105)

## 架构总览
IoT 前端 API 通过统一请求客户端完成鉴权、加密、响应解密与错误处理；各功能域 API 以命名空间与函数形式暴露，遵循 REST 风格路径约定，便于在视图层组合调用。

```mermaid
sequenceDiagram
participant UI as "前端页面"
participant API as "IoT API 函数"
participant REQ as "请求客户端"
participant S as "后端服务"
UI->>API : 调用设备分页查询
API->>REQ : 发起 GET /iot/device/page
REQ->>REQ : 注入 Authorization/租户头/加密头
REQ->>S : 发送请求
S-->>REQ : 返回 JSON 响应
REQ-->>API : 解密/标准化响应
API-->>UI : 返回分页结果
```

图表来源
- [apps/web-antd/src/api/request.ts:70-184](file://apps/web-antd/src/api/request.ts#L70-L184)
- [apps/web-antd/src/api/iot/device/device/index.ts:76-82](file://apps/web-antd/src/api/iot/device/device/index.ts#L76-L82)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)

## 详细组件分析

### 设备管理 API
- 功能点
  - 分页查询、详情、新增、修改、删除、批量删除
  - 设备分组更新、导入模板下载、Excel 导入、设备数量统计
  - 精简列表（按产品或类型）、位置列表（地图展示）
  - 设备属性：最新值与历史值查询
  - 设备消息：分页、配对分页、发送消息
  - 网关子设备：绑定、解绑、子设备列表、未绑定分页

- 关键接口与路径
  - 设备分页：GET /iot/device/page
  - 设备详情：GET /iot/device/get
  - 新增设备：POST /iot/device/create
  - 修改设备：PUT /iot/device/update
  - 删除设备：DELETE /iot/device/delete
  - 批量删除：DELETE /iot/device/delete-list
  - 更新分组：PUT /iot/device/update-group
  - 导出 Excel：GET /iot/device/export-excel
  - 设备数量：GET /iot/device/count
  - 精简列表：GET /iot/device/simple-list
  - 位置列表：GET /iot/device/location-list
  - 导入模板：GET /iot/device/get-import-template
  - 导入设备：POST /iot/device/import
  - 最新属性：GET /iot/device/property/get-latest
  - 历史属性：GET /iot/device/property/history-list
  - 认证信息：GET /iot/device/get-auth-info
  - 消息分页：GET /iot/device/message/page
  - 消息配对分页：GET /iot/device/message/pair-page
  - 发送消息：POST /iot/device/message/send
  - 绑定网关：PUT /iot/device/bind-gateway
  - 解绑网关：PUT /iot/device/unbind-gateway
  - 子设备列表：GET /iot/device/sub-device-list
  - 未绑定子设备分页：GET /iot/device/unbound-sub-device-page

- 数据模型要点
  - 设备实体包含设备名称、序列号、产品信息、网关 ID、状态、经纬度、配置等
  - 属性查询返回标识符、值、更新时间、数据类型与规格
  - 消息发送请求包含设备 ID、方法与参数

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)

### 告警管理 API
- 功能点
  - 告警配置：分页、详情、列表、新增、修改、删除、批量删除、启停、简单列表
  - 告警记录：分页、详情、处理（含批量处理）、删除（含批量删除）

- 关键接口与路径
  - 配置分页：GET /iot/alert-config/page
  - 配置详情：GET /iot/alert-config/get
  - 配置列表：GET /iot/alert-config/list
  - 新增配置：POST /iot/alert-config/create
  - 修改配置：PUT /iot/alert-config/update
  - 删除配置：DELETE /iot/alert-config/delete
  - 批量删除配置：DELETE /iot/alert-config/delete-list
  - 启用/禁用：PUT /iot/alert-config/toggle
  - 简单列表：GET /iot/alert-config/simple-list

  - 记录分页：GET /iot/alert-record/page
  - 记录详情：GET /iot/alert-record/get
  - 处理记录：PUT /iot/alert-record/process
  - 批量处理：PUT /iot/alert-record/batch-process
  - 删除记录：DELETE /iot/alert-record/delete
  - 批量删除记录：DELETE /iot/alert-record/delete-list

- 数据模型要点
  - 配置包含名称、描述、级别、状态、关联规则 ID、接收人与接收方式
  - 记录包含配置信息、设备信息、告警消息、处理状态与备注

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)

### OTA 升级 API
- 功能点
  - 固件管理：分页、详情、新增、修改、删除、批量删除、状态更新、按产品查询
  - 任务管理：分页、详情、新增、修改、删除、批量删除、启动、暂停、恢复、取消

- 关键接口与路径
  - 固件分页：GET /iot/ota/firmware/page
  - 固件详情：GET /iot/ota/firmware/get
  - 新增固件：POST /iot/ota/firmware/create
  - 修改固件：PUT /iot/ota/firmware/update
  - 删除固件：DELETE /iot/ota/firmware/delete
  - 批量删除固件：DELETE /iot/ota/firmware/delete-list
  - 更新状态：PUT /iot/ota/firmware/update-status
  - 按产品查询：GET /iot/ota/firmware/list-by-product-id

  - 任务分页：GET /iot/ota/task/page
  - 任务详情：GET /iot/ota/task/get
  - 新增任务：POST /iot/ota/task/create
  - 修改任务：PUT /iot/ota/task/update
  - 删除任务：DELETE /iot/ota/task/delete
  - 批量删除任务：DELETE /iot/ota/task/delete-list
  - 启动任务：PUT /iot/ota/task/start
  - 暂停任务：PUT /iot/ota/task/pause
  - 恢复任务：PUT /iot/ota/task/resume
  - 取消任务：PUT /iot/ota/task/cancel

- 数据模型要点
  - 固件包含名称、版本、产品 ID、文件信息、状态
  - 任务包含名称、描述、固件 ID、产品信息、设备范围与设备列表、状态与计数

章节来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)

### 物模型 API
- 功能点
  - 物模型分页、详情、按产品查询
  - 属性/事件/服务定义与数据规格
  - TSL 导入导出（预留接口）

- 关键接口与路径
  - 分页：GET /iot/thing-model/page
  - 详情：GET /iot/thing-model/get
  - 按产品查询：GET /iot/thing-model/list
  - 新增：POST /iot/thing-model/create
  - 修改：PUT /iot/thing-model/update
  - 删除：DELETE /iot/thing-model/delete
  - 获取 TSL：GET /iot/thing-model/get-tsl
  - 导入 TSL：POST /iot/thing-model/import-tsl（预留）
  - 导出 TSL：GET /iot/thing-model/export-tsl（预留）

- 数据模型要点
  - 物模型包含标识符、名称、描述、类型、属性/事件/服务定义
  - 属性/事件/服务包含标识符、名称、访问模式/调用类型、数据类型与规格
  - 数值型数据规格包含最小值、最大值、步长、单位
  - 枚举/布尔型数据规格包含取值与名称

章节来源
- [apps/web-antd/src/api/iot/thingmodel/index.ts:1-187](file://apps/web-antd/src/api/iot/thingmodel/index.ts#L1-L187)
- [apps/web-antd/src/views/iot/utils/constants.ts:64-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L64-L105)

### 规则引擎与协议说明
- 业务方法常量
  - 设备注册、子设备注册、属性上报/设置、事件上报、服务调用、配置推送、OTA 固件信息推送与进度上报
- 规则场景触发类型与动作类型
  - 通过字典枚举定义规则场景的触发类型与动作类型

章节来源
- [packages/constants/src/biz-iot-enum.ts:69-130](file://packages/constants/src/biz-iot-enum.ts#L69-L130)
- [packages/constants/src/dict-enum.ts:149-168](file://packages/constants/src/dict-enum.ts#L149-L168)

## 依赖关系分析
- 统一请求客户端
  - 注入 Authorization、语言、租户头
  - 支持请求/响应加解密
  - 统一响应格式与错误提示
  - 刷新 Token 与重新认证
- 功能域 API
  - 以命名空间组织，函数名即接口语义
  - 参数遵循分页参数 PageParam，返回 PageResult<T>
  - 文件上传/下载通过专用方法实现

```mermaid
graph LR
REQ["请求客户端<br/>request.ts"] --> DEV["设备 API"]
REQ --> ALERT_CFG["告警配置 API"]
REQ --> ALERT_REC["告警记录 API"]
REQ --> OTA_FW["OTA 固件 API"]
REQ --> OTA_TASK["OTA 任务 API"]
REQ --> TM["物模型 API"]
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/thingmodel/index.ts:1-187](file://apps/web-antd/src/api/iot/thingmodel/index.ts#L1-L187)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 性能考量
- 分页查询优先：设备、告警记录、固件、任务均提供分页接口，建议在大数据量场景下使用分页
- 批量操作：提供批量删除与批量处理接口，减少请求次数
- 导入导出：Excel 导出与导入采用下载/上传方式，注意文件大小限制与网络稳定性
- 缓存策略：GET 请求默认添加防缓存头，确保实时性
- 加解密：仅对明确标记加密的请求进行加解密，避免不必要的性能损耗

## 故障排查指南
- 鉴权失败
  - 现象：401 未授权或弹出登录框
  - 排查：检查 Access Token 是否存在与有效；刷新 Token 流程是否成功
- 响应解密失败
  - 现象：响应解密异常
  - 排查：确认响应头加密标识、服务端返回的加密数据格式
- 错误提示
  - 统一错误拦截会根据后端返回的错误字段提示，若为空则按状态码提示
- 网络与缓存
  - GET 请求已添加防缓存头，若仍出现旧数据，请检查代理或浏览器缓存

章节来源
- [apps/web-antd/src/api/request.ts:150-184](file://apps/web-antd/src/api/request.ts#L150-L184)

## 结论
IoT 模块的前端 API 已形成清晰的功能域划分与统一的请求封装，覆盖设备全生命周期、告警闭环、OTA 升级与物模型管理。结合业务方法与规则引擎枚举，可快速构建从设备接入、数据采集、远程升级到规则联动的完整方案。

## 附录
- 常用枚举与字典
  - 设备状态、告警级别、协议类型、规则触发/动作类型等
- 物模型数据规格
  - 数值型、枚举/布尔型数据规格字段与含义

章节来源
- [packages/constants/src/dict-enum.ts:149-168](file://packages/constants/src/dict-enum.ts#L149-L168)
- [apps/web-antd/src/views/iot/utils/constants.ts:64-105](file://apps/web-antd/src/views/iot/utils/constants.ts#L64-L105)