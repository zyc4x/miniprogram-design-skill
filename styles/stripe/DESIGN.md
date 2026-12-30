---
name: "Stripe 风格 · 原生微信小程序"
version: "2.1"
reference: "https://stripe.com/cn"
date: "2026-12-29"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  paper: "#FFFFFF"
  surface: "#F6F8FA"
  ink: "#1A1B25"
  muted: "#545969"
  accent: "#625AFA"
  action: "#513DD9"
  onAction: "#FFFFFF"
  link: "#513DD9"
  selected: "#F2EBFF"
  edge: "#D5DBE1"
  danger: "#B3093C"
  success: "#1D7302"
  navy: "#0A2540"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 28px, lineHeight: 36px, weight: 600, tracking: 0px}
  compact: {size: 24px, lineHeight: 32px, weight: 600, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 600, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 600, tracking: 0px}
  amount: {size: 24px, lineHeight: 30px, weight: 600, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 16px, section: 32px}
radius: {panel: 8px, button: 6px, field: 6px}
layout: {gutter: 16px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "0 2px 5px rgba(64,68,82,0.08)"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 56px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 0.88}
  selected: {background: selected, text: link}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 150ms, reduced: 0ms}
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

# Stripe 2.1 · 微信小程序设计规范

本规范独立整理，参考 Stripe 的公开视觉设计，非官方规范。

## A. 视觉特征

适合账单结算、套餐比选、费率说明与交易核对。去掉品牌标志和配色后，仍能从双色主副句标题、上白下灰的分段账单卡、建筑感细线网格与 2 列指标块识别本风格。

- 核心摘要卡按上下两段拆分：上半用白色承载标题、关键费率与主操作，下半用浅灰 surface 承接细项条款与分步明细，顶部可选 4px 细彩条，禁止整卡灌满渐变。
- 用 1px 实线与虚线标尺切分不同账目区域，指标数据优先排成等宽两列（如笔数与总额），窄屏或大字自动落为单列。
- 按钮与字段统一采用克制的小圆角矩形（6px），不混用大胶囊按钮，避免把财务表单做成聊天或社交信息流。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，数字与费率优先等宽对齐。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用 canvas 平面白底，分段卡下半、表单禁用底与说明条用 surface，深蓝 navy 仅限高对比数据概览带（配白字）。edge 用于 1px 网格线、卡片轮廓与虚线分隔 |
| 文字 | 主标题与重点值用 ink，句尾补充语、表头与备注用 muted。双色标题仅在首屏或套餐大题使用，正文中保持单一 ink 字色 |
| 强调 | 主操作用 action 底配 onAction 字，链接用 link 并加下划线，选中态用 selected 底配 link 字与勾选标记。accent 仅用于卡片顶条、装饰图标和焦点过渡，不承载小字 |
| 节奏 | 按钮成组 small 为 8，卡片与字段内距 inset 为 16，卡片与字段间 stack 为 16，账目大分区 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 17.11，muted / surface 为 6.55，onAction / action 为 6.96，link / selected 为 6.00。透明遮罩与彩条边缘按实际合成底色核对。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访先给两段式核心标题与单列主操作，其下接分段方案卡；已有交易数据时改为两列核心指标带 → 近期账单明细 | 指标带优先展示总额与状态，省去装饰性大图 |
| 列表 | 紧凑筛选栏 → 1px 细线分隔的目录或账单行 → 分页加载 | 左齐名称与时间，金额或状态右齐，行内不套二层卡片 |
| 详情 | 面包屑 → 标题与金额摘要 → 上白下灰分段明细卡 → 底部操作 | 费用构成与条款拆分显示，核对路径清晰 |
| 表单 | 独立白底抬升表单卡（标题 → 单列字段 → 全宽确认键） | 分步或短表单放进同一白卡，长表单用 1px 虚线分组，错误贴近字段 |
| 统计 | 周期切换 → 两列关键指标块 → 费率与分项对账表 | 关键数字用 amount，同列小数点右齐，无趋势时不造图表 |
| 个人中心 | 账户与主体摘要 → 按财务与安全分组的细线列表 | 每行直接标出绑定或认证状态，设置项不叠阴影卡 |
| 空状态 | 保留当前筛选或账期 → 清晰原因说明 → 单一可执行按钮 | 保持账目骨架与细线边界，权限不足时直接给出条件 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 32))，左右留白各 (W − C) / 2。常规容器按 border-box 计算，卡片内宽为 C − 34（两侧各 16 内边与 1 描边）。两列指标块在 C ≥ 320 且默认字号时并排，单列宽 (C − 16) / 2；空间不足或大字时退为单列。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 24 / 32 / 0 |
| 375×667 | 343 | 28 / 36 / 0 |
| 390×844 | 358 | 28 / 36 / 0 |
| 400×842 | 368 | 28 / 36 / 0 |
| 430×932 | 398 | 28 / 36 / 0 |

