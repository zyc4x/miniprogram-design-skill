---
name: "Teenage Engineering 风格 · 原生微信小程序"
version: "2.1"
reference: "https://teenage.engineering/"
date: "2026-12-20"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#0F0E12"
  muted: "#535358"
  action: "#0F0E12"
  onAction: "#FFFFFF"
  link: "#0F0E12"
  danger: "#B42318"
  edge: "#D3D4D7"
  pressed: "#444448"
  paper: "#FFFFFF"
  selected: "#F5F5F5"
  success: "#14603C"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 28px, lineHeight: 36px, weight: 400, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 28px, lineHeight: 36px, weight: 400, tracking: 0px}
spacing: {inset: 12px, stack: 8px, section: 24px}
radius: {panel: 10px, button: 10px, field: 10px}
layout: {gutter: 18px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 48px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 60px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, background: pressed, text: onAction}
  selected: {background: selected, text: ink}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 80ms, reduced: 0ms}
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

# Teenage Engineering 2.1 · 微信小程序设计规范

本规范独立整理，参考 Teenage Engineering 的公开视觉设计，非官方规范。

## A. 视觉特征

适合设备控制、计数、库存和参数密集型工具。去掉品牌标志后，重点看主读数、等距按键和编号列共用基准线。

- 商店把一个对象放在大方形展示区，名称与状态紧贴下缘。工具改为大读数和两行小字，不能让空白展示区挤出操作。
- 同级模块共享一条网格线，靠间距和表面灰度分区。双列只用于等权对象，长参数回单列。
- 序号、读数、单位分开对齐，功能键靠近读数。没有真实设备状态就不画指示灯和旋钮。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。灰面用于突出当前读数，参数行不加底。 |
| 文字 | 正文 ink，说明 muted。读数用 28/36，说明用 14/20，靠字号与基线分层，中文不使用极细字。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 8，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 19.23，muted / surface 为 7.01，onAction / action 为 19.23，ink / surface 为 17.64。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访给一个明确入口。已有数据把关键读数放在灰面中央，回访从面板下沿进入队列 | 读数、单位与动作成组 |
| 列表 | 左侧序号、中间名称、右侧状态，点名称查看，短分类可切双列 | 标识列与数值列分开 |
| 详情 | 读数在上，参数名值成对向下排，末尾编辑，省略目录缩略图 | 名称左对齐，值右对齐 |
| 表单 | 按参数逐行录入，单位紧随值，提交紧贴最后一组，不做模拟旋钮 | 参数标签始终可见 |
| 统计 | 周期选择后居中显示总数，明细靠小数点或右边线排，缺测显示未知 | 保留单位与有效位数 |
| 个人中心 | 紧凑身份行后列出配置名和值，点整行编辑，不放展示大图 | 操作与当前值相邻 |
| 空状态 | 灰面显示尚无记录和新建，加载失败保留上次读数并标明时间 | 无可用值时不显示零 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 36))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。仅当 C≥336 且名称简短时使用两列，每格 (C−8)/2。长参数、连续说明和大字回单列。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 284 | 28 / 36 / 0 |
| 375×667 | 339 | 28 / 36 / 0 |
| 390×844 | 354 | 28 / 36 / 0 |
| 400×842 | 364 | 28 / 36 / 0 |
| 430×932 | 394 | 28 / 36 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 单个核心读数置于灰色展示面，单位紧邻数值。多个等权模块才共用网格，不加硬影或装饰旋钮。 |
| 按钮 | 主按钮最小高 48、圆角 10。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 同级功能键沿读数基线排，间隔 8，长标签折行，参数名和值分列。 |
| 列表项 | 行高至少 60，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 10。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 按下实心按钮改为深灰。默认反馈 80ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 展示区圆角 10，图下标注间隔 8，序号和单位分别对齐 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 16/24 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 375 宽单列，390 宽等权短模块各 173、列间 8。无真实读数不画仪表 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://teenage.engineering/) · [商店](https://teenage.engineering/store) · [产品详情](https://teenage.engineering/products/op-1)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
