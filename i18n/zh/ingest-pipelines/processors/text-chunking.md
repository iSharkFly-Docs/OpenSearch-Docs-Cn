---
layout: default
title: Text chunking（文本分块）
parent: 摄取处理器
nav_order: 258
---

# Text chunking 处理器

`text_chunking` 处理器将长文档拆分为较短的段落。该处理器支持以下文本拆分算法：

- [`fixed_token_length`](#fixed_token_length-算法)：根据指定的标记数长度将文本拆分为段落。
- [`fixed_char_length`](#fixed_char_length-算法)：根据指定的字符数长度将文本拆分为段落。
- [`delimiter`](#delimiter-算法)：在分隔符上将文本拆分为段落。

以下是 `text_chunking` 处理器的语法：

```json
{
  "text_chunking": {
    "field_map": {
      "<input_field>": "<output_field>"
    },
    "algorithm": {
      "<name>": "<parameters>"
    }
  }
}
```

## 参数

下表列出了 `text_chunking` 处理器的必需和可选参数。

| 参数                        | 数据类型    | 必需/可选  | 描述                                                                                                                              |
|:--------------------------|:--------|:---|:--------------------------------------------------------------------------------------------------------------------------------|
| `field_map`               | Object  | 必需	 | 包含指定文本字段到输出字段映射的键值对。	                                                                                                         |
| `field_map.<input_field>` | String  | 必需	 | 用于获取文本以生成分块段落的字段名称。	                                                                                                          |
| `field_map.<output_field>`| String  | 必需	 | 用于存储分块结果的字段名称。	                                                                                                               |
| `algorithm`               | Object  | 必需	 | 包含最多一个键值对，用于指定分块算法和参数。                                                                                                        |
| `algorithm.<name>`        | String  | 可选	 | 分块算法的名称。有效值为 [`fixed_token_length`](#fixed_token_length-算法)、[`fixed_char_length`](#fixed_char_length-算法) 和 [`delimiter`](#delimiter-算法)。默认为 `fixed_token_length`。	 |
| `algorithm.<parameters>`  | Object  | 可选	 | 分块算法的参数。默认情况下，包含 `fixed_token_length` 算法的默认参数。	                                                                              |
| `ignore_missing`          | Boolean | 可选	 | 如果为 `true`，则从输出中排除空字段。如果为 `false`，则输出将包含每个空字段的空列表。默认为 `false`。	                                                              |
| `description`             | String  | 可选	 | 处理器的简要描述。                                                                                                                       |
| `tag`                     | String  | 可选	 | 处理器的标识符标签。在调试时用于区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。	 |
| `if` | 包含布尔表达式的字符串 | 可选 | 运行处理器的条件。 |
| `ignore_failure` | Boolean | 可选 | 指定处理器即使遇到错误也继续执行。如果设置为 `true`，则忽略处理器失败。默认为 `false`。 |
| `on_failure` | List | 可选 | 如果处理器失败则运行的处理器列表。 |

要对嵌套字段执行分块，请将 `input_field` 和 `output_field` 值指定为 JSON 对象。不支持嵌套字段的点路径。例如，使用 `"field_map": { "foo": { "bar": "bar_chunk"} }` 而不是 `"field_map": { "foo.bar": "foo.bar_chunk"}`。
{: .note}

### fixed_token_length 算法

下表列出了 `fixed_token_length` 算法的可选参数。

| 参数               | 数据类型    | 必需/可选  | 描述                                                                                                                                                                                                                                                                                                                 |
|:-----------------|:--------|:---|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `token_limit`    | Integer | 可选	 | 块中的最大标记数。有效值为至少 `1` 的整数。默认为 `384`，计算为 `512（标记）* 0.75`，以便块不超过 [OpenSearch 支持的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#supported-pretrained-models)的 512 标记输入限制。`standard` 分词器将文本拆分为单词，根据 [OpenAI](https://platform.openai.com/docs/introduction)，1 个标记约等于 0.75 个英文单词。	 |
| `tokenizer`      | String  | 可选	 | [单词分词器]({{site.url}}{{site.baseurl}}/analyzers/tokenizers/index/#word-tokenizers)名称。默认为 `standard`。	                                                                                                                                                                                                             |
| `overlap_rate`   | Float   | 可选	 | 块之间的重叠程度。有效值为 `0` 到 `0.5` 之间的浮点数（包括边界值）。默认为 `0`。根据 [Amazon Bedrock](https://aws.amazon.com/blogs/aws/knowledge-bases-now-delivers-fully-managed-rag-experience-in-amazon-bedrock/) 的建议，我们推荐 0--0.2 的值以提高准确性。	                                                                                              |
| `max_chunk_limit`| Integer | 可选	 | 最大块数。如果处理器生成的块数超过此限制，则将多余的文本添加到最后一个块。默认为 `100`。要禁用此参数，请将其设置为 `-1`。	                                                                                                                                                                                                                                              |

### fixed_char_length 算法

下表列出了 `fixed_char_length` 算法的可选参数。

| 参数               | 数据类型    | 必需/可选  | 描述                                                                                                                                                                                                                                             |
|:-----------------|:--------|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `char_limit`     | Integer | 可选	 | 块中的最大字符数。有效值为至少 `1` 的整数。默认为 `2048`，计算为 `512（标记）* 4（字符）`，因为 512 标记是文本嵌入模型的常见限制。根据 [OpenAI](https://platform.openai.com/docs/concepts#tokens)，1 个标记约等于 4 个英文字符。	                                                                           |
| `overlap_rate`   | Float   | 可选	 | 块之间的重叠程度。有效值为 `0` 到 `0.5` 之间的浮点数（包括边界值）。默认为 `0`。根据 [Amazon Bedrock](https://aws.amazon.com/blogs/aws/knowledge-bases-now-delivers-fully-managed-rag-experience-in-amazon-bedrock/) 的建议，我们推荐 0--0.2 的值以提高准确性。	 |
| `max_chunk_limit`| Integer | 可选	 | 最大块数。如果处理器生成的块数超过此限制，则将多余的文本添加到最后一个块。默认为 `100`。要禁用此参数，请将其设置为 `-1`。	                                                                                                                                                                  |

4 个字符等于 1 个标记的估算不适用于中文、日文或韩文文本，其中 1 个标记通常仅覆盖 1--2 个字符。例如，对于 `bert-base-multilingual-uncased` 分词器，2,048 个中文字符的块包含约 2,000 个标记，对于 XLM-RoBERTa 分词器包含约 1,200 个标记。文本嵌入模型会忽略超出其标记限制的文本而不返回错误，因此此类块的大部分不会在其嵌入中表示。对于中文、日文或韩文文本，请将 `char_limit` 设置为大约模型的标记限制（例如，对于具有 512 标记限制的模型，设置为 `500`）。
{: .important}

### delimiter 算法

下表列出了 `delimiter` 算法的可选参数。

| 参数               | 数据类型    | 必需/可选  | 描述                                                                                                                                                                      |
|:-----------------|:--------|:---|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `delimiter`      | String  | 可选	 | 用于拆分文本的字符串分隔符。可以将 `delimiter` 设置为任何字符串，例如 `\n`（在新行上将文本拆分为段落）或 `.`（将文本拆分为句子）。默认为 `\n\n`（在两个新行字符上将文本拆分为段落）。 |
| `max_chunk_limit`| Integer | 可选	 | 最大块数。如果处理器生成的块数超过此限制，则将多余的文本添加到最后一个块。默认为 `100`。要禁用此参数，请将其设置为 `-1`。	                                                                                              |

## 使用处理器

按照以下步骤在管道中使用该处理器。您可以在创建处理器时指定分块算法。如果不提供算法名称，分块处理器将使用默认的 `fixed_token_length` 算法及其所有默认参数。

### 步骤 1：创建管道

以下示例请求创建一个摄取管道，将 `passage_text` 字段中的文本转换为分块段落，这些段落将存储在 `passage_chunk` 字段中：

```json
PUT _ingest/pipeline/text-chunking-ingest-pipeline
{
  "description": "A text chunking ingest pipeline",
  "processors": [
    {
      "text_chunking": {
        "algorithm": {
          "fixed_token_length": {
            "token_limit": 10,
            "overlap_rate": 0.2,
            "tokenizer": "standard"
          }
        },
        "field_map": {
          "passage_text": "passage_chunk"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2（可选）：测试管道

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/text-chunking-ingest-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex",
      "_id": "1",
      "_source":{
         "passage_text": "This is an example document to be chunked. The document contains a single paragraph, two sentences and 24 tokens by standard tokenizer in OpenSearch."
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应确认，除了 `passage_text` 字段外，处理器还在 `passage_chunk` 字段中生成了分块结果。处理器将段落拆分为 10 个单词的块。由于 `overlap` 设置为 0.2，块的最后 2 个单词在后续块中重复：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex",
        "_id": "1",
        "_source": {
          "passage_text": "This is an example document to be chunked. The document contains a single paragraph, two sentences and 24 tokens by standard tokenizer in OpenSearch.",
          "passage_chunk": [
            "This is an example document to be chunked. The document ",
            "The document contains a single paragraph, two sentences and 24 ",
            "and 24 tokens by standard tokenizer in OpenSearch."
          ]
        },
        "_ingest": {
          "timestamp": "2024-03-20T02:55:25.642366Z"
        }
      }
    }
  ]
}
```

创建摄取管道后，您需要创建一个索引以进行文档摄取。要了解更多信息，请参阅[文本分块]({{site.url}}{{site.baseurl}}/search-plugins/text-chunking/)。

## 级联文本分块处理器

您可以将多个文本分块处理器链接在一起。例如，要将文档拆分为段落，请应用 `delimiter` 算法并将参数指定为 `\n\n`。为了防止段落超过标记限制，请附加另一个使用 `fixed_token_length` 算法的文本分块处理器。您可以按以下方式配置此示例的摄取管道：

```json
PUT _ingest/pipeline/text-chunking-cascade-ingest-pipeline
{
  "description": "A text chunking pipeline with cascaded algorithms",
  "processors": [
    {
      "text_chunking": {
        "algorithm": {
          "delimiter": {
            "delimiter": "\n\n"
          }
        },
        "field_map": {
          "passage_text": "passage_chunk1"
        }
      }
    },
    {
      "text_chunking": {
        "algorithm": {
          "fixed_token_length": {
            "token_limit": 500,
            "overlap_rate": 0.2,
            "tokenizer": "standard"
          }
        },
        "field_map": {
          "passage_chunk1": "passage_chunk2"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 使用级联处理器进行递归文本分块

为了获得更高级的控制，您可以链接两个以上的处理器，以创建递归分块效果。此策略涉及将文本解构为逐渐更小、更具语义意义的单元。

例如，您可以首先将文档拆分为段落（`\n\n`），然后将每个段落拆分为句子（`. `）。最后，您可以使用 `fixed_char_length` 算法对每个句子进行分块，以确保最终段落不超过特定长度。这种分层方法有助于在最终大小限制内保持尽可能多的语义上下文。

以下示例配置了一个三阶段递归分块管道：

```json
PUT _ingest/pipeline/recursively-text-chunking-cascade-ingest-pipeline
{
  "description": "A pipeline that recursively chunks text by paragraph, then sentence, then character length.",
  "processors": [
    {
      "text_chunking": {
        "algorithm": {
          "delimiter": {
            "delimiter": "\n\n"
          }
        },
        "field_map": {
          "original_text": "paragraph_chunks"
        }
      }
    },
    {
      "text_chunking": {
        "algorithm": {
          "delimiter": {
            "delimiter": ". "
          }
        },
        "field_map": {
          "paragraph_chunks": "sentence_chunks"
        }
      }
    },
    {
      "text_chunking": {
        "algorithm": {
          "fixed_char_length": {
            "char_limit": 300,
            "overlap_rate": 0.1
          }
        },
        "field_map": {
          "sentence_chunks": "final_recursive_chunks"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 下一步

- 有关完整示例，请参阅[文本分块]({{site.url}}{{site.baseurl}}/search-plugins/text-chunking/)。
- 要了解有关语义搜索的更多信息，请参阅[语义搜索]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/)。
- 要了解有关稀疏搜索的更多信息，请参阅[神经稀疏搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-sparse-search/)。
- 要了解有关在 OpenSearch 中使用模型的更多信息，请参阅[选择模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#choosing-a-model)。
- 有关使用外部托管模型对长文档进行分块和生成嵌入的教程，请参阅[使用文本分块的语义搜索]({{site.url}}{{site.baseurl}}/tutorials/vector-search/semantic-search/long-document/)。
