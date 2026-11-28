---
layout: default
title: ISM 错误预防 API
parent: ISM 错误预防
grand_parent: 索引状态管理
nav_order: 10
---

# ISM 错误预防 API

ISM 错误预防 API 允许你启用索引状态管理 (ISM) 错误预防并检查验证状态和消息。

## 启用错误预防验证

你可以通过设置 `plugins.index_state_management.validation_service.enabled` 参数来配置错误预防验证。

#### 示例请求

```bash
PUT _cluster/settings
{
   "persistent":{
      "plugins.index_state_management.validation_action.enabled": true
   }
}
```

#### 示例响应

```json
{
  "acknowledged" : true,
  "persistent" : {
    "plugins" : {
      "index_state_management" : {
        "validation_action" : {
          "enabled" : "true"
        }
      }
    }
  },
  "transient" : { }
}
```

## 通过 Explain API 检查验证状态和消息

在 Explain API URI 中传递 `validate_action=true` 路径参数以查看验证状态和消息。

#### 示例请求

```bash
GET _plugins/_ism/explain/test-000001?validate_action=true
```

#### 示例响应

```json
{
  "test-000001" : {
    "index.plugins.index_state_management.policy_id" : "test_rollover",
    "index.opendistro.index_state_management.policy_id" : "test_rollover",
    "index" : "test-000001",
    "index_uuid" : "CgKsxFmQSIa8dWqpbSJmyA",
    "policy_id" : "test_rollover",
    "policy_seq_no" : -2,
    "policy_primary_term" : 0,
    "rolled_over" : false,
    "index_creation_date" : 1667410460649,
    "state" : {
      "name" : "rollover",
      "start_time" : 1667410766045
    },
    "action" : {
      "name" : "rollover",
      "start_time" : 1667411127803,
      "index" : 0,
      "failed" : false,
      "consumed_retries" : 0,
      "last_retry_time" : 0
    },
    "step" : {
      "name" : "attempt_rollover",
      "start_time" : 1667411127803,
      "step_status" : "starting"
    },
    "retry_info" : {
      "failed" : true,
      "consumed_retries" : 0
    },
    "info" : {
      "message" : "上一个操作无法更新 IndexMetaData。"
    },
    "enabled" : false,
    "validate" : {
      "validation_message" : "缺少 rollover_alias 索引设置 [index=test-000001]",
      "validation_status" : "re_validating"
    }
  },
  "total_managed_indices" : 1
}
```

如果你不带值或传递 false 传递参数，则它不会返回验证状态和消息。只有当你传递 `validate_action=true` 时，响应才会返回验证状态和消息。

#### 示例请求

```bash
GET _plugins/_ism/explain/test-000001?validate_action=false
 --- 或者 ---
GET _plugins/_ism/explain/test-000001
```

#### 示例响应

```json
{
  "test-000001" : {
    "index.plugins.index_state_management.policy_id" : "test_rollover",
    "index.opendistro.index_state_management.policy_id" : "test_rollover",
    "index" : "test-000001",
    "index_uuid" : "CgKsxFmQSIa8dWqpbSJmyA",
    "policy_id" : "test_rollover",
    "policy_seq_no" : -2,
    "policy_primary_term" : 0,
    "rolled_over" : false,
    "index_creation_date" : 1667410460649,
    "state" : {
      "name" : "rollover",
      "start_time" : 1667410766045
    },
    "action" : {
      "name" : "rollover",
      "start_time" : 1667411127803,
      "index" : 0,
      "failed" : false,
      "consumed_retries" : 0,
      "last_retry_time" : 0
    },
    "step" : {
      "name" : "attempt_rollover",
      "start_time" : 1667411127803,
      "step_status" : "starting"
    },
    "retry_info" : {
      "failed" : true,
      "consumed_retries" : 0
    },
    "info" : {
      "message" : "上一个操作无法更新 IndexMetaData。"
    },
    "enabled" : false
  },
  "total_managed_indices" : 1
}
```
