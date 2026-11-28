---
layout: default
title: 系统索引
parent: 配置
nav_order: 4
redirect_from:
 - /security-plugin/configuration/system-indices/
---

# 系统索引

默认情况下，OpenSearch 有一个受保护的系统索引 `.opendistro_security`，用于存储 Security 配置 YAML 文件。你使用 [securityadmin.sh]({{site.url}}{{site.baseurl}}/security/configuration/security-admin/) 创建此索引。即使用户账户具有所有索引的读取权限，你也无法直接访问此系统索引中的数据。

相反，你首先需要使用[管理员证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/#configuring-admin-certificates)进行身份验证才能获得访问权限：

```bash
curl -k --cert ./kirk.pem --key ./kirk-key.pem -XGET 'https://localhost:9200/.opendistro_security/_search'
```

安装 Security 后，演示配置会自动创建 `.opendistro_security` 系统索引。它还会为与 Security 插件集成的各种 OpenSearch 插件添加其他几个索引：

```yml
plugins.security.system_indices.enabled: true
plugins.security.system_indices.indices: [".opendistro-alerting-config", ".opendistro-alerting-alert*", ".opendistro-anomaly-results*", ".opendistro-anomaly-detector*", ".opendistro-anomaly-checkpoints", ".opendistro-anomaly-detection-state", ".opendistro-reports-*", ".opendistro-notifications-*", ".opendistro-notebooks", ".opendistro-asynchronous-search-response*"]
```

你可以在 `opensearch.yml` 中添加其他系统索引。删除系统索引的另一种方法是在每个节点上从 `plugins.security.system_indices.indices` 列表中删除它并重启 OpenSearch。
