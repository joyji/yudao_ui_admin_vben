# OTA 升级 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/iot/ota/firmware/index.ts](file://apps/web-antd/src/api/iot/ota/firmware/index.ts)
- [apps/web-antd/src/api/iot/ota/task/index.ts](file://apps/web-antd/src/api/iot/ota/task/index.ts)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts](file://apps/web-antd/src/api/iot/ota/task/record/index.ts)
- [apps/web-antd/src/views/iot/ota/index.vue](file://apps/web-antd/src/views/iot/ota/index.vue)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue)
- [apps/web-antd/src/views/iot/ota/data.ts](file://apps/web-antd/src/views/iot/ota/data.ts)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue)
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
本文件为物联网设备 OTA（Over-The-Air）远程升级能力的完整接口文档与使用指南。内容覆盖固件版本管理、升级任务创建与调度、升级进度与结果统计、任务记录与回退等关键流程，并以实际前端 API 文件为依据，提供清晰的接口定义、调用序列与时序说明，帮助开发者快速集成与运维。

## 项目结构
OTA 能力由前端 API 层与视图层组成，核心位于 iot/ota 目录下，分别提供固件管理、任务管理与任务记录统计三类接口与对应的页面组件。

```mermaid
graph TB
subgraph "前端视图"
A["固件列表页<br/>apps/web-antd/src/views/iot/ota/index.vue"]
B["固件表单页<br/>apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue"]
C["固件详情页<br/>apps/web-antd/src/views/iot/ota/modules/detail/index.vue"]
end
subgraph "API 定义"
D["固件接口<br/>apps/web-antd/src/api/iot/ota/firmware/index.ts"]
E["任务接口<br/>apps/web-antd/src/api/iot/ota/task/index.ts"]
F["任务记录接口<br/>apps/web-antd/src/api/iot/ota/task/record/index.ts"]
end
A --> D
A --> E
A --> F
B --> D
C --> D
C --> E
C --> F
```

图表来源
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

章节来源
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

## 核心组件
- 固件管理接口：提供固件的分页查询、详情、新增、更新、删除、批量删除、状态变更、按产品查询等能力。
- 任务管理接口：提供任务的分页查询、详情、新增、更新、删除、批量删除、启动、暂停、恢复、取消等能力。
- 任务记录接口：提供记录的分页查询、详情、按任务/设备/固件查询、重试、取消、状态统计等能力。
- 视图组件：提供固件列表、固件表单、固件详情与统计卡片、任务列表等页面交互。

章节来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)

## 架构总览
OTA 升级系统采用“固件—任务—记录”的三层结构：
- 固件层：维护可被升级的固件版本及其元数据。
- 任务层：面向产品或设备集合发起升级任务，控制任务生命周期。
- 记录层：追踪每个设备的升级进度、状态与错误信息，提供统计与重试能力。

```mermaid
graph LR
FW["固件接口<br/>/iot/ota/firmware/*"] --> TK["任务接口<br/>/iot/ota/task/*"]
TK --> RC["记录接口<br/>/iot/ota/task/record/*"]
subgraph "视图层"
V1["固件列表页"]
V2["固件表单页"]
V3["固件详情页"]
end
V1 --> FW
V1 --> TK
V1 --> RC
V2 --> FW
V3 --> FW
V3 --> TK
V3 --> RC
```

图表来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)

## 详细组件分析

### 固件管理接口
- 接口范围：分页查询、详情、新增、更新、删除、批量删除、状态变更、按产品查询。
- 典型用途：维护固件版本清单，选择目标固件用于创建升级任务；启用/禁用固件影响新任务是否可选。
- 数据模型要点：包含名称、版本号、所属产品、文件地址、MD5、大小、状态、时间戳等字段。

```mermaid
classDiagram
class 固件接口 {
+分页查询()
+详情()
+新增()
+更新()
+删除()
+批量删除()
+状态变更()
+按产品查询()
}
```

图表来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)

章节来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/data.ts:1-174](file://apps/web-antd/src/views/iot/ota/data.ts#L1-L174)

### 升级任务接口
- 接口范围：分页查询、详情、新增、更新、删除、批量删除、启动、暂停、恢复、取消。
- 典型用途：基于选定固件与设备范围创建任务；在执行中进行启停控管；必要时取消任务。
- 数据模型要点：包含任务名、描述、固件标识、产品标识、设备范围/列表、任务状态、计数字段、时间戳等。

```mermaid
classDiagram
class 任务接口 {
+分页查询()
+详情()
+新增()
+更新()
+删除()
+批量删除()
+启动()
+暂停()
+恢复()
+取消()
}
```

图表来源
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)

章节来源
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)

### 任务记录接口
- 接口范围：分页查询、详情、按任务/设备/固件查询、重试、取消、状态统计。
- 典型用途：跟踪每个设备的升级进度与结果；对失败记录进行重试；汇总统计各状态数量。
- 数据模型要点：包含任务/设备/固件关联、状态、进度、错误信息、起止时间、创建时间等。

```mermaid
classDiagram
class 记录接口 {
+分页查询()
+详情()
+按任务查询()
+按设备查询()
+按固件查询()
+重试()
+取消()
+状态统计()
}
```

图表来源
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

章节来源
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)

### API 调用序列与时序

