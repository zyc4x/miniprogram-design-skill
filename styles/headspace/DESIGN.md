---
name: "Headspace"
description: "日常练习、轻量打卡与一次只引导一个步骤的服务"
version: "1.0"
reference: "https://www.headspace.com/"
date: "2026-12-21"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F9F4F2", ink: "#2D2C2B", muted: "#44423F", action: "#2D2C2B", onAction: "#FFFFFF", line: "#E2DED9", link: "#0040EA", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 30px, lineHeight: 38px, weight: 700}
  body: {size: 18px, lineHeight: 26px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 16px, gap: 20px, inset: 12px}
radius: {card: 24px, button: 32px, field: 8px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 48px, rowMinHeight: 76px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 150ms}
---

# Headspace · 原生微信小程序设计规范

## A. 变量映射

【适配】文件头只含小程序采用值，单位为逻辑 px。颜色按同名 WXSS 变量引用，gutter、gap、buttonHeight、rowMinHeight 分别映射为 --gutter、--gap、--key、--row。其余见 E 节展开值。MUST 必须满足，SHOULD 默认采用且偏离需说明，MAY 可选。C 节规则编号同样适用于后文。

## B. 风格识别与边界

【推导】适合日常练习、轻量打卡与一次只引导一个步骤的服务。移除品牌资产后，检查一个暖色引导面先于白底选项，按钮紧随当前步骤。

1. SHOULD 首次进入先给一个简短问题和一件可做的事。整体居中留白，按钮紧跟提示。已有记录时换成当前练习，不用一组指标代替引导。
2. SHOULD 大圆角暖色面只用于当前一步。选项是窄圆角、带边线的白色行，文字在左，动作在右。长说明和错误左齐。
3. SHOULD 画面为提示服务。图放在操作后方的独立区域，睡眠等长内容可出现进度，无音频时不画进度条，没有素材时收起图片区。

## C. 实测与转换

