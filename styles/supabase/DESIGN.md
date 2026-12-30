---
name: "Supabase 风格 · 原生微信小程序"
version: "2.1"
reference: "https://supabase.com/"
date: "2026-12-29"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: dark
colors:
  canvas: "#131413"
  paper: "#161716"
  surface: "#191A19"
  ink: "#EDEFEE"
  muted: "#9E9F9E"
  accent: "#3ECF8E"
  action: "#006338"
  onAction: "#EDEFEE"
  link: "#4ACD8B"
  selected: "#1F201F"
  edge: "#343534"
  danger: "#FF7B66"
  success: "#4ACD8B"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 30px, lineHeight: 38px, weight: 500, tracking: 0px}
  compact: {size: 26px, lineHeight: 34px, weight: 500, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 500, tracking: 0px}
  body: {size: 15px, lineHeight: 23px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 32px, lineHeight: 36px, weight: 500, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 16px, section: 32px}
radius: {panel: 16px, button: 8px, field: 8px}
layout: {gutter: 24px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 18px, hit: 44px}
  row: {minHeight: 56px}
  input: {minHeight: 48px}
  textarea: {minHeight: 100px}
states:
  pressed: {opacity: 1, scale: 0.97}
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
  "--pressed-scale": states.pressed.scale
---

# Supabase 2.1 · 微信小程序设计规范

本规范独立整理，参考 Supabase 的公开视觉设计，非官方规范。

## A. 视觉特征

适合数据看板、后台配置、开发者工具与深色表单工作台。去掉品牌标志与配色后，重点识别 16px 大圆角便当盒面板、卡片内向内凹陷的输入域、带标签切换的命令预览卡与两列连接器网格。

- 深色画布上用 1px 细边 16px 圆角面板组织功能模块，输入表单整体装进一张抬升面板，而字段本身略暗于面板形成内凹感，与悬浮白卡或裸露网格形成明确区分。
- 采用“深翠实底主按钮 + 亮翠小面积强调”的双层绿色策略：主按钮用沉稳深翠 action 配浅白字，亮翠 accent 与 link 只用于双段标题下半句、勾选图标、当前标签与聚焦环，避免刺眼荧光大按钮。
- 关键配额、档位与数值使用等宽数字突出显示，底部工具网格按两列等宽排布图标加名称，窄屏或大字退为单列。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，档位数值、代码段与接口键值优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用带微绿调的深炭 canvas，功能便当卡与表单外卡用 surface，表单内凹输入域用 paper，按钮次级填充与选中底用 selected，edge 勾勒 1px 面板与字段边界 |
| 文字 | 正文与标题用 ink，说明与标签用 muted。首屏双段标题仅第二段可用 link 提亮，正文段落保持单一 ink 字色 |
| 强调 | 主按钮用深翠 action 配 onAction 字，次按钮用 selected 底配 1px edge 边与 ink 字。链接用 link 并加下划线，选中态用 selected 底配 link 字与勾选图标。accent 仅用于图标、徽章与焦点环 |
| 节奏 | 按钮横排或标签到输入 small 为 8，便当卡内距 inset 为 16，卡片与字段组间距 stack 为 16，大区间隔 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 15.99，muted / surface 为 6.57，onAction / action 为 6.40，link / selected 为 8.09。半透明渐变描边须按深底合成后的实色检查。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访给左齐双段大标题 → 简介 → 并排主次双矩形按钮 → 纵向 16px 圆角便当功能卡；已有项目数据时改为顶部状态与快捷入口 → 模块便当卡 | 双按钮并排于首屏上半，下面逐卡展开能力或连接项 |
| 列表 | 顶部工具条（搜索与筛选）→ 1px 细线分隔的对照表行或两列图标连接器网格 | 两列图标网格用于快速接入，多字段记录改单列对齐行 |
| 详情 | 图标徽章与左齐标题 → 带页内标签的预览或命令卡片（含复制键）→ 1px 分隔线 → 两列相关入口 | 顶部优先给可执行预览块，长说明后置展开 |
| 表单 | 左齐标题与说明 → 单个 16px 圆角 surface 表单卡（内凹 paper 字段纵排 → 1px 分隔线 → 全宽深翠提交键） | 所有输入归拢在一张表单卡内，错误提示紧跟对应字段 |
| 统计 | 居中档位或周期切换 → 等宽大号汇总数值 → 带绿色勾选标记的分项清单 | 数值用 amount 等宽呈现，配额对比行固定 56 以上高度 |
| 个人中心 | 账号与项目标识 → 16px 圆角配置分组卡（含开关与只读配额行） | 开关控制留在对应配置行尾，不拆成独立弹窗 |
| 空状态 | 保留当前项目上下文 → 简洁原因与内凹命令或新建提示 → 单一主按钮 | 保持便当卡骨架，无权限时说明所需角色 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 48))，左右留白各 (W − C) / 2。便当卡与表单卡按 border-box 占满 C，内宽为 C − 34（16 内距加 1 描边）。详情页或目录页的连接器网格在 C ≥ 300 且默认字号时排两列，单格宽 (C − 16) / 2；空间不足或大字时退为单列。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 26 / 34 / 0 |
| 375×667 | 327 | 30 / 38 / 0 |
| 390×844 | 342 | 30 / 38 / 0 |
| 400×842 | 352 | 30 / 38 / 0 |
| 430×932 | 382 | 30 / 38 / 0 |

