# LLM 厂商从「对话框」到「工作台」的范式迁移

> 2026 上半年，Anthropic、腾讯、阿里、月之暗面在同一个季度，不约而同把产品从「聊天框」改成了「桌面工作台」。这不是 4 个孤立产品，是一次同步的范式迁移——产品的核心动词，从「回答」集体换成了「交付」。

📄 **完整橙皮书 PDF**：[LLM 厂商从对话框到工作台 v1.0](./report/LLM%E5%8E%82%E5%95%86%E4%BB%8E%E5%AF%B9%E8%AF%9D%E6%A1%86%E5%88%B0%E5%B7%A5%E4%BD%9C%E5%8F%B0%20v1.0.pdf)（约 6 页，10 分钟）

## 核心看点

| 看点 | 一句话 |
|---|---|
| **同步性** | 中美主流厂商在同一季度做出同样的形态选择，背后是共同的技术前提在成熟 |
| **5 个共享 DNA** | 剥掉品牌，这些产品长得惊人地像——这就是这一代产品的范式定义 |
| **护城河迁移** | 模型能力正在拉平，真正的差异化落在**分发与供给侧**，不在「能不能干活」 |

## 一、现象：不是 4 个产品，是一次同步迁移

把发布时间拉成一条线，趋势的「密集」才看得清：

| 产品 | 厂商 | 发布节点 | 定位 |
|---|---|---|---|
| **Claude Cowork** | Anthropic | 2026-01 preview → 04-09 GA | 基于 Agent SDK 的「非技术版 Claude Code」 |
| **WorkBuddy** | 腾讯（CodeBuddy 团队） | 2026-03-09 | 100+ 领域专家虚拟团队，接微信/IM |
| **QoderWork** | 阿里（Qoder） | 上半年全量开放 | 桌面通用 Agent，内置 MCP + Skills 市场 |
| **Kimi Work** | 月之暗面 | 2026-06-03 Beta | Kimi Code 内核，最多 300 子 agent 并行 |
| workspace agents | OpenAI（对照） | 上半年 | 西方阵营同步动作，定义一致 |

> ⚠️ **尽调提醒**：「Kimi Work」（6/3 本地桌面 Agent）与更早的「KimiClaw」（2/15 云端、锁 K2.5）在部分媒体报道里被混为一谈。本拆解以月之暗面 6/3 官方口径的本地 Kimi Work 为准。

## 二、5 个共享 DNA

1. **交付界面，而非聊天界面** —— 产出 Word/Excel/PPT/PDF/整理好的文件夹，不是对话气泡（outcome over message）。
2. **本地化落地** —— 读本地文件、调用日常应用；战场从云端对话搬到桌面。
3. **多 agent / 专家编排** —— 三种组织隐喻：单 agent+skills（Cowork）/ 专家团队（WorkBuddy 100+）/ 子 agent 集群（Kimi 300 并行）。
4. **Skills + MCP 可扩展生态** —— Skill 成了这一代产品的「应用商店」。
5. **免部署、降门槛** —— 目标用户从开发者下沉到研究员/分析师/运营/法务/财务。

## 三、分化与护城河：差异在分发与供给侧

| 维度 | Claude Cowork | WorkBuddy | QoderWork | Kimi Work |
|---|---|---|---|---|
| 模型策略 | 锁 Claude | 多模型调度 | 通义系为主 | 锁 Kimi 内核 |
| 组织隐喻 | 单 agent+skills | 专家团队(100+) | 通用 agent+skills | 子 agent 集群(300) |
| 分发渠道 | 桌面 App | 微信/企微/IM/小程序 | 桌面 App | 桌面 App |
| 核心赌注 | 模型+品牌信任 | 社交分发+专家供给 | 云生态+企业安全 | 并行算力+垂直数据库 |

**两条关键结论：**
- 真正的差异化不在「能不能干活」，而在分发和供给侧。模型能力正在拉平。
- 同质化已经开始——独立评测已吐槽部分产品复杂任务「频繁 timeout、功能与宣传不符」。

## 四、为什么偏偏是 2026 上半年同时发生

| 驱动力 | 解锁了什么 |
|---|---|
| Computer Use 成标配 | agent 能像人一样操作浏览器/桌面，「本地干活」第一次可行 |
| Agent SDK / harness 范式成熟 | Cowork 直接建在 Claude Agent SDK 上 |
| Skills 渐进式披露 | 启动只载 YAML、按需载脚本，解决「预装上百技能」的 token 经济学 |
| 付费意愿验证 | 知识工作者愿为「交付结果」付费（Cowork 全付费档，最高 $200/mo） |

## 五、开放问题（值得继续盯）

1. **护城河之问**：模型能力拉平后，护城河是分发（超级入口）、专有数据（垂直库）、还是信任（数据不出本机）？技术本身大概率不是答案。
2. **可靠性 vs 叙事 gap**：「300 子 agent 并行」的话术与真实交付质量差多远？谁能用**可验证的交付质量**做卖点，而非堆 agent 数量，谁就拿到差异化。
3. **渠道即壁垒**：「agent 长在哪个入口」可能比「agent 多聪明」更决定生死。

> **能力是通用的，护城河长在分发、数据与信任里。**

## 参考来源

- Claude Cowork 官方：https://www.anthropic.com/product/claude-cowork
- 腾讯 WorkBuddy 官方：https://workbuddy.tencent.com/
- QoderWork 官方：https://qoder.com/qoderwork
- Kimi Work 内测报道：https://www.chinaz.com/ainews/28624.shtml
- OpenAI workspace agents：https://openai.com/index/introducing-workspace-agents-in-chatgpt/
- 36氪《30 个 AI Agent 三趋势》：https://36kr.com/p/3701445354074249

---

> 关联案例：[Claude Cowork 产品拆解](../claude-cowork/) —— 本次范式迁移里 Anthropic 一侧的深度样本。
