---
layout: default
title: 监控搜索质量
nav_order: 70
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 监控搜索质量
**3.4 版本引入**
{: .label .label-purple }

搜索质量不是静态的。即使您的排名算法保持不变，索引数据也会演变，流行度和时效性等信号会波动，用户查询也会随时间变化。

要检测和防止相关性的意外变化，您应该持续监控搜索质量。您可以配置 cron 计划以定期运行搜索评估实验。


每个作业只能有一个计划。要修改计划，请删除现有计划并创建新计划。删除计划也会删除其关联的历史数据。

## 使用搜索相关性工作台计划搜索评估

首次成功运行搜索评估后，会出现一个时钟图标，允许您计划实验，如下图所示。

![计划实验运行]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/experiment_scheduled_icon.png)

在计划页面上，配置您希望实验运行的频率，如下图所示。

![设置运行频率的计划]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/experiment_scheduled_modal.png)

### 评估搜索质量

计划实验后，新的仪表板图标可让您随时间监控搜索结果。由于仪表板每天评估结果，数据可能需要最多 24 小时才能填充并显示有意义的洞察。

![随时间查看搜索质量]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/experiment_scheduled_dashboard.png)


## 使用 API 计划搜索评估

您可以使用 API 创建定期计划的实验。您要计划的实验必须已存在。

### 端点

```json
POST _plugins/_search_relevance/experiments/schedule
```

### 请求正文字段

下表列出了可用的输入参数。

字段 | 数据类型 | 描述
:---  | :--- | :---
`experimentId` | 字符串 | 要重新运行的实验 ID。
`cronExpression` | 字符串 | 以 UTC 运行评估的 cron 计划。

### 示例请求

以下请求将实验计划为每晚凌晨 1 点运行：

```json
POST _plugins/_search_relevance/experiments/schedule
{
  "experimentId": "6282afa6-fa14-49c8-a627-ac1d5204d357",
  "cronExpression": "0 1 * * *"
}
```
{% include copy-curl.html %}

## 管理计划实验

您可以使用以下 API 检索或删除计划实验。

### 检索计划实验

此 API 检索可用的计划实验。

#### 端点

```json
GET _plugins/_search_relevance/experiments/schedule
GET _plugins/_search_relevance/experiments/schedule/{experiment_id}
```

#### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `experiment_id` | 字符串 | 要检索的计划实验的 ID。如果未提供，则检索所有计划实验。 |

#### 示例请求

```json
GET _plugins/_search_relevance/experiments/schedule/6282afa6-fa14-49c8-a627-ac1d5204d357
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 17,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": null,
    "hits": [
      {
        "_index": ".search-relevance-scheduled-experiment-jobs",
        "_id": "6282afa6-fa14-49c8-a627-ac1d5204d357",
        "_score": null,
        "_source": {
          "id": "6282afa6-fa14-49c8-a627-ac1d5204d357",
          "enabled": true,
          "schedule": {
            "cron": {
              "expression": "0 0 * * *",
              "timezone": "America/Los_Angeles"
            }
          },
          "enabledTime": 1758320475601,
          "lastUpdateTime": 1758320475601,
          "timestamp": "2025-09-19T00:00:00.602Z"
        },
        "sort": [
          "2025-09-19T00:00:00.602Z"
        ]
      }
    ]
  }
}
```

### 删除计划实验

您可以使用计划实验 ID 删除计划实验。

#### 端点

```json
DELETE _plugins/_search_relevance/experiments/schedule/<experiment_id>
```

### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `experiment_id` | 字符串 | 要删除的计划实验的 ID。 |


#### 示例请求

```json
DELETE _plugins/_search_relevance/experiments/schedule/6282afa6-fa14-49c8-a627-ac1d5204d357
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index": ".search-relevance-scheduled-experiment-jobs",
  "_id": "6282afa6-fa14-49c8-a627-ac1d5204d357",
  "_version": 2,
  "result": "deleted",
  "forced_refresh": true,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 17,
  "_primary_term": 1
}
```
