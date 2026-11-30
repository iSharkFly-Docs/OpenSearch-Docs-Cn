---
layout: default
title: 使用索引映射生成数据
nav_order: 15
parent: 合成数据生成
grand_parent: 其他功能
---

# 使用索引映射生成数据

您可以使用 OpenSearch 索引映射生成合成数据。这种方法在自动化和自定义之间提供了平衡。

要使用此方法，请将您的 OpenSearch 索引映射保存到 JSON 文件：

```json
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "description": {
        "type": "text"
      },
      "price": {
        "type": "float"
      },
      "created_at": {
        "type": "date",
        "format": "strict_date_optional_time||epoch_millis"
      },
      "is_available": {
        "type": "boolean"
      },
      "category_id": {
        "type": "integer"
      },
      "tags": {
        "type": "keyword"
      }
    }
  },
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  }
}
```

OpenSearch 基准测试适用于任何有效的索引映射，无论复杂程度如何。您可以提供类似以下的更复杂的映射：

<details markdown="block">
  <summary>
    映射
  </summary>
  {: .text-delta}

```json
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "user": {
        "type": "object",
        "properties": {
          "id": {
            "type": "keyword"
          },
          "email": {
            "type": "keyword"
          },
          "name": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              },
              "completion": {
                "type": "completion"
              }
            },
            "analyzer": "standard"
          },
          "address": {
            "type": "object",
            "properties": {
              "street": {
                "type": "text"
              },
              "city": {
                "type": "keyword"
              },
              "state": {
                "type": "keyword"
              },
              "zip": {
                "type": "keyword"
              },
              "location": {
                "type": "geo_point"
              }
            }
          },
          "preferences": {
            "type": "object",
            "dynamic": true
          }
        }
      },
      "orders": {
        "type": "nested",
        "properties": {
          "id": {
            "type": "keyword"
          },
          "date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "amount": {
            "type": "scaled_float",
            "scaling_factor": 100
          },
          "status": {
            "type": "keyword"
          },
          "items": {
            "type": "nested",
            "properties": {
              "product_id": {
                "type": "keyword"
              },
              "name": {
                "type": "text",
                "fields": {
                  "keyword": {
                    "type": "keyword"
                  }
                }
              },
              "quantity": {
                "type": "short"
              },
              "price": {
                "type": "float"
              },
              "categories": {
                "type": "keyword"
              }
            }
          },
          "shipping_address": {
            "type": "object",
            "properties": {
              "street": {
                "type": "text"
              },
              "city": {
                "type": "keyword"
              },
              "state": {
                "type": "keyword"
              },
              "zip": {
                "type": "keyword"
              },
              "location": {
                "type": "geo_point"
              }
            }
          }
        }
      },
      "activity_log": {
        "type": "nested",
        "properties": {
          "timestamp": {
            "type": "date"
          },
          "action": {
            "type": "keyword"
          },
          "ip_address": {
            "type": "ip"
          },
          "details": {
            "type": "object",
            "enabled": false
          }
        }
      },
      "metadata": {
        "type": "object",
        "properties": {
          "created_at": {
            "type": "date"
          },
          "updated_at": {
            "type": "date"
          },
          "tags": {
            "type": "keyword"
          },
          "source": {
            "type": "keyword"
          },
          "version": {
            "type": "integer"
          }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "english",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          },
          "standard": {
            "type": "text",
            "analyzer": "standard"
          }
        }
      },
      "ranking_scores": {
        "type": "object",
        "properties": {
          "popularity": {
            "type": "float"
          },
          "relevance": {
            "type": "float"
          },
          "quality": {
            "type": "float"
          }
        }
      },
      "permissions": {
        "type": "nested",
        "properties": {
          "user_id": {
            "type": "keyword"
          },
          "role": {
            "type": "keyword"
          },
          "granted_at": {
            "type": "date"
          }
        }
      }
    }
  },
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 2,
    "analysis": {
      "analyzer": {
        "email_analyzer": {
          "type": "custom",
          "tokenizer": "uax_url_email",
          "filter": ["lowercase", "stop"]
        }
      }
    }
  }
}
```

</details>

## 生成数据

要使用索引映射生成合成数据，请使用 `generate-data` 子命令并提供所需的索引映射文件、索引名称、输出路径和要生成的数据总量：

```shell
osb generate-data --index-name <NAME_OF_DATA_CORPORA> --index-mappings <PATH_TO_INDEX_MAPPINGS> --output-path <DESIRED_OUTPUT_PATH> --total-size <TOTAL_SIZE_OF_DATA_CORPORA_GENERATED_IN_GB>
```
{% include copy.html %}

有关可用参数及其描述的完整列表，请参阅 [`generate-data` 命令参考]({{site.url}}{{site.baseurl}}/benchmark/reference/commands/generate-data/)。

## 示例输出

以下是生成 100 GB 数据时的示例输出：

