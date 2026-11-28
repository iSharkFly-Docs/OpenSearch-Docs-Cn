---
layout: default
title: 文档级安全
parent: 访问控制
nav_order: 85
redirect_from:
 - /security/access-control/document-level-security/
 - /security-plugin/access-control/document-level-security/
---

# 文档级安全（DLS）

文档级安全允许你将角色限制为索引中文档的子集。开始使用文档级和字段级安全的最简单方法是打开 OpenSearch Dashboards 并选择 **Security**。然后选择 **Roles**，创建一个新角色，并查看 **Index permissions** 部分。

![OpenSearch Dashboards 中的文档级和字段级安全屏幕]({{site.url}}{{site.baseurl}}/images/security-dls.png)


## 简单角色

文档级安全使用 OpenSearch 查询 DSL 来定义角色授予访问权限的文档。在 OpenSearch Dashboards 中，选择索引模式并在 **Document level security** 部分提供查询：

```json
{
  "bool": {
    "must": {
      "match": {
        "genres": "Comedy"
      }
    }
  }
}
```

此查询指定，要使角色能够访问文档，其 `genres` 字段必须包含 `Comedy`。

对 `_search` API 的典型请求在查询周围包含 `{ "query": { ... } }`，但在这种情况下，你只需要指定查询本身。

在 REST API 中，你将查询作为字符串提供，因此必须转义引号。此角色允许用户读取任何索引中 `public` 字段设置为 `true` 的任何文档：

```json
PUT _plugins/_security/api/roles/public_data
{
  "cluster_permissions": [
    "*"
  ],
  "index_permissions": [{
    "index_patterns": [
      "pub*"
    ],
    "dls": "{\"term\": { \"public\": true}}",
    "allowed_actions": [
      "read"
    ]
  }]
}
```

这些查询可以根据你的需要变得复杂，但我们建议保持简单，以最大限度地减少文档级安全功能对集群的性能影响。
{: .warning }

### 关于文本字段中 Unicode 特殊字符的说明

由于与 Unicode 特殊字符相关的词边界，当包含这些特殊字符之一时，Unicode 标准分析器无法将[文本字段类型]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/text/)值作为整体值进行索引。因此，包含特殊字符的文本字段值被标准分析器解析为由特殊字符分隔的多个值，有效地对其两侧的不同元素进行分词。这可能导致对文档的意外过滤，并可能危及对其访问的控制。

以下示例说明了包含特殊字符的值将被标准分析器不正确解析。在此示例中，值中连字符/减号的存在阻止了分析器区分 `user.id` 的两个不同用户，并将它们解释为同一个：

```json
{
  "bool": {
    "must": {
      "match": {
        "user.id": "User-1"
      }
    }
  }
}
```

```json
{
  "bool": {
    "must": {
      "match": {
        "user.id": "User-2"
      }
    }
  }
}
```

为避免在使用查询 DSL 或 REST API 时出现这种情况，你可以使用自定义分析器或将字段映射为 `keyword`，后者执行精确匹配搜索。请参阅[关键字字段类型]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/keyword/)了解后一种选项。

