---
name: "Spotify 风格 · 原生微信小程序"
version: "2.1"
reference: "https://open.spotify.com/"
date: "2026-12-21"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: dark
colors:
  canvas: "#121212"
  surface: "#242424"
  ink: "#FFFFFF"
  muted: "#B3B3B3"
  action: "#1ED760"
  onAction: "#000000"
  link: "#FFFFFF"
  danger: "#FF9999"
  edge: "#404040"
  paper: "#242424"
  selected: "#242424"
  success: "#1ED760"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 24px, lineHeight: 30px, weight: 700, tracking: 0px}
  body: {size: 16px, lineHeight: 22px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 20px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 24px, lineHeight: 30px, weight: 700, tracking: 0px}
  section: {size: 20px, lineHeight: 26px, weight: 700, tracking: 0px}
spacing: {inset: 12px, stack: 16px, section: 24px}
radius: {panel: 4px, button: 999px, field: 4px}
layout: {gutter: 16px, maxWidth: 480px, columns: 1}
components:
  panel: {border: 0px, shadow: "none"}
  button: {minHeight: 48px, border: 1px}
  icon: {size: 20px, hit: 44px}
  row: {minHeight: 64px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 1, scale: 0.97}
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
  "--pressed-scale": states.pressed.scale
---

# Spotify 2.1 · 微信小程序设计规范

本规范独立整理，参考 Spotify 的公开视觉设计，非官方规范。

## A. 视觉特征

适合音频、课程与需要反复返回的有序队列。移除品牌资产后，检查集合摘要与执行键成组，下面的方图或编号队列连续可扫读。

- 发现页先给一行封面再给下一组。集合页把同一个封面放大，标题下只保留作者、数量和一个主动作。无封面时由标题接管首屏。
- 队列用小方图、两行文字和行尾操作串起连续内容。当前项带文字标记，回访滚到该项。只有可恢复的业务才出现继续入口。
- 黑灰画布上，绿色只强调当前执行动作。背景色只在集合顶部过渡，正文落在稳定深底上。避免把每一行变成发光的绿色按钮。

规则冲突时，依次保障业务正确性与数据完整性、微信平台兼容性、可访问性与交互可用性、布局稳定性、视觉风格一致性、装饰与动效。

## B. 变量用法

文件头为小程序采用值，尺寸用逻辑 px。字体按 family 回退，数字优先等宽显示。生成 WXSS 时先展开映射，例如 `--space: 12px;`，不可直接写入 `spacing.inset`。

| 场景 | 用法 |
|---|---|
| 背景 | 用 canvas 承载页面，surface 区分局部内容，edge 负责边界。封面色过渡只限顶部，文字在深底上。 |
| 文字 | 正文 ink，说明 muted。组题 20/26，集合题 24/30，主行 16/22、次行 14/20。亮绿配黑字。 |
| 操作 | 主按钮用 action 底配 onAction 字。链接用 link 和下划线，选中用 selected 底配 ink 字和标记。 |
| 节奏 | 常规内距 inset 为 12，同组 stack 为 16，跨区 section 为 24。特殊组合按 D、E 节。行内金额随正文，突出汇总值时用 amount。 |

静态 sRGB 对比度按相对亮度计算，ink / canvas 为 18.73，muted / surface 为 7.40，onAction / action 为 10.94，ink / surface 为 15.52。渐变、照片和透明层检查合成后最弱位置，必要时改实底。

## C. 按页面目的选择构图

仅组织已有功能。页面、字段、权限、默认值和提交行为由项目定义。按当前主目的选择下列结构，缺少相应能力时省略入口及占位。

| 场景 | 首屏顺序与视觉重心 | 布局取舍 |
|---|---|---|
| 首页 | 首次先给浏览或新建，已有数据突出当前集合，回访从上次条目继续。无历史隐藏继续 | 有真实历史才突出继续 |
| 列表 | 组题、筛选、封面队列，点标题打开，行尾只放已有操作。无图且有序时序号占图位 | 保持队列连续，避免每行分卡 |
| 详情 | 封面居中、标题左齐、集合信息、主操作靠右，再给条目和说明。单项省略重复封面 | 封面与正文分区 |
| 表单 | 标题后编辑描述，保存置底。涉及封面时另给预览，输入时收起常驻控制区 | 复杂内容改为纵排 |
| 统计 | 范围后突出总量，排行沿用队列，右齐数值，缺失时不猜播放时长 | 数字不压在封面上 |
| 个人中心 | 收藏集合优先，账户设置在下，头像与名称共行，点击各自入口 | 集合和设置分区 |
| 空状态 | 空集合保留标题和新增，空搜索保留搜索词，无可继续项时去掉执行键 | 避免无效播放入口 |

## D. 响应式与窗口

W 为扣除左右安全占用后的可用宽度，版心 C = min(480, max(0, W − 32))，单侧留白 (W − C) / 2。常规容器按 border-box 排版，内宽为容器宽减两侧内距和边框。主封面宽 min(156,0.4W)。队列方图 48，间隔 12，文字宽 C−60，另有行尾按钮时再减 44，低于 140 时按钮下移。

