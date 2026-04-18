# @vben/access 权限控制包

<cite>
**本文引用的文件**
- [packages/effects/access/src/index.ts](file://packages/effects/access/src/index.ts)
- [packages/effects/access/src/directive.ts](file://packages/effects/access/src/directive.ts)
- [packages/effects/access/src/use-access.ts](file://packages/effects/access/src/use-access.ts)
- [packages/effects/access/src/accessible.ts](file://packages/effects/access/src/accessible.ts)
- [packages/stores/src/modules/access.ts](file://packages/stores/src/modules/access.ts)
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/router/access.ts](file://apps/web-antd/src/router/access.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)
- [apps/web-antd/src/layouts/basic.vue](file://apps/web-antd/src/layouts/basic.vue)
- [packages/utils/src/helpers/generate-routes-frontend.ts](file://packages/utils/src/helpers/generate-routes-frontend.ts)
- [packages/utils/src/helpers/generate-routes-backend.ts](file://packages/utils/src/helpers/generate-routes-backend.ts)
- [packages/utils/src/helpers/generate-menus.ts](file://packages/utils/src/helpers/generate-menus.ts)
- [packages/utils/src/helpers/reset-routes.ts](file://packages/utils/src/helpers/reset-routes.ts)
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
本文件系统性阐述 @vben/access 权限控制包在本仓库中的实现与使用方式，重点覆盖：
- RBAC 权限模型：用户权限、角色权限与菜单权限的管理机制
- 权限指令：v-access 的使用方法、参数与应用场景
- 路由守卫：动态路由生成、权限验证与页面访问控制
- 按钮级与组件级权限控制：基于权限码与角色的细粒度控制
- 最佳实践与安全注意事项

## 项目结构
@vben/access 包位于 packages/effects/access，围绕“权限指令 + 权限钩子 + 路由菜单生成”三大能力展开；配合 @vben/stores 的权限状态与 @vben/utils 的路由/菜单生成工具，形成完整的前端权限体系。

```mermaid
graph TB
subgraph "权限包(@vben/access)"
IDX["index.ts<br/>导出入口"]
DIR["directive.ts<br/>全局权限指令 v-access"]
USE["use-access.ts<br/>useAccess 钩子"]
ACC["accessible.ts<br/>动态路由/菜单生成"]
end
subgraph "状态(@vben/stores)"
ASTORE["access.ts<br/>权限状态 store"]
end
subgraph "应用集成"
ROUTER["apps/*/router/*<br/>路由守卫/生成器"]
LAYOUT["apps/*/layouts/basic.vue<br/>布局与按钮级权限"]
AUTHSTORE["apps/*/store/auth.ts<br/>登录/拉取权限信息"]
end
IDX --> DIR
IDX --> USE
IDX --> ACC
DIR --> USE
USE --> ASTORE
ACC --> ASTORE
ROUTER --> ACC
ROUTER --> ASTORE
AUTHSTORE --> ASTORE
LAYOUT --> USE
```

图表来源
- [packages/effects/access/src/index.ts:1-5](file://packages/effects/access/src/index.ts#L1-L5)
- [packages/effects/access/src/directive.ts:1-43](file://packages/effects/access/src/directive.ts#L1-L43)
- [packages/effects/access/src/use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [packages/effects/access/src/accessible.ts:1-219](file://packages/effects/access/src/accessible.ts#L1-L219)
- [packages/stores/src/modules/access.ts:1-148](file://packages/stores/src/modules/access.ts#L1-L148)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)
- [apps/web-antd/src/router/access.ts:1-42](file://apps/web-antd/src/router/access.ts#L1-L42)
- [apps/web-antd/src/store/auth.ts:1-160](file://apps/web-antd/src/store/auth.ts#L1-L160)
- [apps/web-antd/src/layouts/basic.vue:1-273](file://apps/web-antd/src/layouts/basic.vue#L1-L273)

章节来源
- [packages/effects/access/src/index.ts:1-5](file://packages/effects/access/src/index.ts#L1-L5)
- [packages/effects/access/src/directive.ts:1-43](file://packages/effects/access/src/directive.ts#L1-L43)
- [packages/effects/access/src/use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [packages/effects/access/src/accessible.ts:1-219](file://packages/effects/access/src/accessible.ts#L1-L219)
- [packages/stores/src/modules/access.ts:1-148](file://packages/stores/src/modules/access.ts#L1-L148)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)
- [apps/web-antd/src/router/access.ts:1-42](file://apps/web-antd/src/router/access.ts#L1-L42)
- [apps/web-antd/src/store/auth.ts:1-160](file://apps/web-antd/src/store/auth.ts#L1-L160)
- [apps/web-antd/src/layouts/basic.vue:1-273](file://apps/web-antd/src/layouts/basic.vue#L1-L273)

## 核心组件
- 全局权限指令 v-access：用于组件级与按钮级权限控制，支持按角色或权限码判断
- useAccess 钩子：提供 hasAccessByCodes、hasAccessByRoles、accessMode、toggleAccessMode 等能力
- generateAccessible：根据访问模式（前端/后端/混合）生成可访问路由与菜单
- 权限状态 store：维护 accessCodes、accessMenus、accessRoutes、accessToken 等状态

章节来源
- [packages/effects/access/src/directive.ts:1-43](file://packages/effects/access/src/directive.ts#L1-L43)
- [packages/effects/access/src/use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [packages/effects/access/src/accessible.ts:1-219](file://packages/effects/access/src/accessible.ts#L1-L219)
- [packages/stores/src/modules/access.ts:1-148](file://packages/stores/src/modules/access.ts#L1-L148)

## 架构总览
整体权限流程序列如下：

```mermaid
sequenceDiagram
participant U as "用户"
participant R as "路由守卫"
participant G as "权限生成器"
participant S as "权限状态store"
participant A as "鉴权store"
participant V as "视图/指令"
U->>R : 导航到受控页面
R->>S : 检查 accessToken/isAccessChecked
alt 未登录或未生成动态路由
R->>A : 拉取用户信息/权限
A-->>R : 返回用户角色/权限码/菜单
R->>G : 生成可访问路由与菜单
G->>S : 写入 accessMenus/accessRoutes
R-->>U : 重定向至目标页
else 已生成
R-->>U : 放行
end
V->>S : 读取权限码/角色
V->>V : v-access 指令判定并渲染/移除
```

图表来源
- [apps/web-antd/src/router/guard.ts:53-177](file://apps/web-antd/src/router/guard.ts#L53-L177)
- [apps/web-antd/src/router/access.ts:16-39](file://apps/web-antd/src/router/access.ts#L16-L39)
- [apps/web-antd/src/store/auth.ts:134-146](file://apps/web-antd/src/store/auth.ts#L134-L146)
- [packages/effects/access/src/use-access.ts:6-51](file://packages/effects/access/src/use-access.ts#L6-L51)
- [packages/effects/access/src/directive.ts:11-30](file://packages/effects/access/src/directive.ts#L11-L30)

## 详细组件分析

### 权限指令：v-access
- 作用：对组件节点进行细粒度权限控制，未授权则移除 DOM
- 参数与行为：
  - v-access:code="['perm1','perm2']" 或 v-access:code="perm1"
  - v-access:role="['ROLE_A','ROLE_B']" 或 v-access:role="ROLE_A"
  - 当 accessMode 为 frontend 且绑定参数为 role 时，走角色判断；否则走权限码判断
  - 值为数组或字符串均可，内部统一转为数组求交集

```mermaid
flowchart TD
Start(["指令挂载"]) --> GetValue["读取绑定值"]
GetValue --> HasValue{"值是否存在？"}
HasValue --> |否| End(["结束"])
HasValue --> |是| Choose["选择判断方法<br/>frontend+role -> 角色判断<br/>否则 -> 权限码判断"]
Choose --> Normalize["标准化为数组"]
Normalize --> Judge{"是否有交集？"}
Judge --> |否| Remove["移除元素"]
Judge --> |是| Keep["保留元素"]
Remove --> End
Keep --> End
```

图表来源
- [packages/effects/access/src/directive.ts:11-30](file://packages/effects/access/src/directive.ts#L11-L30)
- [packages/effects/access/src/use-access.ts:18-34](file://packages/effects/access/src/use-access.ts#L18-L34)

章节来源
- [packages/effects/access/src/directive.ts:1-43](file://packages/effects/access/src/directive.ts#L1-L43)
- [packages/effects/access/src/use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)

### 权限钩子：useAccess
- 提供：
  - accessMode：当前访问模式（frontend/backend/mixed）
  - hasAccessByCodes(codes)：基于权限码集合判断
  - hasAccessByRoles(roles)：基于用户角色集合判断
  - toggleAccessMode()：在 frontend/backend 间切换访问模式
- 数据来源：
  - 用户角色来自 userStore.userRoles
  - 权限码来自 accessStore.accessCodes

章节来源
- [packages/effects/access/src/use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [packages/stores/src/modules/access.ts:1-148](file://packages/stores/src/modules/access.ts#L1-L148)

### 动态路由与菜单生成：generateAccessible
- 支持三种模式：
  - backend：由后端返回菜单/路由，前端仅做适配
  - frontend：基于前端路由树与角色集合过滤
  - mixed：前后端合并，以后端为主
- 关键处理：
  - 生成路由后注入到 router 实例，自动处理 keep-alive 组件命名包装
  - 自动补全 redirect，避免无子路由时的空白路径
  - 合并策略：同名路由以后端为准，meta 字段以后端优先

```mermaid
flowchart TD
A["输入：路由树/角色/模式"] --> Mode{"访问模式？"}
Mode --> |backend| BR["后端生成路由"]
Mode --> |frontend| FR["前端过滤路由"]
Mode --> |mixed| MR["并发生成后端+前端路由"]
BR --> Merge["合并/调整树结构"]
FR --> Merge
MR --> Merge
Merge --> Routes["输出：可访问路由"]
Routes --> Menus["生成菜单"]
Routes --> Done(["返回结果"])
Menus --> Done
```

图表来源
- [packages/effects/access/src/accessible.ts:80-157](file://packages/effects/access/src/accessible.ts#L80-L157)
- [packages/effects/access/src/accessible.ts:164-216](file://packages/effects/access/src/accessible.ts#L164-L216)

章节来源
- [packages/effects/access/src/accessible.ts:1-219](file://packages/effects/access/src/accessible.ts#L1-L219)

### 路由守卫：权限拦截与动态路由生成
- 守卫职责：
  - 进度条、页面标记、忽略访问等通用逻辑
  - 核心路由放行、登录态校验、OneID 登录流程
  - 首次访问时拉取用户信息、生成可访问路由与菜单、写入状态、重定向
- 关键点：
  - 通过 generateAccess 包装 generateAccessible，传入页面映射、布局映射、禁止组件等
  - 生成完成后设置 isAccessChecked，避免重复生成

```mermaid
sequenceDiagram
participant R as "路由守卫"
participant AS as "权限状态store"
participant US as "用户状态store"
participant AG as "权限生成器"
participant RS as "路由器"
R->>AS : 检查 accessToken/isAccessChecked
alt 未登录或未生成
R->>US : 拉取用户信息/角色
R->>AG : 生成可访问路由与菜单
AG->>RS : 注入路由
R-->>R : 设置 isAccessChecked=true
R-->>U : 重定向
else 已生成
R-->>U : 放行
end
```

图表来源
- [apps/web-antd/src/router/guard.ts:53-177](file://apps/web-antd/src/router/guard.ts#L53-L177)
- [apps/web-antd/src/router/access.ts:16-39](file://apps/web-antd/src/router/access.ts#L16-L39)

章节来源
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)
- [apps/web-antd/src/router/access.ts:1-42](file://apps/web-antd/src/router/access.ts#L1-L42)

### 按钮级与组件级权限控制
- 按钮级：在按钮上使用 v-access:code 或 v-access:role 控制显隐
- 组件级：在组件根节点使用 v-access 控制整块区域渲染
- 示例场景：租户切换入口仅对拥有 system:tenant:visit 权限的用户显示

章节来源
- [apps/web-antd/src/layouts/basic.vue:158-185](file://apps/web-antd/src/layouts/basic.vue#L158-L185)
- [packages/effects/access/src/directive.ts:1-43](file://packages/effects/access/src/directive.ts#L1-L43)

### 菜单权限与页面访问控制
- 菜单生成：由 generateMenus 基于可访问路由树生成
- 页面访问控制：结合路由守卫与动态路由注入，确保未授权页面无法访问
- 禁止组件：当菜单可见但无权限时，可配置 forbiddenComponent 展示 403

章节来源
- [packages/effects/access/src/accessible.ts:69-72](file://packages/effects/access/src/accessible.ts#L69-L72)
- [apps/web-antd/src/router/access.ts:14-38](file://apps/web-antd/src/router/access.ts#L14-L38)

## 依赖关系分析
- @vben/access 依赖：
  - @vben/preferences：读取访问模式
  - @vben/stores：读取用户角色与权限码
  - @vben/utils：路由/菜单生成、树遍历、组件包装等
- 应用侧依赖：
  - 路由守卫依赖权限生成器与鉴权 store
  - 布局组件依赖 useAccess 钩子进行按钮级权限控制

```mermaid
graph LR
ACC["@vben/access"] --> PREF["@vben/preferences"]
ACC --> STORE["@vben/stores"]
ACC --> UTIL["@vben/utils"]
APPGUARD["apps/*/router/guard.ts"] --> ACC
APPGUARD --> AUTHSTORE["apps/*/store/auth.ts"]
APPACCESS["apps/*/router/access.ts"] --> ACC
LAYOUT["apps/*/layouts/basic.vue"] --> ACC
```

图表来源
- [packages/effects/access/src/use-access.ts:3-4](file://packages/effects/access/src/use-access.ts#L3-L4)
- [packages/effects/access/src/accessible.ts:11-19](file://packages/effects/access/src/accessible.ts#L11-L19)
- [apps/web-antd/src/router/guard.ts:1-18](file://apps/web-antd/src/router/guard.ts#L1-L18)
- [apps/web-antd/src/router/access.ts:1-10](file://apps/web-antd/src/router/access.ts#L1-L10)
- [apps/web-antd/src/layouts/basic.vue:1-47](file://apps/web-antd/src/layouts/basic.vue#L1-L47)

章节来源
- [packages/effects/access/src/use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [packages/effects/access/src/accessible.ts:1-219](file://packages/effects/access/src/accessible.ts#L1-L219)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)
- [apps/web-antd/src/router/access.ts:1-42](file://apps/web-antd/src/router/access.ts#L1-L42)
- [apps/web-antd/src/layouts/basic.vue:1-273](file://apps/web-antd/src/layouts/basic.vue#L1-L273)

## 性能考量
- 动态路由注入：仅在首次登录后生成一次，通过 isAccessChecked 防止重复生成
- 并发生成：混合模式下前后端路由生成采用 Promise.all 并行，缩短等待时间
- keep-alive 优化：对懒加载组件进行名称包装，提升缓存命中率
- 菜单/路由树处理：mapTree 仅在必要时重写 redirect 与组件，减少不必要开销

章节来源
- [apps/web-antd/src/router/guard.ts:128-131](file://apps/web-antd/src/router/guard.ts#L128-L131)
- [packages/effects/access/src/accessible.ts:100-110](file://packages/effects/access/src/accessible.ts#L100-L110)
- [packages/effects/access/src/accessible.ts:118-154](file://packages/effects/access/src/accessible.ts#L118-L154)

## 故障排查指南
- 登录后仍提示无权限
  - 检查鉴权 store 是否正确写入 accessCodes 与 accessMenus
  - 确认 isAccessChecked 已置位
  - 查看路由守卫是否成功调用 generateAccess 并注入路由
- 按钮/组件未按预期隐藏
  - 确认 v-access 绑定的权限码或角色是否正确
  - 检查 accessMode 是否与期望一致（frontend 与 role 绑定时走角色判断）
- 路由重复/404
  - 检查 generateAccessible 是否正确合并/替换已有路由
  - 确保路由 name 唯一，避免重复注入

章节来源
- [apps/web-antd/src/store/auth.ts:134-146](file://apps/web-antd/src/store/auth.ts#L134-L146)
- [apps/web-antd/src/router/guard.ts:155-177](file://apps/web-antd/src/router/guard.ts#L155-L177)
- [packages/effects/access/src/directive.ts:11-30](file://packages/effects/access/src/directive.ts#L11-L30)
- [packages/effects/access/src/accessible.ts:21-73](file://packages/effects/access/src/accessible.ts#L21-L73)

## 结论
@vben/access 通过“指令 + 钩子 + 动态生成”的组合，实现了灵活可控的 RBAC 权限体系。配合路由守卫与状态持久化，既能满足前端强校验场景，也能与后端权限解耦协作。建议在实际项目中：
- 明确访问模式（frontend/backend/mixed），并在运行时可切换
- 使用权限码作为默认策略，角色仅用于粗粒度控制
- 严格管理路由与菜单的 name 唯一性，避免注入冲突
- 对关键业务模块采用按钮级与组件级双重控制

## 附录

### 权限模式与最佳实践
- 访问模式
  - frontend：前端过滤路由，适合权限结构稳定、无需后端参与的场景
  - backend：后端返回完整菜单/路由，前端仅做适配，适合权限复杂、需后端统一治理
  - mixed：前后端互补，推荐在大型项目中使用
- 最佳实践
  - 权限码优先：以权限码驱动按钮/菜单显隐，角色用于粗粒度开关
  - 指令规范：v-access:code 与 v-access:role 分别用于权限码与角色判断
  - 路由设计：保持路由 name 唯一，避免重复注入；合理使用 meta.keepAlive
  - 安全边界：前端仅作 UI 层控制，核心接口仍需后端校验

章节来源
- [packages/effects/access/src/use-access.ts:36-43](file://packages/effects/access/src/use-access.ts#L36-L43)
- [packages/effects/access/src/accessible.ts:87-111](file://packages/effects/access/src/accessible.ts#L87-L111)
- [packages/effects/access/src/directive.ts:20-23](file://packages/effects/access/src/directive.ts#L20-L23)