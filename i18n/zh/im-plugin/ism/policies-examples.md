---
layout: default
title: 策略示例
nav_order: 20
parent: 策略
grand_parent: 索引状态管理
has_children: false
---

# 策略示例

以下示例是完整的 JSON 格式策略。有关策略的组成部分，请参阅[策略]({{site.url}}{{site.baseurl}}/im-plugin/ism/policies/)。要在 OpenSearch Dashboards 中创建策略，请参阅[创建策略]({{site.url}}{{site.baseurl}}/im-plugin/ism/policies/#creating-a-policy)。要使用 API 创建策略，请参阅 [ISM API]({{site.url}}{{site.baseurl}}/im-plugin/ism/api/)。


## 使用 ISM 模板自动滚动的示例策略

以下示例模板策略用于滚动用例。

如果您想跳过索引的滚动，请在该索引的设置中将 `index.plugins.index_state_management.rollover_skip` 设置为 `true`。

1. 创建一个包含 `ism_template` 字段的策略：

   ```json
   PUT _plugins/_ism/policies/rollover_policy
   {
     "policy": {
       "description": "Example rollover policy.",
       "default_state": "rollover",
       "states": [
         {
           "name": "rollover",
           "actions": [
             {
               "rollover": {
                 "min_doc_count": 1
               }
             }
           ],
           "transitions": []
         }
       ],
       "ism_template": {
         "index_patterns": ["log*"],
         "priority": 100
       }
     }
   }
   ```
   {% include copy-curl.html %}

   您需要指定 `index_patterns` 字段。如果您不指定 `priority` 的值，它将默认为 0。

2. 设置一个模板，将 `rollover_alias` 设置为 `log`：

   ```json
   PUT _index_template/ism_rollover
   {
     "index_patterns": ["log*"],
     "template": {
      "settings": {
       "plugins.index_state_management.rollover_alias": "log"
      }
    }
   }
   ```
   {% include copy-curl.html %}

3. 使用 `log` 别名创建一个索引：

   ```json
   PUT log-000001
   {
     "aliases": {
       "log": {
         "is_write_index": true
       }
     }
   }
   ```
   {% include copy-curl.html %}

4. 索引一个文档以触发滚动条件：

   ```json
   POST log/_doc
   {
     "message": "dummy"
   }
   ```
   {% include copy-curl.html %}

5. 验证策略是否已附加到 `log-000001` 索引：

   ```json
   GET _plugins/_ism/explain/log-000001?pretty
   ```
   {% include copy-curl.html %}

## 使用 ISM 模板进行别名操作的示例策略

以下示例策略用于别名操作用例。

在以下示例中，第一个作业将触发滚动操作，并创建一个新索引。接下来，向这两个索引添加另一个文档。然后，新作业将导致第二个索引指向 log 别名，由于别名操作，较旧的索引将被删除。

首先，创建一个 ISM 策略：

```json
PUT /_plugins/_ism/policies/rollover_alias_policy
{
  "policy": {
    "description": "Example alias action policy.",
    "default_state": "rollover",
    "states": [
      {
        "name": "rollover",
        "actions": [
          {
            "rollover": {
              "min_doc_count": 1
            }
          }
        ],
        "transitions": [{
            "state_name": "alias",
            "conditions": {
              "min_doc_count": "2"
            }
          }]
      },
      {
        "name": "alias",
        "actions": [
          {
            "alias": {
              "actions": [
                {
                  "remove": {
                      "alias": "alias-log"
                  }
                }
              ]
            }
          }
        ]
      }
    ],
    "ism_template": {
      "index_patterns": ["alias-log*"],
      "priority": 100
    }
  }
}
```
{% include copy-curl.html %}

如果一个 `ism_template` 的索引模式与相同优先级的现有策略的索引模式重叠，则会被拒绝，因此此策略使用自己的 `alias-log*` 模式，而不是前面示例的 `log*` 模式。
{: .note}

接下来，创建一个索引模板以启用该策略：

```json
PUT /_index_template/ism_rollover_alias
{
  "index_patterns": ["alias-log*"],
  "template": {
   "settings": {
    "plugins.index_state_management.rollover_alias": "alias-log"
   }
 }
}
```
{% include copy-curl.html %}

接下来，更改集群设置以每分钟触发一次作业：

```json
PUT /_cluster/settings?pretty=true
{
  "persistent" : {
    "plugins.index_state_management.job_interval" : 1
  }
}
```
{% include copy-curl.html %}

接下来，创建一个新索引：

```json
PUT /alias-log-000001
{
  "aliases": {
    "alias-log": {
      "is_write_index": true
    }
  }
}
```
{% include copy-curl.html %}

最后，向索引添加一个文档以触发作业：

```json
POST /alias-log-000001/_doc
{
  "message": "dummy"
}
```
{% include copy-curl.html %}

您可以使用别名和索引 API 验证这些步骤：

```json
GET /_cat/indices?pretty
```
{% include copy-curl.html %}

```json
GET /_cat/aliases?pretty
```
{% include copy-curl.html %}

别名操作策略不允许使用 `index` 和 `remove_index` 参数。只允许使用 `add` 和 `remove` 别名操作参数。
{: .warning }

完成后，将作业间隔恢复为其默认值，以便缩短的间隔不会应用于集群中的每个托管索引：

```json
PUT /_cluster/settings
{
  "persistent" : {
    "plugins.index_state_management.job_interval" : null
  }
}
```
{% include copy-curl.html %}

## 示例策略

以下示例策略实现了 `hot`、`warm` 和 `delete` 工作流。您可以使用此策略作为模板，根据索引的活动级别将资源优先分配给它们。

在这种情况下，索引最初处于 `hot` 状态。7 天后，它变为 `warm` 状态，副本数减少到 1，并且索引被移动到具有 `warm` 属性的节点。

30 天后，策略将此索引移至 `delete` 状态。服务向 Chime 房间发送一条通知，表明索引正在被删除，然后永久删除它。

```json
PUT _plugins/_ism/policies/hot_warm_delete_policy
{
  "policy": {
    "description": "hot warm delete workflow",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [
          {
            "rollover": {
              "min_index_age": "7d",
              "min_primary_shard_size": "30gb"
            }
          }
        ],
        "transitions": [
          {
            "state_name": "warm"
          }
        ]
      },
      {
        "name": "warm",
        "actions": [
          {
            "replica_count": {
              "number_of_replicas": 1
            }
          },
          {
            "allocation": {
              "require": {
                "temp": "warm"
              }
            }
          }
        ],
        "transitions": [
          {
            "state_name": "delete",
            "conditions": {
              "min_index_age": "30d"
            }
          }
        ]
      },
      {
        "name": "delete",
        "actions": [
          {
            "notification": {
              "destination": {
                "chime": {
                  "url": "<URL>"
                }
              },
              "message_template": {
                "source": "The index {% raw %}{{ctx.index}}{% endraw %} is being deleted"
              }
            }
          },
          {
            "delete": {}
          }
        ]
      }
    ],
    "ism_template": {
      "index_patterns": ["index-*"],
      "priority": 100
    }
  }
}
```
{% include copy-curl.html %}

此图将前面策略的 `states`、`transitions` 和 `actions` 显示为有限状态机。有关有限状态机的更多信息，请参阅[维基百科](https://en.wikipedia.org/wiki/Finite-state_machine)。

![Policy State Machine]({{site.url}}{{site.baseurl}}/images/ism.png)
