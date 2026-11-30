---
layout: default
title: 监控器 API
parent: 威胁情报 API
grand_parent: 威胁情报
nav_order: 35
---

# 监控器 API

您可以使用威胁情报监控器 API 为威胁情报源创建、搜索和更新[监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/)。


---
## 创建或更新威胁情报监控器

创建或更新威胁情报监控器。

### 端点

`POST` 方法创建新监控器。`PUT` 方法更新监控器。

```json
POST _plugins/_security_analytics/threat_intel/monitors
PUT _plugins/_security_analytics/threat_intel/monitors/{monitor_id}
```

### 请求体字段

您可以在请求体中指定以下字段。

| 字段  | 类型 | 描述  |
| :--- |  :---  | :--- |
| `name`  | String  | 监控器的名称。必需。 |
| `schedule`  | Object  | 确定监控器运行频率的计划。必需。  |
| `schedule.period` | Object  | 有关计划频率的信息。必需。  |
| `schedule.period.interval`   | Integer | 监控器运行的间隔。必需。   |
| `schedule.period.unit`   | String  | 间隔的时间单位。  |
| `enabled` | Object  | 有关创建监控器的用户的信息。必需。    |
| `user.backend_roles`   | Array   | 与用户关联的后端角色。可选。  |
| `user.roles`   | Array   | 与用户关联的角色。可选。 |
| `user.custom_attribute_names`   | Array   | 与用户关联的自定义属性名称。可选。   |
| `user.user_requested_tenant`   | String  | 用户请求的租户。可选。   |
| `indices`   | Array   | 用于监控器的日志数据源。必需。  |
| `per_ioc_type_scan_input_list`  | Array   | 基于入侵指标（IOC）类型扫描的输入列表。必需。   |
| `per_ioc_type_scan_input_list.ioc_type`   | String  | IOC 的类型（例如，哈希值）。必需。  |
| `per_ioc_type_scan_input_list.index_to_fields_map`  | Object  |包含给定 IOC 类型值的索引字段映射。必需。 |
| `per_ioc_type_scan_input_list.index_to_fields_map.<index>` | Array   | 指定索引中包含的字段列表。必需。   |
| `triggers`  | Array   | 告警的触发器设置。必需。   |
| `triggers.data_sources`   | Array   | 与触发器关联的数据源列表。必需。  |
| `triggers.name`  | String  | 触发器的名称。必需。  |
| `triggers.severity`  | String  | 触发器的严重级别（例如，高、中或低）。必需。  |

### 请求示例

以下部分提供了监控器 API 的请求示例。


#### 创建监控器

```json
{
    "name": "Threat intel monitor",
    "schedule": {
        "period": {
            "interval": 1,
            "unit": "MINUTES"
        }
    },
    "enabled": false,
    "user": {
        "name": "",
        "backend_roles": [],
        "roles": [],
        "custom_attribute_names": [],
        "user_requested_tenant": null
    },
    "indices": [
        "windows"
    ],
    "per_ioc_type_scan_input_list": [
        {
            "ioc_type": "hashes",
            "index_to_fields_map": {
                "windows": [
                    "file_hash"
                ]
            }
        }
    ],
  "triggers": [
        {
            "data_sources": [
                "windows",
                "random"
            ],
            "name": "regwarg",
            "severity": "high"
        }
    ]
}
```

### 更新监控器

```json
{
    "name": "Threat intel monitor",
    "schedule": {
        "period": {
            "interval": 1,
            "unit": "MINUTES"
        }
    },
    "enabled": false,
    "user": {
        "name": "",
        "backend_roles": [],
        "roles": [],
        "custom_attribute_names": [],
        "user_requested_tenant": null
    },
    "indices": [
        "windows"
    ],
    "per_ioc_type_scan_input_list": [
        {
            "ioc_type": "hashes",
            "index_to_fields_map": {
                "windows": [
                    "file_hash"
                ]
            }
        }
    ],
  "triggers": [
        {
            "data_sources": [
                "windows",
                "random"
            ],
            "name": "regwarg",
            "severity": "high"
        }
    ]
}
```


### 响应示例

```json
{
    "id": "B8p88ZAB1vBjq44wkjEy",
    "name": 1,
    "seq_no": 0,
    "primary_term": 1,
    "monitor": {
        "id": "B8p88ZAB1vBjq44wkjEy",
        "name": "Threat intel monitor",
        "per_ioc_type_scan_input_list": [
            {
                "ioc_type": "hashes",
                "index_to_fields_map": {
                    "windows": [
                        "file_hash"
                    ]
                }
            }
        ],
        "schedule": {
            "period": {
                "interval": 1,
                "unit": "MINUTES"
            }
        },
        "enabled": false,
        "user": {
            "name": "",
            "backend_roles": [],
            "roles": [],
            "custom_attribute_names": [],
            "user_requested_tenant": null
        },
        "indices": [
            "windows"
        ],
        "triggers": [
            {
                "data_sources": [
                    "windows",
                    "random"
                ],
                "ioc_types": [],
                "actions": [],
                "id": "afdd80cc-a669-4487-98a0-d84bea8e1e39",
                "name": "regwarg",
                "severity": "high"
            }
        ]
    }
}
```
---

## 删除监控器

删除现有的威胁情报监控器。

### 端点

```json
DELETE /_plugins/_security_analytics/threat_intel/monitors/{monitor_id}
```

### 请求示例

```json
DELETE /_plugins/_security_analytics/threat_intel/monitors/B8p88ZAB1vBjq44wkjEy
```
{% include copy-curl.html %}

### 响应示例

```json
{
  "_id" : "B8p88ZAB1vBjq44wkjEy",
  "_version" : 1
}
```

## 搜索监控器

使用查询搜索现有监控器。请求体需要一个搜索查询。有关查询选项，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。
 
### 请求示例

以下示例请求使用监控器 ID 的匹配查询来搜索监控器：

```json
POST /_plugins/_security_analytics/detectors/_search
{
    "query": {
        "match": {
            "_id": "HMqq_5AB1vBjq44wpTIN"
        }
    }
}
```
{% include copy-curl.html %}

### 响应示例

```json
{
  "took": 11,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 2.0,
    "hits": [
      {
        "_index": ".opendistro-alerting-config",
        "_id": "HMqq_5AB1vBjq44wpTIN",
        "_version": 1,
        "_seq_no": 8,
        "_primary_term": 1,
        "_score": 2.0,
        "_source": {
          "id": "HMqq_5AB1vBjq44wpTIN",
          "name": "Threat intel monitor",
          "per_ioc_type_scan_input_list": [
            {
              "ioc_type": "hashes",
              "index_to_fields_map": {
                "windows": [
                  "file_hash"
                ]
              }
            }
          ],
          "schedule": {
            "period": {
              "interval": 1,
              "unit": "MINUTES"
            }
          },
          "enabled": false,
          "user": {
            "name": "",
            "backend_roles": [],
            "roles": [],
            "custom_attribute_names": [],
            "user_requested_tenant": null
          },
          "indices": [
            "windows"
          ],
          "triggers": [
            {
              "data_sources": [
                "windows",
                "random"
              ],
              "ioc_types": [],
              "actions": [],
              "id": "63426758-c82d-4c87-a52c-f86ee6a8a06d",
              "name": "regwarg",
              "severity": "high"
            }
          ]
        }
      }
    ]
  }
}
```
