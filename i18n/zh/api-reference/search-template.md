---
layout: default
title: 搜索模板
nav_order: 80
redirect_from:
  - /opensearch/search-template/
  - /search-plugins/search-template/
---

# 搜索模板

你可以将全文查询转换为搜索模板，以接受用户输入并将其动态插入到查询中。

例如，如果你使用 OpenSearch 作为应用程序或网站的后端搜索引擎，你可以从搜索栏或表单字段接收用户查询，并将它们作为参数传递到搜索模板中。这样，创建 OpenSearch 查询的语法就对最终用户隐藏了。

当你编写代码将用户输入转换为 OpenSearch 查询时，可以使用搜索模板简化代码。如果需要向搜索查询添加字段，只需修改模板而无需更改代码。

搜索模板使用 Mustache 语言。有关所有语法选项的列表，请参阅 [Mustache 手册](https://mustache.github.io/mustache.5.html)。
{: .note }

## 创建搜索模板

搜索模板有两个组件：查询和参数。参数是用户输入的值，它们被放入变量中。变量在 Mustache 表示法中用双大括号表示。当在查询中遇到像 `{% raw %}{{var}}{% endraw %}` 这样的变量时，OpenSearch 会转到 `params` 部分，查找名为 `var` 的参数，并用指定的值替换它。

你可以编写应用程序代码，询问用户想要搜索什么，然后在运行时将该值插入 `params` 对象中。

此命令定义了一个搜索模板，用于按名称查找剧本。查询中的 `{% raw %}{{play_name}}{% endraw %}` 被值 `Henry IV` 替换：

```json
GET _search/template
{
  "source": {
    "query": {
      "match": {
        "play_name": "{% raw %}{{play_name}}{% endraw %}"
      }
    }
  },
  "params": {
    "play_name": "Henry IV"
  }
}
```

此模板在整个集群上运行搜索。
要在特定索引上运行此搜索，请将索引名称添加到请求中：

```json
GET shakespeare/_search/template
```

指定 `from` 和 `size` 参数：

```json
GET _search/template
{
  "source": {
    "from": "{% raw %}{{from}}{% endraw %}",
    "size": "{% raw %}{{size}}{% endraw %}",
    "query": {
      "match": {
        "play_name": "{% raw %}{{play_name}}{% endraw %}"
      }
    }
  },
  "params": {
    "play_name": "Henry IV",
    "from": 10,
    "size": 10
  }
}
```

为了改善搜索体验，你可以定义默认值，这样用户就不必指定每个可能的参数。如果参数未在 `params` 部分中定义，OpenSearch 会使用默认值。

为变量 `var` 定义默认值的语法如下：

```json
{% raw %}{{var}}{{^var}}default value{{/var}}{% endraw %}
```

此命令将 `from` 的默认值设置为 10，`size` 的默认值设置为 10：

```json
GET _search/template
{
  "source": {
    "from": "{% raw %}{{from}}{{^from}}10{{/from}}{% endraw %}",
    "size": "{% raw %}{{size}}{{^size}}10{{/size}}{% endraw %}",
    "query": {
      "match": {
        "play_name": "{% raw %}{{play_name}}{% endraw %}"
      }
    }
  },
  "params": {
    "play_name": "Henry IV"
  }
}
```


## 保存和执行搜索模板

在搜索模板按你想要的方式工作后，你可以将该模板的源保存为脚本，使其可重用于不同的输入参数。

将搜索模板保存为脚本时，需要将 `lang` 参数指定为 `mustache`：

```json
POST _scripts/play_search_template
{
  "script": {
    "lang": "mustache",
    "source": {
      "from": "{% raw %}{{from}}{{^from}}0{{/from}}{% endraw %}",
      "size": "{% raw %}{{size}}{{^size}}10{{/size}}{% endraw %}",
      "query": {
        "match": {
          "play_name": "{{play_name}}"
        }
      }
    },
    "params": {
      "play_name": "Henry IV"
    }
  }
}
```

现在你可以通过引用其 `id` 参数来重用模板。
你可以为不同的输入值重用此源模板。

```json
GET _search/template
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV",
    "from": 0,
    "size": 1
  }
}
```
#### 示例输出

```json
{
  "took": 7,
  "timed_out": false,
  "_shards": {
    "total": 6,
    "successful": 6,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 3205,
      "relation": "eq"
    },
    "max_score": 3.641852,
    "hits": [
      {
        "_index": "shakespeare",
        "_type": "_doc",
        "_id": "4",
        "_score": 3.641852,
        "_source": {
          "type": "line",
          "line_id": 5,
          "play_name": "Henry IV",
          "speech_number": 1,
          "line_number": "1.1.2",
          "speaker": "KING HENRY IV",
          "text_entry": "Find we a time for frighted peace to pant,"
        }
      }
    ]
  }
}
```

如果你有一个存储的模板并想要验证它，请使用 `render` 操作：

```json
POST _render/template
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV"
  }
}
```

#### 示例输出

```json
{
  "template_output": {
    "from": "0",
    "size": "10",
    "query": {
      "match": {
        "play_name": "Henry IV"
      }
    }
  }
}
```

支持以下渲染操作：

```json
GET /_render/template
POST /_render/template
GET /_render/template/<id>
POST /_render/template/<id>
```

## 使用搜索模板进行高级参数转换

在 Mustache 中，你有很多不同的语法选项来转换输入参数到查询中。
你可以指定条件、运行循环、连接数组、将数组转换为 JSON 等。

### 条件

在 Mustache 中使用 section 标签来表示条件：

```json
{% raw %}{{#var}}var{{/var}}{% endraw %}
```

当 `var` 是布尔值时，此语法充当 `if` 条件。`{% raw %}{{#var}}{% endraw %}` 和 `{% raw %}{{/var}}{% endraw %}` 标签仅在 `var` 计算为 `true` 时才插入它们之间的值。

使用 section 标签会使你的 JSON 无效，因此你必须以字符串格式编写查询。

此命令仅在 `limit` 参数设置为 `true` 时才在查询中包含 `size` 参数。
在以下示例中，`limit` 参数为 `true`，因此 `size` 参数被激活。结果，你只会得到两个文档。

```json
GET _search/template
{
  "source": "{% raw %}{ {{#limit}} \"size\": \"{{size}}\", {{/limit}}  \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
  "params": {
    "play_name": "Henry IV",
    "limit": true,
    "size": 2
  }
}
```

你还可以设计 `if-else` 条件。
如果 `limit` 为 `true`，此命令将 `size` 设置为 `2`。否则，将 `size` 设置为 `10`。

```json
GET _search/template
{
  "source": "{% raw %}{ {{#limit}} \"size\": \"2\", {{/limit}} {{^limit}} \"size\": \"10\", {{/limit}} \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
  "params": {
    "play_name": "Henry IV",
    "limit": true
  }
}
```

### 循环

你还可以使用 section 标签来实现 for each 循环：

```
{% raw %}{{#var}}{{.}}}{{/var}}{% endraw %}
```

当 `var` 是数组时，搜索模板会遍历它并创建 `terms` 查询。

```json
GET _search/template
{
  "source": "{% raw %}{\"query\":{\"terms\":{\"play_name\":[\"{{#play_name}}\",\"{{.}}\",\"{{/play_name}}\"]}}}{% endraw %}",
  "params": {
    "play_name": [
      "Henry IV",
      "Othello"
    ]
  }
}
```

此模板渲染为：

```json
GET _search/template
{
  "source": {
    "query": {
      "terms": {
        "play_name": [
          "Henry IV",
          "Othello"
        ]
      }
    }
  }
}
```

### 连接

你可以使用 `join` 标签来连接数组的值（用逗号分隔）：

```json
GET _search/template
{
  "source": {
    "query": {
      "match": {
        "text_entry": "{% raw %}{{#join}}{{text_entry}}{{/join}}{% endraw %}"
      }
    }
  },
  "params": {
    "text_entry": [
      "To be",
      "or not to be"
    ]
  }
}
```

渲染为：

```json
GET _search/template
{
  "source": {
    "query": {
      "match": {
        "text_entry": "{0=To be, 1=or not to be}"
      }
    }
  }
}
```

### 转换为 JSON

你可以使用 `toJson` 标签将参数转换为其 JSON 表示：

```json
GET _search/template
{
  "source": "{\"query\":{\"bool\":{\"must\":[{\"terms\": {\"text_entries\": {% raw %}{{#toJson}}text_entries{{/toJson}}{% endraw %} }}] }}}",
  "params": {
    "text_entries": [
        { "term": { "text_entry" : "love" } },
        { "term": { "text_entry" : "soldier" } }
    ]
  }
}
```

渲染为：

```json
GET _search/template
{
  "source": {
    "query": {
      "bool": {
        "must": [
          {
            "terms": {
              "text_entries": [
                {
                  "term": {
                    "text_entry": "love"
                  }
                },
                {
                  "term": {
                    "text_entry": "soldier"
                  }
                }
              ]
            }
          }
        ]
      }
    }
  }
}
```

## 多个搜索模板

你可以使用 `msearch` 操作将多个搜索模板捆绑在一起，并在单个请求中将它们发送到 OpenSearch 集群。
这节省了网络往返时间，因此与独立请求相比，你可以更快地获得响应。

```json
GET _msearch/template
{"index":"shakespeare"}
{"id":"if_search_template","params":{"play_name":"Henry IV","limit":false,"size":2}}
{"index":"shakespeare"}
{"id":"play_search_template","params":{"play_name":"Henry IV"}}
```

## 管理搜索模板

要列出所有脚本，请运行以下命令：

```json
GET _cluster/state/metadata?pretty&filter_path=**.stored_scripts
```

要检索特定的搜索模板，请运行以下命令：

```json
GET _scripts/<name_of_search_template>
```

要删除搜索模板，请运行以下命令：

```json
DELETE _scripts/<name_of_search_template>
```

---
