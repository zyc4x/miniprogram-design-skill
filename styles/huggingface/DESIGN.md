---
name: "Hugging Face 风格 · 微信小程序"
version: "0.1"
date: "2026-12-20"
reference: "https://huggingface.co/models"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F9FAFB", ink: "#111827", muted: "#596373", action: "#1F2937", onAction: "#FFFFFF", link: "#1D4ED8", line: "#E5E7EB", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 18px, lineHeight: 28px, weight: 400}
  body: {size: 14px, lineHeight: 20px, weight: 400}
  item: {size: 16px, lineHeight: 24px, weight: 400}
spacing: {gutter: 16px, space: 20px}
radius: {panel: 8px, pill: 999px}
layout: {maxWidth: 480px, columns: 1}
components: {buttonHeight: 44px, rowMinHeight: 64px, fieldMinHeight: 44px}
states: {pressedOpacity: 0.82, disabledOpacity: 0.5}
motion: {feedback: 120ms}
---

# Hugging Face · 微信小程序设计草案

## A. 变量与约束

文件头均为【适配】值。颜色对应同名 WXSS 变量，onAction 对应 --on-action。布局用 --gutter、--space、--max、--panel-radius、--hit，分别表示外边距、组距、版心上限、面板圆角、最小触控边长。尺寸为逻辑 px。

MUST 必须满足，SHOULD 默认遵循，偏离时说明，MAY 可选。冲突依次保障业务和数据、微信兼容、可访问性、布局、风格、装饰。记录原规则、原因、替代设计和复验方式。

## B. 风格识别与使用边界【推导 · SHOULD】

1. 首屏先给用户缩小范围的工具。资源名与总数相邻，搜索占一行，筛选和排序在下一行。少量数据可省筛选，保留名称和来源。
2. 每条资源用一张浅描边小卡，第一行是归属与名称，第二行是可对比的属性。跨卡属性顺序一致，避免大封面打断比较。
3. 详情先解释归属，再列可换行的标签和操作。等宽字只给技术标识。去掉标志后，搜索、紧密标签与两行资源卡仍构成目录。

## C. 官网观察与转换

