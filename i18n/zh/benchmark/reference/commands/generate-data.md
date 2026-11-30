---
layout: default
title: generate-data
nav_order: 50
parent: 命令参考
grand_parent: 参考
redirect_from:
  - /benchmark/commands/generate-data/
---

<!-- vale off -->
# generate-data 命令
<!-- vale on -->

`generate-data` 命令为基准测试和测试创建合成数据集。OpenSearch Benchmark 支持两种数据生成方法:使用 OpenSearch 索引映射或使用用户定义逻辑的自定义 Python 模块。有关更多信息,请参阅[合成数据生成]({{site.url}}{{site.baseurl}}/benchmark/features/synthetic-data-generation/)。

## 用法

```shell
osb generate-data --index-name <INDEX_NAME> --output-path <OUTPUT_PATH> --total-size <SIZE_GB> [OPTIONS]
```

**要求**:

- 必须指定 `--index-mappings` 或 `--custom-module`,但不能同时指定两者。
- 使用 `--custom-module` 时,您的 Python 模块必须包含 `generate_synthetic_document(providers, **custom_lists)` 函数。

## 数据生成方法

选择以下方法之一:

**方法 1:使用索引映射**:

```shell
osb generate-data --index-name my-index --index-mappings mapping.json --output-path ./data --total-size 1
```

**方法 2:使用自定义 Python 模块**:

```shell
osb generate-data --index-name my-index --custom-module custom.py --output-path ./data --total-size 1
```

## 选项

将以下选项与 `generate-data` 命令一起使用。

| 选项 | 必需/可选 | 描述 |
|---|---|---|
| `--index-name` 或 `-n` | 必需 | 要生成的数据语料库的名称。 |
| `--output-path` 或 `-p` | 必需 | 要生成数据的路径。 |
| `--total-size` 或 `-s` | 必需 | 要生成的数据总量,以 GB 为单位。 |
| `--index-mappings` 或 `-i` | 有条件(必须指定 `--index-mappings` 或 `--custom-module`)| 要使用的 OpenSearch 索引映射的路径。使用基于映射的生成时必需。不能与 `--custom-module` 一起使用。 |
| `--custom-module` 或 `-m` | 有条件(必须指定 `--index-mappings` 或 `--custom-module`)| 包含自定义逻辑的 Python 模块的路径。使用自定义逻辑生成时必需。不能与 `--index-mappings` 一起使用。Python 模块必须包含 `generate_synthetic_document(providers, **custom_lists)` 函数。 |
| `--custom-config` 或 `-c` | 可选 | YAML 配置文件的路径,定义要如何生成数据的规则。 |
| `--test-document` 或 `-t` | 可选 | 存在此标志时,OpenSearch Benchmark 生成单个合成文档并将其输出到控制台。这为您提供了一种验证生成的示例文档是否符合您的期望的方法。不存在标志时,将生成整个数据语料库。 |

## 示例输出

以下是生成合成数据时的示例输出:

```
   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/


[NOTE] ✨ Dashboard link to monitor processes and task streams: [http://127.0.0.1:8787/status]
[NOTE] ✨ For users who are running generation on a virtual machine, consider SSH port forwarding (tunneling) to localhost to view dashboard.
[NOTE] Example of localhost command for SSH port forwarding (tunneling) from an AWS EC2 instance:
ssh -i <PEM_FILEPATH> -N -L localhost:8787:localhost:8787 ec2-user@<DNS>

Total GB to generate: [1]
Average document size in bytes: [412]
Max file size in GB: [40]

100%|███████████████████████████████████████████████████████████████████| 100.07G/100.07G [3:35:29<00:00, 3.98MB/s]

Generated 24271844660 docs in 12000 seconds. Total dataset size is 100.21GB.
✅ Visit the following path to view synthetically generated data: /home/ec2-user/

-----------------------------------
[INFO] ✅ SUCCESS (took 272 seconds)
-----------------------------------
```

## 相关文档

- [使用索引映射生成数据]({{site.url}}{{site.baseurl}}/benchmark/features/synthetic-data-generation/mapping-sdg/)
- [使用自定义逻辑生成数据]({{site.url}}{{site.baseurl}}/benchmark/features/synthetic-data-generation/custom-logic-sdg/)
