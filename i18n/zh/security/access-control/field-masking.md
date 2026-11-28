---
layout: default
title: 字段掩码
parent: 访问控制
nav_order: 95
redirect_from:
 - /security/access-control/field-masking/
 - /security-plugin/access-control/field-masking/
---

# 字段掩码

如果你不想使用[字段级安全]({{site.url}}{{site.baseurl}}/security/access-control/field-level-security/)从文档中删除字段，可以对其值进行掩码处理。目前，字段掩码仅适用于基于字符串的字段，并用加密哈希替换字段的值。

字段掩码与字段级安全在相同的按角色、按索引基础上协同工作。你可以允许某些角色以明文形式查看敏感字段，而对其他角色进行掩码处理。带有掩码字段的搜索结果可能如下所示：

```json
{
  "_index": "movies",
  "_source": {
    "year": 2013,
    "directors": [
      "Ron Howard"
    ],
    "title": "ca998e768dd2e6cdd84c77015feb29975f9f498a472743f159bec6f1f1db109e"
  }
}
```


## 设置盐值

你在 `opensearch.yml` 中设置盐值（用于哈希数据的随机字符串）：

```yml
plugins.security.compliance.salt: abcdefghijklmnopqrstuvqxyz1234567890
```

属性 | 描述
:--- | :---
`plugins.security.compliance.salt` | 生成哈希值时使用的盐值。必须至少 32 个字符。只允许 ASCII 字符。可选。

设置盐值是可选的，但我们强烈建议设置。


## 配置字段掩码

你可以使用 OpenSearch Dashboards、`roles.yml` 或 REST API 配置字段掩码。

### OpenSearch Dashboards

1. 选择一个角色。
1. 选择一个索引权限。
1. 对于 **Anonymization**，指定一个或多个字段并按 Enter。


### roles.yml

```yml
someonerole:
  index_permissions:
    - index_patterns:
      - 'movies'
      allowed_actions:
        - read
      masked_fields:
        - "title"
        - "genres"
```


### REST API

请参阅[创建角色]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-role)。


## （高级）使用替代哈希算法

默认情况下，Security 插件使用 BLAKE2b 算法，但你可以使用 JVM 提供的任何哈希算法。此列表通常包括 MD5、SHA-1、SHA-384 和 SHA-512。

要指定不同的算法，请在掩码字段后添加它：

```yml
someonerole:
  index_permissions:
    - index_patterns:
      - 'movies'
      allowed_actions:
        - read
      masked_fields:
        - "title::SHA-512"
        - "genres"
```


## （高级）基于模式的字段掩码

你可以使用一个或多个正则表达式和替换字符串来掩码字段，而不是创建哈希。语法是 `<field>::/<regular-expression>/::<replacement-string>`。如果你使用多个正则表达式，结果会从左到右传递，就像 shell 中的管道一样：

```yml
hr_employee:
  index_permissions:
    - index_patterns:
      - 'humanresources'
      allowed_actions:
        - read
      masked_fields:
        - 'lastname::/.*/::*'
        - '*ip_source::/[0-9]{1,3}$/::XXX::/^[0-9]{1,3}/::***'
someonerole:
  index_permissions:
    - index_patterns:
      - 'movies'
      allowed_actions:
        - read
      masked_fields:
        - "title::/./::*"
        - "genres::/^[a-zA-Z]{1,3}/::XXX::/[a-zA-Z]{1,3}$/::YYY"

```

`title` 语句将字段中的每个字符更改为 `*`，因此你仍然可以辨别掩码字符串的长度。`genres` 语句将字符串的前三个字符更改为 `XXX`，将最后三个字符更改为 `YYY`。


## 对审计日志的影响

读取历史功能允许你跟踪对文档中敏感字段的读取访问。例如，你可能跟踪对客户记录的电子邮件字段的访问。对掩码字段的访问被排除在读取历史之外，因为用户只看到了哈希值，而不是字段的明文值。
