---
layout: default
title: 审计日志
nav_order: 125
has_children: true
has_toc: false
redirect_from:
  - /security/audit-logs/index/
  - /security-plugin/audit-logs/index/
---

# 审计日志

---

<details markdown="block">
  <summary>
    目录
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

审计日志让你可以跟踪对 OpenSearch 集群的访问，对于合规性目的或在安全漏洞发生后非常有用。你可以配置要记录的类别、记录消息的详细级别以及存储日志的位置。

审计日志默认禁用。要启用审计日志：

1. 在每个节点的 `opensearch.yml` 中添加以下行：

   ```yml
   plugins.security.audit.type: internal_opensearch
   ```

   此设置将审计日志存储在当前集群上。有关其他存储选项，请参阅[审计日志存储类型]({{site.url}}{{site.baseurl}}/security/audit-logs/storage-types/)。

2. 重启每个节点。

完成此初始设置后，你可以使用 OpenSearch Dashboards 来管理审计日志类别和其他设置。在 OpenSearch Dashboards 中，选择**安全**，然后选择**审计日志**。

另一种方法是在 `audit.yml` 和 `opensearch.yml` 文件中指定审计日志的初始设置（使用哪个文件取决于设置——请参阅[审计日志设置](#审计日志设置)）。之后，你可以使用 Dashboards 或[审计日志]({{site.url}}{{site.baseurl}}/security/access-control/api/#audit-logs) API 来管理和更新设置。


## 跟踪的事件

审计日志以两种方式记录事件：HTTP 请求（REST）和传输层。下表提供了跟踪事件的描述以及它们是否在 REST 或传输层上记录。

事件 | 在 REST 上记录 | 在传输上记录 | 描述
:--- | :--- | :--- | :---
`FAILED_LOGIN` | 是 | 是 | 请求的凭据无法验证，很可能是因为用户不存在或密码不正确。
`AUTHENTICATED` | 是 | 是 | 用户成功通过身份验证。
`MISSING_PRIVILEGES` | 否 | 是 | 用户没有发出请求所需的权限。
`GRANTED_PRIVILEGES` | 否 | 是 | 用户成功向 OpenSearch 发出请求。
`SSL_EXCEPTION` | 是 | 是 | 尝试在没有有效 SSL/TLS 证书的情况下访问 OpenSearch。
`opensearch_SECURITY_INDEX_ATTEMPT` | 否 | 是 | 尝试在没有所需权限或 TLS 管理员证书的情况下修改 Security 插件的内部用户和权限索引。
`BAD_HEADERS` | 是 | 是 | 尝试使用 Security 插件内部头伪造对 OpenSearch 的请求。


## 审计日志设置

以下默认日志设置适用于大多数用例。但是，你可以更改设置以节省存储空间或调整信息以满足你的确切需求。


### audit.yml 中的设置

以下设置存储在 `audit.yml` 文件中。


#### 排除类别

要排除类别，请在以下设置中列出它们：

```yml
plugins.security.audit.config.disabled_rest_categories: <禁用的类别>
plugins.security.audit.config.disabled_transport_categories: <禁用的类别>
```

例如：

```yml
plugins.security.audit.config.disabled_rest_categories: AUTHENTICATED, opensearch_SECURITY_INDEX_ATTEMPT
plugins.security.audit.config.disabled_transport_categories: GRANTED_PRIVILEGES
```

如果你想记录所有类别中的事件，请使用 `NONE`：

```yml
plugins.security.audit.config.disabled_rest_categories: NONE
plugins.security.audit.config.disabled_transport_categories: NONE
```


#### 禁用 REST 或传输层

默认情况下，Security 插件在 REST 和传输层上记录事件。你可以禁用任一类型：

```yml
plugins.security.audit.config.enable_rest: false
plugins.security.audit.config.enable_transport: false
```


#### 禁用请求体记录

默认情况下，Security 插件在 REST 和传输层都包含请求体（如果可用）。如果你不需要请求体，可以禁用它：

```yml
plugins.security.audit.config.log_request_body: false
```


#### 记录索引名称

默认情况下，Security 插件记录受请求影响的所有索引。由于索引名称可以是别名并包含通配符/日期模式，Security 插件记录用户提交的索引名称*以及*它解析到的实际索引名称。

例如，如果你使用别名或通配符，审计事件可能如下所示：

```json
audit_trace_indices: [
  "human*"
],
audit_trace_resolved_indices: [
  "humanresources"
]
```

你可以通过设置以下内容来禁用此功能：

```yml
plugins.security.audit.config.resolve_indices: false
```

仅当 `plugins.security.audit.config.log_request_body` 也设置为 `false` 时，此功能才会禁用。
{: .note }


#### 配置批量请求处理

批量请求可以包含许多索引操作。默认情况下，Security 插件只记录单个批量请求，而不是每个单独的操作。

Security 插件可以配置为将每个索引操作作为单独的事件记录：

```yml
plugins.security.audit.config.resolve_bulk_requests: true
```

此更改可能会在审计日志中创建大量事件，因此如果你经常使用 `_bulk` API，我们不建议启用此设置。


#### 排除请求

你可以通过配置传输请求的操作和/或 HTTP 请求路径（REST）来排除某些请求的记录：

```yml
plugins.security.audit.config.ignore_requests: ["indices:data/read/*", "SearchRequest"]
```


#### 排除用户

默认情况下，Security 插件记录所有用户的事件，但排除内部 OpenSearch Dashboards 服务器用户 `kibanaserver`。你可以排除其他用户：

```yml
plugins.security.audit.config.ignore_users:
  - kibanaserver
  - admin
```

如果应记录所有用户的请求，请使用 `NONE`：

```yml
plugins.security.audit.config.ignore_users: NONE
```


#### 排除头

你可以排除敏感头，使其不包含在日志中——例如，`Authorization:` 头：

```yml
plugins.security.audit.config.exclude_sensitive_headers: true
```


### opensearch.yml 中的设置

以下设置存储在 `opensearch.yml` 文件中。


#### 配置审计日志索引名称

默认情况下，Security 插件将审计事件存储在名为 `auditlog-YYYY.MM.dd` 的每日滚动索引中：

```yml
plugins.security.audit.config.index: myauditlogindex
```

在索引名称中使用日期模式来配置每日、每周或每月滚动索引：

```yml
plugins.security.audit.config.index: "'auditlog-'YYYY.MM.dd"
```

有关日期模式格式的参考，请参阅 [Joda DateTimeFormat 文档](https://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormat.html)。


#### （高级）调整线程池

Search 插件异步记录事件，这最大限度地减少了对集群的性能影响。该插件使用固定线程池来记录事件：

```yml
plugins.security.audit.config.threadpool.size: <整数>
```

默认设置为 `10`。将此值设置为 `0` 会禁用线程池，这意味着插件同步记录事件。要设置每个线程的最大队列长度：

```yml
plugins.security.audit.config.threadpool.max_queue_len: 100000
```

## 禁用审计日志

要在启用审计日志后禁用它，请从 `opensearch.yml` 中删除 `plugins.security.audit.type: internal_opensearch` 设置，或在 OpenSearch Dashboards 中关闭**启用审计日志**复选框。
