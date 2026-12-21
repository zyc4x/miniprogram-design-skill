---
name: "Teenage Engineering"
description: "设备控制、计数、库存和参数密集型工具"
version: "1.0"
reference: "https://teenage.engineering/"
date: "2026-12-20"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F5F5F5", ink: "#0F0E12", muted: "#535358", action: "#0F0E12", onAction: "#FFFFFF", line: "#D3D4D7", link: "#0F0E12", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 28px, lineHeight: 36px, weight: 400}
  body: {size: 16px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 18px, gap: 8px, inset: 12px}
radius: {card: 10px, button: 10px, field: 10px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 48px, rowMinHeight: 60px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 80ms}
---

# Teenage Engineering · 原生微信小程序设计草案

## A. 变量与使用方式

【适配】文件头为浅色目标值，尺寸为逻辑 px。颜色用同名 WXSS 变量，gutter → --gutter，gap → --gap，buttonHeight → --key，hit → --hit。其余在 E 节按字面展开。MUST 必须满足，SHOULD 默认采用，偏离说明理由，MAY 可选。C 节编号同时约束 D 至 F 的对应实现。

## B. 风格识别与使用边界

【推导】适合设备控制、计数、库存和参数密集型工具。去掉品牌标志后，重点看主读数、等距按键和编号列共用基准线。

1. SHOULD 商店把一个对象放在大方形展示区，名称与状态紧贴下缘。工具改为大读数和两行小字，不能让空白展示区挤出操作。
2. SHOULD 同级模块共享一条网格线，靠间距和表面灰度分区。双列只用于等权对象，长参数回单列。
3. SHOULD 序号、读数、单位分开对齐，功能键靠近读数。没有真实设备状态就不画指示灯和旋钮。

## C. 实测与转换

