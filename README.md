<p align="center">
  <img src="src-tauri/icons/icon.png" alt="Portfake" width="96" height="96" />
</p>

<h1 align="center">Portfake</h1>

<p align="center"><strong>Build your frontend before the backend is ready</strong></p>

<p align="center">
  Configure mock endpoints on your desktop and start a local HTTP server.<br />
  Use dynamic response templates and request logs to test your integrations.
</p>

<p align="center">
  <a href="https://github.com/DashingMonkey/portfake/releases"><img src="https://img.shields.io/badge/download-releases-0085c8?style=flat-square" alt="Download releases" /></a>
  <a href="https://github.com/DashingMonkey/portfake/releases"><img src="https://img.shields.io/badge/version-1.0.1-0085c8?style=flat-square" alt="Version 1.0.1" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3b9b69?style=flat-square" alt="MIT license" /></a>
  <img src="https://img.shields.io/badge/platform-Windows-0078d4?style=flat-square" alt="Windows" />
</p>

<p align="center">
  <a href="doc/getting-started.md">Getting started</a> ·
  <a href="doc/usage.md">User guide</a> ·
  <a href="doc/templates.md">Response templates</a> ·
  <a href="doc/development.md">Development</a>
</p>

<p align="center"><strong>English</strong> · <a href="README_zh.md">简体中文</a></p>

## Features

- **Local mock server**: run an HTTP server on `127.0.0.1` with configurable port and CORS origins.
- **Collections and endpoints**: organize endpoints in collections and enable or disable each level independently.
- **Route matching**: match by HTTP method and path, including parameterized paths such as `/api/products/:id`.
- **Response editor**: customize status codes, response headers, and bodies, or use unsaved temporary endpoints for a quick check.
- **Dynamic response templates**: combine UUIDs, timestamps, random values, and path parameters in response bodies.
- **Request logs**: inspect method, path, status, query parameters, headers, and body, with up to 500 entries retained.
- **Desktop workflow**: light and dark themes, tabs, resizable panels, and local SQLite storage.

## Getting started

1. Download Portfake from the [releases page](https://github.com/DashingMonkey/portfake/releases) and launch it.
2. Create a collection and endpoint, such as `GET /api/products/:id`, then save a JSON response.
3. Start the server, request `http://127.0.0.1:3210/api/products/1001`, and inspect the call in Request Logs.

See the [Getting started guide](doc/getting-started.md) for the full walkthrough. The links above cover templates, configuration, and development.

## Screenshots

Real application UI with simulated data, shown in Chinese. Click an image to view it at full size.

### Endpoints and response templates

| Light | Dark |
| :---: | :---: |
| [![Endpoints and response templates · Light](doc/images/editor-light.png)](doc/images/editor-light.png) | [![Endpoints and response templates · Dark](doc/images/editor-dark.png)](doc/images/editor-dark.png) |

### Request logs

| Light | Dark |
| :---: | :---: |
| [![Request logs · Light](doc/images/logs-light.png)](doc/images/logs-light.png) | [![Request logs · Dark](doc/images/logs-dark.png)](doc/images/logs-dark.png) |

---

Released under the [MIT license](LICENSE).
