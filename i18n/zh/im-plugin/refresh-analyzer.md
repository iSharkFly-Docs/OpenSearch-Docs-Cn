---
layout: default
title: 刷新搜索分析器
nav_order: 60
redirect_from:
  - /im-plugin/refresh-analyzer/
---

# 刷新搜索分析器

当你更改索引的搜索分析器设置时，更改不会自动传播到处理搜索查询的 Lucene 读取器。这意味着在你显式刷新分析器之前，搜索将继续使用旧的分析器设置。

刷新搜索分析器 API 重新加载用于搜索操作的分析器，使任何自定义分析器设置的更改立即生效。

---

#### 目录
1. TOC
{:toc}


---

## 用例

此功能在以下场景中很有用：

- 更新自定义同义词过滤器
- 添加或移除停用词
- 修改任何分析器组件（如分词器或过滤器）

## 刷新分析器 API

要为特定索引刷新搜索分析器，请使用以下请求：

```json
POST my-index/_reload_search_analyzers
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_shards": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "reload_details": [
    {
      "index": "my-index",
      "reloaded_analyzers": [
        "my_custom_analyzer"
      ],
      "reloaded_node_ids": [
        "nodeId1",
        "nodeId2"
      ]
    }
  ]
}
```

## 分析器类型

以下分析器类型可以刷新：

- 使用 `synonym` 或 `synonym_graph` 过滤器的自定义分析器，如果同义词从文件加载
- 使用 `keep_words` 过滤器的自定义分析器，如果词从文件加载
- 使用 `stop` 过滤器的自定义分析器，如果停用词从文件加载

注意：只有从文件加载资源的分析器才能刷新。如果你直接在索引设置中定义同义词或停用词，更改它们需要重新索引。
{: .note }

## 示例工作流

以下示例演示了如何更新自定义同义词分析器。

### 步骤 1：创建带有同义词文件的索引

首先创建一个同义词文件。将以下内容保存到 `config/analysis/synonyms.txt`：

```
quick,fast,speedy
big,large,huge
```

然后创建一个使用此文件的索引：

```json
PUT my-index
{
  "settings": {
    "index": {
      "analysis": {
        "analyzer": {
          "my_synonym_analyzer": {
            "tokenizer": "standard",
            "filter": ["lowercase", "my_synonym_filter"]
          }
        },
        "filter": {
          "my_synonym_filter": {
            "type": "synonym",
            "synonyms_path": "analysis/synonyms.txt",
            "updateable": true
          }
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "standard",
        "search_analyzer": "my_synonym_analyzer"
      }
    }
  }
}
```
{% include copy-curl.html %}

`updateable` 参数设置为 `true` 表示此过滤器可以被刷新。
{: .note }

### 步骤 2：更新同义词文件

更新 `config/analysis/synonyms.txt` 文件以添加新的同义词：

```
quick,fast,speedy,rapid
big,large,huge,enormous
small,tiny,little
```

### 步骤 3：刷新搜索分析器

刷新搜索分析器以应用更改：

```json
POST my-index/_reload_search_analyzers
```
{% include copy-curl.html %}

现在，使用 `my_synonym_analyzer` 的搜索将使用更新后的同义词列表。

## 注意事项

- 刷新操作在所有节点上执行。对于大型集群，这可能需要一些时间。
- 在刷新期间，正在进行的搜索将继续使用旧的分析器设置。
- 如果某些节点无法刷新，响应将包含失败详情。
- 只有 `search_analyzer` 设置会被刷新；`analyzer`（用于索引时分析）设置不受影响。
