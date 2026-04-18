# 规则引擎 API

<cite>
**本文档引用的文件**
- [apps/web-antd/src/api/iot/rule/scene/index.ts](file://apps/web-antd/src/api/iot/rule/scene/index.ts)
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts)
- [apps/web-antd/src/api/iot/alert/config/index.ts](file://apps/web-antd/src/api/iot/alert/config/index.ts)
- [apps/web-antd/src/views/iot/utils/constants.ts](file://apps/web-antd/src/views/iot/utils/constants.ts)
- [apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue](file://apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue)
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
本文件系统化梳理并规范规则引擎 API，覆盖规则配置、规则执行、场景联动、数据处理与告警联动等能力。重点包括：
- 规则表达式与触发条件定义
- 触发器类型与动作类型
- 规则 CRUD、状态更新与分页查询
- 场景联动与数据流转规则的接口规范
- 物联网设备数据处理、自动化控制与场景联动的统一 API 规范

## 项目结构
规则引擎 API 主要位于前端应用的 IoT 模块下，采用按功能域划分的组织方式：
- 场景联动规则：iot/rule/scene
- 数据流转规则：iot/rule/data/rule
- 告警配置：iot/alert/config
- 常量与枚举：views/iot/utils/constants.ts
- 场景联动规则表单与校验：views/iot/rule/scene/form/rule-scene-form.vue

```mermaid
graph TB
subgraph "IoT 规则引擎 API"
SceneIndex["场景联动规则接口<br/>iot/rule/scene/index.ts"]
DataRuleIndex["数据流转规则接口<br/>iot/rule/data/rule/index.ts"]
AlertConfigIndex["告警配置接口<br/>iot/alert/config/index.ts"]
Constants["常量与枚举<br/>views/iot/utils/constants.ts"]
FormVue["场景联动表单与校验<br/>views/iot/rule/scene/form/rule-scene-form.vue"]
end
SceneIndex --> Constants
DataRuleIndex --> Constants
AlertConfigIndex --> Constants
FormVue --> SceneIndex
FormVue --> Constants
```

图表来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:1-160](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L1-L160)
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:1-84](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L1-L84)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L94)
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)
- [apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue:189-239](file://apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue#L189-L239)

章节来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:1-160](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L1-L160)
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:1-84](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L1-L84)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L94)
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)
- [apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue:189-239](file://apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue#L189-L239)

## 核心组件
- 场景联动规则（RuleSceneApi）
  - 规则对象、触发器、触发条件组、触发条件、动作
  - 分页查询、详情查询、新增、修改、删除、批量删除、状态更新、简单列表
- 数据流转规则（DataRuleApi）
  - 规则对象、数据源配置
  - 分页查询、详情查询、新增、修改、删除、批量删除、状态更新
- 告警配置（AlertConfigApi）
  - 告警配置对象、分页查询、详情查询、新增、修改、删除、批量删除、启停、简单列表
- 常量与枚举
  - 触发器类型、动作类型、条件类型、时间操作符、设备状态等

章节来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:5-54](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L5-L54)
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:5-27](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L5-L27)
- [apps/web-antd/src/api/iot/alert/config/index.ts:5-20](file://apps/web-antd/src/api/iot/alert/config/index.ts#L5-L20)
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)

## 架构总览
规则引擎由“规则定义层”“触发器层”“动作层”“告警联动层”组成，前端通过统一的请求客户端封装 HTTP 接口，后端提供 RESTful 路由。

```mermaid
graph TB
FE["前端应用"]
Req["请求客户端封装<br/>requestClient"]
SceneAPI["场景联动规则 API"]
DataAPI["数据流转规则 API"]
AlertAPI["告警配置 API"]
FE --> Req
Req --> SceneAPI
Req --> DataAPI
Req --> AlertAPI
```

图表来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:3-160](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L3-L160)
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:3-84](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L3-L84)
- [apps/web-antd/src/api/iot/alert/config/index.ts:3-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L3-L94)

## 详细组件分析

### 场景联动规则 API
- 数据模型
  - 规则：包含名称、描述、状态、触发器数组、动作数组、创建时间
  - 触发器：类型、产品/设备标识、标识符、运算符、阈值、Cron 表达式、条件组
  - 条件组：条件数组、组内逻辑运算符
  - 条件：产品/设备标识、标识符、运算符、阈值、类型、参数
  - 动作：类型、产品/设备标识、标识符、目标值、告警配置 ID、扩展参数
- 接口清单
  - 分页查询：GET /iot/scene-rule/page
  - 详情查询：GET /iot/scene-rule/get?id={id}
  - 新增：POST /iot/scene-rule/create
  - 修改：PUT /iot/scene-rule/update
  - 删除：DELETE /iot/scene-rule/delete?id={id}
  - 批量删除：DELETE /iot/scene-rule/delete-list?ids=a,b,c
  - 状态更新：PUT /iot/scene-rule/update-status
  - 简单列表：GET /iot/scene-rule/simple-list

