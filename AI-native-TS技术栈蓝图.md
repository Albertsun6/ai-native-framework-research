# AI-native TypeScript 技术栈蓝图（给"用 Claude Code 建大部分未来软件"的人）

> 决策已定：**主力语言 = TypeScript**。本蓝图把上两份报告（框架选型 + 语言/Claude Code 契合 + 开源 ERP）落到**具体工具 + 架构分层 + agent 工程化模板**。所有工具均核实到 **2026-06 当前版本与 license**（规避"AI 写过时 idiom"的版本漂移）。

## 一句话哲学（贯穿全篇）

**标准化「语言 + 约定 + Claude Code 反馈回路」，不要标准化「框架」。** 框架可替换、ERP 走集成、异构件用事件拼。这样你拿到 all-in-one 80% 的好处（一致性 / 复用 / AI 命中率高），不被任何单一框架绑死。

---

## 一、默认栈（2026 当前，已核实版本/license）

| 层 | **首选** | 备选 | License / 现状 | 为何对 AI 友好 |
|---|---|---|---|---|
| **运行时** | **Node.js LTS**（生产） | Bun 1.3（开发/构建提速） | OpenJS，30 月 LTS | 生态/APM/版本漂移风险最低；Bun 开发 + Node 生产 = 低风险 |
| **Monorepo** | **Turborepo + pnpm** | Nx（要强 codegen/约定脚手架时） | MIT，turbo v2.10 / nx v23（2026-06） | 单文件配置 + 远端缓存；Nx 的 generators + 内建 MCP 让 agent 复用脚手架 |
| **后端框架** | **NestJS**（长期主干） | **Encore.ts**（新建服务、要 infra-from-code） | NestJS MIT v11.1 / Encore.ts **MPL-2.0** v1.57 | NestJS 语料第一=Claude 最懂、零锁定、内建微服务传输；Encore 自带 **MCP + LLM 指令文件** |
| **ORM / DB** | **Drizzle** | Prisma 7 | Drizzle Apache-2.0 v0.45 | **无 codegen 步骤**（避免 type drift）、类型从 schema 直接推断、SQL-close 低魔法 |
| **校验 / 类型** | **Zod v4 + tRPC v11**（内部）；**ts-rest**（对外 REST 契约） | TypeBox（高吞吐/OpenAPI） | MIT；Zod v4 stable、tRPC v11 stable | 端到端类型安全 = agent 跨服务调用有编译期反馈 |
| **EDA / 持久执行** | **Temporal**（重型 Saga/长事务） | **Inngest**（serverless 轻量）/ Dapr Workflow | Temporal TS SDK **MIT** v1.18；⚠️ Inngest **引擎 SSPL**（SDK Apache） | workflow-as-code，把重试/补偿下沉 runtime，agent 不必手写状态机 |
| **消息底座** | **NATS / JetStream** 或 **Kafka** | Redis Streams | Apache-2.0 | 成熟 TS client；JetStream 轻量、Kafka 重生态 |
| **测试** | **Vitest** | Jest（仅遗留/超大 shard） | MIT | watch 重跑 ~0.3s = **快反馈回路**，agent 跑测试自纠最关键 |
| **跨切运行时** | **Dapr**（多语言 pub/sub+state+workflow） | — | Apache-2.0，CNCF 毕业 | 声明式 building-block，把 EDA 横切能力移出业务码 |

