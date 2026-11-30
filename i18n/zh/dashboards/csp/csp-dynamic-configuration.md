---
layout: default
title: CSP 规则
parent: 设置和管理
nav_order: 60
has_children: false
---

# CSP 规则
2.13 版本引入
{: .label .label-purple }

内容安全策略 (CSP) 是一种旨在防止跨站点脚本 (XSS)、点击劫持和其他代码注入攻击的安全标准。OpenSearch Dashboards 通过在每次页面加载时发送 `Content-Security-Policy` 响应标头来执行 CSP。


## 配置

要配置 CSP，请将以下键添加到 `opensearch_dashboards.yml`。所有 `allowed*Sources` 值都会附加到该指令的严格策略默认值:

```yaml
# 启用严格的 CSP 执行。
csp.enable: true

# 将受信任的源附加到 frame-ancestors(控制 iframe 嵌入)。
csp.allowedFrameAncestorSources: ["https://portal.example.com"]

# 将受信任的源附加到 connect-src(来自浏览器的 fetch/XHR 调用)。
csp.allowedConnectSources: ["https://api.example.com"]

# 将受信任的源附加到 img-src。
csp.allowedImgSources: ["https://cdn.example.com"]

# 将特定指令放宽回其非严格默认值
# 同时保持策略的其余部分严格。
csp.loosenCspDirectives: ["style-src"]
```
{% include copy.html %}

然后重新启动 OpenSearch 以使更改生效。

## CSP 设置

下表描述了可用的 CSP 设置。

设置 | 类型 | 描述
:--- | :--- | :---
`csp.enable` | 布尔值 | 启用严格的 CSP 执行。默认值为 `true`。
`csp.allowedFrameAncestorSources` | 字符串数组 | 附加到 `frame-ancestors` 指令的源。用于允许在 iframe 中嵌入 Dashboards。
`csp.allowedConnectSources` | 字符串数组 | 附加到 `connect-src` 的源。用于允许浏览器发起的对外部端点的请求(fetch、XHR 或 WebSocket)。
`csp.allowedImgSources` | 字符串数组 | 附加到 `img-src` 的源。用于允许来自外部 CDN 或图块服务器的图像。
`csp.loosenCspDirectives` | 字符串数组 | 要放宽回其非严格默认值的指令名称。

## 启用站点嵌入

要在另一个站点上的 iframe 中嵌入 OpenSearch Dashboards，请将该站点添加到 `csp.allowedFrameAncestorSources`:

```yaml
csp.allowedFrameAncestorSources: ["https://portal.example.com"]
```
{% include copy.html %}

这会在响应标头中生成以下 `frame-ancestors` 指令:

```
frame-ancestors 'self' https://portal.example.com
```

## 仅报告模式

要在不执行新 CSP 策略的情况下审核它，请启用 `Content-Security-Policy-Report-Only` 标头。违规会被报告，但不会阻止任何内容:

```yaml
csp-report-only.isEmitting: true
csp-report-only.allowedFrameAncestorSources: ["https://portal.example.com"]
csp-report-only.allowedConnectSources: ["https://api.example.com"]
csp-report-only.allowedImgSources: ["https://cdn.example.com"]
```
{% include copy.html %}

## 使用 applicationConfig 配置 CSP 规则(已弃用)

**已弃用。** 在 OpenSearch Dashboards 2.13--2.16 中，您可以通过使用 `applicationConfig` 和 `cspHandler` 插件通过 REST API 动态设置 `frame-ancestors` 指令。此方法不再有效。请改用 `csp.*` 设置。