```mermaid
classDiagram
class 场景联动规则 {
+id
+name
+description
+status
+triggers[]
+actions[]
+createTime
}
class 触发器 {
+type
+productId
+deviceId
+identifier
+operator
+value
+cronExpression
+conditionGroups[]
}
class 条件组 {
+conditions[]
+operator
}
class 条件 {
+productId
+deviceId
+identifier
+operator
+value
+type
+param
}
class 动作 {
+type
+productId
+deviceId
+identifier
+value
+alertConfigId
+params
}
场景联动规则 "1" --> "*" 触发器
触发器 "1" --> "*" 条件组
条件组 "1" --> "*" 条件
场景联动规则 "1" --> "*" 动作
```

图表来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:5-106](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L5-L106)

章节来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:108-160](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L108-L160)
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)

### 数据流转规则 API
- 数据模型
  - 规则：名称、描述、状态、产品/Key、数据源配置数组、下游 ID 数组
  - 数据源配置：产品/Key、设备、类型、主题
- 接口清单
  - 分页查询：GET /iot/data-rule/page
  - 详情查询：GET /iot/data-rule/get?id={id}
  - 新增：POST /iot/data-rule/create
  - 修改：PUT /iot/data-rule/update
  - 删除：DELETE /iot/data-rule/delete?id={id}
  - 批量删除：DELETE /iot/data-rule/delete-list?ids=a,b,c
  - 状态更新：PUT /iot/data-rule/update-status

```mermaid
classDiagram
class 数据流转规则 {
+id
+name
+description
+status
+productId
+productKey
+sourceConfigs[]
+sinkIds[]
+createTime
}
class 数据源配置 {
+productId
+productKey
+deviceId
+type
+topic
}
数据流转规则 "1" --> "*" 数据源配置
```

图表来源
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:5-40](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L5-L40)

章节来源
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:42-84](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L42-L84)

### 告警配置 API
- 数据模型
  - 告警配置：名称、描述、级别、状态、关联场景规则 ID 数组、接收用户 ID 数组、接收类型数组
- 接口清单
  - 分页查询：GET /iot/alert-config/page
  - 详情查询：GET /iot/alert-config/get?id={id}
  - 新增：POST /iot/alert-config/create
  - 修改：PUT /iot/alert-config/update
  - 删除：DELETE /iot/alert-config/delete?id={id}
  - 批量删除：DELETE /iot/alert-config/delete-list?ids=a,b,c
  - 启停：PUT /iot/alert-config/toggle
  - 简单列表：GET /iot/alert-config/simple-list

```mermaid
classDiagram
class 告警配置 {
+id
+name
+description
+level
+status
+sceneRuleIds[]
+receiveUserIds[]
+receiveTypes[]
+createTime
+updateTime
}
```

图表来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:5-35](file://apps/web-antd/src/api/iot/alert/config/index.ts#L5-L35)

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:37-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L94)

### 规则表达式与触发条件
- 触发器类型
  - 设备状态变更、设备属性上报、设备事件上报、设备服务调用、定时触发
- 条件类型
  - 设备状态、设备属性、当前时间
- 时间操作符
  - 在时间之前、在时间之后、在时间之间、在指定时间、在今日之前、在今日之后、在今日之间
- 参数操作符
  - 等于、不等于、大于、大于等于、小于、小于等于、在...之中、不在...之中、在...之间、不在...之间、字符串匹配、非空

```mermaid
flowchart TD
Start(["进入规则评估"]) --> CheckTrigger["检查触发器类型"]
CheckTrigger --> IsTimer{"是否定时触发?"}
IsTimer --> |是| EvalTime["评估时间条件"]
IsTimer --> |否| EvalDevice["评估设备条件"]
EvalTime --> TimeOp["应用时间操作符"]
EvalDevice --> CondType{"条件类型"}
CondType --> |设备状态| DevStatus["评估设备状态"]
CondType --> |设备属性| DevProp["评估设备属性阈值"]
CondType --> |当前时间| CurTime["评估当前时间范围"]
DevStatus --> GroupLogic["组内逻辑运算符"]
DevProp --> GroupLogic
CurTime --> GroupLogic
GroupLogic --> Fire{"满足条件?"}
Fire --> |是| ExecActions["执行动作"]
Fire --> |否| End(["结束"])
ExecActions --> End
```

图表来源
- [apps/web-antd/src/views/iot/utils/constants.ts:232-409](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L409)

章节来源
- [apps/web-antd/src/views/iot/utils/constants.ts:232-409](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L409)

### 规则执行与动作
- 动作类型
  - 设备属性设置、设备服务调用、触发告警、恢复告警
- 动作参数
  - 产品/设备标识、标识符、目标值、告警配置 ID、扩展参数

```mermaid
sequenceDiagram
participant UI as "界面"
participant SceneAPI as "场景联动规则 API"
participant AlertAPI as "告警配置 API"
UI->>SceneAPI : "提交规则(含触发器+动作)"
SceneAPI-->>UI : "返回规则ID"
UI->>SceneAPI : "启用规则"
Note over UI,SceneAPI : "规则运行时评估触发器"
SceneAPI-->>UI : "满足条件时触发动作"
UI->>AlertAPI : "根据动作类型触发/恢复告警"
AlertAPI-->>UI : "返回告警结果"
```

