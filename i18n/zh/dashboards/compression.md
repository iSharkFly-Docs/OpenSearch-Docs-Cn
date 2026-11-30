---
layout: default
title: 网络压缩
parent: 设置和管理
nav_order: 50
---

# 网络压缩
**1.0 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 支持自动压缩 JavaScript 和 CSS 包以减少网络传输大小。当将 OpenSearch Dashboards 部署在具有响应大小限制的代理、网关或负载均衡器后面时，此功能特别有用。

## 压缩方法

OpenSearch Dashboards 使用以下压缩算法生成所有插件包的预压缩版本:

- **Brotli (`br`)**: 现代压缩算法，提供最佳压缩比
- **gzip (`gz`)**: 广泛支持的压缩算法，具有良好的兼容性

当客户端请求包文件时，如果客户端发送适当的 `Accept-Encoding` 标头，OpenSearch Dashboards 会自动提供压缩版本。如果未指定压缩编码，OpenSearch Dashboards 将提供未压缩的文件。

## 压缩效果

下表显示了大型插件包的典型压缩比，以 Observability 插件为例:

| 压缩方法 | 文件大小 | 压缩比 |
|:---|:---|:---|
| Brotli (`br`) | ~1.8 MB | ~86% 缩减 |
| gzip (`gz`) | ~2.5 MB | ~80% 缩减 |
| 未压缩 | ~12.6 MB | 基准线 |

实际压缩比取决于插件及其依赖项。

## 配置

压缩默认启用。您可以在 `opensearch_dashboards.yml` 中使用以下设置来控制压缩行为。

### `server.compression.enabled`

启用或禁用所有响应的 HTTP 压缩。当设置为 `false` 时，无论客户端标头如何，OpenSearch Dashboards 仅提供未压缩的内容。

- **类型**: 布尔值
- **默认值**: `true`
- **示例**:

  ```yaml
  server:
    compression:
      enabled: true
  ```
  {% include copy.html %}

### `server.compression.referrerWhitelist`

将压缩限制为来自特定引用者主机名的请求。配置此设置后，OpenSearch Dashboards 仅压缩来自指定引用者的请求的响应。此设置仅在 `server.compression.enabled` 为 `true` 时有效。

- **类型**: 字符串数组
- **默认值**: 未设置(为所有引用者启用压缩)
- **示例**:

  ```yaml
  server:
    compression:
      enabled: true
      referrerWhitelist:
        - trusted-proxy.example.com
        - api-gateway.example.com
  ```
  {% include copy.html %}

## 在代理中使用压缩

在代理、网关或负载均衡器后面部署 OpenSearch Dashboards 时，请配置您的代理以通过在上游请求中包含 `Accept-Encoding` 标头来请求压缩内容。

### 示例: 请求 Brotli 压缩

```bash
curl -H 'Accept-Encoding: br' \
  https://your-dashboards-host/bundles/plugin/observabilityDashboards/observabilityDashboards.plugin.js
```
{% include copy.html %}

响应包含 `Content-Encoding: br` 标头，表示已应用 Brotli 压缩:

```bash
HTTP/1.1 200 OK
content-type: application/javascript; charset=utf-8
cache-control: max-age=31536000
content-encoding: br
osd-name: dashboards-opensearch-dashboards-55cf49965-9bcwz
vary: accept-encoding
Date: Wed, 08 May 2024 00:01:14 GMT
Connection: keep-alive
Keep-Alive: timeout=120
Transfer-Encoding: chunked
```

### 示例: 请求 gzip 压缩

```bash
curl -H 'Accept-Encoding: gzip' \
  https://your-dashboards-host/bundles/plugin/observabilityDashboards/observabilityDashboards.plugin.js
```
{% include copy.html %}

响应包含 `Content-Encoding: gzip` 标头:

```bash
HTTP/1.1 200 OK
content-type: application/javascript; charset=utf-8
cache-control: max-age=31536000
content-encoding: gzip
osd-name: dashboards-opensearch-dashboards-55cf49965-9bcwz
vary: accept-encoding
Date: Wed, 08 May 2024 00:01:14 GMT
Connection: keep-alive
Keep-Alive: timeout=120
Transfer-Encoding: chunked
```

### 示例: 无压缩

如果您不指定 `Accept-Encoding` 标头(或禁用了压缩)，OpenSearch Dashboards 将提供未压缩的文件:

```bash
curl https://your-dashboards-host/bundles/plugin/observabilityDashboards/observabilityDashboards.plugin.js
```
{% include copy.html %}

### 代理配置示例

以下示例显示如何配置不同的代理服务器以请求压缩内容。

#### NGINX

配置 NGINX 以从 OpenSearch Dashboards 请求压缩内容:

```json
location / {
    proxy_pass http://opensearch-dashboards:5601;
    proxy_set_header Accept-Encoding "br, gzip";
    proxy_set_header Host $host;
}
```
{% include copy.html %}

#### Apache

配置 Apache 以从 OpenSearch Dashboards 请求压缩内容:

```xml
<Location />
    ProxyPass http://opensearch-dashboards:5601/
    ProxyPassReverse http://opensearch-dashboards:5601/
    RequestHeader set Accept-Encoding "br, gzip"
</Location>
```
{% include copy.html %}

## 代理响应大小限制

如果您的代理或网关有响应大小限制(例如 10 MB)，请按照以下步骤解决:

1. 配置您的代理首先请求 Brotli 压缩(最佳压缩比):
   ```
   Accept-Encoding: br, gzip
   ```
   {% include copy.html %}

2. 验证压缩包的大小是否在代理限制范围内。大多数 OpenSearch Dashboards 插件包使用 Brotli 压缩后小于 3 MB。

3. 如果问题仍然存在，请考虑增加代理的响应大小限制或将大型插件分解为较小的组件。

## 浏览器支持

所有现代浏览器都会自动在其请求中包含 `Accept-Encoding` 标头，并透明地解压缩响应。压缩在浏览器端自动处理，无需任何配置。

压缩方法的浏览器支持:

- **Brotli**: 所有现代浏览器都支持(Chrome、Firefox、Safari、Edge)
- **gzip**: 所有浏览器普遍支持
