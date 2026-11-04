# User guide

[Home](../README.md) · [简体中文](usage_zh.md)

## Collections and endpoints

Group related endpoints in a collection. Both collections and endpoints have enable switches; disabling a collection excludes all its endpoints from matching. The editor sets the HTTP method, path, response status, headers, and body.

The headers editor accepts a JSON field array. Although the UI labels it **Request Headers**, the server uses these values as **response headers**:

```json
[
  { "key": "X-Demo", "value": "portfake", "enabled": true }
]
```

## Local server

| Setting | Default and behavior |
| --- | --- |
| Listen address | `127.0.0.1`; accessible from this machine only |
| Port | `3210`; choose an available port between `1` and `65535` |
| CORS origins | `*`; separate multiple origins with commas, such as `http://localhost:5173,http://127.0.0.1:5173` |

Saving settings while the server is running automatically restarts it to apply port and CORS changes. If another program occupies the port, choose a different one and start again.

## Route matching

Requests are matched by HTTP method and path. Saved endpoints are checked for an exact path first, then parameterized paths such as `/api/products/:id`. Requests with no matching endpoint return `404`.

Unsaved temporary endpoints can also participate in the running server, but saved endpoints take precedence. A disabled saved exact match does not fall back to a temporary endpoint with that path. Use explicit paths when parameterized routes might overlap.

## Request logs

Logs appear newest first and retain up to 500 entries for the current session. Expand an entry to inspect query parameters, headers, and the request body. **Clear** empties the UI log list.

## Storage and backups

Saved collections, endpoints, and response examples are stored in a single `portfake.db` beside the executable. Tabs and drafts use the `localStorage` keys `portfake-tabs` and `portfake-drafts`. Settings use `portfake-settings`, and sidebar width uses `portfake-sidebar-width`.

To back up, save any drafts you need, close the app, and copy `portfake.db`. The database does not include unsaved drafts or UI settings.

## Current limitations

- The delay field is saved, but the server does not currently apply that delay.
- The editor focuses on the default response and does not provide a workflow for conditional response selection.
- Saved endpoints append an `application/json` content type; temporary endpoints choose Content-Type from the selected body type.
