---
layout: default
title: 作业调度器
nav_order: 1
has_children: false
has_toc: false
redirect_from:
  - /job-scheduler-plugin/index/
---

# 作业调度器

OpenSearch 作业调度器插件提供了一个框架，可用于构建在集群上执行的常见任务的调度。你可以使用作业调度器的服务提供者接口（SPI）为集群管理任务定义调度，例如创建快照、管理数据的生命周期和运行定期作业。作业调度器有一个扫描器来监听 OpenSearch 集群上的更新事件，还有一个调度器来管理作业何时运行。

你可以按照标准的 [OpenSearch 插件安装]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/plugins/)流程来安装作业调度器插件。[作业调度器 GitHub 仓库](https://github.com/opensearch-project/job-scheduler)中提供的 sample-extension-plugin 示例提供了在构建插件时使用作业调度器的完整示例。要定义调度，你需要构建一个实现作业调度器库中提供的接口的插件。你可以通过指定间隔来调度作业，也可以使用 Unix cron 表达式（如 `0 12 * * ?`，表示每天中午运行）来定义更灵活的调度。

## 为作业调度器构建插件

OpenSearch 插件开发人员可以扩展作业调度器插件来调度要在集群上执行的作业。你可以调度的作业包括对原始数据运行聚合查询、每小时将聚合数据保存到新索引，或者通过调用 OpenSearch API 继续监控分片分配，然后将输出发布到 webhook。

有关构建使用作业调度器插件的插件的示例，请参阅作业调度器 [README](https://github.com/opensearch-project/job-scheduler/blob/main/README.md)。

## 定义端点

你可以通过参考[示例](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleExtensionRestHandler.java) `SampleExtensionRestHandler.java` 文件来配置插件的 API 端点。使用 `WATCH_INDEX_URI` 设置插件将公开的端点 URL：

```java
public class SampleExtensionRestHandler extends BaseRestHandler {
    public static final String WATCH_INDEX_URI = "/_plugins/scheduler_sample/watch";
```

你可以通过[扩展](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleJobParameter.java) `ScheduledJobParameter` 来定义作业配置。你还可以定义插件使用的字段，如 `indexToWatch`，如[示例](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleJobParameter.java) `SampleJobParameter` 文件所示。此作业配置将作为文档保存在你定义的索引中，如[此示例](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleExtensionPlugin.java#L54)所示。

## 配置参数

你可以通过参考[示例](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleJobParameter.java) `SampleJobParameter.java` 文件并根据你的需求进行修改来配置插件的参数：

```java
/**
 * 一个示例作业参数。
 * <p>
 * 它向 {@link ScheduledJobParameter} 添加了一个额外的 "indexToWatch" 字段，
 * 用于存储作业运行器将监视的索引。
 */
public class SampleJobParameter implements ScheduledJobParameter {
    public static final String NAME_FIELD = "name";
    public static final String ENABLED_FILED = "enabled";
    public static final String LAST_UPDATE_TIME_FIELD = "last_update_time";
    public static final String LAST_UPDATE_TIME_FIELD_READABLE = "last_update_time_field";
    public static final String SCHEDULE_FIELD = "schedule";
    public static final String ENABLED_TIME_FILED = "enabled_time";
    public static final String ENABLED_TIME_FILED_READABLE = "enabled_time_field";
    public static final String INDEX_NAME_FIELD = "index_name_to_watch";
    public static final String LOCK_DURATION_SECONDS = "lock_duration_seconds";
    public static final String JITTER = "jitter";

    private String jobName;
    private Instant lastUpdateTime;
    private Instant enabledTime;
    private boolean isEnabled;
    private Schedule schedule;
    private String indexToWatch;
    private Long lockDurationSeconds;
    private Double jitter;
```

接下来，配置你希望插件与作业调度器一起使用的请求参数。这些将基于你在配置插件时声明的变量。以下示例显示了构建插件时设置的请求参数：

```java
public SampleJobParameter(String id, String name, String indexToWatch, Schedule schedule, Long lockDurationSeconds, Double jitter) {
        this.jobName = name;
        this.indexToWatch = indexToWatch;
        this.schedule = schedule;

        Instant now = Instant.now();
        this.isEnabled = true;
        this.enabledTime = now;
        this.lastUpdateTime = now;
        this.lockDurationSeconds = lockDurationSeconds;
        this.jitter = jitter;
    }

    @Override
    public String getName() {
        return this.jobName;
    }

    @Override
    public Instant getLastUpdateTime() {
        return this.lastUpdateTime;
    }

    @Override
    public Instant getEnabledTime() {
        return this.enabledTime;
    }

    @Override
    public Schedule getSchedule() {
        return this.schedule;
    }

    @Override
    public boolean isEnabled() {
        return this.isEnabled;
    }

    @Override
    public Long getLockDurationSeconds() {
        return this.lockDurationSeconds;
    }

    @Override public Double getJitter() {
        return jitter;
    }
```

下表描述了前面示例中配置的请求参数。所有显示的请求参数都是必需的。

| 字段 | 数据类型 | 描述 |
:--- | :--- | :---
| getName | String | 返回作业的名称。 |
| getLastUpdateTime | Time unit | 返回作业上次运行的时间。 |
| getEnabledTime | Time unit | 返回作业启用的时间。 |
| getSchedule | Unix cron | 返回以 Unix cron 语法格式化的作业调度。 |
| isEnabled | Boolean | 指示作业是否已启用。 |
| getLockDurationSeconds | Integer | 返回作业被锁定的持续时间。 |
| getJitter | Integer | 返回定义的 jitter 值。 |

你的作业使用的逻辑应由 `SampleJobParameter.java` 示例文件中从 `ScheduledJobRunner` 扩展的类定义，如 `SampleJobRunner`。在作业运行时，有一个锁定机制可用于防止其他节点运行同一作业。首先，[获取](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleJobRunner.java#L96)锁。然后确保在[作业完成](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleJobRunner.java#L116)之前释放锁。

有关更多信息，请参阅[作业调度器 GitHub 仓库](https://github.com/opensearch-project/job-scheduler)中的作业调度器[示例扩展](https://github.com/opensearch-project/job-scheduler/blob/main/sample-extension-plugin/src/main/java/org/opensearch/jobscheduler/sampleextension/SampleJobParameter.java)目录。

## 作业调度器集群设置

作业调度器插件支持以下集群设置。所有设置都是动态的。要了解更多关于静态和动态设置的信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

| 设置 | 数据类型 | 描述 |
:--- | :--- | :---
| `plugins.jobscheduler.jitter_limit` | Double | 定义作业执行时间的最大延迟乘数。太多作业同时开始可能会导致高资源消耗。为了平衡负载，你可以在开始时间添加随机 jitter 延迟。例如，如果时间间隔为 10 分钟，jitter 为 0.6，则下一次作业运行将随机延迟 0 到 6 分钟之间的时间段。 |
| `plugins.jobscheduler.request_timeout` | Time unit | 后台扫描搜索超时。后台扫描是指注册作业的自动调度和执行。它按间隔发生，并遍历每个扩展插件的注册作业索引，搜索要执行的作业。 |
| `plugins.jobscheduler.retry_count` | Integer | 用于定义指数退避策略的重试次数。退避策略确定批量处理器在重试批量操作之前等待多长时间。当批量索引请求由于请求时的资源限制而受到影响或被拒绝时，会使用它。对于作业调度器插件，这会影响搜索注册的作业索引。 |
| `plugins.jobscheduler.sweeper.backoff_millis` | Time unit | 用于定义指数退避策略的初始等待时间（以毫秒为单位）。退避策略确定批量处理器在重试批量操作之前等待多长时间。当批量索引请求由于请求时的资源限制而受到影响或被拒绝时，会使用它。对于作业调度器插件，这会影响搜索注册的作业索引。 |
| `plugins.jobscheduler.sweeper.page_size` | Integer | 配置用于在注册作业索引中查找作业文档的搜索请求。定义要返回的搜索命中数。 |
| `plugins.jobscheduler.sweeper.period` | Time unit | 定义执行后台扫描之前的初始延迟期。 |
