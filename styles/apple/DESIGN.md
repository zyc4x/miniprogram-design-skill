---
name: "Apple 中国官网风格 · 微信小程序"
version: "1.0"
date: "2026-12-19"
reference: "https://www.apple.com.cn/"
theme: light
colors: {canvas: "#FFFFFF", surface: "#F5F5F7", ink: "#1D1D1F", muted: "#626265", action: "#0071E3", link: "#0066CC", line: "#D2D2D7", danger: "#B42318"}
typography:
  family: 'system-ui, -apple-system, "PingFang SC", sans-serif'
  title: {size: 44px, lineHeight: 52px, weight: 600}
  section: {size: 24px, lineHeight: 32px, weight: 600}
  body: {size: 17px, lineHeight: 25px, weight: 400}
spacing: {gutter: 24px, gallery: 20px, actions: 14px, inset: 16px}
radius: {card: 28px, pill: 980px}
layout: {maxWidth: 480px, columns: 1}
components: {buttonHeight: 44px, rowMinHeight: 60px, fieldMinHeight: 48px}
states: {pressedOpacity: 0.78, disabledOpacity: 0.5}
motion: {slide: 300ms}
---

# Apple · 移动端设计系统 1.0

## A. 使用变量

文件头是小程序采用值。颜色按同名 WXSS 变量使用（如 --ink、--action），gutter 对应 --gutter，maxWidth 对应 --max，card 对应 --panel-radius，buttonHeight 对应 --hit。字体使用系统回退，中文正常字距，数字优先等宽数字，金额按列右齐，保留符号和小数。

## B. 设计理念与识别

1. 首屏讲清一个对象。官网用产品图，工具用可读的真实结果或内容预览。删掉标志后仍应看得出主体。没有数据就给出下一步，不用装饰图伪造结果。
2. 区分浏览和聚焦。产品集合以大字左对齐建立起点，单项展示可以居中。仅平级内容使用横向浏览，保留下张卡的边缘和可点击的切换方式。长清单纵向展开。
3. 层级来自字号、明暗和留白。大圆角留给独立展示面，内容行直接放在白底上。避免每个字段加底板、阴影或图标。线性小图标有明确动作。
4. 一组只强调一个实心主按钮，次操作描边或文字链接。高频操作就近出现。取消悬停依赖，按下改变透明度，禁用同时拦截事件。动画只解释位置或状态变化。

## C. 观察记录与适配

