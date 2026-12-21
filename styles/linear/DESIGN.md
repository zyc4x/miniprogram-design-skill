---
name: "Linear"
description: "问题跟踪、项目协作与需要高频筛选的密集列表"
version: "1.0"
reference: "https://linear.app/"
date: "2026-12-21"
theme: dark
colors: {canvas: "#08090A", surface: "#141516", ink: "#F7F8F8", muted: "#A3A9B4", action: "#E5E5E6", onAction: "#08090A", line: "#33353A", link: "#B8C1FF", danger: "#FF9999"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 24px, lineHeight: 32px, weight: 600}
  body: {size: 15px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 24px, gap: 8px, inset: 12px}
radius: {card: 8px, button: 999px, field: 8px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 44px, rowMinHeight: 52px, fieldMinHeight: 48px, textareaMinHeight: 118px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 160ms}
---

# Linear · 原生微信小程序设计规范

## A. 变量映射

【适配】文件头只含小程序采用值，单位为逻辑 px。颜色按同名 WXSS 变量引用，gutter、gap、buttonHeight、rowMinHeight 分别映射为 --gutter、--gap、--key、--row。其余见 E 节展开值。MUST 必须满足，SHOULD 默认采用且偏离需说明，MAY 可选。C 节规则编号同样适用于后文。

## B. 风格识别与边界

【推导】适合问题跟踪、项目协作与需要高频筛选的密集列表。移除品牌资产后，检查筛选紧接页题，标识列和状态列对齐，亮色只突出新建。

1. SHOULD 深灰底只抬高正在操作的区域。用近白主键和文字强弱建立层级，蓝紫色留给焦点与选择。避免给普通任务加发光边框。
2. SHOULD 让用户先决定范围，再扫状态与名称。行首留稳定的标识列，末端留属性。密度来自对齐，按钮仍有独立热区。
3. SHOULD 详情和表单共用左边线。编号、状态留在标题附近，说明单列展开。无标识的业务移除编号列，不造优先级。

## C. 实测与转换

