# Getting started

[Home](../README.md) · [简体中文](getting-started_zh.md)

## Install and launch

Get a release artifact from the [releases page](https://github.com/DashingMonkey/portfake/releases) and launch Portfake. To run from source, see [Development](development.md).

## Create your first mock endpoint

1. Create a collection such as **Demo Shop API**, then create an endpoint.
2. Name it **Get product details**, select `GET`, and enter `/api/products/:id` as the path.
3. Set the response status to `200`, choose JSON as the body type, enter this body, and save.

```json
{
  "id": "{{request.path.id}}",
  "name": "Wireless keyboard",
  "price": 299,
  "request_id": "{{$randomUuid}}"
}
```

4. Enable both the collection and endpoint, then start the server from the title bar.
5. Visit `http://127.0.0.1:3210/api/products/1001` in a browser or API client.

The response replaces `id` with `1001` and generates a UUID for each request. The product and price in this example are simulated data.

You can also make the request from a Windows terminal:

```powershell
curl.exe http://127.0.0.1:3210/api/products/1001
```

## Inspect requests and change settings

Open Request Logs from the left activity bar to see methods, paths, and status codes. Expand an entry to inspect query parameters, headers, and the request body.

By default, the server listens only on the local machine at `127.0.0.1:3210`. Change the port and allowed CORS origins in settings. See the [User guide](usage.md) for configuration and [Response templates](templates.md) for dynamic fields.
