---
name: "DeepSeek 风格 · 原生微信小程序"
version: "2.0"
reference: "https://www.deepseek.com/"
date: "2026-12-19"
language: "zh-CN"
platform: "WeChat Mini Program"
theme: light
colors:
  canvas: "#F9F8F8"
  sky: "#DCE7F6"
  surface: "#EDF3FA"
  paper: "#FFFFFF"
  heading: "#152443"
  ink: "#1E232C"
  muted: "#48566B"
  accent: "#4176E6"
  action: "#305EC0"
  selected: "#DFE9FD"
  edge: "#BBC9DE"
  danger: "#A32B37"
  success: "#176748"
typography:
  family: 'system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif'
  display: {size: 38px, lineHeight: 59px, weight: 400, tracking: 7.6px}
  compact: {size: 32px, lineHeight: 48px, weight: 400, tracking: 4px}
  title: {size: 24px, lineHeight: 34px, weight: 500, tracking: 0px}
  body: {size: 16px, lineHeight: 24px, weight: 400, tracking: 0px}
  reading: {size: 16px, lineHeight: 29px, weight: 400, tracking: 0px}
  meta: {size: 14px, lineHeight: 21px, weight: 400, tracking: 0px}
  action: {size: 15px, lineHeight: 22px, weight: 500, tracking: 0px}
  amount: {size: 24px, lineHeight: 34px, weight: 500, tracking: 0px}
spacing: {small: 8px, inset: 12px, stack: 16px, section: 24px, hero: 40px}
radius: {panel: 24px, pill: 100px, field: 12px}
layout: {gutter: 24px, compactBelow: 360px, maxWidth: 480px, columns: 1}
components:
  panel: {minHeight: 138px, border: 2px, shadow: none}
  button: {minHeight: 44px, border: 1px}
  icon: {size: 16px, hit: 44px}
  row: {minHeight: 68px}
  input: {minHeight: 48px}
  textarea: {minHeight: 96px}
states:
  pressed: {opacity: 0.88}
  selected: {background: selected, text: action}
  disabled: {background: surface, text: muted}
  error: {text: danger}
  loading: {lock: true}
motion: {feedback: 160ms, reduced: 0ms}
wxss:
  "--space": spacing.inset
  "--line": colors.edge
  "--surface": colors.surface
  "--ink": colors.ink
  "--action": colors.action
  "--hit": components.icon.hit
  "--gutter": layout.gutter
  "--panel-radius": radius.panel
---

# DeepSeek 2.0 · 微信小程序设计规范

## A. 变量与证据

文件头是小程序采用值。尺寸为默认字号下的逻辑 px，色名引用 colors。wxss 给出与公共组件相同的变量映射。以实际窗口宽度计算可用空间，不对逻辑 px 再乘像素比。

本版独立使用微信版提取提示词生成。官网观察于 2026-12-19 在 macOS 隔离 Chrome 完成，中文浅色为主，英文对照。官网值以 CSS px 计，矩形取整，等待字体加载后复查。小程序目标均为设计决策，尚待微信渲染复验。MUST 必须满足，SHOULD 默认遵循且偏离需说明，MAY 可选。

## B. 如何识别和使用

**设计理念【推导】** 先让人知道此刻能做什么，再提供浏览路径。大面积浅色留白围绕一个任务面板，标题轻，操作实，次级信息安静。进入阅读与核对场景后收紧节奏，把空间留给正文。去色后仍能从短题、开放空间、输入面板和扁平清单识别层级。

**视觉系统【适配】** 蓝色实底集中在提交或已完成标记。用线性箭头和勾形区分发起与结果，图标按钮有无障碍名称。仅输入面板可使用轻微投影，条目依靠细分隔线。按下用短暂透明度反馈，任务变化直接更新文字和勾选。

