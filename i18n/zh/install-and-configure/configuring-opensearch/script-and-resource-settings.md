---
layout: default
title: 脚本和资源设置
parent: 配置 OpenSearch
nav_order: 160
---

# 脚本和资源设置

OpenSearch 提供用于管理脚本编译行为和资源文件监控的设置。这些设置有助于控制脚本性能、安全性以及配置文件和其他资源的自动重新加载。

要了解如何应用这些设置，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## 资源重新加载设置

资源重新加载设置控制配置文件、安全证书和 OpenSearch 需要监视更改的其他资源的监控和自动重新加载。

OpenSearch 支持以下静态资源重新加载设置：

- `resource.reload.enabled`（静态，布尔值）：启用或禁用资源监视器服务。启用后，OpenSearch 监视已注册资源的更改并定期重新加载它们。这对于自动检测配置文件、安全证书和其他资源的更改非常有用，而无需重新启动集群。默认值为 `true`。

- `resource.reload.interval.low`（静态，时间单位）：设置低频资源监控的重新加载间隔。以低频注册的资源将在此间隔检查更改。这通常用于不经常更改的资源，如配置文件。默认值为 `60s`（60 秒）。

- `resource.reload.interval.medium`（静态，时间单位）：设置中频资源监控的重新加载间隔。以中频注册的资源将在此间隔检查更改。这为中度变化的资源提供了响应性和系统负载之间的平衡。默认值为 `30s`（30 秒）。

- `resource.reload.interval.high`（静态，时间单位）：设置高频资源监控操作的重新加载间隔。此设置控制 OpenSearch 检查需要频繁监控的资源（如配置文件或安全证书）的更改的频率。更频繁的检查可以更快地响应更改，但会消耗更多的系统资源。资源监视器服务将此设置用于高优先级资源。默认值为 `5s`。

## 脚本大小设置

OpenSearch 支持以下动态脚本大小设置：

- `script.max_size_in_bytes`（动态，整数）：设置单个脚本的最大大小（以字节为单位）。OpenSearch 拒绝更长的脚本。默认值为 `65535`。

仅在删除任何超过新值的存储脚本后才降低 `script.max_size_in_bytes`。OpenSearch 接受该设置但随后无法应用它，并且节点停止应用进一步的集群状态更新，直到删除该设置。
{: .warning}

## 脚本编译设置

OpenSearch 在首次使用时编译脚本并缓存编译结果，因此仅在脚本定义更改时才重新编译脚本。编译速率限制限制了节点在时间窗口内执行的新编译数量，这可以防止大量唯一脚本在编译时消耗节点的 CPU。有关缓存和速率限制如何应用于工作负载的说明，请参阅[编译限制和缓存]({{site.url}}{{site.baseurl}}/scripting/using-scripts/#compilation-limits-and-caching)。

`script.max_compilations_rate` 的值确定缓存和速率限制是否为每个脚本上下文单独跟踪或在集群之间共享。OpenSearch 支持以下脚本编译设置：

- `script.max_compilations_rate`（动态，字符串）：设置为 `use-context` 以为每个脚本上下文提供自己的缓存和编译速率，通过[脚本上下文设置](#script-context-settings)进行配置。将其设置为 `<count>/<time>` 形式的速率，例如 `150/5m`，以使用单个集群范围的限制和一个共享缓存，在这种情况下，每个上下文的设置将被拒绝。默认值为 `use-context`。

- `script.cache.max_size`（静态，整数）：设置每个节点上共享缓存中保存的已编译脚本数。当缓存已满时，最近最少使用的脚本将被逐出。显式配置此设置还会将 `script.context.<context>.cache_max_size` 的默认值更改为相同的值。默认值为 `100`。

- `script.cache.expire`（静态，时间单位）：设置已编译脚本从共享缓存中逐出并在下次使用时必须重新编译的时间。显式配置此设置还会将 `script.context.<context>.cache_expire` 的默认值更改为相同的值。默认值为 `0ms`，这意味着缓存的脚本不会在计时器上过期。

- `script.disable_max_compilations_rate`（静态，布尔值）：当设置为 `true` 时完全删除编译速率限制。此设置与显式 `script.max_compilations_rate` 和任何每个上下文的速率冲突，因此在设置它之前删除这些。默认值为 `false`。

`script.max_compilations_rate`、`script.cache.max_size` 和 `script.cache.expire` 已弃用，因为它们存在是为了支持单个共享缓存。将 `script.max_compilations_rate` 保留为 `use-context` 并配置每个上下文的设置，这些设置是动态的，无需重新启动即可生效。
{: .note}

没有编译限制的集群允许任何可以提交脚本的客户端消耗无限的编译 CPU。将触发限制的脚本参数化，而不是关闭限制。有关更多信息，请参阅[将值作为参数传递]({{site.url}}{{site.baseurl}}/scripting/using-scripts/#passing-values-as-parameters)。
{: .warning}

## 脚本上下文设置

脚本上下文设置控制单个脚本上下文的缓存和编译，以便一个上下文中的大量重新编译不会逐出另一个上下文的缓存脚本。它们仅在 `script.max_compilations_rate` 设置为 `use-context` 时适用。将 `<context>` 替换为 [Get Script Contexts API]({{site.url}}{{site.baseurl}}/api-reference/script-apis/get-script-contexts/) 返回的上下文名称。

OpenSearch 支持以下动态脚本上下文设置：

- `script.context.<context>.cache_max_size`（动态，整数）：设置为此上下文保存的已编译脚本数。较大的缓存减少了使用许多不同脚本的工作负载的编译开销，并消耗更多内存。默认值为大多数上下文的 `100`，或者当显式配置该设置时为 `script.cache.max_size` 的值。

- `script.context.<context>.cache_expire`（动态，时间单位）：设置此上下文的已编译脚本从缓存中逐出并在下次使用时必须重新编译的时间。默认值为 `0ms`，这意味着缓存的脚本不会在计时器上过期，或者当显式配置该设置时为 `script.cache.expire` 的值。

- `script.context.<context>.max_compilations_rate`（动态，字符串）：设置在时间窗口内允许此上下文的编译数，格式为 `<count>/<time>`，例如 `200/1m`。将其设置为 `unlimited` 以删除此上下文的限制。当超过速率时，OpenSearch 返回带有 "Too many dynamic script compilations" 消息的 `circuit_breaking_exception`。默认值为大多数上下文的 `75/5m`。

三个上下文具有不同的默认值。下表列出了它们。

上下文 | 目的 | `cache_max_size` | `max_compilations_rate`
:--- | :--- | :--- | :---
`search` | [`script` 搜索请求处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/script-processor/)。 | `200` | `unlimited`
`ingest` | [`script` 摄取处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/script/)。 | `200` | `unlimited`
`processor_conditional` | 摄取处理器上的 `if` 条件。 | `200` | `unlimited`

当 `script.max_compilations_rate` 设置为显式速率时，配置任何每个上下文的设置将失败，并显示 `Context cache settings [<settings>] requires [script.max_compilations_rate] to be [use-context]`。
{: .note}

有关限制集群接受哪些脚本以及 Painless 中的正则表达式如何受约束的设置，请参阅[脚本安全]({{site.url}}{{site.baseurl}}/scripting/script-security/)。
