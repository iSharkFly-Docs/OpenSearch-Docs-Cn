---
layout: default
title: 在 Amazon OpenSearch Service 中收集 UBI 格式的数据
parent: 用户行为洞察
grand_parent: 优化搜索质量
has_children: false
nav_order: 30
---


# 在 Amazon OpenSearch Service 中收集 UBI 格式的数据

本教程向您展示如何在使用 Amazon OpenSearch Service 时以用户行为洞察（UBI）格式收集查询和事件。

原生 UBI 插件仅在开源 OpenSearch 发行版中可用，不是 Amazon OpenSearch Service 的一部分。如果您正在使用 OpenSearch Service 并希望实现 UBI 风格的数据收集，本教程演示了一种替代方法来实现这一点。
{: .important}

完成本教程后，您将能够使用 `curl` 命令行工具将经过身份验证的查询和事件同时发送到 Amazon Simple Storage Service（Amazon S3）进行长期存储和 OpenSearch 进行实时处理。

本教程假设以下条件：

1. 您正在使用 Amazon OpenSearch Service。
2. 您没有使用 OpenSearch 的 UBI 插件。UBI 插件仅在开源版 OpenSearch 中可用，不包含在 Amazon OpenSearch Service 中。
3. 您正在使用 [Amazon OpenSearch Ingestion](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)（OpenSearch Data Prepper 的托管版本）将 UBI 数据写入 OpenSearch。
4. 您已经按照[教程：使用 Amazon OpenSearch Ingestion 将数据摄取到域](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/osis-get-started.html)中的说明配置了 OpenSearch Ingestion 和您的托管集群之间的权限，特别是*必需权限*步骤。

## 步骤 1：为 UBI 设置 OpenSearch 索引

按照以下步骤创建 UBI 数据所需的索引：

