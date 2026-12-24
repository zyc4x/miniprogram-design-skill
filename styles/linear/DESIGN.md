---
name: "Linear 风格 · 原生微信小程序"
version: "2.1"
reference: "https://linear.app/"
date: "2026-12-21"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: dark
colors:
  canvas: "#08090A"
  surface: "#141516"
  ink: "#F7F8F8"
  muted: "#A3A9B4"
  action: "#E5E5E6"
  onAction: "#08090A"
  link: "#B8C1FF"
  danger: "#FF9999"
  edge: "#33353A"
  paper: "#141516"
  selected: "#141516"
  success: "#68D7A4"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 24px, lineHeight: 32px, weight: 600, tracking: 0px}
  body: {size: 15px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 24px, lineHeight: 32px, weight: 600, tracking: 0px}
  detail: {size: 32px, lineHeight: 36px, weight: 600, tracking: 0px}
spacing: {inset: 12px, stack: 8px, section: 24px}
radius: {panel: 8px, button: 999px, field: 8px}
layout: {gutter: 24px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 52px}
  input: {minHeight: 48px}
  textarea: {minHeight: 118px}
states:
  pressed: {opacity: 1, scale: 0.97}
  selected: {background: selected, text: ink}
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
  "--pressed-scale": states.pressed.scale
---

# Linear 2.1 · 微信小程序设计规范

本规范独立整理，参考 Linear 的公开视觉设计，非官方规范。

## A. 视觉特征

适合问题跟踪、项目协作与需要高频筛选的密集列表。移除品牌资产后，检查筛选紧接页题，标识列和状态列对齐，亮色只突出主操作。

- 深灰底只抬高正在操作的区域。用近白主按钮和文字强弱建立层级，蓝紫色留给焦点与选择。避免给普通行加发光边框。
- 让用户先决定范围，再扫状态与名称。行首留稳定的标识列，末端留属性。密度来自对齐，按钮仍有独立热区。
- 详情和表单共用左边线。编号、状态留在标题附近，说明单列展开。无标识的业务移除编号列，不造优先级。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。深底靠明度和对齐分层，不加光晕。 |
| 文字 | 正文 ink，说明 muted。近白页题 24/32，说明页可用 32/36。中文不用负字距，蓝紫色只标选择和焦点。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 8，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 18.73，muted / surface 为 7.74，onAction / action 为 15.83，ink / surface 为 17.18。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初次给简短页题和新建。已有数据紧接状态筛选和工作队列，回访保留当前范围 | 优先可执行的工作区 |
| 列表 | 状态、数量、按编号排列的行。左齐名称进详情，行尾属性过长移到下一行 | 状态对齐，窄屏释放编号列 |
| 详情 | 编号和状态、标题、属性、正文、编辑。长历史后置，无记录时隐藏时间线 | 先读标识再展开正文 |
| 表单 | 左齐标签、标题、描述和已有属性，末尾保存，取消回原队列。不要嵌套第二层表单卡 | 错误紧邻属性 |
| 统计 | 周期切换、按状态汇总、分组明细。数值右齐，去掉介绍区 | 维持同一列宽 |
| 个人中心 | 身份、工作区、权限和设置纵排。只读项给原因，支持修改时点行进入 | 权限说明留在对应行 |
| 空状态 | 保留当前过滤条件，清空条件优先于新建，确无记录再引导首项 | 不把空提示做成浮层 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 48))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。编号列宽 64，尾部状态至多 0.3C。两处列间各留 8，名称不足 120 时状态下移。无编号时释放该列。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 24 / 32 / 0 |
| 375×667 | 327 | 24 / 32 / 0 |
| 390×844 | 342 | 24 / 32 / 0 |
| 400×842 | 352 | 24 / 32 / 0 |
| 430×932 | 382 | 24 / 32 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 深色面只抬高输入与当前编辑区。普通行直接落在画布上，编号、名称与状态列共用基线。 |
| 按钮 | 主按钮最小高 44、圆角 999。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 标题后紧接筛选。选中加下划线，浅色操作键与蓝紫焦点分开。 |
| 列表项 | 行高至少 52，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段字号 16，圆角 8。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 视觉层缩至 0.97，外层热区固定，独立主操作预留 46 高。默认反馈 160ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 有编号时固定列宽 64，名称不足 120 时下移状态，行高 ≥52 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 15/24 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 列间 8，区间 24，状态列 ≤0.3C，独立编辑区不套第二层面板 |
| VIS-010 | 单行输入高 ≥48，多行 ≥118。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://linear.app/) · [定价](https://linear.app/pricing) · [文档](https://linear.app/docs/automations) · [联系](https://linear.app/contact/sales)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
