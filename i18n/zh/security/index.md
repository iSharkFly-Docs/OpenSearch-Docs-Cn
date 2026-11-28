---
layout: default
title: 关于安全
nav_order: 1
has_children: false
has_toc: false
nav_exclude: true
permalink: /security/
redirect_from:
  - /security-plugin/
  - /security-plugin/index/
  - /security/index/
---

# 关于 OpenSearch 中的安全

OpenSearch 中的安全性围绕四个主要功能构建，这些功能协同工作以保护集群中的数据并跟踪活动。这些功能分别是：

* 加密。
* 身份验证。
* 访问控制。
* 审计日志和合规性。

这些功能结合使用，通过将敏感数据置于多层防御之后，并在 OpenSearch 数据结构的不同级别授予或限制对数据的访问，从而提供有效的保护。大多数实施使用这些功能的选项组合来满足特定的安全需求。

## 功能概览

以下主题提供了定义 OpenSearch 安全性的功能的一般描述。

### 加密

加密通常涉及静态数据和传输中数据的保护。OpenSearch Security 负责管理传输中的加密。

在传输过程中，Security 对进出集群以及集群内部移动的数据进行加密。OpenSearch 使用 TLS 协议，涵盖客户端到节点加密（REST 层）和节点到节点加密（传输层）。这种传输中加密的组合有助于确保对 OpenSearch 的请求和不同节点之间的数据移动都不会被篡改。

你可以在[配置 TLS 证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/)部分找到有关配置 TLS 的更多信息。

另一方面，静态加密保护存储在集群中的数据，包括索引、日志、交换文件、自动快照以及应用程序目录中的所有数据。这种类型的加密由每个 OpenSearch 节点上的操作系统管理。有关启用静态加密的信息，请参阅[静态加密]({{site.url}}{{site.baseurl}}/troubleshoot/index/#encryption-at-rest)。

### 身份验证

身份验证用于验证用户身份，通过对照后端配置验证最终用户的凭据来工作。这些凭据可以是简单的名称和密码、JSON Web Token 或 TLS 证书。一旦身份验证域从用户请求中提取了这些凭据，它就可以对照身份验证后端检查其有效性。

用于验证的后端可以是 OpenSearch 的内置内部用户数据库——用于存储用户和角色配置以及哈希密码——或者是广泛的行业标准身份识别协议之一，如 LDAP、Active Directory、SAML 或 OpenID Connect。一种常见的做法是将多种身份验证方法链接在一起，以创建更强大的防御机制来防止未经授权的访问。例如，这可能涉及 HTTP 基本身份验证，然后是指定 LDAP 协议的后端配置。请参阅[配置安全后端]({{site.url}}{{site.baseurl}}/security/configuration/configuration/)部分，了解有关设置后端的更多信息。

### 访问控制

访问控制（或授权）通常涉及有选择地向用户分配权限，允许他们执行特定任务，例如清除特定索引的缓存或获取集群快照。但是，OpenSearch 不是直接将单个权限分配给用户，而是将这些权限分配给角色，然后将角色映射到用户。有关设置这些关系的更多信息，请参阅[用户和角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/)。因此，角色定义了用户可以执行的操作，包括他们可以读取的数据、可以修改的集群设置、可以写入的索引等。角色可在多个用户之间重用，用户可以拥有多个角色。

OpenSearch 中访问控制的另一个显著特点是能够通过增加粒度级别来分配用户访问权限。细粒度访问控制（FGAC）意味着角色不仅可以在集群级别控制用户权限，还可以在索引级别、文档级别甚至字段级别控制。例如，角色可以为用户提供对某些集群级权限的访问，但同时阻止用户访问特定的索引组。同样，该角色可以授予对某些类型文档的访问权限，但不能访问其他类型的文档，甚至可以包括对文档中特定字段的访问权限，但排除对其他敏感字段的访问。字段掩码进一步扩展了 FGAC，提供了掩盖某些类型数据的选项，例如电子邮件列表，这些数据仍然可以聚合但不能让角色查看。

要了解有关此功能的更多信息，请参阅安全文档中的[访问控制]({{site.url}}{{site.baseurl}}/security/access-control/index/)部分。

### 审计日志和合规性

最后，审计日志和合规性是指允许跟踪和分析集群内活动的机制。这在数据泄露（未经授权的访问）之后或数据遭受意外暴露时非常重要，例如数据被放置在不安全的位置时可能发生的情况。然而，审计日志同样可以成为评估集群过度负载或调查特定任务趋势的有价值工具。此功能允许你查看集群中任何地方的更改，并跟踪所有类型的访问模式和 API 请求，无论是有效还是无效。

OpenSearch 存档日志的方式可以在多个详细级别进行配置，并且有多种选项可以存储这些日志。合规性功能还确保在需要合规性审计时所有数据都可用。在这种情况下，可以自动化日志记录以专注于与这些合规性要求特别相关的数据。

请参阅安全文档中的[审计日志]({{site.url}}{{site.baseurl}}/security/audit-logs/index/)部分，了解有关此功能的更多信息。

## 其他功能

OpenSearch 包含其他补充安全基础设施的功能。

### 仪表板多租户

其中一个功能是 OpenSearch Dashboards 多租户。租户是包含可视化、索引模式和其他 Dashboards 对象的工作空间。多租户允许在 Dashboards 用户之间共享租户，并利用 OpenSearch 角色来管理对租户的访问并安全地将其提供给其他人。
有关创建租户的更多信息，请参阅 [OpenSearch Dashboards 多租户]({{site.url}}{{site.baseurl}}/security/multi-tenancy/tenant-index/)。

### 跨集群搜索

另一个值得注意的功能是跨集群搜索。此功能使用户能够从一个集群中的节点跨其他已设置为协调此类搜索的集群执行搜索。与其他功能一样，跨集群搜索由 OpenSearch 访问控制基础设施支持，该基础设施定义了用户使用此功能的权限。
要了解更多信息，请参阅[跨集群搜索]({{site.url}}{{site.baseurl}}/security/access-control/cross-cluster-search/)。

## 后续步骤

要开始使用，请参阅[安全配置]({{site.url}}{{site.baseurl}}/security/configuration/index/)部分中的配置概述，该部分提供了在 OpenSearch 实施中设置安全性的基本步骤，并包含指向根据你的业务需求自定义安全性的信息的链接。
