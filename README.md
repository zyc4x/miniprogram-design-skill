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

在小程序项目中新开会话，指定风格和页面。例如：

> $miniprogram-design 用 Apple 风格改版账单首页。首屏突出本月结余，保留筛选和明细入口。先用同一组数据预览改版前后效果。

Skill 包含[原生开发规范](rules/wechat-rules.md)和[验收规范](rules/acceptance.md)。预览默认聚焦一个代表页，需要完整验收时请明确提出。

## 方式二 · 只复制 DESIGN.md

点击表格中的风格链接，打开原始文件（Raw），把包含顶部变量的完整内容保存到小程序项目根目录的 `DESIGN.md`。也可以直接复制文件，例如：

```sh
cp -i styles/deepseek/DESIGN.md /path/to/your-project/DESIGN.md
```

将目标路径换成你的项目路径。无需安装 Skill 或复制其他文件。在对话或项目指令里引用它：

> 先读项目根目录的 DESIGN.md，再改造新建任务页。把标题输入和提交放在一个面板里，保留原有校验。检查键盘弹起后能否提交，以及失败后草稿是否保留。

## 适用范围

两套规范均为独立整理的非官方设计参考，与 Apple、DeepSeek 和微信无隶属关系。官网观察值与小程序适配建议在文档中分别标注。请在目标设备上复核渲染与交互。

本项目采用 [MIT 许可证](LICENSE)。第三方商标及品牌素材归各自权利人所有。
