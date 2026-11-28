---
layout: default
title: CAT 别名
parent: CAT API
redirect_from:
- /opensearch/rest-api/cat/cat-aliases/

nav_order: 1
has_children: false
---

# CAT 别名
**1.0 版本引入**
{: .label .label-purple }

CAT 别名操作列出别名到索引的映射，以及路由和过滤信息。

## 示例

```json
GET _cat/aliases?v
```
{% include copy-curl.html %}

要将信息限制为特定别名，请在查询后添加别名名称：

```json
GET _cat/aliases/<alias>?v
```
{% include copy-curl.html %}

如果你想获取多个别名的信息，请用逗号分隔别名名称：

```json
GET _cat/aliases/alias1,alias2,alias3
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/aliases/<alias>
GET _cat/aliases
```


## URL 参数

所有 CAT 别名 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从主节点返回。默认为 false。
expand_wildcards | 枚举 | 将通配符表达式展开为具体索引。用逗号组合多个值。支持的值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认为 `open`。

## 响应

以下响应显示 `alias1` 引用 `movies` 索引并配置了过滤器：

```json
alias   | index     | filter  | routing.index | routing.search  | is_write_index
alias1  | movies    |   *     |      -        |       -         |      -
.opensearch-dashboards | .opensearch-dashboards_1 |   -     |      -        |       -         |      -
```

要了解有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/opensearch/index-alias)。
