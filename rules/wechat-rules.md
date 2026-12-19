# 原生微信小程序 UI 开发规范

用于新建或修改原生页面与组件。输入为需求、路由、现有代码、目标环境和选定的 `DESIGN.md`。交付可运行的页面、设计变量映射和按 [验收规范](acceptance.md) 取得的证据。缺设计文件时沿用项目样式，标记风格对照缺失。缺运行环境时只报告静态检查结果，渲染标为未验证。

通用版没有绑定项目，渲染引擎、客户端、基础库、开发者工具及自动化配置均未知。下文官方链接于 2026-12-19 核对，链接旁的平台行为为文档已核实。修复模式为工程建议，代码数值为演示占位。实际默认样式、设备表现与兼容性待验证，未做模拟器或真机实测。

## 设计决策

保留业务功能、路由契约、接口、权限、校验和数据语义。按用户任务重新设计布局、组件结构、信息层级和操作路径。仅复用符合目标设计的呈现组件，优先共享业务逻辑。按设计规范说明主任务、阅读顺序、主操作和反馈。下文验证项按验收等级选用，预览只检查代表页。

## 实现前

- **UI-00 MUST** 先读项目指令、设计文件、路由配置、组件和相关逻辑。确认小程序根目录、最低基础库、页面实际引擎及工具版本。遇到平台行为疑问时按目标版本复查对应官方文档，记录链接、日期和适用条件。TypeScript 项目沿用原有声明与构建流程，在事件和接口边界校验可空值。
- MUST 为必须满足，SHOULD 为默认遵守且偏离需说明，MAY 为可选。除明确引用的平台约束外，强度均为项目约定。冲突依次保障业务正确性与数据完整性 → 微信平台兼容性 → 可访问性与交互可用性 → 布局稳定性 → 视觉风格一致性 → 装饰与动效。记录冲突、取舍、影响和复验结果。
- 每个问题按以下顺序定位。关联验收表使用同一 UI 编号，视觉目标从设计文件的 VIS-* 读取。

## UI-01 MUST · 尺寸与盒模型

**症状与触发**　在窄屏出现横向滚动，或嵌套卡片比预期宽。常见于把设计稿单位、父容器宽度和物理像素混用。

**错误**　`width:100%; padding:24rpx; box-sizing:content-box` 还会额外占用左右内边距和边框。把接口返回的逻辑 px 乘像素比再作为 px 写回会重复放大。

