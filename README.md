# stockdb

本地化的 A 股行情数据库。数据同步到本地后，查询不依赖网络，支持浏览器、Excel/WPS、HTTP、Python、AI(MCP) 五种调用方式。

本仓库**只包含工具与调用方式，不含数据**。数据需由使用者自行运行同步工具获取。

## 快速开始

### 1. 同步数据

双击 **`数据更新.exe`**，等待同步完成。

- 支持中断续传：随时关闭，下次再运行会接着同步
- 支持定时：`数据更新.exe -run 15:50:00`

首次同步约需 **26 GB** 磁盘空间（`data/` 约 22 GB + `data1/` 约 4 GB），请提前预留。

### 2. 启动数据库

双击 **`stockdb.exe`**。默认监听 `127.0.0.1:7899`（见 `stockdb.conf`）。

### 3. 开始调用

| 方式 | 入口 | 说明 |
|------|------|------|
| 浏览器 | `数据网页版.html` | 双击直接用 |
| Excel / WPS | `调用方式/excel/wps_js_macro.js` | WPS JS 宏 |
| HTTP | `调用方式/http/http_api.py` | REST 接口示例 |
| Python | `调用方式/python/sdk_test.py` | 先运行一次 `pybao/安装.py` |
| AI / MCP | `调用方式/ai_mcp/README.md` | MCP 服务 |

完整的开发文档：

- **Python 开发**：`调用方式/python/AI策略python开发接口文档.md`
- **JS 可视化开发**：`调用方式/ai_自动开发文档/AI策略界面开发纯js接口文档.md`

## 数据源配置

编辑 **`sync_url.txt`** 指定同步源，一行一个地址：

```
https://your-data-source.example.com
```

不带 `always` 为优先源，带 `always` 为备用源。

## 目录结构

```
stockdb/
├─ 数据更新.exe          数据同步工具
├─ stockdb.exe           数据库服务
├─ stockdb.conf          服务配置（端口、缓存、压缩等）
├─ sync_url.txt          同步源配置
├─ 数据网页版.html        浏览器端入口
├─ 先看！这个！！使用说明.txt   原始使用说明
├─ 调用方式/             各语言调用示例与开发文档
│  ├─ ai_mcp/            MCP 服务
│  ├─ ai_自动开发文档/     JS 接口文档 + 图表脚本
│  ├─ excel/             WPS 宏
│  ├─ http/              HTTP 示例
│  └─ python/            Python SDK 示例
└─ pybao/                Python 依赖包与 SDK
   ├─ 安装.py            运行一次即可全局调用
   ├─ stock_sdk.py       封装好的 SDK
   └─ *.pyd              原生扩展
```

## 说明

- `data/`、`data1/`、`mydb/` 为本地数据目录，已被 `.gitignore` 排除，首次运行同步工具后自动生成。
- 本项目仅为本地数据工具，不构成任何投资建议。