| 特征 | 正例 | 应弱化或省略的情况 |
|---|---|---|
| 浅蓝到近白的大面积留白 | 首次使用页把一项操作放在蓝灰背景的浅色面板中 | 高密度列表用平面底色，避免每行加渐变 |
| 轻字重、宽字距的短标题 | 空状态或低频首页用居中短标题引导任务 | 详情、金额、长英文恢复普通字距，避免整页居中 |
| 一个圆角面板统领主要操作 | 有真实输入需求时把字段和提交入口放在同一区域 | 浏览型首页用摘要或主操作，禁止添加虚假聊天入口 |
| 细边胶囊和克制的蓝色 | 强调一个可执行动作，次入口用浅底描边 | 分类只在选中时加浅蓝底，禁止全屏铺满蓝色按钮 |

不依赖标志、原站图标或文案。保留单栏轴线、标题与面板间的呼吸空间、轻边界和蓝色焦点即可。复用项目现有业务组件。

## C. 实测与转换

首页 H、英文首页 EN、动态列表 L、文章 D 的链接见文末。M 代表 D 节全部五个手机视口，单独写宽度时对应同表高度。箭头前是样本，后是决策。相同视觉目标只以文件头为准。

| 编号 | 元素 | 页面与视口 | 官网值 | 来源 | 取舍 | 小程序采用值 | 等级 |
|---|---|---|---|---|---|---|---|
| VIS-001 | 版心 | H/M、1440×900 | 输入面板左右各24，桌面宽880；手机头栏同宽高50 |【实测】→【适配】| 保留轴线，限制平板行长 | 单栏居中，按 D 节公式 | MUST |
| VIS-002 | 中文主标题 | H/M、1440×900 | h1 为38/58.9，400，字距7.6，色 #152443，透明度0.92；桌面46/71.3，字距18.4 |【实测】→【适配】| 短屏优先让出操作空间 | display 或 compact，实色 heading | SHOULD |
| VIS-003 | 面板 | H/M | 外高138，390 下圆角24、白底36%、白边25%宽2、模糊12、无阴影，内边4/10/10，内部 gap 4 |【实测】→【适配】| 规避模糊支持差异 | surface 实底，纸白边2，圆角24，内边12，高至少138 | SHOULD |
| VIS-004 | 控件与图标 | H/390 | 发送36圆形，开关40×34、图标14；次入口高44、圆角100、白底40%、深蓝边18%宽1 |【实测】→【适配】| 小热区易误触 | 图标16，命中至少44×44，整行按钮高至少44 | MUST |
| VIS-005 | 背景与可读性 | H/390 | body #F9F8F8，画布390×844，截图有淡蓝光和网格；发送底 #4176E6，正文 #1E232C |【实测】画布源色【未验证】→【适配】| 截图合成色不能当源色，白字按钮加深 | sky 到 canvas，正文 ink，辅助 muted，实底 action 配 paper，edge 作装饰边 | MUST |
| VIS-006 | 阅读层级 | L、D/390 | 列表日期14/21、标题22/33；文章标题32/38.4、正文16/28.8、二级24/33.6 |【实测】→【适配】| 工具页面压缩标题，保留正文行距 | title、meta、reading，正文左对齐 | SHOULD |
| VIS-007 | 字体与数值 | H、EN/390 | 英文 h1 为40/62两行，中文 h1 声明 system-ui，入口声明 DM Sans 优先 |【实测】金额【未验证】→【推导】| 以文章二级标题突出关键值 | 共用 family，金额 amount，禁用宽字距 | MUST |
| VIS-008 | 状态与反馈 | H/390、768×900 | 选中蓝 #4176E6，底12%、边30%；768 悬停及按下黑底4%；面板过渡200ms，次入口350ms |【实测】→【适配】| 触屏无悬停依赖 | 选中加文字或标记；按下0.88，反馈160ms；错误 danger，成功 success 配文字 | MUST |
| VIS-009 | 节奏和次入口 | H/M、639×850、640×850 | 主区 gap 40，入口 gap 16，639 单列、640 横排 |【实测】→【适配】| 避免长中文挤压 | 单列，入口间16，主区间40，短屏按 D 节压缩 | SHOULD |
| VIS-010 | 输入与滚动 | H/M | textarea 高80，390 下宽318、内边12、16/22.4；768 聚焦后面板仍高138 |【实测】→【适配】| 键盘与大字需要增高空间 | 单行至少48，多行至少96，允许页面滚动 | MUST |