来源：[Encore](https://github.com/encoredev/encore) · [NestJS](https://github.com/nestjs/nest) · [Drizzle](https://github.com/drizzle-team/drizzle-orm) · [Zod](https://github.com/colinhacks/zod) · [Temporal TS](https://github.com/temporalio/sdk-typescript) · [Inngest](https://github.com/inngest/inngest) · [Vitest 2026 benchmark](https://www.sitepoint.com/vitest-vs-jest-2026-migration-benchmark/)

> **唯一剩下的真分叉 — NestJS vs Encore.ts**：
> - **NestJS**（默认）：语料最大（Claude 开箱命中率最高）、**零锁定**、生态最全、内建 Kafka/NATS/RabbitMQ/gRPC 传输——适合"所有未来软件"的**可移植长期主干**。代价：infra（DB/队列/部署）要自接。
> - **Encore.ts**：infra-from-code（DB/Pub-Sub/cron/secrets 声明即 provision）、**官方 ship MCP server + `ts_llm_instructions.txt` + 自动生成 Claude/Cursor 规则**——**AI-native DX 最高、样板最少**（agent 能犯错的地方最少）。代价：Encore 的模型/平台有引力（虽 MPL-2.0 可自托管/eject）。
> **建议**：长期主干用 **NestJS**；某个全新服务想体验"AI 帮你把基建也写了"时，拿 **Encore.ts** 起一个真实服务试 DX，再决定要不要扩大。
>
> **🔖 决策状态（2026-06-27，未拍板）**：经 GPT-5.5 异构 2 轮对辩，事实已辩清（lock-in 有界 / 生态优势对本项目中和 / AI 速度优势机制合理但未独立证实），默认主干**暂未最终拍板**——用户暂倾向 NestJS（更稳），待实测后定。完整对辩记录见 [DECISIONS.md](DECISIONS.md) · ADR-002。

---

## 二、架构分层（异构件用事件拼，不是一个框架通吃）

```mermaid
flowchart TD
    subgraph CORE["主栈 · TypeScript（你 90% 的软件）"]
        A[NestJS 服务 A]
        B[NestJS 服务 B]
        C[Encore.ts 新服务]
    end
    subgraph GLUE["集成层 · 语言无关"]
        BUS[(NATS/Kafka 事件总线)]
        T[Temporal / Dapr Workflow<br/>Saga·长事务·补偿]
    end
    subgraph SAT["卫星系统（不在主栈，走集成）"]
        ERP[ERPNext / Carbon<br/>开源 ERP]
        ML[Python<br/>AI/数据/ML]
        FE[前端 React/Vue · 移动 Swift/Kotlin]
    end
    A <--> BUS
    B <--> BUS
    C <--> BUS
    A --> T
    B --> T
    ERP -- webhook/事件 --> BUS
    ML -- 事件/REST --> BUS
    BUS --> ML
    FE -- tRPC/REST --> A
    BUS -- 事件 --> ERP
```

**原则**：
- **主栈（TS）承载业务/web/微服务**——同一语言、同一约定、同一 Claude Code 模板。
- **集成层（事件 + Temporal/Dapr）**把异构件松耦合拼起来。
- **卫星系统**（ERP、ML、前端、移动）**用各自最佳工具**，**通过事件/API 接入**，不强塞进 TS。

---

## 三、Agent-ready 项目模板（这才是真正的复利）

> 研究共识（Anthropic 官方 + Octoverse + Spotify）：**决定 Claude Code 表现的，是"反馈回路"，不是框架。** 把下面这套固化成模板，每个新仓库复用。

**1. 仓库布局（Turborepo + pnpm）**
```
repo/
├── AGENTS.md            # 单一真相:命令/架构/约定(所有 agent 通用)
├── CLAUDE.md            # 薄:引用 AGENTS.md + 仅放 Claude 专属(权限/MCP/子目录覆盖)
├── turbo.json           # typecheck / lint / test / build 任务图
├── pnpm-workspace.yaml
├── apps/                # 可部署服务(NestJS / Encore.ts)
├── packages/            # 共享:zod schema、事件契约、ts-rest 合约、ui
│   └── contracts/       # 跨服务事件 & API 类型(端到端类型安全的根)
└── .claude/
    └── settings.json    # hooks:改完自动 typecheck;允许的命令
```

**2. 硬反馈回路（agent 的 pass/fail 信号）**
- `turbo typecheck` → `tsc --noEmit`（强类型门禁，agent 写完当场暴露类型错）
- `turbo test` → **Vitest**（快、watch 自纠）
- `turbo lint` → ESLint + `eslint-plugin-deprecation`（**专治版本漂移**：AI 写已弃用 API 当场报）
- `.claude/settings.json` 里挂 **hook**：每次 Edit 后自动跑 typecheck（确定性强制，不靠 agent 自觉）

**3. MCP（少而强，<20k token）**
- **LSP-MCP**（如 [Serena](https://github.com/oraios/serena)）：给 Claude 符号级跨文件导航，monorepo 不迷路
- 数据库 MCP（只读 schema 内省，让 agent 懂你的表）
- 用 Encore.ts 时：它**自带 MCP server**，直接接

**4. AGENTS.md 该写什么**（无法从代码推断的）
- 怎么跑：`pnpm i && turbo dev` / 怎么测 / 怎么建
- 架构约定：服务边界、事件命名、错误处理风格
- **明确的"别做"**：别引入新依赖前先问、别改 `contracts/`（破坏跨服务契约）

来源：[Claude Code 官方最佳实践](https://www.anthropic.com/engineering/claude-code-best-practices) · [AGENTS.md 指南](https://www.morphllm.com/agents-md-guide)

---

## 四、开源 ERP：集成，别重写

**关键认知**：ERP 是**它自己的全栈框架**（Frappe/Odoo 有自己一整套约定）——采用 ERP = 采用它的框架，**不是**建在你的 NestJS 上。所以：**通过 webhook/事件把 ERP 接到你的事件总线，而不是用 TS 重写一个 ERP。**

| 选项 | 何时选 | 集成方式 |
|---|---|---|
| **ERPNext / Frappe**（Python, GPL-3, 真开源, ~36k★） | 要成熟、真开源、功能全 | 自动 REST + **webhook** → 推到你的 NATS/Kafka，主栈消费 |
| **Carbon**（TypeScript, AGPL, ~2.1k★，制造 MES/ERP） | 想要和 TS 主栈同语言、可读源码 | TS 同栈，事件经 Inngest/DB 订阅；但年轻/不完整、自托管难 |
| **自建轻 ERP 模块** | 需求很轻（就几个业务模块） | 直接在主栈（NestJS + Drizzle）建，别上整套 ERP |

⚠️ **避开**：Odoo Enterprise（open-core，AI 功能/Studio 都要付费 + XML 视图继承 AI 易翻车）、Axelor（BPMN low-code = AI 写代码的反面）。
来源：[ERPNext](https://github.com/frappe/erpnext) · [Odoo licenses](https://www.odoo.com/documentation/19.0/legal/licenses.html) · [Carbon](https://github.com/crbnos/carbon)

---

## 五、边界：什么**不该**塞进这套栈

| 域 | 用什么 | 为什么不强塞 TS |
|---|---|---|
| **AI / 数据 / ML** | **Python**（FastAPI/FastStream + PyTorch 等） | 语料 + 生态在 Python；经事件/REST 接入 |
| **前端 Web** | React / Vue（可与 NestJS 共享 TS 类型） | 同语言但不同关注点，独立演进 |
| **移动** | Swift / Kotlin（或 RN 复用 TS） | 原生体验；经 API 接入 |
| **重型流处理** | Kafka Streams / Flink | 专业流处理引擎 |
| **嵌入式 / 极致性能** | Rust / Go | 不是 TS 的战场 |

---

## 六、反模式与风险（盯紧）

- **❌ "一个框架锤所有钉子"**：金锤子陷阱 + 单点失败。框架会死/转商业（回看上份报告：Akka→BSL、MassTransit→商业）。→ 标准化语言+约定，让框架可换。
- **⚠️ 版本漂移**：AI 倾向写训练语料里的旧版本 idiom（[实证 25–38% 补全用弃用 API](https://arxiv.org/html/2406.09834v1)）。→ 锁版本、`eslint-plugin-deprecation`、通过 MCP 喂当前文档。
- **⚠️ Encore.ts 平台引力**：MPL-2.0 可自托管，但模型有黏性。→ 主干用 NestJS 保可移植，Encore 用在能接受的新服务。
- **⚠️ Inngest 引擎 license**：SDK Apache 但**引擎 SSPL**（3 年后转 Apache）。→ 要纯 OSS 自托管的 durable execution 用 **Temporal（MIT）**。
- **⚠️ Drizzle/Zod v4 etc. 仍在快速演进**：锁次版本、升级前看 changelog。

---

## 七、落地：第一周做什么

1. **建模板仓库**：Turborepo + pnpm，放好 `AGENTS.md` + 薄 `CLAUDE.md` + `turbo.json`(typecheck/lint/test) + `.claude/settings.json`(typecheck hook)。
2. **`packages/contracts/`**：用 Zod v4 定义第一批事件 & API 类型（端到端类型安全的根）。
3. **第一个服务**：NestJS + Drizzle + Vitest，跑通 `turbo typecheck lint test`，确认 Claude Code 能靠这套回路自纠。
4. **接事件总线**：起一个 NATS（docker），主栈发/收一条事件，验证 EDA 骨架。
5. **（可选）拿 Encore.ts 起第二个服务**，对比 infra-from-code 的 AI-native DX，再决定占比。
6. **ERP 决策**：若确需 ERP，起一个 ERPNext（docker），用 webhook 把一条业务事件推进你的总线——验证"集成而非重写"。

---

## 调研 Metadata

- **决策输入**：用户选定主力语言 = TypeScript（语言不限的前提下，TS 综合最优——见上份"语言/Claude Code 契合"研究：静态类型反馈回路 + 最厚语料 + AI 生态收敛）
- **工具核实**：全部到 2026-06 当前版本 + license（Node LTS / Turborepo 2.10 / Nx 23 / NestJS 11.1 / Encore.ts 1.57 MPL-2.0 / Drizzle 0.45 Apache / Zod v4 / tRPC v11 / Temporal TS 1.18 MIT / Inngest 引擎 SSPL·SDK Apache / Vitest）
- **置信度**：中高（工具版本/ license 一手 GitHub 核实；"NestJS vs Encore" 与 "Drizzle vs Prisma" 的优劣含取舍判断，非唯一正解）
- **未做异构终审**：本蓝图是基于已终审的上游报告的工程落地，未单独跑 Phase 6；如要我对"NestJS vs Encore.ts 默认选择"做一次 GPT-5.5 异构对辩可再说
- **相关产物**：[框架选型完整报告](AI友好企业级微服务EDA框架-完整报告.md)（上游，已含 GPT-5.5 异构终审）

### 主要来源
- 框架/语料：[NestJS](https://github.com/nestjs/nest) · [Encore](https://github.com/encoredev/encore) / [Encore.ts docs](https://encore.dev/docs/ts) · [Hono](https://github.com/honojs/hono)
- 数据/类型：[Drizzle](https://github.com/drizzle-team/drizzle-orm) · [Drizzle vs Prisma 2026](https://www.bytebase.com/blog/drizzle-vs-prisma/) · [Zod](https://github.com/colinhacks/zod) · [tRPC v11](https://trpc.io/blog/announcing-trpc-v11)
- EDA：[Temporal TS SDK](https://github.com/temporalio/sdk-typescript) · [Inngest](https://github.com/inngest/inngest)
- 工具链：[Turborepo](https://github.com/vercel/turborepo/releases) · [Nx](https://github.com/nrwl/nx) · [Vitest vs Jest 2026](https://www.sitepoint.com/vitest-vs-jest-2026-migration-benchmark/) · [运行时对比](https://daily.dev/blog/javascript-runtimes-bun-vs-node-js-vs-deno-comparison/)
- Agent 工程化：[Claude Code 最佳实践](https://www.anthropic.com/engineering/claude-code-best-practices) · [AGENTS.md 指南](https://www.morphllm.com/agents-md-guide) · [Serena LSP-MCP](https://github.com/oraios/serena)
- ERP：[ERPNext](https://github.com/frappe/erpnext) · [Odoo licenses](https://www.odoo.com/documentation/19.0/legal/licenses.html) · [Carbon](https://github.com/crbnos/carbon)
- 语言证据：[Multi-SWE-bench](https://multi-swe-bench.github.io/) · [Octoverse 2025 (TS#1)](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/) · [弃用 API 实证](https://arxiv.org/html/2406.09834v1)
