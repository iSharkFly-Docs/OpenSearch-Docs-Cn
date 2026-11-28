---
layout: default
title: 段复制
nav_order: 70
has_children: true
parent: 可用性和恢复
datatable: true
redirect_from:
  - /opensearch/segment-replication/
  - /opensearch/segment-replication/index/
---

# 段复制

段复制涉及跨分片复制段文件，而不是在每个分片副本上索引文档。这种方法提高了索引吞吐量并减少了资源利用率，但增加了网络利用率。段复制是一系列旨在分离读写以降低计算成本的功能中的第一个功能。

当主分片在刷新时向副本分片发送检查点时，副本分片上会触发新的段复制事件。这发生在：

- 当新的副本分片添加到集群时。
- 当主分片刷新时段文件发生更改时。
- 在对等恢复期间，例如副本分片恢复和分片重新定位（使用 `move` 分配命令的显式分配或自动分片重新平衡）。

## 用例

段复制可应用于多种场景，包括：

- 高写入负载，没有高搜索需求，刷新时间较长。
- 当经历非常高的负载时，你想添加新节点但不想立即索引所有数据。
- 低副本数的 OpenSearch 集群部署，例如用于日志分析的集群。

## 远程支持存储

从 OpenSearch 2.10 开始，你可以使用两种方法进行段复制：

- **远程支持存储**，一种持久存储解决方案：主分片将段文件发送到远程支持存储，副本分片从同一存储获取副本。有关使用远程支持存储的更多信息，请参阅[远程支持存储]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/remote-store/index/)。
- 节点到节点通信：主分片使用节点到节点通信直接将段文件发送到副本分片。

## 段复制配置

为集群设置默认复制类型会影响所有新创建的索引。但是，你可以在创建索引时指定不同的复制类型。索引级别设置会覆盖集群级别设置。

### 创建使用段复制的索引

要将段复制用作索引的复制策略，请在创建索引时将 `replication.type` 参数设置为 `SEGMENT`，如下所示：

```json
PUT /my-index1
{
  "settings": {
    "index": {
      "replication.type": "SEGMENT" 
    }
  }
}
```
{% include copy-curl.html %}

如果你使用远程支持存储，请将 `remote_store` 属性添加到索引请求正文中。

使用节点到节点复制时，主分片消耗更多网络带宽，因为它将段文件推送到所有副本分片。因此，在节点之间均匀分布主分片是有益的。要确保均衡的主分片分布，请将动态 `cluster.routing.allocation.balance.prefer_primary` 设置设为 `true`。有关更多信息，请参阅[集群设置]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/)。

为了获得最佳性能，建议启用以下设置：