390 宽通过 Chrome 字形查询确认中文标题为 PingFang SC Regular，次入口英文 DM Sans 9pt Medium、中文 PingFang SC Medium。其他设备的实际字体【未验证】。项目不需下载字体，中文按系统回退，英文按词换行，连续串局部断行。金额先整体下移，保留货币符号、正负号、小数和单位，极长值允许分行。

【推导】依据 sRGB 相对亮度，用 (亮度高值+0.05)/(低值+0.05) 核算默认静态组合。对渐变采用最暗端复核深色字，对透明层先逐通道合成。【推导】ink/sky 约 12.62:1，muted/sky 约 5.96:1，paper/action 约 6.02:1，action/selected 约 4.93:1。小字目标至少 4.5:1。玻璃效果 MAY 仅在合成后仍达标时使用，否则回退实底。焦点边使用 action，分隔边不能单独传达状态。官网加载、错误、禁用未安全触发，按本地业务状态适配。

## D. 响应式与窗口

固定对照文案为官网六字标题“探索未至之境”，小程序测试使用等长“今日任务概览”和“查看全部任务”。下表官网列记录左右边距、内容及面板宽、标题字号×行数、开关及次入口高度、排列与整页滚动。目标列给出相同项目。控件高度为小程序下限。

| 视口 | 官网【实测】 | 小程序【适配】 | 长文与滚动预期 |
|---|---|---|---|
| 320×568 | 24 / 272 / 38×2 / 34、44 / 竖排可滚 | 24 / 272 / 32×1 / 44 / 竖排 | 先缩空白，标题可换行，末项滚达 |
| 375×667 | 24 / 327 / 38×1 / 34、44 / 竖排可滚 | 24 / 327 / 38×1 / 44 / 竖排 | 长标题换行，页面滚动 |
| 390×844 | 24 / 342 / 38×1 / 34、44 / 竖排可滚 | 24 / 342 / 38×1 / 44 / 竖排 | 长标题换行，页面滚动 |
| 400×842 | 24 / 352 / 38×1 / 34、44 / 竖排可滚 | 24 / 352 / 38×1 / 44 / 竖排 | 长标题换行，页面滚动 |
| 430×932 | 24 / 382 / 38×1 / 34、44 / 竖排可滚 | 24 / 382 / 38×1 / 44 / 竖排 | 长标题换行，页面滚动 |

【适配】W 为扣除左右安全占用后的窗口宽。版心 C=min(480,max(0,W−48))，单侧边距 (W−C)/2，面板 border-box 宽 C，内部宽 C−2×(12+2)。390 宽时 24+342+24=390，内部314。W<360 用 compact，其余 display。六个全宽汉字保守估算为 6×(字号+字距)，窄屏216≤272，常规273.6≤327。该断点是小程序选择，官网另测 767→768 标题从38变42。系统大字或实际字体挤压时先取消字距，再自然换行，放开高度，不要求字形强行单行。

【适配】原生导航直接使用 windowHeight。自定义导航将胶囊、状态栏、安全区从屏幕坐标换到窗口，避开右上胶囊并保留返回热区。用 wx.getWindowInfo 与 wx.getMenuButtonBoundingClientRect 读数，窗口变化后重测。取不到可靠数据则用项目原生导航方案。按实际交集只扣一次导航、底栏、TabBar、安全区和键盘遮挡。短屏可用高不足600时先去装饰和垂直居中，再把主区间距降到16，保留按钮热区和整页滚动。键盘默认走系统上推，不重复叠加整段高度，末字段和提交须滚动可达。无官网 y 坐标锁定。

