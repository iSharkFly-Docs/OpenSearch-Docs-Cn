---
layout: default
title: 正则表达式条件
parent: 条件执行
nav_order: 70
---

# 正则表达式条件

摄取管道支持使用正则表达式（regex）和 Painless 脚本语言的条件逻辑。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。这允许基于文本字段的结构和内容进行细粒度控制，以确定哪些文档被处理。可以在 `if` 参数中使用正则表达式来评估字符串模式。这对于匹配 IP 格式、验证电子邮件地址、识别 UUID 或处理具有特定关键字的日志特别有用。

正则表达式的评估可能很昂贵。为了限制它们的 CPU 消耗，OpenSearch 根据 `script.painless.regex.enabled` 和 `script.painless.regex.limit-factor` 设置限制 Painless 正则表达式可以读取的字符数。有关更多信息，请参阅[控制正则表达式]({{site.url}}{{site.baseurl}}/scripting/painless/#controlling-regular-expressions)。

## 示例：电子邮件域过滤

以下管道使用正则表达式识别来自 `@example.com` 电子邮件域的用户，并相应地标记这些文档：

```json
PUT _ingest/pipeline/tag_example_com_users
{
  "processors": [
    {
      "set": {
        "field": "user_domain",
        "value": "example.com",
        "if": "ctx.email != null && ctx.email =~ /@example\\.com$/"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下请求模拟管道：

```json
POST _ingest/pipeline/tag_example_com_users/_simulate
{
  "docs": [
    { "_source": { "email": "alice@example.com" } },
    { "_source": { "email": "bob@another.com" } }
  ]
}
```
{% include copy-curl.html %}

只有第一个文档添加了 `user_domain`：

```json
{
  "docs": [
    {
      "doc": {
        "_source": {
          "email": "alice@example.com",
          "user_domain": "example.com"
        }
      }
    },
    {
      "doc": {
        "_source": {
          "email": "bob@another.com"
        }
      }
    }
  ]
}
```

## 示例：检测 IPv6 地址

以下管道使用正则表达式识别和标记 IPv6 格式的地址：

```json
PUT _ingest/pipeline/ipv6_flagger
{
  "processors": [
    {
      "set": {
        "field": "ip_type",
        "value": "IPv6",
        "if": "ctx.ip != null && ctx.ip =~ /^[a-fA-F0-9:]+$/ && ctx.ip.contains(':')"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下请求模拟管道：

```json
POST _ingest/pipeline/ipv6_flagger/_simulate
{
  "docs": [
    { "_source": { "ip": "2001:0db8:85a3:0000:0000:8a2e:0370:7334" } },
    { "_source": { "ip": "192.168.0.1" } }
  ]
}
```
{% include copy-curl.html %}

第一个文档包含添加的设置为 `IPv6` 的 `ip_type` 字段：

```json
{
  "docs": [
    {
      "doc": {
        "_source": {
          "ip": "2001:0db8:85a3:0000:0000:8a2e:0370:7334",
          "ip_type": "IPv6"
        }
      }
    },
    {
      "doc": {
        "_source": {
          "ip": "192.168.0.1"
        }
      }
    }
  ]
}
```

## 示例：验证 UUID 字符串

以下管道使用正则表达式验证 `session_id` 字段是否包含有效的 UUID：

```json
PUT _ingest/pipeline/uuid_checker
{
  "processors": [
    {
      "set": {
        "field": "valid_uuid",
        "value": true,
        "if": "ctx.session_id != null && ctx.session_id =~ /^[a-f0-9]{8}-[a-f0-9]{4}-4[a-f0-9]{3}-[89ab][a-f0-9]{3}-[a-f0-9]{12}$/"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下请求模拟管道：

```json
POST _ingest/pipeline/uuid_checker/_simulate
{
  "docs": [
    { "_source": { "session_id": "550e8400-e29b-41d4-a716-446655440000" } },
    { "_source": { "session_id": "invalid-uuid-1234" } }
  ]
}
```
{% include copy-curl.html %}

第一个文档被标记为新的 `valid_uuid` 字段：

```json
{
  "docs": [
    {
      "doc": {
        "_source": {
          "session_id": "550e8400-e29b-41d4-a716-446655440000",
          "valid_uuid": true
        }
      }
    },
    {
      "doc": {
        "_source": {
          "session_id": "invalid-uuid-1234"
        }
      }
    }
  ]
}
```

## 使用字符串方法进行简单匹配

字符串方法的评估比正则表达式成本更低。当字符串方法可以执行相同的匹配时，请使用字符串方法。例如，以下条件等效于[电子邮件域示例](#example-email-domain-filtering)，但使用 `endsWith` 方法：

```json
PUT _ingest/pipeline/tag_example_com_users
{
  "processors": [
    {
      "set": {
        "field": "user_domain",
        "value": "example.com",
        "if": "ctx.email != null && ctx.email.endsWith('@example.com')"
      }
    }
  ]
}
```
{% include copy-curl.html %}

其他可以替代常见正则表达式的字符串方法包括 `startsWith` 和 `contains`。
