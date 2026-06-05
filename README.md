# Agent Skill & AI-Native Case Studies

> 一个面向产品经理与工程师的 **AI-native 案例库**——拆解已发布的 skill / 产品 / 组织机制，沉淀可复用的 AI 时代设计法则。

## 为什么有这个仓库

AI-native 时代有两类同样稀缺的样本：
1. **产品形态层面**：把传统能力改造成 LLM 可直接消费的 skill / API（如微信读书 Skill）
2. **产品组织层面**：在 LLM 把代码成本压低之后，PM / 工程团队如何重新分工与运作（如 Anthropic）

这个仓库同时做：**拆解 + 抽象 + 沉淀**——选有代表性的样本，做深度分析，提炼可迁移的法则与决策工具。

## 当前案例

| # | 案例 | 类型 | 主要看点 |
|---|------|------|---------|
| 01 | [微信读书 Skill](./weread/) | 产品形态 · 内容 App 的 AI 协议化改造 | LLM-native API 设计 / 反 hallucination 工程化 / 深度链接闭环 |
| 02 | [Anthropic 产品团队精读](./anthropic-pm-team/) | 产品组织 · Cat Wu 播客访谈拆解 | 指标驱动替代 PRD / 5 个 PM team 分工 / 有产品品味的工程师 |
| 03 | [Planning with Files](./planning-with-files/) | 产品形态 · Context Engineering 的 Skill 编码 | 双态 Hook 架构 / 注意力操控 / 安全演化 / 22K star 增长飞轮 |
| 04 | [Viktor · AI Coworker](./viktor/) | 产品 × 商业 · 嵌入 Slack/Teams 的 AI 员工 | BP 级尽调 / 云端沙箱护城河 / PLG→SLG 单位经济 / Marketing as a Trading Book |
| 05 | [对话框 → 工作台 · 范式迁移](./llm-chatbox-to-workspace/) | 产品趋势 · 四大厂同季度的同步迁移 | 5 个共享 DNA / 护城河迁移到分发与供给侧 / 为什么是 2026 上半年 |
| 06 | [Claude Cowork 拆解](./claude-cowork/) | 产品拆解 · Anthropic 的非技术版 Claude Code | 同底座双产品分野 / 可逆性监督模型 / 一个 Agent SDK 摊出两个市场 |

## 推荐阅读顺序

如果你是第一次接触：

1. 先看 [`weread/`](./weread/) 案例的 [研究报告 PDF](./weread/report/微信读书%20Skill%20研究报告%20v1.0.pdf)（约 18 页，25 分钟）
2. 再看 [主笔记 Markdown](./weread/微信读书%20Skill%20-%20体验设计案例.md)（在 GitHub 上直接渲染，可搜索引用）
3. 在 Obsidian 里打开 [Canvas 调用链路图](./weread/微信读书%20Skill%20调用链路.canvas) 看交互式视图

## 这个仓库里的内容形态

| 格式 | 用途 |
|---|---|
| `*.pdf` | 成品研究报告，适合分享、打印、离线阅读 |
| `*.md` | 工作笔记，GitHub 直接渲染，方便搜索与引用 |
| `*.canvas` | Obsidian Canvas，交互式可视化（需 Obsidian 打开） |
| `*.source.html` | PDF 的源文件，可 fork 改内容后用 `weasyprint` 重新渲染 |

## 自己生成 PDF

PDF 用 [weasyprint](https://weasyprint.org/) 渲染，单文件 HTML+CSS 模板，无外部依赖。

```bash
brew install weasyprint   # macOS
weasyprint weread/report/source.html out.pdf
```

视觉风格：橙色调 + 卡片式排版 + 大量留白，适合研究报告 / 白皮书 / 内部分享。

## 后续计划

按以下方向扩充更多案例：

**产品形态线**
- [ ] Notion API 作为 LLM-native skill 的设计
- [ ] Linear MCP server 拆解
- [ ] Vercel / Slack 等典型 SaaS 的 skill 对比
- [ ] 一份"如何从零设计 Skill"的实操指南

**产品组织线**
- [ ] Anthropic Growth Team · CASH 自动化增长实验机制
- [ ] OpenAI / Anthropic / xAI 三家产品组织对比
- [ ] AI-native 团队的"指标驱动 + 团队原则"落地手册

欢迎 PR 提交你拆解过的 skill 案例（参考 `weread/` 目录的组织方式）。

## 引用与协作

- 报告原创，使用 [CC BY 4.0](./LICENSE) 协议，**自由分享 / 修改 / 商用，仅需署名**
- 案例中涉及的第三方 skill（如微信读书）版权归原产品方，本仓库只做设计层面的研究与讨论
- 发现错误或想新增案例：欢迎开 Issue 或 PR

## 作者

[@libaoming](https://github.com/libaoming) · AI 产品经理 / 投资人  
本仓库内容与 [Claude Code](https://claude.com/claude-code) 协作完成。

---

> **核心观点**：Skill 不是新功能，是一种**新的产品形态**。当 API 的客户端从开发者变成 LLM，几乎所有设计原则都要重写。
