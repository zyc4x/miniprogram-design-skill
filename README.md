# Miniprogram Design Skill

**为原生微信小程序提供多种设计规范**

告诉 AI 用户打开页面后最想看什么、要完成什么操作，它就能按对应的设计规范生成效果图、编写 WXML 和 WXSS，或评审现有界面。你可以先对比几版设计，选定方向后再修改代码。

[选择设计风格](#选择设计风格) · [快速开始](#快速开始) · [查看 DeepSeek 风格效果图](#效果图对比)

## 选择设计风格

每种风格都有一份独立的 **`DESIGN.md`**。这份 Markdown 文件在开头列出颜色、字号、间距等设计变量，正文说明如何布局页面、处理组件状态，以及如何在微信小程序中适配不同屏幕。

按页面的主要任务选择风格。例如，快速记账可以用 DeepSeek 风格把输入和提交放在一起，核对多笔账单则可以用 GitHub 风格集中展示筛选项和记录状态。

| 设计规范 | 适合的页面 | 设计重点 |
| --- | --- | --- |
| [Apple · DESIGN.md](styles/apple/DESIGN.md) | 账单总览、产品展示、内容详情 | 用大标题和留白突出关键结果，下方分行展示明细 |
| [DeepSeek · DESIGN.md](styles/deepseek/DESIGN.md) | 快速记账、任务创建、搜索 | 将输入和提交放在同一面板，用细线分隔列表项 |
| [Gemini · DESIGN.md](styles/gemini/DESIGN.md) | 对话首页、写作助手、灵感记录 | 用居中短提示和留白引导输入，提交后突出最近结果 |
| [GitHub · DESIGN.md](styles/github/DESIGN.md) | 任务列表、工单管理、账单核对 | 将新建和筛选放在列表上方，逐行展示标题、编号、状态和时间 |
| [Hugging Face · DESIGN.md](styles/huggingface/DESIGN.md) | 资源目录、模板库、素材搜索 | 先搜索、筛选和排序，再用两行卡片对比资源来源和属性 |

## 快速开始

### 方式一 · 在 Codex 中安装 Skill

适合在多个项目中复用，或按页面切换风格。[Skill](SKILL.md) 还包含[原生开发规范](rules/wechat-rules.md)和[验收规范](rules/acceptance.md)。

在本仓库根目录执行以下命令。如果已安装同名 Skill，请先检查并备份自定义修改。

```sh
mkdir -p ~/.codex/skills/miniprogram-design
cp -R SKILL.md styles rules ~/.codex/skills/miniprogram-design/
```

在小程序项目中新开 Codex 会话，输入以下提示词。

```text
$miniprogram-design 用 DeepSeek 风格为分账小程序生成三版不同的设计。
每版都展示首页、账单页和结算页，使用同一组数据，方便对比。
```

使用新增风格时，可以在提示词中直接指定 Skill 目录下的规范文件。例如，按 GitHub 风格改版工单列表。

```text
$miniprogram-design 请先读取本 Skill 目录下的 styles/github/DESIGN.md。
按 GitHub 风格改版工单列表，保留现有筛选逻辑，突出每条工单的状态和更新时间。
```

### 方式二 · 直接使用 DESIGN.md

如果项目只用一种风格，从[上表](#选择设计风格)下载对应的 `DESIGN.md`，将完整文件放到小程序项目根目录即可，无需安装 Skill。

```text
请先阅读项目根目录的 DESIGN.md，按其中的规范为分账小程序生成三版不同的设计。
每版都展示首页、账单页和结算页，使用同一组数据，方便对比。
```

> **预览提示**　Skill 默认先预览一个代表页。需要多页对比时，像示例一样列出页面。需要完整验收时，请在提示词中明确说明。

## 效果图对比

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
| [![DeepSeek B 版账本的首页、账单和结算页](example/deepseek--B-账本.png)](example/deepseek--B-账本.png) | [![DeepSeek C 版任务卡的首页、账单和结算页](example/deepseek--C-任务卡.png)](example/deepseek--C-任务卡.png) |

## 说明与许可

本项目独立整理了五套非官方设计规范，与所涉及的品牌及微信均无隶属关系。官网观察值与小程序适配建议在文档中分别标注。请在目标设备上复核渲染与交互。

本项目采用 [MIT 许可证](LICENSE)。第三方商标及品牌素材归各自权利人所有。
