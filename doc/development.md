# Development

[Home](../README.md) · [简体中文](development_zh.md)

## Prerequisites

Install Node.js 20.19+ (20.x) or 22.12+, npm, Rust, and the Tauri 2 build dependencies for your platform. Windows development requires Microsoft C++ Build Tools and WebView2.

The app uses Vue 3, TypeScript, Pinia, Tailwind CSS, and Tauri 2. The Rust backend uses Axum and SQLite.

## Install and run

```bash
npm install
npm run tauri dev
```

`npm run dev` starts only the Vite frontend. Full desktop functionality requires the Tauri backend. The default development port is `1421`.

## Check and build

```bash
npm run build
npm run tauri build
```

`npm run build` runs Vue / TypeScript checks and builds the frontend. `npm run tauri build` builds the desktop app and configured installers. Outputs normally appear in `src-tauri/target/release/` and its `bundle/` directory.

To build only the executable, run `npm run tauri build -- --no-bundle` to skip installer generation.

## Code map

| Path | Contents |
| --- | --- |
| `src/components/` | Desktop UI components |
| `src/stores/` | Pinia state and local UI settings |
| `src-tauri/src/commands/` | Tauri command entry points |
| `src-tauri/src/db/` | SQLite storage |
| `src-tauri/src/server/` | Local HTTP server and route matching |
| `src-tauri/src/template/` | Response template substitution |
| `src-tauri/tauri.conf.json` | Window and packaging configuration |

## Documentation

`README.md` is the English landing page and `README_zh.md` is the Chinese landing page. Detailed guides live in `doc/`; matching `_zh.md` files contain Chinese translations. Update both languages together and keep version badges aligned with `package.json` and `src-tauri/tauri.conf.json`.

Screenshots in `doc/images/` use the real frontend with simulated data, in light and dark themes, with a footer label. Capture them in an isolated demo environment without real accounts, workspace databases, or API services. Temporary generation tools are not application build dependencies.
