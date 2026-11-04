<p align="center">
  <img src="src-tauri/icons/icon.png" alt="Portfake" width="96" height="96" />
</p>

<h1 align="center">Portfake</h1>

<p align="center"><strong>让前端开发不必等待后端接口</strong></p>

<p align="center">
  在桌面配置 Mock 接口，一键启动本地 HTTP 服务。<br />
  用动态响应模板和请求日志，完成开发与联调。
</p>

<p align="center">
  <a href="https://github.com/DashingMonkey/portfake/releases"><img src="https://img.shields.io/badge/download-releases-0085c8?style=flat-square" alt="下载发布版本" /></a>
  <a href="https://github.com/DashingMonkey/portfake/releases"><img src="https://img.shields.io/badge/version-1.0.1-0085c8?style=flat-square" alt="版本 1.0.1" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3b9b69?style=flat-square" alt="MIT 许可证" /></a>
  <img src="https://img.shields.io/badge/platform-Windows-0078d4?style=flat-square" alt="Windows" />
</p>

<p align="center">
  <a href="doc/getting-started_zh.md">快速开始</a> ·
  <a href="doc/usage_zh.md">使用指南</a> ·
  <a href="doc/templates_zh.md">响应模板</a> ·
  <a href="doc/development_zh.md">开发构建</a>
</p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

## 功能特性

- **本地 Mock 服务**：在 `127.0.0.1` 启动本地 HTTP 服务，可配置端口和 CORS 来源。
- **集合与接口管理**：用集合整理接口，分别控制集合和接口启用状态。
- **路由匹配**：按 HTTP 方法和路径匹配接口，支持 `/api/products/:id` 形式的路径参数。
- **响应编辑器**：自定义状态码、响应头与正文，也可用未保存的临时接口快速验证。
- **动态响应模板**：组合 UUID、时间戳、随机值和路径参数，生成动态响应。
- **请求日志**：按时间查看请求方法、路径、状态码、查询参数、请求头和正文，最多保留 500 条。
- **桌面体验**：浅色/深色主题、标签页、可调整面板和本地 SQLite 数据存储。

## 快速开始

1. 从[发布页](https://github.com/DashingMonkey/portfake/releases)下载并启动 Portfake。
2. 创建集合和接口，例如 `GET /api/products/:id`，填写 JSON 响应并保存。
3. 启动服务器后访问 `http://127.0.0.1:3210/api/products/1001`，再从请求日志查看调用记录。

详细步骤见[快速开始文档](doc/getting-started_zh.md)；模板语法、端口与 CORS 配置可从顶部导航进入。

## 界面预览

以下截图使用真实界面与模拟数据，点击可查看大图。

### 接口与响应模板

| 浅色 | 深色 |
| :---: | :---: |
| [![接口与响应模板 · 浅色](doc/images/editor-light.png)](doc/images/editor-light.png) | [![接口与响应模板 · 深色](doc/images/editor-dark.png)](doc/images/editor-dark.png) |

### 请求日志

| 浅色 | 深色 |
| :---: | :---: |
| [![请求日志 · 浅色](doc/images/logs-light.png)](doc/images/logs-light.png) | [![请求日志 · 深色](doc/images/logs-dark.png)](doc/images/logs-dark.png) |

---

基于 [MIT 许可证](LICENSE) 开源。
