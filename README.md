# AI-native 技术框架调研与蓝图

「开源 + 企业级 + 微服务 + 事件驱动（EDA）+ 对 AI 编程助手友好」的框架选型调研，与一份落地用的 **TypeScript AI-native 技术栈蓝图**。

> 用 Claude Code 的 `/survey` 多源调研流程产出；关键结论经 **GPT-5.5 跨模型异构终审**（多轮对辩），引用做过 URL 健康检查与抽样 claim 核实。

## 文档

| 文件 | 内容 |
|---|---|
| [AI友好企业级微服务EDA框架-完整报告.md](AI友好企业级微服务EDA框架-完整报告.md) | 框架选型完整报告：JVM / Node·TS / Go / .NET / Python 候选、对比矩阵、License 雷区、分场景推荐（含 GPT-5.5 异构终审历史） |
| [AI-native-TS技术栈蓝图.md](AI-native-TS技术栈蓝图.md) | TypeScript 默认栈蓝图：工具选型（已核实 2026-06 版本/license）、架构分层、agent-ready 项目模板、开源 ERP 集成、第一周落地清单 |
| [DECISIONS.md](DECISIONS.md) | 关键决策记录（ADR）：主力语言（已定）、默认后端主干（未拍板项） |

`.html` 为同名交互式单页版本（粘性目录 / Mermaid 图 / 可折叠），双击即开；`.m4a` 为报告音频概要。

## 一句话结论

先选语言（→ **TypeScript**），再按域选框架；**标准化「语言 + 约定 + Claude Code 反馈回路」而非框架**——框架可替换、ERP 走集成、异构件用事件拼。

---
🤖 用 [Claude Code](https://claude.com/claude-code) 生成