1. 登录到 Amazon OpenSearch Service 中的 OpenSearch Dashboards。
1. 在主菜单上，选择**管理 > 开发工具**以打开**开发工具**控制台。
1. 创建两个新索引：`ubi_events` 和 `ubi_queries`。

    1. 首先，开始为 `ubi_events` 索引创建映射：

        ```json
        PUT /ubi_events
        {
          "mappings": 
        }
        ```

        此时会出现语法警告。这是预期的；您接下来将输入映射。

        打开 [events-mapping.json](https://github.com/opensearch-project/user-behavior-insights/blob/main/src/main/resources/events-mapping.json) 文件，复制其内容，并将其粘贴到 `"mappings":` 行之后：

        ```json
        PUT ubi_events
        {
          "mappings": {
            "properties": {
              "application": {
                "type": "keyword",
                "ignore_above": 256
              },
              "action_name": {
                "type": "keyword",
                "ignore_above": 100
              },
              ...
            }
          }
        }
        ```

        运行命令并验证其成功。

    1. 接下来，以类似方式创建 `ubi_queries` 索引。设置映射：

        ```json
        PUT ubi_queries
        {
          "mappings": 
        }
        ```

        打开 [queries-mapping.json](https://github.com/opensearch-project/user-behavior-insights/blob/main/src/main/resources/queries-mapping.json?utm_source=chatgpt.com) 文件，复制其内容，并将其粘贴到 `"mappings":` 行之后。运行命令并验证其成功。

## 步骤 2：设置 Amazon S3 存储

对于 UBI 数据的长期存储，请使用 Amazon S3。

在继续之前，创建一个存储查询和事件数据的 S3 存储桶。您可以在 AWS 管理控制台中执行此操作。记下存储桶名称和创建它的 AWS 区域；您将需要此信息用于以下步骤。

## 步骤 3：设置查询和事件摄取管道

按照以下步骤设置查询和事件摄取管道。

### 必需权限

要完成本教程，您的用户或角色必须附加具有以下最低权限的基于身份的策略。这些权限允许您创建管道角色并附加策略（`iam:Create*` 和 `iam:Attach*`）、创建或修改域（`es:*`）以及使用管道（`osis:*`）：

```json
{
   "Version":"2012-10-17",
   "Statement":[
      {
         "Effect":"Allow",
         "Resource":"*",
         "Action":[
            "osis:*",
            "iam:Create*",
            "iam:Attach*",
            "es:*"
         ]
      },
      {
         "Resource":[
            "arn:aws:iam::111122223333:role/OpenSearchIngestion-PipelineRole"
         ],
         "Effect":"Allow",
         "Action":[
            "iam:CreateRole",
            "iam:AttachRolePolicy",
            "iam:PassRole"
         ]
      }
   ]
}
```
{% include copy.html %}

您的 `DataPrepperOpenSearchRole` 必须具有类似于以下的权限：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "es:ESHttpPost",
                "es:ESHttpPut",
                "es:ESHttpGet",
                "es:ESHttpHead"
            ],
            "Resource": "arn:aws:es:*:<YOUR_AWS_ACCOUNT_NUMBER>:*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::<YOUR-BUCKET>/*"
        }
    ]
}
```
{% include copy.html %}

### 步骤 3(a)：创建查询管道

按照以下步骤为 UBI 查询数据创建管道：

1. 在 Amazon OpenSearch Service 控制台中，从左侧导航窗格选择**管道**。
1. 选择**创建管道**。
1. 选择**空白**管道，然后选择**选择蓝图**。
1. 配置管道以使用 **HTTP** 源插件，该插件接受 JSON 数组格式的 UBI 查询数据。将 OpenSearch Service 域设置为接收器，将所有数据定向到 `ubi_queries` 索引。此外，以 `.ndjson` 格式将所有事件记录到 S3 存储桶。
1. 在**源**菜单中，选择 **HTTP**。对于**路径**，输入 `/ubi/queries`。
1. 对于**源网络选项**，选择**公共访问**以允许从您的应用程序发布数据。
1. 选择**下一步**。
1. 在**处理器**屏幕上选择**下一步**跳过中间**处理器**步骤。
1. 配置第一个接收器：
   * 在**OpenSearch 资源类型**中，选择**托管集群**。
   * 选择您之前创建的 OpenSearch Service 域。
   * 在**索引名称**中，输入 `ubi_queries`。确保此索引存在并具有所需的 UBI 模式。
1. 配置第二个接收器：
    * 选择**添加接收器**。
    * 选择 **Amazon S3**。
    * 输入您之前创建的存储桶名称和 AWS 区域。
    * 在**事件收集超时**中，输入 `60s` 以快速观察数据流。
    * 选择 **NDJSON** 作为格式。
1. 选择**下一步**。
1. 将管道命名为 `ubi-queries-pipeline` 并保留容量设置的默认值。
1. 选择**下一步**，然后选择**创建管道**。

### 步骤 3(b)：测试查询管道

当管道状态为 `Active` 时，您可以开始向其摄取数据。您必须使用 [AWS 签名版本 4](https://docs.aws.amazon.com/general/latest/gr/signature-version-4.html) 签署所有到管道的 HTTP 请求。使用 HTTP 工具（如 [Postman](https://www.getpostman.com/) 或 [`awscurl`](https://github.com/okigan/awscurl)）向管道发送一些数据。与直接将数据索引到域一样，将数据摄取到管道始终需要 AWS Identity and Access Management (IAM) 角色或 [IAM 访问密钥和密钥](https://docs.aws.amazon.com/powershell/latest/userguide/pstools-appendix-sign-up.html)。

要测试管道，请使用以下步骤：

1. 从**管道设置**页面检索摄取 URL，如下图所示。

    ![管道设置]({{site.url}}{{site.baseurl}}/images/ubi/opensearch-ingestion-pipeline.png "管道设置")

1. 将 UBI 查询发布到摄取管道。以下是使用 [`awscurl`](https://github.com/okigan/awscurl) 发布查询的示例：

    ```bash
    awscurl --service osis --region us-east-1 \
        -X POST \
        -H "Content-Type: application/json" \
        -d '[{
        "query_response_id": "117d75fb-ea76-41dc-9d1d-1d7bba548bd8",
        "user_query": "laptop",
        "query_id": "d194b734-70a4-41dc-b103-b26a56a277b5",
        "application": "Chorus",
        "query_response_hit_ids": [
          "B076YX2LML",
          "B07S3T59VP",
          "B075ZGJSL1",
          "B07FMGGRGG",
          "B07KN5JP3H",
          "B07FM8BNBC",
          "B007OYLNGA",
          "B07P75NDMB",
          "B004HJ1ZB8",
          "B01M69KU15",
          "B072ZW6NBL",
          "B07R7NL612",
          "B083GH3L2N",
          "B06XNQDR8J",
          "B07ZQJQ4HV",
          "B07YZHH5WY",
          "B07F822FND",
          "B004XAVT8K",
          "B07F5JN761",
          "B087RNZT41"
        ],
        "query_attributes": {},
        "client_id": "CLIENT-9a9968ac-664b-42d7-9a9e-96f412b5ab49",
        "timestamp": "2025-01-23T13:18:22.274+0000"
      }]' \
    https://ubi-queries-pipeline-il3g3pwe4ve4nov4bwhnzlrm4q.us-east-1.osis.amazonaws.com/ubi/queries
    ```
    {% include copy.html %}

    您应该收到 `200 OK` 响应。

1. 使用开发工具控制台查询您发布的事件数据。请注意，数据流经 OpenSearch Ingestion 进入 `ubi_queries` 索引可能需要一些时间：

    ```json
    GET /ubi_queries/_search
    {
      "query": {
        "match_all": {}
      },
      "sort": [
        { "timestamp": { "order": "desc" } }
      ]
    }
    ```
    {% include copy-curl.html %}

    如果您希望新写入的数据立即出现，请运行以下请求：

    ```json
    POST /ubi_queries/_refresh
    ```
    {% include copy-curl.html %}

### 步骤 3(c)：创建事件管道

重复[步骤 3(a)](#步骤-3a创建查询管道) 为 UBI 事件数据设置管道。使用下表将特定于查询的值替换为其事件等效项。

| 设置                     | 查询管道               | 事件管道               |
|--------------------------|------------------------|------------------------|
| 路径                     | `/ubi/queries`         | `/ubi/events`          |
| 索引名称                 | `ubi_queries`          | `ubi_events`           |
| 管道名称                 | `ubi-queries-pipeline` | `ubi-events-pipeline`  |
| S3 路径前缀模式          | `ubi_queries/`         | `ubi_events/`          |
| 开发工具搜索             | `GET ubi_queries/_search` | `GET ubi_events/_search` |
| 刷新命令                 | `POST ubi_queries/_refresh` | `POST ubi_events/_refresh` |

### 步骤 3(d)：测试事件管道

按照[步骤 3(b)](#步骤-3b测试查询管道) 测试事件管道。以下是使用 [`awscurl`](https://github.com/okigan/awscurl) 发布查询的示例：

```bash
awscurl --service osis --region us-east-1 \
    -X POST \
    -H "Content-Type: application/json" \
    -d '[
  {
    "action_name": "product_hover",
    "client_id": "CLIENT-9a9968ac-664b-42d7-9a9e-96f412b5ab49",
    "query_id": "d194b734-70a4-41dc-b103-b26a56a277b5",
    "page_id": "/",
    "message_type": "INFO",
    "message": "Integral 2GB SD Card memory card (undefined)",
    "timestamp": 1724944081669,
    "event_attributes": {
      "object": {
        "object_id_field": "product",
        "object_id": "1625640",
        "description": "Integral 2GB SD Card memory card",
        "object_detail": null
      }
    }
  }
]
' \
https://ubi-events-pipeline-il3g3pwe4ve4nov4bwhnzlrm4q.us-east-1.osis.amazonaws.com/ubi/events
```
{% include copy.html %}

现在您已准备好开始为您的应用程序收集 UBI 数据了。
