---
layout: default
title: 长时间运行的操作通知
nav_order: 65
redirect_from:
  - /im-plugin/notifications-settings/
---

# 长时间运行的操作通知

OpenSearch 中某些索引管理操作可能需要很长时间才能完成。对于这些长时间运行的操作，你可以配置通知以便在操作完成时收到提醒，而不是持续检查状态。

---

#### 目录
1. TOC
{:toc}


---

## 支持的操作

以下长时间运行的操作支持通知：

- `_reindex`
- `_forcemerge`
- `_open`

## 配置通知

要为长时间运行的操作配置通知，请在 `opensearch.yml` 配置文件中添加以下设置：

### 重新索引通知

```yaml
reindex.lro.notification.enabled: true
reindex.lro.notification.channel.id: "my-notification-channel"
```

### 强制合并通知

```yaml
indices.forcemerge.lro.notification.enabled: true
indices.forcemerge.lro.notification.channel.id: "my-notification-channel"
```

### 打开索引通知

```yaml
indices.open.lro.notification.enabled: true
indices.open.lro.notification.channel.id: "my-notification-channel"
```

## 通知渠道

在使用长时间运行的操作通知之前，你需要创建一个通知渠道。通知渠道在通知插件中配置。

以下示例创建一个名为 `my-slack-channel` 的 Slack 通知渠道：

```json
POST _plugins/_notifications/configs
{
  "config_id": "my-slack-channel",
  "name": "My Slack channel",
  "config": {
    "name": "My Slack channel",
    "description": "A Slack channel for LRO notifications",
    "config_type": "slack",
    "is_enabled": true,
    "slack": {
      "url": "https://hooks.slack.com/services/xxx/xxx/xxx"
    }
  }
}
```
{% include copy-curl.html %}

有关创建通知渠道的更多信息，请参阅[通知插件]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)文档。

## 通知格式

当长时间运行的操作完成时，通知包含以下信息：

- 操作类型（例如 `reindex`、`forcemerge`、`open`）
- 操作状态（成功或失败）
- 任务 ID
- 操作详情（如受影响的索引）
- 失败原因（如果适用）

## 动态设置

你还可以使用集群设置 API 动态启用或禁用通知：

```json
PUT _cluster/settings
{
  "persistent": {
    "reindex.lro.notification.enabled": true,
    "reindex.lro.notification.channel.id": "my-notification-channel"
  }
}
```
{% include copy-curl.html %}

## 通知阈值

默认情况下，只有运行时间超过特定阈值的操作才会发送通知。你可以在 `opensearch.yml` 中配置此阈值：

```yaml
reindex.lro.notification.threshold.ms: 60000
indices.forcemerge.lro.notification.threshold.ms: 60000
indices.open.lro.notification.threshold.ms: 60000
```

这些设置以毫秒为单位指定阈值。在上面的示例中，只有运行时间超过 60 秒的操作才会发送通知。
