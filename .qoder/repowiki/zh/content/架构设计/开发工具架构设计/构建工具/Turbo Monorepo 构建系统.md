# Turbo Monorepo 构建系统

<cite>
**本文引用的文件**
- [turbo.json](file://turbo.json)
- [package.json](file://package.json)
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml)
- [apps/web-antd/package.json](file://apps/web-antd/package.json)
- [apps/web-antd/vite.config.ts](file://apps/web-antd/vite.config.ts)
- [scripts/turbo-run/src/index.ts](file://scripts/turbo-run/src/index.ts)
- [scripts/turbo-run/src/run.ts](file://scripts/turbo-run/src/run.ts)
- [internal/node-utils/src/index.ts](file://internal/node-utils/src/index.ts)
- [internal/node-utils/src/monorepo.ts](file://internal/node-utils/src/monorepo.ts)
- [internal/tsconfig/base.json](file://internal/tsconfig/base.json)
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
10. [附录](#附录)

## 简介
本文件面向使用 Turbo 的多包仓库（monorepo）团队，系统性梳理该仓库的构建缓存机制、并行构建策略与依赖图分析方式，并对 turbo.json 的各项配置进行逐项解读。同时，结合仓库中的实际任务定义、输出产物、全局依赖与环境变量传递策略，给出增量构建与缓存失效的实践建议，以及性能优化与故障排除清单。

## 项目结构
该仓库采用 pnpm workspaces + Turbo 的组合方案组织多应用与内部包。顶层通过 package.json 暴露统一的构建与开发脚本入口，Turbo 作为统一的任务编排与缓存引擎，配合各应用自身的构建配置（如 Vite）完成最终产物产出。

```mermaid
graph TB
A["顶层 package.json<br/>定义脚本与依赖"] --> B["Turbo 配置 turbo.json<br/>任务、缓存、依赖声明"]
A --> C["工作区 pnpm-workspace.yaml<br/>包集合与 catalog 版本管理"]
B --> D["应用包<br/>apps/web-*/package.json<br/>各自构建脚本"]
D --> E["应用构建配置<br/>apps/web-*/vite.config.ts"]
A --> F["工具脚本<br/>scripts/turbo-run/*"]
F --> G["交互式选择与执行<br/>基于 @vben/node-utils 获取包列表"]
```

图表来源
- [package.json:27-64](file://package.json#L27-L64)
- [turbo.json:15-43](file://turbo.json#L15-L43)
- [pnpm-workspace.yaml:1-13](file://pnpm-workspace.yaml#L1-L13)
- [apps/web-antd/package.json:18-24](file://apps/web-antd/package.json#L18-L24)
- [apps/web-antd/vite.config.ts:1-23](file://apps/web-antd/vite.config.ts#L1-L23)
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

章节来源
- [package.json:27-64](file://package.json#L27-L64)
- [turbo.json:15-43](file://turbo.json#L15-L43)
- [pnpm-workspace.yaml:1-13](file://pnpm-workspace.yaml#L1-L13)

## 核心组件
- 顶层脚本与入口
  - 顶层 package.json 提供统一的构建、预览、类型检查、开发等脚本入口，其中构建与开发均通过 Turbo 或自研的 turbo-run 工具驱动。
- Turbo 配置
  - turbo.json 声明全局依赖、全局环境变量、任务依赖关系、输出产物与缓存开关等，是实现并行与缓存的关键。
- 应用层构建
  - 各应用在自身 package.json 中定义构建脚本（如 vite build），并在 vite.config.ts 中注入开发服务器、代理等配置。
- 工具链与包发现
  - scripts/turbo-run 提供交互式选择与执行能力；内部工具库 internal/node-utils 提供包发现、执行命令等能力。

章节来源
- [package.json:27-64](file://package.json#L27-L64)
- [turbo.json:15-43](file://turbo.json#L15-L43)
- [apps/web-antd/package.json:18-24](file://apps/web-antd/package.json#L18-L24)
- [apps/web-antd/vite.config.ts:1-23](file://apps/web-antd/vite.config.ts#L1-L23)
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

## 架构总览
下图展示了从用户执行命令到具体任务执行与缓存命中/回填的整体流程。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Pnpm as "pnpm 脚本"
participant Turbo as "Turbo 引擎"
participant Repo as "仓库根目录"
participant App as "应用包"
participant Cache as "缓存层"
Dev->>Pnpm : 执行构建/预览/类型检查等脚本
Pnpm->>Repo : 解析工作区与脚本入口
Pnpm->>Turbo : 调用 turbo run <task>
Turbo->>Repo : 读取 turbo.json 与全局配置
Turbo->>App : 计算依赖拓扑并并行调度任务
App->>App : 执行自身构建脚本如 vite build
App-->>Turbo : 输出产物路径匹配
Turbo->>Cache : 命中则回填，未命中则写入
Turbo-->>Dev : 返回结果与日志
```

图表来源
- [package.json:27-64](file://package.json#L27-L64)
- [turbo.json:15-43](file://turbo.json#L15-L43)
- [apps/web-antd/package.json:18-24](file://apps/web-antd/package.json#L18-L24)

## 详细组件分析

### Turbo 配置解析（turbo.json）
- 全局依赖（globalDependencies）
  - 作用：当这些文件发生变化时，触发“全局失效”，使所有任务重新执行或重新计算缓存有效性。
  - 当前包含锁文件、各类 tsconfig、内部工具与配置源码、脚本源码等，确保类型与配置变更能正确影响全量任务。
- 全局环境变量（globalEnv）
  - 作用：将指定环境变量纳入缓存键的一部分，避免因环境差异导致错误复用缓存。
  - 当前仅包含 NODE_ENV。
- 任务定义与行为
  - build
    - dependsOn: ^build 表示向上游所有父包请求先执行其 build，形成自顶向下的构建顺序。
    - outputs: 声明产物目录与文件，用于缓存命中判定与增量构建判断。
  - preview
    - dependsOn: ^build，输出 dist/**，便于快速预览。
  - build:analyze
    - dependsOn: ^build，输出 dist/**，用于分析构建产物体积。
  - test:e2e
    - 无 dependsOn，表示可独立运行，不依赖上游包构建。
  - dev
    - cache: false，persistent: true，表示开发任务不参与缓存，但会持久化以提升后续启动速度。
  - typecheck
    - 无 outputs，表示该任务不直接产生可缓存的文件产物，但可被其他任务依赖。
- 依赖图与并行度
  - Turbo 基于任务的 dependsOn 与包间依赖（由 pnpm-workspace.yaml 与包内依赖声明共同决定）生成有向无环图（DAG），按拓扑序并行执行。

章节来源
- [turbo.json:1-45](file://turbo.json#L1-L45)

### 顶层脚本与入口（package.json）
- 构建与预览
  - build: 通过 cross-env 设置内存上限后调用 turbo build，统一调度各应用构建。
  - preview: 通过 turbo-run 预览已构建产物。
- 开发模式
  - dev: 通过自研 turbo-run 提供交互式选择与执行，支持在多个应用之间切换。
- 类型检查
  - check:type: 调用 turbo run typecheck，按拓扑顺序执行各包的类型检查。
- 其他任务
  - test:e2e: 调用 turbo run test:e2e，按配置独立执行端到端测试。
- 依赖
  - 顶层 devDependencies 引入了 turbo、@vben/turbo-run、@vben/vite-config 等，保证脚本与工具可用。

章节来源
- [package.json:27-64](file://package.json#L27-L64)

### 应用层构建（以 web-antd 为例）
- 构建脚本
  - 在应用的 package.json 中定义 build、build:analyze、dev、preview、typecheck 等脚本，分别对应生产构建、分析模式、开发模式、预览与类型检查。
- 构建配置
  - 应用通过 vite.config.ts 使用 @vben/vite-config 定义开发服务器、代理与应用配置，确保开发体验与后端联调顺畅。

章节来源
- [apps/web-antd/package.json:18-24](file://apps/web-antd/package.json#L18-L24)
- [apps/web-antd/vite.config.ts:1-23](file://apps/web-antd/vite.config.ts#L1-L23)

### 工具链与包发现（scripts/turbo-run 与 internal/node-utils）
- 交互式执行
  - turbo-run 提供命令行入口，根据当前仓库中的包列表筛选出具备目标脚本的包，支持交互式选择后执行 pnpm --filter=<pkg> run <script>。
- 包发现与执行
  - 内部工具库提供获取工作区包列表的能力，用于筛选与执行命令；同时导出执行命令、日志、文件系统等常用工具。

```mermaid
sequenceDiagram
participant User as "用户"
participant CLI as "turbo-run CLI"
participant Utils as "@vben/node-utils"
participant Pnpm as "pnpm"
participant App as "目标应用包"
User->>CLI : 输入命令如 dev/build
CLI->>Utils : 获取工作区包列表
Utils-->>CLI : 返回包集合
CLI->>User : 若存在多个候选包，交互式选择
User-->>CLI : 确认包名
CLI->>Pnpm : pnpm --filter=<pkg> run <script>
Pnpm->>App : 执行对应脚本
App-->>User : 输出日志与结果
```

图表来源
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)

章节来源
- [scripts/turbo-run/src/index.ts:1-24](file://scripts/turbo-run/src/index.ts#L1-L24)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)

### 类型检查与 TS 配置
- 类型检查任务
  - 顶层通过 turbo run typecheck 触发各包的类型检查，任务本身不声明 outputs，因此不会直接写入缓存，但可被其他任务依赖。
- TS 配置
  - internal/tsconfig/base.json 统一基础编译选项，并将 .turbo 排除在编译输出之外，避免干扰缓存目录。

章节来源
- [package.json:41](file://package.json#L41)
- [internal/tsconfig/base.json:1-39](file://internal/tsconfig/base.json#L1-L39)

## 依赖分析
- 工作区与包集合
  - pnpm-workspace.yaml 将 internal/*、packages/*、apps/*、scripts/*、docs 等目录纳入工作区，形成统一的包管理与版本控制范围。
- 包间依赖与拓扑
  - Turbo 依据各包的依赖声明与任务的 dependsOn 自动推导依赖图，例如 build 任务的 ^build 会要求上游包先完成构建。
- 交互式选择与过滤
  - turbo-run 通过 @vben/node-utils 获取包列表，仅展示具备目标脚本的包，再通过 pnpm --filter 精确执行，避免误操作。

```mermaid
graph LR
WS["pnpm-workspace.yaml<br/>工作区包集合"] --> TURBO["turbo.json<br/>任务与依赖"]
TURBO --> APPS["apps/*<br/>应用包"]
APPS --> OUT["构建产物<br/>dist/** 等"]
TOOL["@vben/node-utils<br/>包发现与执行"] --> RUN["scripts/turbo-run<br/>交互式执行"]
RUN --> APPS
```

图表来源
- [pnpm-workspace.yaml:1-13](file://pnpm-workspace.yaml#L1-L13)
- [turbo.json:15-43](file://turbo.json#L15-L43)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

章节来源
- [pnpm-workspace.yaml:1-13](file://pnpm-workspace.yaml#L1-L13)
- [turbo.json:15-43](file://turbo.json#L15-L43)
- [scripts/turbo-run/src/run.ts:1-68](file://scripts/turbo-run/src/run.ts#L1-L68)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

## 性能考虑
- 并行与缓存
  - 利用 Turbo 的并行执行与缓存机制，优先将可并行的任务拆分，减少串行等待时间。
  - 通过精确声明 outputs 与 globalDependencies，提高缓存命中率，降低重复构建成本。
- 开发体验
  - dev 任务禁用缓存并持久化，有助于快速重启与热更新；同时可通过 persistent: true 减少冷启动开销。
- 内存与并发
  - 顶层构建脚本通过 cross-env 设置 Node.js 堆内存上限，避免大型项目构建时 OOM。
- 类型检查
  - 将类型检查作为独立任务，避免与构建耦合，提升整体吞吐。

章节来源
- [turbo.json:34-39](file://turbo.json#L34-L39)
- [package.json:28](file://package.json#L28)
- [internal/tsconfig/base.json:38](file://internal/tsconfig/base.json#L38)

## 故障排除指南
- 缓存未生效或频繁重建
  - 检查 globalDependencies 是否包含必要的配置文件与依赖声明；若误删或遗漏，可能导致全局失效。
  - 确认任务的 outputs 是否覆盖真实产物路径，避免误判为“无产物”导致缓存不写入。
- 开发任务无法持久化或启动慢
  - 确认 dev 任务未被错误地加入缓存（已设置 cache: false），并检查 persistent: true 是否生效。
- 交互式执行找不到包
  - 确保目标包在其 package.json 中定义了对应脚本；turbo-run 仅展示具备目标脚本的包。
- 类型检查失败阻塞流水线
  - 类型检查任务不写入缓存，属于“纯任务”，可在 CI 中单独处理，必要时调整任务依赖或并行策略。
- 代理与开发服务器问题
  - 应用的开发代理配置位于 vite.config.ts，若联调后端接口异常，请核对代理规则与目标地址。

章节来源
- [turbo.json:1-45](file://turbo.json#L1-L45)
- [scripts/turbo-run/src/run.ts:22-42](file://scripts/turbo-run/src/run.ts#L22-L42)
- [apps/web-antd/vite.config.ts:9-18](file://apps/web-antd/vite.config.ts#L9-L18)

## 结论
本仓库通过 pnpm workspaces + Turbo 的组合，实现了对多应用与内部包的统一构建与缓存管理。turbo.json 明确的任务依赖、产物输出与全局依赖策略，使得构建过程具备良好的可预测性与可扩展性。配合自研的交互式执行工具与完善的开发配置，既能满足日常开发效率，也能在 CI 中稳定复现构建结果。

## 附录
- 关键文件速览
  - turbo.json：任务、缓存与全局依赖配置
  - package.json：顶层脚本与依赖
  - pnpm-workspace.yaml：工作区与包集合
  - apps/web-antd/package.json 与 vite.config.ts：应用层构建与开发配置
  - scripts/turbo-run/*：交互式执行工具
  - internal/node-utils/*：包发现与执行工具