#### 创建固件并发布
```mermaid
sequenceDiagram
participant U as "用户"
participant V as "固件表单页"
participant A as "固件接口"
U->>V : 打开新增/编辑表单
V->>A : 调用 新增/更新 固件
A-->>V : 返回结果
V-->>U : 显示成功/失败提示
```

图表来源
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)

#### 创建任务并调度
```mermaid
sequenceDiagram
participant U as "用户"
participant L as "固件列表页"
participant T as "任务接口"
participant R as "记录接口"
U->>L : 选择固件与设备范围
L->>T : 调用 新增/更新 任务
T-->>L : 返回任务信息
U->>L : 启动任务
L->>T : 调用 启动 任务
T-->>L : 返回执行状态
L->>R : 查询任务记录列表
R-->>L : 返回进度与状态
```

图表来源
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

#### 查看升级统计与重试
```mermaid
sequenceDiagram
participant U as "用户"
participant D as "固件详情页"
participant F as "固件接口"
participant S as "记录接口"
U->>D : 打开固件详情
D->>F : 查询固件详情
F-->>D : 返回固件信息
D->>S : 查询状态统计
S-->>D : 返回各状态计数
U->>D : 对失败记录执行重试
D->>S : 调用 重试 记录
S-->>D : 返回重试结果
```

图表来源
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

## 依赖关系分析
- 视图层依赖 API 层：列表页通过分页查询与表单页通过新增/更新接口实现 CRUD；详情页通过固件详情与记录统计接口展示数据。
- 任务与记录联动：任务接口负责任务生命周期控制，记录接口负责细粒度进度与状态追踪。
- 统一请求客户端：所有接口均通过统一的请求客户端发起 HTTP 请求，便于集中配置与拦截处理。

```mermaid
graph TB
V["视图层组件"] --> A1["固件接口"]
V --> A2["任务接口"]
V --> A3["记录接口"]
A1 --> Q["统一请求客户端"]
A2 --> Q
A3 --> Q
```

图表来源
- [apps/web-antd/src/views/iot/ota/index.vue:1-130](file://apps/web-antd/src/views/iot/ota/index.vue#L1-L130)
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

章节来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

## 性能考量
- 分页查询：优先使用分页接口获取大量数据，避免一次性加载造成卡顿。
- 并发控制：批量删除/状态变更等操作建议节流或合并请求，降低后端压力。
- 缓存策略：详情与统计接口可结合业务场景设置合理的缓存与刷新策略。
- 上传优化：固件上传建议采用断点续传与校验机制，提升大文件传输稳定性。

## 故障排查指南
- 固件上传失败
  - 检查文件类型与大小限制；确认上传组件配置正确。
  - 查看返回的错误信息，定位网络或权限问题。
- 任务无法启动/暂停/恢复
  - 确认任务当前状态是否允许该操作；检查任务是否存在或已被取消。
- 升级记录无更新
  - 确认任务是否已启动且设备处于可推送状态；检查记录查询参数是否正确。
- 统计不准确
  - 核对统计接口入参（固件/任务标识）是否匹配；确认状态枚举值是否一致。

章节来源
- [apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue:1-93](file://apps/web-antd/src/views/iot/ota/modules/ota-firmware-form.vue#L1-L93)
- [apps/web-antd/src/views/iot/ota/modules/detail/index.vue:1-197](file://apps/web-antd/src/views/iot/ota/modules/detail/index.vue#L1-L197)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)

## 结论
本文档基于前端 API 与视图实现，梳理了 OTA 固件、任务与记录的完整接口体系与典型使用流程。通过统一的接口与清晰的调用时序，可高效完成固件版本管理、任务创建与调度、进度监控与统计分析等核心功能，并为后续扩展（如回滚、灰度策略、多固件对比）提供基础。

## 附录

### 接口一览与使用指引

- 固件管理
  - 分页查询：用于固件列表展示与筛选
  - 新增/更新：用于创建或修改固件元数据
  - 删除/批量删除：清理不再使用的固件
  - 状态变更：启用/禁用固件
  - 按产品查询：筛选某产品的可用固件
  - 详情：查看固件完整信息

- 任务管理
  - 分页查询：任务列表展示与筛选
  - 新增/更新：创建或调整任务配置
  - 删除/批量删除：清理历史任务
  - 启动/暂停/恢复：控制任务执行节奏
  - 取消：终止任务执行

- 任务记录
  - 分页查询：记录列表展示
  - 详情：查看单条记录详情
  - 按任务/设备/固件查询：定向检索
  - 重试：针对失败记录重新尝试
  - 取消：取消单条记录的任务
  - 状态统计：聚合统计各状态数量

章节来源
- [apps/web-antd/src/api/iot/ota/firmware/index.ts:1-91](file://apps/web-antd/src/api/iot/ota/firmware/index.ts#L1-L91)
- [apps/web-antd/src/api/iot/ota/task/index.ts:1-99](file://apps/web-antd/src/api/iot/ota/task/index.ts#L1-L99)
- [apps/web-antd/src/api/iot/ota/task/record/index.ts:1-103](file://apps/web-antd/src/api/iot/ota/task/record/index.ts#L1-L103)
- [apps/web-antd/src/views/iot/ota/data.ts:1-174](file://apps/web-antd/src/views/iot/ota/data.ts#L1-L174)