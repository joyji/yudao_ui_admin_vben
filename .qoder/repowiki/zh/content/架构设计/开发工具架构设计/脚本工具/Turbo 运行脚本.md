# Turbo 运行脚本

<cite>
**本文引用的文件**
- [scripts/turbo-run/src/run.ts](file://scripts/turbo-run/src/run.ts)
- [scripts/turbo-run/src/index.ts](file://scripts/turbo-run/src/index.ts)
- [scripts/turbo-run/package.json](file://scripts/turbo-run/package.json)
- [scripts/turbo-run/bin/turbo-run.mjs](file://scripts/turbo-run/bin/turbo-run.mjs)
- [scripts/turbo-run/README.md](file://scripts/turbo-run/README.md)
- [turbo.json](file://turbo.json)
- [package.json](file://package.json)
- [internal/node-utils/src/monorepo.ts](file://internal/node-utils/src/monorepo.ts)
- [internal/node-utils/src/index.ts](file://internal/node-utils/src/index.ts)
- [internal/node-utils/package.json](file://internal/node-utils/package.json)
- [apps/web-antd/package.json](file://apps/web-antd/package.json)
- [apps/web-ele/package.json](file://apps/web-ele/package.json)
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
本文件面向 yudao-ui-admin-vben 仓库中的 Turbo 运行脚本工具（turbo-run），系统化阐述其命令行参数解析、任务调度与交互式选择机制、错误处理策略，以及与 Turbo Monorepo 架构的集成方式与性能优化建议。文档同时给出完整的使用示例、最佳实践与排障指引，帮助开发者高效地在多包环境中运行命令。

## 项目结构
turbo-run 位于 scripts/turbo-run 目录，采用“CLI 入口 -> 业务逻辑 -> 工具库”的分层组织：
- CLI 入口：bin/turbo-run.mjs 负责可执行入口；src/index.ts 解析命令行参数并调用 run.ts。
- 业务逻辑：src/run.ts 实现交互式包选择与命令执行。
- 工具库：internal/node-utils 提供 monorepo 包扫描、日志与进程执行等能力。
- 配置：scripts/turbo-run/package.json 定义二进制映射与依赖；turbo.json 定义缓存与任务依赖。

```mermaid
graph TB
subgraph "turbo-run 工具"
BIN["bin/turbo-run.mjs"]
IDX["src/index.ts"]
RUN["src/run.ts"]
end
subgraph "内部工具库"
NU_IDX["internal/node-utils/src/index.ts"]
NU_MONO["internal/node-utils/src/monorepo.ts"]
end
PKG["scripts/turbo-run/package.json"]
TURBO["turbo.json"]
BIN --> IDX
IDX --> RUN
RUN --> NU_IDX
NU_IDX --> NU_MONO
PKG --> BIN
TURBO -. 影响任务缓存 .- IDX
```

图表来源
- [scripts/turbo-run/bin/turbo-run.mjs:1-4](file://scripts/turbo-run/bin/turbo-run.mjs#L1-L4)
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)
- [scripts/turbo-run/package.json:1-30](file://scripts/turbo-run/package.json#L1-L30)
- [turbo.json:1-45](file://turbo.json#L1-L45)

章节来源
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [scripts/turbo-run/package.json:1-30](file://scripts/turbo-run/package.json#L1-L30)
- [turbo.json:1-45](file://turbo.json#L1-L45)

## 核心组件
- 命令行解析与入口
  - 使用 CAC 定义命令与帮助信息，将 [script] 作为可选参数传入 run。
  - 异常统一捕获并通过 consola 输出错误并退出。
- 交互式包选择与执行
  - 通过 @vben/node-utils 获取 monorepo 所有包，筛选包含目标 script 的包。
  - 若存在多个候选包，使用 @clack/prompts 提供交互式选择；若仅一个则直接使用。
  - 使用 execaCommand 以继承 stdio 的方式在选定包上执行 pnpm --filter=... run <script>。
- 工具库能力
  - monorepo.ts 提供 getPackages/getPackagesSync，基于 @manypkg/get-packages 与 pnpm-lock.yaml 标识根目录，扫描所有包。
  - index.ts 导出 consola、execa 等常用能力，供上层直接使用。

章节来源
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

## 架构总览
turbo-run 的执行链路从 CLI 入口开始，经由命令解析进入 run 流程，期间通过工具库完成包发现与过滤，最终以 pnpm filter 的方式在目标包内执行脚本。Turbo 的任务配置影响缓存与依赖顺序，但 turbo-run 本身不直接调用 turbo，而是通过 pnpm filter 间接复用各包自身的脚本。

```mermaid
sequenceDiagram
participant U as "用户"
participant BIN as "bin/turbo-run.mjs"
participant IDX as "src/index.ts"
participant RUN as "src/run.ts"
participant NU as "internal/node-utils"
participant PNPM as "pnpm"
U->>BIN : 执行 turbo-run [script]
BIN->>IDX : 加载 dist/index.mjs
IDX->>RUN : run({ command })
RUN->>NU : getPackages()
NU-->>RUN : 返回包列表
RUN->>RUN : 过滤含目标 script 的包
alt 多个候选
RUN->>U : 交互式选择包
U-->>RUN : 选择结果
else 单个或无
RUN->>RUN : 直接确定包名
end
RUN->>PNPM : pnpm --filter=<pkg> run <script>
PNPM-->>U : 继承 stdio 输出
```

图表来源
- [scripts/turbo-run/bin/turbo-run.mjs:1-4](file://scripts/turbo-run/bin/turbo-run.mjs#L1-L4)
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)

## 详细组件分析

### 命令行参数解析与入口
- CLI 名称与帮助
  - 使用 CAC 定义命令名称与 usage，提供帮助输出与 parse。
- 参数传递
  - 将 [script] 作为命令参数传入 run(options)。
- 错误处理
  - try/catch 包裹整个 CLI 初始化过程，异常通过 consola.error 输出并以非零码退出。

章节来源
- [scripts/turbo-run/src/index.ts:7-23](file://scripts/turbo-run/src/index.ts#L7-L23)

### 任务执行与交互式选择（run.ts）
- 输入校验
  - 若未提供 command，打印提示并退出。
- 包发现与过滤
  - 调用 getPackages 获取所有包，仅保留 package.json 中存在目标 script 的包。
- 交互式选择
  - 当候选包数量大于 1 时，使用 select 提示用户选择；若取消则输出取消信息并退出。
  - 当候选包数量等于 1 或无候选时，直接取包名或报错。
- 执行命令
  - 使用 execaCommand 以继承 stdio 的方式在选定包上执行 pnpm --filter=<pkg> run <script>。

```mermaid
flowchart TD
START(["函数入口"]) --> CHECK_CMD["检查是否提供 command"]
CHECK_CMD --> |否| ERR_EXIT["输出错误并退出"]
CHECK_CMD --> |是| GET_PKGS["获取包列表"]
GET_PKGS --> FILTER["过滤包含目标 script 的包"]
FILTER --> COUNT{"候选包数量"}
COUNT --> |0| NO_PKG["输出未找到包并退出"]
COUNT --> |1| SELECT_ONE["使用唯一包"]
COUNT --> |>1| PROMPT["交互式选择包"]
PROMPT --> CANCEL{"是否取消?"}
CANCEL --> |是| EXIT_CANCEL["输出取消并退出"]
CANCEL --> |否| EXEC["执行 pnpm --filter=<pkg> run <script>"]
SELECT_ONE --> EXEC
NO_PKG --> END(["结束"])
ERR_EXIT --> END
EXEC --> END
```

图表来源
- [scripts/turbo-run/src/run.ts:9-52](file://scripts/turbo-run/src/run.ts#L9-L52)

章节来源
- [scripts/turbo-run/src/run.ts:9-52](file://scripts/turbo-run/src/run.ts#L9-L52)

### 工具库：包发现与 monorepo 根定位
- monorepo.ts
  - 通过向上遍历查找 pnpm-lock.yaml 确定 monorepo 根目录。
  - 基于 @manypkg/get-packages 获取包列表，支持同步与异步两种接口。
- index.ts
  - 统一导出 consola、execa、fs、pkg-types、rimraf 等能力，供上层直接使用。

章节来源
- [internal/node-utils/src/monorepo.ts:14-46](file://internal/node-utils/src/monorepo.ts#L14-L46)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

### 二进制可执行文件的构建与分发
- 入口映射
  - package.json 的 bin 字段将 turbo-run 映射到 bin/turbo-run.mjs。
- 入口实现
  - bin/turbo-run.mjs 以 Node ESM 方式加载 dist/index.mjs。
- 发布产物
  - package.json 的 files 字段声明 dist 目录为发布内容；main/module 指向 dist/index.mjs。
- 依赖与版本
  - 依赖 @vben/node-utils（workspace:*）与 @clack/prompts、cac；内部工具库依赖 @manypkg/get-packages、execa 等。

章节来源
- [scripts/turbo-run/package.json:10-28](file://scripts/turbo-run/package.json#L10-L28)
- [scripts/turbo-run/bin/turbo-run.mjs:1-4](file://scripts/turbo-run/bin/turbo-run.mjs#L1-L4)
- [internal/node-utils/package.json:30-41](file://internal/node-utils/package.json#L30-L41)

## 依赖关系分析
- 组件耦合
  - src/index.ts 仅负责 CLI 解析与错误兜底，耦合度低。
  - src/run.ts 依赖 @vben/node-utils 的包发现能力与 @clack/prompts 的交互能力。
- 外部依赖
  - @vben/node-utils：提供 monorepo 包扫描与日志/进程执行能力。
  - @clack/prompts：提供交互式选择。
  - cac：命令行解析。
- 与 Turbo 的关系
  - turbo.json 定义全局依赖、环境变量与任务缓存策略；turbo-run 不直接调用 turbo，而是通过 pnpm filter 在各包内执行脚本。

```mermaid
graph LR
IDX["src/index.ts"] --> RUN["src/run.ts"]
RUN --> NU_IDX["@vben/node-utils/src/index.ts"]
NU_IDX --> NU_MONO["@vben/node-utils/src/monorepo.ts"]
RUN --> CLACK["@clack/prompts"]
IDX --> CAC["cac"]
PKG_JSON["scripts/turbo-run/package.json"] --> BIN["bin/turbo-run.mjs"]
BIN --> DIST["dist/index.mjs"]
TURBO_JSON["turbo.json"] -. 任务配置 .- IDX
```

图表来源
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)
- [scripts/turbo-run/package.json:1-30](file://scripts/turbo-run/package.json#L1-L30)
- [scripts/turbo-run/bin/turbo-run.mjs:1-4](file://scripts/turbo-run/bin/turbo-run.mjs#L1-L4)
- [turbo.json:1-45](file://turbo.json#L1-L45)

章节来源
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)
- [scripts/turbo-run/package.json:1-30](file://scripts/turbo-run/package.json#L1-L30)
- [turbo.json:1-45](file://turbo.json#L1-L45)

## 性能考虑
- 并发与串行
  - turbo-run 本身不直接并发执行多个包的任务；它通过 pnpm filter 逐个在目标包内执行脚本。如需并行，可在上层使用 pnpm 的并行能力或 Turbo 的任务图。
- 缓存利用
  - Turbo 的 tasks 配置定义了 dependsOn、outputs、cache 等，有助于加速重复构建与测试。建议结合 turbo-run 的使用场景合理配置任务。
- I/O 与 stdio
  - run.ts 采用 stdio: 'inherit'，便于实时输出与调试；在 CI 环境中可按需调整日志级别与输出格式。
- 包扫描开销
  - monorepo 包扫描依赖 @manypkg/get-packages，通常开销较小；在大型仓库中可通过减少不必要的包参与过滤来降低交互成本。

## 故障排查指南
- 未提供命令
  - 现象：直接退出并提示输入命令。
  - 排查：确认是否正确传入 [script] 参数。
  - 参考路径：[scripts/turbo-run/src/run.ts:11-14](file://scripts/turbo-run/src/run.ts#L11-L14)
- 未找到任何包
  - 现象：提示未找到包并退出。
  - 排查：确认目标 script 是否存在于至少一个包的 package.json scripts 中；确认当前工作目录是否为 monorepo 根或子目录且存在 pnpm-lock.yaml。
  - 参考路径：[scripts/turbo-run/src/run.ts:44-47](file://scripts/turbo-run/src/run.ts#L44-L47)、[internal/node-utils/src/monorepo.ts:14-29](file://internal/node-utils/src/monorepo.ts#L14-L29)
- 交互被取消
  - 现象：输出取消信息并退出。
  - 排查：检查终端交互是否被中断；重新运行并确保选择有效包。
  - 参考路径：[scripts/turbo-run/src/run.ts:36-39](file://scripts/turbo-run/src/run.ts#L36-L39)
- CLI 初始化异常
  - 现象：捕获异常并以非零码退出。
  - 排查：查看 consola 输出的具体错误信息；确认 Node 与 pnpm 版本满足要求。
  - 参考路径：[scripts/turbo-run/src/index.ts:20-23](file://scripts/turbo-run/src/index.ts#L20-L23)

章节来源
- [scripts/turbo-run/src/run.ts:11-14](file://scripts/turbo-run/src/run.ts#L11-L14)
- [scripts/turbo-run/src/run.ts:44-47](file://scripts/turbo-run/src/run.ts#L44-L47)
- [internal/node-utils/src/monorepo.ts:14-29](file://internal/node-utils/src/monorepo.ts#L14-L29)
- [scripts/turbo-run/src/index.ts:20-23](file://scripts/turbo-run/src/index.ts#L20-L23)

## 结论
turbo-run 通过简洁的 CLI 与交互式选择，将多包脚本执行的复杂度封装在工具内部，配合 @vben/node-utils 的包发现能力与 pnpm filter 的精确执行，实现了在 monorepo 场景下的高效、可控的任务运行。结合 Turbo 的任务配置，可进一步提升缓存命中率与整体开发体验。

## 附录

### 使用示例与最佳实践
- 基本用法
  - 在项目根目录执行：turbo-run dev
  - 工具会自动检测包含 dev 脚本的包，并提供交互式选择后在目标包内执行 pnpm --filter=<pkg> run dev。
  - 参考路径：[scripts/turbo-run/README.md:18-33](file://scripts/turbo-run/README.md#L18-L33)
- 配置任务依赖
  - 在 turbo.json 的 tasks 中为不同任务配置 dependsOn、outputs、cache 等，以优化缓存与依赖顺序。
  - 参考路径：[turbo.json:15-43](file://turbo.json#L15-L43)
- 设置执行参数
  - 在各包的 package.json scripts 中定义具体命令；turbo-run 仅负责选择包与执行。
  - 示例包脚本参考：
    - [apps/web-antd/package.json:18-24](file://apps/web-antd/package.json#L18-L24)
    - [apps/web-ele/package.json:18-24](file://apps/web-ele/package.json#L18-L24)
- 监控任务执行状态
  - 由于 stdio 继承，可在终端实时查看输出；如需更精细的日志控制，可在上层脚本中调整日志级别或重定向输出。
  - 参考路径：[scripts/turbo-run/src/run.ts:49-51](file://scripts/turbo-run/src/run.ts#L49-L51)

### 与 Turbo Monorepo 架构的集成
- 任务缓存与依赖
  - turbo.json 的 globalDependencies、globalEnv、tasks.dependsOn 等字段影响任务缓存与执行顺序；turbo-run 通过 pnpm filter 复用各包脚本，避免与 Turbo 的任务图冲突。
  - 参考路径：[turbo.json:3-13](file://turbo.json#L3-L13)、[turbo.json:15-43](file://turbo.json#L15-L43)
- 在根脚本中使用
  - package.json 中的 dev、preview 等脚本可直接调用 turbo-run，形成统一的本地开发入口。
  - 参考路径：[package.json:44-56](file://package.json#L44-L56)
