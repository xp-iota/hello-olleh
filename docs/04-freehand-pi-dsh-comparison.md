---
title: "FreeHand · pi · DeepSeek Harness：三种 harness 哲学的横向对比"
---
# FreeHand · pi · DeepSeek Harness：三种 harness 哲学的横向对比

> 本文对比三个"把决定权放在不同位置"的 agent harness。**分析基线**＝结论实际复核所依据的版本：
>
> | 工程 | 分析基线 | 快照位置 | 本仓库分析文档 |
> |---|---|---|---|
> | [FreeHand](https://github.com/microsoft/FreeHand)（Microsoft） | **v0.1.3**（2026-12-06） | `sources/FreeHand` | 本文（首次收录） |
> | [pi](https://github.com/earendil-works/pi)（Earendil / Mario Zechner） | **v1.1.0**（2026-10-07） | `sources/pi` | [hello-pi](hello-pi/README.md)（25 章） |
> | [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH） | **0.2.2-rc.3**（2026-11-13） | `sources/deepseek-harness` | [hello-dsh](hello-dsh/README.md)（12 章） |
>
> FreeHand 侧结论全部针对 `sources/FreeHand` 快照逐文件复核；pi / DSH 侧结论引用本仓库已有分析章节，来源在文中以「hello-pi N 篇」「hello-dsh N 篇」标注。三方还有一条直接血缘：**FreeHand 的可选压缩实现改写自 pi-mono**（`sources/FreeHand/src/freehand/runtime/compaction.py` 头部注明，MIT，Copyright (c) 2026 Earendil Inc.），**DSH 的官方 LLM adapter 之一就是 pi 的 `pi-ai`**（`llm-pi-ai`，见 hello-dsh 07 篇 § 7.4）。详见 § 12。

---

## 0. 执行摘要

三个工程回答的是同一个问题：**harness 应该替模型做多少决定？** 它们给出了光谱上的三个位置：

| | FreeHand | pi | DSH |
|---|---|---|---|
| 口号 | "An agent harness that **leaves the decisions to the model**" | "**minimal, extensible** agent harness" | "**Everything is a Plugin**" |
| 决定权位置 | 全部交给模型：harness 只提供循环、一个 `bash` 和一个可编辑的 transcript | 内核只保留循环 + 8 个内建工具 + 统一 LLM API，其余决定权交给扩展生态 | harness 默认提供完整功能面（27 工具、沙箱、审批），但**每个功能都是可替换的插件** |
| 模型可见面 | ~200 词纯描述性 prompt + 1 个工具（约 0.35K tokens 起步） | 分节组装的 system prompt（preamble/tools/rules/docs/…）+ 工具 schema | 四类注册的 system prompt（section/context/toolProvider/variable）+ 27 个工具 schema |
| 上游主张的适用域 | 前沿模型（弱模型上第一方 harness 更好，见 § 12.3） | 通用，靠扩展按需增重 | 通用，靠 profile/patch 按需减重 |

一句话定位：

- **FreeHand** 是"**反 harness 的 harness**"：它的仓库规则明文禁止替模型做决定的任何功能——"Do not add a feature that decides something for the model: no plan mode, todo tool, sub-agent tool, automatic compaction or approval prompt"（`sources/FreeHand/AGENTS.md`）。
- **pi** 是"**小内核 + 扩展即功能**"：sub-agent、plan mode、审批系统刻意不存在于内核，但都可作为扩展长出来；"PRs that bloat the core will likely be rejected"。
- **DSH** 是"**全功能 + 一切皆 seam**"：连 agent 主循环本身都是插件，替换主循环与替换一个工具是同一种操作（覆盖 `cordis.patch.yml` 里的一行）。

---

## 1. 架构与代码组织

| | FreeHand | pi | DSH |
|---|---|---|---|
| 语言 | Python 3.10+（CLI）；`runtime/` 子目录 stdlib-only 且兼容 Python 3.9 | TypeScript（可擦除类型语法，`node --experimental-strip-types` 直接跑源码） | TypeScript / React，monorepo |
| 体量 | `src/freehand` 约 **20.5k 行**（201 个 `.py`）；`desktop/` 是 Electron 壳、不含 agent 代码 | npm workspace monorepo，**14 包** + `examples/extensions/` 5 个示例工程 | **379 个 workspace 包**、414 个 manifest，约 146 万行（测试占 51%）；cordis 为 vendored 分叉 `@deepseek-ai/cordis@4.1.0` |
| 分层 | 三层：`runtime/`（agent 循环 + provider，会被**拷进评测容器**，所以必须零依赖）/ `src/freehand/`（CLI、TUI、web 服务）/ `desktop/`+`web/`（纯 JS 无构建步骤的浏览器界面 + Electron 壳） | 六层：`pi-ai`（LLM API）→ durable/`pi-agent-core`/protocol → env/client/server → `pi-coding-agent` → evals（hello-pi 01 篇 § 2） | 声明式装配：`boot()` 两段式 stage + `cordis.patch.yml`；实测口径 **19 个必检服务 + 27 个工具**（hello-dsh README § 一） |
| 依赖策略 | 运行时依赖仅 `prompt_toolkit`、`rich`、`anthropic` 三个；`runtime/` 零依赖 | `.npmrc` `save-exact=true` + `min-release-age=2`；生命周期脚本 allowlist 仅 3 个包 | 插件树即架构；五个 profile 模板（acp/web/headless/sdk/sdk-minimal）决定装配面 |

FreeHand 的 `runtime/` 为何 stdlib-only 是理解它的钥匙：**它要被原样复制进 benchmark 容器**（`sources/FreeHand/AGENTS.md` Layout 一节），所以 agent 循环这一层连 `anthropic` 都不能 import（仅在使用 Anthropic provider 时由上层注入）。三个工程里只有 FreeHand 把"循环本体可脱离宿主独立运行"当作硬约束。

---

## 2. Agent 循环

**FreeHand**（`sources/FreeHand/src/freehand/runtime/agent.py`，`run_turn` :1679）：

一个 `while True`，每圈做六件事：采纳外部编辑过的 `transcript.json`（`load_transcript_if_edited`，turn 间与 turn 中都查）→ 可选压缩 → 发请求 → 消化响应（拒绝则整轮丢弃）→ **顺序执行**工具调用（只有一个 `bash`）→ 附加一行 meter 状态行并落盘。循环结束条件：模型不带工具调用地回复（"the task is done"）、`max_turns`、`max_cost_usd`、classifier refusal、context overflow。没有 plan mode、没有 todo、没有 sub-agent——按仓库规则这些都被禁止。

**pi**（hello-pi 03 篇）：

**双层循环**：有状态的 `Agent` 类（`prompt()/continue()/steer()/followUp()/abort()`）包着无状态的 `runAgentLoop`。每轮经过 `prepareNextTurn → prepareRequest → streamAssistantResponse → executeToolCalls → finishTurn` 钩子链；`steer` 在轮间注入不打断执行中的工具；`declareToolChanges` 增量声明工具集。截断响应（`stopReason==="length"`）里未完成的工具调用全部判失败。

**DSH**（hello-dsh 06 篇）：

**turn/step 两级**：外层 `kick()` 的 `while (await this.turn())`，`turn()` 内逐 step；step = 一次模型请求 + 其工具调用。四种输入通道（followup/steer/inject/send）。**主循环本身是插件**（`agent-loop` 在必检服务清单里，但可被 patch 整体替换）。流式记账两层：实时层 `agent/assistant-stream` 供 UI，持久层一次落账。

对照要点：

| 维度 | FreeHand | pi | DSH |
|---|---|---|---|
| 循环结构 | 单层 while，无状态钩子 | 双层：Agent API / 底层循环 | turn/step 两级，循环是插件 |
| mid-turn 干预 | 模型编辑 transcript（bash 写文件）+ 人在 UI 编辑 | `steer` API 轮间注入 | followup/steer/inject/send 四通道 |
| 工具执行 | 顺序，单工具 | 顺序/并行按工具声明 | 并行执行、按模型顺序提交 |
| 结束条件 | 模型自报完成 / max_turns / max_cost_usd | 模型 stop reason | 同左 + 循环插件可自定义 |

三者的共同底牌是"**不带工具调用的回复即结束**"，差异在**谁能在运行中改写对话本身**：FreeHand 把这个权力直接交给模型（见 § 4），pi 交给扩展钩子，DSH 交给 waterfall 上的插件。

---

## 3. 工具系统

**FreeHand：一个工具。** `tool_specs`（`agent.py:273`）只注册 `bash`（`bash -lc`，`start_new_session` 起进程组，超时 `killpg`）。模型可自设 `timeout_s`（1–86400 秒，默认 120）；长任务用 `nohup CMD > LOG 2>&1 &` 挂后台再回来读——工具描述里就这么教。输出超过 `tool_output_max_chars`（默认 40 000 字符）中间截断，全文落 `log/outputs/`。**MCP 不变成模型工具**：`freehand mcp tools/call` 是模型用 bash 调的命令，server 的工具 schema 直到模型主动 list 才进入上下文（`sources/FreeHand/src/freehand/mcp.py` 头部注释）。

**pi：8 个内建 + 四个来源。** 内建 `read|bash|powershell|edit|write|grep|find|ls`，分 coding 集（默认 `read,bash,edit,write`）与 read-only 集；`AgentTool` 契约带 TypeBox schema、`replay`、`executionMode`；五段执行链 + `ToolExposure` 五档可见性。第二来源：MCP、codemode、tool_search、扩展 `registerTool`（hello-pi 05 篇）。

**DSH：27 个工具，全部是服务。** `ctx.tools.register()` 返回 disposer，`schemas(scope?)` 按 agent 作用域出 schema；三段 waterfall（pre-execute 准入/审批 → execute → post-execute 结果变换）；另有 PTC 模式（`ctx.ptcRuntime` + `run_code` 工具），模型写代码调工具（hello-dsh 07 篇 § 7.9–7.17）。

这个维度上三家的分歧最大，且不可调和：

- FreeHand 的立场是**工具集本身就是替模型做的决定**——预设 `edit`/`grep` 意味着 harness 替模型假定了"改文件该怎么做"；它只给 `bash`，让模型用 shell 原语自己组合（配合 40 000 字符截断兜底）。
- pi 的立场是**最小够用集**：4 个默认工具覆盖 coding 主路径，MCP/搜索等按需由扩展供给。
- DSH 的立场是**完整默认面**：27 个工具开箱即用，但每个都能被 patch 替换或下线。

注意一个容易误读的数字：FreeHand "1 个工具"不等于"1 种能力"。它把工具面**从 harness 层挪到了 shell 层**——代价是每次能力调用都过一遍 `bash -lc`（无结构化 schema、无并行声明、结果只是文本），收益是模型可见面恒定且 harness 无需维护工具兼容性。

---

## 4. 上下文与记忆管理

这是三方血缘交汇的地方（见 § 12.1）。

**FreeHand：模型自管，文件即接口。** 系统提示（`sources/FreeHand/src/freehand/prompt.md`）直接告诉模型：

> "Your editable context is stored in {transcript_path}. The framework writes it after every turn. You can edit it to remove, shorten or reorganize anything; **if the file changes, your version is what gets sent next**."

实现上是 `load_transcript_if_edited`（`agent.py:1006`）：每圈读 `transcript.json` 比对 SHA，变了就采纳（mid-turn 的编辑会保留当前 turn 的新增项拼在后面）；API 拒绝编辑过的 transcript 时回滚 `transcript.last_good.json` 并提示模型。每轮后追加一行 meter：turn 号、上下文 tokens、累计 in/cached/out tokens、成本、耗时——**模型靠这行数据做自己的"压缩决策"**（删哪些、留哪些）。可选的自动压缩**默认关闭**（`compaction.DEFAULTS.enabled: False`），开启后即 pi-mono 的算法：threshold（默认模型窗口减 reserve 16 384）、保留最近 20 000 tokens 原文、摘要带固定 FORMAT（Goal/Constraints/Progress/…）；上下文溢出错误会触发一次强制压缩重试。

**pi：阈值触发的自动压缩，挂在请求路径上。** `_exceedsCompactionThreshold()` 比较 `estimateProjectedContextTokens`（3.5 字符/token 估算）与模型 `contextWindow`，分支旁支历史由 `branch-summarization.ts` 摘要；会话本身是 JSONL entry 树（每 entry 带 `id`/`parentId`，分支原地生长），`--resume/-c/-r` 支持树上导航恢复（hello-pi 04/10 篇）。**pi 默认替模型做压缩决定**——这正是 FreeHand 引用其代码却把默认值反转的原因。

**DSH：日志不动，只改表面。** 历史永远从 append-only 会话日志投影（`deriveMessages()` + 失效信号缓存）；压缩是 `surfaceOp: replace`——**日志一字节不动，只替换喂给模型的表面**；`CompactionEngine` 三个入口，三个 provider（LLM 摘要 / 工具结果裁剪 / 图片外置）；`spill` 把大输出外置存储（hello-dsh 06 篇 § 6.15–6.16、08 篇 § 8.32–8.38）。会话格式有版本化迁移链（`SESSION_FORMAT_VERSION = 4`，v0→v4）。

| 维度 | FreeHand | pi | DSH |
|---|---|---|---|
| 默认策略 | 模型自己编辑 transcript | 超阈值自动摘要 | 挂 `agent/pre-step` 自动压缩 |
| 真相来源 | `transcript.json`（模型可写） | JSONL entry 树 | append-only 日志（模型不可写） |
| 溢出兜底 | 溢出触发一次强制压缩后报 `context_full` | `isContextOverflow` 内置 25+ 条 provider 正则 | 溢出信号 → CompactionEngine |
| 谁决定留什么 | 模型（harness 只给 meter 数据） | harness（阈值 + 摘要 prompt） | harness（provider 组合） |

安全角度值得点出：FreeHand 的"模型可编辑自己的 transcript"意味着**模型可以删掉自己不喜欢的拒绝记录或用户指示**——FreeHand 的回答是这本来就是模型自己的上下文，人是最终审计者（transcript 全文落盘、可 HTML 导出）；DSH 则从架构上排除了这种可能（日志不可变）。这是"上下文归谁"的两种产权观。

---

## 5. 提示词与模型可见面

**FreeHand**：一个 `prompt.md`，约 200 词，纯描述性——告诉模型框架是什么（"one loop that sends this conversation to you, executes the tools you call, and appends their results"）、transcript 可编辑、meter 每轮可见、不带工具调用即结束任务。**没有规则、没有工作流指示**。项目上下文仍会进首条消息：`context_block()`（`sources/FreeHand/src/freehand/session.py:1046`）把 environment、用户级/项目级 `AGENTS.md`（沿祖先目录，仅受信目录）、skills 清单（只有 name/description，懒加载）、MCP server 名单装进 `<context>` 块。模型起步可见约 0.35K tokens + 1 个工具。

**pi**：`buildSystemPromptSections()` 分节组装（preamble/tools/rules/docs/addendum/project_context/skills/cwd），每节 XML 标签包裹；扩展注入带命名空间的结构化节；`diffSystemPromptSections()` 只重发变化节以保住 prompt 缓存；AGENTS.md 沿祖先向上收集且**不受 trust 门控**（hello-pi 11 篇）。

**DSH**：`ctx.systemPrompt` 四类注册——section（静态排序）、context（动态快照）、toolProvider、variable（`{{name}}` 插值）；构造期注册 harness identity（order -100）与 persona（order 0）；`complete` 独占节可整体接管；工具 schema 本身是 system prompt 的一部分（hello-dsh 07 篇 § 7.18–7.27）。

三家的 AGENTS.md 处理是个有意思的对照：FreeHand **trust-gate 项目 AGENTS.md**（不受信目录不加载），pi **不 gate**（无论信任与否都加载），DSH 由 `agent-instructions` context 包以插件形式注入。信任模型 vs 信任目录 vs 信任插件链——同一个文件在三个框架里有三种准入语义。

---

## 6. 扩展机制

**FreeHand：模型侧无扩展面，人侧有配置面。** 这是三家中唯一**没有插件/扩展 API** 的。模型侧的"扩展"全部降级为数据：skills（人自己的 + 受信仓库的 `.agents/skills`/`.freehand/skills`，模型自己 read）、MCP（bash 命令，不是工具）。人侧的可配置点：`pre_bash`/`post_bash` hook（`tool_bash` 里调用，可拒绝命令）、`shell_environment_policy`、压缩开关。FreeHand 的立场是扩展点本身就是"替模型决定"的入口，所以不设。

**pi：ExtensionAPI 即产品。** 扩展 = default export 工厂函数，jiti 加载本地 TS 免编译；`extensions/types.ts` 2 273 行、40 余种事件（带返回值的事件即审批门）；可注册工具/命令/自定义 flag/UI 组件；官方 `examples/extensions/` 约 80 个；四个内建扩展（llama.cpp、codemode、tool-search、mcp），后三个 `replaceable: true` 可被第三方同名整体替换（hello-pi 06/13/14 篇）。

**DSH：cordis 可逆插件 + seam 三角色。** 一切注册返回 disposer，插件卸载自动回收；seam = Definition（契约）/ Provider（实现）/ Consumer 三角色，"一个角色不构成 seam"；换 provider 即换产品形态——`fs`+`subprocess` 两个 provider 换成 `*-ssh` 就把 Bash/PTY/LSP 整体搬到远端（hello-dsh 03 篇）。

放在一起看：**pi 把扩展点开给生态，DSH 把扩展点开给产品形态，FreeHand 不设扩展点**。pi 的扩展改变一次会话的行为；DSH 的插件改变整个 harness 的形态（profile 级）；FreeHand 的"改变"只发生在模型运行时的自由裁量里。

---

## 7. 模型接入（Provider 层）

| | FreeHand | pi | DSH |
|---|---|---|---|
| 抽象 | 三种 provider 实现：`openai-responses`（默认，gpt-6-astra）/ `anthropic` / `openai-chat`（`sources/FreeHand/src/freehand/runtime/providers.py`） | `pi-ai` 统一 API：约 **43 家 provider**，按 API 协议分派而非厂商 | `LlmAdapter` 抽象基类，**唯一必需方法 `stream()`**；`llm/stream` 是可计量/录制/改写的 waterfall |
| 额外接入面 | 服务预设：ChatGPT 登录、Copilot、Bedrock×2、Azure×2、Vertex×2、任意 OpenAI 兼容端点、LiteLLM 网关（`accounts` 前缀路由） | 自动模型发现、`applyAuth`、阶梯计费 `calculateCost` | 官方 provider 仅 3 个：`llm-deepseek`、`llm-pi-ai`、`llm-replay` |
| 换模型风险处理 | 换模型后加密 reasoning 校验失败 → 自动剥离 reasoning items 继续跑（`agent.py:1754`） | `transform-messages.ts` 保证跨 provider 换模型的 transcript 安全 | `ModelSelection` 持久 per-session 投影，四级解析 |

`llm-pi-ai` 值得单独强调：**DSH 官方把 pi 的 LLM 层当作自己的一个 adapter**——pi 的模型接入层小到、稳到可以被另一个 harness 整体复用。FreeHand 走的是反路线：不抽象 provider，只做三个具体实现，因为 provider 面越窄，`runtime/` 越容易保持零依赖。

## 8. 执行环境与安全模型

三家的安全立场差异比功能差异更根本：

| | FreeHand | pi | DSH |
|---|---|---|---|
| 沙箱 | **无**。"Freehand has no sandbox: the model's commands run with your permissions and nothing asks first."（README） | bash 不沙箱；codemode 在 QuickJS 沙箱执行模型写的 JS；Gondolin 扩展可把工具放进 micro-VM | Linux `landlock-run`（自限后 exec 的 C 跳板）+ `flock`；Windows ACL（2 194 行）；`SandboxProvider.confine()` 必须**返回 enforcing argv 或 fail closed** |
| 审批 | **无审批提示**；唯一闸门是人配置的 `pre_bash` hook | **无内建权限系统**，以 OS 用户全权限执行 | permission-presets 静态规则 → `user-approval` 人工确认；`ask` 无人认领即 deny |
| 不可信内容 | trust gate：不受信目录的 AGENTS.md/skills 不进上下文；web 界面只听 127.0.0.1 + token | trust gate 覆盖 `.pi/` 资源，但 AGENTS.md 不 gate；生命周期脚本 allowlist | fail-closed 是全仓工程态度：沙箱不可用即不执行、审批无人认领即拒绝（hello-dsh 08 篇 § 8.17–8.23） |
| 拒绝处理 | classifier refusal → 整轮丢弃、不重试、不换模型（`handle_refusal`，`agent.py:974`） | — | — |

FreeHand 把边界画在**进程外**：你要么整个跑在容器/VM 里（`docs/container.md`），要么接受模型 = 你自己。DSH 把边界画在**每次执行内**（landlock + 审批）。pi 居中：不拦常规命令，但给"模型写的代码"单独配了沙箱（codemode）。这同样是"harness 该替谁决定"的延伸：FreeHand 认为审批提示是在替模型做决定（也在替人做信任决定），DSH 认为审批本身就是 harness 的核心职责。

---

## 9. 韧性与崩溃恢复

**FreeHand** 的韧性全部围绕"**transcript 是唯一状态**"设计（`agent.py` run_turn 异常分支）：

- 进程死在工具调用中 → `repair_tool_pairs` 给无结果的 tool call 补错误结果，下一请求合法；
- 模型连续 3 次空回复 → 报错停（不往上下文里塞空 assistant turn）；
- API 拒绝编辑过的 transcript → 回滚 `transcript.last_good.json`（"last good"只在 API 接受后才落）；
- 图片被拒 → 剥离全部图片 part 继续（"a rejected image part poisons every later request"）；
- 网络断流 → `unbounded_connection_retries` 无限等（流 5 次/传输层，请求 4 次，300 s idle 重连）；
- 会话级 `session.lock`（flock）防两个进程写坏一个会话，终端和浏览器可共享同一会话（`sync()` 采纳另一个进程的落盘）。

**pi**：截断响应的工具调用判失败、`isContextOverflow` 按 provider 适配错误识别、durable 层（experimental）带 `GenerationTask` 检查点状态机。**DSH**：append-only 日志 + 格式版本迁移链 + checkpoint policy，`agent/created` 四种 resume source 之一（hello-dsh 06 篇）。

对照：FreeHand 的恢复语义是"**修 transcript 让下一发能打出去**"，DSH 是"**日志永远完整，投影可重建**"，pi 是"**entry 树上任何一点都可续跑**"。FreeHand 因为 transcript 模型可编辑，多了两家没有的恢复分支：要区分"编辑坏了"与"传输坏了"。

---

## 10. 人机界面与产品面

| | FreeHand | pi | DSH |
|---|---|---|---|
| 终端 | prompt_toolkit + rich TUI（`tui.py`/`ui.py`） | `pi-tui` 差分渲染库（CSI 同步输出、16ms 节流） | `dsh` CLI，React/Vite web 前端，Electron desktop |
| 浏览器/桌面 | `freehand web`（stdlib + 纯 JS，无构建步骤，127.0.0.1+token）+ Electron 壳（**不含 agent 代码**，共享会话） | RPC 模式 30 余条命令帧 + experimental CBOR 远程栈 | web/desktop 均为 `apps/` 产品，UI 能力也是 cordis 插件（`ui-*` 包） |
| 人→模型 | steering（运行中追加指示）、`/undo`（**每 turn 一个 git 快照**：私有仓库在 `~/.freehand/snapshots/`，借用项目对象存储 alternates，1MB/文件上限） | 扩展命令、自定义 flag | `command-*` 通道（不经模型 turn）、`tool-ask-user`（模型→人） |
| 无头模式 | `freehand -p`（活动走 stderr，摘要走 stdout） | print/JSON 模式（stdin 非 TTY 自动生效） | headless profile + headless-runner 必检服务 |

FreeHand 的一个结构性选择：**模型面极小、人面极全**（per-turn undo、成本/上下文显示、HTML 导出、多界面共享会话）。它把工程投入放在"人如何观察和纠正模型"上，而不是"如何约束模型"。`/undo` 的快照实现（`sources/FreeHand/src/freehand/snapshots.py`）是三家中唯一内建的文件级回滚——DSH 靠 git 本身，pi 不提供。

---

## 11. 全维度对照总表

| 维度 | FreeHand v0.1.3 | pi v1.1.0 | DSH 0.2.2-rc.3 |
|---|---|---|---|
| 定位 | 决定权归模型的最小 harness | 最小可扩展 harness | 一切皆插件的 harness 平台 |
| 语言/体量 | Python，~20.5k 行 | TS，14 包 monorepo | TS，379 包，~146 万行 |
| 工具 | 1（`bash`） | 8 内建 + 扩展 | 27（全为服务）+ PTC |
| 上下文默认 | 模型编辑 transcript.json | 阈值自动压缩 | 日志投影 + surfaceOp 压缩 |
| 自动压缩 | 可选，默认关（**代码源自 pi-mono**） | 默认开 | 默认开，三 provider |
| system prompt | ~200 词纯描述 | 分节组装，扩展注入 | 四类注册，可独占接管 |
| 扩展 | 无 API（skills/MCP 降级为数据；hook 供人） | ExtensionAPI，40+ 事件 | cordis 可逆插件 + seam |
| Provider | 3 实现 + 服务预设 | pi-ai，~43 家 | `stream()` 单方法 + `llm-pi-ai` |
| 沙箱 | 无 | 无（codemode 除外） | landlock，fail-closed |
| 审批 | 无（`pre_bash` hook 例外） | 无内建 | 预设规则 + 人工确认 |
| 会话真相 | transcript.json（模型可写） | JSONL entry 树 | append-only 日志 v4 |
| 无头/远程 | `-p`；web 共享会话 | `-p` print/JSON；RPC | headless profile；SSH 执行世界 |
| 审计 | meter 状态行、journal、HTML 导出 | entry 树导出 | "Model-visible means logged" |

---

## 12. 血缘与交叉验证

### 12.1 FreeHand ← pi-mono：唯一被保留的"harness 决定"

FreeHand 全盘拒绝 harness 替模型决定，唯一的例外是可选自动压缩——而它的实现**逐文件改编自 pi-mono**：`sources/FreeHand/src/freehand/runtime/compaction.py` 头部注明来源为 `packages/coding-agent/src/core/compaction/compaction.ts` 与 `utils.ts` 等（MIT，Copyright (c) 2026 Earendil Inc.，即 pi 作者公司）。参数族也一致：`reserve_tokens: 16384`、`keep_recent_tokens: 20000` 对应 pi durable 压缩的 `reserveTokens: 16384`。差异只在默认值方向：pi 默认开，FreeHand 默认关（`enabled: False`）。也就是说，**FreeHand 承认"阈值压缩"是它能接受的唯一 harness 决定，且这个决定的原作者就是 pi**。

### 12.2 DSH ← pi-ai：模型接入层的复用

DSH 官方 provider 清单里的 `llm-pi-ai` 直接把 pi 的统一 LLM 层当作一个 adapter 实现（hello-dsh 07 篇 § 7.4）。加上 § 12.1，三个工程构成一个有向复用图：**FreeHand 借 pi 的上下文机制，DSH 借 pi 的模型接入层**——pi 的"最小公共层"位置不是口号，是两家同行的工程事实。

### 12.3 FreeHand 论文的横向主张（上游声明，未在本仓库复测）

FreeHand 论文（arXiv:2612.02442）与 README 主张：在 5 个 benchmark × 3 个前沿模型家族共 11 个设定里，FreeHand 对第一方 harness（Codex/Claude Code/Gemini CLI）**每个设定都得分最高、成本最低**，也胜过 OpenCode、pi、DeepSeek Harness 与 mini-swe-agent；同机同端点重跑时其他 harness 慢 17–62%。但同一份 README 明确给出反向结论：换低阶模型（GPT-6 Sol、Claude Sonnet 5.5、DeepSeek V4.1 Flash）后第一方 harness 反超。⚠️ 这些是 **FreeHand 自己的实验设定与数字**，本仓库未复测；引用时应注明出处，且注意 pi/DSH 是以其**各自默认配置**参赛的——DSH 的沙箱/审批默认面、pi 的默认压缩，在评测口径里是否算"负担"取决于设定，这正是本文 § 3/§ 4/§ 8 差异的延续。

### 12.4 读者指引

- 想看"模型自管上下文"的完整实现：读 `sources/FreeHand/src/freehand/runtime/agent.py` 的 `load_transcript_if_edited` 与 `run_turn`。
- 想看 pi 侧压缩与扩展：[hello-pi/04-state-session-memory.md](hello-pi/04-state-session-memory.md)、[hello-pi/06-extension-mcp.md](hello-pi/06-extension-mcp.md)。
- 想看 DSH 侧 seam 与执行世界：[hello-dsh/03-capability-seams-and-services.md](hello-dsh/03-capability-seams-and-services.md)、[hello-dsh/08-execution-services.md](hello-dsh/08-execution-services.md)。

---

## 参考文件

**FreeHand（本次逐文件复核）**

- `sources/FreeHand/src/freehand/runtime/agent.py`（循环、`tool_specs`、`tool_bash`、`load_transcript_if_edited`、`handle_refusal`、`status_line`、`run_turn`）
- `sources/FreeHand/src/freehand/runtime/compaction.py`（pi-mono 改编头部、DEFAULTS、FORMAT）
- `sources/FreeHand/src/freehand/runtime/providers.py`（三种 provider 实现）
- `sources/FreeHand/src/freehand/prompt.md`、`sources/FreeHand/src/freehand/session.py`（`context_block`、trust、skills）
- `sources/FreeHand/src/freehand/mcp.py`（MCP 不成为模型工具）、`sources/FreeHand/src/freehand/snapshots.py`（/undo 快照）
- `sources/FreeHand/AGENTS.md`、`sources/FreeHand/docs/security.md`、`sources/FreeHand/docs/config.md`

**pi（引用本仓库分析）**

- [hello-pi/01-architecture.md](hello-pi/01-architecture.md)、[03-agent-loop.md](hello-pi/03-agent-loop.md)、[05-tool-system.md](hello-pi/05-tool-system.md)
- [hello-pi/04-state-session-memory.md](hello-pi/04-state-session-memory.md)、[10-session-resume.md](hello-pi/10-session-resume.md)、[11-prompt-system.md](hello-pi/11-prompt-system.md)
- [hello-pi/06-extension-mcp.md](hello-pi/06-extension-mcp.md)、[07-error-security.md](hello-pi/07-error-security.md)

**DSH（引用本仓库分析）**

- [hello-dsh/01-overview.md](hello-dsh/01-overview.md)、[03-capability-seams-and-services.md](hello-dsh/03-capability-seams-and-services.md)
- [hello-dsh/06-agent-loop-and-session-log.md](hello-dsh/06-agent-loop-and-session-log.md)、[07-request-pipeline-llm-tools-and-prompts.md](hello-dsh/07-request-pipeline-llm-tools-and-prompts.md)
- [hello-dsh/08-execution-services.md](hello-dsh/08-execution-services.md)、[hello-dsh/12-iota-cross-framework-comparison.md](hello-dsh/12-iota-cross-framework-comparison.md)
