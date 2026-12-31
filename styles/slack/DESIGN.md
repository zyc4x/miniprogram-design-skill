---
name: "Slack 风格 · 原生微信小程序"
version: "2.1"
reference: "https://slack.com/intl/zh-cn"
date: "2026-12-31"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  paper: "#FFFFFF"
  surface: "#F9F0FF"
  ink: "#181818"
  muted: "#5C5C5C"
  accent: "#9602C7"
  action: "#730394"
  onAction: "#FFFFFF"
  link: "#730394"
  selected: "#F2DEFE"
  edge: "#D9D2DE"
  danger: "#BA0517"
  success: "#006E4B"
  aubergine: "#481A54"
  info: "#0B5CAB"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 30px, lineHeight: 38px, weight: 600, tracking: 0px}
  compact: {size: 26px, lineHeight: 34px, weight: 600, tracking: 0px}
  title: {size: 22px, lineHeight: 30px, weight: 600, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 700, tracking: 0px}
  amount: {size: 26px, lineHeight: 32px, weight: 700, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 16px, section: 32px}
radius: {panel: 16px, button: 4px, field: 4px, pill: 999px}
layout: {gutter: 16px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 48px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 56px}
  input: {minHeight: 52px}
  textarea: {minHeight: 108px}
states:
  pressed: {opacity: 0.86}
  selected: {background: selected, text: action}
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

# Slack 2.1 · 微信小程序设计规范

本规范独立整理，参考 Slack 的公开视觉设计，非官方规范。

## A. 视觉特征

适合团队协作、工作流通知、频道动态与多档套餐权益比选。去掉品牌标志与紫色后，重点看 4px 锐利方角的全宽上下双按钮（实底主操作紧跟描边次操作）、浅底轨道上的 999px 胶囊分段切换栏，以及带紫勾与行尾说明标的 16px 圆角权益对比卡。

- 按钮与输入框统一坚持 4px 克制小方角，与 16px 大圆角功能卡、999px 胶囊分段轨道形成鲜明几何反差，避免把全站控件一律圆成大胶囊。
- 首屏主操作与次操作上下全宽堆叠（高 ≥48），紧接横向胶囊切换栏引导查看不同工作场景，底部可用深茄紫 aubergine 区块收口，但常规内容页始终回归纯白 canvas。
- 套餐与清单卡在底部留出浅薰衣草 surface 增量功能带，条目左侧用清晰勾选标、右侧放 44×44 说明热区，不把所有明细压进密集表格。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，中文标题与正文取消官网窄负字距以防笔画拥挤。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用纯白 canvas，横向胶囊轨道、底部增值权益带与禁用态用浅薰衣草 surface，输入域与浮层用 paper，edge 用于 1px 卡片轮廓与清单分隔线。aubergine 仅用于深底表单顶带或强调收口带（配白字） |
| 文字 | 主标题与正文用深炭 ink，说明、副标题与字段标签用 muted，链接与选中字用 action。频道数与套餐金额用 amount 加粗并等宽对齐 |
| 强调 | 主按钮用紫底 action 配 onAction 白字，次按钮用 paper 底配 1px action 边框与 action 字。选中态用 selected 底配 action 字并加粗或勾选标；accent 仅用于功能图标与徽章，info 仅作辅助说明提示 |
| 节奏 | 图标到文字与并排标签 small 为 8，卡片与字段内距 inset 为 16，双按钮与相邻卡片间 stack 为 16，大板块间 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 17.76，muted / surface 为 6.03，onAction / action 为 9.68，action / selected 为 7.68。深底区块与浅色遮罩按实际合成色检查。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访居中短标题与一句副文 → 上下全宽 4px 主次双按钮 → 浅底胶囊场景切换条与功能卡；已有频道数据时改为未读摘要条 → 胶囊频道筛选 → 置顶协作动态 | 首页把核心动作放在首屏上半段，胶囊轨道直接切换视图而不跳转层级 |
| 列表 | 顶部胶囊分类轨道 → 1px 分隔的工作区或消息清单行（左图标或头像、中名称与摘要、右时间或未读标） | 单列高清晰扫描，长列表直接落在白底上，不为每行叠外层卡片 |
| 详情 | 分类眉标与左齐标题 → 16px 圆角白底内容卡（含正文与附件项）→ 底部浅紫关联权益或下一步操作区 | 正文与附件分离清晰，底部单主操作全宽承接 |
| 表单 | 顶部简洁说明带 → 单列宽敞表单（高 ≥52、4px 方角输入框纵排）→ 全宽实底 4px 确认按钮 | 表单标签常显于字段上方，字段间留 16，错误贴近对应字段 |
| 统计 | 胶囊周期切换 → 核心协作指标摘要 → 带勾选或状态标记的分项对照清单 | 数值用 amount 右齐或独立成行，无历史序列时不造折线图 |
| 个人中心 | 账号与工作区标识 → 16px 圆角套餐/权益卡 → 按通知、集成与权限分组的细线列表 | 权限与通知状态直接留在行尾，弱化营销横幅 |
| 空状态 | 保留当前频道或筛选胶囊 → 清晰原因说明 → 全宽 4px 主操作按钮 | 维持白底与浅紫轨道结构，无权限时说明所需身份 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 32))，左右留白各 (W − C) / 2。16px 圆角功能卡按 border-box 占满 C，16 内距加 1 描边时内宽为 C − 34。顶部双按钮在所有窄屏宽度统一纵向全宽排布，避免长文案被挤压折行。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 26 / 34 / 0 |
| 375×667 | 343 | 30 / 38 / 0 |
| 390×844 | 358 | 30 / 38 / 0 |
| 400×842 | 368 | 30 / 38 / 0 |
| 430×932 | 398 | 30 / 38 / 0 |

