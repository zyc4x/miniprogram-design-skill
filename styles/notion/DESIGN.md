---
name: "Notion"
description: "文档阅读、项目笔记与分级任务清单"
version: "1.0"
reference: "https://www.notion.com/zh-cn"
date: "2026-12-21"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F6F5F4", ink: "#0D0D0D", muted: "#62605D", action: "#000000", onAction: "#FFFFFF", line: "#DFDCD9", link: "#005BAB", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 26px, lineHeight: 32px, weight: 700}
  body: {size: 16px, lineHeight: 24px, weight: 400}
  meta: {size: 14px, lineHeight: 20px, weight: 400}
spacing: {gutter: 24px, gap: 10px, inset: 12px}
radius: {card: 8px, button: 999px, field: 5px}
layout: {maxWidth: 480px, columns: 1}
components: {hit: 44px, buttonHeight: 44px, rowMinHeight: 48px, fieldMinHeight: 48px, textareaMinHeight: 96px}
states: {disabledOpacity: 0.55, focusWidth: 2px, pressedClass: down}
motion: {press: 200ms}
---

# Notion · 原生微信小程序设计规范

## A. 变量映射

【适配】文件头只含小程序采用值，单位为逻辑 px。颜色按同名 WXSS 变量引用，gutter、gap、buttonHeight、rowMinHeight 分别映射为 --gutter、--gap、--key、--row。其余见 E 节展开值。MUST 必须满足，SHOULD 默认采用且偏离需说明，MAY 可选。C 节规则编号同样适用于后文。

## B. 风格识别与边界

【推导】适合文档阅读、项目笔记与分级任务清单。移除品牌资产后，检查页题、小节、行首勾选形成三级阅读顺序。

1. SHOULD 用段落和缩进建立结构。文档从路径、页题到小节逐层展开，清单只缩进一级。避免给每行加阴影和独立底板。
2. SHOULD 初访可借首页的居中双键帮助选择起点，进入工作区后改用文档左边线。回访先显示上次小节，省略宣传区。
3. SHOULD 浅暖灰只给搜索、引用和可编辑的局部区域。链接在正文中有下划线，纯文字页面也能找到下一步。

## C. 实测与转换

