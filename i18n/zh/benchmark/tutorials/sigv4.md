---
layout: default
title: AWS Signature Version 4 支持
nav_order: 70
parent: 教程
---

# 使用 AWS Signature Version 4 运行 OpenSearch Benchmark

OpenSearch Benchmark 支持 AWS Signature Version 4 身份验证。要使用 Signature Version 4 运行 Benchmark，请按照以下步骤操作：

1. 设置 [IAM 用户或 IAM 角色](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html)，并使用 Signature Version 4 身份验证为其提供对 OpenSearch 集群的访问权限。

2. 为你的 IAM 用户设置以下环境变量：

   ```bash
   export OSB_AWS_ACCESS_KEY_ID=<IAM 用户 AWS ACCESS KEY ID>
   export OSB_AWS_SECRET_ACCESS_KEY=<IAM 用户 AWS SECRET ACCESS KEY>
   export OSB_REGION=<你的区域>
   export OSB_SERVICE=es
   ```
   {% include copy.html %}

   如果你想设置 IAM 角色而不是 IAM 用户，请改用以下环境变量：

   ```bash
   export OSB_AWS_ACCESS_KEY_ID=<IAM 角色 AWS ACCESS KEY ID>
   export OSB_AWS_SECRET_ACCESS_KEY=<IAM 角色 AWS SECRET ACCESS KEY>
   export OSB_AWS_SESSION_TOKEN=<IAM 角色 SESSION TOKEN>
   export OSB_REGION=<你的区域>
   export OSB_SERVICE=es
   ```
   {% include copy.html %}

  如果你正在针对 Amazon OpenSearch Serverless 进行测试，请将 `OSB_SERVICE` 设置为 `aoss`。

3. 自定义并运行以下带有 `--client-options=amazon_aws_log_in:environment` 标志的 `execute-test` 命令。此标志告诉 OpenSearch Benchmark 你导出的凭据的位置。

   ```bash
   opensearch-benchmark execute-test \
   --target-hosts=<集群端点> \
   --pipeline=benchmark-only \
   --workload=geonames \
   --client-options=timeout:120,amazon_aws_log_in:environment \
   ```