## E. 七类页面与组件

| 页面及条件 | 顺序和视觉中心 | 对齐与密度 | 主要操作和可省项 |
|---|---|---|---|
| 首页【适配 H】首次或低频 | 短题→单任务面板→次入口，聚焦下一步 | 居中疏排 | 面板内或紧随其后，可省公告 |
| 列表【适配 L】已有数据、高频返回 | 搜索筛选→条目→加载结果，聚焦首要字段 | 左齐紧排 | 行末进详情，省大标题和面板 |
| 详情【适配 D】阅读核对 | 标题→元信息→正文→操作，聚焦正文 | 左齐中密度 | 文末操作，省装饰 |
| 表单【推导 H 输入区】创建编辑 | 标签→字段→错误→提交，聚焦当前输入 | 左齐中密度 | 末尾提交，省问候语 |
| 统计【推导 D 层级】比较数据 | 周期→关键值→分项，聚焦数值 | 数字按列右齐，紧排 | 顶部切周期，无趋势数据省图 |
| 个人中心【推导 L 列表】账号设置 | 身份→分组条目→退出 | 左齐中密度 | 行内操作，省无关权益入口 |
| 空状态【推导 H 主区】无数据 | 原因→可执行下一步 | 居中疏排 | 单动作，无权限时改为授权说明，省插画 |

### 任务管理迁移【适配，沿用 2.0 实测值】

- 首页以快速记录为主。日期、短题「今日计划」和完成摘要组成居中引导区。将官网主操作区转成白底输入面板，上方写标题，下方选择分类、点箭头或键盘完成键提交。面板下合并详细新建、统计和个人入口，允许胶囊换行。下方三条今日任务左齐，点圆圈完成或恢复，点标题进详情。无需聊天、假搜索和进度卡。
- 快速记录只写今天，默认工作分类，沿用标题校验。无效输入保留草稿并在输入下方提示。成功后清空标题，任务置顶并更新计数。详细新建保留日期和备注入口。没有任务时保留输入区和首次操作提示。
- 后续页面的方向待首页确认。全部任务优先搜索与筛选，进入详情核对正文，再打开表单编辑日期和备注。保存返回来源页并保留筛选，删除需确认。统计强调可比较的数字，个人中心按用途分组。复用同一组排版、触控和状态语义。

已有数据优先展示摘要和最近内容，高频返回保留筛选和滚动位置。多任务页面按本次主要任务选结构。下表未在官网出现的业务行为均为【适配】，交互区域遵守 VIS-004。无行为的内容不伪装成按钮。

| 组件 | 结构、变量与尺寸 | 交互、异常和长文 |
|---|---|---|
| 主次按钮 | 居中文案，可带16图标；主 action 实底，次 paper 加 edge 边1；pill，高≥44 | 按下反馈，加载或无效时禁用且拦重复；长文扩高换行，保留原生授权 |
| 面板 | surface、panel、内边 inset，左对齐内容；主区最小高138 | 空值给说明，出错保留重试，加载锁操作；长文撑高，无整体动作时不绑定点击 |
| 列表项 | 文本弹性、尾操作固定，row 高≥68，边1，左齐 | 仅次描述允许省略且可看全文；缺值显示未填写，无目标禁用跳转；大字改上下排 |
| 单行与多行 | 标签常显，paper 底，field 圆角，内边12，高≥48/96 | 聚焦深蓝边，错误文字随字段，保留草稿；只读禁编辑，长内容滚动或增高 |
| 弹窗 | 短确认用系统弹窗；自定义按标题、滚动正文和操作排布，宽≤C，panel 圆角 | 打开锁背景，提交中禁重复，取消不写入，异常可退，长文不遮按钮 |
| 页内标签 | 文本居中，间隔8，选中 selected 底与文字标记，热区≥44 | 无权限解释原因，长标签换行；系统 TabBar 按项目路由独立配置 |
| 导航栏 | 默认原生，定制栏左侧返回≥44，标题独立避让胶囊 | 无后退栈提供回首页，超长导航题可省略并在正文完整显示，几何无效回退原生方案 |

