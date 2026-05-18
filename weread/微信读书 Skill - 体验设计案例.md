---
tags:
  - skill
  - agent-skill
  - case-study
  - 微信读书
  - 产品设计
  - prompt-engineering
created: 2026-05-18
source: 与 Claude Code 对话拆解
related:
  - "[[Claude 技能构建指南]]"
---

# 微信读书 Skill · 体验设计案例

> 一个**以 LLM 为目标客户端**的官方 native skill。从产品定位到工程实现的完整拆解，可作为设计自有 skill 时的参考样本。

> 📄 **配套研究报告 PDF（v1.0）**：[[微信读书 Skill 研究报告 v1.0.pdf]] · HTML 源：[[微信读书 Skill 研究报告.source.html]]

## 元信息速览

| 项 | 内容 |
|---|---|
| Skill 名 | 微信读书 (`weread`) |
| 版本 | 1.0.3 |
| 安装路径 | `~/.claude/skills/weread/` |
| 触发词 | 搜书 / 书架 / 笔记 / 划线 / 书评 / 统计 / 推荐 |
| 接口入口 | `POST https://i.weread.qq.com/api/agent/gateway` |
| 鉴权 | Header `Authorization: Bearer $WEREAD_API_KEY` |
| 文件结构 | `SKILL.md` + 8 个能力子文档（search/book/shelf/readdata/notes/review/discover/profile） |

---

# Part 1 · 产品视角拆解

## 一、问题定义 — 它在解决什么

**用户的真实需求不是"调微信读书 API"，而是想让 LLM 看懂自己的阅读。**

| 用户场景 | 原方案痛点 | Skill 的杠杆 |
|---|---|---|
| "导出我所有划线" | App 内导出体验差 | 一句话拉出来 |
| "我这个月读了什么" | 要在多个统计页翻 | 自然语言聚合 |
| "帮我从书架选一本通勤读" | 没人帮你做选择 | LLM 基于偏好推理 |
| "给我读过的 AI 书做主题总结" | 跨书综合是高成本人工 | LLM 天生擅长 |

**底层洞察**：阅读数据不缺，缺的是**让数据流出 App、被 AI 消费的管道**。Kindle Highlights、Readwise 验证过这是真赛道，但都是英文/付费/第三方——微信读书是中文 + 官方 + 免费。

## 二、能力分层 — 一个清晰的 mental model

8 个能力其实是个二维矩阵：

|  | **公开数据**（不绑账号也能看） | **个人数据**（必须 vid 鉴权） |
|---|---|---|
| **以书为中心** | `search` 搜书<br>`discover` 推荐 | `book` 含我的进度<br>`review` 看公开书评 |
| **以人为中心** | — | `shelf` 书架<br>`readdata` 统计<br>`notes` 我的划线 |

`mp`（文章收藏）和 `albums`（有声书）是两个独立 entity——这个数据模型暴露了微信读书 App 的产品结构：**书 ≠ 电子书，是"可阅读对象"的统称**。

## 三、被低估的 5 个设计取舍

### 1️⃣ 统一 gateway + `api_name` 路由（而非 RESTful）

| ✅ 好处 | ❌ 代价 |
|---|---|
| 鉴权一次写、不维护多 endpoint | 不能用 HTTP 语义（GET 缓存、429 限流） |
| 服务端可自由重构后端 | 失去 OpenAPI/Swagger 自描述 |
| 客户端只关心 schema | 探索性差，新人难上手 |

**弥补**：提供 `/_list` 接口当 self-describing 入口——一个聪明的"对内 OpenAPI"。

### 2️⃣ 字段裁剪

"回包经过字段裁剪，只返回核心字段"——这是**为 LLM 优化**而非为开发者优化。LLM context 是稀缺资源，给它 30 个字段不如给它 8 个对的字段。**把"API 设计"重构为"prompt 设计"**——非常 AI-native 的思维。

### 3️⃣ 强制 `skill_version` + `upgrade_info` 回包

服务端可下发"你这个 skill 版本太老，请升级"——**用 API 通道驱动客户端 OTA**。在 LLM skill 生态里，这是分发难题的优雅解法（App Store 模式不可行，但服务端可以反向通知）。

### 4️⃣ "禁止仅凭字段名猜测含义"

整个 SKILL.md 把这条写成第 3、4 条铁律——**反 LLM hallucination 的工程化设计**。典型例子：
- `noteCount` ≠ 笔记总数（其实是划线数）
- 书架数量必须 `books + albums + (mp ? 1 : 0)`，不能只数 books

文档大量使用 **few-shot 错误示例**（"✅正确这样答 / ❌错误这样答 / 错误原因"），本质是把 prompt engineering 写进了 skill 文档。

