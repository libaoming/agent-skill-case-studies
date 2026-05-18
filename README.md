# Agent Skill Case Studies

> 一个面向产品经理与工程师的 **Agent Skill 设计案例库**——从已发布的 skill 反推产品决策与工程范式，沉淀可复用的 AI-native API 设计法则。

## 为什么有这个仓库

`Agent Skill` 是 LLM 时代的新产物——把一组 API 调用、业务规范、展示约定打包成 **LLM 可直接消费的能力包**。它和传统 API 的设计原则差别很大，但市面上系统化的拆解材料还很少。

这个仓库做三件事：

1. **拆解**：选有代表性的官方 skill，做产品 + 工程双视角的深度分析
2. **抽象**：从单个案例提炼出可迁移的设计法则与决策框架
3. **沉淀**：提供 PM 评估清单 / Tool vs Skill 决策树 / 6 维评分表等可立即使用的工具

## 当前案例

| # | 案例 | 类型 | 主要看点 |
|---|------|------|---------|
| 01 | [微信读书 Skill](./weread/) | 内容 App 的 AI 协议化改造 | LLM-native API 设计 / 反 hallucination 工程化 / 深度链接闭环 |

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

- [ ] Notion API 作为 LLM-native skill 的设计
- [ ] Linear MCP server 拆解
- [ ] Vercel / Slack 等典型 SaaS 的 skill 对比
- [ ] 一份"如何从零设计 Skill"的实操指南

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
