---
layout: default
title: 使用 AWS Lambda 计划报告
nav_order: 30
parent: 使用 CLI 进行报告
grand_parent: 报告
redirect_from:
  - /reporting/rep-cli-lambda/
  - /dashboards/reporting-cli/rep-cli-lambda/
---

<!-- vale off -->
# 使用 AWS Lambda 计划报告
<!-- vale on -->

使用 AWS Lambda 在响应触发器(如计划)时运行报告 CLI。Lambda 函数从容器镜像运行报告 CLI，因此您报告的 OpenSearch Dashboards URL 必须可从 Lambda 函数访问。

容器镜像安装仅适用于 x86-64 架构的 Google Chrome 依赖项。要构建镜像，您需要 Docker。在具有不同架构的计算机上，例如配备 Apple 芯片的 Mac，请使用 `--platform linux/amd64` 选项构建镜像。

### 前提条件

要将报告 CLI 与 AWS Lambda 一起使用，您需要完成以下准备步骤。

- 获取 AWS 账户。有关说明，请参阅 AWS 账户管理参考指南中的[创建 AWS 账户](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)。
- 设置 Amazon Elastic Container Registry (Amazon ECR)。有关说明，请参阅[使用 AWS 管理控制台开始使用 Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-console.html)。

## 步骤 1: 使用 Dockerfile 创建容器镜像

您需要通过运行 Dockerfile 组装容器镜像。运行 Dockerfile 时，它会下载使用报告 CLI 所需的 OpenSearch 工件。要了解有关 Dockerfile 的更多信息，请参阅 [Dockerfile 参考](https://docs.docker.com/engine/reference/builder/)。

将以下示例配置复制到 Dockerfile 中:

```dockerfile
# Define function directory
ARG FUNCTION_DIR="/function"

# Base image of the docker container
FROM node:lts-slim AS build-image

# Include global arg in this stage of the build
ARG FUNCTION_DIR

# AWS Lambda runtime dependencies
RUN apt-get update && \
    apt-get install -y \
        g++ \
        make \
        unzip \
        libcurl4-openssl-dev \
        autoconf \
        automake \
        libtool \
        cmake \
        python3 \
        libkrb5-dev \
        curl

# Copy function code
WORKDIR ${FUNCTION_DIR}
RUN npm install @opensearch-project/reporting-cli && npm install aws-lambda-ric

# Build Stage 2: Copy Build Stage 1 files in to Stage 2. Install chrome, then remove chrome to keep the dependencies.
FROM node:lts-slim
# Include global arg in this stage of the build
ARG FUNCTION_DIR
# Set working directory to function root directory
WORKDIR ${FUNCTION_DIR}
# Copy in the build image dependencies
COPY --from=build-image ${FUNCTION_DIR} ${FUNCTION_DIR}

# Install latest chrome dev package and fonts to support major char sets (Chinese, Japanese, Arabic, Hebrew, Thai and a few others)
# Note: this installs the necessary libs to make the bundled version of Chromium that Puppeteer installs, work.
RUN apt-get update \
    && apt-get install -y wget gnupg \
    && wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add - \
    && sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list' \
    && apt-get update \
    && apt-get install -y google-chrome-stable fonts-ipafont-gothic fonts-wqy-zenhei fonts-thai-tlwg fonts-kacst fonts-freefont-ttf libxss1 \
      --no-install-recommends \
    && apt-get remove -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/usr/local/bin/npx", "aws-lambda-ric"]

ENV HOME="/tmp"
CMD [ "/function/node_modules/@opensearch-project/reporting-cli/src/index.handler" ]

```

接下来，在包含 Dockerfile 的同一目录中运行以下构建命令:

```bash
docker build --platform linux/amd64 -t opensearch-reporting-cli .
```
{% include copy.html %}

## 步骤 2: 使用 Amazon ECR 创建私有仓库

您需要按照说明创建镜像仓库，请参阅[使用 AWS 管理控制台开始使用 Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-console.html)。

将您的仓库命名为 `opensearch-reporting-cli`。

除了 Amazon ECR 说明外，您还需要进行一些调整以使报告 CLI 正常运行，如此过程后续步骤所述。

## 步骤 3: 将镜像推送到私有仓库

您需要从 AWS ECR 控制台获取几个命令以在 Dockerfile 目录中运行。

1. 创建仓库后，从**私有仓库**中选择它。
1. 选择**查看推送命令**。
1. 复制并在 Dockerfile 目录中按顺序运行 **opensearch-reporting-cli 的推送命令**中显示的每个命令。

有关 Docker 推送命令的更多详细信息，请参阅 Amazon ECR 用户指南中的[推送 Docker 镜像](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)。

## 步骤 4: 使用容器镜像创建 Lambda 函数

现在您已为报告 CLI 创建了容器镜像，您需要创建一个定义为容器镜像的函数。

1. 打开 AWS Lambda 控制台并选择 [Functions](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions)。
1. 选择**创建函数**，然后选择**容器镜像**并填写函数名称。
1. 在**容器镜像 URI** 中，选择**浏览镜像**并为镜像仓库选择 `opensearch-reporting-cli`。
1. 在**镜像**中选择镜像，然后选择**选择镜像**。
1. 在**架构**中，选择 **x86_64**。
1. 选择**创建函数**。
1. 转到 **Lambda** > **函数**并选择您创建的函数。
1. 选择**配置 > 常规配置 > 编辑超时**并将 Lambda 中的超时设置为 5 分钟，以允许报告 CLI 生成报告。
1. 将**临时存储**设置更改为至少 1024 MB。默认设置不足以支持报告生成。
1. 通过在 JSON 测试事件或 Lambda 环境变量中提供值来测试函数。

要提供每次运行都相同的值(如电子邮件地址)，请在 Lambda 函数配置中设置相应的环境变量，如 `OPENSEARCH_FROM` 和 `OPENSEARCH_TO`。要在测试事件或触发器有效负载中提供值，请使用不带前导破折号的长选项名称作为 JSON 键，例如 `url`、`format`、`transport`、`from` 和 `to`。对于 `credentials` 键，请以 `<username>:<password>` 格式指定值。有关选项和环境变量的列表，请参阅[报告 CLI 选项]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-options/)。

