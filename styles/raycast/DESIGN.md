---
name: "Raycast 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.raycast.com/"
date: "2026-12-31"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: dark
colors:
  canvas: "#07080A"
  paper: "#0C0D0F"
  surface: "#111214"
  ink: "#F2F2F3"
  muted: "#9C9C9D"
  accent: "#FF6363"
  action: "#FF6363"
  onAction: "#07080A"
  link: "#FF7878"
  selected: "#2B1416"
  edge: "#2F3031"
  danger: "#FF7A7A"
  success: "#5AD49A"
  keycap: "#1B1C1E"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 32px, lineHeight: 38px, weight: 600, tracking: 0px}
  compact: {size: 26px, lineHeight: 32px, weight: 600, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 600, tracking: 0px}
  body: {size: 16px, lineHeight: 25px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 600, tracking: 0px}
  amount: {size: 26px, lineHeight: 32px, weight: 600, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 12px, section: 32px}
radius: {panel: 12px, button: 8px, field: 12px, badge: 6px, nav: 16px}
layout: {gutter: 24px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "inset 0 1px 0 rgba(255,255,255,0.06)"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 52px}
  input: {minHeight: 48px}
  textarea: {minHeight: 100px}
states:
  pressed: {opacity: 0.86}
  selected: {background: selected, text: link}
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

# Raycast 2.1 · 微信小程序设计规范

本规范独立整理，参考 Raycast 的公开视觉设计，非官方规范。

## A. 视觉特征

适合效率指令面板、快捷检索、扩展商店与版本更新日志。去掉品牌标志与珊瑚红后，重点识别四边留空的悬浮圆角顶栏、12px 圆角顶部命令搜索盒、右侧对齐键帽标签的紧凑指令行，以及带顶部 2px 局部光条与 6px 行内版本/指令徽章的深色卡片。

- 曜石黑画布之上采用极细 1px 边框叠加顶部 1px 内高光（`inset 0 1px 0 rgba(255,255,255,0.06)`）塑造硬件级磨砂面板，避免粗糙的外扩散亮光晕。
- 命令检索与快速直达居于首屏核心：12px 圆角深底搜索盒下方直接列出紧凑分组指令行，行首 20px 方形图标、行尾对齐等宽 keycap 键帽或指令徽章，让用户扫视即触发。
- 珊瑚红只做三处克制聚焦：主操作实底（配曜石黑字）、焦点卡片顶缘 2px 局部指示条、以及暗红 selected 衬底的 6px 等宽版本号与行内指令胶囊（如版本号或命令名），不把整张卡片染成亮红。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，版本号、命令短语、快捷键帽与统计计数优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用曜石黑 canvas，顶部悬浮栏、指令卡与扩展面板用 surface，搜索盒与表单输入域用略暗的 paper，行内版本/命令胶囊与选中态用暗红 selected，键帽徽章与浮层分段滑块用 keycap。edge 用于 1px 面板与搜索边框 |
| 文字 | 主标题与正文用近白 ink，说明、副标题与次级分类用银灰 muted，行内命令链接与版本徽章字用珊瑚亮红 link |
| 强调 | 主按钮用珊瑚红 action 配曜石黑 onAction 字（不在珊瑚红底放白字），次按钮用 keycap 底配 1px edge 边与 ink 字。accent 仅用于重点公告卡顶缘 2px 高亮线与状态图标 |
| 节奏 | 图标到文案与行内键帽 small 为 8，卡片与字段内距 inset 为 16，命令项与卡片纵距 stack 为 12，大区间隔 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 17.91，muted / surface 为 6.83，onAction / action 为 6.89，link / selected 为 6.76。所有半透明内高光层须在深底合成后检查文字清晰度。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 悬浮圆角顶栏 → 居中或左齐大标题 → 12px 圆角顶部搜索框 → 顶部带 2px 珊瑚线的高亮动态卡 → 分组快捷指令行 | 高频工具页首屏直给搜索框与最近指令，初访页可先展标题与单张高亮动态卡 |
| 列表 | 顶部 12px 搜索框 → 悬浮胶囊平台或分类切换 → 带左侧图标与右侧键帽/安装数标签的紧凑扩展或命令列表 | 列表按分组眉标分隔，每行保持清晰单一执行意图，不塞入多余副操作 |
| 详情 | 暗红 6px 版本/分类胶囊与日期 → 大标题 → 圆角媒体或命令预览框 → 宽行距更新说明（行内命令用 selected 胶囊标出）→ 底部操作键 | 日志与工具详情以版本胶囊起首，正文行高 25 保障深底长文舒适度 |
| 表单 | 左齐标题与简短提示 → 单列深底输入域（高 ≥48，段距 12）→ 8px 圆角珊瑚红提交键 | 字段配常显标签，底部提交键固定清晰，错误贴近字段 |
| 统计 | 胶囊周期切换 → 关键效率数值（大号 amount）→ 按指令或扩展分组的触发次数行（右齐等宽计数） | 无历史趋势时仅展排行与汇总，不做无意义渐变折线 |
| 个人中心 | 账号与同步状态摘要 → 12px 圆角分组设置卡（右侧放开关或快捷键帽） | 高频偏好直接在行尾切换，不拆成多层跳转 |
| 空状态 | 保留顶部 12px 搜索框与当前分类 → 简洁无结果说明 → 清空搜索或推荐扩展按钮 | 保持曜石黑命令面板骨架，不堆砌亮色大插画 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 48))，左右留白各 (W − C) / 2。悬浮顶栏与指令面板按 border-box 占满 C，16 内距加 1 描边时内宽为 C − 34。指令行左侧 20px 图标加 12 间距、右侧键帽徽章占宽 ≤0.28C；窄屏或大字下键帽自动移至副行，保证指令名称有足够阅读宽度。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 26 / 32 / 0 |
| 375×667 | 327 | 32 / 38 / 0 |
| 390×844 | 342 | 32 / 38 / 0 |
| 400×842 | 352 | 32 / 38 / 0 |
| 430×932 | 382 | 32 / 38 / 0 |

