---
name: "Gemini 风格 · 微信小程序"
version: "0.1"
date: "2026-12-20"
reference: "https://gemini.google.com/app?hl=zh-CN"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F0F4F9", ink: "#1F1F1F", muted: "#51565C", action: "#9DD2FF", onAction: "#000000", link: "#0B57D0", line: "#C4C7C5", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 32px, lineHeight: 48px, weight: 400}
  body: {size: 17px, lineHeight: 26px, weight: 400}
  item: {size: 16px, lineHeight: 24px, weight: 400}
spacing: {gutter: 16px, space: 16px}
radius: {panel: 32px, pill: 999px}
layout: {maxWidth: 480px, columns: 1}
components: {buttonHeight: 44px, rowMinHeight: 64px, fieldMinHeight: 44px}
states: {pressedOpacity: 0.82, disabledOpacity: 0.5}
motion: {feedback: 120ms}
---

# Gemini · 微信小程序设计草案

## A. 变量与约束

文件头均为【适配】值。颜色对应同名 WXSS 变量，onAction 对应 --on-action。布局用 --gutter、--space、--max、--panel-radius、--hit，分别表示外边距、组距、版心上限、面板圆角、最小触控边长。尺寸为逻辑 px。

MUST 必须满足，SHOULD 默认遵循，偏离时说明，MAY 可选。冲突依次保障业务和数据、微信兼容、可访问性、布局、风格、装饰。记录原规则、原因、替代设计和复验方式。

## B. 风格识别与使用边界【推导 · SHOULD】

1. 空白首页让用户先想清要写什么。一句轻字重短题居中，下方至多一个示例，输入区独立靠下。禁止用多张推荐卡填满留白。
2. 输入是主操作。把文字和提交放到同一圆润容器，两种模式才显示切换。没有附件能力就去掉加号，保持输入起点清楚。
3. 一旦有内容，中心让给最近结果。标题移到左侧并缩小，历史用平铺行。去掉标志后仍有「短提示 → 留白 → 输入」的阅读顺序。

## C. 官网观察与转换

