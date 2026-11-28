---
layout: default
title: 使用 cron 实用程序调度报告
nav_order: 20
parent: 使用 CLI 生成报告
grand_parent: 报告
redirect_from:
  - /dashboards/reporting-cli/rep-cli-cron/
---

# 使用 cron 实用程序调度报告

你可以使用 cron 命令行实用程序通过 Reporting CLI 启动定期在任何日期或时间间隔运行的报告请求。按照 cron 表达式语法指定要启动的命令之前的日期和时间。

要了解 cron 表达式语法，请参阅 [Cron 表达式参考]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/cron/)。要获取 cron 帮助，请通过运行以下命令打开 man 页面：

```
man cron
```

### 先决条件

- 你需要一台安装了 cron 的机器。
- 你需要安装 Reporting CLI。请参阅[下载并安装 Reporting CLI 工具]({{site.url}}{{site.baseurl}}/dashboards/reporting-cli/rep-cli-install/)

## 指定报告详情

通过运行以下命令打开 crontab 编辑器：

```
crontab -e
```
在 crontab 编辑器中，输入报告请求。以下示例显示了每天上午 8:00 运行的 cron 报告：

```
0 8 * * * opensearch-reporting-cli -u https://playground.opensearch.org/app/dashboards#/view/084aed50-6f48-11ed-a3d5-1ddbf0afc873 -e ses -s <sender_email> -r <recipient_email>
```
