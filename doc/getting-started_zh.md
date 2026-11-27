# 快速开始

[返回首页](../README_zh.md) · [English](getting-started.md)

## 安装与启动

在 [发布页](https://github.com/DashingMonkey/portfake/releases) 获取发布文件并启动 Portfake。从源码运行的步骤见 [开发构建](development_zh.md)。

## 创建第一个 Mock 接口

1. 新建集合，例如「示例商城 API」，再新建接口。
2. 填写名称「查询商品详情」，方法选择 `GET`，路径填写 `/api/products/:id`。
3. 设置响应状态码 `200`，正文类型选择 JSON，填入以下内容并保存。

```json
{
  "id": "{{request.path.id}}",
  "name": "无线键盘",
  "price": 299,
  "request_id": "{{$randomUuid}}"
}
```

4. 确认集合与接口的开关均已启用，点击标题栏的启动按钮。
5. 在浏览器或 API 客户端访问 `http://127.0.0.1:3210/api/products/1001`。

响应中的 `id` 会变为 `1001`，每次请求都会生成一个 UUID。示例中的商品与价格均为模拟数据。

也可以在 Windows 终端中请求：

```powershell
curl.exe http://127.0.0.1:3210/api/products/1001
```

## 查看请求与调整配置

点击左侧的请求日志图标，查看请求方法、路径、状态码，并展开查看查询参数、请求头和正文。

默认服务只监听本机的 `127.0.0.1:3210`。通过设置修改端口和允许的 CORS 来源，规则见 [使用指南](usage_zh.md)；动态字段见 [响应模板](templates_zh.md)。
