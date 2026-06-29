# 决策记录（ADR / Architecture Decision Records）

> 本项目的关键技术决策与依据。用 Claude Code 的 `/survey` 流程产出，关键结论经 **GPT-5.5 跨模型异构评审**。

## ADR-001 · 主力开发语言 = TypeScript
- **状态**：✅ Accepted（2026-06-27）
- **背景**：在「开源 + 企业级 + 微服务 + EDA + 对 AI 编程助手友好」约束下，为"未来大部分软件"选主力语言。
- **决策**：**TypeScript**。
- **依据**：静态类型给 agent 免费可证伪反馈回路（PLDI 2025：类型约束使编译错误减半）；GitHub 最厚语料且 AI 生态正收敛到 TS（Octoverse 2025 TS 登顶）；成熟 LSP/工具链。详见 `AI-native-TS技术栈蓝图.md`。
- **后果**：AI/数据/ML 用 Python、前端 React/Vue、移动 Swift/Kotlin，均经事件/API 接入，不强塞 TS。

## ADR-002 · 默认后端主干：NestJS vs Encore.ts
- **状态**：🔖 **Undecided（记录待定，未拍板）**（2026-06-27）
- **背景**：TS 后端主干二选一；经 **GPT-5.5 异构 2 轮对辩**。
- **对辩结论（双方收敛的事实）**：
  1. Encore 平台 lock-in **有界**——实测 ~1% 代码 Encore-specific、`encore build docker` 可自托管、parser/compiler/runtime 开源（官方 migrate-away 文档证实）。
  2. NestJS 生态优势**对本项目被中和**——栈已用 Drizzle/Zod/tRPC/Temporal，传统 Nest 生态红利大半用不上。
  3. "框架自带 agent 上下文 > 语料体量"决定真实 AI 命中率——**机制合理但证据未坐实**：唯一支撑是 Encore 自家 N=3 小 benchmark（且"36/36 vs 30/36"数字不在可复跑 repo、只在营销博客）；"语料有利"侧有独立证据（Octoverse / Multi-SWE-bench）。
  4. **默认选谁 = 用户价值判断**——两个模型都不再单方面判定（GPT-5.5 Round 2 明确让步、同意交用户裁决）。
- **各自最强场景**：
  - **Encore.ts**：solo / greenfield / AI-heavy / 接受有界平台引力，换最少样板 + 框架自带 MCP/LLM 指令。
  - **NestJS**：团队协作 / 招聘交接 / 传统企业生态 / 已有 Nest 经验 / 要零平台引力、自建 agent 上下文。
- **当前倾向**：用户暂倾向 **NestJS（更稳）**，但**明确未最终拍板**（"先不判断，记录下来"）。
- **下一步（决策方法，贴合"证明而非声称"）**：用 Encore 的可复跑 benchmark（`encoredev/ai-backend-benchmark`，~$20）跑自己的代表任务，或各起一个真实服务对比 pass率 / turns-to-green / token，让数据 + 平台引力容忍度定。
