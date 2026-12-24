# 最小演示页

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

以下样式不得直接沿用，变量仅为演示占位。将 space、line、surface、ink、action 分别映射到 DESIGN.md 的内容间距、分隔线、表面、正文、操作色。hit 是项目最小热区，memo 高度需随实际字体复测。示例假定 WebView 支持 WXSS 变量且已观察到默认按钮伪边框。

```css
.demo {
  --space: 12px;
  --line: #888;
  --canvas: #fafafa;
  --surface: #fff;
  --paper: #fff;
  --field-border: #555;
  --pressed-opacity: .85;
  --on-action: #fff;
  --button-radius: 12px;
  --ink: #222;
  --action: #164799;
  --hit: 44px;
  padding: var(--space);
  color: var(--ink);
  background: var(--canvas);
}
.card, .field, .demo .btn { box-sizing: border-box; }
.card { background: var(--surface); padding: var(--space); border: 1px solid var(--line); }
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
  border-radius: var(--button-radius); white-space: normal; word-break: break-all;
}
.demo .btn::after { border: 0; }
.demo .btn.full { color: var(--on-action); background: var(--action); width: 100%; }
.demo .btn.fit { flex: 0 1 auto; }
.demo .btn.icon { flex-shrink: 0; width: var(--hit); padding: 0; }
.demo .btn.selected { font-weight: bold; }
.demo .btn.pressed { opacity: var(--pressed-opacity); }
.field {
  width: 100%; min-height: var(--hit); padding: 0 var(--space);
  margin-bottom: var(--space); background: var(--paper); border: 1px solid var(--field-border);
}
.memo { height: 112px; }
```

手动冒烟检查：打开列表查看详情，切到新增，提交空标题，再填标题和备注，取消一次后重新确认。预期草稿保留，成功只新增一条，返回列表可查看完整备注。使用系统弹窗展示长文本前先实测可达性，超出展示能力时改用可滚动详情页。
