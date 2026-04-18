# TDesign 适配器核心

<cite>
**本文引用的文件**
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)
- [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文件聚焦于 TDesign 适配器的核心功能，系统性阐述如何将 TDesign 框架的插件体系（DialogPlugin、MessagePlugin、NotifyPlugin）适配到项目中，并通过统一的适配层对外提供一致的调用接口。该适配层的作用在于：
- 统一命名与导出：将原生插件命名为更贴合业务习惯的别名（如 dialog、message、notification），降低上层组件对具体 UI 框架的耦合度。
- 隔离框架差异：当未来需要切换 UI 框架或升级版本时，仅需调整适配层，而无需改动业务组件。
- 明确职责边界：适配层只负责“桥接”，不承载业务逻辑，确保可维护性与可测试性。

## 项目结构
TDesign 适配器位于应用级适配器目录下，采用最小化封装策略，直接从 TDesign 官方包导出所需插件并重命名，便于全局按需引入与统一管理。

```mermaid
graph TB
subgraph "应用层"
APP["应用入口<br/>apps/web-tdesign/src/main.ts"]
ADAPTER["适配器模块<br/>apps/web-tdesign/src/adapter/tdesign.ts"]
end
subgraph "UI 框架层"
TDESIGN["tdesign-vue-next<br/>第三方库"]
end
APP --> ADAPTER
ADAPTER --> TDESIGN
```

**图表来源**
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

**章节来源**
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)

## 核心组件
- DialogPlugin 适配为 dialog
  - 作用：提供对话框能力，支持确认、提示、输入等交互场景。
  - 使用场景：表单提交确认、危险操作二次确认、引导式信息展示。
- MessagePlugin 适配为 message
  - 作用：提供消息提示能力，支持成功、警告、错误、普通信息等类型。
  - 使用场景：接口调用结果反馈、操作状态提示、用户引导信息。
- NotifyPlugin 适配为 notification
  - 作用：提供通知栏能力，支持多条通知叠加、定时关闭、重要事件提醒。
  - 使用场景：系统事件通知、任务完成提醒、后台异步任务状态推送。

上述三个插件均通过适配器模块统一导出，供业务组件按需导入使用。

**章节来源**
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 架构总览
适配器以“轻量桥接”的方式连接应用与 TDesign 插件系统，形成清晰的分层：

```mermaid
graph TB
subgraph "业务组件层"
C1["业务组件A"]
C2["业务组件B"]
end
subgraph "适配器层"
A["apps/web-tdesign/src/adapter/tdesign.ts"]
end
subgraph "UI 插件层"
D["DialogPlugin"]
M["MessagePlugin"]
N["NotifyPlugin"]
end
C1 --> A
C2 --> A
A --> D
A --> M
A --> N
```

**图表来源**
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 详细组件分析

### 适配器模块设计
- 导出策略：直接从官方包导入并重命名导出，保持 API 语义化与一致性。
- 职责边界：仅承担“命名映射”与“统一出口”的职责，不包含业务逻辑。
- 可扩展性：新增插件时，只需在适配器中追加导出项，即可无缝接入业务。

```mermaid
flowchart TD
Start(["开始"]) --> Import["从 tdesign-vue-next 导入插件"]
Import --> Rename["重命名为业务友好名称"]
Rename --> Export["统一导出"]
Export --> End(["结束"])
```

**图表来源**
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

**章节来源**
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

### 典型使用流程（序列图）
以下序列图展示了业务组件调用适配器后，最终触发 TDesign 原生插件的工作流。该流程体现了“适配层解耦”的价值：业务组件只依赖适配器，不直接依赖具体 UI 框架。

```mermaid
sequenceDiagram
participant Comp as "业务组件"
participant Adapter as "适配器(dialog/message/notification)"
participant TDialog as "DialogPlugin"
participant TMessage as "MessagePlugin"
participant TNotify as "NotifyPlugin"
Comp->>Adapter : 调用 dialog/message/notification
Adapter->>TDialog : 打开/关闭 对话框
Adapter->>TMessage : 展示消息提示
Adapter->>TNotify : 发送通知
TDialog-->>Comp : 返回交互结果
TMessage-->>Comp : 返回展示状态
TNotify-->>Comp : 返回通知状态
```

**图表来源**
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 依赖分析
- 适配器依赖
  - 外部依赖：tdesign-vue-next（由应用层统一声明）
  - 内部依赖：无（纯导出桥接）
- 应用层依赖
  - 应用通过 package.json 引入 tdesign-vue-next，适配器模块直接消费该依赖
  - 应用入口负责初始化与挂载，适配器作为工具模块被业务组件按需引入

```mermaid
graph LR
P["apps/web-tdesign/package.json"] --> D["tdesign-vue-next"]
A["apps/web-tdesign/src/adapter/tdesign.ts"] --> D
M["apps/web-tdesign/src/main.ts"] --> A
```

**图表来源**
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)

**章节来源**
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)

## 性能考虑
- 导出粒度：适配器仅做“命名映射”，无额外计算开销，性能影响可忽略。
- 按需引入：业务组件按需导入适配器导出项，避免不必要的打包体积。
- 版本升级：当 UI 框架升级时，仅需在适配器层调整导入与参数映射，不影响业务组件。

## 故障排除指南
- 问题：无法找到适配器导出的 dialog/message/notification
  - 排查：确认已正确安装并引入 tdesign-vue-next；检查适配器文件是否被正确编译。
  - 参考：应用依赖声明与适配器导出路径。
- 问题：调用后无任何 UI 响应
  - 排查：确认应用已正确初始化并挂载；检查插件参数是否符合原生插件要求。
  - 参考：应用入口初始化流程与适配器导出项。

**章节来源**
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)

## 结论
TDesign 适配器通过极简的“命名映射 + 统一导出”策略，实现了 UI 插件的解耦与复用。它既保留了原生插件的能力与特性，又为业务提供了稳定、易用且可演进的抽象层。在后续迭代中，若需更换 UI 框架或升级版本，适配器将成为最稳妥的迁移支点。