---
name: "IKEA 风格 · 原生微信小程序"
version: "2.1"
reference: "https://www.ikea.cn/cn/zh/"
date: "2026-12-31"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  paper: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#111111"
  muted: "#484848"
  accent: "#FFDB00"
  action: "#111111"
  onAction: "#FFFFFF"
  link: "#0058A3"
  selected: "#E5F0FA"
  edge: "#DFDFDF"
  danger: "#CC0008"
  success: "#0A6E31"
  promo: "#E00751"
  warmBadge: "#CA5008"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 28px, lineHeight: 36px, weight: 700, tracking: 0px}
  compact: {size: 24px, lineHeight: 32px, weight: 700, tracking: 0px}
  title: {size: 22px, lineHeight: 32px, weight: 700, tracking: 0px}
  body: {size: 15px, lineHeight: 23px, weight: 400, tracking: 0px}
  meta: {size: 13px, lineHeight: 19px, weight: 400, tracking: 0px}
  action: {size: 14px, lineHeight: 20px, weight: 700, tracking: 0px}
  amount: {size: 24px, lineHeight: 28px, weight: 700, tracking: 0px}
spacing: {small: 8px, inset: 16px, stack: 12px, section: 28px}
radius: {panel: 6px, button: 64px, field: 64px, badge: 2px, toggle: 4px}
layout: {gutter: 20px, compactBelow: 360px, maxWidth: 480px, columns: 2}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 64px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 0.85}
  selected: {background: selected, text: link}
  disabled: {background: surface, text: muted, border: edge}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 200ms, reduced: 0ms}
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

# IKEA 2.1 · 微信小程序设计规范

本规范独立整理，参考 IKEA 的公开视觉设计，非官方规范。

## A. 视觉特征

适合商品选品、规格目录、门店库存查询与清单采买。去掉品牌标志与黄蓝配色后，重点识别浅灰底上的双列纯白无边商品卡、带右上角标币种与小数的加粗阶梯价签块、64px 全胶囊搜索与筛选条，以及计数行右侧的 4px 方角双态视图切换器。

