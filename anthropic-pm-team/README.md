# Case 02 · Anthropic 产品团队精读

> Lenny's Podcast 访谈 **Cat Wu（Anthropic Head of Product, Claude Code）** 的中文精读。
> 把图片版的"播客笔记目录"展开成完整的机制说明书——不是金句合集，是组织运营的拆解。

## 为什么收进这个仓库

这个仓库的主线是 **AI-native 设计案例**，前一个案例（微信读书 Skill）拆的是"产品形态"，
这个案例拆的是"产品组织"——Anthropic 这种一周一发的节奏到底靠什么机制跑起来。
对于做 AI 产品的 PM 和工程师，这两个视角是配对的：**形态需要被组织撑住**。

## 报告 PDF

- [Anthropic 产品团队精读 v1.0.pdf](./report/Anthropic%20%E4%BA%A7%E5%93%81%E5%9B%A2%E9%98%9F%E7%BB%8F%E8%AF%BB%20v1.0.pdf) — 橙皮书风，约 18 页
- [源 HTML（可改可重渲染）](./report/source.html)

## 6 章纲要

| # | 章节 | 一句话 |
|---|------|--------|
| 0 | 译者序 | 3 条最反直觉的发现：PM 不再翻译需求 / PRD 没了但指标通晒变铁律 / 最稀缺的是有产品品味的工程师 |
| 1 | Anthropic 的 PM 角色 | Boris 定 3-6 个月 vision，Cat 拆路径；职责留模糊地带，认知不留模糊地带 |
| 2 | PM 岗位需要什么思维 | Moving fast / 快速上线机制 / 上下游协作框架——三种思维自我强化 |
| 3 | PM 还写 PRD 吗 | 不写。替代物是"**指标驱动 + 统一认知**"——团队原则让每个人能自主决策 |
| 4 | 为什么能迭代这么快 | mythos 是加速器，发动机是上线流程极简（从想法到上线一天内） |
| 5 | PM team 组织形式 | 5 个 sub-team：research / CDP / claude code / enterprise / growth |
| 6 | 未来需要更少还是更多 PM | "招有产品品味的工程师，放手让他们干"；第一性原理 + 产品品味 |

## 最核心的两句话

> **职责留模糊地带的前提，是认知没有模糊地带。**

> **Product taste comes from reps, not resume.**

## 原始资料

| 类型 | 链接 |
|---|---|
| 播客原文 | [How Anthropic's product team moves faster than anyone else — Cat Wu](https://www.lennysnewsletter.com/p/how-anthropics-product-team-moves) |
| 视频版 | [YouTube · Lenny's Podcast](https://www.youtube.com/watch?v=PplmzlgE0kg) |
| 相关播客 | [Head of Growth (Anthropic) · Amol Avasare](https.lennysnewsletter.com/p/anthropics-1b-to-19b-growth-run) |
| 中文整理参考 | [zhangferry: Anthropic 产品团队为何快过所有人](https://zhangferry.com/cat-woo-claude-code-pm-anthropic/) · [36氪: 从 6 个月到 1 天](https://www.36kr.com/p/3784361479166978) |
| 英文延伸 | [Aakash Gupta: Anthropic PMs don't write PRDs](https://aakashgupta.medium.com/anthropic-pms-dont-write-prds-they-build-the-first-version-themselves-it-s-working-2dd749420870) |

## 自己重新渲染 PDF

```bash
weasyprint anthropic-pm-team/report/source.html out.pdf
```

字体需要本机有 `PingFang SC`（macOS 自带）。

---

← 回到 [仓库主页](../README.md)
