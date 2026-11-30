---
layout: default
title: 刷新索引
parent: 索引操作
grand_parent: 索引 API
nav_order: 60
---

# 刷新索引 API
**引入版本 1.0**
{: .label .label-purple }

刷新索引 API 刷新一个或多个索引，使自上次刷新以来对这些索引执行的所有操作可用于搜索。当您索引文档时，它首先写入事务日志并添加到内存缓冲区。文档在刷新操作将这些内存结构转换为磁盘上的可搜索段之前是不可搜索的。对于数据流，刷新索引 API 刷新流的后备索引。

有关刷新操作在 OpenSearch 中如何工作的概念性概述，请参阅[刷新]({{site.url}}{{site.baseurl}}/getting-started/concepts/#refresh)。

## 刷新间隔

`index.refresh_interval` 设置控制索引自动刷新的频率。OpenSearch 的刷新行为取决于是否设置了 `index.refresh_interval`：

- 设置时，索引根据 `index.refresh_interval` 设置（以秒为单位）刷新。有关 `index.refresh_interval` 设置的更多信息，请参阅[动态索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#dynamic-index-settings)。
- 未设置时，每秒刷新一次，直到分片至少在 `index.search.idle.after` 设置（以秒为单位）指定的时间内没有收到搜索请求。默认为 `30s`。

分片空闲后，索引在下一个搜索请求或刷新索引 API 请求发送之前不会刷新。空闲分片上的第一个搜索请求将等待刷新操作完成。

要使用刷新索引 API，您必须对要刷新的索引具有写访问权限。

## 刷新请求行为

刷新索引 API 调用是同步的。仅在所有目标分片都已刷新后才返回响应。

## 最佳实践

刷新操作是资源密集型的，可能会影响集群性能。为确保最佳集群性能，我们建议以下最佳实践：

- **依赖自动刷新**：尽可能等待 OpenSearch 的定期刷新（由 `index.refresh_interval` 控制），而不是执行显式刷新。
- **对索引工作流使用 `refresh=wait_for`**：如果您的应用程序索引文档然后立即搜索它们，请在索引操作上使用 `refresh=wait_for` 查询参数，而不是调用刷新 API。此选项确保索引操作在返回之前等待定期刷新，而不会强制立即刷新。有关更多信息，请参阅[`refresh` 查询参数](#the-refresh-query-parameter)。
- **在生产中避免 `refresh=true`**：在索引、更新或删除操作上使用 `refresh=true` 会强制立即刷新并创建低效的索引结构（小段），这些结构稍后必须合并，从而影响索引和搜索性能。

## 端点

```json
POST /_refresh
GET /_refresh
POST /{index}/_refresh
GET /{index}/_refresh
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index` | String | 要刷新的索引名称的逗号分隔列表。接受通配符。|

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `ignore_unavailable` | Boolean | 当为 `false` 时，如果请求针对缺失或关闭的索引，则返回错误。默认为 `false`。
| `allow_no_indices` | Boolean | 当为 `false` 时，如果通配符表达式、索引别名或 `_all` 仅针对关闭或缺失的索引，即使请求针对打开的索引，刷新索引 API 也会返回错误。默认为 `true`。 |
| `expand_wildcards` | String | 通配符模式可以匹配的索引类型。如果请求针对数据流，此参数确定通配符表达式是否匹配任何隐藏的数据流。支持逗号分隔的值，例如 `open,hidden`。有效值为 `all`、`open`、`closed`、`hidden` 和 `none`。

## 示例请求：刷新多个数据流或索引

以下示例请求刷新名为 `my-index-A` 和 `my-index-B` 的两个索引：


<!-- spec_insert_start
component: example_code
rest: POST /my-index-A,my-index-B/_refresh
-->
{% capture step1_rest %}
POST /my-index-A,my-index-B/_refresh
{% endcapture %}

{% capture step1_python %}


response = client.indices.refresh(
  index = "my-index-A,my-index-B"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例请求：刷新所有数据流和索引

以下请求刷新集群中的所有数据流和索引：

```json
POST /_refresh
```
{% include copy-curl.html %}

## 示例请求：使用 GET 方法刷新

您也可以使用 `GET` 方法刷新索引。以下示例使用 `GET` 刷新特定索引：

```json
GET /my-index/_refresh
```
{% include copy-curl.html %}

`GET` 方法与 `POST` 方法工作方式相同，在限制 `POST` 请求的环境中很有用，或者当您更喜欢对类似读取的操作使用 `GET` 时。

## refresh 查询参数

文档 API（如索引、更新、删除和批量 API）支持 `refresh` 查询参数，该参数控制请求所做的更改何时对搜索可见。此参数提供了显式调用刷新索引 API 的替代方法。

有关 `refresh` 参数的更多信息，请参阅[索引文档 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/index-document/)、[更新文档 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/update-document/)、[删除文档 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/delete-document/) 和[批量 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/) 文档。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/refresh` 和 `indices:admin/refresh*`。
