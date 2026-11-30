---
layout: default
title: 使用 cron 实用程序计划报告
nav_order: 20
parent: 使用 CLI 进行报告
grand_parent: 报告
redirect_from:
  - /reporting/rep-cli-cron/
  - /dashboards/reporting-cli/rep-cli-cron/
---

# 使用 cron 实用程序计划报告

使用 cron 命令行实用程序按计划运行报告 CLI。每个 cron 条目由指定何时运行的 cron 表达式组成，后跟要运行的命令。

要了解 cron 表达式语法，请参阅 [Cron 表达式]({{site.url}}{{site.baseurl}}/api-reference/cron-expressions/)。要获取 cron 帮助，请通过运行以下命令打开手册页:

```bash
man crontab
```
{% include copy.html %}

## 前提条件

- 安装了 cron 的机器。
- 报告 CLI。有关说明，请参阅[下载并安装报告 CLI 工具]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-install/)。

## 指定计划

Cron 使用最小的 `PATH` 运行命令，该 PATH 通常仅包含 `/usr/bin` 和 `/bin`，因此除非您在 crontab 中设置 `PATH`，否则 cron 无法找到 `node` 和 `opensearch-reporting-cli` 命令。要查找包含这些命令的目录，请运行以下命令:

```bash
dirname "$(command -v node)" "$(command -v opensearch-reporting-cli)"
```
{% include copy.html %}

通过运行以下命令打开 crontab 编辑器:

```bash
crontab -e
```
{% include copy.html %}

在 crontab 编辑器中，将 `PATH` 设置为包含前面命令返回的目录，然后添加报告请求。以下示例每天上午 8:00 生成报告并使用 Amazon SES 通过电子邮件发送:

```
PATH=/usr/local/bin:/usr/bin:/bin
0 8 * * * opensearch-reporting-cli -u '<dashboards-url>' -e ses -s <sender-email> -r <recipient-email>
```

Cron 将命令中的每个 `%` 字符转换为新行，OpenSearch Dashboards URL 通常包含 `%` 字符。将 URL 用单引号括起来，并将 URL 中的每个 `%` 字符转义为 `\%`。或者，将 URL 存储在 `.env` 文件中，如以下部分所述。
{: .important}

如果您使用 `-n` 选项指定文件名，报告 CLI 在第二次运行时会失败，因为已存在同名文件。省略文件名以使用带时间戳的文件名保存每个报告，或在下次运行之前删除上一个报告。
{: .note}

## 将报告设置存储在 .env 文件中

您可以将 URL 和其他选项存储在 `.env` 文件中，而不是在 cron 命令中提供。`.env` 文件中的值不需要转义。Cron 从您的主目录运行命令，因此在运行报告 CLI 之前切换到包含 `.env` 文件的目录。

例如，创建包含以下变量的 `/home/<user>/reports/.env` 文件:

```
OPENSEARCH_URL="<dashboards-url>"
OPENSEARCH_TRANSPORT=smtp
OPENSEARCH_SMTP_HOST=<smtp-host>
OPENSEARCH_SMTP_PORT=<smtp-port>
OPENSEARCH_FROM=<sender-email>
OPENSEARCH_TO=<recipient-email>
```

然后将以下条目添加到 crontab:

```
PATH=/usr/local/bin:/usr/bin:/bin
0 8 * * * cd /home/<user>/reports && opensearch-reporting-cli
```

有关更多信息，请参阅[在报告 CLI 中使用环境变量]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-env-var/)。