[H · 首页](https://www.notion.com/zh-cn) · [L · 列表](https://www.notion.com/zh-cn/templates) · [D · 详情](https://www.notion.com/zh-cn/help/create-your-first-page) · [E · 对照](https://www.notion.com/help/create-your-first-page) · [F · 表单](https://www.notion.com/zh-cn/contact-sales)

2026-12-21，macOS Chrome 159.0.8154.113，390×844 CSS px，系统浅色偏好，页面以浅色为主。H、D 为窄窗口，L、E、F 为手机模式。依次为中文首页、模板市集、中文与英文帮助页、中文联系表单。未访问登录后的编辑器。 等待字体与主内容后取可见节点计算样式、父级布局与边界矩形，坐标取整，截图辅助判断。实际字体只针对抽样节点。状态由 Chrome 强制 CSS 伪类观察，未执行写操作。字号/行高单位 px。

|编号|元素|页面与视口|官网值|来源|转换理由|小程序采用值|等级|
|---|---|---|---|---|---|---|---|
|VIS-001|排版|D/E/H 390×844|D/E 标题26/32、700、字距−0.625，D 节题22/28，正文16/24。声明 NotionInter，中文标题实际 PingFang SC。H 居中标题40/40、600|【实测】|【适配】优先采用文档层级，中文取消负字距，避免营销大字挤掉首段|26/32、700，正文16/24|SHOULD|
|VIS-002|色彩|D/H 390×844|D 白底上标题黑95%、正文黑约90%，搜索 #F6F5F4，导航键 #0075DE。H 黑白双键配暖灰|【实测】|【适配】标题合成为 #0D0D0D，正文统一同色，蓝色加深用于可跳转的字|#0D0D0D 字，#000000 键底|MUST|
|VIS-003|空间|D/E/L 390×844|D/E x24 宽342。D 节题 y863 高28，首段 y901，列表段落 x44。L 模板组题18/28|【实测】|【适配】节题后10，子项缩进20，二级以下改路径面包屑|边距24，组距10|SHOULD|
|VIS-004|形状与控件|H/D/F 390×844|H 两键高44、圆角约9999，flex gap 与实距均4。D 搜索342×52角200。F 邮箱外框358×42角5|【实测】|【适配】保留胶囊操作与小圆角输入，表单增高，多按钮间距扩至8|主键≥44，键角999，面板角8|MUST|
|VIS-005|交互|H/D 390×844|H 主键强制悬停黑75%、按下88%，过渡200ms。D 焦点轮廓2px蓝色|【实测】|【适配】实底键按下切 #1F1F1F，焦点环同时用于表单|200ms，聚焦2px|MUST|

- VIS-001 SHOULD【适配】系统栈用于中文、英文与数字，字距 normal，缺字用设备回退。金额与正文同级，统计总数用题级，右齐并优先用等宽数字。币种、正负号、小数必须完整，过长先独占行再按分组换行。
- VIS-002 MUST【推导】用线性 sRGB 亮度 (L亮+0.05)/(L暗+0.05) 核对。正文/画布 19.44，辅助/画布 6.27，主键文字/键底 21.00，辅助/面板 5.76，错误/画布 6.57。以不透明色为准，叠图时重新核对。错误用 #B42318 加原因，成功更新文字和勾，警告写出后果。禁用透明度0.55只作用于不可点内容，原因保持正常对比度。
- VIS-004 SHOULD【适配】普通行无投影，不靠渐变承载文字。图标20×20，2px线，配可读名称。浮层在正文之上，采用系统遮罩。无素材或加载失败时保留名称和可达入口。
- VIS-005 MUST【适配】悬停功能改成常显入口，选中加文字、下线或勾。减少动效时直接切换。加载只锁定相关写入，禁用时拦截事件，失败保留草稿，重试前检查是否已成功。

## D. 响应式布局与微信环境

VIS-003 SHOULD【适配】W 为排除左右遮挡的可用宽，内容与全宽面板 C=min(480,W−48)，边距 (W−C)/2。390−2×24=342。如果节题与操作所需宽度超过 C，移操作到下一行，取消额外缩进。 固定样本“今日任务”“新建任务”“整理本周记录”。默认字号预计短题一行，长题和连续英文允许增行，页面纵滚。下列为算例，仅官网观察列是网站数据，未推定官网断点。

|窗口|官网观察|单侧边距|内容宽|面板宽|标题/行|主键最小高|入口|
|---|---|---:|---:|---:|---|---:|---|
|320×568|未测|24|272|272|26 / 1|44|节题与新建同排|
|375×667|未测|24|327|327|26 / 1|44|节题与新建同排|
|390×844|D 文章342|24|342|342|26 / 1|44|节题与新建同排|
|400×842|未测|24|352|352|26 / 1|44|节题与新建同排|
|430×932|未测|24|382|382|26 / 1|44|节题与新建同排|

MUST【适配】固定热区下限44×44，操作内容可增高。短屏先减装饰、封面和外留白，再把次项后移，主操作可滚达。大字时按钮另起一行、分栏回单列。原生导航按实际可用窗口排，自定义导航实测胶囊与安全区并留返回位。TabBar、底部安全区与键盘只扣实际重叠一次，输入上推后能看到错误与提交。

## E. 页面与组件

【推导】针对已有功能选择下表结构，主任务先出现。未注明时单列左齐，次要内容后置。

|页面与条件|顺序、重心与入口|
|---|---|
|首页 · 进入|初访给空白创建和已有模板入口。已有记录从页题、范围、章节开始，回访恢复上次小节|
|列表 · 查找|章节左齐，行首独立勾选，标题进详情。备注只露首行，已完成组可折叠|
|详情 · 核对|路径、标题、属性、全文顺排，编辑紧跟标题。目录只在多节时出现|
|表单 · 写入|标题输入排在正文前，备注自动增高，错误贴字段，末尾保存。省略预览卡|
|统计 · 汇总|周期作为节题，汇总为一句话，分类用右齐数值行，无分母不显示百分比|
|个人 · 配置|姓名和工作区在上，设置按小节列出，点行修改，不放封面|
|空态 · 无数据|留空白页题和明确的首条记录入口，搜索无结果保留搜索词|

**业务迁移**　在“本周记录”小节点全部，列表点“整理访谈”进入正文，编辑笔记后保存并返回原段。行首完成按钮独立更新状态，可再次点击恢复。无模板能力时只保留新建。 保留原路由、权限、校验、接口和数据语义。统计与个人页沿用已有入口，缺少相应能力时省略模块。

### 组件组合与状态【适配，VIS-003 至 VIS-005】

- 主键用 action 与 onAction，居中高≥44，次键用 link 与画布色，高≥44，短动词优先，过长时换行。每个任务只突出一个提交。无权限时附原因，提交中防止重复点击。
- 面板按 C 排标题、值和操作。短文本行移除多余容器，行高≥48，摘要可省至两行并提供展开。无值写“未填写”，无有效 ID 的条目用静态行。分离完成与详情热区，更新失败回滚，已有恢复功能时可撤销。
- 表单标签常显，单行高≥48，多行≥96，水平内距12，聚焦2px。错误紧跟字段，长备注增高。删除用系统确认框显示目标与后果，无目标不弹出，取消回原处。长标题先在详情核对。
- 页内筛选用正文级，选中加标记，过多改换行或选择列表，单项可省。与系统 TabBar 分开。导航只保留返回、短标题和至多一个操作，长题在正文读全。无返回栈时走现有首页。

### WXML 与 WXSS

首页、列表和编辑片段分别放入 .sheet 根节点。仅依赖原生组件，宿主页提供事件。items 含有效 id、title，create 打开新建页，openItem 读取 currentTarget.dataset.id。list 进入完整清单，section 为小节名，toggle 依据 data-id 切换 item.done，pending 表示单行写入中。正文可展开读全。draft 含 title、note，change 按 data-key 写入 detail.value。focusField 设置 active，blurField 清空。save 校验后设置 busy，失败写入 error，完成后释放锁。使用稳定 id 作为列表键。

```xml
<view class="title">今日任务</view>
<view class="bar chapter">
  <button class="section grow" bindtap="list">{{section || '本周记录'}}</button>
  <button class="key" hover-class="down" bindtap="create">新建任务</button>
</view>

<view class="row" wx:for="{{items}}" wx:key="id">
  <button class="tick" data-id="{{item.id}}" bindtap="toggle" disabled="{{item.pending}}" aria-label="{{item.done?'恢复任务':'完成任务'}}">{{item.done?'☑':'☐'}}</button>
  <button class="entry grow" data-id="{{item.id}}" bindtap="openItem" hover-class="touch">{{item.title}}</button>
</view>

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
  --canvas:#FFFFFF;--surface:#F6F5F4;--ink:#0D0D0D;--muted:#62605D;--action:#000000;--onAction:#FFFFFF;--line:#DFDCD9;--link:#005BAB;--danger:#B42318;
  --gutter:24px;--gap:10px;--key:44px;--row:48px;
  width:calc(100% - var(--gutter) - var(--gutter));max-width:480px;margin:0 auto;
  font-family:system-ui,-apple-system,"PingFang SC",sans-serif;
  font-size:16px;line-height:24px;color:var(--ink);word-break:break-all
}
.title{font-size:26px;line-height:32px;font-weight:700}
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
.sheet .key{min-width:48px;min-height:var(--key);background:var(--action);color:var(--onAction);border-radius:999px;font-weight:600;transition:transform 200ms,background-color 200ms}
.sheet button[disabled]{opacity:.55}
.sheet .touch{background:var(--surface)}
.field{box-sizing:border-box;display:block;width:100%;min-height:48px;padding:0 12px;
  margin:8px 0 var(--gap);color:var(--ink);background:var(--surface);border:1px solid var(--muted);
  border-radius:5px;font-size:16px;line-height:24px}
.note{min-height:96px;padding:12px}
.focus{box-shadow:0 0 0 2px var(--link)}
.error{color:var(--danger)}
.sheet .chapter{margin-top:28px;margin-bottom:10px;flex-wrap:wrap}
.sheet .chapter .section{font-size:22px;line-height:28px;font-weight:700;text-align:left;min-width:120px}
.sheet .tick{width:44px;font-size:20px;flex:none}
.sheet .entry{text-align:left;display:flex;align-items:center}
.sheet .key.down{background:#1f1f1f}
.sheet .row{padding:0}
.sheet .note{background:var(--surface)}
```

MAY 在不支持变量的环境按文件头展开，组件隔离时在组件根重声明。位移不可用时用明暗反馈，保留原热区。示例需绑定宿主数据，微信编译、键盘和真机触摸【未验证】。

**冲突处理**　业务正确与数据完整 → 微信兼容 → 可用性与可访问性 → 布局稳定 → 风格 → 装饰动效。记录规则号、偏离原因、替代方案与复验结果。长路径只显示父级和当前标题，核对返回路径。可点击的勾选框扩到44方，检查点击标题不会切换状态。

## F. 验收与 AI 使用说明

默认用一个代表页、当前窗口和同一组数据做新旧对照。去色后人工评审构图、组件关系、阅读顺序和操作路径，解释怎样帮助主任务。重点核对页题、小节、行首勾选形成三级阅读顺序。仅换色或圆角不能通过。展示后等待方向确认，再扩展页面并检查受影响的操作和跨页一致性，未展开页面标为待确认。

|规则|页面与证据|目标|
|---|---|---|
|VIS-001|首页与列表，节点样式、截图|短题26/32一行，正文16/24|
|VIS-002|编辑页与首页，取样及样式|画布#FFFFFF，主键#000000配#FFFFFF，正文对比≥4.5|
|VIS-003|首页、详情，测边界框|按 D 计算 C，外距24起，表单组距10|
|VIS-004|编辑与列表，矩形与点击|主键高≥44，行≥48，输入≥48/96，热区双轴≥44|
|VIS-005|编辑与详情，录屏和调用计数|主键过渡200ms 或减动即时，重复点击只写一次，失败可改可重试|

按 D 的固定输入，几何允许±1px，最小值必须满足，颜色按声明匹配，动画允许一帧。完整验收仅明确要求时按公共流程执行五档、异常矩阵、真机与回归。单独使用时追加空数组、标题重复20次、连续80个 W、¥12,345,678.90、加载、请求失败、大字与键盘。标题、金额、错误可完整读到，装饰与重复摘要可省。整页回归只用同业务同环境批准的小程序截图，缺基线时仅保存候选。明确缺陷局部修复并定向复验一次，仍失败或环境不可用则记录停止。

**可复制指令**

> 用这份 Notion 规范重排一个代表页，核对项目路由、权限和数据。让页题、小节、行首勾选形成三级阅读顺序。在同一窗口用相同数据展示新旧方案与去色对照，说明操作路径和主次关系的变化、偏离与验证证据，等我确认方向再扩展。

官网来源与日期见 C 节。【未验证】其余宽度、未抽样字体、登录态、实际提交、禁用与错误恢复，以及微信端渲染。