### 5️⃣ 深度链接闭环（`weread://...`）

```
用户在 AI 端提问
  → AI 调 API 拿结构化数据
    → AI 整理成 markdown + 跳转链接
      → 用户点击跳回 App 继续阅读
```

**产品边界的高明设计**：AI 端做"目录与导航"，**最终消费回到原 App**，绝不抢留存。
- 反例：让 AI 端能"全文朗读"——那就跟微信读书互相替代了
- 正确：skill 越好用 → 回流 App 时长越多 → **正反馈**

## 四、北极星与指标体系

按"放大器而非替代品"的逻辑反推：

> **北极星 = 通过 skill 调用回流到 App 的有效阅读时长**

| 层级 | 指标 | 含义 |
|---|---|---|
| 北极星 | 跳转后 App 内阅读时长 | 真实价值 |
| 输入 | 深度链接点击率 | AI 推荐质量 |
| 输入 | 单会话调用深度 | 用户对话粘性 |
| 健康 | 字段误解率 | skill 文档质量 |
| 健康 | upgrade 后行为变化 | 版本管理有效性 |

**反指标**：skill 调用上升但 App DAU 下降 → AI 在替代而非放大，方向走偏。

## 五、商业逻辑 — AI 时代的防御性飞轮

```
更多 AI 调用 → 更细粒度的偏好数据 → 更精准推荐
  → 更高留存 → 更厚的内容护城河 → 用户更不切换
    → AI 集成意愿更强 ↻
```

可能变现路径：
- **C 端**：高频调用付费配额
- **B 端**：企业读书 / 知识管理 API（接入飞书、钉钉的阅读小组）
- **不变现也值**：AI 时代的"用户黏性押注"

## 六、风险盘点

| 风险 | 严重度 | 备注 |
|---|---|---|
| **Key 即账号** | 🔴 高 | key 一旦泄露 = 全部隐私（划线/书架/进度），无作用域分级 |
| **内容版权** | 🟡 中 | LLM 大量提取划线 → 拼出大段原文，触发 IP 红线 |
| **滥用爬取** | 🟡 中 | gateway 模式难按 endpoint 限流 |
| **AI 替代焦虑** | 🟢 低 | 深度链接已规避 |
| **字段语义漂移** | 🟢 低 | upgrade_info 兜底 |

## 七、5 个改进建议（PM 视角）

按优先级：

1. **Scoped Key（必须做）** — 现在一把 key 全权限。应支持 `只读划线` / `只读书架` / `全权限` 三种 scope，类似 GitHub PAT
2. **Webhook / 推送** — 全是 pull，加 push 可解锁"读完一本书自动发 Notion"等场景
3. **写能力（双向）** — 让 AI 代写划线 / 想法回到 App，从只读到读写是质变
4. **多模态** — 加封面 / 截图 / 朗读片段
5. **服务端 reasoning 接口** — 如 `/reading/profile` 直接返回服务端预算的"用户画像"，把贵的 reasoning 集中化

## 八、整体评价

| 维度 | 评分 | 一句话 |
|---|---|---|
| 问题定义 | ⭐⭐⭐⭐⭐ | 精准抓住"AI 看懂阅读"这个新需求 |
| 数据建模 | ⭐⭐⭐⭐⭐ | books/albums/mp 三元模型映射真实业务 |
| AI-native 程度 | ⭐⭐⭐⭐⭐ | 字段裁剪、反 hallucination 规范、few-shot 文档 |
| 边界控制 | ⭐⭐⭐⭐⭐ | 深度链接闭环 = 放大器思维 |
| 安全设计 | ⭐⭐⭐ | scope 太粗，key 即账号 |
| 商业想象 | ⭐⭐⭐ | 防御性强，攻击性变现不清晰 |
| 可扩展性 | ⭐⭐⭐⭐ | gateway + skill_version 给未来留足空间 |

---

# Part 2 · 工程视角拆解

## 一、Skill 框架的物理结构

```
~/.claude/skills/weread/
├── SKILL.md         ← 入口（永久驻留在 context，4-8K tokens）
├── search.md        ← /store/search
├── book.md          ← /book/info /chapterinfo /getprogress
├── shelf.md         ← /shelf/sync
├── readdata.md      ← 阅读统计相关接口
├── notes.md         ← /user/notebooks /book/bookmarklist /review/list/mine /book/bestbookmarks 等
├── review.md        ← /book/readreviews
├── discover.md      ← 推荐
└── profile.md       ← 用户档案
```

**核心模式：Progressive Disclosure（渐进式披露）**

