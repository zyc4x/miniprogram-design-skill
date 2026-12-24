---
name: "DeepSeek 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.deepseek.com/"
date: "2026-12-19"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#F9F8F8"
  sky: "#DCE7F6"
  surface: "#EDF3FA"
  paper: "#FFFFFF"
  heading: "#152443"
  ink: "#1E232C"
  muted: "#48566B"
  accent: "#4176E6"
  action: "#305EC0"
  onAction: "#FFFFFF"
  link: "#305EC0"
  selected: "#DFE9FD"
  edge: "#BBC9DE"
  danger: "#A32B37"
  success: "#176748"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 38px, lineHeight: 59px, weight: 400, tracking: 7.6px}
  compact: {size: 32px, lineHeight: 48px, weight: 400, tracking: 4px}
  title: {size: 24px, lineHeight: 34px, weight: 500, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  reading: {size: 16px, lineHeight: 29px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 21px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 24px, lineHeight: 34px, weight: 500, tracking: 0px}
spacing: {small: 8px, inset: 12px, stack: 16px, section: 24px, hero: 40px}
radius: {panel: 24px, button: 100px, pill: 100px, field: 12px}
layout: {gutter: 24px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {minHeight: 138px, border: 2px, shadow: none}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 16px, hit: 44px}
  row: {minHeight: 68px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 0.88}
  selected: {background: selected, text: action}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 160ms, reduced: 0ms}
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

# DeepSeek 2.1 · 微信小程序设计规范

本规范独立整理，参考 DeepSeek 的公开视觉设计，非官方规范。

## A. 视觉特征

让用户第一眼看见下一步能做什么。首次操作时，宽字距短标题和大面积留白把视线引向一个圆角面板。进入浏览、阅读或核对场景后，改用左对齐的紧凑清单和清晰的数字列。

- 有真实输入需求时，字段、反馈和提交共用一个面板。浏览页直接展示最重要的内容，避免添加假输入框或聊天入口。
- 用留白分开主次区域，用细线分隔同级条目。避免把每一行都做成带阴影的卡片。
- 去掉颜色和标志后，仍应能从字号、对齐、间距和操作位置看出阅读顺序。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头是小程序采用值，单位为逻辑 px。按系统字体回退，无需下载字体。组件优先引用语义变量。文件头的 `wxss` 是映射表，生成 WXSS 时先将引用解析为实际值，例如 `--space: 12px;`，不可直接输出 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 低密度首屏从 sky 渐变到 canvas，清单和阅读页用 canvas 平面底色。主面板用 surface 实底和 paper 描边，无阴影 |
| 文字 | 短标题用 heading，正文 ink，辅助信息 muted。display / compact 仅用于短标题，内容标题用 title，列表及表单用 body，连续阅读段落用 reading，混排按文本块选择 |
| 强调 | 主操作用 action 底配 onAction 字，选中用 selected 底配 action 字和标记。文字链接用 link 并加下划线，焦点边用 action。accent 用于装饰图标和进度条填充，不用于小字或白字按钮。edge 用于分隔线和辅助轮廓 |
| 节奏 | 组内 small，内边 inset，相邻控件组 stack，内容分区 section，短标题到主面板 hero |

静态对比度按 sRGB 计算。ink / sky 为 12.62，muted / sky 为 5.96，onAction / action 为 6.02，action / selected 为 4.93。透明或渐变背景按实际合成后的最低对比度检查。

## C. 按页面目的选择构图

