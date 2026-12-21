---
name: "Duolingo"
description: "学习、练习和有明确下一步的任务"
version: "1.0"
reference: "https://www.duolingo.com/"
date: "2026-12-20"
theme: light
colors: {canvas: "#FFFFFF", surface: "#FFFFFF", ink: "#4B4B4B", muted: "#626262", action: "#58CC02", onAction: "#193900", line: "#E5E5E5", link: "#006A99", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 28px, lineHeight: 36px, weight: 700}
  body: {size: 17px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 24px, gap: 12px, inset: 12px}
radius: {card: 16px, button: 12px, field: 12px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 50px, rowMinHeight: 60px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 100ms}
---

# Duolingo · 原生微信小程序设计草案

## A. 变量与使用方式

【适配】文件头为浅色目标值，尺寸为逻辑 px。颜色用同名 WXSS 变量，gutter → --gutter，gap → --gap，buttonHeight → --key，hit → --hit。其余在 E 节按字面展开。MUST 必须满足，SHOULD 默认采用，偏离说明理由，MAY 可选。C 节编号同时约束 D 至 F 的对应实现。

## B. 风格识别与使用边界

【推导】适合学习、练习和有明确下一步的任务。去掉品牌标志后，重点看下一项在上，继续键和新建键有不同厚度。

1. SHOULD 首页把进度和下一步置中，完成后原地更新分子。没有分母就显示当前任务，禁止虚构经验值。
2. SHOULD 选择页给短分类同等面积，图形在上、名称和数量在下。长任务回到左齐单列，避免每句话都居中。
3. SHOULD 实体按键用垂直厚度区分主次。普通列表行去掉底座，示例中的可选课程卡保留厚底，只有可执行动作能下沉。

## C. 实测与转换

