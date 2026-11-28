---
layout: default
title: 创建 OpenSearch Benchmark 工作负载
nav_order: 10
parent: 用户指南
redirect_from: 
  - /benchmark/creating-custom-workloads/
  - /benchmark/user-guide/creating-custom-workloads
---

# 创建自定义工作负载

OpenSearch Benchmark (OSB) 包含一组[工作负载](https://github.com/opensearch-project/opensearch-benchmark-workloads)，你可以使用它们对集群中的数据进行基准测试。此外，如果你想创建针对自己数据的工作负载，可以使用以下选项之一创建自定义工作负载：

- [创建自定义工作负载](#创建自定义工作负载)
  - [从现有集群创建工作负载](#从现有集群创建工作负载)
    - [前提条件](#前提条件)
    - [自定义工作负载](#自定义工作负载)
    - [在没有现有集群的情况下创建工作负载](#在没有现有集群的情况下创建工作负载)
  - [调用自定义工作负载](#调用自定义工作负载)
  - [高级选项](#高级选项)
    - [测试模式](#测试模式)
    - [为测试过程添加变化](#为测试过程添加变化)
    - [分离操作和测试过程](#分离操作和测试过程)
  - [后续步骤](#后续步骤)

## 从现有集群创建工作负载

如果你已经有一个包含索引数据的 OpenSearch 集群，请使用以下步骤为你的集群创建自定义工作负载。

### 前提条件

在创建自定义 OSB 工作负载之前，请确保满足以下前提条件：

- 一个 OpenSearch 集群，其索引包含 1000 个或更多文档。如果集群的索引不包含至少 1000 个文档，工作负载仍然可以运行测试，但是你无法使用 `--test-mode` 运行工作负载。
- 你必须拥有访问 OpenSearch 集群的正确权限。有关集群权限的更多信息，请参阅[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)。

### 自定义工作负载

要开始创建自定义 OSB 工作负载，请使用 `opensearch-benchmark create-workload` 命令。

```
opensearch-benchmark create-workload \
--workload="<WORKLOAD NAME>" \
--target-hosts="<CLUSTER ENDPOINT>" \
--client-options="basic_auth_user:'<USERNAME>',basic_auth_password:'<PASSWORD>'" \
--indices="<INDEXES TO GENERATE WORKLOAD FROM>" \
--output-path="<LOCAL DIRECTORY PATH TO STORE WORKLOAD>"
```

将前面示例中的以下选项替换为特定于你现有集群的信息：

- `--workload`：自定义工作负载的自定义名称。
- `--target-hosts:`：集群从中提取数据的 host:port 对的逗号分隔列表。
- `--client-options`：OpenSearch Benchmark 用于访问集群的基本身份验证客户端选项。
- `--indices`：OpenSearch 集群中包含数据的一个或多个索引。
- `--output-path`：OpenSearch Benchmark 创建工作负载及其配置文件的目录。

以下示例响应从具有名为 `movies-info` 索引的集群创建一个名为 `movies` 的工作负载。`movies-info` 索引包含超过 2,000 个文档。

```
   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/

[INFO] You did not provide an explicit timeout in the client options. Assuming default of 10 seconds.
[INFO] Connected to OpenSearch cluster [380d8fd64dd85b5f77c0ad81b0799e1e] version [1.1.0].

Extracting documents for index [movies] for test mode...      1000/1000 docs [100.0% done]
Extracting documents for index [movies]...                    2000/2000 docs [100.0% done]

[INFO] Workload movies has been created. Run it with: opensearch-benchmark --workload-path=/Users/hoangia/Desktop/workloads/movies

-------------------------------
[INFO] SUCCESS (took 2 seconds)
-------------------------------
```

作为工作负载创建的一部分，OSB 生成以下文件。你可以在 `--output-path` 选项指定的目录中访问它们。

- `workload.json`：包含一般工作负载规范。
- `<index>.json`：包含提取索引的映射和设置。
- `<index>-documents.json`：包含提取索引的每个文档的源。任何以 `-1k` 为后缀的源仅包含工作负载文档语料库的一部分，仅在以测试模式运行工作负载时使用。

默认情况下，OpenSearch Benchmark 不包含生成查询的引用。由于你最了解你的数据，我们建议在 `workload.json` 中添加与索引规范匹配的查询。使用以下 `match_all` 查询作为添加到工作负载的查询示例：

```json
{
      "operation": {
        "name": "query-match-all",
        "operation-type": "search",
        "body": {
          "query": {
            "match_all": {}
          }
        }
      },
      "clients": 8,
      "warmup-iterations": 1000,
      "iterations": 1000,
      "target-throughput": 100
    }
```

### 在没有现有集群的情况下创建工作负载

如果你想创建自定义工作负载但没有包含索引数据的现有 OpenSearch 集群，可以通过直接构建工作负载源文件来创建工作负载。你只需要可以导出为 JSON 格式的数据。

要使用源文件构建工作负载，请创建一个工作负载目录并执行以下步骤：

1. 构建一个 `<index>-documents.json` 文件，其中包含构成工作负载文档语料库的文档行，并容纳所有要摄取和查询到集群中的数据。以下示例显示了 `movies-documents.json` 文件的前几行，其中包含关于著名电影的文档行：

   ```json
  # movies-documents.json 的前几行
  {"title": "Back to the Future", "director": "Robert Zemeckis", "revenue": "$212,259,762 USD", "rating": "8.5 out of 10",  "image_url": "https://imdb.com/images/32"}
  {"title": "Avengers: Endgame", "director": "Anthony and Joe Russo", "revenue": "$2,800,000,000 USD", "rating": "8.4 out   of 10", "image_url": "https://imdb.com/images/2"}
  {"title": "The Grand Budapest Hotel", "director": "Wes Anderson", "revenue": "$173,000,000 USD", "rating": "8.1 out of 10", "image_url": "https://imdb.com/images/65"}
  {"title": "The Godfather: Part II", "director": "Francis Ford Coppola", "revenue": "$48,000,000 USD", "rating": "9 out of 10", "image_url": "https://imdb.com/images/7"}
   ```

2. 在同一目录中，构建一个 `index.json` 文件。工作负载使用此文件作为 `<index>-documents.json` 中包含的文档的数据映射和索引设置的引用。以下示例创建特定于上一步中 `movie-documents.json` 数据的映射和设置：

    ```json
    {
    "settings": {
        "index.number_of_replicas": 0
    },
    "mappings": {
        "dynamic": "strict",
        "properties": {
        "title": {
            "type": "text"
        },
        "director": {
            "type": "text"
        },
        "revenue": {
            "type": "text"
        },
        "rating": {
            "type": "text"
        },
        "image_url": {
            "type": "text"
        }
        }
    }
    }
    ```

3. 接下来，构建一个 `workload.json` 文件，提供工作负载的高级概述并确定工作负载如何运行基准测试。`workload.json` 文件包含以下部分：

   - `indices`：定义要在 OpenSearch 集群中创建的索引名称，使用工作负载在上一步中创建的 `index.json` 文件中的映射。
   - `corpora`：定义语料库和源文件，包括：
      - `document-count`：`<index>-documents.json` 中的文档数量。要获取准确的文档数量，请运行 `wc -l <index>-documents.json`。
      - `uncompressed-bytes`：索引内的字节数。要获取准确的字节数，在 macOS 上运行 `stat -f %z <index>-documents.json`，在 GNU/Linux 上运行 `stat -c %s <index>-documents.json`。或者，运行 `ls -lrt | grep <index>-documents.json`。
   - `schedule`：定义工作负载的操作序列和可用的测试过程。

以下示例 `workload.json` 文件提供了 `movies` 工作负载的入口点。`indices` 部分创建一个名为 `movies` 的索引。corpora 部分引用第一步中创建的源文件 `movie-documents.json`，并提供文档数量和未压缩字节数。最后，schedule 部分定义了工作负载在调用时执行的一些操作，包括：

- 删除任何当前名为 `movies` 的索引。
- 根据 `movie-documents.json` 中的数据和 `index.json` 中的映射创建名为 `movies` 的索引。
- 验证集群处于良好状态并可以摄取新索引。
- 将 `workload.json` 中的数据语料库摄取到集群中。
- 查询结果。

    ```json
    {
    "version": 2,
    "description": "Tutorial benchmark for OpenSearch Benchmark",
    "indices": [
        {
        "name": "movies",
        "body": "index.json"
        }
    ],
    "corpora": [
        {
        "name": "movies",
        "documents": [
            {
            "source-file": "movies-documents.json",
            "document-count": 11658903, # 从命令行获取文档数量
            "uncompressed-bytes": 1544799789 # 从命令行获取未压缩字节数
            }
        ]
        }
    ],
    "schedule": [
        {
        "operation": {
            "operation-type": "delete-index"
        }
        },
        {
        "operation": {
            "operation-type": "create-index"
        }
        },
        {
        "operation": {
            "operation-type": "cluster-health",
            "request-params": {
            "wait_for_status": "green"
            },
            "retry-until-success": true
        }
        },
        {
        "operation": {
            "operation-type": "bulk",
            "bulk-size": 5000
        },
        "warmup-time-period": 120,
        "clients": 8
        },
        {
        "operation": {
            "operation-type": "force-merge"
        }
        },
        {
        "operation": {
            "name": "query-match-all",
            "operation-type": "search",
            "body": {
            "query": {
                "match_all": {}
            }
            }
        },
        "clients": 8,
        "warmup-iterations": 1000,
        "iterations": 1000,
        "target-throughput": 100
        }
    ]
    }
    ```

corpora 部分引用第一步中创建的源文件 `movie-documents.json`，并提供文档数量和未压缩字节数。最后，schedule 部分定义了工作负载在调用时执行的一些操作，包括：

- 删除任何当前名为 `movies` 的索引。
- 根据 `movie-documents.json` 中的数据和 `index.json` 中的映射创建名为 `movies` 的索引。
   - 验证集群处于良好状态并可以摄取新索引。
   - 将 `workload.json` 中的数据语料库摄取到集群中。
   - 查询结果。



对于创建的所有工作负载文件，通过运行测试来验证工作负载是否正常工作。要验证工作负载，请运行以下命令，将 `--workload-path` 替换为你的工作负载目录路径：

```
opensearch-benchmark list workloads --workload-path=</path/to/workload/>
```

## 调用自定义工作负载

使用 `opensearch-benchmark execute-test` 命令调用新工作负载并对 OpenSearch 集群运行基准测试，如以下示例所示。将 `--workload-path` 替换为自定义工作负载的路径，将 `--target-host` 替换为集群的 `host:port` 对，将 `--client-options` 替换为访问集群所需的任何授权选项。

```
opensearch-benchmark execute_test \
--pipeline="benchmark-only" \
--workload-path="<PATH OUTPUTTED IN THE OUTPUT OF THE CREATE-WORKLOAD COMMAND>" \
--target-host="<CLUSTER ENDPOINT>" \
--client-options="basic_auth_user:'<USERNAME>',basic_auth_password:'<PASSWORD>'"
```

测试结果显示在 `workloads.json` 中 `--output-path` 选项设置的目录中。

## 高级选项

你可以使用以下高级选项增强自定义工作负载的功能。

### 测试模式

如果你想以测试模式运行测试以确保工作负载按预期运行，请在 `execute-test` 命令中添加 `--test-mode` 选项。测试模式仅从每个提供的索引中摄取前 1000 个文档，并对它们运行查询操作。

要使用测试模式，请使用以下命令创建一个 `<index>-documents-1k.json` 文件，其中包含 `<index>-documents.json` 中的前 1000 个文档：

```
head -n 1000 <index>-documents.json > <index>-documents-1k.json
```

然后，使用 `--test-mode` 选项运行 `opensearch-benchmark execute-test`。测试模式运行工作负载测试的快速版本。

```
opensearch-benchmark execute_test \
--pipeline="benchmark-only"  \
--workload-path="<PATH OUTPUTTED IN THE OUTPUT OF THE CREATE-WORKLOAD COMMAND>" \
--target-host="<CLUSTER ENDPOINT>" \
--client-options"basic_auth_user:'<USERNAME>',basic_auth_password:'<PASSWORD>'" \
--test-mode
```

### 为测试过程添加变化

多次使用自定义工作负载后，你可能想使用相同的工作负载但以不同的顺序执行工作负载的操作。与其创建新工作负载或直接重新组织过程，你可以提供测试过程来改变工作负载操作。

要为工作负载操作添加变化，请转到你的 `workload.json` 文件，将 `schedule` 部分替换为 `test_procedures` 数组，如以下示例所示。数组中的每个项目包含以下内容：

- `name`：测试过程的名称。
- `default`：当设置为 `true` 时，如果没有指定其他测试过程，OpenSearch Benchmark 默认使用工作负载中指定为 `default` 的测试过程。
- `schedule`：测试过程将运行的所有操作。


```json
"test_procedures": [
    {
      "name": "index-and-query",
      "default": true,
      "schedule": [
        {
          "operation": {
            "operation-type": "delete-index"
          }
        },
        {
          "operation": {
            "operation-type": "create-index"
          }
        },
        {
          "operation": {
            "operation-type": "cluster-health",
            "request-params": {
              "wait_for_status": "green"
            },
            "retry-until-success": true
          }
        },
        {
          "operation": {
            "operation-type": "bulk",
            "bulk-size": 5000
          },
          "warmup-time-period": 120,
          "clients": 8
        },
        {
          "operation": {
            "operation-type": "force-merge"
          }
        },
        {
          "operation": {
            "name": "query-match-all",
            "operation-type": "search",
            "body": {
              "query": {
                "match_all": {}
              }
            }
          },
          "clients": 8,
          "warmup-iterations": 1000,
          "iterations": 1000,
          "target-throughput": 100
        }
      ]
    }
  ]
}
```

### 分离操作和测试过程

如果你想让 `workload.json` 文件更易读，可以将操作和测试过程分离到不同的目录中，并在 `workload.json` 中引用每个目录的路径。要分离操作和过程，请执行以下步骤：

1. 将所有测试过程添加到单个文件中。你可以给文件任何名称。由于前面的 `movies` 工作负载包含索引任务和查询，此步骤将测试过程文件命名为 `index-and-query.json`。
2. 将所有操作添加到名为 `operations.json` 的文件中。
3. 在 `workloads.json` 中引用新文件，添加以下语法，将 `parts` 替换为每个文件的相对路径，如以下示例所示：

    ```json
    "operations": [
        {% raw %}{{ benchmark.collect(parts="operations/*.json") }}{% endraw %}
    ]
    # 在 workload.json 中引用测试过程文件
    "test_procedures": [
        {% raw %}{{ benchmark.collect(parts="test_procedures/*.json") }}{% endraw %}
    ]
    ```

## 后续步骤

- 有关配置 OpenSearch Benchmark 的更多信息，请参阅[配置 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。
- 要查看 OpenSearch Benchmark 预打包工作负载列表，请参阅 [opensearch-benchmark-workloads](https://github.com/opensearch-project/opensearch-benchmark-workloads) 仓库。
