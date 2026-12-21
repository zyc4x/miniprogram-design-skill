---
name: "Airbnb"
description: "按条件找服务、收藏地点与比选图文条目"
version: "1.0"
reference: "https://zh.airbnb.com/"
date: "2026-12-21"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F7F7F7", ink: "#222222", muted: "#6C6C6C", action: "#222222", onAction: "#FFFFFF", line: "#DDDDDD", link: "#222222", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 18px, lineHeight: 24px, weight: 600}
  body: {size: 16px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 24px, gap: 12px, inset: 12px}
radius: {card: 20px, button: 8px, field: 12px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 48px, rowMinHeight: 72px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 100ms}
---

# Airbnb · 原生微信小程序设计规范

## A. 变量映射

【适配】文件头只含小程序采用值，单位为逻辑 px。颜色按同名 WXSS 变量引用，gutter、gap、buttonHeight、rowMinHeight 分别映射为 --gutter、--gap、--key、--row。其余见 E 节展开值。MUST 必须满足，SHOULD 默认采用且偏离需说明，MAY 可选。C 节规则编号同样适用于后文。

## B. 风格识别与边界

【推导】适合按条件找服务、收藏地点与比选图文条目。移除品牌资产后，检查搜索先于分类，图下读名称，详情再放大单个对象。

1. SHOULD 先明确搜索范围。结果页把目的地和日期压成两行摘要，点回去改条件。只有一个固定集合时直接显示组题。
2. SHOULD 首页用等宽图比较对象，图下依次是名称、代价和评价。名称不压在照片上，只有真实标签可贴图角。无图工具改为分组文字行，不铺空白图库。
3. SHOULD 详情把同一对象放大到通栏，再收进窄版心居中说明。长规则和费用明细回左齐，收藏与打开详情分成独立操作。

## C. 实测与转换

