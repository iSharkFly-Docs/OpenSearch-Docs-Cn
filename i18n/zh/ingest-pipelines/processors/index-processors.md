---
layout: default
title: 摄取处理器
nav_order: 30
has_children: true
has_toc: false
redirect_from:
   - /api-reference/ingest-apis/ingest-processors/
---

# 摄取处理器

摄取处理器是[摄取管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/index/)的核心组件。它们在索引之前对文档进行预处理。例如，你可以移除字段、从文本中提取值、转换数据格式或附加额外信息。

OpenSearch 在安装中提供了一套标准的[摄取处理器](#支持的处理器)。要获取 OpenSearch 中可用处理器的列表，请使用[节点信息]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-info/) API 操作：

```json
GET /_nodes/ingest?filter_path=nodes.*.ingest.processors
```
{% include copy-curl.html %}

要设置和部署摄取处理器，请确保你拥有必要的权限和访问权限。请参阅[安全插件 REST API]({{site.url}}{{site.baseurl}}/security/access-control/api/) 了解更多信息。
{:.note}

## 支持的处理器

处理器类型及其必需或可选参数因具体用例而异。OpenSearch 支持以下摄取处理器。有关在 OpenSearch 管道中使用这些处理器的教程，请参阅各处理器的相应文档。

处理器类型 | 描述
:--- | :--- 
`append` | 向文档中的字段添加一个或多个值。
`bytes` | 将人类可读的字节值转换为其字节数值。
`convert` | 更改文档中字段的数据类型。
`copy` | 将现有字段中的整个对象复制到另一个字段。
`csv` | 提取 CSV 并将其存储为文档中的单独字段。
`date` | 从字段中解析日期，然后使用该日期或时间戳作为文档的时间戳。
`date_index_name` | 根据文档中的日期或时间戳字段将文档索引到基于时间的索引中。
`dissect` | 使用定义的模式从文本字段中提取结构化字段。
`dot_expander` | 将带点的字段扩展为对象字段。
`drop` | 丢弃文档而不索引它或引发任何错误。
`fail` | 引发异常并停止管道的执行。
`foreach` | 允许将另一个处理器应用于文档中数组或对象字段的每个元素。
`geoip` | 添加有关 IP 地址地理位置的信息。
`geojson-feature` | 将 GeoJSON 数据索引到地理空间字段中。
`grok` | 使用模式匹配解析和结构化非结构化数据。
`gsub` | 替换或删除文档字符串字段中的子字符串。
`html_strip` | 从文本字段中移除 HTML 标签并返回纯文本内容。
`ip2geo` | 添加有关 IPv4 或 IPv6 地址地理位置的信息。
`join` | 使用分隔符将数组的每个元素连接成单个字符串。
`json` | 将 JSON 字符串转换为结构化的 JSON 对象。
`kv` | 自动解析字段中的键值对。
`lowercase` | 将特定字段中的文本转换为小写字母。
`pipeline` | 运行内部管道。
`remove` | 从文档中移除字段。
`script` | 在传入文档上运行内联或存储的脚本。
`set` | 将字段的值设置为指定值。
`sort` | 按升序或降序对数组元素进行排序。
`sparse_encoding` | 从文本字段生成稀疏向量/词元和权重，用于使用稀疏检索的神经稀疏搜索。
`split` | 使用分隔符将字段拆分为数组。
`text_embedding` | 从文本字段生成向量嵌入，用于语义搜索。
`text_image_embedding` | 从文本和图像字段生成组合向量嵌入，用于多模态神经搜索。
`trim` | 从字符串字段中移除前导和尾随空白。
`uppercase` | 将特定字段中的文本转换为大写字母。
`urldecode` | 从 URL 编码格式解码字符串。
`user_agent` | 从浏览器发送到其 Web 请求的用户代理中提取详细信息。
