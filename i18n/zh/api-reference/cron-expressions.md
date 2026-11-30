---
layout: default
title: Cron 表达式
nav_order: 165
redirect_from:
  - /monitoring-plugins/alerting/cron/
  - /observing-your-data/alerting/cron/
---

# Cron 表达式

几个 OpenSearch 功能接受 cron 表达式用于调度，包括[索引状态管理]({{site.url}}{{site.baseurl}}/im-plugin/ism/policies/)、[告警]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/)和[异常检测]({{site.url}}{{site.baseurl}}/observing-your-data/ad/index/)。OpenSearch 使用标准的 UNIX cron 语法。所有调度时间均为 UTC。

Cron 表达式具有以下格式：

```
<minutes> <hours> <day_of_month> <month> <day_of_week>
```

下表描述了每个字段。

| 字段 | 值 | 特殊字符 |
| :--- | :--- | :--- |
| 分钟 | 0--59 | `, - * /` |
| 小时 | 0--23 | `, - * /` |
| 日期 | 1--31 | `, - * /` |
| 月份 | 1--12 或 JAN--DEC（不区分大小写） | `, - * /` |
| 星期 | 0--7（0 和 7 都是星期日）或 SUN--SAT（不区分大小写） | `, - * /` |

下表描述了特殊字符。

| 字符 | 描述 |
| :--- | :--- |
| `*` | 匹配所有值。例如，月份字段中的 `*` 匹配每个月。 |
| `-` | 范围。例如，`day_of_week` 中的 `1-5` 匹配星期一到星期五。 |
| `,` | 多个值。例如，`day_of_week` 中的 `1,3,5` 表示星期一、星期三和星期五。 |
| `/` | 增量。例如，分钟中的 `0/15` 表示从第 0 分钟开始每 15 分钟。 |

两个字段指定日期：`day_of_month` 和 `day_of_week`。如果您在两者中都使用非通配符值，则只要任一字段与时间匹配，调度就会运行。例如，`15 2 1,15 * 1` 在 UTC 时间凌晨 2:15 在每月的第 1 天、第 15 天以及每个星期一运行。要调度单个日期，请设置一个字段并将另一个字段保留为 `*`。

## 示例

| 表达式 | 描述 |
| :--- | :--- |
| `5 9 * * *` | 每天 UTC 时间上午 9:05 |
| `0/15 9 * * *` | UTC 时间上午 9:00 到 9:45 每 15 分钟 |
| `5 9 * * 1-5` | UTC 时间星期一到星期五上午 9:05 |
| `5 9 * * MON-FRI` | UTC 时间星期一到星期五上午 9:05（使用命名的星期） |
| `45 13 1-31/2 * *` | UTC 时间每隔一天下午 1:45 |
| `0/10 * * * 6-7` | 星期六和星期日每 10 分钟 |
| `0 0-23/3 1 1-12/2 *` | 每隔一个月的第 1 天每 3 小时 |

## 相关文档

- [常用 REST 参数]({{site.url}}{{site.baseurl}}/api-reference/common-parameters/)
- [索引名称语法]({{site.url}}{{site.baseurl}}/api-reference/index-name-syntax/)
- [支持的单位]({{site.url}}{{site.baseurl}}/api-reference/units/)