### 原生片段

同一已注册页面的三个文件，使用内置组件，无额外注册。示例为内存演示，生产中复用原事件与数据。主区演示通用组件组合，任务首页以 E 节迁移方案为准，表单和列表按页面需要拆用。变量不可用时按文件头静态展开，渐变不可用时使用 canvas 实色。大字环境测量不符时改普通标题。

```xml
<view class="ds">
  <view class="column">
    <view class="hero">今日任务概览</view>
    <form bindsubmit="save">
      <view class="panel">
        <label for="task">任务名称</label>
        <input id="task" class="field" maxlength="100" placeholder="请输入名称"
          value="{{title}}" bindinput="edit" />
        <view class="error" wx:if="{{error}}">{{error}}</view>
        <button class="submit" hover-class="press" form-type="submit" disabled="{{busy}}">添加任务</button>
      </view>
    </form>
    <view class="row" wx:for="{{rows}}" wx:key="id">
      <view class="copy">{{item.name}}</view>
      <button class="more" data-id="{{item.id}}" bindtap="detail" hover-class="press">详情</button>
    </view>
  </view>
</view>
```

```css
.ds {
  --space:12px; --line:#BBC9DE; --surface:#EDF3FA; --ink:#1E232C;
  --action:#305EC0; --hit:44px; --gutter:24px; --panel-radius:24px;
  box-sizing:border-box; min-height:100vh; padding:24px var(--gutter);
  background:linear-gradient(#DCE7F6,#F9F8F8); color:var(--ink);
  font:400 16px/1.5 system-ui,-apple-system,"PingFang SC","Microsoft YaHei",sans-serif;
}
.column { max-width:480px; margin:0 auto; }
.hero { text-align:center; color:#152443; font-size:38px; line-height:59px; letter-spacing:7.6px; margin-bottom:40px; }
@media (max-width:359px) { .hero { font-size:32px; line-height:48px; letter-spacing:4px; } }
@media (max-height:599px) { .hero { margin-bottom:16px; } }
.panel { box-sizing:border-box; min-height:138px; padding:var(--space); border:2px solid #fff; border-radius:var(--panel-radius); background:var(--surface); }
.field { box-sizing:border-box; width:100%; min-height:48px; margin:8px 0; padding:0 var(--space); background:#fff; border-radius:12px; border:1px solid var(--line); }
.field:focus { border-color:var(--action); }
.error { color:#A32B37; }
.ds .submit,.ds .more { box-sizing:border-box; min-height:var(--hit); min-width:var(--hit); margin:0; padding:10px 12px; border:1px solid var(--line); border-radius:100px; font-size:15px; font-weight:500; line-height:22px; transition:opacity 160ms; }
.ds .submit { width:100%; color:#fff; background:var(--action); }
.ds .more { flex-shrink:0; width:auto; color:var(--action); background:#fff; }
.ds .submit::after,.ds .more::after { border:0; }
.ds .press { opacity:0.88; }
.row { display:flex; align-items:center; min-height:68px; border-bottom:1px solid var(--line); }
.copy { flex:1; min-width:0; margin-right:8px; word-break:break-all; }
```

```js
Page({
  data:{title:'',error:'',busy:false,rows:[{id:1,name:'核对清单'}]},
  edit(e){ this.setData({title:e.detail.value,error:''}) },
  save(){
    if(this.data.busy) return
    const name=this.data.title.trim()
    if(!name){this.setData({error:'请填写任务名称'});return}
    const rows=this.data.rows
    this.setData({busy:true,rows:rows.concat({id:rows.length+1,name}),title:''},
      ()=>this.setData({busy:false}))
  },
  detail(e){
    const row=this.data.rows.find(x=>x.id===Number(e.currentTarget.dataset.id))
    if(row) wx.showModal({title:'任务详情',content:row.name,showCancel:false})
  }
})
```