**修复**　按 [WXSS](https://developers.weixin.qq.com/miniprogram/dev/framework/view/wxss.html) 的常规 750 等分规则估算 `px ≈ rpx × 页面逻辑宽度 / 750`。375 宽时 32rpx 约为 16px，保留运行时取整差异。百分比按包含块计算。窗口 API 的 px 直接用，像素比仅用于物理截图换算。采用 `box-sizing:border-box; width:100%; max-width:100%`。内容宽为外宽减左右边框与内边距。固定操作区先占位，弹性区取剩余空间，设置最小可读宽与设计最大宽，容不下时换行。

**验证**　逐层测父内容边与子外边，计入外边距。完整验收时核对五档宽度，禁止用全页裁剪掩盖溢出。

## UI-02 MUST · 导航、窗口与安全区

**症状与触发**　标题压住胶囊、首屏双重留白、末项藏在底栏下，常见于切换导航方式或窗口改变后。

**错误**　原生导航下再加状态栏，或用 `screenHeight - 88 - 34` 作为列表高度。

**修复**　按[页面配置](https://developers.weixin.qq.com/miniprogram/dev/reference/configuration/page.html)区分 default 与 custom。原生导航从可用窗口起排，不再模拟顶部栏。自定义导航自行保证返回能力、标题和热区避开右上角胶囊。读取 [getWindowInfo](https://developers.weixin.qq.com/miniprogram/dev/api/base/system/wx.getWindowInfo.html)（普通小程序基础库 2.20.1 起）的 windowWidth、windowHeight、screenTop、statusBarHeight、safeArea 和[胶囊矩形](https://developers.weixin.qq.com/miniprogram/dev/api/ui/menu/wx.getMenuButtonBoundingClientRect.html)。胶囊为屏幕坐标，竖屏安全区可能缺失。

- 在坐标原点可确定的竖屏全宽窗口中，设窗口顶部为 T=screenTop。自定义栏内容上缘至少为 max(0,statusBarHeight−T)，胶囊下缘为 rect.bottom−T，右侧预留从 rect.left 到窗口右边的区域。栏底覆盖实际内容和胶囊再加设计间距。浮动窗口先取得横向原点再换算。底部安全占用为 max(0,T+windowHeight−safeArea.bottom)，限制在窗口内。
- 首次显示、窗口尺寸变化、返回页面后环境变化时重算，布局完成后复测。先探测 API，捕获异常，拒绝非有限值、零尺寸胶囊和倒置矩形。优先使用项目已验证的兼容适配器，无可靠几何信息时采用预先配置的原生导航版本并标记自定义路径未验证，禁止猜设备常量。
- 固定底栏按实际覆盖高度给滚动内容留尾部空间。若底栏已含安全内边距，只计一次。已被原生 TabBar 排除的空间不再扣。普通流中占位的栏无需额外垫高。

**验证**　分别记录窗口与屏幕坐标，旋转或调整窗口后检查返回、标题、胶囊、最后一项和底部按钮。

## UI-03 MUST · 原生按钮

**症状与触发**　按钮不满行、文字偏移、出现双边线或加载中仍能重复操作。常见于原生默认规则与页面规则叠加。

**错误**　仅改 `button { width:100% }`，或用 view 替换授权按钮。

**修复**　按 [button](https://developers.weixin.qq.com/miniprogram/dev/component/button.html) 保留 open-type、相应回调、form-type 和表单上下文。逐项检查实际命中的宽度、最大宽、margin、padding、行高、边框和 ::after，默认值随环境核实。用示例的局部类组合覆盖，只有确认伪元素来自默认边框时才清除。若仍被覆盖，查选择器权重、隔离和加载顺序，在本组件内提高作用域精度。整行用 full，随内容用 fit，图标用 icon 并提供可访问名称。按压用 hover-class，禁用与加载同时约束外观、原生属性和事件入口。

**验证**　逐个点中心和边缘，检查普通、按下、禁用、加载、恢复以及授权拒绝与表单提交次数。项目 SHOULD 提供至少 44×44 逻辑 px 热区。

## UI-04 MUST · Flex 与文本

**症状与触发**　连续英文把操作挤走，金额丢位，放大字号后单位被遮住。

**错误**　左右两列都设 100% 宽，金额用 `overflow:hidden` 静默截断。

**修复**　文本列用 `flex:1; min-width:0`，操作列用 `flex-shrink:0`。允许缩略的辅助文本用 `white-space:nowrap; overflow:hidden; text-overflow:ellipsis` 并提供查看全文入口。正文自然换行，连续串局部用 `word-break:break-all`。金额保留符号、全部数字、小数和单位，优先整组移至下一行。若文本最小宽、间距与操作宽之和超过容器，改上下排布。极长数字允许分行并保留可复制原值。

**验证**　比较显示内容与源值，检查中英文、负数、缺失字段、大字和长单位。不可用真假判断把数字 0 当缺失。

## UI-05 MUST · 表单与键盘

**症状与触发**　占位符消失后不知字段含义，键盘遮住输入，页面跳动，重试后草稿丢失。

**错误**　仅靠 placeholder 作标签，写死高度，同时开启自动上推、监听键盘加等高空白并整体平移。

**修复**　为 [input](https://developers.weixin.qq.com/miniprogram/dev/component/input.html) 和 [textarea](https://developers.weixin.qq.com/miniprogram/dev/component/textarea.html) 提供持续可见的标签，检查默认高度和字体基线，显式给足可扩展高度。设置业务长度限制。用 bindinput 保持草稿，聚焦时显示反馈，失败时定位首个错误且保留原值。两类控件的 adjust-position 默认开启，优先只用系统避让。若改用手动方案，关闭自动上推，按[键盘高度事件](https://developers.weixin.qq.com/miniprogram/dev/api/device/keyboard/wx.onKeyboardHeightChange.html)与实际窗口变化只滚动仍被覆盖的差值，退出时解除监听并还原。叠加策略会对同一区域重复补偿。

通过 [form](https://developers.weixin.qq.com/miniprogram/dev/component/form.html) 统一提交。按钮和键盘确认共用校验与同步锁，异步完成后再释放，超时核对结果后重试，写操作按接口约定复用幂等标识。仅在确认成功或用户明确放弃时清空。涉及跨页草稿时遵守项目存储及隐私策略。

**验证**　聚焦末字段、切换输入、收键盘、连续提交、模拟超时再重试。核对可见光标、错误文案、草稿和实际写入次数。

## UI-06 MUST · 滚动与弹窗

**症状与触发**　列表不动、背景跟滚、弹窗超屏或末项无法点击。

**错误**　无确定高度的父级里写 `height:100%`，同方向套两层滚动，遮罩只提高 z-index。

**修复**　普通长页优先单一页面滚动。采用竖向 [scroll-view](https://developers.weixin.qq.com/miniprogram/dev/component/scroll-view.html) 时给出确定高度，例如窗口内可用高度减流内标题与操作区实测高度，非正时转单一长页。嵌套必须定义触顶触底后的手势归属，并在目标引擎实测。短确认可用 [wx.showModal](https://developers.weixin.qq.com/miniprogram/dev/api/ui/interaction/wx.showModal.html)，使用系统支持的标题、正文、按钮与回调。任意布局或复杂表单用自定义层。

自定义层按背景、遮罩、面板、操作区排序。遮罩单独拦截触摸移动，面板作为兄弟节点以保留内部滚动。记录背景位置，打开时锁定背景滚动，关闭时恢复。WebView 可评估首节点 [page-meta](https://developers.weixin.qq.com/miniprogram/dev/component/page-meta.html) 的 page-style 控制页面 overflow，独立滚动容器需另行锁定。长正文单独滚动，标题和底部操作占位，键盘展开重算。原生控件层级异常时改布局或使用系统确认。

**验证**　拖动遮罩及正文两端，比较背景滚动位置，点取消、确认、关闭，检查焦点恢复与末项可达。

## UI-07 MUST · 组件与主题

**症状与触发**　页面改色后组件不变，或全局规则污染其他页面。

**错误**　在 app.wxss 写全局标签选择器并依赖其穿透所有组件。

**修复**　按[样式隔离](https://developers.weixin.qq.com/miniprogram/dev/framework/component-framework/style.html)核对 styleIsolation。isolated 下内外类选择器隔离，apply-shared 允许页面样式进入，shared 还可能影响外部。SHOULD 保持隔离，组件内部用局部类。可将主题值作为 properties 传入，在内部映射样式。MAY 声明 [externalClasses](https://developers.weixin.qq.com/miniprogram/dev/framework/component-framework/external-classes.html) 提供指定挂点，避免内外类争写同一属性。全局只放经确认共享的基础规则。

**验证**　完整验收时在适用的方案和引用页检查最终计算值、节点矩形及相邻实例。按 [Skyline WXSS 支持表](https://developers.weixin.qq.com/miniprogram/dev/framework/runtime/skyline/wxss.html) 单独复核选择器和属性。变量不可用时改为构建期替换或显式属性，模糊不可用时用设计指定的实色，重新测对比和边界。WebView 结果不能外推到 Skyline。

## 最小演示页

在隔离的原生 WebView 空项目中放置以下文件，使用项目已有的开发者工具配置。仅用内置组件，无第三方依赖，usingComponents 为空。已有项目只合并路由，不覆盖 App 或已有配置。导航使用原生标题，页内标签切换本地面板，不改变系统 TabBar。演示只在内存中追加数据，取消保留草稿，没有真实请求或授权。

### app.js

```js
App({})
```

### app.json

```json
{"pages":["pages/demo/index"],"window":{"navigationStyle":"default"}}
```

### pages/demo/index.json

```json
{"navigationBarTitleText":"条目管理","usingComponents":{}}
```

### pages/demo/index.wxml

```xml
<view class="demo">
  <view class="tabs">
    <button class="btn fit {{tab === 'list' ? 'selected' : ''}}" hover-class="pressed"
      data-tab="list" bindtap="switchTab">{{tab === 'list' ? '已选：' : ''}}列表</button>
    <button class="btn fit {{tab === 'edit' ? 'selected' : ''}}" hover-class="pressed"
      data-tab="edit" bindtap="switchTab">{{tab === 'edit' ? '已选：' : ''}}新增</button>
  </view>
  <view wx:if="{{tab === 'list'}}" class="card">
    <view wx:if="{{!items.length}}">暂无条目</view>
    <view class="row" wx:for="{{items}}" wx:key="id">
      <view class="copy">
        <view>{{item.title}}</view>
        <view class="summary">{{item.note}}</view>
      </view>
      <button class="btn icon" hover-class="pressed" aria-label="查看详情"
        data-index="{{index}}" bindtap="detail">ⓘ</button>
    </view>
  </view>
  <form wx:else bindsubmit="submit">
    <view class="card">
      <label for="title">标题（必填）</label>
      <input id="title" name="title" class="field" placeholder="请输入标题"
        value="{{title}}" maxlength="100" bindinput="editTitle" />
      <label for="note">备注</label>
      <textarea id="note" class="field memo" name="note" placeholder="可选"
        value="{{note}}" maxlength="200" bindinput="editNote" />
      <view wx:if="{{error}}">{{error}}</view>
      <button class="btn full" hover-class="pressed" form-type="submit"
        loading="{{busy}}" disabled="{{busy}}">{{busy ? '确认中' : '保存'}}</button>
    </view>
  </form>
</view>
```

### pages/demo/index.js

```js
Page({
  data: { tab: 'list', items: [{ id: 1, title: '示例条目', note: '本地数据' }],
    title: '', note: '', error: '', busy: false },
  switchTab(e) {
    if (!this.data.busy) this.setData({ tab: e.currentTarget.dataset.tab })
  },
  editTitle(e) { this.setData({ title: e.detail.value, error: '' }) },
  editNote(e) { this.setData({ note: e.detail.value }) },
  detail(e) {
    const item = this.data.items[e.currentTarget.dataset.index]
    if (item) wx.showModal({ title: '详情', content: item.title + '\n' + item.note, showCancel: false })
  },
  submit(e) {
    if (this.data.busy) return
    const { title, note } = e.detail.value
    if (!title.trim()) {
      this.setData({ error: '请填写标题' })
      return
    }
    this.setData({ busy: true, error: '' })
    wx.showModal({
      title: '保存条目', content: '确认添加到本地列表？',
      success: res => {
        if (!res.confirm) return
        const items = this.data.items
        const id = items.reduce((n, x) => Math.max(n, x.id), 0) + 1
        this.setData({ items: items.concat({ id, title: title.trim(), note }),
          title: '', note: '', tab: 'list' })
      },
      fail: () => this.setData({ error: '无法打开确认框，请重试' }),
      complete: () => this.setData({ busy: false })
    })
  }
})
```

### pages/demo/index.wxss

以下变量仅为演示占位。将 space、line、surface、ink、action 分别映射到 DESIGN.md 的内容间距、分隔线、表面、正文、操作色。hit 是项目热区建议，memo 高度需随实际字体复测。示例假定 WebView 支持 WXSS 变量且已观察到默认按钮伪边框。

```css
.demo {
  --space: 12px;
  --line: #888;
  --surface: #fff;
  --ink: #222;
  --action: #164799;
  --hit: 44px;
  padding: var(--space);
  color: var(--ink);
  background: var(--surface);
}
.card, .field, .demo .btn { box-sizing: border-box; }
.card { padding: var(--space); border: 1px solid var(--line); }
.row, .tabs { display: flex; align-items: center; flex-wrap: wrap; }
.row { padding: var(--space) 0; }
.copy { flex: 1; min-width: 0; word-break: break-all; }
.summary { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.demo .btn {
  display: flex; justify-content: center; align-items: center;
  margin: 0; padding: 0 var(--space); width: auto; max-width: 100%;
  min-height: var(--hit); min-width: var(--hit); height: auto;
  line-height: 1.5; font-size: inherit; color: var(--action);
  background: var(--surface); border: 1px solid var(--action);
  border-radius: 0; white-space: normal; word-break: break-all;
}
.demo .btn::after { border: 0; }
.demo .btn.full { width: 100%; }
.demo .btn.fit { flex: 0 1 auto; }
.demo .btn.icon { flex-shrink: 0; width: var(--hit); padding: 0; }
.demo .btn.selected { font-weight: bold; }
.demo .btn.pressed { opacity: .7; }
.field {
  width: 100%; min-height: var(--hit); padding: 0 var(--space);
  margin-bottom: var(--space); border: 1px solid var(--line);
}
.memo { height: 112px; }
```

手动冒烟检查：打开列表查看详情，切到新增，提交空标题，再填标题和备注，取消一次后重新确认。预期草稿保留，成功只新增一条，返回列表可查看完整备注。使用系统弹窗展示长文本前先实测可达性，超出展示能力时改用可滚动详情页。
