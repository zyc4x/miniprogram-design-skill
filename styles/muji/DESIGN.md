---
name: "MUJI"
description: "生活服务、日常清单和内容专栏"
version: "1.0"
reference: "https://www.muji.com.cn/"
date: "2026-12-20"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F2F2F2", ink: "#333333", muted: "#666666", action: "#7F0019", onAction: "#FFFFFF", line: "#EBEBEB", link: "#555555", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 18px, lineHeight: 26px, weight: 700}
  body: {size: 16px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 20px, gap: 16px, inset: 12px}
radius: {card: 0px, button: 2px, field: 2px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 44px, rowMinHeight: 60px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 120ms}
---

# MUJI · 原生微信小程序设计草案

## A. 变量与使用方式

【适配】文件头为浅色目标值，尺寸为逻辑 px。颜色用同名 WXSS 变量，gutter → --gutter，gap → --gap，buttonHeight → --key，hit → --hit。其余在 E 节按字面展开。MUST 必须满足，SHOULD 默认采用，偏离说明理由，MAY 可选。C 节编号同时约束 D 至 F 的对应实现。

## B. 风格识别与使用边界

【推导】适合生活服务、日常清单和内容专栏。去掉品牌标志后，重点看栏目两端对齐，日期先于名称，正文无卡片。

1. SHOULD 品牌首页用连续摄影建立节奏，转入目录后统一缩进。工具没有可靠照片就直接从栏目开始，禁止占位横幅。
2. SHOULD 栏目名和更多共享基线，列表以日期在上、标题在下建立次序。相邻项目靠留白分组，不做悬浮卡。
3. SHOULD 正文保留自然灰阶与方角。酒红只用于少数确认操作，浏览页即使完全没有品牌色也应成立。

## C. 实测与转换

