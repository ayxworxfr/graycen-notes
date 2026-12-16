---
title: 不想再维护自己的 Skill 了：一次 AI 编码 Skill 套组选型
published: 2026-12-16
description: 记录把自研 Claude Code skill 整体替换为 GitHub 成熟套组的过程与结论：先梳理诉求和选型标准，再对比 SDD 主框架、知识库与写 skill 方案，最后给出最终套组和安装用法。
image: ''
tags: [Claude Code, Skill, CodeWiki, Agent]
category: 技术
draft: false
lang: ''
---

过去一段时间，我给 Claude Code 写了十几个 skill，覆盖方案设计、代码评审、调试、重构、文档。用下来有两个问题：

- **规则太多太重。** 一个通用工程规则 skill 里有三套编号规则、二十多条，模型很难同时守住。
- **输出质量不稳。** 同样的需求跑两次，方案文档的结构和深度差别很大。

最常用的方案设计 skill 前后改了几十次，还在改。我决定不再自己维护，去 GitHub 上找成熟的 skill 套组整体替换。这篇记录选型的过程和结论。

## 1. 先想清楚要什么

动手搜之前，先把日常开发场景拆开，确认哪些是核心诉求。

| 诉求 | 要做到什么 |
|---|---|
| 大需求的 SDD 开发 | 讨论需求 → 写方案设计文档 → 评审 → 基于**同一份文档**拆任务、编码。文档既给人评审，也直接给 AI 编码用；spec 和代码同仓库 |
| 多维度评审 | 方案文档和代码 diff 都能审，覆盖业务功能、代码正确性、扩展性和可维护性 |
| 写给人看的文档 | 文字配 mermaid 图，人能轻松读懂 |
| 知识库沉淀 | 把仓库的功能特性蒸馏成知识库。人能读，AI 能从入口逐层按需下钻；放在集中的文档仓库；需求合入时同步更新 |
| 编写 skill | 能写 skill，也能验证 skill 的效果 |

```mermaid
flowchart LR
    D["讨论需求"] --> P["方案设计文档<br/>人评审 + AI 编码共用"]
    P --> R{"方案评审"}
    R -->|不通过| P
    R -->|通过| C["拆任务、编码"]
    C --> CR{"代码评审"}
    CR -->|不通过| C
    CR -->|通过| M["合入"]
    M --> K["更新知识库"]
```

明确不要的：HTML 文档页、新人上手文档。团队内部的语言开发规范 skill 外面没有替代品，单独保留。

选型标准：

- Claude Code 和 Codex 都能用。
- 一个主框架加少量补充，场景之间不抢触发。
- star 高，近期仍在维护。
- SDD 可以重一点，好用优先；其他场景要轻。
- 结论基于 SKILL.md 和模板原文，不看 README 的宣传。

## 2. 怎么选

我让两个子 agent 用同一份诉求和标准独立选型，切入角度不同：一个先定主框架再补缺口，一个先按场景挑最强再收敛成套组。两份结果出来后，我再逐条对照原文核实。

两个 agent 的推荐并不一致。一个推荐 superpowers 做主框架，另一个推荐 compound-engineering 加 mattpocock/skills。让多个 agent 交叉选型确实能扩大覆盖面，但最后一定要有人对着原文过一遍。

第一轮我按"每个 skill 都要轻"选了 superpowers。后来把 SDD 的标准放宽到"可以重，但要好用"，结论就变了。

## 3. SDD 主框架

