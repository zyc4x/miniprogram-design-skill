---
name: "Anthropic 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.anthropic.com/"
date: "2026-12-29"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FAF9F5"
  paper: "#FFFFFF"
  surface: "#F0EEE6"
  ink: "#141413"
  muted: "#5E5D59"
  accent: "#D97757"
  action: "#141413"
  onAction: "#FAF9F5"
  link: "#141413"
  selected: "#E8E6DC"
  edge: "#DEDCD1"
  danger: "#A62B2B"
  success: "#2A6B4A"
  focus: "#154C92"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 30px, lineHeight: 36px, weight: 700, tracking: 0px}
  compact: {size: 25px, lineHeight: 32px, weight: 700, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 700, tracking: 0px}
  body: {size: 16px, lineHeight: 25px, weight: 400, tracking: 0px}
  reading: {size: 16px, lineHeight: 26px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 21px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 24px, lineHeight: 30px, weight: 700, tracking: 0px}
fonts:
  readingSerif: 'Georgia, "Songti SC", "STSong", "Noto Serif SC", serif'
spacing: {small: 8px, inset: 16px, stack: 20px, section: 40px}
radius: {panel: 16px, button: 10px, field: 12px, media: 4px}
layout: {gutter: 32px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 80px}
  input: {minHeight: 48px}
  textarea: {minHeight: 120px}
states:
  pressed: {opacity: 0.84}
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
---

# Anthropic 2.1 · 微信小程序设计规范

本规范独立整理，参考 Anthropic 的公开视觉设计，非官方规范。

## A. 视觉特征

适合深度阅读、研究报告、专栏资讯与知识发布归档。去掉品牌标志与配色后，重点看 32px 宽页边留白、报刊通栏顶线报头、“日期在左、分类在右、两行标题在下”的双层归档行，以及长文顶部的吸顶章节条。

- 以暖纸底与 1px 报刊细线组织版面，零投影。专题区块采用 16px 大圆角纯色柔面卡，卡片内配图却克制地使用 4px 锐利微圆角，形成温润纸面与严谨图版的反差。
- 摒弃传统蓝色超链接，正文与列表链接均保持炭黑 ink 配 1px 下划线；陶土色 accent 只用于极少量品牌印记或选中点缀，绝不用于小字链接或铺满大块背景。
- 长文优先用衬线回退栈拉开阅读呼吸感（段距 20、行高 26），章节编号与归档计数用等宽大写标注，避免把阅读页做成拥挤的社交信息流卡片。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。界面控件与列表使用无衬线 family，连续阅读段落按 `fonts.readingSerif` 回退（系统缺衬线中文字体时安全回退默认字体）。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用暖象牙纸底 canvas，专题内容卡与禁用底用暖石 surface，输入域与弹窗用 paper，edge 用于通栏报刊横线与列表顶线，全站零卡片阴影 |
| 文字 | 标题与正文用深炭 ink，日期、分类、作者与脚注用 muted。标题与界面用无衬线，长文正文用 reading，编号与条目计数用等宽标注 |
| 强调 | 主按钮用深炭 action 底配暖白 onAction 字，次按钮用 selected 底配 ink 字。链接用 link 配 1px 下划线，不使用蓝链。focus 仅用于焦点外框，accent 仅作极小装饰印记 |
| 节奏 | 紧凑控件 small 为 8，普通卡内距 inset 为 16，段落与卡片间 stack 为 20，大章节间距 section 为 40，左右页边保持 32 宽留白 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 17.50，muted / surface 为 5.67，onAction / action 为 17.50，ink / selected 为 14.73。图上不直接叠正文，需要标注时置于图下。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 通栏 1px 细线报头（栏目名左齐、日期右齐）→ 重点宣言或头篇导读 → 16px 圆角 surface 专题卡 → 底部全宽操作 | 头篇与专题卡上下疏朗排布，宽页边让视线集中在单列正文 |
| 列表 | 报头细线 → 分段筛选与条目计数 → 1px 顶线分隔的双层归档行（上行左日期右分类，下行两行标题） | 归档行不套圆角卡片，移动端隐藏冗长摘要保持可扫读 |
| 详情 | 吸顶编号章节条 → 标题与次操作（如下载或原文）→ 4px 圆角配图 → 1px 细线元信息行（发布日、团队）→ 宽行距阅读正文 | 长文全程固定 32px 左右宽留白，章节条随阅读切换当前节号 |
| 表单 | 左齐标题与简洁说明 → 单列宽敞表单（圆角 12 字段纵排，段距 20）→ 深炭确认键 | 字段间留足呼吸感，不使用密集双列表单，错误贴近字段 |
| 统计 | 报头与周期说明 → 大号汇总数字配 1px 细线分项表 → 脚注与口径说明 | 数值用 amount，口径说明留在表底不遮挡数据 |
| 个人中心 | 账号摘要与 1px 顶线 → 按阅读收藏、订阅与偏好分组的细线列表 | 弱化商业横幅，所有管理项直接落在暖纸底上 |
| 空状态 | 保留当前分类或搜索条件 → 一句平静说明 → 清空筛选或返回全部入口 | 保持报刊留白与顶线秩序，不铺装饰性空插画 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 64))，左右宽页边各 (W − C) / 2。常规卡按 border-box 占满 C，16 内距加 1 描边时内宽为 C − 34；专题大卡内距可放至 24（内宽 C − 50），窄屏 W < 360 统一收至 16。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 256 | 25 / 32 / 0 |
| 375×667 | 311 | 30 / 36 / 0 |
| 390×844 | 326 | 30 / 36 / 0 |
| 400×842 | 336 | 30 / 36 / 0 |
| 430×932 | 366 | 30 / 36 / 0 |

