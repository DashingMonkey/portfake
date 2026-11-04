# 响应模板

[返回首页](../README_zh.md) · [English](templates.md)

在响应正文中使用 `{{...}}` 占位符，服务会在每次请求时替换它们。模板使用文本替换，不执行 JavaScript。

## 内置变量

| 占位符 | 输出 |
| --- | --- |
| `{{$randomUuid}}` / `{{$guid}}` | UUID |
| `{{$timestamp}}` | Unix 时间戳，单位秒 |
| `{{$randomInt}}` | `0`–`999` 的随机整数 |
| `{{$randomBoolean}}` | `true` 或 `false` |
| `{{$randomFullName}}` | 随机英文姓名 |
| `{{$randomEmail}}` | 随机示例邮箱 |
| `{{request.path.id}}` | 路由中 `:id` 对应的路径片段 |

## 商品详情示例

将接口配置为 `GET /api/products/:id`，正文填写：

```json
{
  "id": "{{request.path.id}}",
  "name": "无线键盘",
  "price": 299,
  "request_id": "{{$randomUuid}}"
}
```

请求 `/api/products/1001` 时，`id` 变为字符串 `"1001"`。路径参数名可以自定义，例如 `/api/users/:userId` 对应 `{{request.path.userId}}`。

## 字符串与数值

UUID、姓名、邮箱和路径参数作为 JSON 字符串时，需要保留双引号。时间戳、随机整数和布尔值若希望输出为 JSON 数值或布尔类型，可以不加引号：

```text
{
  "timestamp": {{$timestamp}},
  "stock": {{$randomInt}},
  "available": {{$randomBoolean}}
}
```

这个模板在替换前不是有效 JSON，因此编辑器的 JSON 格式化不会生效；服务会在返回前进行替换。

当前请求上下文只提供路径参数，不提供 query、header 或 body 变量。未知占位符会原样保留；替换时不会自动进行 JSON 字符串转义。
