---
name: "GitHub 风格 · 微信小程序"
version: "0.1"
date: "2026-12-20"
reference: "https://github.com/primer/react/issues"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F6F8FA", ink: "#1F2328", muted: "#59636E", action: "#1A7F37", onAction: "#FFFFFF", link: "#0969DA", line: "#D1D9E0", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 20px, lineHeight: 30px, weight: 600}
  body: {size: 14px, lineHeight: 21px, weight: 400}
  item: {size: 16px, lineHeight: 24px, weight: 500}
spacing: {gutter: 16px, space: 12px}
radius: {panel: 6px, pill: 999px}
layout: {maxWidth: 480px, columns: 1}
components: {buttonHeight: 44px, rowMinHeight: 60px, fieldMinHeight: 44px}
states: {pressedOpacity: 0.82, disabledOpacity: 0.5}
motion: {feedback: 120ms}
---

# GitHub · 微信小程序设计草案

## A. 变量与约束

文件头均为【适配】值。颜色对应同名 WXSS 变量，onAction 对应 --on-action。布局用 --gutter、--space、--max、--panel-radius、--hit，分别表示外边距、组距、版心上限、面板圆角、最小触控边长。尺寸为逻辑 px。

MUST 必须满足，SHOULD 默认遵循，偏离时说明，MAY 可选。冲突依次保障业务和数据、微信兼容、可访问性、布局、风格、装饰。记录原规则、原因、替代设计和复验方式。

## B. 风格识别与使用边界【推导 · SHOULD】

1. 首页和列表把项目名、新建、筛选放到第一组，数据紧跟其后。新建与页题共行，详情页换成编辑，避免头图把第一条记录挤走。
2. 一组记录共用浅灰表头和一道外框。行内先读标题，再读编号、状态和时间。只有计数和短标签用胶囊，长说明放入详情。
3. 绿底只给当前提交动作，蓝字用于跳转。用字重和下划线表示当前范围。即使移除标志和颜色，表头计数、连续行与紧凑工具条仍能识别。

## C. 官网观察与转换