- **短屏**　可用高度不足 600 时将主标题到双按钮的间距收至 16，收紧胶囊轨道上下留白，保留 48 主按钮高度与整页滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，链接与工单号局部断行。金额与人数指标不截断，空间不足整体另起一行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，表单末字段与全宽 4px 提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 圆角 16，paper 白底配 1px edge 描边、无阴影、内距 16。对比与套餐卡底部可接一层 surface 浅紫增值带，卡片内权益条目左配勾选标、右配 44×44 说明热区 |
| 按钮 | 锐利方角 4，全宽最小高 48（行内紧凑键高 ≥44）。主按钮 action 紫底配 onAction 白字，次按钮 paper 白底配 1px action 边框与 action 字。图标 20，交互外层 ≥44×44，纯图标配可读名称。长文换行增高，核对原生按钮默认样式 |
| 次入口 | 采用浅紫 surface 圆角轨道内嵌 999px 横向胶囊切换条（当前项 action 实底配白字），或在主卡下方放 1px edge 分隔的文字链接行 |
| 列表项 | 最小高 56，1px edge 底边分隔，左侧图标或勾选标对齐首行，中间名称弹性伸缩，右侧说明图标或状态徽章固定，大字改上下排。仅可进入全文的预览描述允许省略 |
| 输入 | 标签常显，paper 底配 ink 字，锐利方角 4，高 ≥52，内边 12。默认用 --field-border 描边，空白失焦轮廓分明。bindfocus / bindblur 切换 2px action 焦点边，预留占位不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗与浮层用 paper 底配 1px edge 边、ink 标题、muted 正文，确认键用 4px 方角 action 底配 onAction 字。宽度不超过 C，圆角 16，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 横向胶囊分段轨道（内距 4、项高 ≥44）支持滑动或换行，选中态用 action 或 selected 底并配文字加粗或勾选标。系统 TabBar 沿用项目路由 |
| 导航栏 | 纯白顶栏配 1px edge 底边，自定义标题避让返回区与胶囊，右侧可保留一个 4px 方角快捷入口（热区 ≥44×44），长标题可省略，正文保留全称 |

- 按下透明度 0.86，默认反馈 200ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保留 4px 方角与原始高度并阻止触发。处于同色浅紫带内时加深描边，确保边界可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留已填表单；成功用 success 配文字或勾选标原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的六个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 主次按钮与输入框均为 4±1 锐利方角，功能/套餐面板为 16±1 圆角配 1px edge 边，胶囊轨道为 999 圆角 |
| VIS-004 | 可点击控件热区 ≥44×44，主次全宽按钮高 ≥48，权益行尾部说明图标点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 16/24 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查频道名、套餐价与计数，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复提交，失败保留草稿 |
| VIS-009 | 首屏主次按钮纵向全宽堆叠且间距 16，胶囊轨道与功能卡间距 16，板块间距 32，各项误差 ≤1 |
| VIS-010 | 单行输入高 ≥52，多行 ≥108；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [中文首页](https://slack.com/intl/zh-cn) · [付费套餐](https://slack.com/intl/zh-cn/pricing) · [功能目录](https://slack.com/intl/zh-cn/features) · [联系表单](https://slack.com/intl/zh-cn/contact-sales)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