2026-12-20，macOS Chrome 159，浅色，390×844 CSS px。H [首页](https://teenage.engineering/)、S [第二样本](https://teenage.engineering/store)、P [补充样本](https://teenage.engineering/products/op-1)。覆盖英文活动首页、商店与 OP-1 产品页。依据计算样式和边界框核对，首页或代表页辅以截图，坐标四舍五入。字号/行高单位 px。实际字体仅指抽样节点的 Chrome 平台字体，其余均为声明。来源与约束分列，右侧均为小程序决策。

|编号|元素|页面与视口|官网值|来源|适配依据|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|字级|S/P 390×844|S 名称与价格 te-20 14.33/15.92、300，名称链接实际 Univers TE20 Light。P 居中标题区 te-40 28.65/31.84|【实测】|【适配】保留约2倍层级，中文说明14/20，避免极细字|28/36、400，正文16/24|SHOULD|
|VIS-002|色彩|H/S/P 390×844|H 日历键 #D3D4D7。S 商品面 #F5F5F5、提示条 #0F0E12 白字。P 首屏底 #D0D1D2|【实测】|【适配】中灰用于分隔，浅灰为展示面，近黑做执行键|#0F0E12 字，#0F0E12 主色|MUST|
|VIS-003|空间|S/H 390×844|S 左距18，主图354方，配件两列各173，gap 7.8。H 日历两列各194|【实测】|【适配】按商店网格取整。C≥336且标签短才用双列，每格(C−8)/2|边距18，组距8|SHOULD|
|VIS-004|形状与控件|S/H 390×844|S 商品图圆角9.95，图下间隔8，名称再内缩7.8，菜单高39。H 节日按钮圆角4.5|【实测】|【适配】取常规商店圆角和标注线，扩大菜单热区，舍弃节日造型|键高≥48、角10，面板角10|MUST|
|VIS-005|状态|S/H 390×844|S 商品链接强制焦点出现1px系统轮廓，主图未见硬影。H 日历按下采样外框无明显变化|【实测】|【适配】触屏显式给出文字动作，按下变灰，焦点加深边|80ms，禁用透明度0.55|MUST|

- VIS-001 SHOULD【适配】中英文用文件头系统栈，缺字走系统回退，字距 normal。数字、金额沿用正文，统计读数用标题级，优先等宽数字，右齐保留币种、符号、小数。长串可断行复制，金额先移到独占行再按分组换行。
- VIS-002 MUST【推导】按 sRGB 线性亮度 (L亮+0.05)/(L暗+0.05) 计算，正文/画布 19.23、辅助/画布 7.65、键字/键底 19.23，单位均为比值。正文不叠透明图层，不用渐变承担语义。错误 #B42318 配原因，成功用勾与文字，警告用文字说明后果。透明禁用只用于不可用项，原因另以正常对比度显示。
- VIS-004 SHOULD【适配】普通层无阴影，浮层用系统遮罩。图标默认20方、2px线，紧邻动词，装饰不单独响应。图片加载失败保留标题与入口。无匹配素材时去图，不仿制品牌资产。
- VIS-005 MUST【适配】悬停动作常显。加载锁同一写操作，禁用同时拦截事件，失败保留输入并允许重试。选中加文字或勾，减少动态效果时立即切换。网站禁用、业务报错和提交后状态【未验证】。

## D. 响应式与微信适配

VIS-003 SHOULD【适配】可用宽 W 已排除左右遮挡。单栏及全宽面板 C=min(480,W−36)，左右实际留白 (W−C)/2。例 390−2×18=354。固定样本“今日任务”“新建任务”“整理本周记录”。下表均为默认字号预算，入口按“双键可折行”排，标题长则增行，全页纵滚。官网只采一个窗口，其他宽度无断点结论。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/预计行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|18|284|284|28 / 1|48|双键可折行|
|375×667|未测|18|339|339|28 / 1|48|双键可折行|
|390×844|S 主图354|18|354|354|28 / 1|48|双键可折行|
|400×842|未测|18|364|364|28 / 1|48|双键可折行|
|430×932|未测|18|394|394|28 / 1|48|双键可折行|

MUST【适配】所有交互热区至少44×44。短屏先缩装饰与组外空白，再把次操作移到正文后，保持主键可滚达。大字先让操作独占行，再将多列折为一列。标题、错误和金额不得截尾。原生导航按实际窗口排版，自定义导航实测胶囊和安全区并预留返回热区。TabBar、安全区及键盘仅扣实际重叠一次，输入聚焦滚到字段与错误同时可见。

## E. 页面与组件

【推导】以下按现有业务能力选用，首页优先当前任务，次要内容后置。未注明时纵排左齐，操作随内容滚动。

|页面与条件|阅读顺序、重心与操作|
|---|---|
|首页 · 进入|首次展示新建，已有数据把完成数与总数放在灰面中央，回访从面板下沿进队列，省略活动图|
|列表 · 查找|左侧序号、中间名称、右侧状态，点名称查看，短分类可切双列|
|详情 · 核对|读数在上，参数名值成对向下排，末尾编辑，省略目录缩略图|
|表单 · 写入|按参数逐行录入，单位紧随值，提交紧贴最后一组，不做模拟旋钮|
|统计 · 汇总|周期选择后居中显示总数，明细靠小数点或右边线排，缺测显示未知|
|个人 · 配置|紧凑身份行后列出配置名和值，点整行编辑，不放展示大图|
|空态 · 无数据|灰面显示尚无记录和新建，加载失败保留上次读数并标明时间|

**迁移示例**　“校准秤台”从计数面板进入队列，按行号查找并点名称进入参数详情，编辑备注后保存。序号只用于扫描，路由始终传业务 ID。 统计和个人中心沿用原路由。保留接口、权限、校验与数据语义，只复用交互匹配的组件。

### 组合与状态【适配，VIS-003 至 VIS-005】

- 主键使用 action 与 onAction，最小高 48，次键用 link 与浅底，至少44。动词居中，长文增高。每组仅一个首要提交，缺权限说明原因。完成成功后更新原行，支持恢复时提供撤销，失败回滚。
- 面板按 C 排一项主题，标题、值、操作分槽。列表最小高60，正文弹性，缺值写“未填写”，无 ID 禁止跳转。只读行去掉点击态。完成与详情若共存，用两个平级热区。摘要可截两行并提供全文入口。
- 输入标签常显，单行≥48，多行≥96，内边12，聚焦2px，出错在字段下说明，提交时防重。删除用系统确认框，列对象名与后果，取消返回原处，缺对象不打开。超长对象先在详情完整核对。
- 页内标签用正文级、选中加2px下线和字重，宽不足改纵向选择。无可切换项则省略。不替换微信系统 TabBar。导航只留返回、短题和一个可选操作，长题回正文，无返回栈时走既有首页入口。

### 原生片段

将三个片段分别置于首页、列表和编辑页的 .sheet 内，使用原生组件。数据 items 每项含 id、title，done、total 取同一范围，list 打开队列，indexLabel 为两位起的显示序号，status 为短状态。create 打开表单，openItem 按 currentTarget.dataset.id 跳转。draft 含 title 与 note，change 按 data-key 写入 detail.value。focusField 记录 active 字段，blurField 失焦清空。save 先校验，再置 busy 并单次提交，失败填 error，结束释放 busy。事件由宿主页实现。

```xml
<view class="hero">
  <view class="meta">
    今日任务
  </view>
  <view class="title">
    {{done}} / {{total}}
  </view>
  <view class="bar">
    <button class="alt" hover-class="touch" bindtap="list">
      查看清单
    </button>
    <button class="key" hover-class="down" bindtap="create">
      新建任务
    </button>
  </view>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" disabled="{{!item.id}}" hover-class="touch" bindtap="openItem">
  <text class="num">
    {{item.indexLabel}}
  </text>
  <view class="grow">
    {{item.title}}
  </view>
  <text class="meta">
    {{item.status}}
  </text>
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
.sheet{--canvas:#FFFFFF;--surface:#F5F5F5;--ink:#0F0E12;--muted:#535358;--action:#0F0E12;--onAction:#FFFFFF;--line:#D3D4D7;--link:#0F0E12;--danger:#B42318;--gutter:18px;--gap:8px;--key:48px;--hit:44px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;background:var(--canvas);color:var(--ink);
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;font-size:16px;line-height:24px;word-break:break-all}
.title{font-size:28px;line-height:36px;font-weight:400}
.meta{font-size:14px;line-height:20px;color:var(--muted)}
.grow{flex:1;min-width:0}
.key,.alt,.row,.field{box-sizing:border-box;margin:0;padding:8px 12px;min-width:var(--hit);min-height:var(--hit);border:0;border-radius:10px;font-family:inherit;font-weight:400;font-size:16px;line-height:24px;white-space:normal}
.key::after,.alt::after,.row::after{border:0}
.key{width:100%;min-height:var(--key);display:flex;align-items:center;justify-content:center;background:var(--action);color:var(--onAction);transition:all 80ms}
.alt{background:var(--surface);color:var(--link);width:auto}
.row{display:flex;align-items:center;width:100%;min-height:60px;text-align:left;background:var(--canvas);color:var(--ink);border-radius:0}
.field{display:block;width:100%;min-height:48px;border:1px solid var(--muted);border-radius:10px;background:white;padding:0 12px;margin:8px 0 var(--gap)}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .touch{background:#eeeeee}
.key[disabled],.row[disabled]{opacity:.55}
.hero{padding:16px 8px 8px;background:var(--surface);border-radius:10px;text-align:center}
.title{padding:24px 0;font-variant-numeric:tabular-nums}
.bar{display:flex;flex-wrap:wrap}
.bar button{flex:1 1 100px;margin:4px}
.bar .alt{background:white}
.row{padding:8px;border-bottom:1px solid var(--line)}
.num{min-width:36px;font-family:monospace}
.row .meta{max-width:35%}
.down{background:#444448}
```

MAY 将变量静态展开，无法使用变换时以明暗切换代替，保留热区与文字。组件隔离时在组件根重新声明变量。片段未绑定业务逻辑，未在微信运行。

### 取舍与复验【适配】

- VIS-001 商店约14px的细体不适合密集中文输入。字段用16px常规字重，检查中英混排不裁切。
- VIS-003 双列放不下长单位时改为单列。用带小数的读数验证单位与数值仍能对应。

## F. 风格验收与 AI 使用说明

默认只做一个代表页、一个当前窗口、一组相同数据的新旧对照。去色后说明构图、组件关系、首屏优先级、操作路径如何帮助主任务。人工复核“主读数、等距按键和编号列共用基准线”。仅换色、字体、圆角或间距不通过。展示后等待方向确认，再展开相关页面，检查核心操作及跨页一致性，其他页面标待确认。

|规则|适用页面与证据|通过条件|
|---|---|---|
|VIS-001|首页题、列表正文，节点样式与截图|28/36、16/24，正常字号短题一行|
|VIS-002|首页和表单，取样不透明色块与样式|画布 #FFFFFF，主键 #0F0E12 配 #FFFFFF，普通文字比值≥4.5|
|VIS-003|首页、列表，边界矩形|按 D 计算 C 与边距，组距 8，无横向溢出|
|VIS-004|列表、编辑，节点矩形与点击记录|行≥60，主键≥48、角10，输入≥48/96，热区双轴≥44|
|VIS-005|编辑、详情，录屏与调用计数|主键过渡 80ms 或减动即时，重复点击只写一次，失败后可改可重试|

采用 D 的固定输入和窗口，几何误差±1px，最小值不得下穿，色值逐项匹配，动画允许一帧差。完整验收仅在明确要求时按公共流程展开五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、失败、字号放大及键盘展开。允许省装饰与重复摘要，必须读全标题、金额和错误并可保存。官网与业务不同，整页回归用同环境批准的小程序基线，无基线仅留候选图。失败按编号局部修复并定向复验一次，仍失败或环境不可用就记录停止。

**可复制指令**

> 依照这份 Teenage Engineering 规范改造当前小程序的一个代表页。先核对现有路由、权限和数据，再按 E 节重排首屏，让主读数、等距按键和编号列共用基准线。保持同一窗口和数据，展示去色前后新旧对照，说明主任务的操作变化。列出偏离项和验证证据，等我确认方向再扩展。

来源见 C 节官网链接。【未验证】其余官网宽度、登录后流程、未抽样字体、微信编译及真机渲染。设计冲突按业务与数据、平台兼容、可访问性与可用性、布局稳定、风格、装饰依次处理。记录规则、原因、替代和复验结果。
