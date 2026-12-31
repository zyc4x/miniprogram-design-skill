---
name: "Cloudflare 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.cloudflare.com/zh-cn/"
date: "2026-12-31"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: dark
colors:
  canvas: "#151414"
  paper: "#1A1918"
  surface: "#1E1D1C"
  ink: "#F0E3DE"
  muted: "#A39B98"
  accent: "#FF7038"
  action: "#FF5E1F"
  onAction: "#151414"
  link: "#FF7A45"
  selected: "#2A2927"
  edge: "#3B3735"
  danger: "#FF7A70"
  success: "#5AD48A"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 32px, lineHeight: 38px, weight: 500, tracking: 0px}
  compact: {size: 26px, lineHeight: 32px, weight: 500, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 500, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 16px, lineHeight: 24px, weight: 600, tracking: 0px}
  amount: {size: 26px, lineHeight: 32px, weight: 600, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 16px, section: 32px}
radius: {panel: 12px, button: 12px, field: 8px}
layout: {gutter: 16px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 48px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 56px}
  input: {minHeight: 48px}
  textarea: {minHeight: 104px}
states:
  pressed: {opacity: 0.86}
  selected: {background: selected, text: link}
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

# Cloudflare 2.1 · 微信小程序设计规范

本规范独立整理，参考 Cloudflare 的公开视觉设计，非官方规范。

## A. 视觉特征

适合安全防护、网络诊断、告警通告与多层服务套餐配置。去掉品牌标志与橙色后，重点识别贯穿全宽的 1px 水平虚线标尺、实线外框套虚线内框的双层能力卡、带橙底线的横向文字标签，以及左图右文的紧凑通告行。

- 采用带暖灰调的深炭画布与暖象牙文字，用 1px 水平虚线清晰切分顶栏、首屏操作区与内容模块，取代传统大投影或彩色发光底纹。
- 核心套餐或诊断面板使用“外实内虚”双层边界结构（外框 1px edge 实线、内框 1px edge 虚线圆角 12），内部用可折叠的分组清单展开明细与勾选状态。
- 全宽 12px 圆角主按钮使用高能见度品牌橙 action 配深炭 onAction 文字，确保强光与深底双场景可读；次按钮保持同尺寸透明/深底配 1px 细边，零额外装饰阴影。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，域名、延迟、节点编号与配额数值优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用暖黑炭 canvas，能力卡与通告容器用 surface，输入域与浮层用 paper，当前选中行与胶囊底用 selected。edge 用于 1px 实线轮廓与通栏水平虚线标尺 |
| 文字 | 主标题与正文用暖象牙 ink，次要说明、状态摘要与字段标签用 muted，跳转链接、当前标签与外链箭头用 link |
| 强调 | 主按钮用品牌橙 action 配深炭 onAction 字（不在亮橙底放白字），次按钮用 canvas 底配 1px edge 边与 ink 字。accent 仅用于标签底线、图标点缀与状态高亮 |
| 节奏 | 图标与文案、通告卡内列距 small 为 8，卡片与字段内距 inset 为 16，主次按钮与相邻卡片间 stack 为 16，虚线切分的大区 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 14.66，muted / surface 为 6.17，onAction / action 为 6.02，link / selected 为 5.62。半透明暖灰边框按深炭合成后确认边界清晰。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 顶栏下方 1px 通栏虚线 → 左齐或居中大标题与简述 → 全宽 12px 橙底主按钮与深边次按钮 → 虚线分隔的左图右文通告或状态卡 | 有运行中告警或节点数据时首屏直接展示状态摘要与通告卡，省去多余宣传图 |
| 列表 | 顶部横向文字标签（当前项底部 2px 橙线）→ 1px 细线分隔的服务目录或日志行（含右箭头或折叠开关） | 列表直接落在深炭底或统一细边框架内，每行最多两层信息保持速览 |
| 详情 | 虚线顶标与左齐标题 → 关键状态/延迟摘要 → 外实内虚双层诊断卡与可折叠能力明细 → 底部全宽主操作 | 把长参数分组折叠，默认仅展开关键异常或核心能力组 |
| 表单 | 虚线分隔的标题与用途说明 → 单列深底输入域（8px 圆角，段距 16）→ 全宽 12px 橙底确认键 | 错误说明紧邻字段下方，禁止在深底上用无边框输入 |
| 统计 | 周期或服务标签切换 → 1px 细线分隔的指标摘要与节点配额表 → 底部口径说明 | 数值用 amount 等宽对齐，无历史序列时不补装饰性折线 |
| 个人中心 | 账号与站点标识 → 通栏虚线 → 按安全、访问与账单分组的细线设置行 | 状态标签留在行尾，不叠多层浮动卡片 |
| 空状态 | 保留当前服务标签与通栏虚线 → 简短状态说明 → 单个全宽 12px 操作按钮 | 维持深炭与虚线骨架，无权限时直接写明所需角色 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 32))，左右留白各 (W − C) / 2。双层虚线能力卡按 border-box 占满 C，外层留 8 间隔与 1 描边、内层留 16 内距与 1 虚线描边时内宽为 C − 52；普通单层卡内宽为 C − 34。左图右文通告卡在 C ≥ 320 且默认字号时左侧缩略图固定 112 宽、间距 12，空间不足或大字改为上图下文。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 26 / 32 / 0 |
| 375×667 | 343 | 32 / 38 / 0 |
| 390×844 | 358 | 32 / 38 / 0 |
| 400×842 | 368 | 32 / 38 / 0 |
| 430×932 | 398 | 32 / 38 / 0 |