2026-12-20，macOS Chrome 159，浅色，390×844 CSS px。H [首页](https://www.duolingo.com/)、S [第二样本](https://www.duolingo.com/courses)。覆盖中英首页与英文课程目录。依据计算样式和边界框核对，首页或代表页辅以截图，坐标四舍五入。字号/行高单位 px。实际字体仅指抽样节点的 Chrome 平台字体，其余均为声明。来源与约束分列，右侧均为小程序决策。

|编号|元素|页面与视口|官网值|来源|适配依据|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|字级|H 390×844|H 中英 h1 均宽345，32/normal、700、居中，中文实际 PingFang SC，英文 Duolingo Sans Thin，声明 duolingo-sans|【实测】|【适配】缩小中文页题，保留居中粗字。正文沿用 H 段落 17/24|28/36、700，正文17/24|SHOULD|
|VIS-002|色彩|H 390×844|H 主键伪元素 #58CC02，底座 #58A700，白字，次键 #1CB0F6，正文标题 #4B4B4B、说明 #777777|【实测】|【适配】保留亮绿，改深绿字。次键与说明加深，避免浅色小字|#4B4B4B 字，#58CC02 主色|MUST|
|VIS-003|空间|H/S 390×844|H 图片273×273，操作组 x30 宽330，flex 间12。S 两列各159，实距12|【实测】|【适配】压缩图位让下一步可见。短分类在 C≥312 且字能放下时平分 C−12|边距24，组距12|SHOULD|
|VIS-004|形状与控件|S/H 390×844|S 白卡圆角16，底边4、#E5E5E5。H 双键高50、圆角12、15px/700、字距0.8|【实测】|【适配】按钮中文用16px正常字距。卡用2px边和4px底边|键高≥50、角12，面板角16|MUST|
|VIS-005|状态|H 390×844|H 强制 :active 主次键各下移4/2，原阴影消失|【实测】|【适配】触摸下沉对应距离，松开复位，底部预留4px|100ms，禁用透明度0.55|MUST|

- VIS-001 SHOULD【适配】中英文用文件头系统栈，缺字走系统回退，字距 normal。数字、金额沿用正文，统计读数用标题级，优先等宽数字，右齐保留币种、符号、小数。长串可断行复制，金额先移到独占行再按分组换行。
- VIS-002 MUST【推导】按 sRGB 线性亮度 (L亮+0.05)/(L暗+0.05) 计算，正文/画布 8.72、辅助/画布 6.10、键字/键底 6.18，单位均为比值。正文不叠透明图层，不用渐变承担语义。错误 #B42318 配原因，成功用勾与文字，警告用文字说明后果。透明禁用只用于不可用项，原因另以正常对比度显示。
- VIS-004 SHOULD【适配】普通层无阴影，浮层用系统遮罩。图标默认20方、2px线，紧邻动词，装饰不单独响应。图片加载失败保留标题与入口。无匹配素材时去图，不仿制品牌资产。
- VIS-005 MUST【适配】悬停动作常显。加载锁同一写操作，禁用同时拦截事件，失败保留输入并允许重试。选中加文字或勾，减少动态效果时立即切换。网站禁用、业务报错和提交后状态【未验证】。

## D. 响应式与微信适配

VIS-003 SHOULD【适配】可用宽 W 已排除左右遮挡。单栏及全宽面板 C=min(480,W−48)，左右实际留白 (W−C)/2。例 390−2×24=342。固定样本“今日任务”“新建任务”“整理本周记录”。下表均为默认字号预算，入口按“双键纵排”排，标题长则增行，全页纵滚。官网只采一个窗口，其他宽度无断点结论。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/预计行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|24|272|272|28 / 1|50|双键纵排|
|375×667|未测|24|327|327|28 / 1|50|双键纵排|
|390×844|S 首卡159|24|342|342|28 / 1|50|双键纵排|
|400×842|未测|24|352|352|28 / 1|50|双键纵排|
|430×932|未测|24|382|382|28 / 1|50|双键纵排|

MUST【适配】所有交互热区至少44×44。短屏先缩装饰与组外空白，再把次操作移到正文后，保持主键可滚达。大字先让操作独占行，再将多列折为一列。标题、错误和金额不得截尾。原生导航按实际窗口排版，自定义导航实测胶囊和安全区并预留返回热区。TabBar、安全区及键盘仅扣实际重叠一次，输入聚焦滚到字段与错误同时可见。

## E. 页面与组件

【推导】以下按现有业务能力选用，首页优先当前任务，次要内容后置。未注明时纵排左齐，操作随内容滚动。

|页面与条件|阅读顺序、重心与操作|
|---|---|
|首页 · 进入|初次居中新建，已有数据展示完成数和下一项，回访直接继续。分类选择放后面|
|列表 · 查找|选分类后左齐列出任务，名称下放进度，尾部可完成。已完成组可恢复|
|详情 · 核对|居中显示当前任务和状态，说明左齐，底部编辑，省略分类网格|
|表单 · 写入|左齐常显标签，标题后放备注，末尾并列信息改成纵排双键|
|统计 · 汇总|周期后居中显示完成数与总数，下方左齐分组，缺分母省略比率|
|个人 · 配置|左齐身份和设置行，编辑入口随行，不做闯关路径|
|空态 · 无数据|居中一句起步说明与新建键，筛选无结果改为清除条件|

**迁移示例**　“复习词汇”从首页继续进入对应分类列表，点标题读详情，再编辑练习备注。保存回写列表进度。首页另留新建，完成不自动跳到下一项。 统计和个人中心沿用原路由。保留接口、权限、校验与数据语义，只复用交互匹配的组件。

### 组合与状态【适配，VIS-003 至 VIS-005】

- 主键使用 action 与 onAction，最小高 50，次键用 link 与浅底，至少44。动词居中，长文增高。每组仅一个首要提交，缺权限说明原因。完成成功后更新原行，支持恢复时提供撤销，失败回滚。
- 面板按 C 排一项主题，标题、值、操作分槽。列表最小高60，正文弹性，缺值写“未填写”，无 ID 禁止跳转。只读行去掉点击态。完成与详情若共存，用两个平级热区。摘要可截两行并提供全文入口。
- 输入标签常显，单行≥48，多行≥96，内边12，聚焦2px，出错在字段下说明，提交时防重。删除用系统确认框，列对象名与后果，取消返回原处，缺对象不打开。超长对象先在详情完整核对。
- 页内标签用正文级、选中加2px下线和字重，宽不足改纵向选择。无可切换项则省略。不替换微信系统 TabBar。导航只留返回、短题和一个可选操作，长题回正文，无返回栈时走既有首页入口。

### 原生片段

将三个片段分别置于首页、列表和编辑页的 .sheet 内，使用原生组件。数据 items 每项含 id、title，hasRecords 为真时显示继续键，progress、nextTitle、nextLabel 由真实进度生成，resume 继续或查看列表。首次隐藏继续键，只留新建。create 打开表单，openItem 按 currentTarget.dataset.id 跳转。draft 含 title 与 note，change 按 data-key 写入 detail.value。focusField 记录 active 字段，blurField 失焦清空。save 先校验，再置 busy 并单次提交，失败填 error，结束释放 busy。事件由宿主页实现。

```xml
<view class="hero">
  <view class="meta">
    {{progress}}
  </view>
  <view class="title">
    {{nextTitle}}
  </view>
  <button wx:if="{{hasRecords}}" class="key" hover-class="down" bindtap="resume">
    {{nextLabel}}
  </button>
  <button class="alt" hover-class="soft" bindtap="create">
    新建任务
  </button>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" disabled="{{!item.id}}" hover-class="touch" bindtap="openItem">
  <view class="grow">
    {{item.title}}
    <view class="meta">
      {{item.progress}}
    </view>
  </view>
  <text>
    查看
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
.sheet{--canvas:#FFFFFF;--surface:#FFFFFF;--ink:#4B4B4B;--muted:#626262;--action:#58CC02;--onAction:#193900;--line:#E5E5E5;--link:#006A99;--danger:#B42318;--gutter:24px;--gap:12px;--key:50px;--hit:44px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;background:var(--canvas);color:var(--ink);
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;font-size:17px;line-height:24px;word-break:break-all}
.title{font-size:28px;line-height:36px;font-weight:700}
.meta{font-size:14px;line-height:20px;color:var(--muted)}
.grow{flex:1;min-width:0}
.key,.alt,.row,.field{box-sizing:border-box;margin:0;padding:8px 12px;min-width:var(--hit);min-height:var(--hit);border:0;border-radius:12px;font-family:inherit;font-weight:400;font-size:17px;line-height:24px;white-space:normal}
.key::after,.alt::after,.row::after{border:0}
.key{width:100%;min-height:var(--key);display:flex;align-items:center;justify-content:center;background:var(--action);color:var(--onAction);transition:all 100ms}
.alt{background:var(--surface);color:var(--link);width:auto}
.row{display:flex;align-items:center;width:100%;min-height:60px;text-align:left;background:var(--canvas);color:var(--ink);border-radius:0}
.field{display:block;width:100%;min-height:48px;border:1px solid var(--muted);border-radius:12px;background:white;padding:0 12px;margin:8px 0 var(--gap)}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .touch{background:#eeeeee}
.key[disabled],.row[disabled]{opacity:.55}
.hero{text-align:center;padding:24px 0}
.title{margin:12px 0 20px}
.key{font-size:16px;font-weight:700;box-shadow:0 4px #58a700}
.hero .alt{font-size:16px;font-weight:700;width:100%;margin-top:12px;border:2px solid var(--line);box-shadow:0 2px var(--line)}
.down{transform:translateY(4px);box-shadow:none}
.soft{transform:translateY(2px);box-shadow:none}
.row{padding:12px;border:2px solid var(--line);border-bottom-width:4px;border-radius:16px;margin-bottom:12px}
```

MAY 将变量静态展开，无法使用变换时以明暗切换代替，保留热区与文字。组件隔离时在组件根重新声明变量。片段未绑定业务逻辑，未在微信运行。

### 取舍与复验【适配】

- VIS-002 亮绿与白字对比不足，保留绿色轮廓和深色底座，键字改深绿。按平面底色重新算比值。
- VIS-003 官网主图占273方。短屏优先删图，保留进度文字与两个入口，检查首个动作无需越过装饰。

## F. 风格验收与 AI 使用说明

默认只做一个代表页、一个当前窗口、一组相同数据的新旧对照。去色后说明构图、组件关系、首屏优先级、操作路径如何帮助主任务。人工复核“下一项在上，继续键和新建键有不同厚度”。仅换色、字体、圆角或间距不通过。展示后等待方向确认，再展开相关页面，检查核心操作及跨页一致性，其他页面标待确认。

|规则|适用页面与证据|通过条件|
|---|---|---|
|VIS-001|首页题、列表正文，节点样式与截图|28/36、17/24，正常字号短题一行|
|VIS-002|首页和表单，取样不透明色块与样式|画布 #FFFFFF，主键 #58CC02 配 #193900，普通文字比值≥4.5|
|VIS-003|首页、列表，边界矩形|按 D 计算 C 与边距，组距 12，无横向溢出|
|VIS-004|列表、编辑，节点矩形与点击记录|行≥60，主键≥50、角12，输入≥48/96，热区双轴≥44|
|VIS-005|编辑、详情，录屏与调用计数|主键过渡 100ms 或减动即时，重复点击只写一次，失败后可改可重试|

采用 D 的固定输入和窗口，几何误差±1px，最小值不得下穿，色值逐项匹配，动画允许一帧差。完整验收仅在明确要求时按公共流程展开五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、失败、字号放大及键盘展开。允许省装饰与重复摘要，必须读全标题、金额和错误并可保存。官网与业务不同，整页回归用同环境批准的小程序基线，无基线仅留候选图。失败按编号局部修复并定向复验一次，仍失败或环境不可用就记录停止。

**可复制指令**

> 依照这份 Duolingo 规范改造当前小程序的一个代表页。先核对现有路由、权限和数据，再按 E 节重排首屏，让下一项在上，继续键和新建键有不同厚度。保持同一窗口和数据，展示去色前后新旧对照，说明主任务的操作变化。列出偏离项和验证证据，等我确认方向再扩展。

来源见 C 节官网链接。【未验证】其余官网宽度、登录后流程、未抽样字体、微信编译及真机渲染。设计冲突按业务与数据、平台兼容、可访问性与可用性、布局稳定、风格、装饰依次处理。记录规则、原因、替代和复验结果。
