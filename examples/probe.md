# 自动化取证示例

配合[最小演示页](demo.md)与[验收规范](../rules/acceptance.md) QA-03 使用。

```sh
node --version
node -p "require('./package.json').scripts"
node -p "require.resolve('miniprogram-automator')"
```

以下为可执行的 Node.js 示例，未连接开发者工具实测。仅针对开发规范中的本地演示页，在隔离项目根将其保存为 probe.cjs，设置 WX_CLI 为工具 CLI 绝对路径，运行 `node probe.cjs`。仅测单路由的一个状态，不能替代全表。SDK 截图仅适用于开发者工具模拟器。page.size() 返回可滚动页面尺寸，窗口数据按 QA-01 另取。offset 为页面绝对位置，记录滚动位置后再与视口相对矩形比较。

```js
const auto = require('miniprogram-automator')
const fs = require('node:fs')
async function run() {
  if (!process.env.WX_CLI) throw new Error('请设置 WX_CLI')
  const out = 'evidence/demo-' + Date.now()
  fs.mkdirSync(out, { recursive: true })
  const mp = await auto.launch({ cliPath: process.env.WX_CLI, projectPath: process.cwd() })
  try {
    const page = await mp.reLaunch('/pages/demo/index')
    const title = 'X'.repeat(80)
    await page.setData({ tab: 'list', items: [{ id: 1, title, note: '固定备注' }] })
    let prev = '', count = 0
    for (let i = 0; i < 40; i++) {
      await page.waitFor(150)
      const row = await page.$('.row')
      const copy = await page.$('.copy')
      if (!row || !copy || !(await copy.text()).includes(title)) {
        count = 0
        continue
      }
      const size = await row.size()
      if (!(size.width > 0 && size.height > 0)) { count = 0; continue }
      const sample = JSON.stringify({ size, offset: await row.offset(),
        scrollTop: await page.scrollTop(), scrollablePage: await page.size() })
      count = sample === prev ? count + 1 : 1
      prev = sample
      if (count === 3) {
        fs.writeFileSync(out + '/rect.json', sample)
        await mp.screenshot({ path: out + '/actual.png' })
        return
      }
    }
    throw new Error('未取得稳定的目标行')
  } finally { await mp.close() }
}
run().catch(e => { console.error(e); process.exitCode = 1 })
```