以下示例事件指定 URL、电子邮件传输、发件人和收件人电子邮件地址以及电子邮件主题:

```json
{
  "url": "https://playground.opensearch.org/app/dashboards#/view/084aed50-6f48-11ed-a3d5-1ddbf0afc873",
  "transport": "ses",
  "from": "sender@example.com",
  "to": "recipient@example.com",
  "subject": "Test lambda docker image"
}
```

Lambda 函数将报告保存在函数的 `/tmp` 目录中，因此请指定电子邮件传输以接收报告。

要了解有关 AWS Lambda 函数的更多信息，请参阅 AWS Lambda 文档中的[将 Lambda 函数部署为容器镜像](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-images.html)。

## 步骤 5: 添加触发器以启动 AWS Lambda 函数

设置启动报告的触发器。AWS Lambda 可以使用其他 AWS 服务作为触发器，例如 Amazon Simple Notification Service (Amazon SNS)、Amazon S3 或 Amazon EventBridge。

1. 在**触发器**部分，选择**添加触发器**。
1. 从列表中选择触发器。要按计划生成报告，请使用 Amazon EventBridge 计划。有关更多信息，请参阅 AWS Lambda 文档中的[按计划调用 Lambda 函数](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)。
1. 选择**测试**以启动函数。

## (可选) 步骤 6: 为 Amazon SES 添加角色权限

如果您想使用 Amazon SES 作为电子邮件传输，您需要设置权限。

1. 选择**配置**并选择**执行角色**。
1. 在**摘要**中，选择**权限**。
1. 选择 **{}JSON** 以打开 JSON 策略编辑器。
1. 为您要使用的 Amazon SES 资源添加权限。

以下示例提供发送电子邮件操作的资源 ARN:

```json
{
"Effect": "Allow",
"Action": [
      "ses:SendEmail",
      "ses:SendRawEmail"
            ],
"Resource": "arn:aws:ses:us-west-2:555555511111:identity/sender@example.com"
}
```

要了解有关设置角色权限的更多信息，请参阅 AWS Lambda 用户指南中的[权限](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-images.html#gettingstarted-images-permissions)。