H 为 [首页](https://www.apple.com.cn/)，P 为 [iPhone 页](https://www.apple.com.cn/iphone/)。2026-12-19，Chrome 390×844，单位为 CSS px。左栏为实测或明确标注的观察，右栏均为微信适配。

|编号|参考元素和证据|采用值及取舍|
|---|---|---|
|VIS-001|P 首标题 x≈24，48/52.5、600，左齐。H 展示标题 32/36、600 居中，#1D1D1F|SHOULD 短页题 44/52 左齐，为右侧操作留空间。展示数字 36/44，区题 24/32，长题自然折行|
|VIS-002|P .tile 首卡 x≈24、宽约321、高480、圆角28，下一张 x≈366。P 内容区约341|SHOULD 外距24，卡间20，圆角28。按内容定高，工具首页压至294，首屏留出任务行|
|VIS-003|H 及 P 按钮 14/18、400，高36、半径980，内边8×15。H 双按钮间14，底 #0071E3，次按钮 #0066CC 同色描边1|MUST 点击区至少44×44。采用14/20，间14，保留实底白字与透明描边。蓝底白字约4.7:1，深色板使用白色操作文字|
|VIS-004|P 卡容器继承17/25、400。声明含 SF Pro SC、SF Pro Text、PingFang SC，实际字库未验证。卡外层透明，浅灰与黑色展示面为画面观察|SHOULD 正文17/25，行高至少60，辅助灰 #626265。白底、浅灰面与深色面间直接切换，平面无投影，分隔线只作装饰。蓝色渐变仅用于进度图|
|VIS-005|P 可见横向画廊和前进控件。触控时长、错误与禁用状态未实测|适配。手势与点击均可切换，300ms，无自动轮播。错误用文字配深红，成功更新计数与勾选，不能只靠颜色|

## D. 响应式与微信环境

按逻辑 px 计算。C = min(480, 安全可用宽 − 48)，居中。双卡预览首卡宽 C − 20，右侧露出下一张。下表以「今日任务」为例，页题预计一行，双按钮高至少44、横排。只测了一个网页视口，其余为算例。

|窗口|官网内容宽|目标 C|首卡宽|
|---|---|---|---|
|320×568|未测|272|252|
|375×667|未测|327|307|
|390×844|P 约341|342|322|
|400×842|未测|352|332|
|430×932|未测|382|362|

短屏先减装饰间距，允许页面滚动。字号放大时按最长内容增高或改普通纵向块，按钮可换行。原生导航使用实际窗口，自定义导航测量胶囊和安全区，固定底栏与键盘仅扣实际遮挡一次。保留底部安全区，输入随系统上推，确保错误和保存可达。

## E. 迁移到业务【推导】

|页面|阅读顺序与操作|
|---|---|
|首页|短页题 → 核心结果与主操作 → 待处理内容。任务示范用真实完成环和分类两张卡。今日新增从主按钮进入完整表单，统计与个人入口独立可达|
|列表|紧凑页题 → 搜索筛选 → 左齐行。待办可直接完成，完成组折叠可恢复，标题进详情，返回保留筛选|
|详情|标题 → 摘要 → 完整内容 → 编辑。移除横滑与大图，删除需确认|
|表单|按含义分组，标签常显，日期分类独立选择，错误紧随字段。失败留草稿，成功返回来源并刷新|
|统计|左齐周期 → 单个大数或图 → 分类和分母。金额完整，缺数据不绘制趋势|
|个人|身份信息 → 分组设置 → 退出。不使用营销式大面板|
|空状态|简短原因和一个可执行入口。加载锁操作，失败可重试，无权限说明原因|

### 组件组合

展示卡承载一个结果、一句说明、一组动作。数量过多改列表，动态长文放在卡外。列表行将完成控件和详情按钮分开，标题弹性换行，缺值显示未填写。输入框高至少48，多行至少96，内边16，焦点用蓝边。页内标签用文字和选中标记，区别于系统 TabBar。默认原生导航，图标点击区至少44。删除弹窗用系统确认与取消，无目标时禁用。提交中避免重复写入。

以下原生片段分别用于概览、列表与编辑页。页面提供 summary、items、draft、busy、error，go 按 data-page 和 data-id 跳转，change 更新草稿，submit 校验后单次保存。无 CSS 变量时静态展开，进度图不可用时保留文字。

```xml
<view class="feature">
  <view>已完成 {{summary.done}} / {{summary.total}} 项</view>
  <button class="action" data-page="edit" bindtap="go">新建任务</button>
</view>
<button class="row" wx:for="{{items}}" wx:key="id" data-page="detail"
  data-id="{{item.id}}" bindtap="go">{{item.title}}</button>
<form bindsubmit="submit">
  <label for="title">任务标题</label>
  <input id="title" class="field" value="{{draft.title}}" data-key="title" bindinput="change"/>
  <view wx:if="{{error}}">{{error}}</view>
  <button class="action" disabled="{{busy}}" form-type="submit">保存</button>
</form>
```

```css
.feature { padding:24px; border-radius:28px; text-align:center; background:#F5F5F7; }
.action { width:auto; min-height:44px; line-height:20px; padding:12px 16px; border-radius:980px; background:#0071E3; color:white; font-size:14px; }
.row { width:100%; min-height:60px; text-align:left; background:white; font-size:17px; line-height:25px; word-break:break-all; }
.row::after,.action::after { border:0; }
.field { min-height:48px; padding:0 16px; border:1px solid #D2D2D7; }
```

## F. 使用与评审

> 保留接口、权限、数据、路由和校验。提炼主任务后独立决定布局、组件和交互。默认只做一个代表页、一个窗口、同数据对照。去色后检查页题、视觉主体、阅读顺序和操作路径。方向确认后再展开相关页面。明确缺陷局部复验一次，环境不可用标未验证。仅明确要求时做完整验收。

完整验收按公共规则与下表执行。无获批同环境基线只留候选图。

|规则|检查与失败处理|
|---|---|
|VIS-001、002|五档标准样本截图与节点矩形，短题一行，字号、版心和卡宽误差≤1px。检查父级重复边距|
|VIS-003|按钮最短边≥44px，录制点击，误触为零。不足时扩大热区|
|VIS-004|50 个汉字、80 个连续字母和大金额无丢失，长文与大字允许纵向滚动。键盘展开时保存可达，遮挡则调整布局|
|VIS-005|记录滑动、切换、空数据、加载、失败恢复、重复提交和完成恢复。结果与任务数据一致，重复写入为零。异常先查状态来源|

跨页一致性待后续确认。此规范不包含品牌标志、产品素材或系统专属字体。
