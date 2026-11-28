---
layout: default
title: 触发器
nav_order: 40
grand_parent: 告警
parent: 监控器
---

# 触发器

创建触发器的方式因创建监控器时选择的监控器方法而异。监控器方法包括 **可视化编辑器**、**提取查询编辑器** 和 **异常检测器**。在以下部分中了解有关每种类型的更多信息。

## 创建触发器

要创建触发器：

1. 在 **创建监控器** 窗口中，选择 **添加触发器**。
2. 输入触发器名称、严重性级别和触发条件。严重性级别从 1（最高）到 5（最低）有助于管理告警。例如，高严重性级别（例如，1 或 2）的触发器可能会通知特定个人，而低严重性级别（4 或 5）的触发器可能会通知聊天室。触发条件包括"大于"、"小于"和"等于"。

查询级监控器对查询结果运行一次触发器脚本，桶级监控器对每个桶运行触发器脚本。创建最适合监控器方法的触发器。要运行多个脚本，你必须创建多个触发器。
{: .note}

## 可视化编辑器

对于查询级监控器的触发条件，为创建监控器时选择的聚合和时间范围指定阈值（例如，"小于 1,000"或"等于 10"）。当你增加或减少阈值时，线会上下移动。一旦超过此线，触发器评估为 `true`。

对于桶级监控器，你必须为聚合和时间范围指定阈值和值。你可以使用最多五个条件来细化触发器。可选地，你还可以使用关键字过滤器来过滤索引中的特定字段。

对于文档级监控器，使用表示由逻辑 `OR` 运算符连接的多个查询的标签。要创建多查询触发器：

1. 选择 **按文档监控器**。
2. 选择数据源。
3. 输入查询名称和字段信息。例如，将查询设置为搜索 `region` 字段，运算符为"是"或"不是"，值为"us-west-2"。
4. 选择 **添加标签** 并输入标签名称。
5. 通过选择 **添加另一个查询** 创建第二个查询，并为其添加相同的标签。

现在你可以创建触发条件并指定标签名称。这将创建一个组合触发器，检查两个都包含相同标签的查询。监控器使用逻辑 `OR` 操作检查两个查询，如果任一查询的条件满足，就会生成告警通知。

## 提取查询编辑器

对于查询级监控器，指定返回 `true` 或 `false` 的 Painless 脚本。Painless 是默认的 OpenSearch 脚本语言，语法类似于 Groovy。

触发条件脚本围绕 `ctx.results[0]` 变量展开，该变量对应于提取查询响应。例如，脚本可能引用 `ctx.results[0].hits.total.value` 或 `ctx.results[0].hits.hits[i]._source.error_code`。

返回值为 `true` 表示触发条件已满足，触发器应运行其操作。使用 **运行** 按钮测试脚本。

**触发条件** 旁边的 **信息** 链接包含可用于查询的变量和结果的有用摘要。
{: .tip }

桶级监控器要求你在触发条件中指定更多信息。至少，你必须有以下字段：

- `buckets_path`：将变量名称映射到脚本中使用的指标。
- `parent_bucket_path`：多桶聚合的路径。路径可以包含单桶聚合，但最后一个聚合必须是多桶。例如，如果你有一个管道如 `agg1>agg2>agg3`，`agg1` 和 `agg2` 是单桶聚合，但 `agg3` 必须是多桶聚合。
- `script`：OpenSearch 运行以评估是否触发任何告警的脚本。

以下是一个示例脚本：

```json
{
  "buckets_path": {
    "count_var": "_count"
  },
  "parent_bucket_path": "composite_agg",
  "script": {
    "source": "params.count_var > 5"
  }
}
```

将 `count_var` 变量映射到 `_count` 指标后，你可以在脚本中使用 `count_var` 并引用 `_count` 数据。`composite_agg` 是多桶聚合的路径。

## 异常检测器

要使用异常检测器方法：

