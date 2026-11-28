---
layout: default
title: 摄取管道
nav_order: 5
nav_exclude: true
has_toc: true
permalink: /ingest-pipelines/
redirect_from:
   - /api-reference/ingest-apis/ingest-pipelines/
   - /ingest-pipelines/index/
---

# 摄取管道

_摄取管道_是在文档被摄取到索引时应用于文档的一系列_处理器_。管道中的每个[处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/index-processors/)都执行特定任务，例如过滤、转换或丰富数据。

处理器是按照在请求正文中出现的顺序依次运行的可自定义任务。这个顺序很重要，因为每个处理器都依赖于前一个处理器的输出。在应用处理器后，修改后的文档会出现在你的索引中。

摄取管道只能使用[摄取 API 操作]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/index/)进行管理。
{: .note}

## 前提条件

以下是使用 OpenSearch 摄取管道的前提条件：

- 在生产环境中使用摄取功能时，你的集群应至少包含一个节点角色权限设置为 `ingest` 的节点。有关在集群中设置节点角色的信息，请参阅[集群形成]({{site.url}}{{site.baseurl}}/opensearch/cluster/)。
- 如果启用了 OpenSearch 安全插件，你必须具有 `cluster_manage_pipelines` 权限才能管理摄取管道。

## 定义管道

_管道定义_描述了摄取管道的序列，可以用 JSON 格式编写。摄取管道由以下部分组成：

```json
{
    "description" : "..."
    "processors" : [...]
}
```

#### 请求正文字段

字段 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`processors` | 必需 | 处理器对象数组 | 在数据被摄取到 OpenSearch 时执行特定数据处理任务的组件。
`description` | 可选 | 字符串 | 摄取管道的描述。

## 后续步骤

了解如何：

- [创建管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/)。
- [测试管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/simulate-ingest/)。
- [获取管道信息]({{site.url}}{{site.baseurl}}/ingest-pipelines/get-ingest/)。
- [删除管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/delete-ingest/)。
- [在 OpenSearch 中使用摄取处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/index-processors/)