图表来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:123-152](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L123-L152)
- [apps/web-antd/src/api/iot/alert/config/index.ts:59-87](file://apps/web-antd/src/api/iot/alert/config/index.ts#L59-L87)

章节来源
- [apps/web-antd/src/views/iot/utils/constants.ts:278-312](file://apps/web-antd/src/views/iot/utils/constants.ts#L278-L312)
- [apps/web-antd/src/api/iot/alert/config/index.ts:59-87](file://apps/web-antd/src/api/iot/alert/config/index.ts#L59-L87)

### 规则监控与状态管理
- 支持对场景联动规则与数据流转规则的状态进行启停控制
- 支持简单列表查询，便于前端展示与选择

章节来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:146-159](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L146-L159)
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:77-83](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L77-L83)
- [apps/web-antd/src/api/iot/alert/config/index.ts:81-87](file://apps/web-antd/src/api/iot/alert/config/index.ts#L81-L87)

## 依赖关系分析
- 场景联动规则依赖常量与枚举中的触发器类型、动作类型、条件类型、时间操作符等
- 表单校验依赖场景联动规则接口提供的简单列表与状态枚举
- 告警配置与场景联动规则存在关联关系（场景规则 ID 数组）

```mermaid
graph LR
Constants["常量与枚举"] --> SceneAPI["场景联动规则 API"]
SceneAPI --> Form["场景联动表单"]
AlertAPI["告警配置 API"] --> SceneAPI
```

图表来源
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)
- [apps/web-antd/src/api/iot/rule/scene/index.ts:1-160](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L1-L160)
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L94)
- [apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue:189-239](file://apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue#L189-L239)

章节来源
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)
- [apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue:189-239](file://apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue#L189-L239)

## 性能考虑
- 分页查询优先使用分页参数，避免一次性拉取大量数据
- 批量删除与批量启停接口减少网络往返次数
- 简单列表用于下拉选择，避免冗余字段传输
- 触发器与条件组支持逻辑组合，建议合理拆分以降低评估复杂度

## 故障排查指南
- 触发器类型与动作类型不匹配
  - 确认触发器类型为设备类或定时触发；动作类型为设备属性设置或服务调用
- 条件参数不合法
  - 检查参数操作符与阈值类型匹配；字符串匹配需符合 LIKE 规则
- 告警联动异常
  - 确认告警配置已启用且关联了正确的场景规则 ID
- 表单校验失败
  - 按照表单校验规则修正名称、状态、描述、触发器与动作内容

章节来源
- [apps/web-antd/src/views/iot/utils/constants.ts:232-351](file://apps/web-antd/src/views/iot/utils/constants.ts#L232-L351)
- [apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue:189-239](file://apps/web-antd/src/views/iot/rule/scene/form/rule-scene-form.vue#L189-L239)

## 结论
本规则引擎 API 以清晰的数据模型与稳定的接口规范支撑物联网场景联动与数据流转需求。通过明确的触发器、条件与动作定义，结合告警联动与状态管理，实现从规则配置到执行监控的全链路能力。建议在实际接入时严格遵循接口规范与数据模型，并利用分页与简单列表提升前端交互性能。

## 附录

### 接口一览表（场景联动规则）
- GET /iot/scene-rule/page
- GET /iot/scene-rule/get?id={id}
- POST /iot/scene-rule/create
- PUT /iot/scene-rule/update
- DELETE /iot/scene-rule/delete?id={id}
- DELETE /iot/scene-rule/delete-list
- PUT /iot/scene-rule/update-status
- GET /iot/scene-rule/simple-list

章节来源
- [apps/web-antd/src/api/iot/rule/scene/index.ts:108-160](file://apps/web-antd/src/api/iot/rule/scene/index.ts#L108-L160)

### 接口一览表（数据流转规则）
- GET /iot/data-rule/page
- GET /iot/data-rule/get?id={id}
- POST /iot/data-rule/create
- PUT /iot/data-rule/update
- DELETE /iot/data-rule/delete?id={id}
- DELETE /iot/data-rule/delete-list
- PUT /iot/data-rule/update-status

章节来源
- [apps/web-antd/src/api/iot/rule/data/rule/index.ts:42-84](file://apps/web-antd/src/api/iot/rule/data/rule/index.ts#L42-L84)

### 接口一览表（告警配置）
- GET /iot/alert-config/page
- GET /iot/alert-config/get?id={id}
- GET /iot/alert-config/list
- POST /iot/alert-config/create
- PUT /iot/alert-config/update
- DELETE /iot/alert-config/delete?id={id}
- DELETE /iot/alert-config/delete-list
- PUT /iot/alert-config/toggle
- GET /iot/alert-config/simple-list

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:37-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L37-L94)