# dsh-plugin-toolsets — Agent Guide

## 插件概览

Bundle 形式 DSH 插件：`ctx.toolsets` 服务（类式插件，default-export `ToolsetsService`，服务名 `toolsets`）。其他插件 `inject: ['toolsets']` 注册命名工具组；模型经全局 `get_tools` 元工具按名加载到所在 agent 的 scope。纯 host 半边，无 client UI，无 CSS 管线。

## 关键约定

- **Bundle 形式**：`cordis.patch.yml` insert 一行插件；`package.json` 带 `dsh.bundle.patch`。零源码 patch（`dsh/` checkout 只读）。
- **预构建 `lib/` 策略**：`lib/` 入库（不在 `.gitignore`）；**无** `prepare` 脚本（`@deepseek-ai/*` private peer 在 pnpm git-install 临时目录解析不到）。改源码后必须 `pnpm run build` 重建 `lib/` 再提交。
- **Host-only**：tsdown 单 bundle（entry 仅 `src/index.ts`，dts: true，`clean: true` 后 `lib/` 只有 index.js/index.d.ts）。
- **Peer 集**：`@deepseek-ai/cordis` / `@deepseek-ai/dsh-tools` / `@deepseek-ai/dsh-llm`（全 optional，宿主提供），版本线 cordis `~4.2.0-alpha.2`、dsh-* `^0.2.3-alpha.3`；`@deepseek-ai/schemastery` 为直接依赖（Config 校验，`~3.20.0-alpha.2`）。
- **测试分层**：`tests/{registry,get-tools,service}.spec.ts` mock `@deepseek-ai/dsh-tools`/`@deepseek-ai/cordis` 边界（快速单元）；`tests/composition.spec.ts` **不 mock**——真实 `new Context()` + SessionProjectionRegistry + SystemPrompt + ToolRuntime + **NativeToolRegistry（`@deepseek-ai/dsh-tool-registry-native`，0.2.3 后工具执行必须在 scope 里选中一个根注册表）** + ToolsetsService + `createScope`，走真实 `ctx.tools.execute` 管线。改产品代码后两层都要绿。
- **组合测试夹具要点**（血泪教训）：
  0. 0.2.3 起挂载顺序有硬要求：`SessionProjectionRegistry`（`@deepseek-ai/dsh-session-projection`）→ `SystemPrompt` → `ToolRuntime` → `NativeToolRegistry`（`@deepseek-ai/dsh-tool-registry-native`）→ 本服务。SystemPrompt `inject: ['sessionProjections']`，不先挂投影注册表就**不会加载**（`ctx.systemPrompt`/`ctx.tools` 全是 `undefined`，报错只有下游的 "Cannot read properties of undefined"，极难定位）；没有根注册表则 `ctx.tools.getAll()` 抛 `TOOL_REGISTRY_UNAVAILABLE`。
  1. scoped context 经**铸造它的插件**的依赖链解析服务——铸造 scope 的插件必须 `inject: ['tools']`（dsh 官方夹具 `mintAgentScope` 模式）；
  2. 管线用 `exec.agent` **对象身份**作 ScopeKey——夹具里 scope key 必须就是 agent 对象本身（`createScope(inner, agent)` 后回填 `agent.ctx = scope.ctx`），镜像 dsh-agent-loop 的 `createScope(loopCtx, this)`。
- **目录工具名保留**：`get_tools`；toolset 名空间 `^[a-z][a-z0-9_-]*$`（≤64 字符）。
- **模型可见文本一律英文**（工具描述、目录、结果 render）。目录描述超过 200 字符截断为 197 + `…`。
- **`this.ctx` tracker 语义**：service 方法经 `ctx.toolsets` 代理调用时 `this.ctx` 重绑为调用方 fiber ctx（注册 effect 归调用插件所有，HMR 自动回收）；service 自有的 `get_tools` 注册/碰撞检查必须用构造器捕获的 `ownCtx`，不能用 `this.ctx`（会被最后一个调用方污染）。
- **devDependencies 全部走 npm**（`@deepseek-ai/*@0.2.3-alpha.3` 线），不再 `link:` 到本地 dsh checkout；`dsh-error` / `dsh-session` / `dsh-session-projection` 是组合测试的显式 devDep（`autoInstallPeers: false`，不列就会 `Cannot find package`）。

## 文件职责

| 文件 | 职责 |
|------|------|
| `src/registry.ts` | `ToolsetDefinition` 形状、`validateToolset`（fail loud）、`renderCatalogDescription` |
| `src/get-tools.ts` | `get_tools` 工具定义（`buildGetToolsTool(deps)`）、execute 分支、`GetToolsResult` + render |
| `src/index.ts` | `ToolsetsService`（`ctx.toolsets`）、目录生命周期、per-agent 激活 |
| `tests/*.spec.ts` | 单元（mock 边界）+ composition（真实模块） |

## 命令

```powershell
pnpm run typecheck   # tsc --noEmit（src/）
pnpm test            # vitest run（30 测试）
pnpm run build       # tsc + tsdown → lib/（单 bundle）
```

## 坑位记录

- tsdown `external` 字段已标记 deprecated（建议 `deps.neverBundle`）——与 dsh-sleep 保持一致暂用旧写法，仅 WARN 不影响产物。
- 升级 dsh 后 `dependencies` 里的 `@deepseek-ai/schemastery` 不随 peers 批量升级，且 node_modules 链接可能仍指旧 store 副本（假绿）；逐个 `node -e "console.log(require('./node_modules/@deepseek-ai/<pkg>/package.json').version)"` 探测。改 range 后 pnpm 12 的 verify-deps-before-run 会在下次 `pnpm <script>` 时自动 relink 本地 store。
- 组合测试里对激活工具的执行断言必须传 `agent`（即 scope key 对象），无 agent 的执行解析不到 scoped layer（`unknown tool`）。
- `pnpm pack --dry-run` 清单必须只含 `lib/` + `cordis.patch.yml` + `package.json`。
- **`ctx.tools.schemas()` 在 dsh 0.2.3 已删除**：取"该 agent 可见工具"用 `ctx.tools.getAll(agent)`（返回 `ToolDefinition[]`）；要 schema 用 `projectToolSchema(def, false)`（`@deepseek-ai/dsh-tools` 导出）再读 `.description`。**PTC 根下 `getAll` 只有 `run_code`**，枚举不到 PTC 绑定——本插件已接受该退化（影响面仅为激活前的冲突检查）。
- **`@deepseek-ai/dsh-tool-executor-native` 已改名 `@deepseek-ai/dsh-tool-registry-native`**，且角色从"执行器"变成"根注册表插件"（`apply` 里 `ctx.tools.setRoot(new NativeToolRegistry())`）。旧包名安装后会 `Cannot find package`；不挂根注册表则所有 `getAll`/`execute` 抛 `TOOL_REGISTRY_UNAVAILABLE`。
- 组合测试报 "Cannot read properties of undefined (reading 'getAll'/'register')" 且无其它错误时，先查**插件是否根本没加载**（inject 未满足时 cordis 静默等待，不报错）。