- **短屏**　可用高度不足 600 时将标题到搜索框间距收至 16，取消多余首屏垂直留白，保留 44 热区并允许整页滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，命令名、插件 ID 与长路径局部断行。金额与下载次数不截断，空间不足整体另起一行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，悬浮顶栏需额外避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，搜索框、末字段与底部确认键均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | surface 实底配圆角 12、1px edge 描边与顶部内高光 `inset 0 1px 0 rgba(255,255,255,0.06)`、内距 16。重点公告或置顶卡顶缘可加 2px accent 珊瑚红局部高亮条 |
| 按钮 | 圆角 8，最小高 44。主按钮珊瑚红 action 配曜石黑 onAction 字，次按钮 keycap 深灰底配 1px edge 边与 ink 字。图标 20，交互热区 ≥44×44，纯图标配可读名称。长文换行增高，核对原生按钮默认样式 |
| 次入口 | 采用顶部 12px 圆角 paper 检索框（高 ≥48）、暗红 selected 6px 等宽版本/命令胶囊，以及浮于胶囊轨道内的图标/模式分段切换器 |
| 列表项 | 最小高 52，1px edge 分隔或作为指令面板内分组行（左 20 图标、中指令名与简述、右 keycap 等宽键帽或标签），选中行切至 selected 底配 link 字与勾选，大字改上下排。仅可进详情的副描述允许省略 |
| 输入 | 标签常显，paper 深底配 ink 字，搜索框与输入域圆角 12（表单紧凑项可为 8），高 ≥48，内边 12。默认用 --field-border 描边，空白失焦轮廓分明。bindfocus / bindblur 切换 2px link 焦点边，预留占位不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗与浮层用 surface 底配 1px edge 边与顶部内高光、ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 12，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 悬浮全胶囊暗底轨道（高 ≥44），当前项用 keycap 或 selected 实底配高亮图标/文字并加勾选或边框，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义导航时采用距边缘留空 16、圆角 16、surface 底配 1px edge 边的悬浮顶栏并避让返回区与胶囊；原生导航时保持曜石黑底色衔接，长标题可省略，正文保留全称 |

- 按下透明度 0.86，默认反馈 200ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持 8px 圆角与原始尺寸并阻止触发。处于同色面板内时加深描边，确保轮廓可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留输入草稿；成功用 success 配文字或勾选标原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C（24px 页边），左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 指令面板圆角 12±1 配 1px edge 边与顶部内高光，版本/命令胶囊圆角 6±1，按钮圆角 8±1 |
| VIS-004 | 可点击控件热区 ≥44×44，胶囊分段切换与指令行右侧键帽点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，珊瑚红主按钮仅配曜石黑字，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情与日志页 50 个汉字正文按 16/25 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查命令名、插件 ID 与计数，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复提交，失败保留草稿 |
| VIS-009 | 24px 左右页边、命令项间距 12、大区间隔 32，行尾键帽占宽 ≤0.28C 且窄屏自动下移，误差 ≤1 |
| VIS-010 | 顶部搜索与单行输入高 ≥48，多行 ≥100；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [官网首页](https://www.raycast.com/) · [扩展商店](https://www.raycast.com/store) · [定价](https://www.raycast.com/pricing) · [更新日志](https://www.raycast.com/changelog)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
