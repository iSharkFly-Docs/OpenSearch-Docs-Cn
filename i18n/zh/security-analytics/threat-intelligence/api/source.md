---
layout: default
title: 威胁情报源 API
parent: 威胁情报 API
grand_parent: 威胁情报
nav_order: 50
---

# 威胁情报源 API

威胁情报源 API 更新和返回与威胁情报源配置相关的任务信息。

## 创建或更新威胁情报源

创建或更新威胁情报源并从该源加载入侵指标（IOC）。

您可以创建 `S3_CUSTOM` 和 `IOC_UPLOAD` 类型的源。`URL_DOWNLOAD` 类型保留给 OpenSearch 自动创建的内置源，不能使用此 API 创建。有关更多信息，请参阅 [URL_DOWNLOAD 类型源](#url_download-类型源)。

### 端点

```json
POST _plugins/_security_analytics/threat_intel/sources
PUT _plugins/_security_analytics/threat_intel/sources/{source_id}
```

### 请求体字段

| 字段  | 类型  | 描述  |
| :---  | :--- | :---- |
| `type`  | String | 威胁情报源的类型。有效值为 `S3_CUSTOM` 和 `IOC_UPLOAD`。 |
| `name`  | String   | 威胁情报源的名称。   |
| `format`  | String   | 威胁情报数据的格式，例如 `STIX2`。   |
| `description`    | String   | 威胁情报源的描述。  |
| `enabled`   | Boolean | 指示是否启用从源定期刷新 IOC。 |
| `ioc_types` | Array of strings | 源支持的 IOC 的 `STIX2` 类型，例如 `hashes`、`domain-name`、`ipv4-addr` 或 `ipv6-addr`。                                             |
| `source`  | Object   | 威胁情报数据的源信息。   |
| `source.ioc_upload`   | Object   | 有关 IOC 上传的信息。适用于 `IOC_UPLOAD` 类型。  |
| `source.ioc_upload.file_name`  | String   | 包含 IOC 的文件名称，例如 `test`。适用于 `IOC_UPLOAD` 类型。  |
| `source.ioc_upload.iocs`   | Array of objects | `STIX2` 格式的 IOC 列表。适用于 `IOC_UPLOAD` 类型。 |
| `source_config.source.s3`   | Object   | 有关 Amazon Simple Storage Service (Amazon S3) 源的信息。适用于 `S3_CUSTOM` 类型。   |
| `source_config.source.s3.bucket_name` | String  | S3 存储桶的名称，例如 `threat-intel-s3-test-bucket`。适用于 `S3_CUSTOM` 类型。                                                                        |
| `source_config.source.s3.object_key`  | String   | S3 存储桶中对象的键，例如 `alltypess3object`。适用于 `S3_CUSTOM` 类型。   |
| `source_config.source.s3.region`  | String | S3 存储桶所在的 AWS 区域。示例：`us-west-2`。适用于 `S3_CUSTOM` 类型。  |
| `source_config.source.s3.role_arn`    | String   | 用于访问 S3 存储桶的角色的 Amazon 资源名称 (ARN)，例如 `arn:aws:iam::248279774929:role/threat_intel_s3_test_role`。适用于 `S3_CUSTOM` 类型。 |
| `source_config.source.url_download`  | Object   | 有关下载 IOC 的 URL 的信息。适用于 `URL_DOWNLOAD` 类型。 |
| `source_config.source.url_download.url` | String | 下载 IOC 的 URL。仅支持 `http` 和 `https` 协议。适用于 `URL_DOWNLOAD` 类型。 |
| `source_config.source.url_download.feed_format` | String | 下载的源的格式。唯一支持的值是 `csv`。适用于 `URL_DOWNLOAD` 类型。 |
| `source_config.source.url_download.has_csv_header_field` | Boolean | CSV 文件的第一行是否为标题行。默认值为 `false`。适用于 `URL_DOWNLOAD` 类型。 |
| `source_config.source.url_download.csv_ioc_value_colum_num` | Integer | 包含 IOC 值的 CSV 列的从零开始的索引。适用于 `URL_DOWNLOAD` 类型。 |

#### IOC 字段 (STIX2)  

以下字段修改 `ioc_types` 选项。

| 字段  | 类型  | 描述   |
| :--- | :---- | :----  |
| `id`  | String  | IOC 的唯一标识符，例如 `1`。  |
| `name`   | String   | IOC 的可读名称，例如 `ioc-name`。  |
| `type`  | String  | IOC 的类型，例如 `hashes`。 |
| `value`   | String  | IOC 的值，可以是哈希值，例如 `gof`。   |
| `severity`     | String   | IOC 的严重级别。示例：`thvvz`。    |
| `created`  | Integer/String   | 指示 IOC 创建时间的时间戳，可以是 UNIX 纪元格式或 ISO_8601 格式，例如 `1719519073` 或 `2024-06-20T01:06:20.562008Z`。   |
| `modified` | Integer/String   | 指示 IOC 最后修改时间的时间戳，可以是 UNIX 纪元格式或 ISO_8601 格式，例如 `1719519073` 或 `2024-06-20T01:06:20.562008Z`。 |
| `description`  | String     | IOC 的描述。    |
| `labels`   | Array of strings | 与 IOC 关联的任何标签或标记。  |
| `feed_id`   | String           | IOC 所属源的唯一标识符。    |
| `spec_version` | String           | 用于 IOC 的规范版本。    |
| `version`      | Integer    | IOC 的版本号。    |

### 响应体字段

| 字段     | 数据类型   | 描述   |
| :---- | :--- |:----- |
| `_id`     | String    | 威胁情报源的唯一标识符。     |
| `_version`  | Integer           | 威胁情报源的版本号。   |
| `source_config`    | Object   | 威胁情报源的配置详细信息。    |
| `source_config.name`    | String    | 威胁情报源的名称。   |
| `source_config.format`   | String     | 威胁情报数据的格式。    |
| `source_config.type`   | String   | 威胁情报源的类型。   |
| `source_config.ioc_types`  | Array of strings  | 源支持的 IOC 类型。   |
| `source_config.description`   | String  | 威胁情报源的描述。  |
| `source_config.created_by_user`  | String or null    | 创建威胁情报源的用户。    |
| `source_config.created_at`    | String (DateTime) | 威胁情报源创建的日期和时间。      |
| `source_config.source`  | Object   | 包含有关威胁情报数据源的信息。   |
| `source_config.source.ioc_upload`    | Object    | 有关 IOC 上传的信息。   |
| `source_config.source.ioc_upload.file_name` | String   | 上传文件的名称。示例：`test`。 |
| `source_config.source.ioc_upload.iocs`      | Array of objects  | 有关 IOC 上传的任何其他信息。当 IOC 成功存储时，此项显示为空数组。   |
| `source_config.enabled`   | Boolean    | 指示是否启用威胁情报源。  |
| `source_config.enabled_time`    | String or null    | 源启用的日期和时间。   |
| `source_config.last_update_time`  | String (DateTime) | 威胁情报源最后更新的日期和时间。  |
| `source_config.schedule`  | String or null    | 威胁情报源的计划。  |
| `source_config.state`    | String    | 威胁情报源的当前状态。  |
| `source_config.refresh_type`    | String   | 应用于源的刷新类型。  |
| `source_config.last_refreshed_user`   | String or null    | 最后刷新源的用户。 |
| `source_config.last_refreshed_time`         | String (DateTime) | 源最后刷新的日期和时间。 |

### 请求示例 

以下示例请求展示如何使用威胁情报源 API。

#### IOC_UPLOAD 类型

```json
POST _plugins/_security_analytics/threat_intel/sources/
{
  "type": "IOC_UPLOAD",
  "name": "my_custom_feed",
  "format": "STIX2",
  "description": "this is the description",
  "store_type": "OS",
  "enabled": "false",
  "ioc_types": [
    "hashes"
  ],
  "source": {
    "ioc_upload": {
      "file_name": "test",
      "iocs": [
        {
          "id": "1",
          "name": "uldzafothwgik",
          "type": "hashes",
          "value": "gof",
          "severity": "thvvz",
          "created": 1719519073,
          "modified": 1719519073,
          "description": "first one here",
          "labels": [
            "ik"
          ],
          "feed_id": "jl",
          "spec_version": "gavvnespe",
          "version": -4356924786557562654
        },
        {
          "id": "2",
          "name": "uldzafothwgik",
          "type": "hashes",
          "value": "example-has00001",
          "severity": "thvvz",
          "created": "2024-06-20T01:06:20.562008Z",
          "modified": "2024-06-20T02:06:20.56201Z",
          "description": "first one here",
          "labels": [
            "ik"
          ],
          "feed_id": "jl",
          "spec_version": "gavvnespe",
          "version": -4356924786557562654
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

<!-- vale off -->
#### S3_CUSTOM 类型源
<!-- vale on -->

```json
POST _plugins/_security_analytics/threat_intel/sources/
{
 "type": "S3_CUSTOM",
 "name": "example-ipv4-from-SAP-account",
 "format": "STIX2",
 "store_type": "OS",
 "enabled": "true",
 "schedule": {
  "interval": {
   "start_time": 1717097122,
   "period": "10",
   "unit": "DAYS"
  }
 },
 "source": {
  "s3": {
   "bucket_name": "threat-intel-s3-test-bucket",
   "object_key": "alltypess3object",
   "region": "us-west-2",
   "role_arn": "arn:aws:iam::248279774929:role/threat_intel_s3_test_role"
  }
 },
 "ioc_types": [
  "domain-name",
  "ipv4-addr"
 ]
}
```
{% include copy-curl.html %}

### 响应示例

以下示例响应显示成功请求后 OpenSearch 返回的内容。


#### IOC_UPLOAD 类型

```json
{
  "_id": "2c0u7JAB9IJUg27gcjUp",
  "_version": 2,
  "source_config": {
    "name": "my_custom_feed",
    "format": "STIX2",
    "type": "IOC_UPLOAD",
    "ioc_types": [
      "hashes"
    ],
    "description": "this is the description",
    "created_by_user": null,
    "created_at": "2024-07-25T23:16:25.257697Z",
    "source": {
      "ioc_upload": {
        "file_name": "test",
        "iocs": []
      }
    },
    "enabled": false,
    "enabled_time": null,
    "last_update_time": "2024-07-25T23:16:26.011774Z",
    "schedule": null,
    "state": "AVAILABLE",
    "refresh_type": "FULL",
    "last_refreshed_user": null,
    "last_refreshed_time": "2024-07-25T23:16:25.522735Z"
  }
}
```

<!-- vale off -->
#### S3_CUSTOM 类型源
<!-- vale on -->

```json
{
 "id": "rGO5zJABLVyN2kq1wbFS",
 "version": 206,
 "name": "example-ipv4-from-SAP-account",
 "format": "STIX2",
 "type": "S3_CUSTOM",
 "ioc_types": [
  "domain-name",
  "ipv4-addr"
 ],
 "created_by_user": {
  "name": "admin",
  "backend_roles": [],
  "roles": [
   "security_manager",
   "all_access"
  ],
  "custom_attribute_names": []
 },
 "created_at": "2024-07-19T20:40:44.114Z",
 "source": {
  "s3": {
   "bucket_name": "threat-intel-s3-test-bucket",
   "object_key": "alltypess3object",
   "region": "us-west-2",
   "role_arn": "arn:aws:iam::248279774929:role/threat_intel_s3_test_role"
  }
 },
 "enabled": true,
 "enabled_time": "2024-07-19T20:40:44.114Z",
 "last_update_time": "2024-07-25T20:58:18.213Z",
 "schedule": {
  "interval": {
   "start_time": 1717097122,
   "period": 10,
   "unit": "Days"
  }
 },
 "state": "AVAILBLE",
 "refresh_type": "FULL",
 "last_refreshed_user": {
  "name": "admin",
  "backend_roles": [],
  "roles": [
   "security_manager",
   "all_access"
  ],
  "custom_attribute_names": [],
  "user_requested_tenant": null
 },
 "last_refreshed_time": "2024-07-25T20:58:17.131Z"
}
```

---

## URL_DOWNLOAD 类型源

`URL_DOWNLOAD` 源从 HTTP 或 HTTPS URL 下载 IOC。OpenSearch 为内置威胁情报源自动创建这些源，因此您无法使用威胁情报源 API 创建它们。在 `POST` 请求中指定 `URL_DOWNLOAD` 的请求会返回以下错误：

```
URL_DOWNLOAD source type cannot be created via the REST API. It is reserved for internal use only.
```

要列出集群中的 `URL_DOWNLOAD` 源，请按类型搜索它们：

```json
POST _plugins/_security_analytics/threat_intel/sources/_search
{
  "query": {
    "match": {
      "source_config.type": "URL_DOWNLOAD"
    }
  }
}
```
{% include copy-curl.html %}

响应中的 `source.url_download` 对象描述了该源：

```json
{
  "_id": "alienvault_reputation_ip_database",
  "_version": 2,
  "source_config": {
    "name": "Alienvault IP Reputation",
    "format": "STIX2",
    "type": "URL_DOWNLOAD",
    "description": "Alienvault IP Reputation threat intelligence feed managed by AlienVault",
    "created_by_user": null,
    "source": {
      "url_download": {
        "url": "https://reputation.alienvault.com/reputation.generic",
        "feed_format": "csv",
        "has_csv_header_field": false,
        "csv_ioc_value_colum_num": 0
      }
    },
    "enabled": true,
    "enabled_for_scan": true,
    "ioc_types": [
      "ipv4-addr"
    ]
  }
}
```

`URL_DOWNLOAD` 源仅支持 `csv` 源格式。配置为任何其他格式的源将无法刷新，并显示 `unsupported feed format for url download` 错误。
{: .note}

### 激活或停用 URL_DOWNLOAD 源

由于 `URL_DOWNLOAD` 源是内置的，因此您唯一可以更改的字段是 `enabled_for_scan`，它可以激活或停用源。更改任何其他字段的更新请求会返回 `Unsupported Threat intel Source Config Type passed` 错误。您必须在请求中包含 `schedule` 字段，否则请求将验证失败。

以下请求停用内置源：

```json
PUT _plugins/_security_analytics/threat_intel/sources/alienvault_reputation_ip_database
{
  "type": "URL_DOWNLOAD",
  "name": "Alienvault IP Reputation",
  "format": "STIX2",
  "description": "Alienvault IP Reputation threat intelligence feed managed by AlienVault",
  "schedule": {
    "interval": {
      "start_time": 1786030387187,
      "period": 1,
      "unit": "DAYS"
    }
  },
  "source": {
    "url_download": {
      "url": "https://reputation.alienvault.com/reputation.generic",
      "feed_format": "csv",
      "has_csv_header_field": false,
      "csv_ioc_value_colum_num": 0
    }
  },
  "ioc_types": [
    "ipv4-addr"
  ],
  "enabled_for_scan": false
}
```
{% include copy-curl.html %}

要再次激活该源，请发送将 `enabled_for_scan` 设置为 `true` 的相同请求。

您无法删除 `URL_DOWNLOAD` 源。删除请求会返回 `Cannot delete built-in tif source config` 错误。
{: .note}

---

## 获取威胁情报源配置详细信息

检索威胁情报源配置详细信息。

### 端点


```json
GET /_plugins/_security_analytics/threat_intel/sources/{source-id}
```

### 请求示例

```json
GET /_plugins/_security_analytics/threat_intel/sources/{source-id}
```
{% include copy-curl.html %}

### 响应示例

```json
{
  "_id": "a-jnfjkAF_uQjn8Weo4",
  "_version": 2,
  "source_config": {
    "name": "my_custom_feed_2",
    "format": "STIX2",
    "type": "S3_CUSTOM",
    "ioc_types": [
      "ipv4_addr",
      "hashes"
    ],
    "description": "this is the description",
    "created_by_user": null,
    "created_at": "2024-06-27T00:52:56.373Z",
    "source": {
      "s3": {
        "bucket_name": "threat-intel-s3-test-bucket",
        "object_key": "bd",
        "region": "us-west-2",
        "role_arn": "arn:aws:iam::540654354201:role/threat_intel_s3_test_role"
      }
    },
    "enabled": true,
    "enabled_time": "2024-06-27T00:52:56.373Z",
    "last_update_time": "2024-06-27T00:52:57.824Z",
    "schedule": {
      "interval": {
        "start_time": 1717097122,
        "period": 1,
        "unit": "Days"
      }
    },
    "state": "AVAILABLE",
    "refresh_type": "FULL",
    "last_refreshed_user": null,
    "last_refreshed_time": "2024-06-27T00:52:56.533Z"
  }
}
```
---

## 搜索威胁情报源 

根据搜索查询搜索威胁情报源匹配项。请求体需要一个搜索查询。有关查询选项，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。


### 端点

```json
POST /_plugins/_security_analytics/threat_intel/sources/_search
```

### 请求示例

```json
POST /_plugins/_security_analytics/threat_intel/sources/_search
{
    "query": {
        "match": {
            "source_config.type": "S3_CUSTOM"
        }
    }
}
```
{% include copy-curl.html %}

### 响应示例

```json
{
    "took": 20,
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
        "max_score": 1.0,
        "hits": [
            {
                "_index": ".opensearch-sap--job",
                "_id": "YEAuV5ABx0lQn6qhY5C1",
                "_version": 2,
                "_seq_no": 1,
                "_primary_term": 1,
                "_score": 1.0,
                "_source": {
                    "source_config": {
                        "name": "my_custom_feed_2",
                        "format": "STIX2",
                        "type": "S3_CUSTOM",
                        "description": "this is the description",
                        "created_by_user": null,
                        "source": {
                            "s3": {
                                "bucket_name": "threat-intelligence-s3-test-bucket",
                                "object_key": "bd",
                                "region": "us-west-2",
                                "role_arn": "arn:aws:iam::540654354201:role/threat_intel_s3_test_role"
                            }
                        },
                        "created_at": 1719449576373,
                        "enabled_time": 1719449576373,
                        "last_update_time": 1719449577824,
                        "schedule": {
                            "interval": {
                                "start_time": 1717097122,
                                "period": 1,
                                "unit": "Days"
                            }
                        },
                        "state": "AVAILABLE",
                        "refresh_type": "FULL",
                        "last_refreshed_time": 1719449576533,
                        "last_refreshed_user": null,
                        "enabled": true,
                        "ioc_types": [
                            "ip",
                            "hash"
                        ]
                    }
                }
            }
        ]
    }
}
```

---

## 删除威胁情报源 API

删除威胁情报源。

### 端点

```json
DELETE /_plugins/_security_analytics/threat_intel/sources/{source-id}
```

### 请求示例

```json
DELETE /_plugins/_security_analytics/threat_intel/sources/2c0u7JAB9IJUg27gcjUp
```
{% include copy-curl.html %}

### 响应示例

```json
{
  "_id": "2c0u7JAB9IJUg27gcjUp"
}
```
---

## 刷新源 

从威胁情报源下载任何 IOC。支持 `S3_CUSTOM` 和 `URL_DOWNLOAD` 类型源。不支持刷新 `IOC_UPLOAD` 源，因为其 IOC 直接在创建请求中提供。

### 端点

```json
POST /_plugins/_security_analytics/threat_intel/sources/{source-id}/_refresh
```

### 请求示例

```json
POST /_plugins/_security_analytics/threat_intel/sources/IJAXz4QBrmVplM4JYxx_/_refresh
```
{% include copy-curl.html %}

### 响应示例

```json
{
 "acknowledged": true
}
```
