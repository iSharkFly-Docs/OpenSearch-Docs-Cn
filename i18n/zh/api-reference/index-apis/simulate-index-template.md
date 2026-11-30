---
layout: default
title: 模拟索引模板
parent: 索引模板
grand_parent: 索引 API
nav_order: 50
---

# 模拟索引模板 API
**引入版本 1.0**
{: .label .label-purple }

您可以使用模拟索引模板 API 来预览索引模板将如何应用于索引，或在创建索引模板之前模拟它。

## 端点

```json
POST /_index_template/_simulate
POST /_index_template/_simulate/{template_name}
POST /_index_template/_simulate_index/{index_name}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `template_name` | String | 要模拟的索引模板的名称。 |
| `index_name` | String | 用于模拟模板解析的索引名称。 |

## 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index_patterns` | Array | 模板应用的索引模式。 |
| `template` | Object | 模板定义。 |
| `template.settings` | Object | 要应用的索引设置。 |
| `template.mappings` | Object | 要应用的字段映射。 |
| `template.aliases` | Object | 要应用的别名。 |
| `priority` | Integer | 模板的优先级值，用于确定当多个模板匹配索引时应用哪个模板。较高的值优先。 |
| `version` | Integer | 模板版本。 |
| `_meta` | Object | 模板的元数据。 |

### 示例请求：模拟模板

使用以下请求在不创建模板的情况下模拟它：

<!-- spec_insert_start
component: example_code
rest: POST /_index_template/_simulate_index/logs-sim-1
-->
{% capture step1_rest %}
POST /_index_template/_simulate_index/logs-sim-1
{% endcapture %}

{% capture step1_python %}


response = client.indices.simulate_index_template(
  name = "logs-sim-1"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：模拟命名模板
<!-- spec_insert_start
component: example_code
rest: POST /_index_template/_simulate/template_for_simulation
-->
{% capture step1_rest %}
POST /_index_template/_simulate/template_for_simulation
{% endcapture %}

{% capture step1_python %}


response = client.indices.simulate_template(
  name = "template_for_simulation"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->
您可以通过指定模板名称来模拟特定模板。

首先，使用以下请求创建一个名为 `template_for_simulation` 的模板：

<!-- spec_insert_start
component: example_code
rest: PUT /_index_template/template_for_simulation
body: |
{
  "index_patterns": ["logs-sim-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "timestamp": {
          "type": "date"
        },
        "message": {
          "type": "text"
        },
        "level": {
          "type": "keyword"
        }
      }
    }
  },
  "priority": 10,
  "version": 1,
  "_meta": {
    "description": "Template used for simulation example",
    "owner": "Docs Team"
  }
}
-->
{% capture step1_rest %}
PUT /_index_template/template_for_simulation
{
  "index_patterns": [
    "logs-sim-*"
  ],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "timestamp": {
          "type": "date"
        },
        "message": {
          "type": "text"
        },
        "level": {
          "type": "keyword"
        }
      }
    }
  },
  "priority": 10,
  "version": 1,
  "_meta": {
    "description": "Template used for simulation example",
    "owner": "Docs Team"
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_index_template(
  name = "template_for_simulation",
  body =   {
    "index_patterns": [
      "logs-sim-*"
    ],
    "template": {
      "settings": {
        "number_of_shards": 1,
        "number_of_replicas": 1
      },
      "mappings": {
        "properties": {
          "timestamp": {
            "type": "date"
          },
          "message": {
            "type": "text"
          },
          "level": {
            "type": "keyword"
          }
        }
      }
    },
    "priority": 10,
    "version": 1,
    "_meta": {
      "description": "Template used for simulation example",
      "owner": "Docs Team"
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

现在您可以模拟名为 `template_for_simulation` 的模板：

<!-- spec_insert_start
component: example_code
rest: POST /_index_template/_simulate/template_for_simulation
-->
{% capture step1_rest %}
POST /_index_template/_simulate/template_for_simulation
{% endcapture %}

{% capture step1_python %}


response = client.indices.simulate_template(
  name = "template_for_simulation"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：在特定索引上模拟模板

在特定索引名称上模拟模板对于解决冲突或调试模板之间的优先级问题特别有用。
以下请求演示了如何将所有适用的模板（具有重叠的索引模式）应用于名为 `logs-sim-1` 的索引：

<!-- spec_insert_start
component: example_code
rest: POST /_index_template/_simulate_index/logs-sim-1
-->
{% capture step1_rest %}
POST /_index_template/_simulate_index/logs-sim-1
{% endcapture %}

{% capture step1_python %}


response = client.indices.simulate_index_template(
  name = "logs-sim-1"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "template": {
    "settings": {
      "index": {
        "number_of_shards": "1",
        "number_of_replicas": "1"
      }
    },
    "mappings": {
      "properties": {
        "level": {
          "type": "keyword"
        },
        "message": {
          "type": "text"
        },
        "timestamp": {
          "type": "date"
        }
      }
    },
    "aliases": {}
  },
  "overlapping": []
}
```

## 响应体字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `template` | Object | 应用的模板。 |
| `template.settings` | Object | 解析的索引设置。 |
| `template.mappings` | Object | 解析的字段映射。 |
| `template.aliases` | Object | 解析的别名。 |
| `overlapping` | Array | 匹配相同索引模式但未应用的其他索引模板列表。 |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/index_template/simulate`。