- **短屏**　可用高度不足 600 时将标题上方留白和标题到按钮的间距收至 16，双按钮拥挤时改上下堆叠，保留 44 热区并允许整页滚动。
- **长内容**　标题超宽自动换行撑高。英文按词换行，接口地址、键名与连续串局部断行。金额与配额数字优先独占行或整体另起一行，极长时保留符号、小数和单位折行。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，表单卡内末字段与底部提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | surface 实底配 1px edge 细边、圆角 16、内距 16、无阴影。命令与代码预览卡圆角 10，内置顶部标签栏与复制热区，表单卡内用 1px 横线隔开字段与提交区 |
| 按钮 | 矩形微圆角 8，最小高 44。主按钮深翠 action 底配 onAction 字，次按钮 selected 底配 1px edge 边与 ink 字。图标 18，交互外层 ≥44×44，纯图标配可读名称。长文换行增高，核对原生按钮默认样式 |
| 次入口 | 首屏次按钮与主按钮以 8px 并排，文档与目录页采用两列图标格（行高 ≥56）及带页内标签的预览头，与主表单提交区分层级 |
| 列表项 | 最小高 56，1px edge 分隔或作为便当卡内清单行（左侧 16px 勾选图标 + 主内容弹性伸缩 + 右侧开关或配额），大字改上下排。仅可展开全文的副说明允许省略 |
| 输入 | 标签常显，置于 surface 表单卡内时用略暗的 paper 底配 ink 字形成内凹感，圆角 8，高 ≥48，内边 12。默认用 --field-border 描边，空白失焦时边界仍清晰。bindfocus / bindblur 切换 2px link 焦点边，预留空间不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗和浮层用 surface 底配 1px edge 边、ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 16，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 嵌于预览卡或目录顶部，选中项用 selected 底配 link 字并加底线或勾选，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 深炭顶栏配 1px edge 底边，自定义标题避让返回区与胶囊；工具类页面右侧可放搜索与目录热区（各 ≥44×44），长标题可省略，正文保留全称 |

- 按钮按下时视觉层缩至 0.97，外层触控热区不缩放，默认反馈 200ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时反馈。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持 8px 圆角和原始尺寸并阻止触发。处于同色表单卡内时加深描边，确保轮廓清晰。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留草稿；成功用 success 配文字或勾选原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 便当面板与表单外卡圆角 16±1、1px edge 描边且零阴影，卡片内输入域底色明显暗于卡片形成内凹边界 |
| VIS-004 | 可点击控件热区 ≥44×44，并排双按钮及两列网格项边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 15/23 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查配额、键名与金额，字符完整不撑宽页面 |
| VIS-008 | 按下缩放 0.97、选中、禁用、加载与失败可辨；连点不重复提交，失败不丢草稿 |
| VIS-009 | 390 宽两列连接器单格宽 163、列距 16，320 宽退为单列；并排按钮间距 8，便当卡间距 16 |
| VIS-010 | 单行输入高 ≥48，多行 ≥100；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [首页](https://supabase.com/) · [定价](https://supabase.com/pricing) · [文档](https://supabase.com/docs) · [联系表单](https://supabase.com/contact/sales)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
