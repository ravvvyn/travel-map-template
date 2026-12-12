# Travel Map · 旅行足迹地图

一个单文件的旅行足迹地图：去过的国家自动涂色，城市图钉、年份筛选、搜索一应俱全。
不需要服务器、不需要构建，地图数据全部内嵌，国内也能打开。

![风格](https://img.shields.io/badge/style-flat%20vector-terracotta) ![License](https://img.shields.io/badge/license-MIT-green)

## 做你自己的地图

1. **Fork 这个仓库**（或点右上角 `Use this template`，如果已开启模板），仓库名随意，例如 `travel-map`。
2. 打开仓库的 **Settings → Pages**，Source 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。
3. 等一分钟，打开 `https://<你的用户名>.github.io/<仓库名>/`，就是你的地图站点（初始是 3 条示例数据）。
4. 点右上角 **「✎ 做我的地图」**：
   - 「从空白开始」清空示例；
   - 填城市名 →「搜索定位」，或直接在地图上点选位置（自动识别国家）；
   - 填国家、省份、年份 →「添加这个地点」，逐个添加你的足迹；
   - 改地图标题为你自己的名字。
5. 编辑会自动保存在你的浏览器里。想让所有人看到你的更新：
   - 点 **「下载我的专属地图（HTML 文件）」**，得到 `my-travel-map.html`；
   - 把它改名为 `index.html`，上传替换仓库里的 `index.html` 并提交；
   - GitHub Pages 会自动更新，你的专属地图就上线了。
6. 换设备时，用「导出数据（JSON）/ 导入数据」迁移你的足迹。

## 特性

- 纯平面矢量地图：海洋浅灰、未去陆地白色、去过的国家暖陶土涂色
- 高精度海岸线内嵌，无外部瓦片依赖，离线/国内可访问
- 国家聚合徽标（数字 = 去过的地点数），放大展开城市图钉
- 年份筛选、地点搜索、右侧可折叠列表
- 内置表单编辑器：搜索定位或地图点选，自动识别国家
- 单个 `index.html`，零依赖部署（Leaflet 已内嵌）

## 数据格式

也可以直接改 `index.html` 里的 `TRIPS` 数组：

```js
{y: 2025, country: '日本', iso: 'JPN', region: '关西', name: '京都', lat: 35.0116, lng: 135.7681, g: 'jk'}
```

`g` 是图钉分组颜色：`cn` 中国内地 / `gr` 港澳台 / `jk` 日韩 / `sea` 东南亚 / `oc` 大洋洲 / `eg` 非洲 / `world` 世界。

## License

MIT — 随便用，欢迎 Fork 后做成你自己的版本。
