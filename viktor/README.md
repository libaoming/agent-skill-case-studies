# Case 04 · Viktor — 嵌入 Slack/Teams 的 AI Coworker

> 一份 **投资备忘录（BP）级** 的产品尽调：拆解 Viktor 为什么能 10 周做到 $15M ARR、2,000+ 组织付费，并拿下波兰科技史上最大 A 轮（$75M，Accel 领投）。
> 不是融资新闻复述，是把它的产品护城河、单位经济、增长引擎、竞争卡位逐层拆开，给出 Bull/Bear 判断。

## 为什么收进这个仓库

前面的案例拆「产品形态」（微信读书 Skill）与「产品组织」（Anthropic）。这个案例拆的是**产品 × 商业**——一个执行型 AI 员工如何把产品形态、商业模式、增长方法论三件事同时跑通。

对做 AI 产品的 PM / 创业者，最值得带走的是它的增长框架 **Marketing as a Trading Book**：把营销当一本量化交易账本来管（渠道=策略、预算=仓位、负责人=交易员），用边际 ROI、Capacity、Alpha vs Beta 做决策——这是当下 AI 产品讨论里少见被讲透的角度。

## 报告 PDF

- [Viktor 投资备忘录 v1.0.pdf](./report/Viktor%20%E6%8A%95%E8%B5%84%E5%A4%87%E5%BF%98%E5%BD%95%20v1.0.pdf) — 橙皮书风，18 页
- [源 HTML（可改可重渲染）](./report/source.html)

## 9 章纲要

| # | 章节 | 一句话 |
|---|------|--------|
| 1 | 执行摘要与投资判断 | 4 个核心数据 + Bull/Bear 对照；卡「Team-Focused AI 员工」蓝海 |
| 2 | 公司、团队与融资 | Meta 出身华沙+慕尼黑双城；前身 JaceAI；Slack 联创等天使背书的含义 |
| 3 | 市场机会 | Accel「AI 三波」框架；TAM 对标协作软件品类、可达数百亿美金 |
| 4 | 产品与技术护城河 | 云端沙箱「写代码干活」是代差根源；护城河四问评分 |
| 5 | 商业模式与单位经济 | PLG 启动 + SLG 收钱 + 按用量计费；LTV/CAC ~1→10x |
| 6 | 增长引擎 | **Marketing as a Trading Book** 五条反直觉推论 |
| 7 | 竞争格局 | 10 家竞品矩阵 + 四象限卡位（Glean/Lindy/Manus/Devin/Copilot…） |
| 8 | 风险与未解问题 | 7 条尽调红旗：平台依赖 / 模型厂商降维 / 估值留白 |
| 9 | 对垂直场景 Agent 创业者的启发 | 5 点可迁移方法 + 对纯外呼 Agent 的降维预警 |

## 最核心的三句话

> **Not a tool, a hire.** —— 卖的是一个雇员，不是一个工具。

> **Iterate, not Pivot.** —— 方向不变、版本接版本跑到某个版本爆；增长曲线的「突然」是前一个产品憋出来的基础设施在复利。

> **渠道是策略，预算是仓位，渠道负责人是交易员。** —— 关注边际 ROI 而非平均 ROI，养一批小而高回报的渠道不停轮换。

## 原始资料

| 类型 | 链接 |
|---|---|
| 中文拆解 | [我思锅我在（转随机小分队）](https://mp.weixin.qq.com/s/CJMPiBuozj801R4R_-Q90Q) |
| 独家报道 | [Fortune: AI startup Viktor raises $75 million](https://fortune.com/2026/05/19/viktor-ai-startup-raises-75-million-for-virtual-coworker-exclusive/) |
| 投资逻辑 | [Accel: Welcome, Viktor](https://www.accel.com/news/welcome-viktor-the-ai-coworker-for-the-modern-workplace) |
| 融资细节 | [EU-Startups](https://www.eu-startups.com/2026/05/ai-coworker-startup-viktor-raises-e64-7-million-series-a-after-hitting-e12-9-million-revenue-run-rate-within-10-weeks-of-launch/) · [TechFundingNews](https://techfundingnews.com/former-meta-engineers-secure-75m-for-viktor-an-ai-co-worker-built-for-slack-and-teams/) |
| 产品官网 | [viktor.com/product](https://viktor.com/product) |
| 创始人发声 | [@frydwia on X](https://x.com/frydwia/status/2059045647634858329) |

## 自己重新渲染 PDF

```bash
weasyprint viktor/report/source.html out.pdf
```

字体需要本机有 `PingFang SC`（macOS 自带）。

> 注：本备忘录基于公开资料整理。$15M 为年化跑率（run-rate）非确认年收入，post-money 估值未披露，判断部分为分析观点而非投资建议。

---

← 回到 [仓库主页](../README.md)