2026-12-20，macOS Chrome 159，浅色，390×844 CSS px。H [首页](https://www.muji.com.cn/)、S [第二样本](https://www.muji.com.cn/cn/store/)、P [补充样本](https://www.muji.us/)。覆盖中文品牌首页与商城，英文美国站作区域对照。依据计算样式和边界框核对，首页或代表页辅以截图，坐标四舍五入。字号/行高单位 px。实际字体仅指抽样节点的 Chrome 平台字体，其余均为声明。来源与约束分列，右侧均为小程序决策。

|编号|元素|页面与视口|官网值|来源|适配依据|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|字级|H 390×844|H 栏目 Helvetica 18/18、700，更多14/21，日期13/19.5，链接16/24，中文图注实际 PingFang SC|【实测】|【适配】保留字号差，给栏目增行高，日期升14/20|18/26、700，正文16/24|SHOULD|
|VIS-002|色彩|H/S/P 390×844|H 栏目 #333、链接 #666、日期 #999、底栏 #EBEBEB。S 公告 #F2F2F2。P 美国站奖励条 #7F0019|【实测】|【适配】日期加深，酒红借自美国站，仅用于实心确认|#333333 字，#7F0019 主色|MUST|
|VIS-003|空间|H 390×844|H 顶部66，首图390×244，下一图 y317，上图底314。栏目 x20 宽351|【实测】|【适配】内容边距取20，照片可铺满窗口约8:5，图缝3，正文回版心|边距20，组距16|SHOULD|
|VIS-004|形状与控件|H/S 390×844|H 图注白字16/24、左距10，更多文字框28×16。S 地区选择64×30、圆角4、1px #E5E5E5|【实测】|【适配】常规面板方角，操作微圆角，更多扩大热区。图注移到白底防白字丢失|键高≥44、角2，面板角0|MUST|
|VIS-005|状态|H/S 390×844|H 图文链接悬停及按下未见外框变化。S 地区链接强制聚焦有1px系统轮廓|【实测】|【适配】文字入口常显，按下加深，保留键盘焦点|120ms，禁用透明度0.55|MUST|

- VIS-001 SHOULD【适配】中英文用文件头系统栈，缺字走系统回退，字距 normal。数字、金额沿用正文，统计读数用标题级，优先等宽数字，右齐保留币种、符号、小数。长串可断行复制，金额先移到独占行再按分组换行。
- VIS-002 MUST【推导】按 sRGB 线性亮度 (L亮+0.05)/(L暗+0.05) 计算，正文/画布 12.63、辅助/画布 5.74、键字/键底 10.96，单位均为比值。正文不叠透明图层，不用渐变承担语义。错误 #B42318 配原因，成功用勾与文字，警告用文字说明后果。透明禁用只用于不可用项，原因另以正常对比度显示。
- VIS-004 SHOULD【适配】普通层无阴影，浮层用系统遮罩。图标默认20方、2px线，紧邻动词，装饰不单独响应。图片加载失败保留标题与入口。无匹配素材时去图，不仿制品牌资产。
- VIS-005 MUST【适配】悬停动作常显。加载锁同一写操作，禁用同时拦截事件，失败保留输入并允许重试。选中加文字或勾，减少动态效果时立即切换。网站禁用、业务报错和提交后状态【未验证】。

## D. 响应式与微信适配

VIS-003 SHOULD【适配】可用宽 W 已排除左右遮挡。单栏及全宽面板 C=min(480,W−40)，左右实际留白 (W−C)/2。例 390−2×20=350。固定样本“今日任务”“新建任务”“整理本周记录”。下表均为默认字号预算，入口按“更多同行，新建独行”排，标题长则增行，全页纵滚。官网只采一个窗口，其他宽度无断点结论。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/预计行|保存键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|20|280|280|18 / 1|44|更多同行，新建独行|
|375×667|未测|20|335|335|18 / 1|44|更多同行，新建独行|
|390×844|H 栏目351|20|350|350|18 / 1|44|更多同行，新建独行|
|400×842|未测|20|360|360|18 / 1|44|更多同行，新建独行|
|430×932|未测|20|390|390|18 / 1|44|更多同行，新建独行|

MUST【适配】所有交互热区至少44×44。短屏先缩装饰与组外空白，再把次操作移到正文后，保持主键可滚达。大字先让操作独占行，再将多列折为一列。标题、错误和金额不得截尾。原生导航按实际窗口排版，自定义导航实测胶囊和安全区并预留返回热区。TabBar、安全区及键盘仅扣实际重叠一次，输入聚焦滚到字段与错误同时可见。

## E. 页面与组件

【推导】以下按现有业务能力选用，首页优先当前任务，次要内容后置。未注明时纵排左齐，操作随内容滚动。

|页面与条件|阅读顺序、重心与操作|
|---|---|
|首页 · 进入|首次左齐简短说明和新建，有数据先显示今日栏和日期清单，回访直接定位最近记录，去掉封面|
|列表 · 查找|栏目左、更多右，日期在标题上方，点标题进详情，连续同日可共用日期|
|详情 · 核对|有照片先图后注，无图从日期和标题开始。正文自然流，末尾编辑|
|表单 · 写入|字段纵排，标题后放备注，保存为唯一酒红实心键，取消用文字|
|统计 · 汇总|周期与总数左齐，分类金额右齐，去掉照片和装饰图|
|个人 · 配置|身份下按服务栏目列设置，行尾文字指明去向，无营销头图|
|空态 · 无数据|左齐一句原因与新建链接，无结果保留筛选，省略插图|

**迁移示例**　“补充洗衣液”出现在今日栏，点更多看按日排列的清单，点名称进详情，编辑数量备注后保存。回到原日期组，新建在栏目下方直接可达。 统计和个人中心沿用原路由。保留接口、权限、校验与数据语义，只复用交互匹配的组件。

### 组合与状态【适配，VIS-003 至 VIS-005】

- 主键使用 action 与 onAction，最小高 44，次键用 link 与浅底，至少44。动词居中，长文增高。每组仅一个首要提交，缺权限说明原因。完成成功后更新原行，支持恢复时提供撤销，失败回滚。
- 面板按 C 排一项主题，标题、值、操作分槽。列表最小高60，正文弹性，缺值写“未填写”，无 ID 禁止跳转。只读行去掉点击态。完成与详情若共存，用两个平级热区。摘要可截两行并提供全文入口。
- 输入标签常显，单行≥48，多行≥96，内边12，聚焦2px，出错在字段下说明，提交时防重。删除用系统确认框，列对象名与后果，取消返回原处，缺对象不打开。超长对象先在详情完整核对。
- 页内标签用正文级、选中加2px下线和字重，宽不足改纵向选择。无可切换项则省略。不替换微信系统 TabBar。导航只留返回、短题和一个可选操作，长题回正文，无返回栈时走既有首页入口。

### 原生片段

将三个片段分别置于首页、列表和编辑页的 .sheet 内，使用原生组件。数据 items 每项含 id、title，list 打开全部日期，dateLabel 为本地日期或“日期待定”，首页用相同条目结构显示最近记录。create 打开表单，openItem 按 currentTarget.dataset.id 跳转。draft 含 title 与 note，change 按 data-key 写入 detail.value。focusField 记录 active 字段，blurField 失焦清空。save 先校验，再置 busy 并单次提交，失败填 error，结束释放 busy。事件由宿主页实现。

```xml
<view class="hero">
  <view class="title grow">
    今日任务
  </view>
  <button class="alt" bindtap="list">
    更多
  </button>
</view>
<button class="alt add" hover-class="touch" bindtap="create">
  新建任务
</button>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" disabled="{{!item.id}}" hover-class="touch" bindtap="openItem">
  <view class="meta">
    {{item.dateLabel}}
  </view>
  <view>
    {{item.title}}
  </view>
</button>

<form bindsubmit="save">
  <label for="subject">
    任务标题
  </label>
  <input id="subject" class="field {{active==='title'?'focus':''}}" data-key="title" value="{{draft.title}}" bindfocus="focusField" bindblur="blurField" bindinput="change"/>
  <label for="note">
    备注
  </label>
  <textarea id="note" class="field note {{active==='note'?'focus':''}}" data-key="note" value="{{draft.note}}" bindfocus="focusField" bindblur="blurField" bindinput="change" auto-height/>
  <view class="error" wx:if="{{error}}">
    {{error}}
  </view>
  <button class="key" disabled="{{busy}}" loading="{{busy}}" hover-class="down" form-type="submit">
    保存
  </button>
</form>
```

```css
.sheet{--canvas:#FFFFFF;--surface:#F2F2F2;--ink:#333333;--muted:#666666;--action:#7F0019;--onAction:#FFFFFF;--line:#EBEBEB;--link:#555555;--danger:#B42318;--gutter:20px;--gap:16px;--key:44px;--hit:44px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;background:var(--canvas);color:var(--ink);
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;font-size:16px;line-height:24px;word-break:break-all}
.title{font-size:18px;line-height:26px;font-weight:700}
.meta{font-size:14px;line-height:20px;color:var(--muted)}
.grow{flex:1;min-width:0}
.key,.alt,.row,.field{box-sizing:border-box;margin:0;padding:8px 12px;min-width:var(--hit);min-height:var(--hit);border:0;border-radius:2px;font-family:inherit;font-weight:400;font-size:16px;line-height:24px;white-space:normal}
.key::after,.alt::after,.row::after{border:0}
.key{width:100%;min-height:var(--key);display:flex;align-items:center;justify-content:center;background:var(--action);color:var(--onAction);transition:all 120ms}
.alt{background:var(--surface);color:var(--link);width:auto}
.row{display:flex;align-items:center;width:100%;min-height:60px;text-align:left;background:var(--canvas);color:var(--ink);border-radius:0}
.field{display:block;width:100%;min-height:48px;border:1px solid var(--muted);border-radius:2px;background:white;padding:0 12px;margin:8px 0 var(--gap)}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .touch{background:#eeeeee}
.key[disabled],.row[disabled]{opacity:.55}
.hero{display:flex;align-items:center}
.hero .alt,.add{background:white;font-size:14px;padding:0;text-align:right}
.add{text-align:left;color:var(--action);width:100%}
.row{display:block;padding:8px 0;color:var(--muted)}
.row .meta{margin-bottom:4px}
.down{background:#570011}
```

MAY 将变量静态展开，无法使用变换时以明暗切换代替，保留热区与文字。组件隔离时在组件根重新声明变量。片段未绑定业务逻辑，未在微信运行。

### 取舍与复验【适配】

- VIS-002 白色图注遇到浅色照片会消失。将说明移至图下白底，用最亮样本复核。
- VIS-004 更多的文字框仅28×16。扩为44方热区，长栏目换行时复查与相邻入口无重叠。

## F. 风格验收与 AI 使用说明

默认只做一个代表页、一个当前窗口、一组相同数据的新旧对照。去色后说明构图、组件关系、首屏优先级、操作路径如何帮助主任务。人工复核“栏目两端对齐，日期先于名称，正文无卡片”。仅换色、字体、圆角或间距不通过。展示后等待方向确认，再展开相关页面，检查核心操作及跨页一致性，其他页面标待确认。

|规则|适用页面与证据|通过条件|
|---|---|---|
|VIS-001|首页题、列表正文，节点样式与截图|18/26、16/24，正常字号短题一行|
|VIS-002|首页和表单，取样不透明色块与样式|画布 #FFFFFF，主键 #7F0019 配 #FFFFFF，普通文字比值≥4.5|
|VIS-003|首页、列表，边界矩形|按 D 计算 C 与边距，组距 16，无横向溢出|
|VIS-004|列表、编辑，节点矩形与点击记录|行≥60，主键≥44、角2，输入≥48/96，热区双轴≥44|
|VIS-005|编辑、详情，录屏与调用计数|主键过渡 120ms 或减动即时，重复点击只写一次，失败后可改可重试|

采用 D 的固定输入和窗口，几何误差±1px，最小值不得下穿，色值逐项匹配，动画允许一帧差。完整验收仅在明确要求时按公共流程展开五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、失败、字号放大及键盘展开。允许省装饰与重复摘要，必须读全标题、金额和错误并可保存。官网与业务不同，整页回归用同环境批准的小程序基线，无基线仅留候选图。失败按编号局部修复并定向复验一次，仍失败或环境不可用就记录停止。

**可复制指令**

> 依照这份 MUJI 规范改造当前小程序的一个代表页。先核对现有路由、权限和数据，再按 E 节重排首屏，让栏目两端对齐，日期先于名称，正文无卡片。保持同一窗口和数据，展示去色前后新旧对照，说明主任务的操作变化。列出偏离项和验证证据，等我确认方向再扩展。

来源见 C 节官网链接。【未验证】其余官网宽度、登录后流程、未抽样字体、微信编译及真机渲染。设计冲突按业务与数据、平台兼容、可访问性与可用性、布局稳定、风格、装饰依次处理。记录规则、原因、替代和复验结果。
