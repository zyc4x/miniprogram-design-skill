# Miniprogram Design Skill

为原生微信小程序提供两套中文设计规范，涵盖页面布局、WXSS 变量、组件状态和交互。可以安装一个 Skill 随任务切换风格，也可以只复制一份 `DESIGN.md`。

| 风格与文件 | 适合的场景 | 首屏设计 |
| --- | --- | --- |
| [Apple · DESIGN.md](styles/apple/DESIGN.md) | 账单概览、产品展示、内容详情 | 用大标题、留白和真实结果突出一个对象，明细按行展开 |
| [DeepSeek · DESIGN.md](styles/deepseek/DESIGN.md) | 快速记录、任务创建、搜索 | 将输入与提交集中在一个浅色面板，列表用细线分隔 |

## 方式一 · 安装 Skill

以 Codex 为例，在本仓库根目录执行以下命令。若已安装同名 Skill，先检查现有目录中的自定义修改。

```sh
mkdir -p ~/.codex/skills/miniprogram-design
cp -R SKILL.md styles rules ~/.codex/skills/miniprogram-design/
```

Skill 包含[原生开发规范](rules/wechat-rules.md)和[验收规范](rules/acceptance.md)。预览默认聚焦一个代表页，需要完整验收时请明确提出。

示例 prompt：

```
$miniprogram-design 使用 deepseek 风格生成三版不同设计的 ui 效果图给我看看，每一版都有首页，账单和结算页面方便我做对比
```

## 方式二 · 只复制 DESIGN.md

点击表格中的风格链接，打开原始文件（Raw），把包含顶部变量的完整内容保存到小程序项目根目录的 `DESIGN.md`。也可以直接复制文件，例如：

```sh
cp -i styles/deepseek/DESIGN.md /path/to/your-project/DESIGN.md
```

将目标路径换成你的项目路径。无需安装 Skill 或复制其他文件。

示例 prompt：

```
根据当前的 DESIGN.md 生成三版不同设计的 ui 效果图给我看看，每一版都有首页，账单和结算页面方便我做对比
```

## 实例 · AA Bill 原版与 Codex、DeepSeek 各三版效果图对比

### 实际效果

每张图从左到右依次为首页、账单页和结算页。点击图片可查看大图。

#### Codex 生成

| 原版 · 青绿色卡片 | A 版 · 突出新建活动入口 |
| :---: | :---: |
| [![原版首页、账单和结算页](example/example.png)](example/example.png) | [![A 版首页、账单和结算页](example/codex-A.png)](example/codex-A.png) |
| **B 版 · 首屏突出最近活动和我的分摊** | **C 版 · 紧凑列表，结算先看成员收支** |
| [![B 版首页、账单和结算页](example/codex-B.png)](example/codex-B.png) | [![C 版首页、账单和结算页](example/codex-C.png)](example/codex-C.png) |

#### DeepSeek 生成

| 原版 · 青绿色卡片 | A 版 · 澄空，首页直接输入活动名称 |
| :---: | :---: |
| [![原版首页、账单和结算页](example/example.png)](example/example.png) | [![DeepSeek A 版澄空的首页、账单和结算页](example/deepseek-A-澄空.png)](example/deepseek-A-澄空.png) |
| **B 版 · 账本，用时间线展示消费明细** | **C 版 · 任务卡，突出待收金额和转账进度** |
| [![DeepSeek B 版账本的首页、账单和结算页](example/deepseek--B-账本.png)](example/deepseek--B-账本.png) | [![DeepSeek C 版任务卡的首页、账单和结算页](example/deepseek--C-任务卡.png)](example/deepseek--C-任务卡.png) |

## 适用范围

两套规范均为独立整理的非官方设计参考，与 Apple、DeepSeek 和微信无隶属关系。官网观察值与小程序适配建议在文档中分别标注。请在目标设备上复核渲染与交互。

本项目采用 [MIT 许可证](LICENSE)。第三方商标及品牌素材归各自权利人所有。
