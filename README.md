# Miniprogram Design Skill

**一句话，为同一个原生微信小程序生成不同风格的页面。**

内置 25 套风格 · Skill `v2.1.0` · 规范结构 `v2.1`

可先对比效果图，再生成 WXML 和 WXSS，或评审已有界面。

```text
用 miniprogram-design 分别按 Apple、DeepSeek 和 Linear 风格设计一个分账首页。
保持活动、人数、金额和操作入口一致，放在同一个 HTML 中，支持去色对比。
```

[快速开始](#快速开始) · [设计风格](#设计风格) · [添加自定义风格](#添加自定义风格) · [效果图对比](#效果图对比)

## 快速开始

### 方式一 · 安装 Skill（推荐）

包含 [Skill 入口](SKILL.md)、25 套风格以及[开发规范](rules/wechat-rules.md)和[验收规范](rules/acceptance.md)，安装后可在多个项目中复用。

**一键安装**（自动安装到 `.agents/skills` 并关联常用 AI 编码工具）：

```sh
npx skills add zyc4x/miniprogram-design-skill
```

**或手动安装**（克隆本仓库后在根目录执行，兼容支持 `~/.agents/skills` 的 Agent；如使用 Claude Code 等工具，改为对应的 `skills` 目录即可）：

```sh
skill_dir="$HOME/.agents/skills/miniprogram-design"
mkdir -p "$skill_dir"
cp -R SKILL.md styles rules "$skill_dir/"
```

安装后在小程序项目中直接描述需求即可（支持显式触发的工具也可使用 `$miniprogram-design` 或 `/miniprogram-design`）：

```text
# 同一风格，比较不同布局
用 miniprogram-design 按 DeepSeek 风格为分账小程序生成三版设计，展示首页、账单页和结算页，使用同一组数据对比。

# 同一页面，比较不同风格
用 miniprogram-design 分别按 Apple、DeepSeek 和 GitHub 风格预览账单页，保持数据和筛选状态一致。
```

> 未指定风格时，优先沿用项目根目录的 `DESIGN.md`，否则按页面任务自动选择；默认先预览一个代表页，需要多页对比或完整验收时在提示词中说明即可。

### 方式二 · 直接使用单份 DESIGN.md

无需安装 Skill。下载对应风格的 `DESIGN.md` 放到小程序项目根目录，在对话中让 AI 先阅读该文件再生成或评审页面即可。

## 设计风格

每种风格对应一份独立的 **`DESIGN.md`**（完整目录见 [styles/](styles/)），包含设计变量、页面构图、组件状态和微信小程序适配规则。点击任意预览卡片或链接查看完整规范。

| 风格预览 | 风格预览 |
| :---: | :---: |
| [![Apple 风格预览](previews/apple.png)](styles/apple/DESIGN.md)<br>[Apple · DESIGN.md](styles/apple/DESIGN.md) · 账单总览、产品展示、内容详情 | [![DeepSeek 风格预览](previews/deepseek.png)](styles/deepseek/DESIGN.md)<br>[DeepSeek · DESIGN.md](styles/deepseek/DESIGN.md) · 快速记账、任务创建、搜索 |
| [![Gemini 风格预览](previews/gemini.png)](styles/gemini/DESIGN.md)<br>[Gemini · DESIGN.md](styles/gemini/DESIGN.md) · 对话首页、写作助手、灵感记录 | [![GitHub 风格预览](previews/github.png)](styles/github/DESIGN.md)<br>[GitHub · DESIGN.md](styles/github/DESIGN.md) · 任务列表、工单管理、账单核对 |
| [![Hugging Face 风格预览](previews/huggingface.png)](styles/huggingface/DESIGN.md)<br>[Hugging Face · DESIGN.md](styles/huggingface/DESIGN.md) · 资源目录、模板库、素材搜索 | [![Airbnb 风格预览](previews/airbnb.png)](styles/airbnb/DESIGN.md)<br>[Airbnb · DESIGN.md](styles/airbnb/DESIGN.md) · 旅行、活动与服务目录 |
| [![豆瓣 风格预览](previews/douban.png)](styles/douban/DESIGN.md)<br>[豆瓣 · DESIGN.md](styles/douban/DESIGN.md) · 书影音、兴趣记录 | [![Duolingo 风格预览](previews/duolingo.png)](styles/duolingo/DESIGN.md)<br>[Duolingo · DESIGN.md](styles/duolingo/DESIGN.md) · 学习、打卡 |
| [![Gumroad 风格预览](previews/gumroad.png)](styles/gumroad/DESIGN.md)<br>[Gumroad · DESIGN.md](styles/gumroad/DESIGN.md) · 商品、作品目录 | [![Headspace 风格预览](previews/headspace.png)](styles/headspace/DESIGN.md)<br>[Headspace · DESIGN.md](styles/headspace/DESIGN.md) · 日常练习、习惯养成 |
| [![Linear 风格预览](previews/linear.png)](styles/linear/DESIGN.md)<br>[Linear · DESIGN.md](styles/linear/DESIGN.md) · 工作队列、协作工具 | [![MUJI 风格预览](previews/muji.png)](styles/muji/DESIGN.md)<br>[MUJI · DESIGN.md](styles/muji/DESIGN.md) · 生活清单、日记 |
| [![Notion 风格预览](previews/notion.png)](styles/notion/DESIGN.md)<br>[Notion · DESIGN.md](styles/notion/DESIGN.md) · 文档、笔记 | [![Spotify 风格预览](previews/spotify.png)](styles/spotify/DESIGN.md)<br>[Spotify · DESIGN.md](styles/spotify/DESIGN.md) · 合集、课程 |
| [![Teenage Engineering 风格预览](previews/teenage-engineering.png)](styles/teenage-engineering/DESIGN.md)<br>[Teenage Engineering · DESIGN.md](styles/teenage-engineering/DESIGN.md) · 计数、设备、库存 | [![Anthropic 风格预览](previews/anthropic.png)](styles/anthropic/DESIGN.md)<br>[Anthropic · DESIGN.md](styles/anthropic/DESIGN.md) · 深度阅读、资讯、研究报告 |
| [![Stripe 风格预览](previews/stripe.png)](styles/stripe/DESIGN.md)<br>[Stripe · DESIGN.md](styles/stripe/DESIGN.md) · 账单结算、套餐、财务核对 | [![Supabase 风格预览](previews/supabase.png)](styles/supabase/DESIGN.md)<br>[Supabase · DESIGN.md](styles/supabase/DESIGN.md) · 数据看板、后台配置、开发工具 |
| [![Vercel 风格预览](previews/vercel.png)](styles/vercel/DESIGN.md)<br>[Vercel · DESIGN.md](styles/vercel/DESIGN.md) · 状态监控、运维日志、技术文档 | [![Wise 风格预览](previews/wise.png)](styles/wise/DESIGN.md)<br>[Wise · DESIGN.md](styles/wise/DESIGN.md) · 汇率换算、报价单、费用计算器 |
| [![Slack 风格预览](previews/slack.png)](styles/slack/DESIGN.md)<br>[Slack · DESIGN.md](styles/slack/DESIGN.md) · 团队协作、工作流通知、套餐权益 | [![Cloudflare 风格预览](previews/cloudflare.png)](styles/cloudflare/DESIGN.md)<br>[Cloudflare · DESIGN.md](styles/cloudflare/DESIGN.md) · 安全防护、网络诊断、告警通知 |
| [![IKEA 风格预览](previews/ikea.png)](styles/ikea/DESIGN.md)<br>[IKEA · DESIGN.md](styles/ikea/DESIGN.md) · 商品选品、规格目录、门店库存 | [![Figma 风格预览](previews/figma.png)](styles/figma/DESIGN.md)<br>[Figma · DESIGN.md](styles/figma/DESIGN.md) · 设计协作、模板市场、组件评审 |
| [![Raycast 风格预览](previews/raycast.png)](styles/raycast/DESIGN.md)<br>[Raycast · DESIGN.md](styles/raycast/DESIGN.md) · 效率指令、快捷检索、更新日志 | |

## 添加自定义风格

在 Skill 的 `styles/` 下新建目录并放入 `DESIGN.md`（可从 [DeepSeek](styles/deepseek/DESIGN.md) 等相近风格复制修改），Skill 会自动发现，无需修改 `SKILL.md`。

## 效果图对比

以下历史示例展示 **AA Bill 分账小程序**原版与按 DeepSeek 风格生成的三版设计（仅用于布局对比，不代表真机验收结果）。每张图从左到右依次为**首页、账单页、结算页**，点击可查看大图。

### Codex 生成

| 原版 · 青绿色卡片 | A 版 · 突出新建活动入口 |
| :---: | :---: |
| [![原版首页、账单和结算页](example/example.png)](example/example.png) | [![A 版首页、账单和结算页](example/codex-A.png)](example/codex-A.png) |
| **B 版 · 首屏突出最近活动和我的分摊** | **C 版 · 紧凑列表，结算先看成员收支** |
| [![B 版首页、账单和结算页](example/codex-B.png)](example/codex-B.png) | [![C 版首页、账单和结算页](example/codex-C.png)](example/codex-C.png) |

### DeepSeek 生成

| 原版 · 青绿色卡片 | A 版 · 澄空，首页直接输入活动名称 |
| :---: | :---: |
| [![原版首页、账单和结算页](example/example.png)](example/example.png) | [![DeepSeek A 版澄空的首页、账单和结算页](example/deepseek-A-澄空.png)](example/deepseek-A-澄空.png) |
| **B 版 · 账本，用时间线展示消费明细** | **C 版 · 任务卡，突出待收金额和转账进度** |
| [![DeepSeek B 版账本的首页、账单和结算页](example/deepseek-B-账本.png)](example/deepseek-B-账本.png) | [![DeepSeek C 版任务卡的首页、账单和结算页](example/deepseek-C-任务卡.png)](example/deepseek-C-任务卡.png) |

## 社区与许可

[![LINUX DO community](https://img.shields.io/badge/LINUX-DO-FFB003.svg)](https://linux.do/)

本项目独立整理了多套非官方设计规范，与所涉及的品牌及微信均无隶属关系，请在目标设备上复核渲染与交互。采用 [MIT 许可证](LICENSE)，第三方商标及品牌素材归各自权利人所有。
