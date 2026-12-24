# Miniprogram Design Skill

**一句话，为同一个原生微信小程序生成不同风格的页面。**

内置 15 套风格，可先对比效果图，再生成 WXML 和 WXSS，或评审已有界面。

```text
$miniprogram-design 用 Apple、DeepSeek 和 Linear 分别设计一个分账首页。
保持活动、人数、金额和操作入口一致，放在同一个 HTML 中，支持去色对比。
```

[选择设计风格](#选择设计风格) · [快速开始](#快速开始) · [添加自定义风格](#添加自定义风格) · [查看 DeepSeek 风格效果图](#效果图对比)

## 选择设计风格

每种风格都有一份独立的 **`DESIGN.md`**。这份 Markdown 文件在开头列出颜色、字号、间距等设计变量，正文说明如何布局页面、处理组件状态，以及如何在微信小程序中适配不同屏幕。

下表列出 15 套内置风格，完整目录见 [styles/](styles/)。按页面的主要任务选择风格。例如，快速记账可以用 DeepSeek 风格把输入和提交放在一起，核对多笔账单则可以用 GitHub 风格集中展示筛选项和记录状态。

| 设计规范 | 适合的页面 | 设计重点 |
| --- | --- | --- |
| [Apple · DESIGN.md](styles/apple/DESIGN.md) | 账单总览、产品展示、内容详情 | 用大标题和留白突出关键结果，下方分行展示明细 |
| [DeepSeek · DESIGN.md](styles/deepseek/DESIGN.md) | 快速记账、任务创建、搜索 | 将输入和提交放在同一面板，用细线分隔列表项 |
| [Gemini · DESIGN.md](styles/gemini/DESIGN.md) | 对话首页、写作助手、灵感记录 | 用居中短提示和留白引导输入，提交后突出最近结果 |
| [GitHub · DESIGN.md](styles/github/DESIGN.md) | 任务列表、工单管理、账单核对 | 将新建和筛选放在列表上方，逐行展示标题、编号、状态和时间 |
| [Hugging Face · DESIGN.md](styles/huggingface/DESIGN.md) | 资源目录、模板库、素材搜索 | 先搜索、筛选和排序，再用两行卡片对比资源来源和属性 |
| [Airbnb · DESIGN.md](styles/airbnb/DESIGN.md) | 旅行、活动与服务目录 | 双列封面与图下信息，窄屏改单列 |
| [豆瓣 · DESIGN.md](styles/douban/DESIGN.md) | 书影音、兴趣记录 | 栏目计数配小封面，标题与摘要分层 |
| [Duolingo · DESIGN.md](styles/duolingo/DESIGN.md) | 学习、打卡 | 聚焦下一步，按键与底座联动 |
| [Gumroad · DESIGN.md](styles/gumroad/DESIGN.md) | 商品、作品目录 | 黑边框、大标题和高对比操作 |
| [Headspace · DESIGN.md](styles/headspace/DESIGN.md) | 日常练习、习惯养成 | 暖色区域引导继续，其他选项纵排 |
| [Linear · DESIGN.md](styles/linear/DESIGN.md) | 工作队列、协作工具 | 深色紧凑列表，编号与状态列对齐 |
| [MUJI · DESIGN.md](styles/muji/DESIGN.md) | 生活清单、日记 | 日期先于名称，平铺条目 |
| [Notion · DESIGN.md](styles/notion/DESIGN.md) | 文档、笔记 | 章节标题与一级缩进组织内容 |
| [Spotify · DESIGN.md](styles/spotify/DESIGN.md) | 合集、课程 | 深色封面与连续队列，突出继续操作 |
| [Teenage Engineering · DESIGN.md](styles/teenage-engineering/DESIGN.md) | 计数、设备、库存 | 读数与单位成组，功能键和编号列对齐 |

## 2.1 稳定版

[Skill](SKILL.md) 版本为 `2.1.0`，负责风格选择、预览和交付流程。独立设计文件的 `version: "2.1"` 表示结构版本，包含 18 个基础 WXSS 映射、七类页面构图和十项风格检查。更新 Skill 无需同步修改项目里的设计文件。

- 明确页面和数量时一次展示。只换色时保留布局，跨风格设计可去色比较阅读顺序、分组和主操作位置。
- 检查实际点击区域至少 44 × 44 逻辑像素，系统浅色与深色下分别检查浮层正文和按钮。单主题风格可以保持原配色。
- [演示页](examples/demo.md)和[自动化取证示例](examples/probe.md)按需读取。HTML 模拟预览与微信实际渲染分别标注。

## 快速开始

### 方式一 · 在 Codex 中安装 Skill

适合在多个项目中复用，或按页面切换风格。[Skill](SKILL.md) 还包含[原生开发规范](rules/wechat-rules.md)和[验收规范](rules/acceptance.md)。

在本仓库根目录执行以下命令。更新已有安装时，将 `skill_dir` 设为原安装目录（例如 `~/.codex/skills/miniprogram-design-skill`），先备份自定义修改，再执行复制。

```sh
skill_dir="$HOME/.codex/skills/miniprogram-design"
mkdir -p "$skill_dir"
cp -R SKILL.md styles rules examples "$skill_dir/"
```

在小程序项目中新开 Codex 会话。Skill 会从安装目录下的 `styles/*/DESIGN.md` 发现可用风格。你可以直接指定风格，未指定时优先沿用项目根目录的 `DESIGN.md`，否则根据页面任务自动选择。

**查看已安装的风格并获取推荐**

```text
$miniprogram-design 列出可用风格，为需要按状态筛选的工单列表推荐一种，并说明理由。
```

**同一风格，比较不同布局**

```text
$miniprogram-design 用 DeepSeek 风格为分账小程序生成三版不同的设计。
每版都展示首页、账单页和结算页，使用同一组数据，方便对比。
```

**同一页面，比较不同风格**

```text
$miniprogram-design 分别用 Apple、DeepSeek 和 GitHub 风格预览账单页。
保持账单数据和筛选状态一致，说明各版如何突出金额与明细。
```

### 方式二 · 直接使用 DESIGN.md

查看所需要的风格并下载对应的 `DESIGN.md`，将完整文件放到小程序项目根目录即可，无需安装 Skill。

```text
请先阅读项目根目录的 DESIGN.md，按其中的规范为分账小程序生成三版不同的设计。
每版都展示首页、账单页和结算页，使用同一组数据，方便对比。
```

> **预览提示**　Skill 默认先预览一个代表页。需要多页对比时，像示例一样列出页面。需要完整验收时，请在提示词中明确说明。

## 添加自定义风格

在 Skill 的 `styles/` 下新建一个目录并放入 `DESIGN.md`，无需修改 `SKILL.md`。

建议从最接近目标的规范复制一份，例如将 [DeepSeek](styles/deepseek/DESIGN.md) 复制到 `styles/ink-paper/DESIGN.md`。更新名称、来源、主题、变量及 A–F 各节，保留当前结构和映射。按真实任务定义阅读顺序、组件形态与操作路径，去色后再与原风格比较。

```text
$miniprogram-design 用 ink-paper 风格评审文章详情页，说明使用了哪份规范。
```

## 效果图对比

以下历史示例用于比较布局，不代表 2.1 的真机验收结果。

以下是 **AA Bill 分账小程序**的原版，以及 Codex 和 DeepSeek 按 DeepSeek 风格各自生成的三版设计。每张图从左到右依次为**首页、账单页、结算页**，点击可查看大图。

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

## 社区
[![LINUX DO community](https://img.shields.io/badge/LINUX-DO-FFB003.svg)](https://linux.do/)

## 说明与许可

本项目独立整理了多套非官方设计规范，与所涉及的品牌及微信均无隶属关系。官网观察值与小程序适配建议在文档中分别标注。请在目标设备上复核渲染与交互。

本项目采用 [MIT 许可证](LICENSE)。第三方商标及品牌素材归各自权利人所有。