下表描述已有内容的排列方式。页面、字段、权限、默认值和提交行为由项目定义。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访或低频操作时，短标题 → 主操作面板 → 次入口 | 标题居中，面板内容左齐。已有数据且以核对为主时，改为摘要 → 最近记录 |
| 列表 | 已有筛选 → 条目 → 加载反馈 | 左齐紧排，突出首要字段，尾操作固定。省去大标题和引导面板 |
| 详情 | 标题 → 元信息 → 正文 → 操作 | 左齐，拉开正文行距，操作随内容结束 |
| 表单 | 标签 → 字段 → 就地反馈 → 提交 | 短表单集中在一个面板，长表单按语义分组，错误贴近字段 |
| 统计 | 筛选范围 → 关键值 → 分项 | 关键值用 amount，数字按列右齐。没有趋势数据时省去图表 |
| 个人中心 | 身份摘要 → 分组条目 | 左齐，以分隔线组织同组入口，操作放在对应行内 |
| 空状态 | 原因 → 可执行的下一步 | 单一动作居中，局部为空时保留周围内容。权限不足时说明原因 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度。单栏版心 C = min(480, max(0, W − 48))，左右边距各 (W − C) / 2。主面板按 border-box 占满 C，内宽 C − 2 × (12 内边 + 2 描边) = C − 28。W < 360 用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 32 / 48 / 4 |
| 375×667 | 327 | 38 / 59 / 7.6 |
| 390×844 | 342 | 38 / 59 / 7.6 |
| 400×842 | 352 | 38 / 59 / 7.6 |
| 430×932 | 382 | 38 / 59 / 7.6 |

- **短屏**　可用高度不足 600 时取消垂直居中和多余装饰，把标题到主面板的间距从 40 收至 16。保留热区，允许整页滚动。
- **长内容**　标题拥挤时先取消字距，再换行撑高。英文按词换行，连续串局部断行。金额不加宽字距，空间不足先整体另起一行，极长时允许分行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 主面板圆角 24，白边 2，内边 12，最小高 138。内容撑高，非整体操作不绑定整面点击 |
| 按钮 | 胶囊形，主按钮实底，最小高 44，次按钮 paper 底配 1px 细边。图标 16，交互外层宽高均至少 44，纯图标提供无障碍名称。长文换行增高，核对原生按钮默认宽度和边框 |
| 次入口 | 面板下留 16。独立目的地用单列整行入口，行间 16。同一操作的快捷选项才用可折行胶囊，行列间距均为 8 |
| 列表项 | 最小高 68，文本弹性伸缩，尾部固定，大字改上下排。仅可查看全文的次要描述允许省略 |
| 输入 | 标签常显，paper 底配 ink 字，圆角 12，内边 12。默认用 --field-border 描边，edge 只做辅助轮廓。仅在单字段面板经真机强光检查，空白失焦时仍清晰可辨，才可省内框。用 bindfocus / bindblur 切换 action 焦点边并加粗，预留空间避免跳动。允许完成键提交时，bindconfirm 与按钮共用校验和提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 24，正文独立滚动，背景锁定，取消不写入 |
| 页内标签 | 间距 8，长标签换行，选中态加文字或图形标记。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回区和胶囊。长标题可省略，正文保留全称 |

- 按下透明度 0.88，默认反馈 160ms。项目已开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时反馈。
- 禁用按钮使用 surface 底、muted 字和 1px edge 描边，保留原尺寸和形状并阻止触发。在同色面板上仍须能辨认按钮轮廓。
- 加载时显示进度并锁定重复提交。失败用 danger 配就地说明，已有系统弹窗的同一错误避免重复提示，保留草稿和重试入口。成功用 success 配文字或标记。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，误差 ≤1，无非预期横滚 |
| VIS-002 | 六个全宽汉字的引导标题在默认字号下一行，字号、行高符合 D 表，误差 ≤1。大字可换行，不截断 |
| VIS-003 | 主面板圆角 24±1，边宽 2±1，高 ≥138 |
| VIS-004 | 可点击控件热区 ≥44×44，相邻控件边缘点击不误触 |
| VIS-005 | 小字与背景对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页用 50 个汉字检查阅读正文，字号 16、行高 29，误差 ≤1，无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值和 0 检查关键内容，字符完整且不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载、失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 按 E 节区分独立入口与快捷选项，分别检查 16 和 8。标题到面板按 D 节检查 40 或 16，各项误差 ≤1 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态及末字段键盘开关前后，主要操作均可达 |

参考 [首页](https://www.deepseek.com/)、[动态列表](https://www.deepseek.com/news/)和[文章](https://www.deepseek.com/news/deepseek-v4-1-flash/)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
