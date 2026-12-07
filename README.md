# amap-maps-mcp

把高德地图官方 MCP 的全部工具与 Proma 地图卡片能力合并为**一个** MCP 服务。

- 高德官方 12 个工具：地理编码、逆地理编码、IP 定位、天气、POI 搜索、路径规划、距离测量等。
- `show_map`：把地点/路线包装成 Proma 地图卡片可识别的 JSON，可在对话里显示地图并沿道路画线。
- API Key 只从环境变量 `AMAP_MAPS_API_KEY` 读取，不写入代码或任何提交文件。

## 前置：申请高德 Web 服务 Key

1. 打开 [高德开放平台控制台](https://lbs.amap.com/api/webservice/create-project-and-key)。
2. 创建应用，添加 Key，服务平台选择 **Web 服务**。
3. 拿到 Key 后填入配置的 `env.AMAP_MAPS_API_KEY`（见下方示例）。

## 快速开始（推荐：单文件，免编译）

仓库已附带预编译的 `index.js`，用 Node.js 18+ 直接运行，无需 `npm install`、无需 Bun。

测试是否可用（应输出工具列表）：

```bash
AMAP_MAPS_API_KEY=你的Key node index.js
```

它通过 stdio 运行，由 MCP 客户端拉起；上面的命令手动运行时会等待 stdin 输入，正常现象。

## 在 MCP 客户端中配置

### 通用 stdio 配置（Claude Desktop / Cursor / Cline 等）

把 `路径` 换成本仓库 `index.js` 的绝对路径：

```json
{
  "mcpServers": {
    "amap-maps": {
      "command": "node",
      "args": ["绝对路径/amap-maps-mcp/index.js"],
      "env": {
        "AMAP_MAPS_API_KEY": "你的高德Web服务Key"
      }
    }
  }
}
```

### Windows 示例

```json
{
  "mcpServers": {
    "amap-maps": {
      "command": "node",
      "args": ["C:\\path\\to\\amap-maps-mcp\\index.js"],
      "env": {
        "AMAP_MAPS_API_KEY": "你的高德Web服务Key"
      }
    }
  }
}
```

### Proma

在「我的 MCP」中新增一个 stdio 服务器：

- 命令：`node`
- 参数：`绝对路径/amap-maps-mcp/index.js`
- 环境变量：`AMAP_MAPS_API_KEY=你的高德Web服务Key`

## 工具清单（13 个）

| 工具 | 说明 |
| --- | --- |
| `show_map` | 显示地图、标地点、沿道路画路线；返回 Proma 地图卡片 JSON |
| `maps_geo` | 地理编码：地址 → 经纬度 |
| `maps_regeocode` | 逆地理编码：经纬度 → 行政区划 |
| `maps_ip_location` | IP 定位 |
| `maps_weather` | 城市天气查询 |
| `maps_search_detail` | 根据 POI ID 查询详情（含坐标） |
| `maps_text_search` | 关键词搜索 POI |
| `maps_around_search` | 周边搜索 POI |
| `maps_direction_driving` | 驾车路径规划 |
| `maps_direction_walking` | 步行路径规划 |
| `maps_bicycling` | 骑行路径规划 |
| `maps_direction_transit_integrated` | 公交/地铁路径规划 |
| `maps_distance` | 距离测量（驾车/步行/直线） |

## 关于 `show_map`

`show_map` 返回的是 Proma 地图卡片格式：

```json
{ "type": "proma-map", "title": "...", "crs": "gcj02", "markers": [...], "route": { "polyline": "..." } }
```

- 在 Proma 中，这会渲染成可交互的地图卡片，并按折线沿道路画出路线。
- 在其他 MCP 客户端中，若不支持 `proma-map` 类型，通常会以 JSON 文本显示；此时 `maps_*` 工具仍全部可用。
- 折线由服务端调用高德 Web 服务获取，因此 `show_map` 的路线功能同样依赖 `AMAP_MAPS_API_KEY`。

## 从源码构建（可选）

仓库同时提供 TypeScript 源码 `index.ts`。修改源码后需重新构建预编译产物：

```bash
# 需要 Bun
bun install
bun run build
```

产物仍为单文件 `index.js`，用 Node 直接运行。

## 安全说明

- 请通过 MCP 客户端的环境变量配置 Key，不要把 Key 写进配置文件后提交到公开仓库。
- 本项目调用的均为高德官方 Web 服务 API，使用前请阅读并遵守[高德开放平台服务条款](https://lbs.amap.com/)。

## License

MIT
