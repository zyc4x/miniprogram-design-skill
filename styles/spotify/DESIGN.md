---
name: "Spotify"
description: "音频、课程与需要反复返回的有序队列"
version: "1.0"
reference: "https://open.spotify.com/"
date: "2026-12-21"
theme: dark
colors: {canvas: "#121212", surface: "#242424", ink: "#FFFFFF", muted: "#B3B3B3", action: "#1ED760", onAction: "#000000", line: "#404040", link: "#FFFFFF", danger: "#FF9999"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 24px, lineHeight: 30px, weight: 700}
  body: {size: 16px, lineHeight: 22px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 16px, gap: 16px, inset: 12px}
radius: {card: 4px, button: 999px, field: 4px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 48px, rowMinHeight: 64px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 150ms}
---

# Spotify · 原生微信小程序设计规范

## A. 变量映射

【适配】文件头只含小程序采用值，单位为逻辑 px。颜色按同名 WXSS 变量引用，gutter、gap、buttonHeight、rowMinHeight 分别映射为 --gutter、--gap、--key、--row。其余见 E 节展开值。MUST 必须满足，SHOULD 默认采用且偏离需说明，MAY 可选。C 节规则编号同样适用于后文。

## B. 风格识别与边界

【推导】适合音频、课程与需要反复返回的有序队列。移除品牌资产后，检查集合摘要与执行键成组，下面的方图或编号队列连续可扫读。

1. SHOULD 发现页先给一行封面再给下一组。歌单页把同一个封面放大，标题下只保留作者、数量和一个主动作。无封面时由标题接管首屏。
2. SHOULD 队列用小方图、两行文字和行尾操作串起连续内容。当前项带文字标记，回访滚到该项。只有可恢复的业务才出现继续入口。
3. SHOULD 黑灰画布上，绿色只强调当前执行动作。背景色只在集合顶部过渡，正文落在稳定深底上。避免把每一行变成发光的绿色按钮。

## C. 实测与转换

