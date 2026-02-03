## 在线计时器 | Online Timer

一个纯静态的在线倒计时器页面（无构建步骤），可直接部署到 GitHub Pages / Vercel。

### 功能

- 自定义时 / 分 / 秒
- 预设按钮（3m / 25m / 45m）
- 开始、暂停/继续、重置
- 倒计时圆环进度与临近结束提示
- 结束提示音（Web Audio）

### 本地运行

- 直接双击打开 [index.html](./index.html)
- 或使用任意静态服务器将仓库目录作为站点根目录

### 部署

#### GitHub Pages

- 仓库根目录已提供 `index.html`，可直接作为站点入口
- 建议在 GitHub Pages 设置里选择 `Deploy from a branch`，并指向包含 `index.html` 的分支/目录

#### Vercel

- Framework Preset：Other
- Build Command：留空
- Output Directory：`.`

### 文件说明

- [index.html](./index.html)：站点入口（无跳转）
