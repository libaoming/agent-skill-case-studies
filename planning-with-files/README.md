# Case 03: Planning with Files — Manus 式文件规划技能拆解

> **类型**：产品形态 · Context Engineering 方法论的 Skill 编码  
> **对象**：[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) v2.43.0  
> **数据**：22K+ Stars / 1,971 Forks / 17+ IDE / 6 语言 / 43 个版本（截至 2026-05-27）

## 一句话

把 Manus（Meta $2B 收购）的 Context Engineering 方法论打包成可安装的三文件工作流技能，用 Hooks 系统级强制 Agent 的规划纪律。

## 主要看点

| 维度 | 核心发现 |
|------|---------|
| **核心机制** | 三文件模式（task_plan / findings / progress）+ 5 个生命周期 Hooks |
| **双态架构** | 所有 Hooks 有文件存在性门控：无 plan 文件 → exit 0 零开销（休眠态）；创建 plan 后 → 全链路激活 |
| **注意力操控** | PreToolUse Hook 在每次 tool call 前注入 task_plan.md 前 30 行，系统性操控模型注意力分布 |
| **安全演化** | v2.21.0 发现 Hook 注入放大器漏洞 → v2.36.1 分隔符框架 → v2.37.0 SHA-256 Hash Attestation |
| **增长飞轮** | "$2B Manus 的秘密"叙事绑定 → 贡献者飞轮 → 17+ IDE 平台最大化 → 多语言扩展 |
| **评测** | Anthropic skill-creator 框架：96.7% vs 6.7%（30 项断言），A/B 盲评 3/3 全胜 |

## 五条可复用法则

1. **系统强制优于行为建议** — 能用 Hook 做的不要用 prompt 说
2. **注意力是可工程化的资源** — 定期把关键信息注入 context 末端
3. **安全与功能共享同一管道** — 你最强的功能管道 = 最大攻击面
4. **叙事绑定胜过功能描述** — "像 X 一样工作" > 列举 feature
5. **跨平台是增长策略而非技术选型** — 每个平台是一个分发渠道

## 文件清单

| 文件 | 说明 |
|------|------|
| [研究报告 PDF](./report/Planning%20with%20Files%20产品拆解报告%20v1.0.pdf) | 25 页橙皮书，完整拆解（推荐先看） |
| [source.html](./report/source.html) | PDF 源文件，可 fork 改内容后 `weasyprint` 重渲染 |

## 关键架构图

```
┌──────────────────────────────────────────────────────┐
│              每个 Hook 的执行逻辑                      │
├──────────────────────────────────────────────────────┤
│  1. resolve_plan_dir()                               │
│     $PLAN_ID → .active_plan → newest dir → legacy    │
│  2. if RESOLVED == "" → exit 0   ← 休眠态            │
│  3. if ! -f "$PLAN_FILE" → exit 0                    │
│  4. [attestation tamper check]                       │
│  5. [inject / remind / verify]   ← 激活态            │
└──────────────────────────────────────────────────────┘
```

## 延伸阅读

- Manus Context Engineering 博客：manus.im/blog/Context-Engineering-for-AI-Agents
- Anthropic Agent Skills 规范：code.claude.com/docs/en/skills
- Agent Skills 开放标准：agentskills.io