[H · 首页](https://www.headspace.com/) · [L · 冥想](https://www.headspace.com/meditation) · [D · 睡眠](https://www.headspace.com/sleep)

2026-12-21，macOS Chrome 159.0.8154.113，390×844 CSS px，系统浅色偏好，页面以浅色为主。英文首页和冥想页使用窄窗口，睡眠页使用手机模式。冥想页有 Cookie 遮挡，取上部可见标题与说明，未把弹层配色计入正文。 等待字体与主内容后取可见节点计算样式、父级布局与边界矩形，坐标取整，截图辅助判断。实际字体只针对抽样节点。状态由 Chrome 强制 CSS 伪类观察，未执行写操作。字号/行高单位 px。

|编号|元素|页面与视口|官网值|来源|转换理由|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|排版|H/L 390×844|H 标题36/36、700、字距−1.08，卡题24/28.8。L 标题32/38.4，说明18/26。H 实绘 Headspace Apercu|【实测】|【适配】中文缩至30/38，保持两行可读，卡题24/30，去掉负字距|30/38、700，正文18/26|SHOULD|
|VIS-002|色彩|H/L 390×844|H 标题与主键 #2D2C2B，暖面 #F9F4F2，导航操作 #0061EF，L 正文 #44423F|【实测】|【适配】保留暖黑主键，蓝色只给文字辅助操作，不从插图取前景|#2D2C2B 字，#2D2C2B 键底|MUST|
|VIS-003|空间|H 390×844|H 面 x16 宽358，内距上24侧16，卡题宽326，题底与键顶实距16，外层 grid gap 20|【实测】|【适配】面间20，卡内16，避免把两种间距混用|边距16，组距20|SHOULD|
|VIS-004|形状与控件|H/D 390×844|H 大面角24，主键114×48角32。选择行342×76角8、2px #E2DED9。D 邮箱358×58角8|【实测】|【适配】保留面与行的层级，长中文键允许增高。输入不用胶囊|主键≥48，键角32，面板角24|MUST|
|VIS-005|交互|H 390×844|H 主键悬停 #141313，强制按下下移2，150ms，导航键静态有2px底影，焦点2px蓝环|【实测】|【适配】采用下沉与变暗，保留位移空间，正文卡无阴影|150ms，聚焦2px|MUST|

- VIS-001 SHOULD【适配】系统栈用于中文、英文与数字，字距 normal，缺字用设备回退。金额与正文同级，统计总数用题级，右齐并优先用等宽数字。币种、正负号、小数必须完整，过长先独占行再按分组换行。
- VIS-002 MUST【推导】用线性 sRGB 亮度 (L亮+0.05)/(L暗+0.05) 核对。正文/画布 13.94，辅助/画布 10.02，主键文字/键底 13.94，辅助/面板 9.18，错误/画布 6.57。以不透明色为准，叠图时重新核对。错误用 #B42318 加原因，成功更新文字和勾，警告写出后果。禁用透明度0.55只作用于不可点内容，原因保持正常对比度。
- VIS-004 SHOULD【适配】普通行无投影，不靠渐变承载文字。图标20×20，2px线，配可读名称。浮层在正文之上，采用系统遮罩。无素材或加载失败时保留名称和可达入口。
- VIS-005 MUST【适配】悬停功能改成常显入口，选中加文字、下线或勾。减少动效时直接切换。加载只锁定相关写入，禁用时拦截事件，失败保留草稿，重试前检查是否已成功。

## D. 响应式布局与微信环境

VIS-003 SHOULD【适配】W 为排除左右遮挡的可用宽，内容与全宽面板 C=min(480,W−32)，边距 (W−C)/2。390−2×16=358。面内宽 C−32，短键两侧各留20内距。正文超过三行时把步骤移到详情，错误不截断。 固定样本“今日任务”“新建任务”“整理本周记录”。默认字号预计短题一行，长题和连续英文允许增行，页面纵滚。下列为算例，仅官网观察列是网站数据，未推定官网断点。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|16|288|288|30 / 1|48|居中纵排|
|375×667|未测|16|343|343|30 / 1|48|居中纵排|
|390×844|H 主面358|16|358|358|30 / 1|48|居中纵排|
|400×842|未测|16|368|368|30 / 1|48|居中纵排|
|430×932|未测|16|398|398|30 / 1|48|居中纵排|

MUST【适配】固定热区下限44×44，操作内容可增高。短屏先减装饰、封面和外留白，再把次项后移，主操作可滚达。大字时按钮另起一行、分栏回单列。原生导航按实际可用窗口排，自定义导航实测胶囊与安全区并留返回位。TabBar、底部安全区与键盘只扣实际重叠一次，输入上推后能看到错误与提交。

## E. 页面与组件

【推导】针对已有功能选择下表结构，主任务先出现。未注明时单列左齐，次要内容后置。

|页面与条件|顺序、重心与入口|
|---|---|
|首页 · 进入|初访居中提示与新建。已有数据让一个轻任务占据暖色面，回访继续上次项目，其他选项下移|
|列表 · 查找|简短提问后给左齐选项行，整行进入详情。较长解释留在下一页|
|详情 · 核对|标题、简短时长或说明、开始键、详细步骤，编辑为文字入口，无真实时长不显示|
|表单 · 写入|一次一组字段，标签左齐，备注在标题下，末尾保存，校验失败不折叠|
|统计 · 汇总|先给周期和一句完成情况，再给清单与日期，缺少记录不推断趋势|
|个人 · 配置|身份在上，偏好按白底行排列，编辑在对应行，省略练习面板|
|空态 · 无数据|一句中性提示和新建键，失败时改为重试，不用完成率或倒计时施压|

**业务迁移**　首页点“整理桌面”进入本日清单，选择一项读步骤，编辑备注后保存。返回首页显示更新后的提示，已完成时提供查看记录，不自动安排下一项。 保留原路由、权限、校验、接口和数据语义。统计与个人页沿用已有入口，缺少相应能力时省略模块。

### 组件组合与状态【适配，VIS-003 至 VIS-005】

- 主键用 action 与 onAction，居中高≥48，次键用 link 与画布色，高≥44，短动词优先，过长时换行。每个任务只突出一个提交。无权限时附原因，提交中防止重复点击。
- 面板按 C 排标题、值和操作。短文本行移除多余容器，行高≥76，摘要可省至两行并提供展开。无值写“未填写”，无有效 ID 的条目用静态行。分离完成与详情热区，更新失败回滚，已有恢复功能时可撤销。
- 表单标签常显，单行高≥48，多行≥96，水平内距12，聚焦2px。错误紧跟字段，长备注增高。删除用系统确认框显示目标与后果，无目标不弹出，取消回原处。长标题先在详情核对。
- 页内筛选用正文级，选中加标记，过多改换行或选择列表，单项可省。与系统 TabBar 分开。导航只保留返回、短标题和至多一个操作，长题在正文读全。无返回栈时走现有首页。

### WXML 与 WXSS

首页、列表和编辑片段分别放入 .sheet 根节点。仅依赖原生组件，宿主页提供事件。items 含有效 id、title，create 打开新建页，openItem 读取 currentTarget.dataset.id。promptText 来自当前条目或首次说明，hasItems 为真时 list 进入清单，否则 create 新建，item.hint 是下一步说明。draft 含 title、note，change 按 data-key 写入 detail.value。focusField 设置 active，blurField 清空。save 校验后设置 busy，失败写入 error，完成后释放锁。使用稳定 id 作为列表键。

```xml
<view class="guide">
  <view class="title">今日任务</view>
  <view class="hint">{{promptText}}</view>
  <button wx:if="{{hasItems}}" class="key" hover-class="down" bindtap="list">查看今天的安排</button>
  <button wx:else class="key" hover-class="down" bindtap="create">新建任务</button>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" bindtap="openItem" hover-class="touch">
  <view class="grow">{{item.title}}<view class="meta">{{item.hint}}</view></view>
  <text class="arrow">›</text>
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
  --canvas:#FFFFFF;--surface:#F9F4F2;--ink:#2D2C2B;--muted:#44423F;--action:#2D2C2B;--onAction:#FFFFFF;--line:#E2DED9;--link:#0040EA;--danger:#B42318;
  --gutter:16px;--gap:20px;--key:48px;--row:76px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;
  font-size:18px;line-height:26px;color:var(--ink);word-break:break-all
}
.title{font-size:30px;line-height:38px;font-weight:700}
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
.sheet .key{min-width:48px;min-height:var(--key);background:var(--action);color:var(--onAction);border-radius:32px;font-weight:600;transition:transform 150ms,background-color 150ms}
.sheet button[disabled]{opacity:.55}
.sheet .touch{background:var(--surface)}
.field{box-sizing:border-box;display:block;width:100%;min-height:48px;padding:0 12px;
  margin:8px 0 var(--gap);color:var(--ink);background:var(--surface);border:1px solid var(--muted);
  border-radius:8px;font-size:16px;line-height:24px}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .guide{padding:24px 16px 26px;background:var(--surface);border-radius:24px;text-align:center;margin-bottom:20px}
.hint{margin:16px 0}
.sheet .guide .key{margin:0 auto}
.sheet .row{padding:12px 16px;border:2px solid var(--line);border-radius:8px;margin-bottom:12px}
.arrow{margin-left:12px;font-size:24px}
.sheet .key.down{transform:translateY(2px);background:#141313}
```

MAY 在不支持变量的环境按文件头展开，组件隔离时在组件根重声明。位移不可用时用明暗反馈，保留原热区。示例需绑定宿主数据，微信编译、键盘和真机触摸【未验证】。

**冲突处理**　业务正确与数据完整 → 微信兼容 → 可用性与可访问性 → 布局稳定 → 风格 → 装饰动效。记录规则号、偏离原因、替代方案与复验结果。短屏移除插图，把开始留在提示后。大字模式用两行键替代缩字，检查下沉后仍与下一块分离。

## F. 验收与 AI 使用说明

默认用一个代表页、当前窗口和同一组数据做新旧对照。去色后人工评审构图、组件关系、阅读顺序和操作路径，解释怎样帮助主任务。重点核对一个暖色引导面先于白底选项，按钮紧随当前步骤。仅换色或圆角不能通过。展示后等待方向确认，再扩展页面并检查受影响的操作和跨页一致性，未展开页面标为待确认。

|规则|页面与证据|目标|
|---|---|---|
|VIS-001|首页与列表，节点样式、截图|短题30/38一行，正文18/26|
|VIS-002|编辑页与首页，取样及样式|画布#FFFFFF，主键#2D2C2B配#FFFFFF，正文对比≥4.5|
|VIS-003|首页、详情，测边界框|按 D 计算 C，外距16起，表单组距20|
|VIS-004|编辑与列表，矩形与点击|主键高≥48，行≥76，输入≥48/96，热区双轴≥44|
|VIS-005|编辑与详情，录屏和调用计数|主键过渡150ms 或减动即时，重复点击只写一次，失败可改可重试|

按 D 的固定输入，几何允许±1px，最小值必须满足，颜色按声明匹配，动画允许一帧。完整验收仅明确要求时按公共流程执行五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、请求失败、大字与键盘。标题、金额、错误可完整读到，装饰与重复摘要可省。整页回归只用同业务同环境批准的小程序截图，缺基线时仅保存候选。明确缺陷局部修复并定向复验一次，仍失败或环境不可用则记录停止。

**可复制指令**

> 用这份 Headspace 规范重排一个代表页，核对项目路由、权限和数据。让一个暖色引导面先于白底选项，按钮紧随当前步骤。在同一窗口用相同数据展示新旧方案与去色对照，说明操作路径和主次关系的变化、偏离与验证证据，等我确认方向再扩展。

官网来源与日期见 C 节。【未验证】其余宽度、未抽样字体、登录态、实际提交、禁用与错误恢复，以及微信端渲染。
