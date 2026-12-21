---
name: "豆瓣"
description: "兴趣社区、书影音条目与个人记录"
version: "1.0"
reference: "https://m.douban.com/"
date: "2026-12-20"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F7F7F7", ink: "#191919", muted: "#646464", action: "#13783A", onAction: "#FFFFFF", line: "#E5E5E5", link: "#13783A", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 23px, lineHeight: 32px, weight: 400}
  body: {size: 15px, lineHeight: 22px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 18px, gap: 10px, inset: 12px}
radius: {card: 6px, button: 22px, field: 4px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 44px, rowMinHeight: 60px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 100ms}
---

# 豆瓣 · 原生微信小程序设计草案

## A. 变量与使用方式

【适配】文件头为浅色目标值，尺寸为逻辑 px。颜色用同名 WXSS 变量，gutter → --gutter，gap → --gap，buttonHeight → --key，hit → --hit。其余在 E 节按字面展开。MUST 必须满足，SHOULD 默认采用，偏离说明理由，MAY 可选。C 节编号同时约束 D 至 F 的对应实现。

## B. 风格识别与使用边界

【推导】适合兴趣社区、书影音条目与个人记录。去掉品牌标志后，重点看名称对齐数量，摘要回到左边线，无嵌套卡片。

1. SHOULD 小组列表把图、名称、人数压在同一行，下一行摘要回到页边。无图任务直接从标题开始，不造头像。
2. SHOULD 详情顶部用封面和并列状态建立对象身份，正文回白底。只有可靠的封面配色与对比度才启用深色头部。
3. SHOULD 绿色留给可以执行的文字和单个主键。数量弱化但完整保留，不能把所有元数据包成标签。

## C. 实测与转换

