---
layout: default
title: 搜索模板
parent: 搜索 API
has_children: true
nav_order: 90
redirect_from:
  - /opensearch/search-template/
  - /search-plugins/search-template/
  - /api-reference/search-template/
  - /api-reference/search-apis/search-template/
---

# 搜索模板 API

您可以将全文查询转换为搜索模板，以接受用户输入并动态将其插入到查询中。

例如，如果您将 OpenSearch 用作应用程序或网站的后端搜索引擎，您可以从搜索栏或表单字段接受用户查询，并将它们作为参数传递到搜索模板中。这样，创建 OpenSearch 查询的语法就从您的最终用户中抽象出来了。

当您编写代码将用户输入转换为 OpenSearch 查询时，可以使用搜索模板简化代码。如果您需要向搜索查询添加字段，可以修改模板而无需更改代码。

搜索模板使用 Mustache 语言。有关所有语法选项的列表,请参阅 [Mustache 手册](https://mustache.github.io/mustache.5.html)。
{: .note }

## 查询参数

`_search/template` 端点接受与搜索 API 相同的查询参数，包括 `typed_keys` 和 `rest_total_hits_as_int`。有关更多信息，请参阅[搜索 API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/)。

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`id` | 字符串 | 要运行的已存储搜索模板的 ID。如果未指定 `source`，则为必需。
`source` | 对象或字符串 | 内联搜索模板。如果模板包含使 JSON 无效的 Mustache 标签，则将模板指定为字符串。如果未指定 `id`，则为必需。
`params` | 对象 | 替换模板中变量的值。
`explain` | 布尔值 | 是否返回有关每个命中得分如何计算的详细信息。默认为 `false`。
`profile` | 布尔值 | 是否返回有关查询执行的时间信息。默认为 `false`。
`search_pipeline` | 字符串 | 要应用于搜索请求的搜索管道的名称。

## 创建搜索模板

搜索模板有两个组件：查询和参数。参数是用户输入的值，这些值被放入变量中。变量在 Mustache 表示法中用双大括号表示。当在查询中遇到像 `{% raw %}{{var}}{% endraw %}` 这样的变量时，OpenSearch 会转到 `params` 部分，查找名为 `var` 的参数，并用指定的值替换它。

您可以编写应用程序代码来询问用户想要搜索什么，然后在运行时将该值插入到 `params` 对象中。

此页面上的示例使用 `shakespeare` 索引。要尝试它们，首先创建索引：

```json
PUT /shakespeare
{
  "mappings": {
    "properties": {
      "line_id": { "type": "integer" },
      "play_name": { "type": "keyword" },
      "speech_number": { "type": "integer" },
      "speaker": { "type": "keyword" },
      "text_entry": { "type": "text" }
    }
  }
}
```
{% include copy-curl.html %}

然后将戏剧中的一些台词添加到索引中：

```json
POST /_bulk
{ "index": { "_index": "shakespeare", "_id": "1" } }
{ "line_id": 1, "play_name": "Henry IV", "speech_number": 1, "speaker": "KING HENRY IV", "text_entry": "So shaken as we are, so wan with care," }
{ "index": { "_index": "shakespeare", "_id": "2" } }
{ "line_id": 2, "play_name": "Henry IV", "speech_number": 1, "speaker": "KING HENRY IV", "text_entry": "Find we a time for frighted peace to pant," }
{ "index": { "_index": "shakespeare", "_id": "3" } }
{ "line_id": 3, "play_name": "Henry IV", "speech_number": 1, "speaker": "KING HENRY IV", "text_entry": "And breathe short-winded accents of new broils" }
{ "index": { "_index": "shakespeare", "_id": "4" } }
{ "line_id": 4, "play_name": "Othello", "speech_number": 1, "speaker": "IAGO", "text_entry": "I am not what I am." }
{ "index": { "_index": "shakespeare", "_id": "5" } }
{ "line_id": 5, "play_name": "Hamlet", "speech_number": 1, "speaker": "HAMLET", "text_entry": "To be, or not to be: that is the question:" }
{ "index": { "_index": "shakespeare", "_id": "6" } }
{ "line_id": 6, "play_name": "Romeo and Juliet", "speech_number": 1, "speaker": "ROMEO", "text_entry": "Did my heart love till now? forswear it, sight!" }
{ "index": { "_index": "shakespeare", "_id": "7" } }
{ "line_id": 7, "play_name": "As You Like It", "speech_number": 1, "speaker": "JAQUES", "text_entry": "Then a soldier, full of strange oaths," }
```
{% include copy.html %}

此命令定义了一个搜索模板，通过剧本名称查找剧本。查询中的 `{% raw %}{{play_name}}{% endraw %}` 被值 `Henry IV` 替换：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search/template
body: |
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
-->
{% capture step1_rest %}
GET /shakespeare/_search/template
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
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  index = "shakespeare",
  body =   {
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
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

此模板在 `shakespeare` 索引上运行搜索。要在集群中的所有索引上运行搜索，请从请求中省略索引名称：

<!-- spec_insert_start
component: example_code
rest: GET /_search/template
body: |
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
-->
{% capture step1_rest %}
GET /_search/template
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
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  body =   {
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
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

指定 `from` 和 `size` 参数：

<!-- spec_insert_start
component: example_code
rest: GET /_search/template
body: |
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
-->
{% capture step1_rest %}
GET /_search/template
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
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  body =   {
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
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

为了改善搜索体验，您可以定义默认值，这样用户就不必指定每个可能的参数。如果参数未在 `params` 部分定义，OpenSearch 使用默认值。

为变量 `var` 定义默认值的语法如下：

```
{% raw %}{{var}}{{^var}}default value{{/var}}{% endraw %}
```
{% include copy.html %}

此命令将 `from` 的默认值设置为 10，`size` 的默认值设置为 10：

<!-- spec_insert_start
component: example_code
rest: GET /_search/template
body: |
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
-->
{% capture step1_rest %}
GET /_search/template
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
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  body =   {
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
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 保存和执行搜索模板

在搜索模板按您想要的方式工作后，您可以将该模板的源保存为脚本，使其可用于不同的输入参数。

将搜索模板保存为脚本时，您需要将 `lang` 参数指定为 `mustache`：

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
          "play_name": "{% raw %}{{play_name}}{% endraw %}"
        }
      }
    }
  }
}
```

存储的脚本不保留默认参数值。如果在保存脚本时包含 `params` 对象，OpenSearch 会丢弃它。要在存储的模板中设置默认值，请在模板源中使用 `{% raw %}{{var}}{{^var}}default value{{/var}}{% endraw %}` 语法，如前面请求中的 `from` 和 `size` 所示。

现在您可以通过引用其 `id` 参数来重用模板。您可以为不同的输入值重用此源模板：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search/template
body: |
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV",
    "from": 0,
    "size": 1
  }
}
-->
{% capture step1_rest %}
GET /shakespeare/_search/template
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV",
    "from": 0,
    "size": 1
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  index = "shakespeare",
  body =   {
    "id": "play_search_template",
    "params": {
      "play_name": "Henry IV",
      "from": 0,
      "size": 1
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

响应包含第一个匹配的文档：

```json
{
  "took": 6,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 3,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "shakespeare",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "line_id": 1,
          "play_name": "Henry IV",
          "speech_number": 1,
          "speaker": "KING HENRY IV",
          "text_entry": "So shaken as we are, so wan with care,"
        }
      }
    ]
  },
  "status": 200
}
```

如果您有存储的模板并想要验证它，请使用 `render` 操作：

<!-- spec_insert_start
component: example_code
rest: POST /_render/template
body: |
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV"
  }
}
-->
{% capture step1_rest %}
POST /_render/template
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV"
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.render_search_template(
  body =   {
    "id": "play_search_template",
    "params": {
      "play_name": "Henry IV"
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

有关更多信息，请参阅[渲染模板 API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/render-template/)。

## 使用搜索模板进行高级参数转换

Mustache 中有许多不同的语法选项可将输入参数转换为查询。
您可以指定条件、运行循环、连接数组、将数组转换为 JSON 等。

### 条件

在 Mustache 中使用节标签表示条件：

```json
{% raw %}{{#var}}var{{/var}}{% endraw %}
```
{% include copy.html %}

当 `var` 是布尔值时，此语法充当 `if` 条件。`{% raw %}{{#var}}{% endraw %}` 和 `{% raw %}{{/var}}{% endraw %}` 标签仅在 `var` 计算为 `true` 时插入它们之间放置的值。

使用节标签会使您的 JSON 无效，因此您必须以字符串格式编写查询。

此命令仅在 `limit` 参数设置为 `true` 时才在查询中包含 `size` 参数。
在以下示例中，`limit` 参数为 `true`，因此渲染的查询包括 `size` 设置为 `2`：

<!-- spec_insert_start
component: example_code
rest: POST /_render/template
body: |
{
  "source": "{% raw %}{ {{#limit}} \"size\": \"{{size}}\", {{/limit}}  \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
  "params": {
    "play_name": "Henry IV",
    "limit": true,
    "size": 2
  }
}
-->
{% capture step1_rest %}
POST /_render/template
{
  "source": "{% raw %}{ {{#limit}} \"size\": \"{{size}}\", {{/limit}}  \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
  "params": {
    "play_name": "Henry IV",
    "limit": true,
    "size": 2
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.render_search_template(
  body =   {
    "source": "{% raw %}{ {{#limit}} \"size\": \"{{size}}\", {{/limit}}  \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
    "params": {
      "play_name": "Henry IV",
      "limit": true,
      "size": 2
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

您还可以设计 `if-else` 条件。如果 `limit` 为 `true`，此命令将 `size` 设置为 `2`。否则，它将 `size` 设置为 `10`：

<!-- spec_insert_start
component: example_code
rest: GET /_search/template
body: |
{
  "source": "{% raw %}{ {{#limit}} \"size\": \"2\", {{/limit}} {{^limit}} \"size\": \"10\", {{/limit}} \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
  "params": {
    "play_name": "Henry IV",
    "limit": true
  }
}
-->
{% capture step1_rest %}
GET /_search/template
{
  "source": "{% raw %}{ {{#limit}} \"size\": \"2\", {{/limit}} {{^limit}} \"size\": \"10\", {{/limit}} \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
  "params": {
    "play_name": "Henry IV",
    "limit": true
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  body =   {
    "source": "{% raw %}{ {{#limit}} \"size\": \"2\", {{/limit}} {{^limit}} \"size\": \"10\", {{/limit}} \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}",
    "params": {
      "play_name": "Henry IV",
      "limit": true
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 循环

您还可以使用节标签实现 for-each 循环：

```
{% raw %}{{#var}}{{.}}{{/var}}{% endraw %}
```
{% include copy.html %}

当 `var` 是数组时，标签之间的内容对每个数组元素重复，`{% raw %}{{.}}{% endraw %}` 引用当前元素。写入每个元素后跟逗号的循环会在最后一个元素后留下尾随逗号，这使查询成为无效的 JSON。要将值数组传递给 `terms` 查询，请使用 `toJson` 标签，它将数组转换为 JSON 数组：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search/template
body: |
{
  "source": "{% raw %}{\"query\":{\"terms\":{\"play_name\":{{#toJson}}play_name{{/toJson}}}}}{% endraw %}",
  "params": {
    "play_name": [
      "Henry IV",
      "Othello"
    ]
  }
}
-->
{% capture step1_rest %}
GET /shakespeare/_search/template
{
  "source": "{% raw %}{\"query\":{\"terms\":{\"play_name\":{{#toJson}}play_name{{/toJson}}}}}{% endraw %}",
  "params": {
    "play_name": [
      "Henry IV",
      "Othello"
    ]
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  index = "shakespeare",
  body =   {
    "source": "{% raw %}{\"query\":{\"terms\":{\"play_name\":{{#toJson}}play_name{{/toJson}}}}}{% endraw %}",
    "params": {
      "play_name": [
        "Henry IV",
        "Othello"
      ]
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

当您将此模板发送到[渲染模板 API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/render-template/) 时，响应包含以下查询：

```json
{
  "template_output": {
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

### Join

使用 `join` 标签连接数组的值。默认情况下，值用逗号分隔，没有空格：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search/template
body: |
{
  "source": {
    "query": {
      "match": {
        "text_entry": "{% raw %}{{#join}}text_entry{{/join}}{% endraw %}"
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
-->
{% capture step1_rest %}
GET /shakespeare/_search/template
{
  "source": {
    "query": {
      "match": {
        "text_entry": "{% raw %}{{#join}}text_entry{{/join}}{% endraw %}"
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
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  index = "shakespeare",
  body =   {
    "source": {
      "query": {
        "match": {
          "text_entry": "{% raw %}{{#join}}text_entry{{/join}}{% endraw %}"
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
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

模板渲染以下查询：

```json
{
  "template_output": {
    "query": {
      "match": {
        "text_entry": "To be,or not to be"
      }
    }
  }
}
```

要使用不同的分隔符，请在开始和结束标签中指定它。以下标签用空格分隔值并渲染 `To be or not to be`：

```
{% raw %}{{#join delimiter=' '}}text_entry{{/join delimiter=' '}}{% endraw %}
```
{% include copy.html %}

### 转换为 JSON

使用 `toJson` 标签将参数转换为其 JSON 表示形式。以下请求将 `match` 查询数组作为 `bool` 查询的 `should` 子句传递：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search/template
body: |
{
  "source": "{\"query\":{\"bool\":{\"should\":{% raw %}{{#toJson}}clauses{{/toJson}}{% endraw %}}}}",
  "params": {
    "clauses": [
      { "match": { "text_entry": "love" } },
      { "match": { "text_entry": "soldier" } }
    ]
  }
}
-->
{% capture step1_rest %}
GET /shakespeare/_search/template
{
  "source": "{\"query\":{\"bool\":{\"should\":{% raw %}{{#toJson}}clauses{{/toJson}}{% endraw %}}}}",
  "params": {
    "clauses": [
      {
        "match": {
          "text_entry": "love"
        }
      },
      {
        "match": {
          "text_entry": "soldier"
        }
      }
    ]
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search_template(
  index = "shakespeare",
  body =   {
    "source": "{\"query\":{\"bool\":{\"should\":{% raw %}{{#toJson}}clauses{{/toJson}}{% endraw %}}}}",
    "params": {
      "clauses": [
        {
          "match": {
            "text_entry": "love"
          }
        },
        {
          "match": {
            "text_entry": "soldier"
          }
        }
      ]
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

模板渲染以下查询：

```json
{
  "template_output": {
    "query": {
      "bool": {
        "should": [
          {
            "match": {
              "text_entry": "love"
            }
          },
          {
            "match": {
              "text_entry": "soldier"
            }
          }
        ]
      }
    }
  }
}
```

### URL 编码

使用 `url` 标签对标签之间的内容进行 URL 编码。当模板从用户输入构建 URL 时这很有用：

```json
POST /_render/template
{
  "source": {
    "query": {
      "term": {
        "source_url": "https://example.com/plays?name={% raw %}{{#url}}{{play_name}}{{/url}}{% endraw %}"
      }
    }
  },
  "params": {
    "play_name": "Romeo and Juliet"
  }
}
```
{% include copy-curl.html %}

模板渲染以下查询：

```json
{
  "template_output": {
    "query": {
      "term": {
        "source_url": "https://example.com/plays?name=Romeo+and+Juliet"
      }
    }
  }
}
```

## 多个搜索模板

您可以将多个搜索模板捆绑在一起，并使用 `msearch` 操作在单个请求中将它们发送到 OpenSearch 集群。
这节省了网络往返时间，因此与独立请求相比，您可以更快地获得响应。

以下示例运行两个存储的模板。首先，将[条件](#conditions)部分中的条件模板存储为 `if_search_template`：

```json
POST _scripts/if_search_template
{
  "script": {
    "lang": "mustache",
    "source": "{% raw %}{ {{#limit}} \"size\": \"{{size}}\", {{/limit}}  \"query\":{\"match\":{\"play_name\": \"{{play_name}}\"}}}{% endraw %}"
  }
}
```
{% include copy-curl.html %}

然后在单个请求中运行 `if_search_template` 和 `play_search_template`：

```json
GET _msearch/template
{"index":"shakespeare"}
{"id":"if_search_template","params":{"play_name":"Henry IV","limit":false,"size":2}}
{"index":"shakespeare"}
{"id":"play_search_template","params":{"play_name":"Henry IV"}}
```

有关更多信息，请参阅[多搜索模板 API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/msearch-template/)。

## 管理搜索模板

要列出所有脚本，请运行以下命令：

<!-- spec_insert_start
component: example_code
rest: GET /_cluster/state/metadata?pretty&filter_path=**.stored_scripts
-->
{% capture step1_rest %}
GET /_cluster/state/metadata?pretty&filter_path=**.stored_scripts
{% endcapture %}

{% capture step1_python %}


response = client.cluster.state(
  metric = "metadata",
  params = { "pretty": "true", "filter_path": "**.stored_scripts" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

要检索特定的搜索模板，请运行以下命令：

<!-- spec_insert_start
component: example_code
rest: GET /_scripts/<name_of_search_template>
-->
{% capture step1_rest %}
GET /_scripts/<name_of_search_template>
{% endcapture %}

{% capture step1_python %}


response = client.get_script(
  id = "<name_of_search_template>"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

要删除搜索模板，请运行以下命令：

<!-- spec_insert_start
component: example_code
rest: DELETE /_scripts/<name_of_search_template>
-->
{% capture step1_rest %}
DELETE /_scripts/<name_of_search_template>
{% endcapture %}

{% capture step1_python %}


response = client.delete_script(
  id = "<name_of_search_template>"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 搜索模板 API 操作

以下搜索模板 API 操作可用：

- [多搜索模板]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/msearch-template/)
- [渲染模板]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/render-template/)

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:data/read/search/template`。
