---
name: "GitHub 风格 · 原生微信小程序"
version: "2.1"
reference: "https://github.com/primer/react/issues"
date: "2026-12-20"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F6F8FA"
  ink: "#1F2328"
  muted: "#59636E"
  action: "#1A7F37"
  onAction: "#FFFFFF"
  link: "#0969DA"
  danger: "#B42318"
  edge: "#D1D9E0"
  paper: "#FFFFFF"
  selected: "#F6F8FA"
  success: "#1A7F37"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 20px, lineHeight: 30px, weight: 600, tracking: 0px}
  body: {size: 14px, lineHeight: 21px, weight: 400, tracking: 0px}
  item: {size: 16px, lineHeight: 24px, weight: 500, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 14px, lineHeight: 21px, weight: 500, tracking: 0px}
  amount: {size: 20px, lineHeight: 30px, weight: 600, tracking: 0px}
  count: {size: 12px, lineHeight: 18px, weight: 600, tracking: 0px}
spacing: {inset: 12px, stack: 12px, section: 24px}
radius: {panel: 6px, button: 6px, field: 6px, pill: 999px}
layout: {gutter: 16px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 60px}
  input: {minHeight: 44px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 0.82}
  selected: {background: selected, text: ink}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 120ms, reduced: 0ms}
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

# GitHub 2.1 · 微信小程序设计规范

本规范独立整理，参考 GitHub 的公开视觉设计，非官方规范。

## A. 视觉特征

- 首页和列表把对象名、主要动作、筛选放到第一组，数据紧跟其后。新建与页题共行，详情页换成编辑，避免头图把第一条记录挤走。
- 一组记录共用浅灰表头和一道外框。行内先读标题，再读编号、状态和时间。只有计数和短标签用胶囊，长说明放入详情。
- 绿底只给当前提交动作，蓝字用于跳转。用字重和下划线表示当前范围。即使移除标志和颜色，表头计数、连续行与紧凑工具条仍能识别。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。仅表头与次要控件使用浅灰底。 |
| 文字 | 正文 ink，说明 muted。页题 20/30，记录名 16/24，短计数 12/18。绿色只给写入，蓝色链接用于跳转。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。短计数与所属标签共用点击区。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 12，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 15.80，muted / surface 为 5.74，onAction / action 为 5.08，ink / surface 为 14.84。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 左齐对象名与主操作、范围计数、最近记录。初访省略空统计，回访恢复上次范围 | 主操作与标题共行 |
| 列表 | 搜索 → 灰表头与状态计数 → 连续行。高密度，点标题看详情，长标签移到下一行 | 共用一个表头和外框 |
| 详情 | 编号和状态 → 完整标题 → 说明与历史。编辑紧邻标题，无历史去掉时间线 | 窄屏先下移属性 |
| 表单 | 标题 → 说明 → 分类 → 底部绿色保存。标签在框外，取消用次按钮 | 整组字段左对齐 |
| 统计 | 周期筛选 → 总量 → 各状态计数表。名称左齐数字右齐，无趋势数据省略图 | 数字列固定对齐线 |
| 个人中心 | 身份 → 分组权限行 → 退出。紧凑左齐，无权限时展示只读说明 | 只读行不显示操作外观 |
| 空状态 | 保留表头，框内居中给出新建或清除筛选，只留一个动作 | 保留表头，避免增加卡片 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 32))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。外框内的行内容宽 C−26。页题与主要动作之和加 12 超过 C 时，操作移到下一行。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 20 / 30 / 0 |
| 375×667 | 343 | 20 / 30 / 0 |
| 390×844 | 358 | 20 / 30 / 0 |
| 400×842 | 368 | 20 / 30 / 0 |
| 430×932 | 398 | 20 / 30 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 浅灰表头内距 8，表头和所有行共用一个圆角 6 的外框。边和行间分隔均为 1，无阴影。 |
| 按钮 | 主按钮最小高 44、圆角 6。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 状态计数与标签共用热区。当前范围加下划线，搜索占一行，筛选紧跟。 |
| 列表项 | 行高至少 60，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 6。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 按下时装饰层透明度 0.82，文字和实底保持不透明，无装饰层时加内描边。默认反馈 120ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 表头内距 8、共用边宽 1、圆角 6，名称 16/24 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 14/21 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽行内容 332。页题与动作间距 12，超宽折行，表头不重复 |
| VIS-010 | 单行输入高 ≥44，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://github.com/) · [仓库](https://github.com/primer/react) · [议题列表](https://github.com/primer/react/issues)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