有关字段类型为 `text` 时应避免的字符列表，请参阅[词边界](https://unicode.org/reports/tr29/#Word_Boundaries)。


## 参数替换

存在许多变量，你可以使用它们根据用户的属性强制执行规则。例如，`${user.name}` 被替换为当前用户的名称。

此规则允许用户读取 `readable_by` 字段中用户名为值的任何文档：

```json
PUT _plugins/_security/api/roles/user_data
{
  "cluster_permissions": [
    "*"
  ],
  "index_permissions": [{
    "index_patterns": [
      "pub*"
    ],
    "dls": "{\"term\": { \"readable_by\": \"${user.name}\"}}",
    "allowed_actions": [
      "read"
    ]
  }]
}
```

此表列出了替换项。

术语 | 替换为
:--- | :---
`${user.name}` | 用户名。
`${user.roles}` | 用户后端角色的逗号分隔、带引号列表。
`${user.securityRoles}` | 用户安全角色的逗号分隔、带引号列表。
`${attr.<TYPE>.<NAME>}` | 为用户定义的名为 `<NAME>` 的属性。`<TYPE>` 是 `internal`、`jwt`、`proxy` 或 `ldap`


## 基于属性的安全

你可以将角色和参数替换与 `terms_set` 查询结合使用以启用基于属性的安全。

> 请注意，索引的 `security_attributes` 需要是 `keyword` 类型。

#### 用户定义

```json
PUT _plugins/_security/api/internalusers/user1
{
  "password": "asdf",
  "backend_roles": ["abac"],
  "attributes": {
    "permissions": "\"att1\", \"att2\", \"att3\""
  }
}
```

#### 角色定义

```json
PUT _plugins/_security/api/roles/abac
{
  "index_permissions": [{
    "index_patterns": [
      "*"
    ],
    "dls": "{\"terms_set\": {\"security_attributes\": {\"terms\": [${attr.internal.permissions}], \"minimum_should_match_script\": {\"source\": \"doc['security_attributes'].length\"}}}}",
    "allowed_actions": [
      "read"
    ]
  }]
}
```
## 在 DLS 中使用术语级查询（TLQ）

你可以使用两种模式之一对文档级安全（DLS）执行术语级查询（TLQ）：自适应或过滤器级别。默认模式是自适应，OpenSearch 会根据是否存在 TLQ 自动在 Lucene 级别或过滤器级别模式之间切换。没有 TLQ 的 DLS 查询在 Lucene 级别模式下执行，而带有 TLQ 的 DLS 查询在过滤器级别模式下执行。

默认情况下，Security 插件检测 DLS 查询是否包含 TLQ，并在运行时自动选择适当的模式。

要了解有关 OpenSearch 查询的更多信息，请参阅[术语级查询]({{site.url}}{{site.baseurl}}/query-dsl/term/index/)。

### 如何在 `opensearch.yml` 中设置 DLS 评估模式

默认情况下，DLS 评估模式设置为 `adaptive`。你也可以在 `opensearch.yml` 中使用 `plugins.security.dls.mode` 设置显式设置模式。在 `opensearch.yml` 中添加一行所需的评估模式。
例如，要将其设置为过滤器级别，请添加此行：
```
plugins.security.dls.mode: filter-level
```

#### DLS 评估模式

| 评估模式 | 参数 | 描述 | 用法 |
:--- | :--- | :--- | :---
Lucene 级别 DLS | `lucene-level` | 此设置使所有 DLS 查询应用于 Lucene 级别。 | Lucene 级别 DLS 直接修改 Lucene 查询和数据结构。这是最有效的模式，但不允许在 DLS 查询中使用某些高级构造，包括 TLQ。
过滤器级别 DLS | `filter-level` | 此设置使所有 DLS 查询应用于过滤器级别。 | 在此模式下，OpenSearch 通过修改 OpenSearch 接收的查询来应用 DLS。这允许在 DLS 查询中使用术语级查询，但你只能使用 `get`、`search`、`mget` 和 `msearch` 操作从受保护的索引检索数据。此外，此模式下跨集群搜索受到限制。
自适应 | `adaptive-level` | 允许 OpenSearch 自动选择模式的默认设置。 | 没有 TLQ 的 DLS 查询在 Lucene 级别模式下执行，而包含 TLQ 的 DLS 查询在过滤器级别模式下执行。

## DLS 和多个角色

OpenSearch 使用逻辑 `OR` 运算符组合所有 DLS 查询。但是，当使用 DLS 的角色与不使用 DLS 的另一个安全角色组合时，查询结果将被过滤以仅显示与第一个角色的 DLS 匹配的文档。此过滤规则也适用于不授予读取文档的角色。

### 何时启用 `plugins.security.dfm_empty_overrides_all`

何时启用 `plugins.security.dfm_empty_overrides_all` 设置取决于你是否要限制用户对没有 DLS 的文档的访问。


为确保访问不受限制，你可以在 `opensearch.yml` 中设置以下配置：

```
plugins.security.dfm_empty_overrides_all: true
```
{% include copy.html %}


以下示例显示了启用 DLS 的角色和未启用 DLS 的角色根据交互具有的访问级别。这些示例可以帮助你决定何时启用 `plugins.security.dfm_empty_overrides_all` 设置。

#### 示例：文档访问

此示例演示了在需要特定用户对文档具有不受限制的访问权限（尽管属于具有受限访问权限的更广泛组）的场景中，启用 `plugins.security.dfm_empty_overrides_all` 是有益的。

**具有 DLS 的角色 A**：此角色授予广泛的用户组，并包括 DLS 以限制对特定文档的访问，如以下权限集所示：

```
{
  "index_permissions": [
    {
      "index_patterns": ["example-index"],
      "dls": "[.. some DLS here ..]",
      "allowed_actions": ["indices:data/read/search"]
    }
  ]
}
```

**不具有 DLS 的角色 B**：此角色专门授予某些用户（如管理员），不包括 DLS，如以下权限集所示：

```
{
  "index_permissions" : [
    {
      "index_patterns" : ["*"],
      "allowed_actions" : ["indices:data/read/search"]
    }
  ]
}
```
{% include copy.html %}

将 `plugins.security.dfm_empty_overrides_all` 设置为 `true` 可确保分配了角色 B 的管理员可以覆盖角色 A 施加的任何 DLS 限制。这允许特定的角色 B 用户访问所有文档，而不管角色 A 的 DLS 限制如何。

#### 示例：搜索模板访问

在此示例中，定义了两个角色，一个具有 DLS，另一个不具有 DLS，授予对搜索模板的访问权限：

**具有 DLS 的角色 A**：

```
{
  "index_permissions": [
    {
      "index_patterns": [
        "example-index"
      ],
      "dls": "[.. some DLS here ..]",
      "allowed_actions": [
        "indices:data/read/search",
      ]
    }
  ]
}
```
{% include copy.html %}

**不具有 DLS 的角色 B**，仅授予对搜索模板的访问权限：

```
{
  "index_permissions" : [
    {
      "index_patterns" : [ "*" ],
      "allowed_actions" : [ "indices:data/read/search/template" ]
    }
  ]
}
```
{% include copy.html %}

当用户同时具有角色 A 和角色 B 权限时，查询结果将根据角色 A 的 DLS 进行过滤，即使角色 B 不使用 DLS。DLS 设置被保留，返回的访问被适当限制。

当用户同时分配了角色 A 和角色 B 并且启用了 `plugins.security.dfm_empty_overrides_all` 设置时，角色 B 的权限将覆盖角色 A 的限制，允许该用户访问所有文档。这确保了在搜索查询响应中不具有 DLS 的角色优先。