- 商品目录以浅灰 surface 铺底衬托纯白 paper 6px 微圆角双列商品卡（无投影），卡内严格按“方形主图 → 2px 小直角状态标 → 加粗品名 → 规格副述 → 大号价签 → 下划线款式链接”六段纵向对齐。
- 重点低价或特惠标采用明黄 accent 实底配近黑 ink 大号数字与 2px 鲜红 danger 右下硬边偏移，其余常规价格保持白底近黑加粗；促销硬边仅限特惠价签，绝不泛化到整个卡片。
- 操作按钮与筛选芯片统一用 64px 全胶囊（深黑 action 实底主操作 + 1px 深黑描边白底次操作），而视图切换器与标签标牌则刻意保持 4px/2px 利落直角感，形成零售价签与触控胶囊的秩序反差。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，单位为逻辑 px。字体按系统回退，货号、尺寸（如 50×25×160 cm）与价格数字优先等宽对齐。生成 WXSS 时先展开映射，例如 `--space: 16px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 首页、详情与服务页用纯白 canvas，双列商品目录与输入框浅底用 surface，目录内商品卡与浮层用 paper。edge 用于通栏服务问答行底线与视图切换未选边 |
| 文字 | 商品主名、价格与一级标题用近黑 ink，规格尺寸、品类副述与说明用深灰 muted，可选款式数与详情跳转用宜家蓝 link 并加下划线 |
| 强调 | 主按钮用近黑 action 配白字 onAction（加入采购清单等专项按钮可用 link 底配白字），次按钮用 paper 底配 1px ink 边与 ink 字。明黄 accent 仅作特惠价签底配 ink 字，promo/warmBadge 仅作 2px 小方角商品状态标配白字 |
| 节奏 | 卡片内信息纵距 small 为 8，卡内距与常规边距 inset 为 16，双列网格间隙 stack 为 12，大板块间隔 section 为 28 |

静态对比度按 sRGB 相对亮度计算，ink / canvas 为 18.88，muted / surface 为 8.39，onAction / action 为 18.88，link / selected 为 6.21。明黄价签块使用近黑 ink 字确保高对比，禁止在明黄底上放置白字。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少对应能力时省略占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 顶部全宽 64px 胶囊搜索栏 → 精选专题或常购清单入口 → 22px 加粗左齐栏目标题与横向/双列好物卡 | 初访突出搜索与品类直达，高频回访优先呈现最近浏览与采购清单摘要 |
| 列表 | 顶部双标签切换（含 2px 黑底线）→ 横向 64px 胶囊筛选条 → 左总数右 4px 双态视图切换 → surface 浅灰底上的双列纯白商品卡 | 双列卡统一信息顺序与价签对齐，窄屏或系统大字退为单列横排 |
| 详情 | 大幅实景/规格主图 → 加粗品名与型号规格 → 大号阶梯价签与库存绿点状态 → 款式/尺寸胶囊选择 → 底部全宽胶囊主操作 | 规格、尺寸与门店库存放在折叠或分段规格区内，不遮挡价格与主按钮 |
| 表单 | 左齐加粗页题 → 单列清晰标签与 64px/8px 边框输入（配送地址、数量、预约信息）→ 全宽黑底胶囊提交键 | 配送与核对字段留足间距，校验错误贴近字段且不清空已选规格 |
| 统计 | 采购清单汇总金额（大号 amount）→ 按品类或房间分组的件数与小计明细行 | 数量与小计右齐等宽，无对比历史时不强造趋势图 |
| 个人中心 | 账号与常去门店摘要 → 全宽 1px 通栏分隔的服务与订单入口行（行高 ≥64） | 订单、发票、预约与帮助直接平铺成高清晰单列行，省去多层嵌套卡 |
| 空状态 | 保留顶部胶囊搜索栏与筛选条 → 简洁原因说明 → 清除筛选或浏览热卖的胶囊按钮 | 保持零售骨架与清晰搜索入口，缺货时直接提示相近款式或到货说明 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，外层版心 C = min(480, max(0, W − 40))，左右留白各 (W − C) / 2。双列商品目录在 C ≥ 320 且默认字号时排两列，列距 12，单列卡片宽 (C − 12) / 2（390 宽下为 169），卡内距 12 时内宽 (C − 12) / 2 − 24；当 C < 320 或系统大字时自动退为单列（宽 C）避免价签与规格挤压。W < 360 使用 compact，其余用 display。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 280 | 24 / 32 / 0 |
| 375×667 | 335 | 28 / 36 / 0 |
| 390×844 | 350 | 28 / 36 / 0 |
| 400×842 | 360 | 28 / 36 / 0 |
| 430×932 | 390 | 28 / 36 / 0 |

- **短屏**　可用高度不足 600 时将主图高度压缩至视口 32% 以内，确保品名、大号价签与主操作首屏可见，保持 44 热区并允许整页滚动。
- **长内容**　品名超宽自然换行撑高，列表双列最多两行省略且详情页保留全称。货号与尺寸规格按组换行。大号阶梯金额在窄屏优先整体独占行，不截断币种、正负号、整数与小数位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，收货表单末字段与底部提交胶囊均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 商品卡用 paper 纯白底、圆角 6、无描边无投影，落在 surface 浅灰目录底上；卡内特惠价签用明黄 accent 底配 ink 粗体与右下 2px danger 硬边。服务提示块用 surface 底配 16 内距与 0–6 微圆角 |
| 按钮 | 全胶囊圆角 64，最小高 44。主按钮 action 近黑底配 onAction 白字，次按钮 paper 底配 1px ink 边框与 ink 字；加入清单类确认操作可用 link 蓝底配白字。图标 20，交互热区 ≥44×44，纯图标配可读名称，核对原生按钮默认样式 |
| 次入口 | 目录顶配 64px 横向筛选胶囊（高 ≥44，选中加深 1px ink 边或 selected 底）与 4px 方角双态视图切换器；卡底配下划线 link 蓝字款式入口 |
| 列表项 | 服务与问答行最小高 64（桌面/宽松帮助行可达 88），全宽 1px edge 底边分隔，左侧清晰标题、右侧展开箭头或状态点，大字自动增高。仅可进详情的副描述允许两行省略 |
| 输入 | 搜索栏用 surface 浅灰底 64px 全胶囊（高 ≥48，含搜索图标与清空热区）；普通表单字段标签常显、paper 底配 6px 微圆角与 --field-border 描边，空白失焦轮廓清晰。bindfocus / bindblur 切换 2px ink 焦点边不抖动。允许键盘提交时 bindconfirm 复用按钮校验与提交逻辑 |
| 弹窗 | 简短确认优先用系统弹窗。规格选择与自定义浮层用底部抽屉或居中白卡，paper 底配 ink 标题、muted 规格正文，确认键用 64px action 胶囊。宽度不超过 C，圆角 12，正文独立滚动并锁背景，取消不写入 |
| 页内标签 | 顶部居中双标签或三标签（高 ≥48），当前项 ink 加粗配 2px ink 底部短横线，未选项 muted。系统 TabBar 沿用项目路由 |
| 导航栏 | 纯白顶栏避让返回区与胶囊，首页与目录页紧接全宽胶囊搜索栏，长标题可省略，详情正文保留全称 |

- 按下透明度 0.85，默认反馈 200ms。项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持 64px 胶囊形状与 44 以上高度并阻止触发。处于 surface 浅灰底上时加深描边，确保轮廓可辨。
- 加载时显示进度并锁定重复提交；失败用 danger 配就地原因说明并保留已填信息；成功与有货状态用 success 绿点配清晰文字原位更新。

## F. 风格验收

按页面实际出现的组件检查。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸容差为 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C（20px 页边），左右留白均等且无非预期横滚 |
| VIS-002 | 独占版心的五个汉字短标题在默认字号下一行，字号与行高符合 D 表，大字换行不截断 |
| VIS-003 | 商品目录采用 surface 底衬 paper 6±1 微圆角无影双列卡，特惠价签为明黄底配 2px 红边，主操作为 64 胶囊 |
| VIS-004 | 可点击控件热区 ≥44×44，视图切换器、筛选胶囊与商品卡款式链接边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，明黄价签仅配深黑字，库存与状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 详情页 50 个汉字说明正文按 15/23 排版，系统大字时行高随字号增大，内容无遮挡 |
| VIS-007 | 用 80 个连续 X、¥99,999,999.99、负值与 0 检查品名、尺寸串与价格，字符完整不撑宽页面 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨；连点不重复加购或提交，失败保留表单与规格选择 |
| VIS-009 | 390 宽下双列商品卡单列 169、列距 12，320 宽自动退为单列；大板块间距 28，误差 ≤1 |
| VIS-010 | 搜索与单行输入高 ≥48，多行 ≥96；检查空白失焦边界，空态及末字段键盘开关前后主操作均可达 |

参考 [中国区首页](https://www.ikea.cn/cn/zh/) · [沙发品类目录](https://www.ikea.cn/cn/zh/cat/sha-fa-fu003/) · [商品搜索](https://www.ikea.cn/cn/zh/search/products/?q=%E4%B9%A6%E6%9E%B6) · [客户服务](https://www.ikea.cn/cn/zh/customer-service/)。以上为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
