---
name: "Vercel 风格 · 原生微信小程序"
version: "2.1"
reference: "https://vercel.com/"
date: "2026-12-29"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: dark
colors:
  canvas: "#000000"
  paper: "#0A0A0A"
  surface: "#141414"
  ink: "#EDEDED"
  muted: "#A1A1A1"
  action: "#EDEDED"
  onAction: "#0A0A0A"
  link: "#50A8FF"
  selected: "#1F1F1F"
  edge: "#2E2E2E"
  danger: "#FF6B70"
  success: "#00CA52"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 32px, lineHeight: 40px, weight: 600, tracking: 0px}
  compact: {size: 26px, lineHeight: 34px, weight: 600, tracking: 0px}
  title: {size: 24px, lineHeight: 32px, weight: 600, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 28px, lineHeight: 36px, weight: 500, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 12px, section: 32px}
radius: {panel: 6px, button: 999px, field: 6px}
layout: {gutter: 24px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 16px, hit: 44px}
  row: {minHeight: 52px}
  input: {minHeight: 48px}
  textarea: {minHeight: 150px}
states:
  pressed: {opacity: 0.85}
  selected: {background: selected, text: ink}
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

# Vercel 2.1 · 微信小程序设计规范

本规范独立整理，参考 Vercel 的公开视觉设计，非官方规范。

## A. 视觉特征

适合状态监控、部署发布、版本变更日志与极简工程文档。去色并隐藏标志后，重点识别零阴影的纯黑 1px 共边网格、直白反色全胶囊主按钮与等宽状态标签的尖锐对比。

- 全站零投影，层级只靠纯黑 canvas、近黑 paper 与 1px edge 细线建立。方案或模块列表共用 1px 外框与内部横隔线，格内不套多余圆角卡片。
- 形状严格二分：操作按钮和状态徽章使用全胶囊（999px），输入框、分段切换与网格单元使用 6px 小圆角或 0px 共边直角，禁止混用大圆角卡片。
- 时间戳、版本号、系统状态与核心读数使用等宽风格并与正文左齐，语义彩点仅标记运行正常或异常，不在黑底上堆砌彩色背景块。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，日志日期、版本号与数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 页面纯黑用 canvas，输入控件与分段轨道用 paper，次级容器与禁用态用 surface，所有模块边界由 1px edge 描绘，不使用投影或发光边框 |
| 文字 | 正文与标题用 ink，辅助说明与表单提示用 muted。中文不使用官网英文的强负字距，通过字号落差区分展示标题与正文 |
| 强调 | 主操作用反色 action 底配 onAction 字，次操作用 paper 底配 1px edge 边与 ink 字。link 仅用于文本链接、聚焦外环与系统正常状态点，success 与 danger 只标状态 |
| 节奏 | 标签到输入 small 为 8，按钮纵排 stack 为 12，网格单元内距 inset 为 16，区块间隔 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 17.94，muted / surface 为 7.13，onAction / action 为 16.91，ink / selected 为 14.08。半透明细线在深底合成后须保持清晰可见。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访给居中大标题 → 等宽副说明 → 全宽纵排双胶囊操作；已有运行数据时改为顶部状态摘要条 → 1px 共边监控网格 | 网格首屏突出最新状态与主操作，省去装饰横幅 |
| 列表 | 吸顶二级菜单或分段切换 → 1px 细线分隔的变更日志或部署行 | 日期与状态标签等宽左齐，超宽多列记录支持局部横滑或窄屏折行 |
| 详情 | 目录返回条 → 左齐标题与简介 → 紧凑胶囊主操作 → 正文与等宽代码或参数表 | 文档与配置单列展开，关联条目用 1px 细线卡承接 |
| 表单 | 左齐标题与关键指标行 → 单列垂直表单（字段间留 24–32）→ 隐私开关卡 → 左齐胶囊提交键 | 输入框直接落在黑底或 1px 细线框内，不套厚重多层卡片 |
| 统计 | 周期分段切换 → 1px 共边指标网格 → 逐行资源用量明细 | 汇总读数用 amount，配额与实耗右齐，无对比数据时省去图表 |
| 个人中心 | 账号与团队名称 → 系统状态行 → 1px 细线分组设置项 | 弱化头像装饰，权限与主题切换放在独立行内 |
| 空状态 | 保留筛选与目录栏 → 单行等宽状态说明 → 单个胶囊新建或重置操作 | 不弹全屏插画，直接回到可执行动作 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 48))，左右留白各 (W − C) / 2。共边网格与表单框按 border-box 占满 C，常规 16 内距加 1 描边时内宽为 C − 34。表格类日志窄屏保留固定字段换行，仅在列数不可合并时允许容器内横向滚动并保持整页无横滚。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 26 / 34 / 0 |
| 375×667 | 327 | 32 / 40 / 0 |
| 390×844 | 342 | 32 / 40 / 0 |
| 400×842 | 352 | 32 / 40 / 0 |
| 430×932 | 382 | 32 / 40 / 0 |

