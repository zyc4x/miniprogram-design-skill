---
name: "Gumroad"
description: "作品目录、交易信息与带搜索的工具"
version: "1.0"
reference: "https://gumroad.com/"
date: "2026-12-20"
theme: light
colors: {canvas: "#F4F4F0", surface: "#FFFFFF", ink: "#000000", muted: "#51514D", action: "#000000", onAction: "#FFFFFF", line: "#000000", link: "#000000", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 36px, lineHeight: 44px, weight: 400}
  body: {size: 16px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 16px, gap: 16px, inset: 12px}
radius: {card: 4px, button: 4px, field: 4px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 56px, rowMinHeight: 60px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 150ms}
---

# Gumroad · 原生微信小程序设计草案

## A. 变量与使用方式

【适配】文件头为浅色目标值，尺寸为逻辑 px。颜色用同名 WXSS 变量，gutter → --gutter，gap → --gap，buttonHeight → --key，hit → --hit。其余在 E 节按字面展开。MUST 必须满足，SHOULD 默认采用，偏离说明理由，MAY 可选。C 节编号同时约束 D 至 F 的对应实现。

## B. 风格识别与使用边界

【推导】适合作品目录、交易信息与带搜索的工具。去掉品牌标志后，重点看大标题、黑键和检索框共轴，状态签与条目共框。

1. SHOULD 首次进入用大字提出一个目标，紧接实心操作与等宽搜索。进入结果后收小标题，把空间交给内容。
2. SHOULD 目录的图、说明、价格在一个细黑框内分层。短价格或状态用一小片粉色，不能让每个字段都有强调色。
3. SHOULD 位移只发生在可操作物体上，静止卡片保持平面。无图的清单直接用分隔线。

## C. 实测与转换