H [首页](https://huggingface.co/)、M [模型列表](https://huggingface.co/models)、D [模型详情](https://huggingface.co/google-bert/bert-base-uncased)，均为英文。 2026-12-20，无头 Chrome，390×844 CSS px，浅色。矩形约到整数，字体为声明值。前两列给出样本，采用值与约束只用于小程序。

|规则|元素与依据|【适配】采用值及理由|等级|
|---|---|---|---|
|VIS-001|【实测】H 宣传标题 36/40、700。M 页题 18/28、400，声明 Source Sans Pro。D 名称 18/22.5、600，IBM Plex Mono|采用目录页题，详情 18/24、600，技术编号回退 monospace。中文名称用系统字体。|SHOULD|
|VIS-002|【实测】M 首卡 x16、358×62，半径 8，边框 1，浅色横向渐变，黑色 5% 阴影 0 1 2。父级 grid 间隔 20，第二卡 y347，首卡 y265|单列间隔 20，卡片保留淡影，用 #F9FAFB 到白色渐变与 #E5E7EB 边界，内距 8，最小高 64。|SHOULD|
|VIS-003|【实测】M 搜索 358×28、胶囊，筛选 105×30、圆角 8、浅色纵向渐变。D 操作宽 358 高 30|搜索保留胶囊，筛选排序改浅底描边，写入才用深色实底白字，按钮增高便于点按。|SHOULD|
|VIS-004|【实测】M 首卡名称 16/24，次行采样 14/17.5、oklch(0.707 0.022 261.325)。D 首标签高 28、半径 8|次行 14/20、加深为 #596373。只读标签维持 28，可点击标签扩热区，分类小图标 14。|SHOULD|
|VIS-005|【推导】由上表按钮与导航尺寸转为触摸操作，动态状态未实测|可点击区至少 44×44，操作常显。按下透明度 0.82，禁用 0.5 并拦截事件，焦点用 link 描边，失败用 danger 与原因，成功更新原位内容。|MUST|
|VIS-006|【推导】从上述手机容器延展到其他宽度|按 D 节单列计算，标题和金额完整，字号放大时优先增高。|MUST|
|VIS-007|【未验证】网站动画时长|按压反馈可过渡 120ms，减少动态效果时即时切换。|MAY|

正文 14/20，中英文常规字距，系统无苹方时回退 sans-serif。连续标识可在任意字符间折行，数字优先等宽数字，金额右齐，保留币种、符号和精度。白底或 surface 上采用 ink 与 muted，浅线仅分组。按钮使用不透明 action 与 onAction，避免文字跨透明图层。按 sRGB 相对亮度计算，默认按钮文字对比度约 14.68∶1，辅助字在 surface 上约 5.81∶1。

## D. 响应式布局【适配 · VIS-006】

固定样本「今日任务」「核对发票」。安全可用宽 W 扣除左右遮挡后，版心 C = min(480, W − 32)，居中，面板宽含边框。390 − 16 × 2 = 358。下表假设左右无遮挡、默认字号。各档均为搜索独占一行，筛选排序并排，长内容换行并纵向滚动。

|窗口|官网观察|左右各|C / 面板|页题 / 行数|控件最小高|
|---|---|---|---|---|---|
|320×568|未测|16|288 / 288|18 / 1|44|
|375×667|未测|16|343 / 343|18 / 1|44|
|390×844|模型卡 358|16|358 / 358|18 / 1|44|
|400×842|未测|16|368 / 368|18 / 1|44|
|430×932|未测|16|398 / 398|18 / 1|44|

原生导航以实际窗口为准。自定义栏按运行时安全区和胶囊矩形避让，无可靠数据则用原生栏。固定栏、TabBar、安全区与键盘只扣实际遮挡并集，窗口已缩小时避免重复上推。短屏先收留白，再折行工具，保留字号与热区。大字时横组可转纵排，聚焦后滚到字段、错误和提交均可达的位置。

## E. 页面与组件【推导 · SHOULD】

|页面与任务|顺序、密度和操作|
|---|---|
|首页｜发现内容|左齐名称与总数 → 搜索 → 常用分类 → 最近卡片。首次无数据给创建入口，回访恢复查询，省略宣传区。|
|列表｜比较条目|搜索 → 筛选与排序 → 匹配数 → 单列卡。紧凑两行，点整卡进入详情，长名称增高。|
|详情｜确认对象|归属与全名 → 标签 → 编辑等操作 → 说明。左齐展开，窄屏操作纵排，无标签移除整组。|
|表单｜维护条目|名称、归属、分类、说明顺排，已选分类可移除，末尾保存。无分类能力去掉标签行。|
|统计｜比较分类|沿用范围筛选 → 样本总数 → 同口径分类行。数值右齐，点分类回列表，缺分母不显示百分比。|
|个人｜查找自己的内容|身份与数量 → 已有资源分组 → 设置。中密度左齐，空分组隐藏，退出独立。|
|空态｜重新发现|保留搜索词和筛选，结果区左齐说明并给清除条件。库为空时改为新建。|

### 任务示例

从首页进入全部任务，搜索「发票」，筛选财务分类。卡片第一行「财务 / 核对发票」，第二行给出状态和日期。点卡进入详情，点编辑修改日期，保存后返回相同筛选与排序位置。新建沿用这份表单。

### 组合和反馈

- 主区沿用 VIS-002，组间 20px。主次按钮按 VIS-003 并排，长文换行。提交中显示进度并锁定写入，缺权限说明原因。触摸和异常遵守 VIS-005。
- 结果行最小高 64，标题与次行左齐。缺名称显示「未命名」，缺日期显示「未设置」，无有效 ID 时取消跳转并提示刷新。仅装饰摘要可省略，详情展示全文。
- 单行输入高至少 44，多行说明至少 96。标签常显，焦点边线不改变占位。空白提交给出行内提示，校验或请求失败保留草稿并允许重试。取消时有修改才询问是否放弃。
- 导航保留返回与短标题，长标题放正文。页内标签切换当前范围，标明选中项并可横向滚动，系统 TabBar 负责一级页面。线性图标旁保留动作名。
- 删除使用系统确认弹窗，点明对象，取消保留原状态。缺目标禁用删除。仅已有恢复能力时提供撤销。加载时保留布局，失败在原区域重试，避免误报为空。

### 原生示例

search 按输入更新查询，filter、sort 选择范围和顺序。items 为筛选后的完整结果，分页时改用接口总数。items 每项含 id、title、meta，detail 读取 data-id 跳转。change 将输入写入 draft，submit 校验后加 busy 锁，error 为可读错误。原生组件即可。表单与列表分属不同页面，复用 page 样式。

```xml
<view class="page">
<view class="title">今日任务 · {{items.length}}</view>
<input class="field search" aria-label="搜索任务" placeholder="搜索任务" bindinput="search"/>
<view class="tools"><button class="tool" bindtap="filter" hover-class="pressed">筛选</button><button class="tool" bindtap="sort" hover-class="pressed">排序</button></view>
  <button class="row" wx:for="{{items}}" wx:key="id" data-id="{{item.id}}"
    bindtap="detail" hover-class="pressed" disabled="{{item.id == null}}">
    <view class="name">{{item.title || '未命名'}}</view>
    <view class="meta">{{item.meta || '未设置'}}</view>
  </button>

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
  --gutter:16px; --space:20px; --max:480px; --panel-radius:8px; --hit:44px;
  --canvas:#FFFFFF; --surface:#F9FAFB; --ink:#111827; --muted:#596373; --line:#E5E7EB;
  --action:#1F2937; --on-action:#FFFFFF; --link:#1D4ED8; --danger:#B42318;
  width:calc(100% - 32px); max-width:var(--max); margin:0 auto;
  background:var(--canvas);color:var(--ink);font:14px/20px system-ui,-apple-system,"PingFang SC",sans-serif;
  word-break:break-all;
}
.title {font-size:18px;line-height:28px;font-weight:400}
.primary,.row,.tool {box-sizing:border-box;display:block;width:auto;margin:0;min-width:44px;min-height:var(--hit);padding:12px 16px;font-size:14px;line-height:20px;border-radius:8px;white-space:normal;word-break:break-all;color:var(--ink);background:white}
.primary::after,.row::after,.tool::after {border:0}
.primary {background:var(--action);color:var(--on-action);font-weight:500}
.row {width:100%;min-height:64px;text-align:left}
.name {font-size:16px;line-height:24px}
.meta {font-size:14px;line-height:20px;color:var(--muted)}
.field {box-sizing:border-box;min-height:44px;border:1px solid var(--line);border-radius:8px;padding:0 12px;font-size:14px}
.entry .primary {margin-top:var(--space)}
.error {color:var(--danger)}
.pressed {opacity:.82}
.primary[disabled],.row[disabled] {opacity:.5}
.search {border-radius:999px;margin:12px 0}
.tools {display:flex;flex-wrap:wrap}
.tool {border:1px solid var(--line);background:var(--surface);margin-right:12px}
.row {border:1px solid var(--line);background:linear-gradient(90deg,var(--surface),white 50%);box-shadow:0 1px 2px rgba(0,0,0,.05);margin-top:20px;padding:8px}
.name {font-weight:400}
```

变量不可用时静态展开，渐变或阴影不可用时保留实底与分隔线。示例展示默认态，焦点可通过 bindfocus 与 bindblur 切换父级边线颜色。接入前核对项目按钮默认宽度及组件隔离。

## F. 评审与 AI 使用

完整验收才执行下表。使用 D 节五档及固定样本，记录页面截图、节点矩形和事件结果。几何与字级允许 ±1px，最小热区不得下浮。整页回归使用同业务、同环境已批准的小程序基线，没有基线只存候选图。

|规则|检查与处置|
|---|---|
|VIS-001、VIS-002、VIS-004|首页与列表核对页题 18/28、面板半径 8、记录行高至少 64、名称 16/24。搜索全宽，筛选排序同排，独立卡片相距 20。错位先查默认边距和盒模型。|
|VIS-003、VIS-005|列表和表单检查热区、主色与字色。空输入、连续提交、请求失败再重试，写入不得重复，失败草稿不丢。异常查点击范围和请求锁。|
|VIS-006|七类页面核对 D 表宽度。空数据、50 个汉字、80 个连续字母、−¥12,345,678.90、大字及键盘下无横向溢出或遮挡。异常改纵排并检查安全区。|
|VIS-007|启用动画时检查样式声明 120ms，录屏确认无操作延迟，否则移除过渡。|

人工复核去色后能否辨认 B 节所述层级，检查跨页操作的一致性。官网来源见 C 节。实际字体、精确断点、登录后页面、悬停与提交状态未验证。未运行微信开发者工具或真机，示例和跨页效果待验证。

> 按本文为现有业务设计一个代表页，保留功能、路由、权限、接口和校验。先用当前窗口和同组数据展示新旧对照，去色说明构图、组件、信息优先级和操作路径如何服务主任务。仅换肤不能通过评审。等待方向确认再扩页，未展开页标待确认。之后仅检查受影响的核心路径。明确要求完整验收时再做五档、异常矩阵、真机与回归。明确缺陷局部修复并定向复验一次，仍失败或环境不可用就记录并停止。
