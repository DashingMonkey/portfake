# Response templates

[Home](../README.md) · [简体中文](templates_zh.md)

Use `{{...}}` placeholders in a response body. The server replaces them on each request. Templates perform text substitution and do not execute JavaScript.

## Built-in variables

| Placeholder | Output |
| --- | --- |
| `{{$randomUuid}}` / `{{$guid}}` | UUID |
| `{{$timestamp}}` | Unix timestamp in seconds |
| `{{$randomInt}}` | Random integer from `0` to `999` |
| `{{$randomBoolean}}` | `true` or `false` |
| `{{$randomFullName}}` | Random English full name |
| `{{$randomEmail}}` | Random example email address |
| `{{request.path.id}}` | Path segment matched by `:id` |

## Product details example

Configure `GET /api/products/:id` with this body:

```json
{
  "id": "{{request.path.id}}",
  "name": "Wireless keyboard",
  "price": 299,
  "request_id": "{{$randomUuid}}"
}
```

Requesting `/api/products/1001` produces the string `"1001"` for `id`. Parameter names are customizable: `/api/users/:userId` maps to `{{request.path.userId}}`.

## Strings and numbers

Keep double quotes around UUIDs, names, email addresses, and path parameters when using them as JSON strings. Omit quotes around timestamps, random integers, and booleans when you want JSON numbers or boolean values:

```text
{
  "timestamp": {{$timestamp}},
  "stock": {{$randomInt}},
  "available": {{$randomBoolean}}
}
```

This template is not valid JSON before substitution, so the editor's JSON formatter leaves it unchanged. The server substitutes the values before returning the response.

The request context currently exposes only path parameters, not query, header, or body variables. Unknown placeholders remain unchanged. Substitutions do not automatically escape JSON strings.
