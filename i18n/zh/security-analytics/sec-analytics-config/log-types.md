---
layout: default
title: 支持的日志类型
parent: 设置安全分析
nav_order: 16
---


# 支持的日志类型

日志包含关于系统及其各个部分中发生的事件的原始数据。从 OpenSearch 2.11 开始，日志类型按类别分组，以帮助选择、筛选和搜索日志类型。

要导航到**日志类型**页面，请在**安全分析**导航菜单中的**检测器**下选择**日志类型**。该页面显示日志类型的名称、描述、类别，并标识它是标准 OpenSearch 定义的日志类型还是自定义日志类型。以下图像显示了**日志类型**登录页面，其中选择了"类别"列和可用于按类别筛选列表的**类别**筛选器。

<img src="{{site.url}}{{site.baseurl}}/images/Security/c-log-type.png" alt="日志类型登录页面。" width="85%">

下表显示了安全分析当前支持的用于摄取、映射和监控的日志类型。

| 类别 | 日志类型 | 描述 |
| :--- |:--- |:--- |
| 访问管理 | `Ad_ldap` | Active Directory 日志，跟踪 LDAP 查询、LDAP 服务器错误、超时事件和不安全的 LDAP 绑定。|
| 访问管理 | `Apache_access` | Apache 访问日志，记录 Apache HTTP 服务器处理的所有请求的数据。|
| 访问管理 | `Okta` | Okta 日志，记录来自一系列操作的 Okta 事件，如下载导出文件、请求应用程序访问或撤销权限。|
| 应用程序 | `GitHub` | GitHub 日志，监控由 [GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions) 创建的工作流。|
| 应用程序 | `Gworkspace` | Google Workspace 日志，监控日志条目，如管理员操作、组和组成员操作以及与登录相关的事件。|
| 应用程序 | `M365` | Microsoft 365 审计日志，收集 Microsoft 365 的一系列数据，包括来自呼叫详细信息、性能数据、SQL Server、安全事件和访问控制活动的记录。|
| 云服务 | `Azure` | Microsoft Azure 日志，监控由 Azure Cloud Services 管理的云应用程序的日志数据。|
| 云服务 | `CloudTrail` | AWS CloudTrail 日志，监控 AWS CloudTrail 账户的事件。OpenSearch 可以从 [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) (Amazon S3) 账户和 [Amazon Security Lake](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) 服务账户摄取 CloudTrail 日志数据。|
| 云服务 | `S3` | Amazon S3 日志，跟踪对 S3 存储桶的访问请求。|
| 网络活动 | `Dns` | DNS 日志，存储 DNS 活动。|
| 网络活动 | `Network` | 网络日志，记录系统网络中发生的事件，如登录尝试和应用程序事件。|
| 网络活动 | `vpcflow` | [VPC 流日志](https://docs.aws.amazon.com/prescriptive-guidance/latest/logging-monitoring-for-application-owners/vpc-flow-logs.html)，捕获有关进出虚拟私有云 (VPC) 中网络接口的 IP 流量的信息。|
| 安全 | `Waf` | Web 应用程序防火墙 (WAF) 日志（在 OpenSearch 2.11 中引入），适用于需要监控安全分析开箱即用提供的 WAF 用例的用户。WAF 的作用是监控和筛选 Web 应用程序与互联网之间的 HTTP 流量。WAF 防止常见的安全攻击，如跨站脚本 (XSS) 和 SQL 注入 (SQi)。|
| 系统活动 | `Linux` | Linux 系统日志，记录 Linux syslog 事件。|
| 系统活动 | `Windows` | Windows 日志，记录在操作系统、应用程序和其他 Windows 系统服务中发生的事件。|
| 其他 | `Email` | 记录电子邮件活动的日志。|


## 页面操作

以下列表描述了**日志类型**页面上的主要功能以及你可以执行的操作：

* 选择日志类型**名称**以打开日志类型的详细信息页面。默认显示**详细信息**选项卡。此选项卡包括日志类型的 ID。你还可以选择**检测规则**选项卡以显示与日志类型关联的所有检测规则。
* 在**操作**列中，你可以选择垃圾桶图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/alerting/trash-can-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/}) 来删除自定义日志类型（你无法删除标准 OpenSearch 定义的日志类型）。按照提示确认并安全地删除自定义日志类型。
* 选择屏幕右上角的**创建日志类型**开始创建自定义日志类型。**创建日志类型**页面将打开。继续按照以下部分中的步骤创建自定义日志类型。
* 使用**类别**和**来源**下拉菜单，你可以分别按日志类型类别或来源进行排序。

## 相关文章
[创建自定义日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/custom-log-type/)