2026-12-20，macOS Chrome 159，浅色，390×844 CSS px。H [首页](https://gumroad.com/)、S [第二样本](https://gumroad.com/discover)。覆盖英文首页与发现页。依据计算样式和边界框核对，首页或代表页辅以截图，坐标四舍五入。字号/行高单位 px。实际字体仅指抽样节点的 Chrome 平台字体，其余均为声明。来源与约束分列，右侧均为小程序决策。

|编号|元素|页面与视口|官网值|来源|适配依据|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|字级|H/S 390×844|H h1 60/60、400、字距−0.4、居中两行。S h1 20/26，商品链接16/22，声明 ABC Favorit，S 标题实际同名|【实测】|【适配】保留标题与条目的大小反差，中文取消负字距，结果标题20/26|36/44、400，正文16/24|SHOULD|
|VIS-002|色彩|H/S 390×844|H 黑底白字，底色 #F4F4F0。S 白卡黑字，价格 #FF90E8|【实测】|【适配】暖灰底分开白卡，粉底配黑字，只强调一个数|#000000 字，#000000 主色|MUST|
|VIS-003|空间|H/S 390×844|H 操作宽326、x32，键与搜索相隔12。S 搜索294加间距16加按钮48，左距16|【实测】|【适配】默认沿用列表边线，让搜索跟随内容宽度|边距16，组距16|SHOULD|
|VIS-004|形状与控件|S/H 390×844|S article 宽234、图232方，1px黑线、圆角4、格间24。H 主键与输入高56，20/28|【实测】|【适配】工具卡改全宽，保留1px边。主键缩至18/26，输入16/24|键高≥56、角4，面板角4|MUST|
|VIS-005|状态|H/S 390×844|H 主键悬停左上移8，搜索聚焦出现2px粉环。S 方键强制悬停有4px黑硬影，过渡150ms|【实测】|【适配】按下向右下2px露出粉色边，输入粉环内保留黑线|150ms，禁用透明度0.55|MUST|

- VIS-001 SHOULD【适配】中英文用文件头系统栈，缺字走系统回退，字距 normal。数字、金额沿用正文，统计读数用标题级，优先等宽数字，右齐保留币种、符号、小数。长串可断行复制，金额先移到独占行再按分组换行。
- VIS-002 MUST【推导】按 sRGB 线性亮度 (L亮+0.05)/(L暗+0.05) 计算，正文/画布 19.05、辅助/画布 7.23、键字/键底 21.00，单位均为比值。正文不叠透明图层，不用渐变承担语义。错误 #B42318 配原因，成功用勾与文字，警告用文字说明后果。透明禁用只用于不可用项，原因另以正常对比度显示。
- VIS-004 SHOULD【适配】普通层无阴影，浮层用系统遮罩。图标默认20方、2px线，紧邻动词，装饰不单独响应。图片加载失败保留标题与入口。无匹配素材时去图，不仿制品牌资产。
- VIS-005 MUST【适配】悬停动作常显。加载锁同一写操作，禁用同时拦截事件，失败保留输入并允许重试。选中加文字或勾，减少动态效果时立即切换。网站禁用、业务报错和提交后状态【未验证】。

## D. 响应式与微信适配

VIS-003 SHOULD【适配】可用宽 W 已排除左右遮挡。单栏及全宽面板 C=min(480,W−32)，左右实际留白 (W−C)/2。例 390−2×16=358。固定样本“今日任务”“新建任务”“整理本周记录”。下表均为默认字号预算，入口按“主键下接搜索”排，标题长则增行，全页纵滚。官网只采一个窗口，其他宽度无断点结论。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/预计行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|16|288|288|36 / 1|56|主键下接搜索|
|375×667|未测|16|343|343|36 / 1|56|主键下接搜索|
|390×844|S 标题358|16|358|358|36 / 1|56|主键下接搜索|
|400×842|未测|16|368|368|36 / 1|56|主键下接搜索|
|430×932|未测|16|398|398|36 / 1|56|主键下接搜索|

MUST【适配】所有交互热区至少44×44。短屏先缩装饰与组外空白，再把次操作移到正文后，保持主键可滚达。大字先让操作独占行，再将多列折为一列。标题、错误和金额不得截尾。原生导航按实际窗口排版，自定义导航实测胶囊和安全区并预留返回热区。TabBar、安全区及键盘仅扣实际重叠一次，输入聚焦滚到字段与错误同时可见。

## E. 页面与组件

【推导】以下按现有业务能力选用，首页优先当前任务，次要内容后置。未注明时纵排左齐，操作随内容滚动。

|页面与条件|阅读顺序、重心与操作|
|---|---|
|首页 · 进入|初访大标题接新建再搜索，有记录时突出数量与搜索，回访保留检索词，去掉宣传图|
|列表 · 查找|搜索占首行，左齐标题与粉色状态同框，点整行查看，筛选紧邻输入|
|详情 · 核对|标题和状态先读，再读说明，主键编辑，删除独立置后|
|表单 · 写入|标签在框外，标题和说明顺排，黑色保存键收尾，取消用白底|
|统计 · 汇总|大数居中，周期可切换，分类用黑线切行，仅当前总数用粉色|
|个人 · 配置|身份与偏好左齐分栏，点行修改，去掉海报标题|
|空态 · 无数据|居中显示结果为零，保留搜索词，清空或新建择一突出|

**迁移示例**　用“寄出样品”搜索任务，列表以短签显示待办，点整行进入详情，编辑寄送说明后保存并返回相同查询。新建从黑键进入同一表单，状态签不可误作按钮。 统计和个人中心沿用原路由。保留接口、权限、校验与数据语义，只复用交互匹配的组件。

### 组合与状态【适配，VIS-003 至 VIS-005】

- 主键使用 action 与 onAction，最小高 56，次键用 link 与浅底，至少44。动词居中，长文增高。每组仅一个首要提交，缺权限说明原因。完成成功后更新原行，支持恢复时提供撤销，失败回滚。
- 面板按 C 排一项主题，标题、值、操作分槽。列表最小高60，正文弹性，缺值写“未填写”，无 ID 禁止跳转。只读行去掉点击态。完成与详情若共存，用两个平级热区。摘要可截两行并提供全文入口。
- 输入标签常显，单行≥48，多行≥96，内边12，聚焦2px，出错在字段下说明，提交时防重。删除用系统确认框，列对象名与后果，取消返回原处，缺对象不打开。超长对象先在详情完整核对。
- 页内标签用正文级、选中加2px下线和字重，宽不足改纵向选择。无可切换项则省略。不替换微信系统 TabBar。导航只留返回、短题和一个可选操作，长题回正文，无返回栈时走既有首页入口。

### 原生片段

将三个片段分别置于首页、列表和编辑页的 .sheet 内，使用原生组件。数据 items 每项含 id、title，query 保存检索词，search 从 e.detail.value.q 过滤，status 为短状态。create 打开表单，openItem 按 currentTarget.dataset.id 跳转。draft 含 title 与 note，change 按 data-key 写入 detail.value。focusField 记录 active 字段，blurField 失焦清空。save 先校验，再置 busy 并单次提交，失败填 error，结束释放 busy。事件由宿主页实现。

```xml
<view class="hero">
  <view class="title">
    今日任务
  </view>
  <button class="key" hover-class="down" bindtap="create">
    新建任务
  </button>
  <form bindsubmit="search">
    <view class="bar">
      <input name="q" class="field grow {{active==='q'?'focus':''}}" data-key="q" bindfocus="focusField" bindblur="blurField" value="{{query}}" placeholder="搜索任务"/>
      <button class="alt" form-type="submit">
        搜索
      </button>
    </view>
  </form>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" disabled="{{!item.id}}" hover-class="touch" bindtap="openItem">
  <view class="grow">
    {{item.title}}
  </view>
  <text class="stamp">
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
page{background:#f4f4f0}
.sheet{--canvas:#F4F4F0;--surface:#FFFFFF;--ink:#000000;--muted:#51514D;--action:#000000;--onAction:#FFFFFF;--line:#000000;--link:#000000;--danger:#B42318;--gutter:16px;--gap:16px;--key:56px;--hit:44px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;background:var(--canvas);color:var(--ink);
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;font-size:16px;line-height:24px;word-break:break-all}
.title{font-size:36px;line-height:44px;font-weight:400}
.meta{font-size:14px;line-height:20px;color:var(--muted)}
.grow{flex:1;min-width:0}
.key,.alt,.row,.field{box-sizing:border-box;margin:0;padding:8px 12px;min-width:var(--hit);min-height:var(--hit);border:0;border-radius:4px;font-family:inherit;font-weight:400;font-size:16px;line-height:24px;white-space:normal}
.key::after,.alt::after,.row::after{border:0}
.key{width:100%;min-height:var(--key);display:flex;align-items:center;justify-content:center;background:var(--action);color:var(--onAction);transition:all 150ms}
.alt{background:var(--surface);color:var(--link);width:auto}
.row{display:flex;align-items:center;width:100%;min-height:60px;text-align:left;background:var(--canvas);color:var(--ink);border-radius:0}
.field{display:block;width:100%;min-height:48px;border:1px solid var(--muted);border-radius:4px;background:white;padding:0 12px;margin:8px 0 var(--gap)}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px #ff90e8}
.error{color:var(--danger)}
.sheet .touch{background:#ff90e8}
.key[disabled],.row[disabled]{opacity:.55}
.hero{text-align:center;padding:24px 0}
.title{margin-bottom:24px}
.bar{display:flex;margin-top:12px;align-items:center}
.bar .field{margin:0;height:48px}
.bar .alt{width:76px;margin-left:12px}
.key{font-size:18px;line-height:26px}
.down{transform:translate(2px,2px);box-shadow:-2px -2px #ff90e8}
.row{background:white;border:1px solid black;border-radius:4px;padding:16px;margin-bottom:16px;flex-wrap:wrap}
.stamp{background:#ff90e8;padding:4px 8px;max-width:100%}
.alt{border:1px solid black}
```

MAY 将变量静态展开，无法使用变换时以明暗切换代替，保留热区与文字。组件隔离时在组件根重新声明变量。片段未绑定业务逻辑，未在微信运行。

### 取舍与复验【适配】

- VIS-005 首页悬停位移8px会让窄屏边线跳动。触屏压缩到2px，检查手指离开后位置复原。
- VIS-003 发现页的横向商品流适合浏览。长金额清单改成纵排全宽，检查价格、单位和状态签不会互相挤压。

## F. 风格验收与 AI 使用说明

默认只做一个代表页、一个当前窗口、一组相同数据的新旧对照。去色后说明构图、组件关系、首屏优先级、操作路径如何帮助主任务。人工复核“大标题、黑键和检索框共轴，状态签与条目共框”。仅换色、字体、圆角或间距不通过。展示后等待方向确认，再展开相关页面，检查核心操作及跨页一致性，其他页面标待确认。

|规则|适用页面与证据|通过条件|
|---|---|---|
|VIS-001|首页题、列表正文，节点样式与截图|36/44、16/24，正常字号短题一行|
|VIS-002|首页和表单，取样不透明色块与样式|画布 #F4F4F0，主键 #000000 配 #FFFFFF，普通文字比值≥4.5|
|VIS-003|首页、列表，边界矩形|按 D 计算 C 与边距，组距 16，无横向溢出|
|VIS-004|列表、编辑，节点矩形与点击记录|行≥60，主键≥56、角4，输入≥48/96，热区双轴≥44|
|VIS-005|编辑、详情，录屏与调用计数|主键过渡 150ms 或减动即时，重复点击只写一次，失败后可改可重试|

采用 D 的固定输入和窗口，几何误差±1px，最小值不得下穿，色值逐项匹配，动画允许一帧差。完整验收仅在明确要求时按公共流程展开五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、失败、字号放大及键盘展开。允许省装饰与重复摘要，必须读全标题、金额和错误并可保存。官网与业务不同，整页回归用同环境批准的小程序基线，无基线仅留候选图。失败按编号局部修复并定向复验一次，仍失败或环境不可用就记录停止。

**可复制指令**

> 依照这份 Gumroad 规范改造当前小程序的一个代表页。先核对现有路由、权限和数据，再按 E 节重排首屏，让大标题、黑键和检索框共轴，状态签与条目共框。保持同一窗口和数据，展示去色前后新旧对照，说明主任务的操作变化。列出偏离项和验证证据，等我确认方向再扩展。

来源见 C 节官网链接。【未验证】其余官网宽度、登录后流程、未抽样字体、微信编译及真机渲染。设计冲突按业务与数据、平台兼容、可访问性与可用性、布局稳定、风格、装饰依次处理。记录规则、原因、替代和复验结果。
