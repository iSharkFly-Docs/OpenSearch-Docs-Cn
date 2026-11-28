---
layout: default
title: 使用 AWS Lambda 调度报告
nav_order: 30
parent: 使用 CLI 生成报告
grand_parent: 报告
redirect_from:
  - /dashboards/reporting-cli/rep-cli-lambda/
---

# 使用 AWS Lambda 调度报告

你可以将 AWS Lambda 与 Reporting CLI 工具一起使用，指定一个 AWS Lambda 函数来触发报告生成。

这需要你使用 AMD64 系统和 Docker。

### 先决条件

要将 Reporting CLI 与 AWS Lambda 一起使用，你需要执行以下准备步骤。

- 获取 AWS 账户。有关说明，请参阅 AWS Account Management 参考指南中的[创建 AWS 账户](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)。
- 设置 Amazon Elastic Container Registry（ECR）。有关说明，请参阅[使用 AWS 管理控制台开始使用 Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-console.html)。

## 步骤 1：使用 Dockerfile 创建容器镜像

你需要通过运行 Dockerfile 来组装容器镜像。运行 Dockerfile 时，它会下载使用 Reporting CLI 所需的 OpenSearch 工件。要了解更多关于 Dockerfile 的信息，请参阅 [Dockerfile 参考](https://docs.docker.com/engine/reference/builder/)。

将以下示例配置复制到 Dockerfile 中：

```dockerfile
# 定义函数目录
ARG FUNCTION_DIR="/function"

# docker 容器的基础镜像
FROM node:lts-slim as build-image

# 在此构建阶段包含全局参数
ARG FUNCTION_DIR

# AWS Lambda 运行时依赖项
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

# 复制函数代码
WORKDIR ${FUNCTION_DIR}
RUN npm install @opensearch-project/reporting-cli && npm install aws-lambda-ric

# 构建阶段 2：将构建阶段 1 的文件复制到阶段 2。安装 chrome，然后删除 chrome 以保留依赖项。
FROM node:lts-slim
# 在此构建阶段包含全局参数
ARG FUNCTION_DIR
# 将工作目录设置为函数根目录
WORKDIR ${FUNCTION_DIR}
# 复制构建镜像依赖项
COPY --from=build-image ${FUNCTION_DIR} ${FUNCTION_DIR}

# 安装最新的 chrome dev 包和字体以支持主要字符集（中文、日文、阿拉伯文、希伯来文、泰文等）
# 注意：这会安装必要的库，使 Puppeteer 安装的捆绑版本 Chromium 能够工作。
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

接下来，在包含 Dockerfile 的同一目录中运行以下构建命令：

```
docker build -t opensearch-reporting-cli .
```

## 步骤 2：使用 Amazon ECR 创建私有仓库

你需要按照说明创建镜像仓库，请参阅[使用 AWS 管理控制台开始使用 Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-console.html)。

将你的仓库命名为 `opensearch-reporting-cli`。

除了 Amazon ECR 说明外，你还需要进行一些调整，以便 Reporting CLI 能够正常运行，如本过程后续步骤中所述。

## 步骤 3：将镜像推送到私有仓库

你需要从 AWS ECR 控制台获取几个命令，在 Dockerfile 目录中运行。

1. 创建仓库后，从 **Private repositories** 中选择它。
1. 选择 **view push commands**。
1. 在 Dockerfile 目录中按顺序复制并运行 **Push commands for opensearch-reporting-cli** 中显示的每个命令。

有关 Docker 推送命令的更多详细信息，请参阅 Amazon ECR 用户指南中的[推送 Docker 镜像](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)。

## 步骤 4：使用容器镜像创建 Lambda 函数

现在你已经为 Reporting CLI 创建了容器镜像，你需要创建一个定义为容器镜像的函数。

1. 打开 AWS Lambda 控制台并选择 [Functions](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions)。
1. 选择 **Create function**，然后选择 **Container image** 并为函数填写名称。
1. 在 **Container image URI** 中，选择 **Browse images** 并为镜像仓库选择 `opensearch-reporting-cli`。
1. 在 **Images** 中选择镜像，然后选择 **Select image**。
1. 在 **Architecture** 中，选择 **x86_64**。
1. 选择 **Create function**。
1. 转到 **Lambda** > **functions** 并选择你创建的函数。
1. 选择 **Configuration > General configuration > Edit timeout** 并将 lambda 中的超时设置为 5 分钟，以允许 Reporting CLI 生成报告。
1. 将 **Ephemeral storage** 设置更改为至少 1024MB。默认设置不足以支持报告生成。

1. 接下来，通过提供 JSON 格式的值或提供 AWS Lambda 环境变量来测试函数。

- 如果函数包含固定值（如电子邮件地址），则不需要 JSON 文件。你可以在 AWS Lambda 中指定环境变量。
- 如果函数采用变量键值对，则需要在 JSON 中使用与命令选项相同的命名约定指定值，例如 `--credentials` 选项需要用户名和密码。
{: .note }

 以下示例显示了为发件人和收件人电子邮件地址提供的固定值：

```json
{
  "url": "https://playground.opensearch.org/app/dashboards#/view/084aed50-6f48-11ed-a3d5-1ddbf0afc873",
  "transport": "ses",
  "from": "sender@amazon.com", 
  "to": "recipient@amazon.com", 
  "subject": "Test lambda docker image"
}
```

要了解更多关于 AWS Lambda 函数的信息，请参阅 AWS Lambda 文档中的[将 Lambda 函数部署为容器镜像](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-images.html)。

## 步骤 5：添加触发器以启动 AWS Lambda 函数

设置触发器以开始运行报告。AWS Lambda 可以使用任何 AWS 服务作为触发器，例如 SNS、S3 或 AWS CloudWatch EventBridge。

1. 在 **Triggers** 部分，选择 **Add trigger**。
1. 从列表中选择触发器。例如，你可以设置 AWS CloudWatch Event。要了解更多关于你可以调度的 Amazon ECR 事件的信息，请参阅 [Amazon ECR 的示例事件](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ecr-eventbridge.html#ecr-eventbridge-bus)。
1. 选择 **Test** 以启动函数。

## （可选）步骤 6：为 Amazon SES 添加角色权限

如果你想使用 Amazon SES 进行电子邮件传输，你需要设置权限。

1. 选择 **Configuration** 并选择 **Execution role**。
1. 在 **Summary** 中，选择 **Permissions**。
1. 选择 **{}JSON** 以打开 JSON 策略编辑器。
1. 为你想要使用的 Amazon SES 资源添加权限。

以下示例提供了发送电子邮件操作的资源 ARN：

```json
{
"Effect": "Allow",
"Action": [
      "ses:SendEmail",
      "ses:SendRawEmail"
            ],
"Resource": "arn:aws:ses:us-west-2:555555511111:identity/username@amazon.com"
}
```

要了解更多关于设置角色权限的信息，请参阅 AWS Lambda 用户指南中的[权限](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-images.html#gettingstarted-images-permissions)。
