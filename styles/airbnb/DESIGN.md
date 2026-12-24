---
name: "Airbnb 风格 · 原生微信小程序"
version: "2.1"
reference: "https://zh.airbnb.com/"
date: "2026-12-21"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F7F7F7"
  ink: "#222222"
  muted: "#6C6C6C"
  action: "#222222"
  onAction: "#FFFFFF"
  link: "#222222"
  danger: "#B42318"
  edge: "#DDDDDD"
  paper: "#FFFFFF"
  selected: "#F7F7F7"
  success: "#00805A"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 18px, lineHeight: 24px, weight: 600, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 18px, lineHeight: 24px, weight: 600, tracking: 0px}
  detail: {size: 26px, lineHeight: 30px, weight: 500, tracking: 0px}
spacing: {inset: 12px, stack: 12px, section: 24px}
radius: {panel: 20px, button: 8px, field: 12px, search: 28px}
layout: {gutter: 24px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 48px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 72px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, scale: 0.98}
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
  "--pressed-scale": states.pressed.scale
---

# Airbnb 2.1 · 微信小程序设计规范

本规范独立整理，参考 Airbnb 的公开视觉设计，非官方规范。

## A. 视觉特征

适合按条件找服务、收藏地点与比选图文条目。移除品牌资产后，检查搜索先于分类，图下读名称，详情再放大单个对象。

- 先明确搜索范围。结果页把关键条件压成两行摘要，点回去改条件。只有一个固定集合时直接显示组题。
- 有图时用等宽图比较对象，图下依次是名称、关键属性和评价。名称不压在照片上，只有真实标签可贴图角。缺图时改为分组文字行，不铺空白图库。
- 详情把同一对象放大到通栏，再收进窄版心居中说明。长规则和费用明细回左齐，收藏与打开详情分成独立操作。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。图片不承载正文，标签使用不透明底。 |
| 文字 | 正文 ink，说明 muted。组题 18/24，详情标题 26/30，条目名称 16/24，评价用辅助字。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 12，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 15.91，muted / surface 为 4.90，onAction / action 为 15.91，ink / surface 为 14.85。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 初访先确定范围，已有数据先列条件再给分类预览。回访保留当前范围 | 条件区宽于单张缩略图，无图改文字入口 |
| 列表 | 条件摘要、横排筛选、结果数、左齐图文行。条目进详情，筛选过多收进全部条件 | 等宽比较，避免照片上叠正文 |
| 详情 | 可选大图、居中名称与关键属性、左齐明细与说明、末尾操作。无图直接从名称开始 | 单个对象居中，长说明回左边线 |
| 表单 | 条件摘要在上，字段按选择顺序排列，底部确认。无条件选择时直接展示字段 | 选项可换行，错误与条件相邻 |
| 统计 | 按周期汇总，首行显示范围与总数，分项数值右齐，去掉照片 | 优先可比较的数值 |
| 个人中心 | 收藏与历史按组排列，身份资料仅占一行，设置靠后 | 弱化身份头部 |
| 空状态 | 无结果保留条件并给清除入口，首次无记录给新建，隐藏空图 | 保留修改条件的路径 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 48))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。可比图片在 C≥300 且字号正常时排两列，单图宽 (C−12)/2，高取宽的 0.95 倍。无图或空间不足时转单列。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 272 | 18 / 24 / 0 |
| 375×667 | 327 | 18 / 24 / 0 |
| 390×844 | 342 | 18 / 24 / 0 |
| 400×842 | 352 | 18 / 24 / 0 |
| 430×932 | 382 | 18 / 24 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 搜索条独占一行，高 56，圆角 28，仅此处用下移 6、模糊 20、黑色 10% 的淡影。图组不套外框，缩略图圆角 20，文字落在图下。 |
| 按钮 | 主按钮最小高 48、圆角 8。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 搜索后接筛选，条件入口可换行。收藏热区叠在图角，与打开条目的区域分开。 |
| 列表项 | 行高至少 72，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 12。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 主操作视觉层缩至 0.98，触控外层不缩放。默认反馈 100ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 搜索条高 56，图角 20，详情图可通栏，说明回到版心 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 16/24 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽双图各 165，间隔 12，320 宽退为一列 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://zh.airbnb.com/) · [房源列表](https://zh.airbnb.com/s/Tokyo--Japan/homes) · [详情](https://zh.airbnb.com/rooms/1821444339767378514) · [英文首页](https://www.airbnb.com.sg/)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
