---
name: "Wise 风格 · 原生微信小程序"
version: "2.1"
reference: "https://wise.com/zh-cn/"
date: "2026-12-29"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  paper: "#FFFFFF"
  surface: "#EDEEEC"
  ink: "#0E0F0C"
  muted: "#454745"
  action: "#9FE870"
  onAction: "#163300"
  pressed: "#65CF21"
  link: "#163300"
  selected: "#E2F6D5"
  edge: "#D5D7D4"
  danger: "#B51D25"
  success: "#054D28"
  forest: "#163300"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 32px, lineHeight: 36px, weight: 700, tracking: 0px}
  compact: {size: 26px, lineHeight: 30px, weight: 700, tracking: 0px}
  title: {size: 22px, lineHeight: 28px, weight: 600, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 21px, weight: 400, tracking: 0px}
  action: {size: 16px, lineHeight: 22px, weight: 600, tracking: 0px}
  amount: {size: 32px, lineHeight: 36px, weight: 700, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 12px, section: 32px}
radius: {panel: 30px, button: 999px, field: 10px}
layout: {gutter: 16px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "0 6px 20px rgba(0,0,0,0.08)"}
  button: {minHeight: 48px, border: 0px}
  icon: {size: 24px, hit: 48px}
  row: {minHeight: 72px}
  input: {minHeight: 56px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, background: pressed, text: onAction}
  selected: {background: selected, text: onAction}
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
  "--pressed-background": colors.pressed
  "--pressed-text": colors.onAction
---

# Wise 2.1 · 微信小程序设计规范

本规范独立整理，参考 Wise 的公开视觉设计，非官方规范。

## A. 视觉特征

适合汇率换算、费用计算器、透明报价单与多方转账分账。去掉品牌标志与配色后，仍能从 30px 大圆角白底计算器主卡、大号金额输入与左侧切换胶囊、以及 48px 圆形图标引导的透明费用拆解行识别本风格。

- 核心任务优先放在一张 30px 圆角抬升白卡内：上方是带大号数字的输入与结果行（支持居中圆形互换键），中间用 1px 细线隔开，下方是左配 48px 圆形图标徽章、右列费用与到账时间的拆解清单。
- 所有操作按钮、币种或单位选择芯片、汇率锁定标和浮层分段切换一律采用 999px 全胶囊；亮青绿 action 只配深森林绿 onAction 文字，绝不在亮绿底上放白字。
- 首屏可按主题用深森林绿 forest 或亮青绿 action 色块做高反差顶带，帮助页与常规清单回到纯白 canvas 与 48px 圆形图标目录行。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，金额与汇率数字优先等宽加粗显示。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 常规页面用 canvas 白底，计算器核心卡用 paper 配柔和阴影浮于顶带或画布上，中性胶囊与禁用底用 surface，edge 用于卡片内横线与输入描边。forest 顶带配亮绿大题与白字正文 |
| 文字 | 正文与大号金额用近黑 ink，费率说明与次级标签用 muted，链接与高强调标签用深绿 link。紧凑大题用 display，输入和结果金额用 amount |
| 强调 | 主按钮用亮绿 action 底配深绿 onAction 字，按下切到 pressed 底配 onAction 字；次按钮用浅绿 selected 底配 onAction 字；文字型三档操作用透明底配 link 下划线 |
| 节奏 | 图标拆解行纵距 small 为 8，卡内距 inset 为 16，双主按钮纵距 stack 为 12，大区间隔 section 为 32 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 19.23，muted / surface 为 8.05，onAction / action 为 9.45，onAction / pressed 为 6.96。亮绿顶带上的反转按钮改用 forest 底配 action 字并保持高对比。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 醒目紧凑大题 → 30px 圆角白底计算器主卡（双金额行 + 1px 横线 + 圆形图标费用拆解行 + 全宽胶囊主操作） | 首屏直接让用户改数字看实时结果，辅助入口放在主卡之下 |
| 列表 | 全胶囊搜索框 → 48px 圆形图标引导的目录或交易行（左圆标、中双行文字、右金额或箭头） | 单列高清晰扫描，无须套外层卡片 |
| 详情 | 面包屑与左齐标题 → 核心金额与汇率锁定胶囊 → 虚线合计的费用拆解清单 → 底部主操作 | 把每一项手续费与最终到手额摊开说明，不折叠关键扣费 |
| 表单 | 顶部步骤或汇率摘要 → 10px 圆角高输入行（高 ≥56，内嵌单位胶囊或清晰标签）→ 全宽亮绿胶囊提交 | 数值字段突出显示，实时校验与费用提示紧跟输入框 |
| 统计 | 周期切换胶囊 → 大号加粗汇总金额 → 48px 圆形图标分类支出或费率对照行 | 总额用 amount 占视觉中心，无对比数据时省略图表 |
| 个人中心 | 账号标识与认证状态胶囊 → 48px 圆形图标分组入口（收款人、限额、帮助） | 所有行高 ≥72 保持宽松触控，弱化营销横幅 |
| 空状态 | 保留当前搜索或单位设置 → 清晰说明 → 单个全宽胶囊主操作 | 保持 30px 白卡或纯白清晰骨架，不堆多余装饰图 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 32))，左右留白各 (W − C) / 2。30px 圆角计算器主卡按 border-box 占满 C，内部留 16 内距时内宽为 C − 32。金额输入行内左侧选择胶囊占宽 ≤0.36C，右侧大号数字占剩余宽度；大字或极长数字时改为标签在上、金额独占整行。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 26 / 30 / 0 |
| 375×667 | 343 | 32 / 36 / 0 |
| 390×844 | 358 | 32 / 36 / 0 |
| 400×842 | 368 | 32 / 36 / 0 |
| 430×932 | 398 | 32 / 36 / 0 |