1. [段复制背压]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/segment-replication/backpressure/)
2. 均衡的主分片分配，使用以下命令：

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.balance.prefer_primary": true,
    "segrep.pressure.enabled": true
  }
}
```
{% include copy-curl.html %}

### 为集群设置复制类型

你可以在 `opensearch.yml` 文件中为新创建的集群索引设置默认复制类型，如下所示：

```yaml
cluster.indices.replication.strategy: 'SEGMENT'
```
{% include copy.html %}


### 强制集群级别复制类型

如果启用，`cluster.index.restrict.replication.type` 设置要求新创建的索引具有 `cluster.indices.replication.strategy` 集群设置中指定的复制类型。指定不同复制类型的请求将被拒绝。如果禁用 `cluster.index restrict.replication.type`，你可以通过在 `index.replication.type` 设置中指定复制类型来按索引选择复制类型。

你可以在 `opensearch.yml` 文件中定义 `cluster.index.restrict.replication.type` 设置，如下所示：

```yaml
cluster.index.restrict.replication.type: true
```
{% include copy.html %}

### 创建使用文档复制的索引

即使默认复制类型设置为段复制，你也可以通过将 `replication.type` 设置为 `DOCUMENT` 来创建使用文档复制的索引，如下所示：

```json
PUT /my-index1
{
  "settings": {
    "index": {
      "replication.type": "DOCUMENT" 
    }
  }
}
```
{% include copy-curl.html %}

## 注意事项

使用段复制时，请考虑以下几点：

1. 为现有索引启用段复制需要[重新索引](https://github.com/opensearch-project/OpenSearch/issues/3685)。
1. [跨集群复制](https://github.com/opensearch-project/OpenSearch/issues/4090)目前不使用段复制在集群之间复制。
1. 使用节点到节点复制时，段复制会导致主分片上的网络拥塞增加，因为副本分片从主分片获取更新。使用远程支持存储时，主分片可以上传段到远程支持存储，副本可以从远程支持存储获取更新。这有助于将职责从主分片转移到远程支持存储。
1. 写后读保证：段复制目前不支持将刷新策略设置为 `wait_for` 或 `true`。如果你将 `refresh` 查询参数设置为 `wait_for` 或 `true` 然后摄取文档，你只会在主节点刷新并使这些文档可搜索后才会收到响应。副本分片只会在写入其本地 translog 后响应。如果需要实时读取，请考虑使用 [`get`]({{site.url}}{{site.baseurl}}/api-reference/document-apis/get-documents/) 或 [`mget`]({{site.url}}{{site.baseurl}}/api-reference/document-apis/multi-get/) API 操作。
1. 从 OpenSearch 2.10 开始，系统索引支持段复制。
1. Get、MultiGet、TermVector 和 MultiTermVector 请求通过将请求路由到主分片来提供强读取。将更多请求路由到主分片可能会降低性能，与在主分片和副本分片之间分配请求相比。要提高读取密集型集群的性能，我们建议在这些请求中将 `realtime` 参数设置为 `false`。有关更多信息，请参阅 [Issue #8700](https://github.com/opensearch-project/OpenSearch/issues/8700)。

## 基准测试

在初始基准测试期间，段复制用户报告的吞吐量比使用相同集群设置的文档复制高 40%。

以下基准测试是使用 [OpenSearch-benchmark]({{site.url}}{{site.baseurl}}/benchmark/index/) 和 [`stackoverflow`](https://www.kaggle.com/datasets/stackoverflow/stackoverflow) 和 [`nyc_taxi`](https://github.com/topics/nyc-taxi-dataset) 数据集收集的。

这些基准测试展示了以下配置对段复制的影响：

- [工作负载大小](#增加工作负载大小)
- [主分片数量](#增加主分片数量)
- [副本数量](#增加副本数量)

你的结果可能因集群拓扑、使用的硬件、分片数量和合并设置而异。
{: .note }

### 增加工作负载大小

下表列出了 `nyc_taxi` 数据集的基准测试结果，配置如下：

- 10 个 m5.xlarge 数据节点
- 40 个主分片，每个 1 个副本（共 80 个分片）
- 每个节点 4 个主分片和 4 个副本分片

<table>
    <th colspan="2" ></th>
    <th colspan="3" >40 GB 主分片，共 80 GB</th>
    <th colspan="3">240 GB 主分片，共 480 GB</th>
    <tr>
        <td></td>
        <td></td>
        <td>文档复制</td>
        <td>段复制</td>
        <td>百分比差异</td>
        <td>文档复制</td>
        <td>段复制</td>
        <td>百分比差异</td>
    </tr>
    <tr>
        <td>存储大小</td>
        <td ></td>
        <td>85.2781</td>
        <td>91.2268</td>
        <td>N/A</td>
        <td>515.726</td>
        <td>558.039</td>
        <td>N/A</td>
    </tr>
    <tr>
        <td rowspan="3">索引吞吐量（每秒请求数）</td>
        <td>最小值</td>
        <td>148,134</td>
        <td>185,092</td>
        <td>24.95%</td>
        <td>100,140</td>
        <td>168,335</td>
        <td>68.10%</td>
    </tr>
    <tr>
        <td class="td-custom">中位数</td>
        <td>160,110</td>
        <td>189,799</td>
        <td>18.54%</td>
        <td>106,642</td>
        <td>170,573</td>
        <td>59.95%</td>
    </tr>
    <tr>
        <td class="td-custom">最大值</td>
        <td>175,196</td>
        <td>190,757</td>
        <td>8.88%</td>
        <td>108,583</td>
        <td>172,507</td>
        <td>58.87%</td>
    </tr>
    <tr>
        <td>错误率</td>
        <td ></td>
        <td>0.00%</td>
        <td>0.00%</td>
        <td >0.00%</td>
        <td>0.00%</td>
        <td>0.00%</td>
        <td>0.00%</td>
    </tr>
</table>

随着工作负载大小的增加，段复制的优势会被放大，因为副本不需要索引更大的数据集。一般来说，在所有集群配置中，段复制以比文档复制更低的资源成本带来更高的吞吐量，不考虑复制延迟。

### 增加主分片数量

下表列出了 `nyc_taxi` 数据集在 40 和 100 个主分片下的基准测试结果。

{::nomarkdown}
<table>
    <th colspan="2"></th>
    <th colspan="3">40 个主分片，1 个副本</th>
    <th colspan="3">100 个主分片，1 个副本</th>
    <tr>
        <td></td>
        <td></td>
        <td>文档复制</td>
        <td>段复制</td>
        <td>百分比差异</td>
        <td>文档复制</td>
        <td>段复制</td>
        <td>百分比差异</td>
    </tr>
    <tr>
        <td rowspan="3">索引吞吐量（每秒请求数）</td>
        <td>最小值</td>
        <td>148,134</td>
        <td>185,092</td>
        <td>24.95%</td>
        <td>151,404</td>
        <td>167,391</td>
        <td>9.55%</td>
    </tr>
    <tr>
        <td class="td-custom">中位数</td>
        <td>160,110</td>
        <td>189,799</td>
        <td>18.54%</td>
        <td>154,796</td>
        <td>172,995</td>
        <td>10.52%</td>
    </tr>
    <tr>
        <td class="td-custom">最大值</td>
        <td>175,196</td>
        <td>190,757</td>
        <td>8.88%</td>
        <td>166,173</td>
        <td>174,655</td>
        <td>4.86%</td>
    </tr>
    <tr>
        <td>错误率</td>
        <td ></td>
        <td>0.00%</td>
        <td>0.00%</td>
        <td >0.00%</td>
        <td>0.00%</td>
        <td>0.00%</td>
        <td>0.00%</td>
    </tr>
</table>
{:/}

随着主分片数量的增加，段复制相对于文档复制的优势减少。虽然段复制在更多主分片数量下仍然有益，但性能差异变得不那么明显，因为每个节点有更多的主分片必须跨集群复制段文件。

### 增加副本数量

下表列出了 `stackoverflow` 数据集在 1 和 9 个副本下的基准测试结果。

{::nomarkdown}
<table>
    <th colspan="2"  ></th>
    <th colspan="3"  >10 个主分片，1 个副本</th>
    <th colspan="3">10 个主分片，9 个副本</th>
    <tr>
        <td></td>
        <td></td>
        <td>文档复制</td>
        <td>段复制</td>
        <td>百分比差异</td>
        <td>文档复制</td>
        <td>段复制</td>
        <td>百分比差异</td>
    </tr>
    <tr>
        <td rowspan="2">索引吞吐量（每秒请求数）</td>
        <td >中位数</td>
        <td>72,598.10</td>
        <td>90,776.10</td>
        <td>25.04%</td>
        <td>16,537.00</td> 
        <td>14,429.80</td> 
        <td>&minus;12.74%</td>
    </tr>
    <tr>
        <td class="td-custom">最大值</td>
        <td>86,130.80</td>
        <td>96,471.00</td>
        <td>12.01%</td>
        <td>21,472.40</td>
        <td>38,235.00</td>
        <td>78.07%</td>
    </tr>
    <tr>
        <td rowspan="4">CPU 使用率 (%)</td>
        <td >p50</td>
        <td>17</td>
        <td>18.857</td>
        <td>10.92%</td>
        <td>69.857</td>
        <td>8.833</td>
        <td>&minus;87.36%</td>
    </tr>
    <tr>
        <td class="td-custom">p90</td>
        <td>76</td>
        <td>82.133</td>
        <td>8.07%</td>
        <td>99</td>
        <td>86.4</td>
        <td>&minus;12.73%</td>
    </tr>
    <tr>
        <td class="td-custom">p99</td>
        <td>100</td>
        <td>100</td>
        <td >0%</td>
        <td>100</td>
        <td>100</td>
        <td>0%</td>
    </tr>
    <tr>
        <td class="td-custom">p100</td>
        <td>100</td>
        <td>100</td>
        <td >0%</td>
        <td>100</td>
        <td>100</td>
        <td>0%</td>
    </tr>
    <tr>
        <td rowspan="4">内存使用率 (%)</td>
        <td >p50</td>
        <td>35</td>
        <td>23</td>
        <td>&minus;34.29%</td>
        <td>42</td>
        <td>40</td>
        <td>&minus;4.76%</td>
    </tr>
    <tr>
        <td class="td-custom">p90</td>
        <td>59</td>
        <td>57</td>
        <td>&minus;3.39%</td>
        <td>59</td>
        <td>63</td>
        <td>6.78%</td>
    </tr>
    <tr>
        <td class="td-custom">p99</td>
        <td>69</td>
        <td>61</td>
        <td>&minus;11.59%</td>
        <td>66</td>
        <td>70</td>
        <td>6.06%</td>
    </tr>
    <tr>
        <td class="td-custom">p100</td>
        <td>72</td>
        <td>62</td>
        <td>&minus;13.89%</td>
        <td>69</td>
        <td>72</td>
        <td>4.35%</td>
    </tr>
    <tr>
        <td>错误率</td>
        <td ></td>
        <td>0.00%</td>
        <td>0.00%</td>
        <td >0.00%</td>
        <td>0.00%</td>
        <td>2.30%</td>
        <td>2.30%</td>
    </tr>
</table>
{:/}

随着副本数量的增加，主分片保持副本最新所需的时间量（称为_复制延迟_）也会增加。这是因为段复制直接将段文件从主分片复制到副本。

基准测试结果显示，随着副本数量的增加，错误率非零。错误率表明当副本无法跟上主分片时，会启动[段复制背压]({{site.urs}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/segment-replication/backpressure/)机制。但是，错误率被段复制提供的显著 CPU 和内存增益所抵消。

## 后续步骤

1. 跟踪[段复制的未来增强功能](https://github.com/orgs/opensearch-project/projects/99)。
1. 阅读[这篇关于段复制的博客文章](https://opensearch.org/blog/segment-replication/)。
