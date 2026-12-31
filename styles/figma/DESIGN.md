---
name: "Figma 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.figma.com/"
date: "2026-12-31"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  paper: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#000000"
  muted: "#595959"
  accent: "#0D99FF"
  action: "#000000"
  onAction: "#FFFFFF"
  link: "#0066CC"
  selected: "#E8F4FF"
  edge: "#D6D6D6"
  danger: "#C81E1E"
  success: "#0D7A3F"
  tintGreen: "#F3FFE3"
  tintBlue: "#E8F1F5"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 32px, lineHeight: 38px, weight: 500, tracking: 0px}
  compact: {size: 26px, lineHeight: 32px, weight: 500, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 500, tracking: 0px}
  body: {size: 16px, lineHeight: 23px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 26px, lineHeight: 32px, weight: 500, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 16px, section: 32px}
radius: {panel: 12px, button: 8px, field: 8px, pill: 999px}
layout: {gutter: 24px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 56px}
  input: {minHeight: 48px}
  textarea: {minHeight: 104px}
states:
  pressed: {opacity: 0.85}
  selected: {background: selected, text: link}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 180ms, reduced: 0ms}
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

# Figma 2.1 · 微信小程序设计规范

本规范独立整理，参考 Figma 的公开视觉设计，非官方规范。

## A. 视觉特征

适合设计协作、模板市场、组件资源库与版本评审工具。去掉品牌标志与彩色图标后，重点识别 24px 宽留白的左齐几何大标题、带 1px 竖向分割线的工具顶栏、柔彩浅底的公告/画板展示卡、序号步骤胶囊条，以及纯黑 8px 圆角矩形操作键。

- 全站以纯白画布与极克制的 1px 浅灰细边建立秩序，零重投影：常规方案与资源卡采用 12px 圆角配 1px edge 描边，专题推荐或公告条则用浅绿 tintGreen 或浅蓝 tintBlue 无描边柔面卡形成画板聚焦。
- 交互主按钮采用纯黑 action 配纯白 onAction 的 8px 圆角矩形，次按钮用纯白底配 1px 纯黑描边；而搜索框与编号步骤切换（如“1 流程 · 2 · 3”）采用全胶囊外形，将执行动作与浏览导航清楚分开。
- 多工具或分类芯片以 20px 小图标加短标签在浅灰 surface 面板内紧凑折行排布，展示卡左下可配圆形翻页/暂停控件，避免重装饰渐变或密集文字墙。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，画布尺寸、版本号与协作人数优先等宽数字。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面用纯白 canvas，社区搜索框、工具集合条与禁用底用浅灰 surface，公告条用浅绿 tintGreen、专题画板卡用浅蓝 tintBlue，输入与浮层用 paper。edge 用于 1px 顶栏底线、竖向分割线与卡片描边 |
| 文字 | 主标题、正文与卡片题名均用纯黑 ink，说明文案、作者名与副信息用中灰 muted，文字链接与选中字用蓝链 link 并加下划线 |
| 强调 | 主按钮用纯黑 action 配纯白 onAction 字，次按钮用 paper 底配 1px ink 描边与 ink 字。选中态用浅蓝 selected 底配 link 字与勾选或描边；accent 仅用于选框焦点环、新功能图标与辅助标记 |
| 节奏 | 芯片与图标间 small 为 8，卡片与字段内距 inset 为 16，卡片与字段组间 stack 为 16，大板块间 section 为 32，页边保持 24 宽留白 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 21.00，muted / surface 为 6.42，onAction / action 为 21.00，link / selected 为 4.99。柔彩浅底卡内一律使用纯黑 ink 正文确保高可读。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 1px 底边顶栏（左标配竖线分隔导航）→ 浅彩公告条 → 左齐 32px 大标题与简述 → 全胶囊搜索或编号步骤条 → 专题画板卡 | 已有最近项目时首屏优先给全胶囊搜索与最近文件卡，省去长篇介绍 |
| 列表 | 全胶囊搜索框 → 浅灰工具/分类芯片面板 → 12px 圆角 1px 描边模板或资源卡列表（预览图 + 标题 + 作者与计数） | 资源卡单列完整展示预览比例，不堆砌过多悬浮角标 |
| 详情 | 面包屑与左齐标题 → 16:10 预览画板框（带 1px edge 边与翻页圆键）→ 属性与版本说明 → 底部纯黑 8px 主操作 | 画板预览置顶且无遮挡文字，属性与说明在下方分层展开 |
| 表单 | 左齐标题与简洁提示 → 12px 描边白底表单卡（单列 8px 圆角输入框纵排）→ 纯黑 8px 确认键 | 标签常显于输入框上方，校验提示贴近对应字段 |
| 统计 | 胶囊周期切换（如月度/年度）→ 12px 描边方案或使用量卡（大号 amount + 含项清单） | 数值左齐突出，不同档位按纵向 12px 描边卡依次对比 |
| 个人中心 | 账号与团队标识 → 浅灰工作区芯片组 → 按文件、插件与权限分组的 1px 细线设置行 | 角色与席位状态直接显示在对应行尾，避免多余弹窗 |
| 空状态 | 保留顶部全胶囊搜索与当前分类 → 一句直白说明 → 纯黑 8px 主操作或重置筛选键 | 保持 24px 宽留白与 1px 边框骨架，无权限时写清申请条件 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 48))，左右留白各 (W − C) / 2。12px 描边面板按 border-box 占满 C，16 内距加 1 描边时内宽为 C − 34。编号步骤条按当前展开项独占宽、未展开项缩为 44×44 编号圆键排成一行，空间不足或大字时改为自动折行。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 26 / 32 / 0 |
| 375×667 | 327 | 32 / 38 / 0 |
| 390×844 | 342 | 32 / 38 / 0 |
| 400×842 | 352 | 32 / 38 / 0 |
| 430×932 | 382 | 32 / 38 / 0 |