1. 对于 **触发器类型**，选择 **异常检测器等级和置信度**。
2. 为创建监控器时选择的聚合和时间范围指定 **异常等级条件**，例如，"大于 0.7"或"等于 0.5"。*异常等级* 是 0 到 1 之间的数字，表示数据点的异常程度。
3. 为之前选择的聚合和时间范围指定 **异常置信度条件**，"大于 0.7"或"等于 0.5"。*异常置信度* 是对报告的异常等级与预期异常等级匹配概率的估计。当你增加和减少阈值时，线会上下移动。一旦超过此线，触发器评估为 `true`。

### 示例脚本


```groovy
// 如果查询返回任何文档，则评估为 true
ctx.results[0].hits.total.value > 0
```

```groovy
// 如果 avg_cpu 聚合超过 90，则返回 true
if (ctx.results[0].aggregations.avg_cpu.value > 90) {
  return true;
}
```

```groovy
// 执行一些粗略的自定义评分，如果该分数超过某个值则返回 true
int score = 0;
for (int i = 0; i < ctx.results[0].hits.hits.length; i++) {
  // 500 错误的权重是 503 错误的 10 倍
  if (ctx.results[0].hits.hits[i]._source.http_status_code == "500") {
    score += 10;
  } else if (ctx.results[0].hits.hits[i]._source.http_status_code == "503") {
    score += 1;
  }
}
if (score > 99) {
  return true;
} else {
  return false;
}
```

#### 触发器变量

变量 | 数据类型 | 描述
:--- | :--- | : ---
`ctx.trigger.id` | 字符串 | 触发器 ID。
`ctx.trigger.name` | 字符串 | 触发器名称。
`ctx.trigger.severity` | 字符串 | 触发器严重性。
`ctx.trigger.condition`| 对象 | 包含创建监控器时使用的 Painless 脚本。
`ctx.trigger.condition.script.source` | 字符串 | 用于定义脚本的语言。必须是 Painless。
`ctx.trigger.condition.script.lang` | 字符串 | 用于定义触发器的脚本。
`ctx.trigger.actions`| 数组 | 包含一个元素的数组，其中包含有关监控器需要触发的操作的信息。

#### 其他变量

变量 | 数据类型 | 描述
:--- | :--- : :---
`ctx.results` | 数组 | 具有一个元素的数组（`ctx.results[0]`）。包含查询结果。如果触发器无法检索结果，此变量为空。请参阅 `ctx.error`。
`ctx.last_update_time` | 毫秒 | 监控器上次更新的 Unix 纪元时间。
`ctx.periodStart` | 字符串 | 告警触发期间开始的 Unix 时间戳。例如，如果监控器每 10 分钟运行一次，一个周期可能在 10:40 开始，在 10:50 结束。
`ctx.periodEnd` | 字符串 | 告警触发期间的结束。
`ctx.error` | 字符串 | 如果触发器无法检索结果或无法评估（通常是由于编译错误或空指针异常），则显示错误消息。否则为 null。
`ctx.alert` | 对象 | 当前活动的告警（如果存在）。包括 `ctx.alert.id`、`ctx.alert.version` 和 `ctx.alert.isAcknowledged`。如果没有活动告警，则为 null。仅适用于查询级监控器。
`ctx.dedupedAlerts` | 对象 | 已触发的告警。OpenSearch 保留现有告警以防止插件创建无限数量的相同告警。仅适用于桶级监控器。
`ctx.newAlerts` | 对象 | 新创建的告警。仅适用于桶级监控器。
`ctx.completedAlerts` | 对象 | 不再进行中的告警。仅适用于桶级监控器。
`bucket_keys` | 字符串 | 监控器桶键值的逗号分隔列表。仅适用于 `ctx.dedupedAlerts`、`ctx.newAlerts` 和 `ctx.completedAlerts`。通过 `ctx.dedupedAlerts[0].bucket_keys` 访问。
`parent_bucket_path` | 字符串 | 触发告警的桶的父桶路径。通过 `ctx.dedupedAlerts[0].parent_bucket_path` 访问。