2026-12-20，macOS Chrome 159，浅色，390×844 CSS px。H [首页](https://m.douban.com/)、S [第二样本](https://m.douban.com/group/)、P [补充样本](https://m.douban.com/book/subject/1084336/)。覆盖中文移动首页、小组、图书详情，手机 UA。桌面主站样式加载异常，电影频道只见骨架，均排除。依据计算样式和边界框核对，首页或代表页辅以截图，坐标四舍五入。字号/行高单位 px。实际字体仅指抽样节点的 Chrome 平台字体，其余均为声明。来源与约束分列，右侧均为小程序决策。

|编号|元素|页面与视口|官网值|来源|适配依据|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|字级|S/P 390×844|S 组名 Helvetica Neue 18/normal、400，框高25，人数15。P 书名23/32.2、400，简介15/22，状态中文实际 PingFang SC|【实测】|【适配】保留23/32详情题与18/25行题，正文行高22|23/32、400，正文15/22|SHOULD|
|VIS-002|色彩|S/P 390×844|S 标题 #111111，人数 #CCC，摘要 #AAA，顶栏 #17C544 白字。P 正文 #191919，头部 #14284C|【实测】|【适配】辅助灰与绿加深。仅详情可用深蓝白字，避免把单本书配色推广至列表|#191919 字，#13783A 主色|MUST|
|VIS-003|空间|S/P 390×844|S 左距18，行高103，上下各15，图42方，名槽255含左内距10，人数57。P 左距15、封面102×142|【实测】|【适配】列表固定18，封面可缩为内容宽28%，摘要独占次行|边距18，组距10|SHOULD|
|VIS-004|形状与控件|S/P 390×844|S 图圆角3、1px浅边，搜索100×30圆角15，顶栏键80×30。P 三键75×30圆角4，间10|【实测】|【适配】顶栏键保持胶囊，状态键保留4px角并增高，长译名换行|键高≥44、角22，面板角6|MUST|
|VIS-005|状态|P/S 390×844|P 评分面黑色10%叠深蓝，半径6，展开为绿字。S 顶栏链接强制焦点有系统轮廓|【实测】|【适配】评分面可用不透明 #122445，展开与收起同位置，触摸行变浅灰|100ms，禁用透明度0.55|MUST|

- VIS-001 SHOULD【适配】中英文用文件头系统栈，缺字走系统回退，字距 normal。数字、金额沿用正文，统计读数用标题级，优先等宽数字，右齐保留币种、符号、小数。长串可断行复制，金额先移到独占行再按分组换行。
- VIS-002 MUST【推导】按 sRGB 线性亮度 (L亮+0.05)/(L暗+0.05) 计算，正文/画布 17.58、辅助/画布 5.92、键字/键底 5.56，单位均为比值。正文不叠透明图层，不用渐变承担语义。错误 #B42318 配原因，成功用勾与文字，警告用文字说明后果。透明禁用只用于不可用项，原因另以正常对比度显示。
- VIS-004 SHOULD【适配】普通层无阴影，浮层用系统遮罩。图标默认20方、2px线，紧邻动词，装饰不单独响应。图片加载失败保留标题与入口。无匹配素材时去图，不仿制品牌资产。
- VIS-005 MUST【适配】悬停动作常显。加载锁同一写操作，禁用同时拦截事件，失败保留输入并允许重试。选中加文字或勾，减少动态效果时立即切换。网站禁用、业务报错和提交后状态【未验证】。

## D. 响应式与微信适配

VIS-003 SHOULD【适配】可用宽 W 已排除左右遮挡。单栏及全宽面板 C=min(480,W−36)，左右实际留白 (W−C)/2。例 390−2×18=354。固定样本“今日任务”“新建任务”“整理本周记录”。下表均为默认字号预算，入口按“组名与新建同排”排，标题长则增行，全页纵滚。官网只采一个窗口，其他宽度无断点结论。

|窗口|官网观察|单侧边距|内容宽|面板宽|详情标题/预计行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|18|284|284|23 / 1|44|组名与新建同排|
|375×667|未测|18|339|339|23 / 1|44|组名与新建同排|
|390×844|S 行内354|18|354|354|23 / 1|44|组名与新建同排|
|400×842|未测|18|364|364|23 / 1|44|组名与新建同排|
|430×932|未测|18|394|394|23 / 1|44|组名与新建同排|

MUST【适配】所有交互热区至少44×44。短屏先缩装饰与组外空白，再把次操作移到正文后，保持主键可滚达。大字先让操作独占行，再将多列折为一列。标题、错误和金额不得截尾。原生导航按实际窗口排版，自定义导航实测胶囊和安全区并预留返回热区。TabBar、安全区及键盘仅扣实际重叠一次，输入聚焦滚到字段与错误同时可见。

## E. 页面与组件

【推导】以下按现有业务能力选用，首页优先当前任务，次要内容后置。未注明时纵排左齐，操作随内容滚动。

|页面与条件|阅读顺序、重心与操作|
|---|---|
|首页 · 进入|初访先列分类与新建，有数据时组名和数量开头，回访保留分组，直接读最近条目|
|列表 · 查找|左齐组题、名称与计数、次行摘要。整行进详情，组尾有更多，不套卡|
|详情 · 核对|封面可选，标题与状态键同区，摘要下接展开全文，末尾编辑|
|表单 · 写入|常显标题、分类与长备注，行下报错，右侧保存，去掉评分面|
|统计 · 汇总|周期接总数和分组计数，右齐人数或金额，无真实评分不画星级|
|个人 · 配置|身份后按类别列出记录数量，点行查看，设置后置|
|空态 · 无数据|左齐说明范围，提供清除筛选或首次记录，隐藏空分组|

**迁移示例**　把“读完第三章”放在阅读组，首页点组名看列表，点条目读全文。详情用已有完成与恢复动作切换状态，编辑表单保留长笔记。返回时更新组计数。 统计和个人中心沿用原路由。保留接口、权限、校验与数据语义，只复用交互匹配的组件。

### 组合与状态【适配，VIS-003 至 VIS-005】

- 主键使用 action 与 onAction，最小高 44，次键用 link 与浅底，至少44。动词居中，长文增高。每组仅一个首要提交，缺权限说明原因。完成成功后更新原行，支持恢复时提供撤销，失败回滚。
- 面板按 C 排一项主题，标题、值、操作分槽。列表最小高60，正文弹性，缺值写“未填写”，无 ID 禁止跳转。只读行去掉点击态。完成与详情若共存，用两个平级热区。摘要可截两行并提供全文入口。
- 输入标签常显，单行≥48，多行≥96，内边12，聚焦2px，出错在字段下说明，提交时防重。删除用系统确认框，列对象名与后果，取消返回原处，缺对象不打开。超长对象先在详情完整核对。
- 页内标签用正文级、选中加2px下线和字重，宽不足改纵向选择。无可切换项则省略。不替换微信系统 TabBar。导航只留返回、短题和一个可选操作，长题回正文，无返回栈时走既有首页入口。

### 原生片段

将三个片段分别置于首页、列表和编辑页的 .sheet 内，使用原生组件。数据 items 每项含 id、title，total 为组内数量，list 打开当前组，cover 可缺，status 和 summary 分别为状态、短摘要。create 打开表单，openItem 按 currentTarget.dataset.id 跳转。draft 含 title 与 note，change 按 data-key 写入 detail.value。focusField 记录 active 字段，blurField 失焦清空。save 先校验，再置 busy 并单次提交，失败填 error，结束释放 busy。事件由宿主页实现。

```xml
<view class="hero">
  <button class="alt grow" bindtap="list">
    今日任务 · {{total}}
  </button>
  <button class="key" hover-class="down" bindtap="create">
    新建
  </button>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" disabled="{{!item.id}}" hover-class="touch" bindtap="openItem">
  <view class="line">
    <image wx:if="{{item.cover}}" class="cover" src="{{item.cover}}" mode="aspectFill"/>
    <view class="grow">
      {{item.title}}
    </view>
    <text class="meta">
      {{item.status}}
    </text>
  </view>
  <view class="meta">
    {{item.summary}}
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
.sheet{--canvas:#FFFFFF;--surface:#F7F7F7;--ink:#191919;--muted:#646464;--action:#13783A;--onAction:#FFFFFF;--line:#E5E5E5;--link:#13783A;--danger:#B42318;--gutter:18px;--gap:10px;--key:44px;--hit:44px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;background:var(--canvas);color:var(--ink);
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;font-size:15px;line-height:22px;word-break:break-all}
.title{font-size:23px;line-height:32px;font-weight:400}
.meta{font-size:14px;line-height:20px;color:var(--muted)}
.grow{flex:1;min-width:0}
.key,.alt,.row,.field{box-sizing:border-box;margin:0;padding:8px 12px;min-width:var(--hit);min-height:var(--hit);border:0;border-radius:22px;font-family:inherit;font-weight:400;font-size:15px;line-height:22px;white-space:normal}
.key::after,.alt::after,.row::after{border:0}
.key{width:100%;min-height:var(--key);display:flex;align-items:center;justify-content:center;background:var(--action);color:var(--onAction);transition:all 100ms}
.alt{background:var(--surface);color:var(--link);width:auto}
.row{display:flex;align-items:center;width:100%;min-height:60px;text-align:left;background:var(--canvas);color:var(--ink);border-radius:0}
.field{display:block;width:100%;min-height:48px;border:1px solid var(--muted);border-radius:4px;background:white;padding:0 12px;margin:8px 0 var(--gap)}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .touch{background:#eeeeee}
.key[disabled],.row[disabled]{opacity:.55}
.hero,.line{display:flex;align-items:center}
.hero .alt,.line{font-size:18px;line-height:25px;text-align:left}
.hero .alt{background:white;padding-left:0;color:var(--ink)}
.hero .key{width:80px}
.cover{width:42px;height:42px;flex:none;border-radius:3px;margin-right:10px}
.row{display:block;padding:15px 0;border-bottom:1px solid var(--line)}
.row>.meta{margin-top:10px}
.line .meta{max-width:35%}
.down{background:#105B2F}
```

MAY 将变量静态展开，无法使用变换时以明暗切换代替，保留热区与文字。组件隔离时在组件根重新声明变量。片段未绑定业务逻辑，未在微信运行。

### 取舍与复验【适配】

- VIS-002 官网浅灰人数移到白底后易漏读。改用 #646464，检查计数仍弱于组名且对比达标。
- VIS-004 详情状态键由30增至44，三项过长时改纵排。逐项点击验证热区不交叠。

## F. 风格验收与 AI 使用说明

默认只做一个代表页、一个当前窗口、一组相同数据的新旧对照。去色后说明构图、组件关系、首屏优先级、操作路径如何帮助主任务。人工复核“名称对齐数量，摘要回到左边线，无嵌套卡片”。仅换色、字体、圆角或间距不通过。展示后等待方向确认，再展开相关页面，检查核心操作及跨页一致性，其他页面标待确认。

|规则|适用页面与证据|通过条件|
|---|---|---|
|VIS-001|详情题、列表正文，节点样式与截图|23/32、15/22，正常字号短题一行，首页组题18/25|
|VIS-002|首页和表单，取样不透明色块与样式|画布 #FFFFFF，主键 #13783A 配 #FFFFFF，普通文字比值≥4.5|
|VIS-003|首页、列表，边界矩形|按 D 计算 C 与边距，组距 10，无横向溢出|
|VIS-004|列表、编辑，节点矩形与点击记录|行≥60，主键≥44、角22，输入≥48/96，热区双轴≥44|
|VIS-005|编辑、详情，录屏与调用计数|主键过渡 100ms 或减动即时，重复点击只写一次，失败后可改可重试|

采用 D 的固定输入和窗口，几何误差±1px，最小值不得下穿，色值逐项匹配，动画允许一帧差。完整验收仅在明确要求时按公共流程展开五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、失败、字号放大及键盘展开。允许省装饰与重复摘要，必须读全标题、金额和错误并可保存。官网与业务不同，整页回归用同环境批准的小程序基线，无基线仅留候选图。失败按编号局部修复并定向复验一次，仍失败或环境不可用就记录停止。

**可复制指令**

> 依照这份 豆瓣 规范改造当前小程序的一个代表页。先核对现有路由、权限和数据，再按 E 节重排首屏，让名称对齐数量，摘要回到左边线，无嵌套卡片。保持同一窗口和数据，展示去色前后新旧对照，说明主任务的操作变化。列出偏离项和验证证据，等我确认方向再扩展。

来源见 C 节官网链接。【未验证】其余官网宽度、登录后流程、未抽样字体、微信编译及真机渲染。设计冲突按业务与数据、平台兼容、可访问性与可用性、布局稳定、风格、装饰依次处理。记录规则、原因、替代和复验结果。