- **短屏**　可用高度不足 600 时收紧大标题上下留白至 16，压缩预览画板高度，保留 44 热区与整页滚动。
- **长内容**　左齐大标题超宽自然换行撑高，不截断。英文按词换行，组件路径与文件编号局部断行。金额与席位单价不截断，空间不足整体另起一行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，搜索栏与表单提交按钮在键盘开关前后均须可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 常规方案与模板卡用 paper 底、圆角 12、1px edge 描边、无阴影、内距 16；公告与推荐画板卡用 tintGreen 或 tintBlue 浅彩无边柔面（圆角 16–20）；工具聚合块用 surface 浅灰无边面 |
| 按钮 | 圆角 8 矩形，最小高 44。主按钮 action 纯黑底配 onAction 白字，次按钮 paper 底配 1px ink 边框与 ink 字；画板翻页与播放控制用 44×44 圆形白底 1px edge 描边键。图标 20，热区 ≥44×44，纯图标配可读名称，核对原生按钮默认样式 |
| 次入口 | 社区页采用 surface 全胶囊搜索框（高 ≥48）与多工具图标芯片组；产品页采用序号展开步骤胶囊条（当前项展示序号+名称，其余项为 44×44 圆键），与主按钮清晰分层 |
| 列表项 | 最小高 56，1px edge 底边分隔，左侧 20 图标或缩略标、中间名称弹性伸缩、右侧版本号或协作者计数，大字改上下排。仅可进入全文的副说明允许省略 |
| 输入 | 社区搜索框用 surface 底 999px 全胶囊；表单字段标签常显、paper 底配 ink 字、圆角 8、高 ≥48、内边 12，默认用 --field-border 描边，空白失焦轮廓分明。bindfocus / bindblur 切换 2px accent 蓝框焦点环，预留空间不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗与浮层用 paper 底配 1px edge 边、ink 标题、muted 正文，确认键用 8px 纯黑 action 底配白字。宽度不超过 C，圆角 12，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 浅灰 surface 胶囊轨道（如周期切换，高 ≥44）内选中项用 paper 实底或 selected 底配 link 字并加粗，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 纯白顶栏底接 1px edge 细线，左侧标志与浏览入口之间可置 1px 竖线分隔，避让返回区与胶囊；右侧快捷按钮用 8px 纯黑实底或 1px 黑边（热区 ≥44×44），长标题可省略，正文保留全称 |

- 按下透明度 0.85，默认反馈 180ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持 8px 圆角与原始尺寸并阻止触发。处于 surface 浅灰块内时加深描边，确保边界可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留草稿；成功用 success 配文字或勾选标原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C（24px 页边），左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 方案/模板面板圆角 12±1 配 1px edge 边且零投影，主次操作键圆角 8±1，搜索框或周期切换为全胶囊 |
| VIS-004 | 可点击控件热区 ≥44×44，画板翻页圆键与序号步骤胶囊边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，浅彩柔面卡仅用纯黑正文，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 16/23 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查模板名、组件路径与单价，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复提交，失败保留草稿 |
| VIS-009 | 24px 左右页边、芯片间距 8、卡片间距 16、大板块间距 32，序号步骤胶囊窄屏不溢出，误差 ≤1 |
| VIS-010 | 单行输入与胶囊搜索高 ≥48，多行 ≥104；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [官网首页](https://www.figma.com/) · [方案与定价](https://www.figma.com/pricing/) · [Figma Design](https://www.figma.com/design/) · [社区资源](https://www.figma.com/community)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
