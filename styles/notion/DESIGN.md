---
name: "Notion 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.notion.com/zh-cn"
date: "2026-12-21"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F6F5F4"
  ink: "#0D0D0D"
  muted: "#62605D"
  action: "#000000"
  onAction: "#FFFFFF"
  link: "#005BAB"
  danger: "#B42318"
  edge: "#DFDCD9"
  pressed: "#1F1F1F"
  paper: "#FFFFFF"
  selected: "#F6F5F4"
  success: "#16744B"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 26px, lineHeight: 32px, weight: 700, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 26px, lineHeight: 32px, weight: 700, tracking: 0px}
  section: {size: 22px, lineHeight: 28px, weight: 600, tracking: 0px}
spacing: {inset: 12px, stack: 10px, section: 28px}
radius: {panel: 8px, button: 999px, field: 5px}
layout: {gutter: 24px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 48px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, background: pressed, text: onAction}
  selected: {background: selected, text: ink}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 200ms, reduced: 0ms}
wxss:
  "--space": spacing.inset
  "--line": colors.edge
  "--surface": colors.surface
  "--ink": colors.ink
  "--action": colors.action
  "--hit": components.icon.hit
  "--gutter": layout.gutter
  "--panel-radius": radius.panel
  "--canvas": colors.canvas
  "--paper": colors.paper
  "--muted": colors.muted
  "--danger": colors.danger
  "--success": colors.success
  "--selected": colors.selected
  "--on-action": colors.onAction
  "--field-border": colors.muted
  "--pressed-opacity": states.pressed.opacity
  "--button-radius": radius.button
  "--pressed-background": colors.pressed
  "--pressed-text": colors.onAction
---

# Notion 2.1 · 微信小程序设计规范

本规范独立整理，参考 Notion 的公开视觉设计，非官方规范。

## A. 视觉特征

适合文档阅读、项目笔记与分级清单。移除品牌资产后，检查页题、小节、缩进行形成三级阅读顺序。

- 用段落和缩进建立结构。文档从路径、页题到小节逐层展开，清单只缩进一级。避免给每行加阴影和独立底板。
- 初访可借首页的居中按钮组帮助选择起点，进入工作区后改用文档左边线。回访先显示上次小节，省略宣传区。
- 浅暖灰只给搜索、引用和可编辑的局部区域。链接在正文中有下划线，纯文字页面也能找到下一步。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。暖灰色只标局部，正文保持白底。 |
| 文字 | 正文 ink，说明 muted。正文 16/24，节题 22/28，中文无负字距。链接用蓝色下划线。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 10，跨区 section 为 28。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 19.44，muted / surface 为 5.76，onAction / action 为 21.00，ink / surface 为 17.85。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访给空白创建和已有模板入口。已有记录从页题、范围、章节开始，回访恢复上次小节 | 工作区回到左对齐 |
| 列表 | 章节标题左齐，子项缩进。仅已有选择功能时在行首放勾选，长注释在详情展开 | 层级最多缩进一级 |
| 详情 | 路径、标题、属性、全文顺排，编辑紧跟标题。目录只在多节时出现 | 正文连续，无独立卡片 |
| 表单 | 标题输入排在正文前，备注自动增高，错误贴字段，末尾保存。省略预览卡 | 输入起点与正文一致 |
| 统计 | 周期作为节题，汇总为一句话，分类用右齐数值行，无分母不显示百分比 | 图表按需附在小节后 |
| 个人中心 | 姓名和工作区在上，设置按小节列出，点行修改，不放封面 | 链接保留下划线 |
| 空状态 | 留空白页题和明确的首条记录入口，搜索无结果保留搜索词 | 不添加营销内容 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 48))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。子项可用宽 C−20。节题和动作放不下时动作下移，取消额外缩进。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 26 / 32 / 0 |
| 375×667 | 327 | 26 / 32 / 0 |
| 390×844 | 342 | 26 / 32 / 0 |
| 400×842 | 352 | 26 / 32 / 0 |
| 430×932 | 382 | 26 / 32 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 引用、搜索或局部编辑才用浅暖灰面。正文按段落展开，子项缩进 20，只保留一级缩进。 |
| 按钮 | 主按钮最小高 44、圆角 999。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 并列操作间距 8。正文链接有下划线，长路径折行，层级过深改为路径导航。 |
| 列表项 | 行高至少 48，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 5。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 实底按键按下切为近黑色。默认反馈 200ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 页题 26/32，节题 22/28，正文不分卡，子项仅缩进一级 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 16/24 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽子项宽 322，节题后 10，子项缩进 20，动作间距 8 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://www.notion.com/zh-cn) · [模板](https://www.notion.com/zh-cn/templates) · [详情](https://www.notion.com/zh-cn/help/create-your-first-page) · [英文文档](https://www.notion.com/help/create-your-first-page) · [表单](https://www.notion.com/zh-cn/contact-sales)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
