---
name: "Duolingo 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.duolingo.com/"
date: "2026-12-20"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#FFFFFF"
  ink: "#4B4B4B"
  muted: "#626262"
  action: "#58CC02"
  onAction: "#193900"
  link: "#006A99"
  danger: "#B42318"
  edge: "#E5E5E5"
  base: "#58A700"
  paper: "#FFFFFF"
  selected: "#FFFFFF"
  success: "#306900"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 28px, lineHeight: 36px, weight: 700, tracking: 0px}
  body: {size: 17px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 16px, lineHeight: 24px, weight: 700, tracking: 0px}
  amount: {size: 28px, lineHeight: 36px, weight: 700, tracking: 0px}
spacing: {inset: 12px, stack: 12px, section: 24px}
radius: {panel: 16px, button: 12px, field: 12px}
layout: {gutter: 24px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 2px, shadow: "none"}
  button: {minHeight: 50px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 60px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, translateY: 4px, secondaryY: 2px}
  selected: {background: selected, text: ink}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 100ms, reduced: 0ms}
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
  "--pressed-translate-y": states.pressed.translateY
  "--pressed-secondary-y": states.pressed.secondaryY
---

# Duolingo 2.1 · 微信小程序设计规范

本规范独立整理，参考 Duolingo 的公开视觉设计，非官方规范。

## A. 视觉特征

适合学习、练习和有明确下一步的任务。去掉品牌标志后，重点看下一项在上，主按钮和次按钮有不同厚度。

- 首页把进度和下一步置中，完成后原地更新分子。没有分母就显示当前任务，禁止虚构经验值。
- 选择页给短分类同等面积，图形在上、名称和数量在下。长任务回到左齐单列，避免每句话都居中。
- 实体按键用垂直厚度区分主次。普通列表行去掉底座，可选择的卡片保留厚底，只有可执行动作能下沉。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。同色区域用边线与底座区分，不靠投影堆叠。 |
| 文字 | 正文 ink，说明 muted。居中粗体只给下一步，正文与长说明左齐。亮绿配深绿字，禁止白色小字。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。base 只作按键底座。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 12，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 8.72，muted / surface 为 6.10，onAction / action 为 6.18，ink / surface 为 8.72。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初次居中新建，已有数据展示完成数和下一项，回访直接继续。分类选择放后面 | 单一下一步居中，说明靠近按钮 |
| 列表 | 分类后左齐列出条目。已有进度放在名称下方，操作位于行尾 | 长名称增高，保留独立操作 |
| 详情 | 居中展示当前对象和状态，长说明左齐，操作紧随说明，省略分类网格 | 只有交互项才有底座 |
| 表单 | 左齐常显标签，标题后放备注，末尾并列信息改成纵排按钮组 | 先读字段，后看主次动作 |
| 统计 | 周期后居中显示完成数与总数，下方左齐分组，缺分母省略比率 | 主值居中，分项靠左 |
| 个人中心 | 左齐身份和设置行，编辑入口随行，不做闯关路径 | 弱化图形和按键厚度 |
| 空状态 | 居中一句起步说明与新建键，筛选无结果改为清除条件 | 无真实进度时不画进度条 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 48))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。短选项在 C≥312 且文字可完整展示时用两列，每列 (C−12)/2。长选项或大字改单列。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 28 / 36 / 0 |
| 375×667 | 327 | 28 / 36 / 0 |
| 390×844 | 342 | 28 / 36 / 0 |
| 400×842 | 352 | 28 / 36 / 0 |
| 430×932 | 382 | 28 / 36 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 等权选择卡用 16 圆角、2px 边和 4px 底边。纯阅读行平铺，没有可执行动作就不加底座。 |
| 按钮 | 主按钮最小高 50、圆角 12。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 主次操作纵排，间距 12。主按钮底座用 base，次按钮用 edge，按下各自下沉到底。 |
| 列表项 | 行高至少 60，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 12。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 主按钮下沉 4，次按钮下沉 2，底座同步收起，松开复位。默认反馈 100ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 选择卡圆角 16，边 2、底边 4，主按钮高至少 50 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 17/24 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 375 宽短选项各 157.5，间距 12。320 宽单列，按键下方留 4 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://www.duolingo.com/) · [课程](https://www.duolingo.com/courses)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
