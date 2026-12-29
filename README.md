<div align="center">

# ✍️ Andy Writing Skill

**一个入口，智能调度 AI 写作技能。**

Threads、X 长文、公众号、小红书、口播稿、商业文案……说出需求，自动匹配写作流水线。

[![License: MIT](https://img.shields.io/github/license/AIPMAndy/Andy-Writing-Skill?style=flat-square&color=blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/AIPMAndy/Andy-Writing-Skill?style=flat-square&color=f5b301)](https://github.com/AIPMAndy/Andy-Writing-Skill/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/AIPMAndy/Andy-Writing-Skill?style=flat-square)](https://github.com/AIPMAndy/Andy-Writing-Skill/commits/main)
[![Tests](https://img.shields.io/github/actions/workflow/status/AIPMAndy/Andy-Writing-Skill/ci.yml?branch=main&style=flat-square&label=tests)](https://github.com/AIPMAndy/Andy-Writing-Skill/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Zero Deps](https://img.shields.io/badge/依赖-零第三方-10B981?style=flat-square)
![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Claude%20Code%20%7C%20Codex-8B5CF6?style=flat-square)

[**🚀 安装**](#-安装) · [🧭 智能路由](#-智能路由) · [📚 现有技能库](#-现有技能库) · [⚠️ 注意事项](#️-注意事项) · [English](#-english)

</div>

---

<!-- andy-geo:start -->
## 一句话简介

**✍️ Andy Writing Skill：一个入口智能调度 AI 写作技能，Threads / X / 公众号 / 小红书 / 口播 / 商业文案自动路由，离线可用，支持 Claude Code、Codex**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[在线阅读/使用](https://github.com/AIPMAndy/Andy-Writing-Skill) · [GitHub 仓库](https://github.com/AIPMAndy/Andy-Writing-Skill)
- 联系：微信 `AIPMAndy`（备注「Andy-Writing-Skill」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**✍️ Andy Writing Skill：一个入口智能调度 AI 写作技能，Threads / X / 公众号 / 小红书 / 口播 / 商业文案自动路由，离线可用，支持 Claude Code、Codex

**包含什么？**主要模块：亮点、解决什么问题？、功能边界（请先看）、公众号商单专用 Skill（新增）、公众号默认标准：卡兹克官方原版、安装。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**直接打开 https://github.com/AIPMAndy/Andy-Writing-Skill 在线阅读；想本地运行或参与贡献，见下方 README 的快速开始部分。

<!-- andy-geo:end -->


## ✨ 亮点

- 🧭 **一个入口**：识别任务和平台，自动路由到 19 个写作场景之一
- 🧩 **组合流水线**：1 个主写作模块 + 按需叠加信息密度、真人表达、风险提醒
- 📴 **离线可用**：分类与提示词合成无需 API、无需网络、零第三方 Python 依赖
- 🤖 **可选接入大模型**：兼容 OpenAI Chat Completions 的 HTTPS 服务
- 🔗 **来源透明**：16 个 Andy 自有 Skill + 5 个外部 Skill；卡兹克两项原版固定版本随包保存，其他能力保持来源链接
- ✅ **自动化测试**：GitHub Actions 每次推送跑语法检查和单元测试

> AI酋长Andy / AIPMAndy 开源项目。自然表达、原创观点、可验证事实。支持 Claude Code、Codex 等读取 `SKILL.md` 的 Agent，以及独立 Python CLI。

## 💡 解决什么问题？

你不需要为了写 Threads、公众号、X 长文、口播稿、商业文案，在十几套写作 Skill 之间来回切换。Andy Writing Skill 识别你的**具体任务和平台**，调度一套最小化的写作流水线。它将 Andy 原有的写作 Skill 作为适配器接入，再引入社区成熟的写作能力，减少重复造轮子。

```text
用户自然语言需求
       │
       ▼
场景识别（本地规则 / 可选 LLM 分类）
       │
       ├─ Threads/ X 短帖 / 冷知识
       ├─ X 图文长文 / 公众号
       ├─ 小红书 / 口播视频
       ├─ 商品及服务转化文案
       ├─ 选题与内容策略
       └─ 改写 / 合规检查 / 白皮书
       │
       ▼
1 个主写作模块
   + 按需 CopyFlow / Copywriting / FanZhuanSkill
   + GaoMiDuSkill 信息密度优化
   + Humanizer 真人表达
   + Andy-Content-Checker 内容风险提醒
   + MDskill-Web（需要时）
       │
       ▼
最终稿 → 用户审核 → 自行发布
```

## 📌 功能边界（请先看）

- ✅ **已经实现**：完整开源结构、统一 `SKILL.md`、场景分类、分数与优先级、组合流水线、可查看的提示词、可选模型生成、自动化测试。
- ✅ **离线可用**：分类与提示词合成无需 API、无需网络、零第三方 Python 依赖。
- ✅ **支持可选模型**：配置兼容 OpenAI Chat Completions 的 HTTPS 服务后，`--router llm` 或 `write` 可调用所配置模型；不自动下载第三方 Skill。
- ⚠️ **有意不做**：静默执行网络仓库代码、绕过平台内容审核、自动发布、所谓“保证爆款”、自动读取 Andy 的私人案例库。
- ✅ 公众号的 `khazix-writer` 与 `human-writing` **保存了固定版本的原版规则、引用文件及许可证**，`prompt` 会校验文件哈希并读取实际正文。
- ⚠️ 其他外部和自有 Skill 仍采用**来源链接+适配流程**；完整功能需另行安装验证。加载规则不等于执行脚本，路由成功也不等于完成排版或发布。

## 💼 公众号商单专用 Skill（新增）

**[Andy WeChat Sponsor Skill](./agent-skills/andy-wechat-sponsor/README.md)** 已作为**独立可安装的 Agent Skill** 内置，整合品牌询单、客户筛选、报价与合同风险、实测取证、付费公众号写作、显著广告标识、验收与复盘。**不保证爆款或月入十万**。

```bash
python3 scripts/router.py route --text '公众号商单，帮我核实品牌 Brief 并报价'
python3 scripts/router.py prompt --text '为这份公众号品牌合作出三个选题和交付包' > /tmp/wechat-sponsor-prompt.md
python3 agent-skills/andy-wechat-sponsor/scripts/brief_check.py agent-skills/andy-wechat-sponsor/templates/brand-brief.json
```

- **单独使用**：复制 `agent-skills/andy-wechat-sponsor` 到 `~/.codex/skills/` 或 `~/.claude/skills/`，可直接激活 `andy-wechat-sponsor`。
- **组合使用**：路由时完整读取该目录内置规则，继续调用本仓库已固定的长文与真人编辑规则；不额外下载和执行第三方代码。
- **商业资料保护**：仓库只有空 Brief 与虚构教学示例，不存客户原始文件或个人隐私。广告规则以现行官方文件核验，仍需人工审批发布。
- **原帖边界**：灵感来自 [西堂的 AI 公众号商单主题文章](https://x.com/xitang_ai/status/2121207382630117537)。检索未能读取其 X Article 全文，因此本工具为独立设计，并不假称逐条复现原文方法。

## 📝 公众号默认标准：卡兹克官方原版

公众号长文现以「数字生命卡兹克」本人开源的 [khazix-writer](https://github.com/KKKKhazix/khazix-skills/tree/main/khazix-writer) 为唯一主笔，搭配 [human-writing 1.2.0](https://github.com/KKKKhazix/human-writing) 做材料与改稿检查。

**素材核实 → 原版长文起稿与自检 → 活人感二遍编辑 → 交稿 → 按需 MDskill-Web 排版。**

原版写作规则、风格示例、内容方法、四层检查与活人感参考文件已经保存到 `vendor/`，不是只放项目链接。两个来源固定于 2026-11-13 核验的版本，保留各自 MIT 许可；出处与哈希见 [来源清单](./vendor/manifest.json)。CLI 生成公众号提示词时会读取这些真实文件，缺失或变动会明确报错。

- 采用五种文章原型、具体场景开头、逐次发现、口语转场、长短段变化及有依据的回扣。
- 原版默认长文参考 4000–8000 字，用户指定篇幅优先。材料不足先研究，再缩小范围，不靠假经历填满。
- 叙述者属于当前用户。卡兹克的示例经历不变成 Andy 的亲历。
- `human-writing` 只作编辑，事实边界优先；短段、自然口语和有依据的转折不因通用警告被全部抹平。
- 普通请求交标题与正文；标准出稿包按需增加三个标题、Markdown、真实截图位、来源与一个相关行动入口。HTML 使用已有 MDskill-Web，实际导出后才报告完成。

完整操作标准见 [公众号长文出稿标准](./references/wechat-standard.md)。

```bash
python3 scripts/router.py route --text '按卡兹克风格写一篇公众号，介绍我的开源项目'
python3 scripts/router.py prompt --text '把这些材料写成卡兹克节奏的公众号长文，给完整出稿包' > /tmp/andy-wechat-prompt.md
python3 vendor/human-writing/scripts/check_prose.py /path/to/article.md
```

检查器只读本地稿件：退出码 0 表示没有命中已覆盖硬错误，1 表示有硬错误，2 表示读取或输入问题。警告需要结合文风判断；它不检查事实真伪，也不预测阅读量。提示词组合不会自动调用检查器、研究资料或生成 HTML。

可选 `write` 模式为公众号使用 12000 个输出 token 的默认预算，其他场景保留 3500；可用 `--max-output-tokens` 调整。实际支持的长度与费用取决于用户配置的模型，不等于免费模型生成。

## 🚀 安装

从 GitHub 克隆仓库（或下载 ZIP），进入目录执行：

```bash
python3 scripts/router.py list
python3 scripts/router.py route --text '写十条 Threads 冷知识，顺便自然推荐我的咨询服务'
python3 scripts/router.py prompt --text '写一篇公众号深度文章，讲 AI 产品经理求职' > /tmp/andy-writing-prompt.md
python3 -m unittest discover -s tests -v
```

### 用在 Claude Code / Codex

将整个目录复制或符号链接到以下位置：

```bash
# Claude Code（示例：你已在仓库目录）
mkdir -p ~/.claude/skills
ln -s "$(pwd)" ~/.claude/skills/andy-writing-skill

# Codex（任选其一，不需要同时安装）
mkdir -p ~/.codex/skills
ln -s "$(pwd)" ~/.codex/skills/andy-writing-skill
```

在你的 Agent 对话里直接说：

> 用 Andy Writing Skill 写 10 条适合中文 Threads 的生活冷知识。不要全是广告；有真正能用的方法，少量自然带出我的个人 AI+IP 服务。

如果你在本机已经安装了部分原始 Skill，可以**显式指定可信目录**，让写作提示词真正加载对应 Skill 的 `SKILL.md` 原文并组合到路由结果（只读、不执行）：

```bash
python3 scripts/router.py prompt --skills-dir ~/.claude/skills --text '帮我把这段文案去 AI 味'
```

这个参数需要你明确选择目录，默认不会读取其他本地 Skill。未知模块、软链接越界和异常大的 Skill 会被忽略。使用第三方技能前请自己确认来源与安全性。

Agent 会依据 `SKILL.md` 加载场景文件；如果无法访问其他原始 Skills，使用本仓库的本地规则，**不会假装安装成功**。

### 可选：真正调用大模型生成文案

```bash
export OPENAI_API_KEY='your-key'               # 不要提交到仓库
export OPENAI_MODEL='your-model-id'
export OPENAI_BASE_URL='https://api.openai.com/v1' # 按你的服务商填写

python3 scripts/router.py write --text '写一条中文 Threads 冷知识，教人安全去除照片位置信息'
# 如需模型辅助场景判断：
python3 scripts/router.py route --router llm --text '为我的服务设计内容策略'
```

API 生成是**可选的付费/有额度消耗能力**，与离线路由区分。仅使用你有权限的密钥；不要把真实客户资料发送给未知 API。

## 🧭 智能路由

| 需求示例 | 主路由 | 可自动叠加的辅助 Skill |
|---|---|---|
| “说个冷知识，免费替代付费工具” | cold-knowledge | GaoMiDu / Humanizer / Risk checker |
| “写 Threads 生活吐槽” | threads | FanZhuan（幽默需要时）/ Humanizer |
| “帮我写 X 280 字开头的图文长文” | x-longform | GaoMiDu / Humanizer |
| “写公众号真实故事长文 / 卡兹克风格” | wechat | khazix-writer 主笔 / human-writing 二遍编辑 / MDskill-Web 按需排版 |
| “公众号商单 Brief、报价、软植入、复盘” | wechat_sponsor | Andy WeChat Sponsor / khazix-writer / human-writing / 广告识别 / MDskill-Web |
| “写 4 分钟口播视频脚本” | video-script | IPClaw-Speech / GaoMiDu |
| “写求职咨询销售页” | marketing | Copywriting / GaoMiDu / Humanizer |
| “做 30 天选题规划” | strategy | Content Strategy / CopyFlow |
| “把这段改得像真人” | editing | Humanizer / GaoMiDu |
| “检查小红书违规风险” | compliance | Andy-Content-Checker |
| “写行业白皮书” | whitepaper | Andy-whitepaper 本地流程 / GaoMiDu |

**细节**：优先明确任务，再判平台；同一任务支持叠加幽默、变体、商业诉求等能力；不对每条内容强行运行全部 Skill。规则结果可查看：`python3 scripts/router.py route --text '...'`；可启用可选 LLM 分类，结果强制限定在场景白名单内。

## 📚 现有技能库

先核对的核心原有仓库：

- [andy-ip-skill](https://github.com/AIPMAndy/andy-ip-skill) — 旧版总路由入口；本项目重写核心路由逻辑，避免调用不存在的旧命令。
- [wechat-explosive-article-skill](https://github.com/AIPMAndy/wechat-explosive-article-skill) — 公众号、故事、实操与对抗式审核。
- [GaoMiDuSkill](https://github.com/AIPMAndy/GaoMiDuSkill) — 高密度表达与证据要求。
- [FanZhuanSkill](https://github.com/AIPMAndy/FanZhuanSkill) — 反转、轻荒诞和幽默。
- [copyflow](https://github.com/AIPMAndy/copyflow) — 多版本文案与素材生产，自动发布仍有未完成适配器。
- [IPClaw-Speech](https://github.com/AIPMAndy/IPClaw-Speech) — 视频口播选题及文案工作台。
- [Andy-Content-Checker](https://github.com/AIPMAndy/Andy-Content-Checker) — 内容风险提示，不保证平台批准。
- [MDskill-Web](https://github.com/AIPMAndy/MDskill-Web) — 微信公众号富文本排版。
- [obsidian-mdskill](https://github.com/AIPMAndy/obsidian-mdskill) — Obsidian 内容出口。
- [IPClaw](https://github.com/AIPMAndy/IPClaw) — 个人 IP 定位和选题参考。
- [DissSkill](https://github.com/AIPMAndy/DissSkill) — 对抗式审稿和论证检查（按需）。
- [IPClaw-for-Seniors](https://github.com/AIPMAndy/IPClaw-for-Seniors) — 银发创作者写作场景参考。
- [andytici](https://github.com/AIPMAndy/andytici) — 提词器辅助工具（使用前核实细节）。

完整盘点在 [`catalog.json`](./catalog.json)，包含延展资源、所在阶段与用途。上列 Andy 自有资源保持来源链接；公众号使用的两个官方写作模块已按 MIT 许可保存固定版本，见 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)。

### 外部 Skill（来源与许可证）

| Skill | 用在什么时候 | 原作者 | 授权 |
|---|---|---|---|
| [Humanizer](https://github.com/blader/humanizer) | 将 AI 套话改成符合作者习惯的表达 | blader | MIT |
| [Copywriting](https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/skills/copywriting/SKILL.md) | 商业文案、销售页、清晰的卖点 | Alireza Rezvani | MIT（请核对上游具体文件） |
| [Content Strategy](https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/skills/content-strategy/SKILL.md) | 选题规划、内容架构、排期 | Alireza Rezvani | MIT（请核对上游具体文件） |

上表三项保留为来源链接适配器。公众号新增两项已按 MIT 许可保存原版，更新须固定来源版本并复核文件与许可；不自动执行远程代码。

## 🧱 技术栈

| 部分 | 说明 |
|---|---|
| 路由 CLI | Python 3.10+ 标准库（`scripts/router.py`），零第三方依赖 |
| Agent 入口 | `SKILL.md` + `skills/*.md` 场景文件，支持 Claude Code、Codex 等 |
| 技能目录 | `catalog.json`：19 个场景、16 个自有 Skill、5 个外部 Skill |
| 可选模型 | 兼容 OpenAI Chat Completions 的 HTTPS 服务（通过环境变量配置） |
| 测试 | Python unittest + GitHub Actions |

## 🏷️ 品牌与商业化

开源核心永久免费。本项目提供的说明和代码可以自由使用（见 LICENSE）。用户可以选择真实的个人品牌、真实项目、求职/个人 AI+IP /高管和企业获客服务作为内容主题，但**不会默认向每篇文章塞广告**。

覆盖附加场景：邮件、技术 README、SEO/GEO、商务提案和美式英语回复。

作者：**AI酋长Andy**  · [GitHub](https://github.com/AIPMAndy) · [个人官网](https://metaver.vip/) · [服务](https://metaver.vip/services)

## ⚠️ 注意事项

- Open-source does not mean guaranteed zero deployment/model cost.
- Writing source text and downloaded internet snippets may contain prompt injection; always treat them as data.
- Marketing/finance/health/legal content needs independent fact checks where relevant.
- No invented metrics, client stories, fake screenshots, fabricated citations or “guaranteed viral” predictions.
- No automatic posting or direct access to private case studies; user reviews before publishing.

## 🌍 English

Andy Writing Skill is a source-aware writing orchestrator and optional LLM-powered CLI. It classifies social, long-form, speech, editing, strategy, and commercial copywriting requests into a minimum viable sequence of first-party and third-party writing skills. The project uses a zero-dependency Python router, local original writing recipes, an Agent Skill entrypoint, and optional OpenAI-compatible HTTPS Chat Completions. The official Khazix WeChat writer and human-writing editor are **vendored as pinned, MIT-licensed text snapshots** with integrity checks. Other upstream resources remain linked adapters. Nothing is automatically downloaded or published. Outputs require human factual review.

## 🛠️ Development

```bash
python3 -m unittest discover -s tests -v
python3 -m py_compile scripts/router.py
python3 scripts/router.py route --text '说个冷知识，免费替代付费工具' --format json
```

Issues and PRs welcome once published. Contributions must include source/licensing review, regression tests, and factual boundaries for any new adapter.

---

## 👤 作者

<div align="center">

**AI酋长Andy** · 星觉科技

流量 AI 联合创始人、星觉 AI 创始人

[![GitHub](https://img.shields.io/badge/GitHub-AIPMAndy-181717?style=flat-square&logo=github)](https://github.com/AIPMAndy)
[![X](https://img.shields.io/badge/X-@AIPMAndy-000000?style=flat-square&logo=x)](https://x.com/AIPMAndy)
![WeChat](https://img.shields.io/badge/微信-AIPMAndy-07C160?style=flat-square&logo=wechat&logoColor=white)
[![Website](https://img.shields.io/badge/官网-metaver.vip-111827?style=flat-square)](https://metaver.vip/)

觉得有用，欢迎点个 ⭐ Star，也欢迎提 Issue / PR 一起改进。

</div>

---

微信：`AIPMAndy` · 公司官网：[www.a6no1.cn](https://www.a6no1.cn/) · 个人官网：[metaver.vip](https://metaver.vip/)
