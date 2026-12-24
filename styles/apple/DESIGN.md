---
name: "Apple 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.apple.com.cn/"
date: "2026-12-19"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F5F5F7"
  ink: "#1D1D1F"
  muted: "#626265"
  action: "#0071E3"
  link: "#0066CC"
  danger: "#B42318"
  edge: "#D2D2D7"
  onAction: "#FFFFFF"
  paper: "#FFFFFF"
  selected: "#F5F5F7"
  success: "#18763A"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 44px, lineHeight: 52px, weight: 600, tracking: 0px}
  section: {size: 24px, lineHeight: 32px, weight: 600, tracking: 0px}
  body: {size: 17px, lineHeight: 25px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  amount: {size: 36px, lineHeight: 44px, weight: 600, tracking: 0px}
spacing: {inset: 16px, stack: 20px, section: 32px, actions: 14px, gallery: 20px}
radius: {panel: 28px, button: 980px, field: 12px}
layout: {gutter: 24px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 60px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 0.78}
  selected: {background: selected, text: ink}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 160ms, reduced: 0ms, slide: 300ms}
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

# Apple 2.1 · 微信小程序设计规范

本规范独立整理，参考 Apple 的公开视觉设计，非官方规范。

## A. 视觉特征

- 首屏讲清一个对象。官网用产品图，工具用可读的真实结果或内容预览。删掉标志后仍应看得出主体。没有数据就给出下一步，不用装饰图伪造结果。
- 区分浏览和聚焦。产品集合以大字左对齐建立起点，单项展示可以居中。仅平级内容使用横向浏览，保留下张卡的边缘和可点击的切换方式。长清单纵向展开。
- 层级来自字号、明暗和留白。大圆角留给独立展示面，内容行直接放在白底上。避免每个字段加底板、阴影或图标。线性小图标有明确动作。
- 一组只强调一个实心主按钮，次操作描边或文字链接。高频操作就近出现。取消悬停依赖，按下改变透明度，禁用同时拦截事件。动画只解释位置或状态变化。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。仅独立展示面切换底色，内容行用留白分组。 |
| 文字 | 正文 ink，说明 muted。展示短题左齐，区题用 24/32，单项可居中，统计大数用 36/44。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。蓝底白字仅用不透明实底。 |
| 节奏 | 常规内距 inset 为 16，同组 stack 为 20，跨区 section 为 32。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 16.83，muted / surface 为 5.58，onAction / action 为 4.70，ink / surface 为 15.46。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访展示一个对象与主操作。已有数据突出真实结果，回访直接接续最近内容 | 主体与一组主次按钮优先 |
| 列表 | 紧凑页题、筛选、连续行。返回时沿用已有范围，长列表不做横滑 | 左齐紧排，共用分隔线 |
| 详情 | 标题、摘要、完整内容、可用操作。阅读为主时移除大图和横滑 | 长文从标题左边线展开 |
| 表单 | 字段按含义分组，标签常显。错误紧随字段，末尾提交 | 切分为少量语义组 |
| 统计 | 左齐周期 → 单个大数或图 → 分类和分母。金额完整，缺数据不绘制趋势 | 图表只表达真实数据 |
| 个人中心 | 身份信息 → 分组设置 → 退出。不使用营销式大面板 | 次操作跟随对应设置 |
| 空状态 | 简短原因和一个可执行入口。加载锁操作，失败可重试，无权限说明原因 | 不绘制假完成环 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 48))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。双卡预览首卡宽 C−20，卡间 20，下一张从版心右边线开始露出。仅一项时占满 C，大字时转纵排。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 44 / 52 / 0 |
| 375×667 | 327 | 44 / 52 / 0 |
| 390×844 | 342 | 44 / 52 / 0 |
| 400×842 | 352 | 44 / 52 / 0 |
| 430×932 | 382 | 44 / 52 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 独立展示面用 surface，圆角 28，不加阴影。正文直接排在画布上，避免重复分卡。 |
| 按钮 | 主按钮最小高 44、圆角 980。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 同组主次按钮间距 14。仅平级对象横向浏览，同时提供可点击的切换入口。 |
| 列表项 | 行高至少 60，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 12。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 按下时装饰层透明度 0.78，文字和实底保持不透明，无装饰层时加内描边，画廊切换 300ms，不自动轮播。默认反馈 160ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 展示面圆角 28，数字用 36/44，正文行不嵌套展示面 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 17/25 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽首卡 322，间距 20，单项宽 342。横滑和点击均可切换 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://www.apple.com.cn/) · [iPhone 页](https://www.apple.com.cn/iphone/)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
