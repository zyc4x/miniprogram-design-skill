---
name: "Headspace 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.headspace.com/"
date: "2026-12-21"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F9F4F2"
  ink: "#2D2C2B"
  muted: "#44423F"
  action: "#2D2C2B"
  onAction: "#FFFFFF"
  link: "#0040EA"
  danger: "#B42318"
  edge: "#E2DED9"
  pressed: "#141313"
  paper: "#FFFFFF"
  selected: "#F9F4F2"
  success: "#146749"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 30px, lineHeight: 38px, weight: 700, tracking: 0px}
  body: {size: 18px, lineHeight: 26px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 30px, lineHeight: 38px, weight: 700, tracking: 0px}
  item: {size: 24px, lineHeight: 30px, weight: 700, tracking: 0px}
spacing: {inset: 12px, stack: 20px, section: 20px}
radius: {panel: 24px, button: 32px, field: 8px}
layout: {gutter: 16px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 48px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 76px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, translateY: 2px, background: pressed, text: onAction}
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
  "--pressed-translate-y": states.pressed.translateY
  "--pressed-background": colors.pressed
  "--pressed-text": colors.onAction
---

# Headspace 2.1 · 微信小程序设计规范

本规范独立整理，参考 Headspace 的公开视觉设计，非官方规范。

## A. 视觉特征

适合日常练习、轻量打卡与一次只引导一个步骤的服务。移除品牌资产后，检查一个暖色引导面先于白底选项，按钮紧随当前步骤。

- 首次进入先给一个简短问题和一件可做的事。整体居中留白，按钮紧跟提示。已有记录时换成当前练习，不用一组指标代替引导。
- 大圆角暖色面只用于当前一步。选项是窄圆角、带边线的白色行，文字在左，动作在右。长说明和错误左齐。
- 画面为提示服务。图放在操作后方的独立区域，睡眠等长内容可出现进度，无音频时不画进度条，没有素材时收起图片区。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。暖底只给当前一步。 |
| 文字 | 正文 ink，说明 muted。提示 30/38、卡题 24/30，正文 18/26。短句居中，解释左齐。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 20，跨区 section 为 20。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 13.94，muted / surface 为 9.18，onAction / action 为 13.94，ink / surface 为 12.78。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访居中提示下一步。已有数据让当前步骤占据暖色面，回访继续上次项目，其他选项下移 | 只给当前步骤暖色背景 |
| 列表 | 简短提问后给左齐选项行，整行进入详情。较长解释留在下一页 | 每个可选项自成一行 |
| 详情 | 标题、简短时长或说明、开始按钮、详细步骤，编辑为文字入口，无真实时长不显示 | 引导与说明分层 |
| 表单 | 一次一组字段，标签左齐，备注在标题下，末尾保存，校验失败不折叠 | 提示靠近字段 |
| 统计 | 先给周期和一句完成情况，再给清单与日期，缺少记录不推断趋势 | 缺数据时省略图形 |
| 个人中心 | 身份在上，偏好按白底行排列，编辑在对应行，省略练习面板 | 去掉引导插图 |
| 空状态 | 一句中性提示和新建键，失败时改为重试，不用完成率或倒计时施压 | 无操作时只解释原因 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 32))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。引导面内宽 C−32。长说明移到详情，错误不截断。短屏先收插图，不压缩选择行。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 30 / 38 / 0 |
| 375×667 | 343 | 30 / 38 / 0 |
| 390×844 | 358 | 30 / 38 / 0 |
| 400×842 | 368 | 30 / 38 / 0 |
| 430×932 | 398 | 30 / 38 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 一个暖色引导面，圆角 24，内距 16。选择行用白底、2px 边、圆角 8，正文不加阴影。 |
| 按钮 | 主按钮最小高 48、圆角 32。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 主动作跟随提示，两侧内距 20。选项纵排，名称左齐，尾部放文字动作。 |
| 列表项 | 行高至少 76，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 8。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 主按钮下移 2 并加深，预留底部空间。默认反馈 150ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 暖色面圆角 24，选择行高 ≥76、圆角 8、边宽 2 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 18/26 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽引导面内宽 326，面间 20，表单与普通行内距 12 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://www.headspace.com/) · [冥想](https://www.headspace.com/meditation) · [睡眠](https://www.headspace.com/sleep)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