[H · 首页](https://linear.app/) · [L · 定价](https://linear.app/pricing) · [D · 文档](https://linear.app/docs/automations) · [F · 联系](https://linear.app/contact/sales)

2026-12-21，macOS Chrome 159.0.8154.113，390×844 CSS px，系统浅色偏好，网站实际为深色。英文首页用窄窗口，定价、自动化文档和联系表单用手机模式。产品预览是官网内的缩小示意，未测登录工作区。 等待字体与主内容后取可见节点计算样式、父级布局与边界矩形，坐标取整，截图辅助判断。实际字体只针对抽样节点。状态由 Chrome 强制 CSS 伪类观察，未执行写操作。字号/行高单位 px。

|编号|元素|页面与视口|官网值|来源|转换理由|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|排版|H/L/D 390×844|H 标题24/31.92、590、字距−0.288，L 套餐名同级。D 题32/36、590，正文15/24。实绘 Inter Variable|【实测】|【适配】页题取600，说明页可用32/36，正文保留15/24，中文清除负字距|24/32、600，正文15/24|SHOULD|
|VIS-002|色彩|H/F/D 390×844|H #08090A 底、#F7F8F8 题、#8A8F98 登录、#E5E5E6 主键。F 输入白5%叠底，D 正文 #D0D6E0|【实测】|【适配】5%白叠底约 #141516，用于输入，辅助文字略提亮|#F7F8F8 字，#E5E5E6 键底|MUST|
|VIS-003|空间|H/D/L/F 390×844|H 按钮 x20 与123，宽95与109，flex gap 8。D 和 L x24 宽342，F 字段纵向 gap 8|【实测】|【适配】以文档对齐线为准，8为组内节奏，区间24|边距24，组距8|SHOULD|
|VIS-004|形状与控件|H/F 390×844|H 动作高32、角9999、13/32，示意标签仅19高。F 单行342×40，多行342×118，角8，白5%细线|【实测】|【适配】放大热区，输入用16px，保留多行高度，示意标签改可触控筛选|主键≥44，键角999，面板角8|MUST|
|VIS-005|交互|H/F 390×844|H 主键强制悬停白、按下缩至0.97，过渡160ms。F 焦点1px #5E69D1|【实测】|【适配】静止时预留46px，按下后仍满足44px，使用同幅度，焦点改2px浅蓝，选中同时加下线|160ms，聚焦2px|MUST|

- VIS-001 SHOULD【适配】系统栈用于中文、英文与数字，字距 normal，缺字用设备回退。金额与正文同级，统计总数用题级，右齐并优先用等宽数字。币种、正负号、小数必须完整，过长先独占行再按分组换行。
- VIS-002 MUST【推导】用线性 sRGB 亮度 (L亮+0.05)/(L暗+0.05) 核对。正文/画布 18.73，辅助/画布 8.44，主键文字/键底 15.83，辅助/面板 7.74，错误/画布 9.74。以不透明色为准，叠图时重新核对。错误用 #FF9999 加原因，成功更新文字和勾，警告写出后果。禁用透明度0.55只作用于不可点内容，原因保持正常对比度。
- VIS-004 SHOULD【适配】普通行无投影，不靠渐变承载文字。图标20×20，2px线，配可读名称。浮层在正文之上，采用系统遮罩。无素材或加载失败时保留名称和可达入口。
- VIS-005 MUST【适配】悬停功能改成常显入口，选中加文字、下线或勾。减少动效时直接切换。加载只锁定相关写入，禁用时拦截事件，失败保留草稿，重试前检查是否已成功。

## D. 响应式布局与微信环境

VIS-003 SHOULD【适配】W 为排除左右遮挡的可用宽，内容与全宽面板 C=min(480,W−48)，边距 (W−C)/2。390−2×24=342。编号预留64，状态最多占 C 的30%，名称不足120则状态移到下一行。表单独占全宽。 固定样本“今日任务”“新建任务”“整理本周记录”。默认字号预计短题一行，长题和连续英文允许增行，页面纵滚。下列为算例，仅官网观察列是网站数据，未推定官网断点。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|24|272|272|24 / 1|44|标题与新建同排|
|375×667|未测|24|327|327|24 / 1|44|标题与新建同排|
|390×844|F 字段342|24|342|342|24 / 1|44|标题与新建同排|
|400×842|未测|24|352|352|24 / 1|44|标题与新建同排|
|430×932|未测|24|382|382|24 / 1|44|标题与新建同排|

MUST【适配】固定热区下限44×44，操作内容可增高。短屏先减装饰、封面和外留白，再把次项后移，主操作可滚达。大字时按钮另起一行、分栏回单列。原生导航按实际可用窗口排，自定义导航实测胶囊与安全区并留返回位。TabBar、底部安全区与键盘只扣实际重叠一次，输入上推后能看到错误与提交。

## E. 页面与组件

【推导】针对已有功能选择下表结构，主任务先出现。未注明时单列左齐，次要内容后置。

|页面与条件|顺序、重心与入口|
|---|---|
|首页 · 进入|初次给简短页题和新建。已有数据紧接状态筛选和工作队列，回访保留当前范围|
|列表 · 查找|状态、数量、按编号排列的行。左齐名称进详情，行尾属性过长移到下一行|
|详情 · 核对|编号和状态、标题、属性、正文、编辑。长历史后置，无记录时隐藏时间线|
|表单 · 写入|左齐标签、标题、描述和已有属性，末尾保存，取消回原队列。不要嵌套第二层表单卡|
|统计 · 汇总|周期切换、待办与完成量、分组明细，数值右齐，去掉介绍区|
|个人 · 配置|身份、工作区、权限和设置纵排。只读项给原因，支持修改时点行进入|
|空态 · 无数据|保留当前过滤条件，清空条件优先于新建，确无记录再引导首项|

**业务迁移**　从“待处理”筛选进入列表，按已有编号定位“修复导出”，点名称进详情，编辑描述后保存。完成后若离开当前筛选就提示并给查看全部入口，原 ID 与路由不变。 保留原路由、权限、校验、接口和数据语义。统计与个人页沿用已有入口，缺少相应能力时省略模块。

### 组件组合与状态【适配，VIS-003 至 VIS-005】

- 主键用 action 与 onAction，居中高≥44，次键用 link 与画布色，高≥44，短动词优先，过长时换行。每个任务只突出一个提交。无权限时附原因，提交中防止重复点击。
- 面板按 C 排标题、值和操作。短文本行移除多余容器，行高≥52，摘要可省至两行并提供展开。无值写“未填写”，无有效 ID 的条目用静态行。分离完成与详情热区，更新失败回滚，已有恢复功能时可撤销。
- 表单标签常显，单行高≥48，多行≥118，水平内距12，聚焦2px。错误紧跟字段，长备注增高。删除用系统确认框显示目标与后果，无目标不弹出，取消回原处。长标题先在详情核对。
- 页内筛选用正文级，选中加标记，过多改换行或选择列表，单项可省。与系统 TabBar 分开。导航只保留返回、短标题和至多一个操作，长题在正文读全。无返回栈时走现有首页。

### WXML 与 WXSS

首页、列表和编辑片段分别放入 .sheet 根节点。仅依赖原生组件，宿主页提供事件。items 含有效 id、title，create 打开新建页，openItem 读取 currentTarget.dataset.id。filters 包含 id、label，filterId 标识选中项，filter 按 data-id 切换队列，item.code 是真实编号，item.status 为状态文字。draft 含 title、note，change 按 data-key 写入 detail.value。focusField 设置 active，blurField 清空。save 校验后设置 busy，失败写入 error，完成后释放锁。使用稳定 id 作为列表键。

```xml
<view class="bar">
  <view class="title grow">今日任务</view>
  <button class="key" hover-class="down" bindtap="create">新建任务</button>
</view>
<view class="filters">
  <button wx:for="{{filters}}" wx:key="id" data-id="{{item.id}}" class="alt {{item.id===filterId?'chosen':''}}" bindtap="filter">{{item.label}}</button>
</view>

<button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}" bindtap="openItem" hover-class="touch">
  <text wx:if="{{item.code}}" class="code">{{item.code}}</text>
  <view class="grow name">{{item.title}}</view>
  <text class="state">{{item.status}}</text>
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
page{background:#08090A}
.sheet{
  --canvas:#08090A;--surface:#141516;--ink:#F7F8F8;--muted:#A3A9B4;--action:#E5E5E6;--onAction:#08090A;--line:#33353A;--link:#B8C1FF;--danger:#FF9999;
  --gutter:24px;--gap:8px;--key:44px;--row:52px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;
  font-size:15px;line-height:24px;color:var(--ink);word-break:break-all
}
.title{font-size:24px;line-height:32px;font-weight:600}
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
.sheet .key{min-width:48px;min-height:calc(var(--key) + 2px);background:var(--action);color:var(--onAction);border-radius:999px;font-weight:600;transition:transform 160ms,background-color 160ms}
.sheet button[disabled]{opacity:.55}
.sheet .touch{background:var(--surface)}
.field{box-sizing:border-box;display:block;width:100%;min-height:48px;padding:0 12px;
  margin:8px 0 var(--gap);color:var(--ink);background:var(--surface);border:1px solid var(--muted);
  border-radius:8px;font-size:16px;line-height:24px}
.note{min-height:118px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .filters{display:flex;flex-wrap:wrap;margin:8px 0}
.sheet .filters .alt{border-radius:0;color:var(--muted);padding:8px}
.sheet .filters .chosen{color:var(--ink);border-bottom:2px solid var(--link)}
.sheet .row{border-bottom:1px solid var(--line);flex-wrap:wrap}
.code{width:64px;font-size:14px;color:var(--muted);font-variant-numeric:tabular-nums}
.row .name{min-width:120px}
.state{max-width:30%;margin-left:auto;font-size:14px;color:var(--muted)}
.sheet .key.down{transform:scale(.97)}
```

MAY 在不支持变量的环境按文件头展开，组件隔离时在组件根重声明。位移不可用时用明暗反馈，保留原热区。示例需绑定宿主数据，微信编译、键盘和真机触摸【未验证】。

**冲突处理**　业务正确与数据完整 → 微信兼容 → 可用性与可访问性 → 布局稳定 → 风格 → 装饰动效。记录规则号、偏离原因、替代方案与复验结果。缩略预览的19px标签增至44热区，实点相邻筛选。低对比轮廓改用2px焦点环，检查键盘与高亮状态。

## F. 验收与 AI 使用说明

默认用一个代表页、当前窗口和同一组数据做新旧对照。去色后人工评审构图、组件关系、阅读顺序和操作路径，解释怎样帮助主任务。重点核对筛选紧接页题，标识列和状态列对齐，亮色只突出新建。仅换色或圆角不能通过。展示后等待方向确认，再扩展页面并检查受影响的操作和跨页一致性，未展开页面标为待确认。

|规则|页面与证据|目标|
|---|---|---|
|VIS-001|首页与列表，节点样式、截图|短题24/32一行，正文15/24|
|VIS-002|编辑页与首页，取样及样式|画布#08090A，主键#E5E5E6配#08090A，正文对比≥4.5|
|VIS-003|首页、详情，测边界框|按 D 计算 C，外距24起，表单组距8|
|VIS-004|编辑与列表，矩形与点击|主键高≥44，行≥52，输入≥48/118，热区双轴≥44|
|VIS-005|编辑与详情，录屏和调用计数|主键过渡160ms 或减动即时，重复点击只写一次，失败可改可重试|

按 D 的固定输入，几何允许±1px，最小值必须满足，颜色按声明匹配，动画允许一帧。完整验收仅明确要求时按公共流程执行五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、请求失败、大字与键盘。标题、金额、错误可完整读到，装饰与重复摘要可省。整页回归只用同业务同环境批准的小程序截图，缺基线时仅保存候选。明确缺陷局部修复并定向复验一次，仍失败或环境不可用则记录停止。

**可复制指令**

> 用这份 Linear 规范重排一个代表页，核对项目路由、权限和数据。让筛选紧接页题，标识列和状态列对齐，亮色只突出新建。在同一窗口用相同数据展示新旧方案与去色对照，说明操作路径和主次关系的变化、偏离与验证证据，等我确认方向再扩展。

官网来源与日期见 C 节。【未验证】其余宽度、未抽样字体、登录态、实际提交、禁用与错误恢复，以及微信端渲染。