```
   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/


[NOTE] ✨ Dashboard link to monitor processes and task streams: [http://127.0.0.1:8787/status]
[NOTE] ✨ For users who are running generation on a virtual machine, consider SSH port forwarding (tunneling) to localhost to view dashboard.
[NOTE] Example of localhost command for SSH port forwarding (tunneling) from an AWS EC2 instance:
ssh -i <PEM_FILEPATH> -N -L localhost:8787:localhost:8787 ec2-user@<DNS>

Total GB to generate: [1]
Average document size in bytes: [412]
Max file size in GB: [40]

100%|███████████████████████████████████████████████████████████████████| 100.07G/100.07G [3:35:29<00:00, 3.98MB/s]

Generated 24271844660 docs in 12000 seconds. Total dataset size is 100.21GB.
✅ Visit the following path to view synthetically generated data: /home/ec2-user/

-----------------------------------
[INFO] ✅ SUCCESS (took 272 seconds)
-----------------------------------
```

## 高级配置

您可以通过创建 YAML 配置文件来控制合成数据的生成方式。以下是在 `MappingGenerationValues` 参数中定义自定义规则的示例配置文件：

```yml
MappingGenerationValues:
  # 对于希望在提供 OpenSearch 映射时对数据生成方式进行更细粒度控制的用户
  generator_overrides:
    # 使用这些设置覆盖所有生成器实例。指定类型和参数
    integer:
      min: 0
      max: 20
    long:
      min: 0
      max: 1000
    float:
      min: 0.0
      max: 1.0
    double:
      min: 0.0
      max: 2000.0
    date:
      start_date: "2020-01-01"
      end_date: "2023-01-01"
      format: "yyyy-mm-dd"
    text:
      must_include: ["lorem", "ipsum"]
    keyword:
      choices: ["alpha", "beta", "gamma"]

  field_overrides:
    # 将字段名称指定为字典的键。对于其值，指定生成器及其参数。参数必须遵循每个生成器的现有参数
    # 对于嵌套字段，使用点表示法：例如 preferences.allergies，如果 allergies 是 preferences 对象的子字段
    title:
      generator: generate_keyword
      params:
        choices: ["Helly R", "Mark S", "Irving B"]

    promo_codes:
      generator: generate_keyword
      params:
        choices: ["HOT_SUMMER", "TREATSYUM!"]

    # 嵌套字段，使用点表示法
    orders.items.product_id:
      generator: generate_keyword
      params:
        choices: ["Python", "English"]
```
{% include copy.html %}

`MappingGenerationValues` 支持以下参数。

| 参数 | 描述 |
|---|---|
| `generator_overrides` | 为特定 OpenSearch 字段类型定义自定义生成器规则。任何使用相应类型的字段都将遵循这些规则。请参阅[生成器覆盖参数](#generator-overrides-parameters)。 |
| `field_overrides` | 按字段名称为各个字段定义生成器规则。这些仅适用于明确列出的字段。对于嵌套字段，使用点表示法（例如 `orders.items.product_id`）。请参阅[字段覆盖参数](#field-overrides-parameters)。 |

如果 `generator_overrides` 和 `field_overrides` 都存在，则 `field_overrides` 优先。
{: .important}

#### 生成器覆盖参数

以下参数可用于 `generator_overrides` 中的每种 OpenSearch 字段类型。

| 字段类型 | 参数 |
|---|---|
| `integer`、`long`、`short`、`byte` | `min`、`max` |
| `float`、`double` | `min`、`max`、`round`（要四舍五入到的小数位数） |
| `date` | `start_date`、`end_date`、`format` |
| `text` | `must_include`（要包含在生成的文本中的术语数组） |
| `keyword` | `choices`（要随机选择的关键字数组） |

#### 字段覆盖参数

以下生成器及其参数可用于 `field_overrides`。

| 生成器 | 参数 |
|---|---|
| `generate_text` | `must_include`（要包含在生成的文本中的术语数组） |
| `generate_keyword` | `choices`（要随机选择的关键字数组） |
| `generate_integer` | `min`、`max` |
| `generate_long` | `min`、`max` |
| `generate_short` | `min`、`max` |
| `generate_byte` | `min`、`max` |
| `generate_float` | `min`、`max`、`round`（要四舍五入到的小数位数） |
| `generate_double` | `min`、`max` |
| `generate_boolean` | 不适用 |
| `generate_date` | `format`、`start_date`、`end_date` |
| `generate_ip` | 不适用 |
| `generate_geo_point` | 不适用 |
| `generate_knn_vector` | `dimension`、`sample_vectors`、`noise_factor`、`distribution_type`、`normalize`。请参阅[生成向量](/benchmark/features/synthetic-data-generation/generating-vectors/)。 |
| `generate_sparse_vector` | `num_tokens`、`min_weight`、`max_weight`、`token_id_start`、`token_id_step`。请参阅[生成向量](/benchmark/features/synthetic-data-generation/generating-vectors/)。 |

### 使用配置

要使用您的配置文件，请在 `--custom-config` 参数中提供其完整路径：

```shell
osb generate-data --index-name <NAME_OF_DATA_CORPORA> --index-mappings <PATH_TO_INDEX_MAPPINGS> --output-path <DESIRED_OUTPUT_PATH> --total-size <TOTAL_SIZE_OF_DATA_CORPORA_GENERATED_IN_GB> --custom-config ~/Desktop/sdg-config.yml
```
{% include copy.html %}

## 相关文档

- [`generate-data` 命令参考]({{site.url}}{{site.baseurl}}/benchmark/reference/commands/generate-data/)
- [使用自定义逻辑生成数据]({{site.url}}{{site.baseurl}}/benchmark/features/synthetic-data-generation/custom-logic-sdg/)