| 来源 | Star | 方案文档 | 评审 | 结论 |
|---|---|---|---|---|
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | 26,249 | brainstorm 定做什么，plan 定怎么做，plan 是决策文档，鼓励用 mermaid 画 ER、时序、状态图 | 方案评审和代码评审都按风险挑选评审角色 | **选用** |
| [github/spec-kit](https://github.com/github/spec-kit) | 151,688 | 用户故事 + 验收场景 + 需求清单，模板里没有图 | 只做跨文档一致性检查，没有代码评审 | 不选 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 75,821 | proposal + 规格增量 + design + tasks，design 模板只有 21 行 | 有验收，没有多维度评审 | 不选 |
| [obra/superpowers](https://github.com/obra/superpowers) | 327,540 | brainstorming 出设计文档，writing-plans 拆任务 | 每个任务做 spec 符合度和代码质量评审，没有方案评审 | 备选 |
| [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | 55,800 | 多个角色 agent 接力 | 有 | 不选，最重 |

star 最高的不一定最合适：

- **spec-kit** 有 9 个命令，合计约 2,400 行，重点是流程门禁，产出的 spec 更适合 AI 执行，人评审起来吃力。
- **OpenSpec** 有一个很好的设计：每次需求只写规格增量，归档时合并进长期规格。但它的方案模板太薄，要 fork 才能给人评审。
- **superpowers** 轻，口碑好，但没有方案评审，代码评审只有两个维度。

compound-engineering 的 star 是这几个里最少的，却是唯一同时覆盖方案评审、多角色代码评审、mermaid 配图的框架。

- **方案评审**：ce-doc-review 必选连贯性和可行性两个评审角色，方案涉及产品决策、范围、安全时再追加对应角色。
- **代码评审**：ce-code-review 按 diff 的风险挑选正确性、可维护性、测试、安全、接口契约、数据迁移等角色。

另外，它的 ce-noslop 能去掉文档里的 AI 腔，ce-compound 能在修完 bug 后沉淀经验。

它的问题是 skill 太多，一共 38 个。只启用 SDD 主线和评审相关的十个左右，其余禁用。

## 4. 知识库沉淀

这是最难选的一块。搜下来，star 高的工具大多面向 AI 查询，人读效果一般。

| 来源 | Star | 产出 | 结论 |
|---|---|---|---|
| [FSoft-AI4Code/CodeWiki](https://github.com/FSoft-AI4Code/CodeWiki) | 1,882 | 按依赖图拆模块树：overview → 模块页 → 子模块页，页面带 mermaid 图，保存前校验；支持中文、增量更新 | **选用** |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 153,876 | 代码知识图谱，AI 用查询代替 grep，可导出 wiki | 备选，偏 AI 用 |
| [vercel-labs/lat.md](https://github.com/vercel-labs/lat.md) | 2,098 | 仓库内的 markdown 知识图谱，代码注释反向链接 | 不选，要放在每个代码仓库里 |
| [repowise-dev/repowise](https://github.com/repowise-dev/repowise) | 8,327 | 索引、MCP、wiki、看板 | 不选，AGPL 许可证 |
| [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open) | 18,507 | 自部署网页版 DeepWiki | 不选，是 Web 服务 |

CodeWiki 的 star 不高，但形态最对：

- **分层。** 生成的目录结构就是"入口 → 模块 → 子模块"，人可以顺着读，AI 可以逐层下钻。
- **能放集中仓库。** `--output` 可以写到另一个仓库，`--language zh` 输出中文。
- **合入时更新。** `--update --compare-to <commit>` 只刷新受影响的模块。官方数据是，一次提交后增量更新花 $0.34，全量重建花 $21.48。
- **成本可控。** 能用 Claude Code 或 Codex 的订阅运行，不用另配 API key。

它的风险是按依赖图划分模块，生成的结构不一定贴合业务功能。准备先拿一个服务试跑，再决定是否推广。

## 5. 写 skill

[anthropics/skills](https://github.com/anthropics/skills) 里的 skill-creator 是官方出品。写完 skill 可以跑 eval，对比有无 skill 时的输出，还能优化 description 的触发准确率。superpowers 的 writing-skills 用压力场景测试 skill，思路也不错，但和 skill-creator 重复，留一个就够。

## 6. 最终套组

| 场景 | Skill | 来源 |
|---|---|---|
| 讨论需求、写方案 | ce-brainstorm、ce-plan | compound-engineering |
| 方案评审 | ce-doc-review | compound-engineering |
| 编码 | ce-work | compound-engineering |
| 代码评审 | ce-code-review | compound-engineering |
| 修 bug | ce-debug | compound-engineering |
| 文档去 AI 腔 | ce-noslop | compound-engineering |
| 经验沉淀 | ce-compound | compound-engineering |
| 知识库 | codewiki-wiki-generator | CodeWiki |
| 写 skill | skill-creator | anthropics/skills |
| 语言规范 | 团队内部 skill | 自研，保留 |

另外两套备选：

- **轻量版**：superpowers + graphify + skill-creator。star 最高，代价是没有方案评审。
- **规格优先版**：OpenSpec + compound-engineering 的两个评审 skill + CodeWiki + skill-creator。适合想让每次需求的规格自动合并成长期规格的团队。

## 7. 怎么用

### 7.1 安装

```bash
# compound-engineering
claude plugin marketplace add EveryInc/compound-engineering-plugin
claude plugin install compound-engineering@compound-engineering-plugin

# skill-creator
claude plugin install skill-creator@claude-plugins-official

# CodeWiki：装 CLI，注册成 MCP，再装它的 skill
uv tool install --python 3.13 git+https://github.com/FSoft-AI4Code/CodeWiki.git
claude mcp add -s user codewiki -- codewiki mcp
```

CodeWiki 的 skill 在仓库的 `skills/codewiki-wiki-generator/` 下，复制到 `~/.claude/skills/` 即可。装完重开会话，用 `/mcp` 确认 codewiki 已连接。

compound-engineering 的配置只认仓库内的 `.compound-engineering/config.yaml`，没有全局配置。每个仓库第一次用之前，先执行一次 `/ce-setup` 生成配置。方案文档默认写在 `docs/plans/`，经验写在 `docs/solutions/`；和仓库现有目录冲突时，用配置里的 `docs_root` 换位置。

### 7.2 大需求 SDD

```mermaid
flowchart LR
    B["/ce-brainstorm<br/>定做什么"] --> P["/ce-plan<br/>写方案"]
    P --> DR{"/ce-doc-review<br/>方案评审"}
    DR -->|改| P
    DR -->|通过| W["/ce-work<br/>按方案编码"]
    W --> CR{"/ce-code-review<br/>代码评审"}
    CR -->|改| W
    CR -->|通过| C["合入"]
    C --> K["/ce-compound<br/>沉淀经验"]
```

| 步骤 | 用法 |
|---|---|
| 讨论需求 | `/ce-brainstorm <需求描述或 PRD 路径>`，一问一答问清范围和验收标准。需求已经清楚时跳过 |
| 写方案 | `/ce-plan <需求文档路径>`，产出人评审和 AI 编码共用的方案文档 |
| 评审方案 | `/ce-doc-review docs/plans/<文件>.md` |
| 编码 | `/ce-work docs/plans/<文件>.md`，按方案拆任务、编码、跑本地验证 |
| 代码评审 | `/ce-code-review`，默认审当前分支的 diff；加 `apply:local` 直接按评审结果改 |
| 沉淀经验 | `/ce-compound`，只在踩坑或原来的理解被推翻时用 |

plan 的骨架是英文的，在 `CLAUDE.md` 里约定"方案文档用中文写"。

### 7.3 其他场景

| 场景 | 用法 |
|---|---|
| 修 bug | `/ce-debug <报错或现象>` |
| 文档去 AI 腔 | `/ce-noslop <文件路径>` |
| 写 skill | "用 skill-creator 写一个 xx skill"，写完让它跑 eval |
| 知识库 | 在文档仓库里说"先读 <服务> 的 docs/，再用 codewiki 把它蒸馏到 knowledge/<服务>"；需求合入后说"按 <commit> 以来的改动增量更新" |

用不到的 skill（全自动流水线 lfg、iOS 测试、PR 盯守等）不能单独禁用，不主动调用就行。旧的自研 skill 先和新套组并存，用新套组完整跑通一个真实需求后再下线。

## 8. 几点体会

- **读原文，不读 README。** README 写的是愿景，SKILL.md 和模板才决定模型实际怎么做。spec-kit 的 README 看着很完整，模板里却没有一张图。
- **star 只能用来初筛。** 知识库这块，star 最高的 graphify 和我的需求形态不符，最后选的 CodeWiki 只有不到两千 star。
- **看许可证和最近提交。** AGPL 和非标准许可证在公司内用会有合规风险；半年没有提交的项目，宿主一升级就可能跟不上。
- **先定标准，再找方案。** 第一轮"都要轻"和第二轮"SDD 可以重"选出了完全不同的主框架。标准没想清楚就去搜，只会被 star 和宣传带着走。
