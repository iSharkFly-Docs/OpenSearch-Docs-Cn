---
layout: default
title: Opensearch-py-ml
nav_order: 11
---

# opensearch-py-ml

`opensearch-py-ml` 是一个 Python 客户端，为 OpenSearch 提供一套数据分析和自然语言处理（NLP）支持工具。它使数据分析师能够：

- 调用 OpenSearch 索引并使用 opensearch-py-ml [DataFrame](https://opensearch-project.github.io/opensearch-py-ml/reference/dataframe.html) API 对其进行操作。opensearch-py-ml DataFrame 将 OpenSearch 索引包装成类似于 [pandas](https://pandas.pydata.org/) 的 API，使你能够在 Jupyter Notebook 中处理来自 OpenSearch 的大量数据。
- 使用 [ML Commons 插件]({{site.url}}{{site.baseurl}}/ml-commons-plugin/index/)将 NLP [SentenceTransformer](https://www.sbert.net/) 模型上传到 OpenSearch。
- 使用合成查询训练和调优 SentenceTransformer 模型。

## 先决条件

要使用 `opensearch-py-ml`，请安装 [OpenSearch Python 客户端]({{site.url}}{{site.baseurl}}/clients/python-low-level#setup)。Python 客户端允许 OpenSearch 使用在 `opensearch-py-ml` 中运行 DataFrames 所需的 Python 语法。

## 安装 `opensearch-py-ml`

要将客户端添加到你的项目中，请使用 [pip](https://pip.pypa.io/) 安装它：

```bash
pip install opensearch-py-ml
```
{% include copy.html %}

然后像导入任何其他模块一样将客户端导入到 OpenSearch：

```python
from opensearchpy import OpenSearch
import opensearch_py_ml as oml
```
{% include copy.html %}

## API 参考

有关所有 opensearch-py-ml 对象、函数和方法的信息，请参阅 [opensearch-py-ml API 参考](https://opensearch-project.github.io/opensearch-py-ml/reference/index.html)。

## 后续步骤

如果你想跟踪或参与 `opensearch-py-ml` 客户端的开发，请参阅 [opensearch-py-ml GitHub 仓库](https://github.com/opensearch-project/opensearch-py-ml)。

有关与客户端一起使用的示例 Python 笔记本，请参阅[示例](https://opensearch-project.github.io/opensearch-py-ml/examples/index.html)。