- **短屏**　可用高度不足 600 时将章节间留白从 40 收至 24，收起头篇配图高度或改由标题起首，保留 44 热区并允许整页滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，引文链接与长串局部断行。金额与统计数值不截断，空间不足整体另起一行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、吸顶章节条、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | surface 暖石底配 16px 圆角、零阴影，可选 1px edge 描边，常规内距 16。卡内图片与媒体统一用 4px 微圆角，与外卡形成清晰层次；普通归档列表不用面板 |
| 按钮 | 柔方角 10，最小高 44。主按钮深炭 action 底配暖白 onAction 字，次按钮 selected 底配 1px edge 边与 ink 字。图标 20，交互外层 ≥44×44，纯图标配可读名称。长文换行增高，核对原生按钮默认样式 |
| 次入口 | 归档页采用 1px edge 细线分段筛选、搜索框与条目计数；长文页顶部配 52 高吸顶章节抽屉条（左节号与节名、右展开箭头、底 1px edge 线） |
| 列表项 | 双层归档行最小高 80，顶部 1px edge 细线分隔：上行左排日期、右排分类，下行展示完整或两行标题，大字自动增高。仅可进入全文的归档长题允许两行省略 |
| 输入 | 标签常显，paper 底配 ink 字，圆角 12，高 ≥48，内边 12。默认用 --field-border 描边，空白失焦仍清晰可辨。bindfocus / bindblur 切换 2px focus 焦点边，预留占位不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 1px edge 边、ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 16，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 分段切换高 ≥44，选中项用 selected 底配 ink 字并加底线或勾选标记，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 暖纸顶栏避让返回区与胶囊，文章页下方可跟一层 1px 底边吸顶章节条；长标题可省略，正文保留全称 |

- 按下透明度 0.84，默认反馈 200ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保留 10px 柔方角与原始高度并阻止触发。处于同色专题卡内时加深描边，确保边界可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地说明并保留草稿；成功用 success 配文字或勾选标记原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C（32px 宽留白），左右等距且无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 专题面板圆角 16±1、零阴影，内部媒体圆角 4±1；双层归档行有 1px 顶线且高 ≥80 |
| VIS-004 | 可点击控件热区 ≥44×44，章节条与筛选按钮边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字阅读正文按 16/26 排版，段落间距 20±1，大字时行高随字号增大无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查文章标题、引文与数字，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复提交，失败保留草稿 |
| VIS-009 | 归档行上行左右分列日期与分类、下行全宽标题；段落间距 20，大区间距 40，误差 ≤1 |
| VIS-010 | 单行输入高 ≥48，多行 ≥120；检查空白失焦边界，空态与末字段键盘开关前后主操作均可达 |

参考 [首页](https://www.anthropic.com/) · [动态归档](https://www.anthropic.com/news) · [研究目录](https://www.anthropic.com/research) 及公开研究报告正文。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
