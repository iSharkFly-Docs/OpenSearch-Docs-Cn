---
layout: default
title: ISM API
parent: 索引状态管理
nav_order: 5
redirect_from:
  - /im-plugin/ism/api/
---

# ISM API

使用索引状态管理 (ISM) API 可以通过编程方式管理策略和托管索引。

---

#### 目录
- TOC
{:toc}


---

## 创建策略
引入版本 1.0
{: .label .label-purple }

创建策略。

#### 请求

```json
PUT _plugins/_ism/policies/policy_id
{
  "policy": {
    "description": "示例策略",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [],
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
            "delete": {}
          }
        ]
      }
    ]
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_id": "policy_id",
  "_version": 1,
  "_primary_term": 1,
  "_seq_no": 0,
  "policy": {
    "policy_id": "policy_id",
    "description": "示例策略",
    "last_updated_time": 1611258064520,
    "schema_version": 1,
    "error_notification": null,
    "default_state": "hot",
    "states": [...]
  }
}
```

---

## 更新策略
引入版本 1.0
{: .label .label-purple }

更新策略。你必须提供 `seq_no` 和 `primary_term` 参数。

#### 请求

```json
PUT _plugins/_ism/policies/policy_id?if_seq_no=0&if_primary_term=1
{
  "policy": {
    "description": "更新的策略",
    "default_state": "hot",
    "states": [...]
  }
}
```
{% include copy-curl.html %}

---

## 获取策略
引入版本 1.0
{: .label .label-purple }

获取策略详情。

#### 请求

```json
GET _plugins/_ism/policies/policy_id
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_id": "policy_id",
  "_version": 1,
  "_seq_no": 0,
  "_primary_term": 1,
  "policy": {
    "policy_id": "policy_id",
    "description": "示例策略",
    "last_updated_time": 1611258064520,
    "schema_version": 1,
    "error_notification": null,
    "default_state": "hot",
    "states": [...]
  }
}
```

---

## 删除策略
引入版本 1.0
{: .label .label-purple }

删除策略。

#### 请求

```json
DELETE _plugins/_ism/policies/policy_id
```
{% include copy-curl.html %}

---

## 将策略添加到索引
引入版本 1.0
{: .label .label-purple }

将策略添加到索引。

#### 请求

```json
POST _plugins/_ism/add/my-index
{
  "policy_id": "policy_id"
}
```
{% include copy-curl.html %}

你也可以使用索引模式：

```json
POST _plugins/_ism/add/log-*
{
  "policy_id": "policy_id"
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

## 从索引移除策略
引入版本 1.0
{: .label .label-purple }

从索引移除策略。

#### 请求

```json
POST _plugins/_ism/remove/my-index
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

## 更改策略
引入版本 1.0
{: .label .label-purple }

更改索引的策略。

#### 请求

```json
POST _plugins/_ism/change_policy/my-index
{
  "policy_id": "new_policy_id"
}
```
{% include copy-curl.html %}

你可以指定索引在当前状态完成后应转换到的新状态：

```json
POST _plugins/_ism/change_policy/my-index
{
  "policy_id": "new_policy_id",
  "state": "warm"
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

## 重试失败的索引
引入版本 1.0
{: .label .label-purple }

重试失败的托管索引。

#### 请求

```json
POST _plugins/_ism/retry/my-index
{
  "state": "hot"
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

## 解释索引
引入版本 1.0
{: .label .label-purple }

获取有关托管索引当前状态的详细信息。

#### 请求

```json
GET _plugins/_ism/explain/my-index
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "my-index": {
    "index.plugins.index_state_management.policy_id": "policy_id",
    "index": "my-index",
    "index_uuid": "...",
    "policy_id": "policy_id",
    "policy_seq_no": 0,
    "policy_primary_term": 1,
    "rolled_over": false,
    "index_creation_date": 1611258064520,
    "state": {
      "name": "hot",
      "start_time": 1611258064520
    },
    "action": {
      "name": "rollover",
      "start_time": 1611258064520,
      "index": 0,
      "failed": false,
      "consumed_retries": 0,
      "last_retry_time": 0
    },
    "step": {
      "name": "attempt_rollover",
      "start_time": 1611258064520,
      "step_status": "completed"
    },
    "retry_info": {
      "failed": false,
      "consumed_retries": 0
    },
    "info": {
      "message": "滚动条件尚未满足"
    },
    "enabled": true
  },
  "total_managed_indices": 1
}
```

你可以使用通配符获取多个索引的信息：

```json
GET _plugins/_ism/explain/log-*
```
{% include copy-curl.html %}

---

## 获取所有策略

获取所有策略。

#### 请求

```json
GET _plugins/_ism/policies
```
{% include copy-curl.html %}

你可以使用查询参数进行分页：

```json
GET _plugins/_ism/policies?from=0&size=10
```
{% include copy-curl.html %}
