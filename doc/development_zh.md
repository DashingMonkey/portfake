# 开发构建

[返回首页](../README_zh.md) · [English](development.md)

## 环境准备

需要 Node.js 20.19+（20.x）或 22.12+、npm、Rust，以及目标平台的 Tauri 2 构建依赖。Windows 开发环境需要 Microsoft C++ Build Tools 和 WebView2。

项目使用 Vue 3、TypeScript、Pinia、Tailwind CSS 与 Tauri 2，Rust 后端使用 Axum 与 SQLite。

## 安装与运行

```bash
npm install
npm run tauri dev
```

`npm run dev` 仅启动 Vite 前端，完整桌面功能需要 Tauri 后端。默认开发端口为 `1421`。

## 检查与构建

```bash
npm run build
npm run tauri build
```

`npm run build` 执行 Vue / TypeScript 类型检查并构建前端。 `npm run tauri build` 构建桌面程序及配置的安装包，通常输出到 `src-tauri/target/release/` 与其中的 `bundle/` 目录。

若只需要可执行程序，可运行 `npm run tauri build -- --no-bundle`，跳过安装包生成。

## 代码导航

| 路径 | 内容 |
| --- | --- |
| `src/components/` | 桌面界面组件 |
| `src/stores/` | Pinia 状态与本地界面配置 |
| `src-tauri/src/commands/` | Tauri 命令入口 |
| `src-tauri/src/db/` | SQLite 存储 |
| `src-tauri/src/server/` | 本地 HTTP 服务与路由匹配 |
| `src-tauri/src/template/` | 响应模板替换 |
| `src-tauri/tauri.conf.json` | 应用窗口与打包配置 |

## 文档维护

`README.md` 为英文首页，`README_zh.md` 为中文首页；详细文档放在 `doc/`，同名 `_zh.md` 文件对应中文版。修改文档时同步两个语言版本，版本徽章与 `package.json`、`src-tauri/tauri.conf.json` 保持一致。

`doc/images/` 中的截图来自真实前端与模拟数据，包含深浅主题并在底部标记。截图使用独立演示环境，不需要真实账号、工作区数据库或接口服务。临时生成工具不属于应用构建依赖。
