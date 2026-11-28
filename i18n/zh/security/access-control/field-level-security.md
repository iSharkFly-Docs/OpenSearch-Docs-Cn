---
layout: default
title: 字段级安全
parent: 访问控制
nav_order: 90
redirect_from:
 - /security/access-control/field-level-security/
 - /security-plugin/access-control/field-level-security/
---

# 字段级安全

字段级安全让你可以控制用户可以看到哪些文档字段。与[文档级安全]({{site.url}}{{site.baseurl}}/security/access-control/document-level-security/)一样，你可以在角色内按索引控制访问。

开始使用文档级和字段级安全的最简单方法是打开 OpenSearch Dashboards 并选择 **Security**。然后选择 **Roles**，创建一个新角色，并查看 **Index permissions** 部分。

---

#### 目录
1. TOC
{:toc}


---

## 包含或排除字段

配置字段级安全时有两个选项：包含或排除字段。如果你包含字段，用户在检索文档时*只能*看到这些字段。例如，如果你包含 `actors`、`title` 和 `year` 字段，搜索结果可能如下所示：

```json
{
  "_index": "movies",
  "_source": {
    "year": 2013,
    "title": "Rush",
    "actors": [
      "Daniel Brühl",
      "Chris Hemsworth",
      "Olivia Wilde"
    ]
  }
}
```

如果你排除字段，用户在检索文档时可以看到除这些字段以外的所有内容。例如，如果你排除这些相同的字段，同一搜索结果可能如下所示：

```json
{
  "_index": "movies",
  "_source": {
    "directors": [
      "Ron Howard"
    ],
    "plot": "A re-creation of the merciless 1970s rivalry between Formula One rivals James Hunt and Niki Lauda.",
    "genres": [
      "Action",
      "Biography",
      "Drama",
      "Sport"
    ]
  }
}
```

你可以使用包含或排除来实现相同的结果，因此请选择对你的用例有意义的方式。混合使用两者没有意义，也不受支持。

你可以使用 OpenSearch Dashboards、`roles.yml` 和 REST API 指定字段级安全设置。

- 要在 `roles.yml` 或 REST API 中排除字段，请在字段名称前添加 `~`。
- 字段名称支持通配符（`*`）。

  通配符对于排除*子字段*特别有用。例如，如果你索引一个包含字符串的文档（例如 `{"title": "Thor"}`），OpenSearch 会创建一个 `text` 类型的 `title` 字段，但它还会创建一个 `keyword` 类型的 `title.keyword` 子字段。在此示例中，为了防止未经授权访问 `title` 字段中的数据，你还必须排除 `title.keyword` 子字段。使用 `title*` 匹配所有以 `title` 开头的字段。


### OpenSearch Dashboards

1. 选择一个角色并 **Add index permission**。
1. 选择一个索引模式。
1. 在 **Field level security** 下，使用下拉菜单选择你首选的选项。然后指定一个或多个字段并按 Enter。


### roles.yml

```yml
someonerole:
  cluster: []
  indices:
    movies:
      '*':
      - "READ"
      _fls_:
      - "~actors"
      - "~title"
      - "~year"
```

### REST API

请参阅[创建角色]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-role)。


## 与多个角色的交互

如果你将用户映射到多个角色，我们建议这些角色对每个索引使用包含*或*排除语句。Security 插件使用 `AND` 运算符评估字段级安全设置，因此组合包含和排除语句可能导致两种行为都无法正常工作。

例如，在 `movies` 索引中，如果你在一个角色中包含 `actors`、`title` 和 `year`，在另一个角色中排除 `actors`、`title` 和 `genres`，然后将两个角色都映射到同一用户，搜索结果可能如下所示：

```json
{
  "_index": "movies",
  "_source": {
    "year": 2013,
    "directors": [
      "Ron Howard"
    ],
    "plot": "A re-creation of the merciless 1970s rivalry between Formula One rivals James Hunt and Niki Lauda."
  }
}
```


## 与文档级安全的交互

[文档级安全]({{site.url}}{{site.baseurl}}/security/access-control/document-level-security/)依赖于 OpenSearch 查询，这意味着查询中的所有字段必须可见才能使其正常工作。如果你将字段级安全与文档级安全结合使用，请确保不要限制对文档级安全使用的字段的访问。
