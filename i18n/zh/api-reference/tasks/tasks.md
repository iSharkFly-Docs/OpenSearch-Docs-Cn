---
layout: default
title: Tasks APIs
has_children: yes
nav_order: 130
redirect_from:
 - /opensearch/rest-api/tasks/
 - /api-reference/tasks/
---

# 任务 API
**引入版本 1.0**
{: .label .label-purple }

_任务_是您在集群中运行的任何操作。例如，在您的图书数据集合中搜索书名或作者名称就是一个任务。当您运行 OpenSearch 时，会自动创建一个任务来监控集群的运行状况和性能。有关集群中当前执行的所有任务的更多信息，您可以使用 `tasks` API 操作。

## 将标头附加到任务

为了更好地跟踪，将请求与任务关联，您可以在 `curl` 命令的 HTTPS 请求读取器中提供 `X-Opaque-Id:<ID_number>` 标头。API 将在返回的结果中附加指定的标头。

以下请求返回 `X-Opaque-Id` 为 `111111` 的任务：

```bash
curl -i -H "X-Opaque-Id: 111111" "https://localhost:9200/_tasks" -u 'admin:<custom-admin-password>' --insecure
```
{% include copy.html %}

`_tasks` 操作返回以下结果：

```json
HTTP/1.1 200 OK
X-Opaque-Id: 111111
content-type: application/json; charset=UTF-8
content-length: 768

{
  "nodes": {
    "Mgqdm0r9SEGClWxp_RbnaQ": {
      "name": "opensearch-node1",
      "transport_address": "172.18.0.4:9300",
      "host": "172.18.0.4",
      "ip": "172.18.0.4:9300",
      "roles": [
        "data",
        "ingest",
        "master",
        "remote_cluster_client"
      ],
      "tasks": {
        "Mgqdm0r9SEGClWxp_RbnaQ:30072": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 30072,
          "type": "direct",
          "action": "cluster:monitor/tasks/lists[n]",
          "start_time_in_millis": 1613166701725,
          "running_time_in_nanos": 245400,
          "cancellable": false,
          "parent_task_id": "Mgqdm0r9SEGClWxp_RbnaQ:30071",
          "headers": {
            "X-Opaque-Id": "111111"
          }
        },
        "Mgqdm0r9SEGClWxp_RbnaQ:30071": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 30071,
          "type": "transport",
          "action": "cluster:monitor/tasks/lists",
          "start_time_in_millis": 1613166701725,
          "running_time_in_nanos": 658200,
          "cancellable": false,
          "headers": {
            "X-Opaque-Id": "111111"
          }
        }
      }
    }
  }
}
```
此操作支持与 `tasks` 操作相同的参数。以下示例显示如何将 `X-Opaque-Id` 与特定任务关联：

```bash
curl -i -H "X-Opaque-Id: 123456" "https://localhost:9200/_tasks?nodes=opensearch-node1" -u 'admin:<custom-admin-password>' --insecure
```
{% include copy.html %}