中 [简体中文入口](https://gemini.google.com/app?hl=zh-CN)、英 [英文入口](https://gemini.google.com/app?hl=en)，均为未登录态。 2026-12-20，无头 Chrome，390×844 CSS px，浅色。矩形约到整数，字体为声明值。前两列给出样本，采用值与约束只用于小程序。

|规则|元素与依据|【适配】采用值及理由|等级|
|---|---|---|---|
|VIS-001|【实测】中 h1 居中 160×48，32/48、360，声明 Google Sans Flex。英 32/38、360|中文保留 32/48，改常规 400 避免依赖可变字体。历史与详情页题用 20/28、500。|SHOULD|
|VIS-002|【实测】中输入区 x16、358×64，白底，内距 8×12，半径 9999，黑色 4% 阴影模糊 20。英 358×80、半径 40|单行用 64 高、半径 32、内距 9×12 和 1px 线，保留淡影。多行改 20 圆角并增高，避免文字贴弧边。|SHOULD|
|VIS-003|【实测】中登录 54×44，黑字 #9DD2FF 底。左侧工具 44×44。英登录高 36|借登录配色做浅蓝提交胶囊，黑字。次动作白底，工具图标 20，保留触控面积。|SHOULD|
|VIS-004|【实测】中输入提示 17/26，模式按钮 54×36，选中底层白色。英模式按钮 72×48|输入留 17/26，模式组浅灰蓝底，选中白底加粗。历史标题 16/24，次行 14/20。|SHOULD|
|VIS-005|【推导】由上表按钮与导航尺寸转为触摸操作，动态状态未实测|可点击区至少 44×44，操作常显。按下透明度 0.82，禁用 0.5 并拦截事件，焦点用 link 描边，失败用 danger 与原因，成功更新原位内容。|MUST|
|VIS-006|【推导】从上述手机容器延展到其他宽度|按 D 节单列计算，标题和金额完整，字号放大时优先增高。|MUST|
|VIS-007|【未验证】网站动画时长|按压反馈可过渡 120ms，减少动态效果时即时切换。|MAY|

正文 17/26，中英文常规字距，系统无苹方时回退 sans-serif。连续标识可在任意字符间折行，数字优先等宽数字，金额右齐，保留币种、符号和精度。白底或 surface 上采用 ink 与 muted，浅线仅分组。按钮使用不透明 action 与 onAction，避免文字跨透明图层。按 sRGB 相对亮度计算，默认按钮文字对比度约 13.10∶1，辅助字在 surface 上约 6.71∶1。

## D. 响应式布局【适配 · VIS-006】

固定样本「今日任务」「核对发票」。安全可用宽 W 扣除左右遮挡后，版心 C = min(480, W − 32)，居中，面板宽含边框。390 − 16 × 2 = 358。下表假设左右无遮挡、默认字号。各档均为提示居中，输入与提交并排，长内容换行并纵向滚动。

|窗口|官网观察|左右各|C / 面板|页题 / 行数|控件最小高|
|---|---|---|---|---|---|
|320×568|未测|16|288 / 288|32 / 1|44|
|375×667|未测|16|343 / 343|32 / 1|44|
|390×844|中文输入区 358|16|358 / 358|32 / 1|44|
|400×842|未测|16|368 / 368|32 / 1|44|
|430×932|未测|16|398 / 398|32 / 1|44|

原生导航以实际窗口为准。自定义栏按运行时安全区和胶囊矩形避让，无可靠数据则用原生栏。固定栏、TabBar、安全区与键盘只扣实际遮挡并集，窗口已缩小时避免重复上推。短屏先收留白，再折行工具，保留字号与热区。大字时横组可转纵排，聚焦后滚到字段、错误和提交均可达的位置。

## E. 页面与组件【推导 · SHOULD】

|页面与任务|顺序、密度和操作|
|---|---|
|首页｜快速记录|首次居中短题 → 示例 → 下方输入。已有数据改最近结果在上，回访恢复草稿，收起问候。|
|列表｜找回记录|左齐日期 → 平铺短标题 → 时间。中等密度，点行继续，浏览时可收起输入区。|
|详情｜阅读结果|左齐完整标题 → 描述 → 修改。长文直接铺开，仅可继续输入时保留底部入口。|
|表单｜补充内容|先写核心文本，再展开已有可选字段。提交靠近输入末端，复杂表单改纵向且标签常显。|
|统计｜看变化|周期 → 居中单个结果 → 左齐分项。低密度，切换周期就地更新，缺历史省略比较。|
|个人｜调整偏好|左齐身份 → 逐行设置 → 退出。取消居中问候和底部输入，开关与标签同排。|
|空态｜开始输入|短提示居中，下方一个可编辑示例，点选填入草稿。无匹配时改为清空条件。|

### 任务示例

在首页输入「核对发票」，点添加后把结果放在输入区上方。点历史列表中的该行进入详情，再进入编辑表单补充说明。保存后回到详情，保留历史位置。示例只填入草稿，避免误创建。

### 组合和反馈

- 主区沿用 VIS-002，组间 16px。主次按钮按 VIS-003 并排，长文换行。提交中显示进度并锁定写入，缺权限说明原因。触摸和异常遵守 VIS-005。
- 结果行最小高 64，标题与次行左齐。缺名称显示「未命名」，缺日期显示「未设置」，无有效 ID 时取消跳转并提示刷新。仅装饰摘要可省略，详情展示全文。
- 单行输入高至少 44，多行说明至少 96。标签常显，焦点边线不改变占位。空白提交给出行内提示，校验或请求失败保留草稿并允许重试。取消时有修改才询问是否放弃。
- 导航保留返回与短标题，长标题放正文。页内标签切换当前范围，标明选中项并可横向滚动，系统 TabBar 负责一级页面。线性图标旁保留动作名。
- 删除使用系统确认弹窗，点明对象，取消保留原状态。缺目标禁用删除。仅已有恢复能力时提供撤销。加载时保留布局，失败在原区域重试，避免误报为空。

### 原生示例

首页把表单置于历史行之后，空态用可伸缩留白将其推向可用区域下缘。示例为普通流降级版。items 每项含 id、title、meta，detail 读取 data-id 跳转。change 将输入写入 draft，submit 校验后加 busy 锁，error 为可读错误。原生组件即可。输入框的可见标签放在容器外。

```xml
<view class="page">
<view class="start" wx:if="{{!items.length}}"><text class="title">今日任务</text></view>
  <button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}"
    bindtap="detail" hover-class="pressed" disabled="{{item.id == null}}">
    <view class="name">{{item.title || '未命名'}}</view>
    <view class="meta">{{item.meta || '未设置'}}</view>
  </button>

  <form bindsubmit="submit">
    <label for="task">任务标题</label>
    <view class="entry">
      <input class="field" id="task" value="{{draft}}" bindinput="change" disabled="{{busy}}"/>
      <button class="primary" hover-class="pressed" form-type="submit"
        disabled="{{busy}}" loading="{{busy}}">添加</button>
    </view>
    <view class="error" wx:if="{{error}}">{{error}}</view>
  </form>
</view>
```

```css
.page {
  --gutter:16px; --space:16px; --max:480px; --panel-radius:32px; --hit:44px;
  --canvas:#FFFFFF; --surface:#F0F4F9; --ink:#1F1F1F; --muted:#51565C; --line:#C4C7C5;
  --action:#9DD2FF; --on-action:#000000; --link:#0B57D0; --danger:#B42318;
  width:calc(100% - 32px); max-width:var(--max); margin:0 auto;
  background:var(--canvas);color:var(--ink);font:17px/26px system-ui,-apple-system,"PingFang SC",sans-serif;
  word-break:break-all;
}
.title {font-size:32px;line-height:48px;font-weight:400}
.primary,.row {box-sizing:border-box;display:block;width:auto;margin:0;min-width:44px;min-height:var(--hit);padding:12px 16px;font-size:14px;line-height:20px;border-radius:999px;white-space:normal;word-break:break-all;color:var(--ink);background:white}
.primary::after,.row::after {border:0}
.primary {background:var(--action);color:var(--on-action);font-weight:500}
.row {width:100%;min-height:64px;text-align:left}
.name {font-size:16px;line-height:24px}
.meta {font-size:14px;line-height:20px;color:var(--muted)}
.field {box-sizing:border-box;min-height:44px;border:1px solid var(--line);border-radius:20px;padding:0 12px;font-size:17px}

.error {color:var(--danger)}
.pressed {opacity:.82}
.primary[disabled],.row[disabled] {opacity:.5}
.start {text-align:center;padding:64px 0}
.entry {display:flex;align-items:center;flex-wrap:wrap;padding:9px 12px;border:1px solid var(--line);border-radius:32px;box-shadow:0 0 20px rgba(0,0,0,.04);background:white}
.entry .field {flex:1;min-width:112px;border:0;padding:0 8px}
.entry .primary {margin-left:auto}
.row {padding:10px 0;border-radius:0}
.name {font-weight:400}
```

变量不可用时静态展开，渐变或阴影不可用时保留实底与分隔线。示例展示默认态，焦点可通过 bindfocus 与 bindblur 切换父级边线颜色。接入前核对项目按钮默认宽度及组件隔离。

## F. 评审与 AI 使用

完整验收才执行下表。使用 D 节五档及固定样本，记录页面截图、节点矩形和事件结果。几何与字级允许 ±1px，最小热区不得下浮。整页回归使用同业务、同环境已批准的小程序基线，没有基线只存候选图。

|规则|检查与处置|
|---|---|
|VIS-001、VIS-002、VIS-004|首页与列表核对页题 32/48、面板半径 32、记录行高至少 64、名称 16/24。空时标题居中，输入与提交共框，记录出现后撤掉问候。错位先查默认边距和盒模型。|
|VIS-003、VIS-005|列表和表单检查热区、主色与字色。空输入、连续提交、请求失败再重试，写入不得重复，失败草稿不丢。异常查点击范围和请求锁。|
|VIS-006|七类页面核对 D 表宽度。空数据、50 个汉字、80 个连续字母、−¥12,345,678.90、大字及键盘下无横向溢出或遮挡。异常改纵排并检查安全区。|
|VIS-007|启用动画时检查样式声明 120ms，录屏确认无操作延迟，否则移除过渡。|

人工复核去色后能否辨认 B 节所述层级，检查跨页操作的一致性。官网来源见 C 节。实际字体、精确断点、登录后页面、悬停与提交状态未验证。未运行微信开发者工具或真机，示例和跨页效果待验证。

> 按本文为现有业务设计一个代表页，保留功能、路由、权限、接口和校验。先用当前窗口和同组数据展示新旧对照，去色说明构图、组件、信息优先级和操作路径如何服务主任务。仅换肤不能通过评审。等待方向确认再扩页，未展开页标待确认。之后仅检查受影响的核心路径。明确要求完整验收时再做五档、异常矩阵、真机与回归。明确缺陷局部修复并定向复验一次，仍失败或环境不可用就记录并停止。
