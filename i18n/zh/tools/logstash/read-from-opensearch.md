---
layout: default
title: 从 OpenSearch 读取
parent: Logstash
nav_order: 220
redirect_from:
 - /clients/logstash/ship-to-opensearch/
---

# 从 OpenSearch 读取

正如我们使用 [OpenSearch 输出插件](https://github.com/opensearch-project/logstash-output-opensearch)将 Logstash 事件发送到 OpenSearch 集群一样，我们也可以使用 [OpenSearch 输入插件](https://github.com/opensearch-project/logstash-input-opensearch)在 OpenSearch 集群上执行读取操作并将数据加载到 Logstash 中。

OpenSearch 输入插件读取在 OpenSearch 集群上执行的搜索查询结果并将它们加载到 Logstash 中。这让你可以重放测试日志、重新索引以及基于加载的数据执行其他操作。你可以使用 [cron 表达式](https://opensearch.org/docs/latest/monitoring-plugins/alerting/cron/)安排定期运行摄取，或者通过运行一次查询手动将数据加载到 Logstash 中。



## OpenSearch 输入插件

要运行 OpenSearch 输入插件，请将配置添加到 Logstash 的 `config` 文件夹中的 `pipeline.conf` 文件。以下示例运行 `match_all` 查询过滤器并一次性加载数据。

```yml
input {
  opensearch {
    hosts       => "https://hostname:port"
    user        => "admin"
    password    => "admin"
    index       => "logstash-logs-%{+YYYY.MM.dd}"
    query       => '{ "query": { "match_all": {}} }'
  }
}

filter {
}

output {
}
```

要按计划摄取数据，请使用指定你想要的计划的 cron 表达式。例如，要每分钟加载数据，请在 `pipeline.conf` 文件的 input 部分添加 `schedule => "* * * * *"`。

与输出插件一样，在将配置添加到 `pipeline.conf` 文件后，通过提供此文件的路径来启动 Logstash：

 ```bash
 $ bin/logstash -f config/pipeline.conf --config.reload.automatic
 ```

`config/pipeline.conf` 是 `pipeline.conf` 文件的相对路径。你也可以使用绝对路径。

在 `pipeline.conf` 文件的 `output{}` 部分添加 `stdout{}` 会将查询结果打印到控制台。

要将数据重新索引到 OpenSearch 域，请在 `output{}` 部分添加目标域配置，如[此处](https://opensearch.org/docs/latest/tools/logstash/index/)所示。
