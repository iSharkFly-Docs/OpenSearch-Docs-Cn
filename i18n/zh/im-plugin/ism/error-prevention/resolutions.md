---
layout: default
title: ISM 错误预防解决方案
parent: ISM 错误预防
grand_parent: 索引状态管理
nav_order: 5
---

# ISM 错误预防解决方案

每个验证规则操作的错误解决方案都在以下部分列出。

---

#### 目录
1. TOC
{:toc}


---

## 索引不是写入索引

要确认索引是写入索引，请运行以下请求：

```bash
GET <index>/_alias?pretty
```

如果响应不包含 `"is_write_index"` : true，则索引不是写入索引。以下示例确认索引是写入索引：

```json
{
  "<index>" : {
    "aliases" : {
      "<index_alias>" : { 
        "is_write_index" : true
      }
    }
  }
}
```

要将索引设置为写入索引，请运行以下请求：

```bash
PUT <index>
{
  "aliases": {
    "<index_alias>" : {
        "is_write_index" : true
    }
  }
}
```

## 索引没有别名

如果索引没有别名，你可以通过运行以下请求添加一个：

```bash
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "<target_index>",
        "alias": "<index_alias>"
      }
    }
  ]
}
```

## 跳过滚动操作为 true

如果发生跳过滚动操作，请运行以下请求：

```bash
 GET <target_index>/_settings?pretty
```

如果你收到第一个示例中的响应，可以通过运行第二个示例中的请求来重置它：

```json
{
  "index": {
    "opendistro.index_state_management.rollover_skip": true
  }
}
```

```bash
PUT <target_index>/_settings
{
    "index": {
      "index_state_management.rollover_skip": false
  }
}
```

## 此索引已成功滚动

从索引中[移除滚动策略]({{site.url}}{{site.baseurl}}/im-plugin/ism/api/#remove-policy-from-index)以防止此错误再次发生。

## 滚动策略缺少 rollover_alias 索引设置

向滚动策略添加 `rollover_alias` 索引设置以解决此问题。运行以下请求：

```bash
PUT _index_template/ism_rollover
{
  "index_patterns": ["<index_patterns_in_rollover_policy>"],
  "template": {
   "settings": {
    "plugins.index_state_management.rollover_alias": "<rollover_alias>"
   }
 }
}
```

## 数据过大并超过阈值

检查 [JVM 信息]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-info/)并增加堆内存。

## 超过最大分片数

每个节点或每个索引的分片限制导致此问题发生。通过运行以下请求检查是否有 `total_shards_per_node` 限制：

```bash
GET /_cluster/settings
```

如果响应包含 `total_shards_per_node`，请通过运行以下请求临时增加其值：

```bash
PUT _cluster/settings
{
   "transient":{
      "cluster.routing.allocation.total_shards_per_node":100
   }
}
```

要检查索引是否有分片限制，请运行以下请求：

```bash
GET <index>/_settings/index.routing-
```

如果响应包含第一个示例中的设置，请增加其值或将其设置为 `-1` 以获得无限分片，如第二个示例所示：

```json
"index" : {
        "routing" : {
          "allocation" : {
            "total_shards_per_node" : "10"
          }
        }
      }
```

```bash
PUT <index>/_settings
{"index.routing.allocation.total_shards_per_node":-1}
```

## 索引是某个数据流的写入索引

如果你仍然想删除该索引，请检查你的[数据流]({{site.url}}{{site.baseurl}}/opensearch/data-streams/)设置并更改写入索引。

## 索引被阻止

通常，索引被阻止是因为磁盘使用量超过了洪泛阶段水位线，并且索引具有 `read-only-allow-delete` 阻止。要解决此问题，你可以：

1. 移除 `-index.blocks.read_only_allow_delete-` 参数。
1. 临时增加磁盘水位线。
1. 临时禁用磁盘分配阈值。

为了防止问题再次发生，最好通过增加磁盘空间、添加新节点或删除不再需要的数据或索引来减少磁盘的使用量。

通过运行以下请求移除 `-index.blocks.read_only_allow_delete-`：

```bash
PUT <index>/_settings
{
    "index.blocks.read_only_allow_delete": null
}
```

通过运行以下请求增加低磁盘水位线：

```bash
PUT _cluster/settings
{
    "transient": {
        "cluster": {
            "routing": {
                "allocation": {
                    "disk": {
                        "watermark": {
                            "low": "25.0gb"
                        }
                    }
                }
            }
        }
    }
}
```

通过运行以下请求禁用磁盘分配阈值：

```bash
PUT _cluster/settings
{
    "transient": {
        "cluster": {
            "routing": {
                "allocation": {
                    "disk": {
                        "threshold_enabled" : false
                    }
                }
            }
        }
    }
}
```
