---
layout: default
title: 创建自定义工作负载
nav_order: 35
has_children: true
has_toc: false
redirect_from:
  - /benchmark/user-guide/creating-custom-workloads/
  - /benchmark/user-guide/creating-osb-workloads/
  - /benchmark/user-guide/working-with-workloads/creating-custom-workloads/
---

# 创建自定义工作负载

OpenSearch Benchmark 包含一组[工作负载](https://github.com/opensearch-project/opensearch-benchmark-workloads)，您可以使用它们对集群中的数据进行基准测试。您还可以使用以下选项之一创建针对您自己的数据量身定制的工作负载:

- [从现有集群创建工作负载](#从现有集群创建工作负载)
- [在没有现有集群的情况下创建工作负载](#在没有现有集群的情况下创建工作负载)

## 从现有集群创建工作负载

如果您已经有一个包含索引数据的 OpenSearch 集群，请使用以下步骤为您的集群创建自定义工作负载。

### 先决条件

在创建自定义 OpenSearch Benchmark 工作负载之前，请确保您具备以下先决条件:

- 一个包含至少 1000 个文档的索引的 OpenSearch 集群。如果您的集群索引不包含至少 1000 个文档，工作负载仍然可以运行测试，但是，您不能使用 `--test-mode` 运行工作负载。
- 您必须具有访问 OpenSearch 集群的正确权限。有关集群权限的更多信息，请参阅[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)。

### 自定义工作负载

要开始创建自定义 OpenSearch Benchmark 工作负载，请使用 `opensearch-benchmark create-workload` 命令。

```bash
opensearch-benchmark create-workload \
--workload="<WORKLOAD NAME>" \
--target-hosts="<CLUSTER ENDPOINT>" \
--client-options="basic_auth_user:'<USERNAME>',basic_auth_password:'<PASSWORD>'" \
--indices="<INDEXES TO GENERATE WORKLOAD FROM>" \
--output-path="<LOCAL DIRECTORY PATH TO STORE WORKLOAD>"
```

在前面的示例中，将以下选项替换为特定于您现有集群的信息:

- `--workload`: 自定义工作负载的自定义名称。
- `--target-hosts:` 一个以逗号分隔的 host:port 对列表，集群从中提取数据。
- `--client-options`: OpenSearch Benchmark 用于访问集群的基本身份验证客户端选项。
- `--indices`: OpenSearch 集群中包含数据的一个或多个索引。
- `--output-path`: OpenSearch Benchmark 创建工作负载及其配置文件的目录。

以下示例响应从包含名为 `movies-info` 的索引的集群创建名为 `movies` 的工作负载。`movies-info` 索引包含超过 2,000 个文档。

```bash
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

-----------------------------------
[INFO] ✅ SUCCESS  (took 2 seconds)
-----------------------------------
```

作为工作负载创建的一部分，OpenSearch Benchmark 生成以下文件。您可以在 `--output-path` 选项指定的目录中访问它们。

- `workload.json`: 包含一般工作负载规范。
- `<index>.json`: 包含提取的索引的映射和设置。
- `<index>-documents.json`: 包含提取的索引中每个文档的源。任何带有 `-1k` 后缀的源仅包含工作负载的文档语料库的一小部分，仅在测试模式下运行工作负载时使用。

默认情况下，OpenSearch Benchmark 不包含用于生成查询的引用。由于您最了解您的数据，我们建议向 `workload.json` 添加与索引规范匹配的查询。使用以下 `match_all` 查询作为添加到工作负载的查询示例:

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

如果您想创建自定义工作负载但没有包含索引数据的现有 OpenSearch 集群，则可以通过直接构建工作负载源文件来创建工作负载。您所需要的只是可以导出为 JSON 格式的数据。

要使用源文件构建工作负载，请为工作负载创建一个目录并执行以下步骤:

1. 构建一个 `<index>-documents.json` 文件，其中包含构成工作负载的文档语料库的文档行，并存储要提取并查询到集群中的所有数据。以下示例显示了 `movies-documents.json` 文件的前几行，其中包含有关著名电影的文档行:

  ```json
  {"title": "Back to the Future", "director": "Robert Zemeckis", "revenue": "$212,259,762 USD", "rating": "8.5 out of 10",  "image_url": "https://imdb.com/images/32"}
  {"title": "Avengers: Endgame", "director": "Anthony and Joe Russo", "revenue": "$2,800,000,000 USD", "rating": "8.4 out   of 10", "image_url": "https://imdb.com/images/2"}
  {"title": "The Grand Budapest Hotel", "director": "Wes Anderson", "revenue": "$173,000,000 USD", "rating": "8.1 out of 10", "image_url": "https://imdb.com/images/65"}
  {"title": "The Godfather: Part II", "director": "Francis Ford Coppola", "revenue": "$48,000,000 USD", "rating": "9 out of 10", "image_url": "https://imdb.com/images/7"}
  ```

2. 在同一目录中，构建一个 `index.json` 文件。工作负载使用此文件作为 `<index>-documents.json` 中包含的文档的数据映射和索引设置的引用。以下示例创建特定于上一步骤中 `movie-documents.json` 数据的映射和设置:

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

3. 接下来，构建一个 `workload.json` 文件，该文件提供工作负载的高级概述并确定工作负载如何运行基准测试。`workload.json` 文件包含以下部分:

   - `indices`: 定义要在 OpenSearch 集群中创建的索引的名称，使用上一步骤中创建的工作负载的 `index.json` 文件中的映射。
   - `corpora`: 定义语料库和源文件，包括:
      - `document-count`: `<index>-documents.json` 中的文档数量。要获得准确的文档数量，请运行 `wc -l <index>-documents.json`。
      - `uncompressed-bytes`: 索引内的字节数。要获得准确的字节数，请在 macOS 上运行 `stat -f %z <index>-documents.json` 或在 GNU/Linux 上运行 `stat -c %s <index>-documents.json`。或者，运行 `ls -lrt | grep <index>-documents.json`。
   - `schedule`: 定义操作顺序和工作负载的可用测试程序。

以下示例 `workload.json` 文件提供了 `movies` 工作负载的入口点。`indices` 部分创建一个名为 `movies` 的索引。corpora 部分引用第一步中创建的源文件 `movie-documents.json`，并提供文档计数和未压缩字节数。最后，schedule 部分定义了调用工作负载时执行的一些操作，包括:

- 删除任何名为 `movies` 的当前索引。
- 基于 `movie-documents.json` 中的数据和 `index.json` 中的映射创建名为 `movies` 的索引。
- 验证集群处于良好状态并且可以提取新索引。
- 将 `workload.json` 中的数据语料库提取到集群中。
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
            "document-count": 11658903, # Fetch document count from command line
            "uncompressed-bytes": 1544799789 # Fetch uncompressed bytes from command line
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

corpora 部分引用第一步中创建的源文件 `movie-documents.json`，并提供文档计数和未压缩字节数。最后，schedule 部分定义了调用工作负载时执行的一些操作，包括:

- 删除任何名为 `movies` 的当前索引。
- 基于 `movie-documents.json` 中的数据和 `index.json` 中的映射创建名为 `movies` 的索引。
   - 验证集群处于良好状态并且可以提取新索引。
   - 将 `workload.json` 中的数据语料库提取到集群中。
   - 查询结果。



对于创建的所有工作负载文件，通过运行测试来验证工作负载是否正常工作。要验证工作负载，请运行以下命令，将 `--workload-path` 替换为工作负载目录的路径:

```bash
opensearch-benchmark list workloads --workload-path=</path/to/workload/>
```

## 调用自定义工作负载

使用 `opensearch-benchmark run` 命令调用新工作负载并对 OpenSearch 集群运行基准测试，如以下示例所示。将 `--workload-path` 替换为自定义工作负载的路径，将 `--target-host` 替换为集群的 `host:port` 对，将 `--client-options` 替换为访问集群所需的任何授权选项。

```bash
opensearch-benchmark run \
--pipeline="benchmark-only" \
--workload-path="<PATH OUTPUTTED IN THE OUTPUT OF THE CREATE-WORKLOAD COMMAND>" \
--target-host="<CLUSTER ENDPOINT>" \
--client-options="basic_auth_user:'<USERNAME>',basic_auth_password:'<PASSWORD>'"
```

测试结果显示在 `workloads.json` 中由 `--output-path` 选项设置的目录中。

## 高级选项

您可以使用以下高级选项增强自定义工作负载的功能。

### 测试模式

如果您想在测试模式下运行测试以确保工作负载按预期运行，请将 `--test-mode` 选项添加到 `run` 命令。测试模式仅从提供的每个索引中提取前 1,000 个文档，并对它们运行查询操作。

要使用测试模式，请使用以下命令创建一个包含 `<index>-documents.json` 中前 1000 个文档的 `<index>-documents-1k.json` 文件:

```bash
head -n 1000 <index>-documents.json > <index>-documents-1k.json
```

然后，使用 `--test-mode` 选项运行 `opensearch-benchmark run`。测试模式运行工作负载测试的快速版本。

```bash
opensearch-benchmark run \
--pipeline="benchmark-only"  \
--workload-path="<PATH OUTPUTTED IN THE OUTPUT OF THE CREATE-WORKLOAD COMMAND>" \
--target-host="<CLUSTER ENDPOINT>" \
--client-options"basic_auth_user:'<USERNAME>',basic_auth_password:'<PASSWORD>'" \
--test-mode
```

### 向测试程序添加变化

在多次使用自定义工作负载后，您可能希望使用相同的工作负载，但以不同的顺序执行工作负载的操作。与其创建新的工作负载或直接重组程序，不如提供测试程序来改变工作负载操作。

要为工作负载操作添加变化，请转到 `workload.json` 文件并将 `schedule` 部分替换为 `test_procedures` 数组，如以下示例所示。数组中的每个项目包含以下内容:

- `name`: 测试程序的名称。
- `default`: 当设置为 `true` 时，如果没有指定其他测试程序，OpenSearch Benchmark 默认为工作负载中指定为 `default` 的测试程序。
- `schedule`: 测试程序将运行的所有操作。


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

### 分离操作和测试程序

如果您想使 `workload.json` 文件更具可读性，可以将操作和测试程序分离到不同的目录中，并在 `workload.json` 中引用每个目录的路径。要分离操作和程序，请执行以下步骤:

1. 将所有测试程序添加到单个文件中。您可以为文件指定任何名称。由于前面的 `movies` 工作负载包含索引任务和查询，因此此步骤将测试程序文件命名为 `index-and-query.json`。
2. 将所有操作添加到名为 `operations.json` 的文件中。
3. 通过添加以下语法在 `workloads.json` 中引用新文件，将 `parts` 替换为每个文件的相对路径，如以下示例所示:

    ```json
    "operations": [
        {% raw %}{{ benchmark.collect(parts="operations/*.json") }}{% endraw %}
    ]
    # Reference test procedure files in workload.json
    "test_procedures": [
        {% raw %}{{ benchmark.collect(parts="test_procedures/*.json") }}{% endraw %}
    ]
    ```

## 下一步

- 要调整工作负载以使其更接近您的生产环境，请参阅[微调自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/finetune-workloads/)。
- 要将您的工作负载贡献给 OpenSearch 项目，请参阅[共享自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/contributing-workloads/)。
- 有关配置 OpenSearch Benchmark 的更多信息，请参阅[配置 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。
- 要显示 OpenSearch Benchmark 的预打包工作负载列表，请参阅 [`opensearch-benchmark-workloads`](https://github.com/opensearch-project/opensearch-benchmark-workloads) 仓库。