- `SKILL.md` 是**地图**——只放全局规范 + 能力索引表
- 每个 `.md` 是**详图**——LLM 按意图按需加载

→ 任何时刻 context 里最多只有 `SKILL.md + 1~2 个子文档`，**避免一次性吃下全部 schema 把 token 烧光**。

## 二、SKILL.md 的 frontmatter — skill 的"路由 metadata"

```yaml
---
name: 微信读书
description: 微信读书助手 — 搜索书籍、管理书架、查看笔记划线、浏览书评、阅读统计、发现推荐好书
version: 1.0.3
---
```

| 字段 | 作用 | 设计巧思 |
|---|---|---|
| `name` | skill 命名空间 | 也是 `/weread` 命令 |
| `description` | **触发判定** | 把所有口语化触发词塞进一句话 |
| `version` | 双重身份 | ① 本地标识；② **每次请求 body 上报**，服务端可下发 `upgrade_info` 反向 OTA |

## 三、SKILL.md 的"宪法"层规范

主文件本身不调任何接口，只立**全局规则**：

| # | 规则 | 性质 |
|---|---|---|
| 1 | 每次请求 body 必带 `skill_version`，回包带 `upgrade_info` 必须停下升级 | 版本契约 |
| 2 | 业务参数必须**平铺**在 body 顶层，禁止包在 `params` 里 | 防 LLM 经验主义 |
| 3 | 调任何接口前必须**先读对应子文档** | 防 hallucination |
| 4 | 字段解释**以子文档为准**，禁止字面翻译字段名 | 反"字段名陷阱" |
| 5 | bookId 解析必须先 `/store/search` | 路径约束 |
| 6 | 书架计数公式：`books + albums + (mp ? 1 : 0)` | 反"漏算专辑" |
| 7-9 | 展示规范（编号、深度链接、上下文衔接） | UX 约束 |
| 10 | 时间戳必须转 `YYYY-MM-DD`、时长必须转"X小时Y分钟" | 展示口径 |

**关键洞察**：这些都是**用自然语言写在 markdown 里的 invariant**，没有代码层 enforce——但对 LLM 等同硬约束，因为它会读、会服从。**LLM 时代独有的 "Prompt-as-Contract" 模式**。

## 四、完整调用链路（端到端）

> [!TIP] 交互式调用图
> ![[微信读书 Skill 调用链路.canvas]]

下方是同一流程的文本版（以"看看我的书架"为例）：

```
┌────────────────────────────────────────────────────────────┐
│ ① 用户："看看我的书架"                                       │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ② Claude Code 主循环                                        │
│   遍历所有已安装 skill 的 description                       │
│   语义匹配：「书架」⇒ 命中 weread                           │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ③ Skill() 工具调用                                          │
│   skill = "weread", args = "看看我的书架"                   │
│   → 把 SKILL.md 完整注入 context                            │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ④ Claude 读能力索引表                                       │
│   "书架管理" → shelf.md → Read(shelf.md)                    │
│   → 获得 /shelf/sync 的 schema、口径、few-shot              │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ⑤ 构造请求（Bash + curl）                                   │
│   POST https://i.weread.qq.com/api/agent/gateway            │
│   Headers: Authorization: Bearer $WEREAD_API_KEY            │
│   Body: {"api_name":"/shelf/sync","skill_version":"1.0.3"}  │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ⑥ 服务端 Gateway 处理                                       │
│   ├─ 解析 api_name → 路由到 ShelfService                    │
│   ├─ 从 key 提取 vid（用户身份）                            │
│   ├─ 检查 skill_version（旧版本注入 upgrade_info）          │
│   ├─ 调真实业务接口（拿到完整数据）                         │
│   └─ 字段裁剪 → 只保留 books/albums/mp/archive 等核心字段   │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ⑦ Claude 解析回包                                           │
│   ├─ 按 shelf.md 口径：23 books + 0 albums + mp非空 = 24    │
│   ├─ 遍历 secret 字段算公开/私密                            │
│   ├─ 时间戳转 YYYY-MM-DD                                    │
│   └─ 拼深度链接 weread://reading?bId={bookId}               │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│ ⑧ 用户看到 markdown 表格 + 点击链接跳回 App                 │
└────────────────────────────────────────────────────────────┘
```

## 五、Gateway 设计 — 一个"逆向 OpenAPI"

```
POST /api/agent/gateway          ← 全站唯一 endpoint
─────────────────────────────────
Header:  Authorization: Bearer <wrk-xxx>
Body:    {
           "api_name": "/xxx/xxx",   ← 通过它路由
           "skill_version": "x.x.x", ← 版本契约
           ...biz params 平铺
         }
```

**与 RESTful 的关键差异**：