- **短屏**　可用高度不足 600 时取消首屏居中留白，将标题到主操作的垂直间距收至 16，保留 44 热区并允许整页滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，命令与长标识局部断行。金额与配额数字不加宽字距，空间不足先整段另起一行，保留符号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 零阴影，1px edge 描边，独立卡圆角 6，内距 16。同组方案或监控块采用共边 1px 网格堆叠，格内以 1px 横线区分抬头与明细 |
| 按钮 | 全胶囊圆角 999，最小高 44。主按钮反色 action 底配 onAction 字，次按钮 paper 底配 1px edge 边与 ink 字。图标 16，交互热区 ≥44×44，纯图标配可读名称。长文增高，核对原生按钮默认样式 |
| 次入口 | 位于顶部二级栏或标题下方，采用 6px 圆角分段切换（轨道 paper 底配 1px edge 边）与带底线的文字入口，不与 999px 主操作胶囊混淆 |
| 列表项 | 最小高 52，1px edge 底边分隔，等宽元信息与主标题分列对齐，大字改上下排。仅可点开全文的日志摘要允许省略 |
| 输入 | 标签常显，paper 底配 ink 字，圆角 6，高 ≥48，内边 12。默认用 --field-border 描边，不依赖低对比暗线作为唯一边界。bindfocus / bindblur 切换 2px link 焦点边，预留空间避免抖动。允许完成键提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 1px edge 边、ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 6，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 分段轨道圆角 6，内边距 4，选中项用 selected 底配 ink 字并加标记或底线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 顶部条纯黑底配滚动后 1px edge 底边，自定义标题避让返回区与胶囊；文档页可加一层 1px 细线吸顶目录触发条，长标题可省略，正文保留全称 |

- 按下透明度 0.85，默认反馈 150ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时反馈。
- 禁用按钮使用 surface 底、muted 字和 1px edge 描边，维持原尺寸与胶囊外形并阻止事件触发，在纯黑与近黑面板上轮廓均须可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留输入草稿；成功用 success 配状态点与文字原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，整页无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行不截断 |
| VIS-003 | 面板与网格单元零投影、1px edge 描边且圆角 ≤6，主次按钮圆角 999 与容器形态严格区分 |
| VIS-004 | 可点击控件热区 ≥44×44，相邻胶囊操作与二级栏按钮边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 16/24 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查日志、标识与费用，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复提交，失败保留草稿 |
| VIS-009 | 按钮纵排间距 12，字段标签到输入间距 8，区块间距 32；多行输入框高度 ≥150 |
| VIS-010 | 单行输入高 ≥48，多行 ≥150；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [首页](https://vercel.com/) · [定价](https://vercel.com/pricing) · [文档](https://vercel.com/docs) · [联系表单](https://vercel.com/contact/sales)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
