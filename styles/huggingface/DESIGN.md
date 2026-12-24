---
name: "Hugging Face 风格 · 原生微信小程序"
version: "2.1"
reference: "https://huggingface.co/models"
date: "2026-12-20"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#FFFFFF"
  surface: "#F9FAFB"
  ink: "#111827"
  muted: "#596373"
  action: "#1F2937"
  onAction: "#FFFFFF"
  link: "#1D4ED8"
  danger: "#B42318"
  edge: "#E5E7EB"
  paper: "#FFFFFF"
  selected: "#F9FAFB"
  success: "#04764F"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 18px, lineHeight: 28px, weight: 400, tracking: 0px}
  body: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  item: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 18px, lineHeight: 28px, weight: 400, tracking: 0px}
  detail: {size: 18px, lineHeight: 24px, weight: 600, tracking: 0px}
spacing: {inset: 8px, stack: 20px, section: 24px}
radius: {panel: 8px, button: 999px, field: 8px, pill: 999px}
layout: {gutter: 16px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 1px, shadow: "0px 1px 2px rgba(0,0,0,0.05)"}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 14px, hit: 44px}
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

# Hugging Face 2.1 · 微信小程序设计规范

本规范独立整理，参考 Hugging Face 的公开视觉设计，非官方规范。

## A. 视觉特征

- 首屏先给用户缩小范围的工具。资源名与总数相邻，搜索占一行，筛选和排序在下一行。少量数据可省筛选，保留名称和来源。
- 每条资源用一张浅描边小卡，第一行是归属与名称，第二行是可对比的属性。跨卡属性顺序一致，避免大封面打断比较。
- 详情先解释归属，再列可换行的标签和操作。等宽字只给技术标识。去掉标志后，搜索、紧密标签与两行资源卡仍构成目录。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 8px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。渐变仅限条目，筛选区保持平面。 |
| 文字 | 正文 ink，说明 muted。目录标题 18/28，详情 18/24 加粗，名称 16/24，标识才用等宽字。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 8，同组 stack 为 20，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 17.74，muted / surface 为 5.81，onAction / action 为 14.68，ink / surface 为 16.98。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 左齐名称与总数 → 搜索 → 常用分类 → 最近卡片。首次无数据给创建入口，回访恢复查询，省略宣传区 | 工具区先于条目 |
| 列表 | 搜索 → 筛选与排序 → 匹配数 → 单列卡。紧凑两行，点整卡进入详情，长名称增高 | 统一卡片的字段顺序 |
| 详情 | 归属与全名 → 标签 → 编辑等操作 → 说明。左齐展开，窄屏操作纵排，无标签移除整组 | 长标识单独换行 |
| 表单 | 名称、归属、分类、说明顺排，已选分类可移除，末尾保存。无分类能力去掉标签行 | 表单不套目录卡 |
| 统计 | 沿用范围筛选 → 样本总数 → 同口径分类行。数值右齐，点分类回列表，缺分母不显示百分比 | 相同口径纵向比较 |
| 个人中心 | 身份与数量 → 已有资源分组 → 设置。中密度左齐，空分组隐藏，退出独立 | 次级入口移到分组末尾 |
| 空状态 | 保留搜索词和筛选，结果区左齐说明并给清除条件。库为空时改为新建 | 保留查询上下文 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 32))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。卡内宽 C−18，标签可换行。筛选与排序放不下时上下排列，保持跨条目的属性顺序。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 18 / 28 / 0 |
| 375×667 | 343 | 18 / 28 / 0 |
| 390×844 | 358 | 18 / 28 / 0 |
| 400×842 | 368 | 18 / 28 / 0 |
| 430×932 | 398 | 18 / 28 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 条目用 surface 到 canvas 的横向浅渐变、圆角 8、1px 边和淡影。内距 8，首行归属与名称，次行属性。 |
| 按钮 | 主按钮最小高 44、圆角 999。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 14，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 搜索用胶囊，筛选与排序采用浅底小圆角。只读标签高 28，可操作标签另扩热区。 |
| 列表项 | 行高至少 64，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 8。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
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
| VIS-003 | 资源卡高 ≥64、圆角 8、边 1、内距 8。名称与属性分行 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 14/20 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 390 宽卡内宽 340，卡间 20。搜索独占一行，长筛选不横溢 |
| VIS-010 | 单行输入高 ≥44，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://huggingface.co/) · [模型列表](https://huggingface.co/models) · [模型详情](https://huggingface.co/google-bert/bert-base-uncased)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