- **短屏**　可用高度不足 600 时将首屏标题与主按钮间距收至 16，主次按钮高度保持 48 且不重叠，允许整页流畅滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，域名、IPv6 与规则串局部断行。金额与配额数字不截断，空间不足整体另起一行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段与底部确认键均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | surface 实底配圆角 12、1px edge 实线描边、零阴影、内距 16。套餐与诊断主卡采用外实框（内距 8）套内虚线框（1px dashed edge、圆角 12）；通告卡采用 1px 实线外框内纵向叠放左图右文条目 |
| 按钮 | 圆角 12，全宽主次按钮最小高 48（行内紧凑键 ≥44）。主按钮 action 橙底配深炭 onAction 字，次按钮 canvas 底配 1px edge 边与 ink 字；卡片内轻量动作可用 999px 描边胶囊。图标 20，热区 ≥44×44，纯图标配可读名称，核对原生按钮默认样式 |
| 次入口 | 顶栏或大区下方设置 1px 水平虚线标尺，配合 2px 橙底线横向文字标签，以及卡片内可折叠分组头（左标题、右展开箭头，高 ≥48） |
| 列表项 | 最小高 56，1px edge 实线底边分隔。能力行左侧列名称与说明图标、右侧置勾选或状态字；通告行左图右文配 link 箭头链接，大字改上下排。仅可进入全文的副述允许省略 |
| 输入 | 标签常显，paper 底配 ink 字，圆角 8，高 ≥48，内边 12。默认用 --field-border 描边，空白失焦清晰可辨。bindfocus / bindblur 切换 2px link 焦点边，预留空间不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗与浮层用 paper 底配 1px edge 边、ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 12，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 横向无底色文字标签（高 ≥44），当前项用 link 字配 2px action 下划线与加粗，长标签可滑动或换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 暖黑炭顶栏底接 1px 通栏虚线，自定义标题避让返回区与胶囊，右侧可置 999px 描边快捷入口（热区 ≥44×44），长标题可省略，正文保留全称 |

- 按下透明度 0.86，默认反馈 160ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保留 12px 圆角与原始高度并阻止触发。处于同色卡片内时加深描边确保轮廓可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留草稿；成功用 success 配文字或勾选标原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 模块间使用 1px 水平虚线标尺，套餐/诊断面板具备外实内虚双层边界与圆角 12±1，零卡片投影 |
| VIS-004 | 可点击控件热区 ≥44×44，主次全宽按钮高 ≥48，折叠分组头与文字标签边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，亮橙底禁止放白字，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 16/24 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查域名、规则串与费用，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复提交，失败保留草稿 |
| VIS-009 | 左图右文通告卡在 390 宽图宽 112、间距 12，大字退为上下排；双按钮间距 16，虚线大区间距 32 |
| VIS-010 | 单行输入高 ≥48，多行 ≥104；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [中文首页](https://www.cloudflare.com/zh-cn/) · [服务定价](https://www.cloudflare.com/zh-cn/plans/) · [应用服务产品](https://www.cloudflare.com/zh-cn/application-services/products/) · [学习中心](https://www.cloudflare.com/learning/)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