## F. 验收与使用

以下仅供显式完整验收。M 为 D 节五档。默认字号基准与大字分别报告，矩形误差单位为逻辑 px。每项保存对应截图，以下列出额外证据。先执行公共规则，再逐条核查。

| 编号 | 页面、视口与样本 | 对象、判据与容差 | 证据与失败处理 |
|---|---|---|---|
| VIS-001 | 所有页 M，标准数据 | 版心宽 C、左右等距，误差≤1 | 矩形，排查重复边距 |
| VIS-002 | 首页 M，今日计划 | 默认字号按 D 表，行数1，字号与行高误差≤1；大字截断0 | 字体与行盒，收字距再换行 |
| VIS-003 | 首页 M，主面板 | 半径24±1，边2±1，高≥138不下浮 | 计算值，修 border-box |
| VIS-004 | 表单、列表 M，提交和详情 | 命中宽高≥44，误触0 | 边缘点击记录，扩大热区 |
| VIS-005 | 所有页 M，正文和按钮 | 小字对比≥4.5:1，不下浮 | 取样及计算，改实底或加深 |
| VIS-006 | 详情 M，50汉字 | 正文16/29，误差≤1，遮挡0 | 行盒，取消限高 |
| VIS-007 | 统计、列表 M，80个X、¥99,999,999.99、负值和0 | 关键字符遗漏0，非预期横滚0 | 源数据对照，金额另起一行 |
| VIS-008 | 表单、标签 M，按下、选中、加载、失败、连点 | 状态可辨，重复写入0，失败草稿丢失0 | 录像、写入日志，修锁与提示 |
| VIS-009 | 首页 M，查看全部任务及次入口 | 快捷胶囊间8±1，可折行，面板下间16±1，主区40±1或短屏16±1 | 边界差，修父级间隔 |
| VIS-010 | 表单、空页 M，0条及末字段键盘开关 | 单行≥48、多行≥96，操作不可达数0 | 窗口、键盘和滚动记录，解除重复避让 |

人工复核主次焦点、背景克制度、去标志后的识别度与长文节奏。不得将个人观感替代尺寸证据。冲突依次保障业务正确性与数据完整性 → 微信平台兼容性 → 可访问性与交互可用性 → 布局稳定性 → 视觉风格一致性 → 装饰与动效。例一，官网36发送键扩大到至少44，复测相邻误触。例二，底图模糊无法保证可读性时改为 surface，复测对比度。记录原值、偏离原因、替代值和复测结果。

**可复制的开发指令**

> 先读项目指令、设计规范和相关业务。保留业务功能、路由契约、接口、权限、校验和数据语义。按用户任务重新设计布局、组件结构、信息层级和操作路径。仅复用符合目标设计的呈现组件，优先共享业务逻辑。默认只做一个代表页、一个当前窗口、一组同数据的新旧对照。展示后等待用户确认方向，再扩展页面并仅检查受影响的核心操作。仅在明确要求完整验收时执行五档、异常矩阵、真机和回归。明确缺陷只做局部修复和一次定向复验，仍失败或环境不可用就记录并停止，不自动重试。去色后对照首屏，指出构图、组件结构、信息优先级和操作路径发生的具体变化，说明如何服务主任务。检查风格辨识度及跨页一致性，未展开的页面标为待确认。仅换色、字体、圆角或间距不能通过完整设计评审。仅用经批准的同环境基线做像素回归。未渲染不能宣称 UI 通过。

**官网来源与缺口**　[H 中文首页](https://www.deepseek.com/) · [EN 英文首页](https://www.deepseek.com/en/) · [L 动态列表](https://www.deepseek.com/news/) · [D 文章](https://www.deepseek.com/news/deepseek-v4-1-flash/)。未提交官网表单。没有独立完整业务表单、统计与个人中心样本。设备字体、微信导航、键盘、真实触控及截图回归均未验证。