H [首页](https://github.com/)、R [仓库](https://github.com/primer/react)、I [议题列表](https://github.com/primer/react/issues)，均为英文。 2026-12-20，无头 Chrome，390×844 CSS px，浅色。矩形约到整数，字体为声明值。前两列给出样本，采用值与约束只用于小程序。

|规则|元素与依据|【适配】采用值及理由|等级|
|---|---|---|---|
|VIS-001|【实测】I 页题 20/30、600，x≈25。R 仓库名 14/24、600，声明 Mona Sans VF|保留页题，项目路径缩为正文，记录标题 16/24、500。|SHOULD|
|VIS-002|【实测】I 搜索框 x24、342×32，白底，边线 #D1D9E0，圆角 6。表头 #F6F8FA、内距 8，无阴影|左右改 16 以容纳中文，表头与行共用半径 6 的框，行内距 12，分隔线 1，无渐变或阴影。|SHOULD|
|VIS-003|【实测】I 新建 93×32，14/21、500，白字 #1F883D 底，圆角 6。H 注册底 #08872B|沿用工具页按钮形状，绿底加深至 #1A7F37 提高白字对比。次按钮浅灰描边。|SHOULD|
|VIS-004|【实测】R 导航项高 32，计数高 18、12/12、600，底 rgba(129,139,152,.12)。I 记录标题 16/24、500，#1F2328|计数改实底浅灰，标签 12/18。按钮与计数共用热区，行标题和说明左边对齐。|SHOULD|
|VIS-005|【推导】由上表按钮与导航尺寸转为触摸操作，动态状态未实测|可点击区至少 44×44，操作常显。按下透明度 0.82，禁用 0.5 并拦截事件，焦点用 link 描边，失败用 danger 与原因，成功更新原位内容。|MUST|
|VIS-006|【推导】从上述手机容器延展到其他宽度|按 D 节单列计算，标题和金额完整，字号放大时优先增高。|MUST|
|VIS-007|【未验证】网站动画时长|按压反馈可过渡 120ms，减少动态效果时即时切换。|MAY|

正文 14/21，中英文常规字距，系统无苹方时回退 sans-serif。连续标识可在任意字符间折行，数字优先等宽数字，金额右齐，保留币种、符号和精度。白底或 surface 上采用 ink 与 muted，浅线仅分组。按钮使用不透明 action 与 onAction，避免文字跨透明图层。按 sRGB 相对亮度计算，默认按钮文字对比度约 5.08∶1，辅助字在 surface 上约 5.74∶1。

## D. 响应式布局【适配 · VIS-006】

固定样本「今日任务」「核对发票」。安全可用宽 W 扣除左右遮挡后，版心 C = min(480, W − 32)，居中，面板宽含边框。390 − 16 × 2 = 358。下表假设左右无遮挡、默认字号。各档均为标题与新建并排，状态分组在下，长内容换行并纵向滚动。

|窗口|官网观察|左右各|C / 面板|页题 / 行数|控件最小高|
|---|---|---|---|---|---|
|320×568|未测|16|288 / 288|20 / 1|44|
|375×667|未测|16|343 / 343|20 / 1|44|
|390×844|Issues 搜索框 342|16|358 / 358|20 / 1|44|
|400×842|未测|16|368 / 368|20 / 1|44|
|430×932|未测|16|398 / 398|20 / 1|44|

原生导航以实际窗口为准。自定义栏按运行时安全区和胶囊矩形避让，无可靠数据则用原生栏。固定栏、TabBar、安全区与键盘只扣实际遮挡并集，窗口已缩小时避免重复上推。短屏先收留白，再折行工具，保留字号与热区。大字时横组可转纵排，聚焦后滚到字段、错误和提交均可达的位置。

## E. 页面与组件【推导 · SHOULD】

|页面与任务|顺序、密度和操作|
|---|---|
|首页｜跟进项目|左齐项目名与新建 → 状态计数 → 最近记录。首次只留新建，回访恢复上次范围，省略介绍。|
|列表｜批量浏览|搜索 → 灰表头与状态计数 → 连续行。高密度，点标题看详情，长标签移到下一行。|
|详情｜判断进度|编号和状态 → 完整标题 → 说明与历史。编辑紧邻标题，无历史去掉时间线。|
|表单｜创建或修改|标题 → 说明 → 分类 → 底部绿色保存。标签在框外，取消用次按钮。|
|统计｜对比状态|周期筛选 → 总量 → 各状态计数表。名称左齐数字右齐，无趋势数据省略图。|
|个人｜管理设置|身份 → 分组权限行 → 退出。紧凑左齐，无权限时展示只读说明。|
|空态｜区分无记录与无匹配|保留表头，框内居中给出新建或清除筛选，只留一个动作。|

### 任务示例

从项目首页点「新建」，填写「核对发票」并保存。沿用议题的状态计数，让新任务出现在待办组，点行进入详情修改。返回按原筛选刷新计数，任务离开当前范围时提示去向。

### 组合和反馈

- 主区沿用 VIS-002，组间 12px。主次按钮按 VIS-003 并排，长文换行。提交中显示进度并锁定写入，缺权限说明原因。触摸和异常遵守 VIS-005。
- 结果行最小高 60，标题与次行左齐。缺名称显示「未命名」，缺日期显示「未设置」，无有效 ID 时取消跳转并提示刷新。仅装饰摘要可省略，详情展示全文。
- 单行输入高至少 44，多行说明至少 96。标签常显，焦点边线不改变占位。空白提交给出行内提示，校验或请求失败保留草稿并允许重试。取消时有修改才询问是否放弃。
- 导航保留返回与短标题，长标题放正文。页内标签切换当前范围，标明选中项并可横向滚动，系统 TabBar 负责一级页面。线性图标旁保留动作名。
- 删除使用系统确认弹窗，点明对象，取消保留原状态。缺目标禁用删除。仅已有恢复能力时提供撤销。加载时保留布局，失败在原区域重试，避免误报为空。

### 原生示例

create 打开新建页，items 为当前待办全集。items 每项含 id、title、meta，detail 读取 data-id 跳转。change 将输入写入 draft，submit 校验后加 busy 锁，error 为可读错误。原生组件即可。表单与列表分属不同页面，复用 page 样式。

```xml
<view class="page">
<view class="bar"><text class="title">今日任务</text><button class="primary" hover-class="pressed" bindtap="create">新建</button></view>
<view class="panel">
  <view class="head">待办 · {{items.length}}</view>
  <button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}"
    bindtap="detail" hover-class="pressed" disabled="{{item.id == null}}">
    <view class="name">{{item.title || '未命名'}}</view>
    <view class="meta">{{item.meta || '未设置'}}</view>
  </button>
</view>
</view>
<!-- 编辑页 -->
<view class="page">
  <form bindsubmit="submit">
    <label for="task">任务标题</label>
    <view class="entry">
      <input class="field" id="task" value="{{draft}}" bindinput="change" disabled="{{busy}}"/>
      <button class="primary" hover-class="pressed" form-type="submit"
        disabled="{{busy}}" loading="{{busy}}">保存</button>
    </view>
    <view class="error" wx:if="{{error}}">{{error}}</view>
  </form>
</view>
```

```css
.page {
  --gutter:16px; --space:12px; --max:480px; --panel-radius:6px; --hit:44px;
  --canvas:#FFFFFF; --surface:#F6F8FA; --ink:#1F2328; --muted:#59636E; --line:#D1D9E0;
  --action:#1A7F37; --on-action:#FFFFFF; --link:#0969DA; --danger:#B42318;
  width:calc(100% - 32px); max-width:var(--max); margin:0 auto;
  background:var(--canvas);color:var(--ink);font:14px/21px system-ui,-apple-system,"PingFang SC",sans-serif;
  word-break:break-all;
}
.title {font-size:20px;line-height:30px;font-weight:600}
.primary,.row {box-sizing:border-box;display:block;width:auto;margin:0;min-width:44px;min-height:var(--hit);padding:12px 16px;font-size:14px;line-height:20px;border-radius:6px;white-space:normal;word-break:break-all;color:var(--ink);background:white}
.primary::after,.row::after {border:0}
.primary {background:var(--action);color:var(--on-action);font-weight:500}
.row {width:100%;min-height:60px;text-align:left}
.name {font-size:16px;line-height:24px}
.meta {font-size:14px;line-height:20px;color:var(--muted)}
.field {box-sizing:border-box;min-height:44px;border:1px solid var(--line);border-radius:6px;padding:0 12px;font-size:14px}
.entry .primary {margin-top:var(--space)}
.error {color:var(--danger)}
.pressed {opacity:.82}
.primary[disabled],.row[disabled] {opacity:.5}
.bar {display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;margin-bottom:12px}
.panel {border:1px solid var(--line);border-radius:6px}
.head {background:var(--surface);padding:12px;border-radius:6px 6px 0 0}
.row {border-top:1px solid var(--line);border-radius:0;padding:8px 12px}
.name {font-weight:500}
```

变量不可用时静态展开，渐变或阴影不可用时保留实底与分隔线。示例展示默认态，焦点可通过 bindfocus 与 bindblur 切换父级边线颜色。接入前核对项目按钮默认宽度及组件隔离。

## F. 评审与 AI 使用

完整验收才执行下表。使用 D 节五档及固定样本，记录页面截图、节点矩形和事件结果。几何与字级允许 ±1px，最小热区不得下浮。整页回归使用同业务、同环境已批准的小程序基线，没有基线只存候选图。

|规则|检查与处置|
|---|---|
|VIS-001、VIS-002、VIS-004|首页与列表核对页题 20/30、面板半径 6、记录行高至少 60、名称 16/24。标题与新建共行，表头下连续行，共用外框。错位先查默认边距和盒模型。|
|VIS-003、VIS-005|列表和表单检查热区、主色与字色。空输入、连续提交、请求失败再重试，写入不得重复，失败草稿不丢。异常查点击范围和请求锁。|
|VIS-006|七类页面核对 D 表宽度。空数据、50 个汉字、80 个连续字母、−¥12,345,678.90、大字及键盘下无横向溢出或遮挡。异常改纵排并检查安全区。|
|VIS-007|启用动画时检查样式声明 120ms，录屏确认无操作延迟，否则移除过渡。|

人工复核去色后能否辨认 B 节所述层级，检查跨页操作的一致性。官网来源见 C 节。实际字体、精确断点、登录后页面、悬停与提交状态未验证。未运行微信开发者工具或真机，示例和跨页效果待验证。

> 按本文为现有业务设计一个代表页，保留功能、路由、权限、接口和校验。先用当前窗口和同组数据展示新旧对照，去色说明构图、组件、信息优先级和操作路径如何服务主任务。仅换肤不能通过评审。等待方向确认再扩页，未展开页标待确认。之后仅检查受影响的核心路径。明确要求完整验收时再做五档、异常矩阵、真机与回归。明确缺陷局部修复并定向复验一次，仍失败或环境不可用就记录并停止。
