---
layout: default
title: 索引编解码器
nav_order: 5
redirect_from:
  - /opensearch/index-codecs/
  - /im-plugin/index-codecs/
---

# 索引编解码器

在 OpenSearch 中，*编解码器*决定了存储的字段如何被压缩和存储在磁盘上。对于大多数使用情况，默认的编解码器 `default` 已经足够，但如果你想针对存储效率或搜索速度进行优化，可以考虑其他编解码器。

编解码器设置影响分片级别的压缩。与段合并一样，这种压缩会改变分片的物理结构但不会改变其逻辑组织。
{: .note }

---

#### 目录
1. TOC
{:toc}


---

## 选择编解码器

下表总结了可用的编解码器及其特性。

编解码器 | 描述
:--- | :---
`default` | 使用 LZ4 算法进行快速压缩/解压缩并具有良好的压缩率。这是推荐用于大多数使用情况的编解码器。
`best_compression` | 使用 DEFLATE 压缩算法实现比 `default` 更高的压缩率，代价是存储的字段访问时间较慢。
`zstd`（OpenSearch 2.9 及更高版本）| 提供与 `best_compression` 相当或更好的压缩率，同时比 `default` 更快。
`zstd_no_dict`（OpenSearch 2.9 及更高版本）| 类似于 `zstd` 但不使用字典。适用于字典创建开销超过字典效率收益的情况。
`lucene_default` | 此编解码器直接公开 Lucene 的默认编解码器设置。对于大多数使用情况不推荐使用。

## 创建具有自定义编解码器的索引

你可以在创建索引时使用 `index.codec` 设置指定编解码器：

```json
PUT my-index
{
  "settings": {
    "index": {
      "codec": "zstd"
    }
  }
}
```
{% include copy-curl.html %}

### 使用 zstd 编解码器

如果你使用 `zstd` 或 `zstd_no_dict` 编解码器，你可以选择在映射请求中指定压缩级别。压缩级别对压缩率和索引速度有直接影响。

以下示例创建一个使用 `zstd` 编解码器并将压缩级别设置为 `4` 的索引：

```json
PUT my-index
{
  "settings": {
    "index": {
      "codec": "zstd",
      "codec.compression_level": 4
    }
  }
}
```
{% include copy-curl.html %}

以下示例创建一个使用 `zstd_no_dict` 编解码器并将压缩级别设置为 `4` 的索引：

```json
PUT my-index
{
  "settings": {
    "index": {
      "codec": "zstd_no_dict",
      "codec.compression_level": 4
    }
  }
}
```
{% include copy-curl.html %}

### 压缩级别

`zstd` 和 `zstd_no_dict` 编解码器支持 1 到 6 范围内的压缩级别。默认值为 `3`。

更高的压缩级别可以获得更好的压缩率但索引速度更慢，而更低的压缩级别会导致更快的索引速度但压缩率降低。

### 对于 zstd 编解码器哪个级别最好？

简而言之，对于大多数使用情况来说 `zstd` 编解码器是推荐的。在存储效率和索引速度之间提供了良好的平衡。

然而，如果你主要关注存储效率而不是索引速度，请考虑使用较高的压缩级别。如果索引速度比存储效率更重要，请考虑使用 `default`（LZ4）编解码器，它比 `zstd` 更快。

## 更改现有索引的编解码器

你不能在现有索引上更改编解码器设置。相反，你需要重新索引数据。

以下步骤描述了如何更改现有索引的编解码器：

1. 使用所需的编解码器创建一个新索引。
2. 将数据从旧索引重新索引到新索引。
3. 删除旧索引。
4. 如果需要，为新索引创建别名以保持与旧索引相同的名称。

## 索引滚动和转换

在使用索引模板时，你可以为所有匹配的新索引设置编解码器。这对于使用索引滚动或转换操作创建的索引很有用。

```json
PUT _index_template/my-template
{
  "index_patterns": ["logs-*"],
  "template": {
    "settings": {
      "index.codec": "zstd"
    }
  }
}
```
{% include copy-curl.html %}

## 编解码器性能考虑

选择编解码器时，请考虑以下几点：

- **索引吞吐量**：`default`（LZ4）通常提供最快的索引速度。`zstd` 比 `best_compression` 更快，但比 `default` 慢。
- **搜索速度**：编解码器主要影响存储的字段检索。如果搜索经常访问存储的字段，`default` 可能提供更好的搜索性能。
- **存储大小**：`best_compression` 和 `zstd` 通常产生更小的索引大小。
- **CPU 使用率**：更高级别的压缩需要更多的 CPU 资源进行压缩和解压缩。

## 编解码器和段合并

编解码器设置会影响段如何被合并。当 OpenSearch 合并段时，它使用索引的编解码器设置来压缩合并后的段。这意味着编解码器设置的更改不会影响现有段，只有新段和合并后的段会使用新的编解码器。

如果你需要将编解码器更改应用于所有数据，你需要执行强制合并操作。这会强制合并所有段，使用新的编解码器设置重写它们。

```json
POST my-index/_forcemerge
```
{% include copy-curl.html %}

有关强制合并操作的更多信息，请参阅[强制合并 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/force-merge/)。