- **短屏**　可用高度不足 600 时收紧首屏标题到主操作的间距至 16，指标带改为紧凑单行，保留 44 热区并允许整页滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，流水号与连续串局部断行。费率与金额不截断，空间不足先整段另起一行，极长时保留币种、正负号、小数和单位折行。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段与表单底部的确认按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 圆角 8，1px edge 描边，浅影 0 2px 5px rgba(64,68,82,0.08)。核心方案与账单卡分上下两段：上段 paper 放摘要与操作，下段 surface 放费率细项，中间 1px edge 分隔 |
| 按钮 | 矩形小圆角 6，最小高 44。主按钮 action 底配 onAction 字，次按钮 paper 底配 1px edge 边与 link 字。图标 20，交互外层热区 ≥44×44，纯图标配无障碍名称。长文换行增高，核对原生按钮默认边框与宽度 |
| 次入口 | 位于分段卡下方或目录区顶部，采用 1px edge 细线分隔的左齐行（最小高 44）或带右箭头的紧凑文字链接，组间留 16，与主操作按钮严格区分层次 |
| 列表项 | 最小高 56，1px edge 底边分隔，主内容弹性伸缩，金额与尾部状态固定右齐，大字改上下排。仅可展开全文的说明允许单行省略 |
| 输入 | 标签常显，paper 底配 ink 字，圆角 6，高 ≥48，内边 12。默认用 --field-border 描边，edge 不作为唯一输入边界。bindfocus / bindblur 切换 2px action 焦点边，预留占位避免抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗与浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 8，正文独立滚动并锁定背景，取消不写入 |
| 页内标签 | 矩形底栏或分段切换，选中态用 selected 底配 link 字并加下划线或勾，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 原生或自定义顶部条避让返回区与胶囊，吸顶二级子栏保持 1px edge 底边，长标题可省略，正文保留全称 |

- 按下透明度 0.88，默认反馈 150ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保留 6px 圆角和原始高度并阻止点击触发。置于 surface 下半区时加深描边确保轮廓可辨。
- 加载时锁定关联提交并给出文字进度；失败用 danger 配就地原因说明并保留草稿；成功用 success 配文字或勾选标记原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的六个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 核心分段面板圆角 8±1、1px edge 描边，上下两段明确区分 paper 与 surface，按钮圆角 6±1 |
| VIS-004 | 可点击控件热区 ≥44×44，相邻按钮与目录行边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 16/24 排版，系统大字时行高随字号增大，无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查费率、流水号与金额，字符完整且不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败态可辨；连点不重复提交，失败保留表单草稿 |
| VIS-009 | 两列指标块在 390 宽单列为 171、间距 16，在 320 宽退为单列；成组按钮间距 8，分区间距 32 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96；检查空白失焦边界，空态与末字段键盘开关前后主操作均可达 |

参考 [中文首页](https://stripe.com/cn) · [定价与费用](https://stripe.com/cn/pricing) · [中文文档](https://docs.stripe.com/?locale=zh-CN) · [联系表单](https://stripe.com/cn/contact/sales)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