[H · 首页](https://zh.airbnb.com/) · [L · 列表](https://zh.airbnb.com/s/Tokyo--Japan/homes) · [D · 详情](https://zh.airbnb.com/rooms/1821444339767378514) · [E · 对照](https://www.airbnb.com.sg/)

2026-12-21，macOS Chrome 159.0.8154.113，390×844 CSS px，系统浅色偏好，页面以浅色为主。手机模式，中文首页、东京结果、单个房源、英文新加坡首页。结果初访有价格说明弹层，底层列表仅量几何，未据遮罩颜色取色。详情链接省略临时参数。 等待字体与主内容后取可见节点计算样式、父级布局与边界矩形，坐标取整，截图辅助判断。实际字体只针对抽样节点。状态由 Chrome 强制 CSS 伪类观察，未执行写操作。字号/行高单位 px。

|编号|元素|页面与视口|官网值|来源|转换理由|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|排版|H/D 390×844|H 组题内 span 18/24、600，卡名13/16、500，评分12/16。D h1 26/30、500，声明 Airbnb Cereal VF，中文实绘 PingFang SC|【实测】|【适配】保留组题和详情题，任务名升16，次级数据升14|18/24、600，正文16/24|SHOULD|
|VIS-002|色彩|H/L 390×844|H 白底、#222222 标题、#6C6C6C 评分、#DDD 图底，贴图签白底80%。L 价格弹层黑灰底白字按钮|【实测】|【适配】采用深色实心确认，标签改不透明白底，避免照片影响阅读|#222222 字，#222222 键底|MUST|
|VIS-003|空间|H/E/D 390×844|H 与 E 搜索 x24 宽342高56。H 首图 x24、次图 x201，均165×157。D 图入口390×371，说明宽342|【实测】|【适配】两列间12。缩略图宽 (C−12)/2，高约宽的0.95，详情铺满后文字回版心|边距24，组距12|SHOULD|
|VIS-004|形状与控件|H/L 390×844|H 搜索圆角9999，1px浅边，黑10%影 0 6 20。图角20，收藏32方。L 筛选高34，弹层确认342×48角8|【实测】|【适配】仅搜索保留柔影，收藏与筛选扩大，确认与搜索区分形状|主键≥48，键角8，面板角20|MUST|
|VIS-005|交互|L/H 390×844|L 98×34筛选强制按下约缩至96×32，transform 100ms，聚焦白黑双环。H 搜索变换250ms|【实测】|【适配】短按取筛选时长，按下轻微缩放，命中区仍需≥44|100ms，聚焦2px|MUST|

- VIS-001 SHOULD【适配】系统栈用于中文、英文与数字，字距 normal，缺字用设备回退。金额与正文同级，统计总数用题级，右齐并优先用等宽数字。币种、正负号、小数必须完整，过长先独占行再按分组换行。
- VIS-002 MUST【推导】用线性 sRGB 亮度 (L亮+0.05)/(L暗+0.05) 核对。正文/画布 15.91，辅助/画布 5.25，主键文字/键底 15.91，辅助/面板 4.90，错误/画布 6.57。以不透明色为准，叠图时重新核对。错误用 #B42318 加原因，成功更新文字和勾，警告写出后果。禁用透明度0.55只作用于不可点内容，原因保持正常对比度。
- VIS-004 SHOULD【适配】普通行无投影，不靠渐变承载文字。图标20×20，2px线，配可读名称。浮层在正文之上，采用系统遮罩。无素材或加载失败时保留名称和可达入口。
- VIS-005 MUST【适配】悬停功能改成常显入口，选中加文字、下线或勾。减少动效时直接切换。加载只锁定相关写入，禁用时拦截事件，失败保留草稿，重试前检查是否已成功。

## D. 响应式布局与微信环境

VIS-003 SHOULD【适配】W 为排除左右遮挡的可用宽，内容与全宽面板 C=min(480,W−48)，边距 (W−C)/2。390−2×24=342。C<300 或文字放大时分类改单列，图片按原比例缩放。 固定样本“今日任务”“新建任务”“整理本周记录”。默认字号预计短题一行，长题和连续英文允许增行，页面纵滚。下列为算例，仅官网观察列是网站数据，未推定官网断点。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|24|272|272|18 / 1|48|搜索下接单列|
|375×667|未测|24|327|327|18 / 1|48|搜索下接双列|
|390×844|H 搜索342|24|342|342|18 / 1|48|搜索下接双列|
|400×842|未测|24|352|352|18 / 1|48|搜索下接双列|
|430×932|未测|24|382|382|18 / 1|48|搜索下接双列|

MUST【适配】固定热区下限44×44，操作内容可增高。短屏先减装饰、封面和外留白，再把次项后移，主操作可滚达。大字时按钮另起一行、分栏回单列。原生导航按实际可用窗口排，自定义导航实测胶囊与安全区并留返回位。TabBar、底部安全区与键盘只扣实际重叠一次，输入上推后能看到错误与提交。

## E. 页面与组件

【推导】针对已有功能选择下表结构，主任务先出现。未注明时单列左齐，次要内容后置。

|页面与条件|顺序、重心与入口|
|---|---|
|首页 · 进入|首次显示搜索与新建。已有数据时条件在上，分类和两项预览在下。回访保留范围与滚动位置|
|列表 · 查找|条件摘要、横排筛选、结果数、左齐图文行。条目进详情，筛选过多收进全部条件|
|详情 · 核对|可选大图、居中名称和地点、左齐费用与说明、末尾编辑。无图直接从名称开始|
|表单 · 写入|先选范围再填名称和备注，已选条件留在顶部，底部确认后返回原列表|
|统计 · 汇总|按周期汇总，首行显示范围与总数，分类金额右齐，去掉照片|
|个人 · 配置|收藏与历史按组排列，身份资料仅占一行，设置靠后|
|空态 · 无数据|无结果保留条件并给清除入口，首次无记录给新建，隐藏空图|

**业务迁移**　在“周末采购”清单点搜索，选择地点后进入结果，点条目核对总价和说明，再编辑备注。保存后返回相同条件。若修改导致条目移出结果，提示原因并保留查看全部入口。 保留原路由、权限、校验、接口和数据语义。统计与个人页沿用已有入口，缺少相应能力时省略模块。

### 组件组合与状态【适配，VIS-003 至 VIS-005】

- 主键用 action 与 onAction，居中高≥48，次键用 link 与画布色，高≥44，短动词优先，过长时换行。每个任务只突出一个提交。无权限时附原因，提交中防止重复点击。
- 面板按 C 排标题、值和操作。短文本行移除多余容器，行高≥72，摘要可省至两行并提供展开。无值写“未填写”，无有效 ID 的条目用静态行。分离完成与详情热区，更新失败回滚，已有恢复功能时可撤销。
- 表单标签常显，单行高≥48，多行≥96，水平内距12，聚焦2px。错误紧跟字段，长备注增高。删除用系统确认框显示目标与后果，无目标不弹出，取消回原处。长标题先在详情核对。
- 页内筛选用正文级，选中加标记，过多改换行或选择列表，单项可省。与系统 TabBar 分开。导航只保留返回、短标题和至多一个操作，长题在正文读全。无返回栈时走现有首页。

### WXML 与 WXSS

首页、列表和编辑片段分别放入 .sheet 根节点。仅依赖原生组件，宿主页提供事件。items 含有效 id、title，create 打开新建页，openItem 读取 currentTarget.dataset.id。find 打开原筛选页，scope 是条件摘要，groups 为最多两项分类，list 读取 data-id，C<300 或大字模式时设 single 为真。item.photo 可缺，item.summary 包含完整费用。draft 含 title、note，change 按 data-key 写入 detail.value。focusField 设置 active，blurField 清空。save 校验后设置 busy，失败写入 error，完成后释放锁。使用稳定 id 作为列表键。

```xml
<button class="search" hover-class="tapSearch" bindtap="find">{{scope || '搜索任务'}}</button>
<view class="bar"><view class="title grow">今日任务</view><button class="alt" bindtap="create">新建任务</button></view>
<view class="tiles {{single?'single':''}}">
  <button class="tile" hover-class="touch" wx:for="{{groups}}" wx:key="id" data-id="{{item.id}}" bindtap="list">
    <view wx:if="{{item.photo}}" class="photo"><image class="fill" src="{{item.photo}}" mode="aspectFill"/></view>
    <view>{{item.title}}</view><view class="meta">{{item.countLabel}}</view>
  </button>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" bindtap="openItem" hover-class="touch">
  <image wx:if="{{item.photo}}" class="thumb" src="{{item.photo}}" mode="aspectFill"/>
  <view class="grow">{{item.title}}<view class="meta">{{item.summary}}</view></view>
</button>

<form bindsubmit="save">
  <label for="subject">任务标题</label>
  <input id="subject" class="field {{active==='title'?'focus':''}}" data-key="title"
    value="{{draft.title}}" bindfocus="focusField" bindblur="blurField" bindinput="change"/>
  <view wx:if="{{error.title}}" class="error">{{error.title}}</view>
  <label for="note">备注</label>
  <textarea id="note" class="field note {{active==='note'?'focus':''}}" data-key="note"
    value="{{draft.note}}" bindfocus="focusField" bindblur="blurField" bindinput="change" auto-height="{{true}}"/>
  <view wx:if="{{error.note}}" class="error">{{error.note}}</view>
  <view wx:if="{{error.save}}" class="error">{{error.save}}</view>
  <button class="key" hover-class="down" loading="{{busy}}" disabled="{{busy}}" form-type="submit">保存</button>
</form>
```

```css
page{background:#FFFFFF}
.sheet{
  --canvas:#FFFFFF;--surface:#F7F7F7;--ink:#222222;--muted:#6C6C6C;--action:#222222;--onAction:#FFFFFF;--line:#DDDDDD;--link:#222222;--danger:#B42318;
  --gutter:24px;--gap:12px;--key:48px;--row:72px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;
  font-size:16px;line-height:24px;color:var(--ink);word-break:break-all
}
.title{font-size:18px;line-height:24px;font-weight:600}
.meta{font-size:14px;line-height:20px;color:var(--muted)}
.grow{flex:1;min-width:0}
.sheet button{box-sizing:border-box;width:auto;max-width:100%;min-width:44px;min-height:44px;
  padding:0;margin:0;background:transparent;color:var(--ink);border:0;border-radius:0;
  font-size:inherit;line-height:inherit;font-weight:400;white-space:normal}
.sheet button::after{border:0}
.bar,.sheet .row{display:flex;align-items:center;justify-content:space-between}
.bar{flex-wrap:wrap}
.sheet .row{width:100%;min-height:var(--row);padding:8px 0;text-align:left}
.sheet .key,.sheet .alt{display:flex;align-items:center;justify-content:center;padding:8px 14px;font-size:16px;line-height:22px}
.sheet .alt{color:var(--link)}
.sheet .key{min-width:48px;min-height:var(--key);background:var(--action);color:var(--onAction);border-radius:8px;font-weight:600;transition:transform 100ms,background-color 100ms}
.sheet button[disabled]{opacity:.55}
.sheet .touch{background:var(--surface)}
.field{box-sizing:border-box;display:block;width:100%;min-height:48px;padding:0 12px;
  margin:8px 0 var(--gap);color:var(--ink);background:var(--surface);border:1px solid var(--muted);
  border-radius:12px;font-size:16px;line-height:24px}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .search{display:flex;align-items:center;justify-content:center;width:100%;min-height:56px;border-radius:999px;border:1px solid var(--line);box-shadow:0 6px 20px rgba(0,0,0,.10);background:white}
.bar{margin:20px 0 12px}
.tiles{display:flex;justify-content:space-between;flex-wrap:wrap}
.sheet .search.tapSearch{border-color:var(--ink)}
.sheet .tile{display:block;width:calc(50% - 6px);text-align:left;margin-bottom:12px}
.single .tile{width:100%}
.photo{position:relative;padding-top:95%;margin-bottom:8px}
.fill{position:absolute;left:0;top:0;width:100%;height:100%;border-radius:20px}
.thumb{width:80px;height:76px;border-radius:16px;margin-right:12px;flex:none}
.sheet .key.down{transform:scale(.98)}
```

MAY 在不支持变量的环境按文件头展开，组件隔离时在组件根重声明。位移不可用时用明暗反馈，保留原热区。示例需绑定宿主数据，微信编译、键盘和真机触摸【未验证】。

**冲突处理**　业务正确与数据完整 → 微信兼容 → 可用性与可访问性 → 布局稳定 → 风格 → 装饰动效。记录规则号、偏离原因、替代方案与复验结果。双列不足150px就切单列，检查金额完整。收藏图标虽小，热区扩至44方，验证不会同时打开详情。

## F. 验收与 AI 使用说明

默认用一个代表页、当前窗口和同一组数据做新旧对照。去色后人工评审构图、组件关系、阅读顺序和操作路径，解释怎样帮助主任务。重点核对搜索先于分类，图下读名称，详情再放大单个对象。仅换色或圆角不能通过。展示后等待方向确认，再扩展页面并检查受影响的操作和跨页一致性，未展开页面标为待确认。

|规则|页面与证据|目标|
|---|---|---|
|VIS-001|首页与列表，节点样式、截图|短题18/24一行，正文16/24|
|VIS-002|编辑页与首页，取样及样式|画布#FFFFFF，主键#222222配#FFFFFF，正文对比≥4.5|
|VIS-003|首页、详情，测边界框|按 D 计算 C，外距24起，表单组距12|
|VIS-004|编辑与列表，矩形与点击|主键高≥48，行≥72，输入≥48/96，热区双轴≥44|
|VIS-005|编辑与详情，录屏和调用计数|主键过渡100ms 或减动即时，重复点击只写一次，失败可改可重试|

按 D 的固定输入，几何允许±1px，最小值必须满足，颜色按声明匹配，动画允许一帧。完整验收仅明确要求时按公共流程执行五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、请求失败、大字与键盘。标题、金额、错误可完整读到，装饰与重复摘要可省。整页回归只用同业务同环境批准的小程序截图，缺基线时仅保存候选。明确缺陷局部修复并定向复验一次，仍失败或环境不可用则记录停止。

**可复制指令**

> 用这份 Airbnb 规范重排一个代表页，核对项目路由、权限和数据。让搜索先于分类，图下读名称，详情再放大单个对象。在同一窗口用相同数据展示新旧方案与去色对照，说明操作路径和主次关系的变化、偏离与验证证据，等我确认方向再扩展。

官网来源与日期见 C 节。【未验证】其余宽度、未抽样字体、登录态、实际提交、禁用与错误恢复，以及微信端渲染。
