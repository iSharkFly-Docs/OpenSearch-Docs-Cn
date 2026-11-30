---
title: 常见问题
---

# 常见问题

本页列出了一些常见问题及其解决方法。

## OpenSearch Dashboards 无法启动

如果在启动时遇到错误 `FATAL  Error: Request Timeout after 30000ms`，请尝试在性能更强的机器上运行 OpenSearch Dashboards。我们建议使用 4 个 CPU 核心和 8 GB 内存。

## 向 OpenSearch Dashboards 发出的请求失败并提示"Request must contain a osd-xsrf header"

如果你针对 OpenSearch Dashboards 运行旧版 Kibana OSS 脚本（例如从文件导入已保存对象的 curl 命令），可能会失败并返回以下错误：

```json
{"status": 400, "body": "Request must contain a osd-xsrf header."}
```

这种情况下，你的脚本很可能包含 `"kbn-xsrf: true"` 标头。请将其改为 `osd-xsrf: true` 标头：

```
curl -XPOST -u 'admin:<custom-admin-password>' 'https://DASHBOARDS_ENDPOINT/api/saved_objects/_import' -H 'osd-xsrf:true' --form file=@export.ndjson
```

## OpenSearch Dashboards 中的多租户问题

如果你在 OpenSearch Dashboards 中测试多个用户时遇到租户发生意外变化的情况，请使用 Google Chrome 的无痕窗口或 Firefox 的隐私窗口。

## 证书过期

如果你的证书已过期，可能会收到以下或类似的错误：

```
ERROR org.opensearch.security.ssl.transport.SecuritySSLNettyTransport - Exception during establishing a SSL connection: javax.net.ssl.SSLHandshakeException: PKIX path validation failed: java.security.cert.CertPathValidatorException: validity check failed
Caused by: java.security.cert.CertificateExpiredException: NotAfter: Thu Sep 16 11:27:55 PDT 2021
```

要检查证书的过期日期，请运行以下命令：

```bash
openssl x509 -enddate -noout -in <certificate>
```

## 静态数据加密

每个 OpenSearch 节点的操作系统负责对静态数据进行加密。要在大多数 Linux 发行版中启用静态数据加密，请使用 `cryptsetup` 命令：

```bash
cryptsetup luksFormat --key-file <key> <partition>
```

有关该命令的完整文档，请参阅 [cryptsetup(8) — Linux 手册页](https://man7.org/linux/man-pages/man8/cryptsetup.8.html)。

## 启用 FLS、DLS 或字段掩码时无法通过脚本更新 {#cant-update-by-script-when-fls-dls-or-field-masking-is-active}

当启用了字段级安全性（FLS）、文档级安全性（DLS）或字段掩码时，安全插件会阻止通过脚本更新的操作（`POST <index>/_update/<id>`）。你仍然可以使用标准的索引操作（`PUT <index>/_doc/<id>`）来更新文档。

## 日志中出现非法反射访问操作（Illegal reflective access operation）

这是 Performance Analyzer 的一个已知问题，不会影响功能。
