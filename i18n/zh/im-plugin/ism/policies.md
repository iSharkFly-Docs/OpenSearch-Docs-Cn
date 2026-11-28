---
layout: default
title: 策略
parent: 索引状态管理
nav_order: 2
redirect_from:
  - /im-plugin/ism/policies/
---

# 策略

策略是 ISM 功能的核心，定义了自动索引管理行为。策略包含状态、转换和操作，它们共同组成了完整的索引生命周期管理工作流。

---

#### 目录
1. TOC
{:toc}


---

## 策略结构

ISM 策略包含以下组件：

```json
{
  "policy": {
    "description": "策略描述",
    "default_state": "initial_state",
    "states": [
      {
        "name": "state_name",
        "actions": [...],
        "transitions": [...]
      }
    ],
    "ism_template": {
      "index_patterns": ["log-*"],
      "priority": 100
    }
  }
}
```

### 策略字段

字段 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`description` | 策略的描述。 | 字符串 | 否
`default_state` | 索引开始的初始状态名称。 | 字符串 | 是
`states` | 策略中状态的列表。 | 数组 | 是
`ism_template` | ISM 模板定义，用于自动将策略应用于索引。 | 对象 | 否

## 状态

状态定义了索引在某个时间点的配置。每个状态有一个名称、零个或多个操作以及零个或多个转换。

```json
{
  "name": "hot",
  "actions": [
    {
      "rollover": {
        "min_doc_count": 1000000
      }
    }
  ],
  "transitions": [
    {
      "state_name": "warm",
      "conditions": {
        "min_index_age": "30d"
      }
    }
  ]
}
```

### 状态字段

字段 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`name` | 状态的名称。 | 字符串 | 是
`actions` | 在此状态中执行的操作列表。 | 数组 | 否
`transitions` | 定义移动到另一个状态的条件。 | 数组 | 否

## 操作

操作是在状态中执行的例程。ISM 支持以下操作：

### force_merge

将索引中的段强制合并为指定数量的段。

```json
{
  "force_merge": {
    "max_num_segments": 1
  }
}
```

参数 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`max_num_segments` | 要合并到的段数。 | 整数 | 是

### read_only

将索引设置为只读。

```json
{
  "read_only": {}
}
```

### read_write

将索引设置为可读写。

```json
{
  "read_write": {}
}
```

### replica_count

设置索引的副本数量。

```json
{
  "replica_count": {
    "number_of_replicas": 2
  }
}
```

参数 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`number_of_replicas` | 要设置的副本数。 | 整数 | 是

### close

关闭索引。

```json
{
  "close": {}
}
```

### open

打开索引。

```json
{
  "open": {}
}
```

### delete

删除索引。

```json
{
  "delete": {}
}
```

### rollover

如果索引满足滚动条件，则创建一个新索引。

```json
{
  "rollover": {
    "min_doc_count": 1000000,
    "min_index_age": "7d",
    "min_size": "50gb"
  }
}
```

参数 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`min_doc_count` | 触发滚动的最小文档数。 | 整数 | 否
`min_index_age` | 触发滚动的最小索引年龄。 | 字符串 | 否
`min_size` | 触发滚动的最小索引大小。 | 字符串 | 否
`min_primary_shard_size` | 触发滚动的最小主分片大小。 | 字符串 | 否

### notification

发送通知。

```json
{
  "notification": {
    "destination": {
      "chime": {
        "url": "https://hooks.chime.aws/..."
      }
    },
    "message_template": {
      "source": "索引 {{ctx.index}} 已达到 {{ctx.index_age}} 天"
    }
  }
}
```

### snapshot

创建索引快照。

```json
{
  "snapshot": {
    "repository": "my-repo",
    "snapshot": "my-snapshot-{{ctx.index}}"
  }
}
```

参数 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`repository` | 快照存储库名称。 | 字符串 | 是
`snapshot` | 快照名称。 | 字符串 | 是

### index_priority

设置索引优先级。

```json
{
  "index_priority": {
    "priority": 100
  }
}
```

参数 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`priority` | 索引恢复优先级。 | 整数 | 是

### allocation

设置分片分配规则。

```json
{
  "allocation": {
    "require": {
      "box_type": "warm"
    }
  }
}
```

### rollup

创建索引滚动作业。

```json
{
  "rollup": {
    "ism_rollup": {
      "target_index": "rollup-{{ctx.index}}",
      "description": "滚动作业",
      "page_size": 1000,
      "dimensions": [...],
      "metrics": [...]
    }
  }
}
```

### shrink

收缩索引到更少的主分片。

```json
{
  "shrink": {
    "num_new_shards": 1
  }
}
```

参数 | 描述 | 类型 | 必需
:--- | :--- | :--- | :---
`num_new_shards` | 收缩后的主分片数。 | 整数 | 是

## 转换

转换定义了从一个状态移动到另一个状态的条件。

```json
{
  "transitions": [
    {
      "state_name": "warm",
      "conditions": {
        "min_index_age": "30d"
      }
    }
  ]
}
```

### 转换条件

条件 | 描述 | 类型
:--- | :--- | :---
`min_index_age` | 转换的最小索引年龄。 | 字符串
`min_doc_count` | 转换的最小文档数。 | 整数
`min_size` | 转换的最小索引大小。 | 字符串
`cron` | 基于 cron 表达式的转换。 | 对象
`min_rollover_age` | 自上次滚动以来的最小年龄。 | 字符串

## ISM 模板

ISM 模板让你可以在创建索引时自动将策略与索引匹配。

```json
{
  "policy": {
    "description": "日志策略",
    "default_state": "hot",
    "states": [...],
    "ism_template": {
      "index_patterns": ["log-*", "logs-*"],
      "priority": 100
    }
  }
}
```

如果多个策略匹配一个索引模式，优先级最高的策略将被应用。

### 通配符

ISM 模板支持以下通配符：

- `*` - 匹配任意数量的字符
- `?` - 匹配单个字符

## 错误处理

如果操作失败，ISM 会根据策略的错误处理配置进行重试。

```json
{
  "error_notification": {
    "destination": {
      "slack": {
        "url": "https://hooks.slack.com/..."
      }
    },
    "message_template": {
      "source": "策略 {{ctx.policy_id}} 在索引 {{ctx.index}} 上失败"
    }
  }
}
```

## 示例策略

### 日志滚动策略

```json
{
  "policy": {
    "description": "日志滚动和保留策略",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [
          {
            "rollover": {
              "min_doc_count": 10000000,
              "min_size": "50gb",
              "min_index_age": "7d"
            }
          }
        ],
        "transitions": [
          {
            "state_name": "warm",
            "conditions": {
              "min_rollover_age": "1d"
            }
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
                "box_type": "warm"
              }
            }
          },
          {
            "force_merge": {
              "max_num_segments": 1
            }
          }
        ],
        "transitions": [
          {
            "state_name": "cold",
            "conditions": {
              "min_index_age": "30d"
            }
          }
        ]
      },
      {
        "name": "cold",
        "actions": [
          {
            "read_only": {}
          }
        ],
        "transitions": [
          {
            "state_name": "delete",
            "conditions": {
              "min_index_age": "90d"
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
        ],
        "transitions": []
      }
    ],
    "ism_template": {
      "index_patterns": ["log-*"],
      "priority": 100
    }
  }
}
```
