# Case 01 · 微信读书 Skill

> 一个**以 LLM 为目标客户端**的官方 native skill。从产品定位、能力分层、设计取舍，到工程实现的端到端调用链路，做完整拆解。

## TL;DR

微信读书 skill 不是一个 SDK，是一个**为 LLM 优化的 protocol**——所有规范都用自然语言写，所有契约都靠 LLM 自觉遵守，所有 token 都被精心预算。

它把一个原本"只能在自己 App 里消费"的内容产品，改造成了"可以在任何 AI 客户端里被自然语言驱动"的协议。对内容产品 PM 来说，这是一个关于 **AI 时代内容分发新形态** 的样本。

## 文件清单

| 文件 | 类型 | 体积 | 说明 |
|------|------|------|------|
| [📄 研究报告 v1.0.pdf](./report/微信读书%20Skill%20研究报告%20v1.0.pdf) | PDF | 1.0 MB | 18 页正式报告，封面/目录/7 章/附录 |
| [📝 体验设计案例.md](./微信读书%20Skill%20-%20体验设计案例.md) | Markdown | 20 KB | 同等内容的笔记版，GitHub 直接渲染 |
| [🎨 调用链路.canvas](./微信读书%20Skill%20调用链路.canvas) | Obsidian Canvas | 7 KB | 交互式可视化端到端调用链路 |
| [🔧 source.html](./report/source.html) | HTML | 50 KB | PDF 的源文件，可改后重新渲染 |

## 报告结构

**Part 1 · 产品视角**
- 问题定义：用户要的不是 API，是让 LLM 看懂自己的阅读
- 能力分层：以书 vs 以人 × 公开 vs 私人 的二维矩阵
- 5 个被低估的设计取舍：gateway 路由 / 字段裁剪 / 版本契约 / 反 hallucination / 深度链接闭环
- 北极星、商业飞轮、风险盘点、7 维评分

**Part 2 · 工程视角**
- 物理结构：SKILL.md + 8 个能力子文档（Progressive Disclosure 模式）
- 完整 8 段端到端调用链路（含流程图）
- Gateway 的"逆向 OpenAPI"设计
- 反 hallucination 的三大工程化设计
- Token 经济学：每一跳的成本

**Part 3 · 可复用法则**
- 6 条范式转移：传统 API → LLM-native API
- 6 维 Skill 评分表
- Tool vs Skill 决策树
- 新 Skill 设计 10 项 checklist

## 核心 Takeaway

> 当 API 的"客户端"从开发者变成 LLM，几乎所有设计原则都要重写。
>
> - 路由：RESTful → 单 gateway + body 路由
> - 字段：一次返尽 → 服务端裁剪省 context
> - 文档：给开发者读 → 嵌入 schema 让 LLM 读
> - 错误防御：类型检查 → few-shot 错误示例
> - 版本：客户端自主升级 → 服务端反向 OTA
> - 自描述：OpenAPI/Swagger → 反查接口 + 自然语言规范

## 适合谁看

- **内容产品 PM**：看清 AI 时代内容分发的新形态
- **AI 产品 PM**：学到面向 LLM 设计 API 的反直觉法则
- **Skill 开发者**：掌握一套可复用的实现范式
- **架构师**：理解为什么 RESTful 在 LLM 场景下不再是默认选择

## 如何复用这份报告的视觉风格

PDF 用 [weasyprint](https://weasyprint.org/) 渲染，`source.html` 是单文件 HTML+内嵌 CSS，无外部依赖。

修改方式：
```bash
cp report/source.html /tmp/my-report.html
# 编辑 /tmp/my-report.html，替换封面/章节内容（保留所有 CSS class）
weasyprint /tmp/my-report.html ~/Desktop/my-report.pdf
```

风格特点：橙色调（#E85D04 / #FF6B35 渐变）+ 卡片式 callout + 黑底白字表头 + page-break 控制。完整设计 token 见 `source.html` 头部 `:root` CSS 变量段。

## 引用

如果你引用这份案例，建议格式：

> 微信读书 Skill 产品与工程拆解（2026）, Agent Skill Case Studies · libaoming.  
> https://github.com/libaoming/agent-skill-case-studies/tree/main/weread

---

← [返回案例库首页](../README.md)