| 窗口 | 版心宽 | 短标题字号 / 行高 / 字距 |
|---|---|---|
| 320×568 | 288 | 24 / 30 / 0 |
| 375×667 | 343 | 24 / 30 / 0 |
| 390×844 | 358 | 24 / 30 / 0 |
| 400×842 | 368 | 24 / 30 / 0 |
| 430×932 | 398 | 24 / 30 / 0 |

- **短屏**　可用高度不足 600 时先收装饰与留白，再把次操作移至下一行，保留热区和整页滚动。
- **长内容**　大字时先让操作换行，再把多列改为单列并增高。英文按词换行，连续标识局部断行。金额右齐，空间不足先整体另起一行，再按组折行，保留货币、正负号、小数和单位。
- **导航**　默认原生导航，使用 windowHeight。自定义导航用 wx.getWindowInfo 和 wx.getMenuButtonBoundingClientRect 统一窗口坐标，避开右上胶囊并保留返回热区。窗口变化后重测，数据不可靠时回退原生方案。
- **键盘**　默认使用系统上推。导航、底栏、TabBar、安全区和键盘按实际遮挡范围去重，末字段和提交按钮均须滚动可达。

## E. 组件与状态

| 组件 | 外观与交互 |
|---|---|
| 面板 | 发现页封面成组，集合页只放大当前封面。深底队列直接平铺，顶部渐变结束后再排正文。 |
| 按钮 | 主按钮最小高 48、圆角 999。次按钮用 link 文字和 canvas 底，最小高 44。长文增高，核对原生默认边框与宽度。图标 20，交互外层宽高均至少 44，纯图标提供可读名称 |
| 次入口 | 单图标主动作直径 56，次操作 48。带中文的动作使用胶囊，绿色集中于执行入口。 |
| 列表项 | 行高至少 64，主内容弹性换行，尾部操作固定，大字改上下排。仅可查看全文的次要说明允许省略，图片缺失时保留名称 |
| 输入 | 标签常显，普通字段圆角 4。paper 底配 ink 字，默认用 --field-border 描边。仅单字段经真机强光检查，空白失焦仍可辨时可省内框。bindfocus / bindblur 切换 2px link 焦点环，不挤动布局。允许键盘提交时 bindconfirm 复用按钮校验与提交 |
| 弹窗 | 短确认优先用系统弹窗。自定义弹窗和浮层用 paper 底配 ink 标题、muted 正文，确认键用 action 底配 onAction 字。宽度不超过 C，长正文单独滚动，锁背景，取消不写入 |
| 页内标签 | 选中加文字、勾或下划线，长标签换行。系统 TabBar 沿用项目路由 |
| 导航栏 | 自定义标题避让返回热区和胶囊，长标题可省略，正文保留全称 |

- 按下视觉层缩至 0.97，外层热区不动。默认反馈 150ms，项目开启减少动效或可靠检测到该偏好时，非必要动效设为 0ms，保留即时状态变化。
- 禁用按钮用 surface 底、muted 字和 1px edge 描边，保持外形与尺寸并阻止触发。同色面板上轮廓仍须可辨，必要时加深边线。
- 加载锁定相关提交，失败用 danger 配文字说明并保留草稿，成功原位更新，用 success 配文字或标记。

## F. 风格验收

只核对实际出现的组件。五档窗口见 D 节，默认字号和系统大字分别判断。尺寸允许误差 ±1 逻辑 px，最小值不得下浮。

| 编号 | 检查条件与判据 |
|---|---|
| VIS-001 | 五档版心宽符合 C，左右等距，无非预期横滚 |
| VIS-002 | 独占版心的四字短标题在默认字号下一行，字号与行高符合 D 表，大字可换行，不截断 |
| VIS-003 | 390 宽集合封面 156 方，队列图 48 方、圆角 4，行高 ≥64 |
| VIS-004 | 可点击热区 ≥44×44，相邻操作边缘点击不误触 |
| VIS-005 | 小字与实际底色对比度 ≥4.5:1，状态不只靠颜色表达。系统浅色、深色下分别检查浮层正文与按钮 |
| VIS-006 | 50 个汉字的正文按 16/22 排版，行高可随系统字号增大，内容无遮挡 |
| VIS-007 | 80 个连续 X、¥99,999,999.99、负值与 0 的关键字符完整，无横向溢出 |
| VIS-008 | 按下、选中、禁用、加载与失败可辨。连点不重复写入，失败不丢草稿 |
| VIS-009 | 图文间 12，390 宽有尾操作时文字宽 254，无图无序号时释放图位 |
| VIS-010 | 单行输入高 ≥48，多行 ≥96。检查空白失焦边界，空态与末字段键盘开关前后，主操作均可达 |

参考 [首页](https://open.spotify.com/) · [搜索](https://open.spotify.com/search) · [歌单](https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M) · [套餐](https://www.spotify.com/us/premium/)。官网采样日期见文件头。未覆盖的页面、状态和各档尺寸为小程序适配目标。设备字体、微信导航、键盘、触控与截图回归尚未实测。
