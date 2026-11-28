---
layout: default
title: 审计日志存储类型
parent: 审计日志
nav_order: 135
redirect_from:
  - /security/audit-logs/storage-types/
  - /security-plugin/audit-logs/storage-types/
---

# 审计日志存储类型

审计日志可能会占用相当大的空间，因此 Security 插件提供了多种存储位置选项。

设置 | 描述
:--- | :---
debug | 输出到 stdout。用于测试和调试。
internal_opensearch | 写入当前 OpenSearch 集群上的审计索引。
external_opensearch | 写入远程 OpenSearch 集群上的审计索引。
webhook | 将事件发送到任意 HTTP 端点。
log4j | 将事件写入 Log4j 日志记录器。你可以使用任何 Log4j [appender](https://logging.apache.org/log4j/2.x/manual/appenders.html)，例如 SNMP、JDBC、Cassandra 和 Kafka。

你可以在 `opensearch.yml` 中配置输出位置：

```
plugins.security.audit.type: <debug|internal_opensearch|external_opensearch|webhook|log4j>
```

`external_opensearch`、`webhook` 和 `log4j` 都有额外的配置选项。详情如下。


## 外部 OpenSearch

`external_opensearch` 存储类型需要一个或多个带有主机/IP 地址和端口的 OpenSearch 端点。可选地，提供索引名称和文档类型。

```yml
plugins.security.audit.type: external_opensearch
plugins.security.audit.config.http_endpoints: [<端点>]
plugins.security.audit.config.index: <索引名称>
plugins.security.audit.config.type: _doc
```

Security 插件使用 OpenSearch REST API 发送事件，就像任何其他索引请求一样。对于 `plugins.security.audit.config.http_endpoints`，使用以逗号分隔的主机/IP 地址和 REST 端口（默认 9200）列表。

```
plugins.security.audit.config.http_endpoints: ['https://my-opensearch-cluster.company.com:9200', 'http://my-opensearch-cluster.company.com:9200', 'my-opensearch-cluster.company.com:9200', '192.168.178.1:9200', '192.168.178.2:9200']
```

如果你使用 `external_opensearch` 且远程集群也使用 Security 插件，你必须提供一些额外的身份验证参数。这些参数取决于你为远程集群配置的身份验证类型。


### TLS 设置

名称 | 数据类型 | 描述
:--- | :--- | :---
`plugins.security.audit.config.enable_ssl` | 布尔值 | 如果在接收集群上启用了 SSL/TLS，请设置为 true。默认为 false。
`plugins.security.audit.config.verify_hostnames` | 布尔值 | 是否验证接收集群的 SSL/TLS 证书的主机名。默认为 true。
`plugins.security.audit.config.pemtrustedcas_filepath` | 字符串 | 外部 OpenSearch 集群的受信任根证书，相对于 `config` 目录。
`plugins.security.audit.config.pemtrustedcas_content` | 字符串 | 除了指定路径（`plugins.security.audit.config.pemtrustedcas_filepath`），你还可以直接配置 Base64 编码的证书内容。
`plugins.security.audit.config.enable_ssl_client_auth` | 布尔值 | 是否启用 SSL/TLS 客户端身份验证。如果将其设置为 true，审计日志模块会将节点的证书与请求一起发送。接收集群可以使用此证书来验证调用者的身份。
`plugins.security.audit.config.pemcert_filepath` | 字符串 | 要发送到外部 OpenSearch 集群的 TLS 证书的路径，相对于 `config` 目录。
`plugins.security.audit.config.pemcert_content` | 字符串 | 除了指定路径（`plugins.security.audit.config.pemcert_filepath`），你还可以直接配置 Base64 编码的证书内容。
`plugins.security.audit.config.pemkey_filepath` | 字符串 | 要发送到外部 OpenSearch 集群的 TLS 证书私钥的路径，相对于 `config` 目录。
`plugins.security.audit.config.pemkey_content` | 字符串 | 除了指定路径（`plugins.security.audit.config.pemkey_filepath`），你还可以直接配置 Base64 编码的证书内容。
`plugins.security.audit.config.pemkey_password` | 字符串 | 私钥的密码。


### 基本身份验证设置

如果你在接收集群上启用了 HTTP 基本身份验证，请使用以下设置指定用户名和密码：

```yml
plugins.security.audit.config.username: <用户名>
plugins.security.audit.config.password: <密码>
```


## Webhook

使用以下键来配置 `webhook` 存储类型。

名称 | 数据类型 | 描述
:--- | :--- | :---
`plugins.security.audit.config.webhook.url` | 字符串 | 发送日志的 HTTP 或 HTTPS URL。
`plugins.security.audit.config.webhook.ssl.verify` | 布尔值 | 如果为 true，将验证端点提供的 TLS 证书（如果有）。如果设置为 false，则不执行验证。如果你使用自签名证书，可以禁用此检查。
`plugins.security.audit.config.webhook.ssl.pemtrustedcas_filepath` | 字符串 | 用于验证 webhook 的 TLS 证书的受信任证书路径。
`plugins.security.audit.config.webhook.ssl.pemtrustedcas_content` | 字符串 | 与 `plugins.security.audit.config.webhook.ssl.pemtrustedcas_content` 相同，但你可以直接配置 base 64 编码的证书内容。
`plugins.security.audit.config.webhook.format` | 字符串 | 记录审计日志消息的格式，可以是 `URL_PARAMETER_GET`、`URL_PARAMETER_POST`、`TEXT`、`JSON`、`SLACK` 之一。请参阅[格式](#格式)。


### 格式

格式 | 描述
:--- | :---
`URL_PARAMETER_GET` | 使用 HTTP GET 将日志发送到 webhook URL。所有记录的信息都作为请求参数附加到 URL。
`URL_PARAMETER_POST` | 使用 HTTP POST 将日志发送到 webhook URL。所有记录的信息都作为请求参数附加到 URL。
`TEXT` | 使用 HTTP POST 将日志发送到 webhook URL。请求体包含纯文本格式的审计日志消息。
`JSON` | 使用 HTTP POST 将日志发送到 webhook URL。请求体包含 JSON 格式的审计日志消息。
`SLACK` | 使用 HTTP POST 将日志发送到 webhook URL。请求体包含适合 Slack 使用的 JSON 格式的审计日志消息。默认实现返回 `"text": "<AuditMessage#toText>"`。


## Log4j

`log4j` 存储类型允许你指定日志记录器的名称和日志级别。

```yml
plugins.security.audit.config.log4j.logger_name: audit
plugins.security.audit.config.log4j.level: INFO
```

默认情况下，Security 插件使用日志记录器名称 `audit` 并在 `INFO` 级别记录事件。审计事件以 JSON 格式存储。