[H · 首页](https://open.spotify.com/) · [L · 搜索](https://open.spotify.com/search) · [D · 歌单](https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M) · [E · 套餐](https://www.spotify.com/us/premium/)

2026-12-21，macOS Chrome 159.0.8154.113，390×844 CSS px，系统浅色偏好，网站实际为深色。手机模式，中文首页、搜索、公开歌单与美国英文套餐页。主样本为开放播放器，套餐页只对照英文字体。没有启动播放或订阅。 等待字体与主内容后取可见节点计算样式、父级布局与边界矩形，坐标取整，截图辅助判断。实际字体只针对抽样节点。状态由 Chrome 强制 CSS 伪类观察，未执行写操作。字号/行高单位 px。

|编号|元素|页面与视口|官网值|来源|转换理由|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|排版|H/D 390×844|H 组题20、700，中文实绘 PingFang SC。D 歌单题24、700，实绘 Spotify Mix UI Title，曲名16、作者13，行框22与18，line-height normal|【实测】|【适配】保留题与曲名比例，次行14/20。中文优先系统字|24/30、700，正文16/22|SHOULD|
|VIS-002|色彩|D/L 390×844|D body #121212，作者 #B3B3B3，绿色按钮 #1ED760 黑字。头部445高从 #6E7979 到透明。L 搜索白底黑字|【实测】|【适配】固定深底，不将随机封面色直接放在文字后。仅封面周围可用暗渐变|#FFFFFF 字，#1ED760 键底|MUST|
|VIS-003|空间|H/D 390×844|H 图152方，x16，图下8接名称。D 封面156方居中，行高64，图 x16 宽48，曲名 x76|【实测】|【适配】行内间12，封面宽 min(156,0.4W)，无媒体改序号|边距16，组距16|SHOULD|
|VIS-004|形状与控件|H/L/D 390×844|H 图角4。L 搜索入口358×44角4。D 播放56圆，次操作48圆，H 促销键高32|【实测】|【适配】圆形只给单图标，中文动词用胶囊，搜索录入增高|主键≥48，键角999，面板角4|MUST|
|VIS-005|交互|H/D 390×844|H 套餐次键强制悬停放大1.04，按下回1。D 主键过渡150ms，标题焦点轮廓1px|【实测】|【适配】触摸改按下缩至0.97，焦点加粗，保持邻项静止|150ms，聚焦2px|MUST|

- VIS-001 SHOULD【适配】系统栈用于中文、英文与数字，字距 normal，缺字用设备回退。金额与正文同级，统计总数用题级，右齐并优先用等宽数字。币种、正负号、小数必须完整，过长先独占行再按分组换行。
- VIS-002 MUST【推导】用线性 sRGB 亮度 (L亮+0.05)/(L暗+0.05) 核对。正文/画布 18.73，辅助/画布 8.93，主键文字/键底 10.94，辅助/面板 7.40，错误/画布 9.16。以不透明色为准，叠图时重新核对。错误用 #FF9999 加原因，成功更新文字和勾，警告写出后果。禁用透明度0.55只作用于不可点内容，原因保持正常对比度。
- VIS-004 SHOULD【适配】普通行无投影，头部可从 #303C3C 渐变到画布色，浅端对白字比值 11.43。图标20×20，2px线，配可读名称。浮层在正文之上，采用系统遮罩。无素材或加载失败时保留名称和可达入口。
- VIS-005 MUST【适配】悬停功能改成常显入口，选中加文字、下线或勾。减少动效时直接切换。加载只锁定相关写入，禁用时拦截事件，失败保留草稿，重试前检查是否已成功。

## D. 响应式布局与微信环境

VIS-003 SHOULD【适配】W 为排除左右遮挡的可用宽，内容与全宽面板 C=min(480,W−32)，边距 (W−C)/2。390−2×16=358。队列文字宽 C−60，行尾还有按钮再扣44。低于140时次操作另起一行。 固定样本“今日任务”“新建任务”“整理本周记录”。默认字号预计短题一行，长题和连续英文允许增行，页面纵滚。下列为算例，仅官网观察列是网站数据，未推定官网断点。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|16|288|288|24 / 1|48|集合名下接操作|
|375×667|未测|16|343|343|24 / 1|48|集合名下接操作|
|390×844|D 标题358|16|358|358|24 / 1|48|集合名下接操作|
|400×842|未测|16|368|368|24 / 1|48|集合名下接操作|
|430×932|未测|16|398|398|24 / 1|48|集合名下接操作|

MUST【适配】固定热区下限44×44，操作内容可增高。短屏先减装饰、封面和外留白，再把次项后移，主操作可滚达。大字时按钮另起一行、分栏回单列。原生导航按实际可用窗口排，自定义导航实测胶囊与安全区并留返回位。TabBar、底部安全区与键盘只扣实际重叠一次，输入上推后能看到错误与提交。

## E. 页面与组件

【推导】针对已有功能选择下表结构，主任务先出现。未注明时单列左齐，次要内容后置。

|页面与条件|顺序、重心与入口|
|---|---|
|首页 · 进入|首次先给浏览或新建，已有数据突出当前集合，回访从上次条目继续。无历史隐藏继续|
|列表 · 查找|组题、筛选、封面队列，点标题打开，行尾只放已有操作。无媒体时序号占图位|
|详情 · 核对|封面居中、标题左齐、集合信息、主操作靠右，再给条目和说明。单项省略重复封面|
|表单 · 写入|标题后编辑描述，保存置底。涉及封面时另给预览，输入时收起常驻控制区|
|统计 · 汇总|范围后突出总量，排行沿用队列，右齐数值，缺失时不猜播放时长|
|个人 · 配置|收藏集合优先，账户设置在下，头像与名称共行，点击各自入口|
|空态 · 无数据|空集合保留标题和新增，空搜索保留搜索词，无可继续项时去掉执行键|

**业务迁移**　从“本周练习”集合进入清单，点“节奏练习”读详情，编辑备注并保存。继续只打开上次未完成项，完成后刷新序号对应的状态。普通任务不创建虚假的播放器。 保留原路由、权限、校验、接口和数据语义。统计与个人页沿用已有入口，缺少相应能力时省略模块。

### 组件组合与状态【适配，VIS-003 至 VIS-005】

- 主键用 action 与 onAction，居中高≥48，次键用 link 与画布色，高≥44，短动词优先，过长时换行。每个任务只突出一个提交。无权限时附原因，提交中防止重复点击。
- 面板按 C 排标题、值和操作。短文本行移除多余容器，行高≥64，摘要可省至两行并提供展开。无值写“未填写”，无有效 ID 的条目用静态行。分离完成与详情热区，更新失败回滚，已有恢复功能时可撤销。
- 表单标签常显，单行高≥48，多行≥96，水平内距12，聚焦2px。错误紧跟字段，长备注增高。删除用系统确认框显示目标与后果，无目标不弹出，取消回原处。长标题先在详情核对。
- 页内筛选用正文级，选中加标记，过多改换行或选择列表，单项可省。与系统 TabBar 分开。导航只保留返回、短标题和至多一个操作，长题在正文读全。无返回栈时走现有首页。

### WXML 与 WXSS

首页、列表和编辑片段分别放入 .sheet 根节点。仅依赖原生组件，宿主页提供事件。items 含有效 id、title，create 打开新建页，openItem 读取 currentTarget.dataset.id。collection 为集合名，list 显示队列，resume 按 currentId 继续，缺历史则 create。item.subtitle 含状态，item.indexLabel 是展示序号。draft 含 title、note，change 按 data-key 写入 detail.value。focusField 设置 active，blurField 清空。save 校验后设置 busy，失败写入 error，完成后释放锁。使用稳定 id 作为列表键。

```xml
<view class="collection">
  <view class="meta">{{collection}}</view>
  <view class="title">今日任务</view>
  <view class="bar">
    <button class="alt" bindtap="list">全部任务</button>
    <button wx:if="{{currentId}}" class="key" hover-class="down" bindtap="resume">继续</button>
    <button wx:else class="key" hover-class="down" bindtap="create">新建任务</button>
  </view>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" bindtap="openItem" hover-class="touch">
  <image wx:if="{{item.cover}}" class="art" src="{{item.cover}}" mode="aspectFill"/>
  <view wx:else class="art">{{item.indexLabel}}</view>
  <view class="grow">{{item.title}}<view class="meta">{{item.subtitle}}</view></view>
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
page{background:#121212}
.sheet{
  --canvas:#121212;--surface:#242424;--ink:#FFFFFF;--muted:#B3B3B3;--action:#1ED760;--onAction:#000000;--line:#404040;--link:#FFFFFF;--danger:#FF9999;
  --gutter:16px;--gap:16px;--key:48px;--row:64px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;
  font-size:16px;line-height:22px;color:var(--ink);word-break:break-all
}
.title{font-size:24px;line-height:30px;font-weight:700}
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
.sheet .key{min-width:48px;min-height:var(--key);background:var(--action);color:var(--onAction);border-radius:999px;font-weight:600;transition:transform 150ms,background-color 150ms}
.sheet button[disabled]{opacity:.55}
.sheet .touch{background:var(--surface)}
.field{box-sizing:border-box;display:block;width:100%;min-height:48px;padding:0 12px;
  margin:8px 0 var(--gap);color:var(--ink);background:var(--surface);border:1px solid var(--muted);
  border-radius:4px;font-size:16px;line-height:24px}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .collection{padding:24px 0 16px;background:linear-gradient(#303c3c,#121212)}
.sheet .collection .title{margin:8px 0 16px}
.art{width:48px;height:48px;flex:none;margin-right:12px;border-radius:4px;background:var(--surface);text-align:center;line-height:48px}
.sheet .key.down{transform:scale(.97)}
.sheet .row{padding:8px 0}
```

MAY 在不支持变量的环境按文件头展开，组件隔离时在组件根重声明。位移不可用时用明暗反馈，保留原热区。示例需绑定宿主数据，微信编译、键盘和真机触摸【未验证】。

**冲突处理**　业务正确与数据完整 → 微信兼容 → 可用性与可访问性 → 布局稳定 → 风格 → 装饰动效。记录规则号、偏离原因、替代方案与复验结果。浅封面渐变仅在上方使用，复测白字。过长操作改用文字胶囊，验证放大后无图标歧义。

## F. 验收与 AI 使用说明

默认用一个代表页、当前窗口和同一组数据做新旧对照。去色后人工评审构图、组件关系、阅读顺序和操作路径，解释怎样帮助主任务。重点核对集合摘要与执行键成组，下面的方图或编号队列连续可扫读。仅换色或圆角不能通过。展示后等待方向确认，再扩展页面并检查受影响的操作和跨页一致性，未展开页面标为待确认。

|规则|页面与证据|目标|
|---|---|---|
|VIS-001|首页与列表，节点样式、截图|短题24/30一行，正文16/22|
|VIS-002|编辑页与首页，取样及样式|画布#121212，主键#1ED760配#000000，正文对比≥4.5|
|VIS-003|首页、详情，测边界框|按 D 计算 C，外距16起，表单组距16|
|VIS-004|编辑与列表，矩形与点击|主键高≥48，行≥64，输入≥48/96，热区双轴≥44|
|VIS-005|编辑与详情，录屏和调用计数|主键过渡150ms 或减动即时，重复点击只写一次，失败可改可重试|

按 D 的固定输入，几何允许±1px，最小值必须满足，颜色按声明匹配，动画允许一帧。完整验收仅明确要求时按公共流程执行五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、请求失败、大字与键盘。标题、金额、错误可完整读到，装饰与重复摘要可省。整页回归只用同业务同环境批准的小程序截图，缺基线时仅保存候选。明确缺陷局部修复并定向复验一次，仍失败或环境不可用则记录停止。

**可复制指令**

> 用这份 Spotify 规范重排一个代表页，核对项目路由、权限和数据。让集合摘要与执行键成组，下面的方图或编号队列连续可扫读。在同一窗口用相同数据展示新旧方案与去色对照，说明操作路径和主次关系的变化、偏离与验证证据，等我确认方向再扩展。

官网来源与日期见 C 节。【未验证】其余宽度、未抽样字体、登录态、实际提交、禁用与错误恢复，以及微信端渲染。
