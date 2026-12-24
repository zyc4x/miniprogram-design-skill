---
name: "Gumroad 风格 · 原生微信小程序"
version: "2.1"
reference: "https://gumroad.com/"
date: "2026-12-20"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#F4F4F0"
  surface: "#FFFFFF"
  ink: "#000000"
  muted: "#51514D"
  action: "#000000"
  onAction: "#FFFFFF"
  link: "#000000"
  danger: "#B42318"
  edge: "#000000"
  accent: "#FF90E8"
  paper: "#FFFFFF"
  selected: "#FFFFFF"
  success: "#006747"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 36px, lineHeight: 44px, weight: 400, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 18px, lineHeight: 26px, weight: 500, tracking: 0px}
  amount: {size: 36px, lineHeight: 44px, weight: 400, tracking: 0px}
  item: {size: 18px, lineHeight: 26px, weight: 500, tracking: 0px}
spacing: {inset: 12px, stack: 16px, section: 24px}
radius: {panel: 4px, button: 4px, field: 4px}
layout: {gutter: 16px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "none"}
  button: {minHeight: 56px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 60px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, translateX: 2px, translateY: 2px}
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
  "--pressed-translate-x": states.pressed.translateX
  "--pressed-translate-y": states.pressed.translateY
---

# Gumroad 2.1 · 微信小程序设计规范

本规范独立整理，参考 Gumroad 的公开视觉设计，非官方规范。

## A. 视觉特征

适合作品目录、交易信息与带搜索的工具。去掉品牌标志后，重点看大标题、黑色按钮和检索框共轴，状态标签与条目共框。

- 首次进入用大字提出一个目标，紧接实心操作与等宽搜索。进入结果后收小标题，把空间交给内容。
- 目录的图、说明、价格在一个细黑框内分层。短价格或状态用一小片粉色，不能让每个字段都有强调色。
- 位移只发生在可操作物体上，静止卡片保持平面。无图的清单直接用分隔线。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。粉色 accent 只做短标签底或焦点外环，标签配黑字。 |
| 文字 | 正文 ink，说明 muted。初访标题 36/44，进入目录收至 18/26。暖灰画布与白色面板靠黑线区分。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 16，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 19.05，muted / surface 为 7.97，onAction / action 为 21.00，ink / surface 为 21.00。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访大标题接新建再搜索，有记录时突出数量与搜索，回访保留检索词，去掉宣传图 | 缩小范围后弱化引导 |
| 列表 | 搜索占首行，左齐标题与粉色状态同框，点整行查看，筛选紧邻输入 | 单框分层，长行改纵排 |
| 详情 | 标题和状态先读，再读说明，主要操作紧随说明，破坏性操作单独后置 | 仅一个短值用粉底 |
| 表单 | 标签在框外，标题和说明顺排，黑色保存键收尾，取消用白底 | 操作与字段等宽 |
| 统计 | 大数居中，周期可切换，分类用黑线切行，仅当前总数用粉色 | 只强调一个汇总值 |
| 个人中心 | 身份与偏好左齐分栏，点行修改，去掉海报标题 | 保留细线，去掉封面 |
| 空状态 | 居中显示结果为零，保留搜索词，清空或新建择一突出 | 不绘制虚假条目 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 32))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。卡片内宽 C−26，侧边留出 2 的按压位移。标题按词换行，数据页去掉大字引导。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 36 / 44 / 0 |
| 375×667 | 343 | 36 / 44 / 0 |
| 390×844 | 358 | 36 / 44 / 0 |
| 400×842 | 368 | 36 / 44 / 0 |
| 430×932 | 398 | 36 / 44 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 图、说明与价格共用一圈 1px 黑边，圆角 4。粉色 accent 只衬一个关键值，静止内容不加投影。 |
| 按钮 | 主按钮最小高 56、圆角 4。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 主操作和搜索上下同宽，相隔 16。短标签留在框内，长条件换行。 |
| 列表项 | 行高至少 60，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 4。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 按下向右下各移动 2，露出粉色边。焦点用黑线配外层粉环。默认反馈 150ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 目录边宽 1，圆角 4，主按钮高 ≥56，粉底用黑字 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 16/24 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 主操作和搜索同宽，相距 16，按下右移下移各 2，邻项不动 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://gumroad.com/) · [发现页](https://gumroad.com/discover)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
