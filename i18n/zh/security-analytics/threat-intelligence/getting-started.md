---
layout: default
title: 入门指南
parent: 威胁情报
nav_order: 41
---

# 威胁情报入门指南

要开始使用威胁情报，您需要设置威胁情报源并设置监控器来扫描您的日志源。以下教程向您展示如何使用 OpenSearch 仪表板开始使用。或者，您可以使用 [API]({{site.url}}{{site.baseurl}}/security-analytics/threat-intelligence/api/threat-intel-api/)。

## 威胁情报视图

要访问威胁情报，请登录 OpenSearch 仪表板并选择 **Security Analytics** > **Threat Intelligence**。

在威胁情报视图中，您可以访问以下选项卡：

- **Threat intel sources**：显示所有活动和非活动威胁情报源的列表，包括默认的 IP 信誉源 [AlienVault OTX](https://otx.alienvault.com/)，它在下载 OpenSearch 时预先打包。
- **Scan configuration**：显示您的扫描配置概览，包括配置的 **Log sources**、**Scan schedule** 和 **Alert triggers**。从 **Actions** 下拉列表中，您还可以 **Stop scan**、**Edit scan configuration** 或 **Delete scan configuration**。


## 步骤 1：设置威胁情报源

要添加威胁情报源，请从威胁情报页面选择 **Add threat intel source**。将出现 **Add custom threat intelligence source** 页面。

在威胁情报源页面上，添加以下信息：

- **Name**：源的名称。
- **Description**：源的可选描述。
- **Threat intel source type**：源类型确定 `STIX2` 文件的存储位置。您可以选择以下选项之一：
  - **Remote data store location**：连接到自定义数据存储。唯一支持的类型是 `S3_SOURCE`。此设置还使您能够设置下载计划，OpenSearch 会从数据存储下载最新的 `STIX2` 文件。有关更多信息，请参阅 [S3_SOURCE 连接详情](#s3_source-连接信息)。
  - **Local file upload**：上传自定义威胁情报 IOC 文件。自定义文件无法根据计划下载，必须手动上传才能更新 IOC。有关更多信息，请参阅[本地文件上传](#本地文件上传)。
- **Types of malicious indicators**：确定从 `STIX2` 文件中提取的恶意 IOC 类型。支持以下 IOC：
  - IPv4-Address
  - IPv6-Address
  - Domains
  - File hash

输入所有相关信息后，选择 **Add threat intel source**。

### 本地文件上传

作为威胁情报源上传的本地文件必须使用以下规范：

- 以 `STIX2` 格式的 JSON 文件上传。有关 `STIX2` 文件示例，请下载[此文件]({{site.url}}{{site.baseurl}}/assets/examples/all-ioc-type-examples.json)，其中包含所有支持的 IOC 类型的示例格式。
- 小于 500 kB。


<!-- vale off -->
### S3_SOURCE 连接信息
<!-- vale on -->

使用 `S3_SOURCE` 作为远程存储时，必须提供以下连接信息：

- **IAM Role ARN**：AWS Identity and Access Management（IAM）角色的 Amazon 资源名称（ARN）。使用 AWS OpenSearch 服务时，角色 ARN 需要与 OpenSearch 域在同一账户中。有关为 AWS OpenSearch 服务添加新角色的更多信息，请参阅[添加服务 ARN](#添加-aws-opensearch-服务-arn)。
- **S3 bucket directory**：存储 `STIX2` 文件的 Amazon Simple Storage Service（Amazon S3）存储桶的名称。要访问不同 AWS 账户中的 S3 存储桶，请参阅[跨账户 S3 存储桶连接](#跨账户-s3-存储桶连接)部分了解更多详情。
- **Specify a file**：S3 存储桶中 `STIX2` 文件的对象键。
- **Region**：S3 存储桶的 AWS 区域。

您还可以设置 **Download schedule**，它确定 OpenSearch 从连接的 S3 存储桶下载更新的 `STIX2` 文件的位置。默认间隔为每天一次。仅支持每日间隔。

或者，您可以选中 **Download on demand** 选项，这会阻止自动下载存储桶中的新数据。

<!-- vale off -->
#### 添加 AWS OpenSearch 服务 ARN
<!-- vale on -->

如果您使用 AWS OpenSearch 服务，请使用自定义信任策略创建新的 ARN 角色。有关如何创建角色的说明，请参阅[为 AWS 服务创建角色](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html#roles-creatingrole-service-console)。

创建角色时，自定义以下设置：

- 添加以下自定义信任策略：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": [
          "opensearchservice.amazonaws.com"
        ]
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
      
- 在权限策略页面上，添加 `AmazonS3ReadOnlyAccess` 权限。


#### 跨账户 S3 存储桶连接

由于角色 ARN 需要与 OpenSearch 域在同一账户中，因此需要配置信任策略，允许 OpenSearch 域从同一账户的 S3 存储桶下载。

要从另一个账户中的 S3 存储桶下载，该存储桶的信任策略需要授予角色 ARN 从对象读取的权限，如以下示例所示：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/account-1-threat-intel-role"
      },
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::account-2-threat-intel-bucket/*"
    }
  ]
}
```

## 步骤 2：为您的日志源设置扫描

您可以配置威胁情报监控器来扫描您的别名和数据流。监控器会扫描从索引中新摄取的数据，并将该数据与威胁情报源中存在的任何 IOC 进行匹配。扫描适用于添加到 OpenSearch 的所有威胁情报源。默认情况下，扫描每分钟运行一次。

要添加或编辑扫描配置：

1. 从威胁情报视图中，选择 **Add scan configuration** 或 **Edit scan configuration**。
2. 选择要扫描的索引或别名。
3. 根据 IOC 类型从索引或别名中选择要扫描的**字段**。例如，如果一个别名有两个名为 `src_ip` 和 `dst_ip` 的字段包含 `ipv4` 地址，则必须将这些字段输入到监控器请求的 `ipv4-addr` 部分。
4. 确定指定索引或别名的 **Scan schedule**。默认情况下，OpenSearch 每分钟扫描一次 IOC。
5. 设置任何告警触发器和触发条件。您可以添加多个触发器：
   1. 为触发器添加名称。
   2. 选择指标类型。指标类型与 IOC 类型匹配。
   3. 为告警选择严重性。
   4. 选择是否在触发告警时发送通知。启用后，您可以自定义将通知发送到哪些渠道以及通知消息。通知消息可以使用 [Mustache 模板](https://mustache.github.io/mustache.5.html)自定义。
6. 输入设置后，选择 **Save and start monitoring**。

当发现恶意 IOC 时，OpenSearch 会创建**发现**，提供有关威胁的信息。您还可以配置触发器来创建告警，将通知发送到配置的 webhook 或端点。


## 查看告警和发现

您可以查看威胁情报监控器生成的告警和发现，以分析其安全日志中发生了哪些恶意指标。要查看告警或发现，请从威胁情报视图中选择 **View findings** 或 **View alerts**。