| 维度 | RESTful | weread gateway |
|---|---|---|
| 路由 | URL path | body 里的 `api_name` |
| 鉴权 | 每端点单写 | 统一 1 处 |
| 限流 | 按 path | 按 api_name |
| 自描述 | OpenAPI/Swagger | `{api_name:"/_list"}` 反查 |
| 客户端缓存 | HTTP GET 友好 | 全 POST，需自管 |

→ Gateway 是**面向 AI 客户端**而非浏览器/App 客户端优化的——AI 不需要 HTTP 语义、不会做 GET 缓存、但需要 schema 自描述来动态发现能力。

## 六、文件依赖关系图

```
                  ┌──────────────┐
                  │  SKILL.md    │
                  │ (entry/宪法) │
                  └──────┬───────┘
                         │ 能力索引表
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐  ┌──────▼──────┐  ┌─────▼──────┐
│ search.md    │  │ shelf.md    │  │ notes.md   │
│ /store/search│  │ /shelf/sync │  │ 7 个接口   │
└───────┬──────┘  └──────┬──────┘  └─────┬──────┘
        │                │                │
        ▼ 返回 bookId    ▼ 返回 bookId    │
        └────────────────┼────────────────┘
                         │
                  ┌──────▼──────┐
                  │  book.md    │ ← 几乎所有路径都回流到它
                  │ 书籍详情/进度│   （bookId 是核心 entity）
                  └─────────────┘
```

**核心约束**："用户给书名 → 必须先 search 拿 bookId → 再做后续操作"——这条**链式依赖**写死在 SKILL.md 第 5 条。

## 七、反 Hallucination 的三大工程化设计

LLM 调 API 最容易翻车的三件事，都做了对应防御：

### 1. 字段名字面理解错 → 用 `noteCount` 当总笔记数
- **防御**：每个子文档都有字段含义表 + SKILL.md 第 4 条强制"以说明文件为准"

### 2. 业务参数包错位置 → 包进 `params` 对象
- **防御**：SKILL.md 第 2 条 + **few-shot 错误示例**

### 3. 计数逻辑算错 → 漏算 albums/mp
- **防御**：shelf.md 用 **3 个 few-shot 例题**手把手教正确公式

→ 本质是**把 prompt engineering 的 best practice 编入 skill 文档**——用例题驱动 LLM 服从约束。

## 八、调用链上每一跳的"token 经济学"

| 阶段 | context 占用 | 优化手段 |
|---|---|---|
| SKILL.md 注入 | ~4K tokens | 只放索引，不放 schema |
| 子文档加载 | ~2-4K | 按需 lazy load |
| 请求构造 | < 200B | 平铺参数，无冗余 |
| 服务端回包 | 1-30K（取决于接口） | **字段裁剪后再返**（最大优化） |
| 最终展示 | 1-3K | markdown 表格 + 深度链接 |

→ **服务端字段裁剪是最强 lever**——若返回完整 JSON，光一个 `/shelf/sync` 可能 100K+，直接撑爆 context。

---

# Part 3 · 可复用案例 takeaway

> 设计自己的 skill 时，可以从这 6 条原则抄作业：

| # | 原则 | 怎么落地 |
|---|------|---------|
| 1 | **Progressive Disclosure** | `SKILL.md` 只放索引 + 全局规范，详细 schema 拆到子文档按需加载 |
| 2 | **Prompt-as-Contract** | 用自然语言把口径/约束写成"宪法"，配大量 few-shot 错误示例 |
| 3 | **Gateway + api_name** | 单 endpoint + body 路由，对 LLM 客户端比 REST 更友好 |
| 4 | **字段裁剪** | 服务端预压缩回包，省 LLM context；按"LLM 需要什么"而非"开发者需要什么"裁 |
| 5 | **深度链接闭环** | AI 端做导航，最终消费回原产品。避免与原 App 抢留存 |
| 6 | **`version` + `upgrade_info` OTA** | 客户端每次请求上报版本，服务端反向下发升级指令 |

## 一句话总结架构

> **微信读书 skill = "用 markdown 写的 prompt 路由 + 用 gateway 写的 API 路由 + 用字段裁剪做的 token 控制"** 三件套。
>
> 它不是一个 SDK，是一个**为 LLM 优化的 protocol**——所有规范都用自然语言写，所有契约都靠 LLM 自觉遵守，所有 token 都被精心预算。
>
> 同类产品做晚 6 个月，可能就再也追不上了。

---

## 关联笔记

- [[Claude 技能构建指南]] — Skill 通用方法论
- 安装命令参考：`下载 https://cdn.weread.qq.com/skills/weread-skills.zip 安装 skill`
