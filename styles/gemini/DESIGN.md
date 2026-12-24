---
name: "Gemini 风格 · 原生微信小程序"
version: "2.1"
reference: "https://gemini.google.com/app?hl=zh-CN"
date: "2026-12-20"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F0F4F9"
  ink: "#1F1F1F"
  muted: "#51565C"
  action: "#9DD2FF"
  onAction: "#000000"
  link: "#0B57D0"
  danger: "#B42318"
  edge: "#C4C7C5"
  paper: "#FFFFFF"
  selected: "#FFFFFF"
  success: "#146C43"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 32px, lineHeight: 48px, weight: 400, tracking: 0px}
  body: {size: 17px, lineHeight: 26px, weight: 400, tracking: 0px}
  item: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 32px, lineHeight: 48px, weight: 400, tracking: 0px}
  detail: {size: 20px, lineHeight: 28px, weight: 500, tracking: 0px}
spacing: {inset: 12px, stack: 16px, section: 24px}
radius: {panel: 32px, button: 999px, field: 20px}
layout: {gutter: 16px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "0px 0px 20px rgba(0,0,0,0.04)"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 64px}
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

# Gemini 2.1 · 微信小程序设计规范

本规范独立整理，参考 Gemini 的公开视觉设计，非官方规范。

## A. 视觉特征

- 空白首页让用户先想清要写什么。一句轻字重短题居中，下方至多一个示例，输入区独立靠下。禁止用多张推荐卡填满留白。
- 输入是主操作。把文字和提交放到同一圆润容器，两种模式才显示切换。没有附件能力就去掉加号，保持输入起点清楚。
- 一旦有内容，中心让给最近结果。标题移到左侧并缩小，历史用平铺行。去掉标志后仍有「短提示 → 留白 → 输入」的阅读顺序。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。浅影仅属于主输入框。 |
| 文字 | 正文 ink，说明 muted。居中提示用 32/48，进入结果页改左齐 20/28，历史标题 16/24。浅蓝提交配黑字。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 16，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 16.48，muted / surface 为 6.71，onAction / action 为 13.10，link / surface 为 5.78。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 首次居中短题 → 示例 → 下方输入。已有数据改最近结果在上，回访恢复草稿，收起问候 | 只在能直接输入时显示输入面板 |
| 列表 | 左齐日期 → 平铺短标题 → 时间。中等密度，点行继续，浏览时可收起输入区 | 平铺行让出浏览空间 |
| 详情 | 左齐完整标题 → 描述 → 修改。长文直接铺开，仅可继续输入时保留底部入口 | 编辑按需出现 |
| 表单 | 先写核心文本，再展开已有可选字段。提交靠近输入末端，复杂表单改纵向且标签常显 | 提交贴近最后一个字段 |
| 统计 | 周期 → 居中单个结果 → 左齐分项。低密度，切换周期就地更新，缺历史省略比较 | 数字用普通字距 |
| 个人中心 | 左齐身份 → 逐行设置 → 退出。取消居中问候和底部输入，开关与标签同排 | 短标题行与设置对齐 |
| 空状态 | 短提示居中，下方一个可编辑示例，仅在已有相应能力时点选填入草稿。无匹配时改为清空条件 | 没有示例数据时只留输入 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 32))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。输入面板内宽 C−26。扣除 44 的提交热区和 16 间隔，剩余不足 160 时将工具移至下一行。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 32 / 48 / 0 |
| 375×667 | 343 | 32 / 48 / 0 |
| 390×844 | 358 | 32 / 48 / 0 |
| 400×842 | 368 | 32 / 48 / 0 |
| 430×932 | 398 | 32 / 48 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 核心输入与提交共框，单行容器高至少 64，圆角 32，横向内距 12，纵向 9，边 1。多行圆角 20，工具可另起一行。普通输入框不沿用主输入容器的阴影。 |
| 按钮 | 主按钮最小高 44、圆角 999。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 模式选项共享浅灰蓝底，选中用白底加粗。工具与输入同排，附件等能力缺失时释放占位。 |
| 列表项 | 行高至少 64，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 20。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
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
| VIS-003 | 单行输入容器高 ≥64，圆角 32，多行改 20，历史行高 ≥64 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 17/26 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽面板内宽 332，只有提交按钮时输入可用宽 272，间距 16 |
| VIS-010 | 单行输入高 ≥44，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [简体中文入口](https://gemini.google.com/app?hl=zh-CN) · [英文入口](https://gemini.google.com/app?hl=en)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