- **短屏**　可用高度不足 600 时收紧顶部色带高度，把大题到计算器卡的间距收至 16，保留 48 热区与整页滚动。
- **长内容**　标题超宽时自然换行撑高，不截断。英文按词换行，账单号与连续串局部断行。大号金额空间不足时先缩小一级字号或另起一行独占宽，极长时保留币种、正负号、小数和单位完整折行。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，计算器末字段与底部亮绿提交胶囊均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 核心计算与报价卡用 paper 底、圆角 30、内距 16、柔影 0 6px 20px rgba(0,0,0,0.08)，无外描边；卡内以 1px edge 横线隔开金额输入与费用拆解清单 |
| 按钮 | 全胶囊圆角 999，主次按钮最小高 48。主按钮亮绿 action 底配深绿 onAction 字，次按钮 selected 底配 onAction 字，文字三档键透明底配 link 下划线。图标 24，圆形图标热区 ≥48×48，纯图标配可读名称。长文换行增高，核对原生按钮默认样式 |
| 次入口 | 采用 surface 底中性胶囊芯片（如单位切换、汇率锁定标，高 ≥44）与 48px 圆形图标引导的拆解详情入口，点击拆解项可唤起底部分段明细浮层 |
| 列表项 | 最小高 72，行间 8。左侧 48×48 圆形 surface 图标徽章（内 24 图标），右侧间隔 12 排双行标题与说明及右齐数值，大字改上下排。仅可展开全文的说明允许省略 |
| 输入 | 标签常显，paper 底配 ink 字，圆角 10，高 ≥56，内边 12。金额框支持内嵌单位胶囊与右齐大号数字。默认用 --field-border 描边，空白失焦清晰可辨。bindfocus / bindblur 切换 2px forest 焦点边，预留空间不抖动。允许完成键提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。费用拆解与自定义浮层优先用底部抽屉或居中浮层，paper 底配 ink 标题、muted 正文、虚线总计分隔，确认键用 action 底配 onAction 字。宽度不超过 C，圆角 30，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 全胶囊分段切换轨道，选中项用 selected 底配 onAction 字并加粗与勾选标记，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 顶部条避让返回区与胶囊，可与色带顶区顺色衔接；右侧操作胶囊热区 ≥44×44，长标题可省略，正文保留全称 |

- 主按钮按下切到 pressed 底配 onAction 字，无透明度闪烁，默认反馈 150ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时反馈。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，维持 999px 胶囊外形与 48px 高度并阻止触发。在同色背景上加深描边确保轮廓可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留已填金额；成功用 success 配文字或勾选标记原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 核心计算面板圆角 30±1 且带柔影，费用拆解行含 48×48 圆形图标徽章且行高 ≥72，按钮全胶囊 999 |
| VIS-004 | 可点击控件热区 ≥44×44，主按钮高 ≥48，互换圆键与金额选择胶囊边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，亮绿底禁用白字，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字正文按 16/24 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查汇率、手续费与金额，字符完整不撑宽页面 |
| VIS-008 | 按下换深亮绿底配深绿字、选中、禁用、加载与失败可辨；连点不重复提交，失败不丢草稿 |
| VIS-009 | 费用拆解行纵距 8、圆标到文字横距 12，主次按钮纵距 12，大区间距 32，各项误差 ≤1 |
| VIS-010 | 金额及单行输入高 ≥56，多行 ≥96；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [中国区首页](https://wise.com/zh-cn/) · [汇款费率](https://wise.com/sg/pricing/send-money) · [货币转换器](https://wise.com/zh-cn/currency-converter/) · [中文帮助中心](https://wise.com/zh-cn/help/) · [汇款指南](https://wise.com/zh-cn/help/articles/2977959/%E6%88%91%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8-wise-%E6%B1%87%E6%AC%BE)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
