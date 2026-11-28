---
title: 配置
---

# 安全配置

该插件包含演示证书，以便你可以快速启动和运行。要在生产环境中使用 OpenSearch，你必须手动配置它：

1. [替换演示证书](/install-and-configure/install-opensearch/docker#configuring-basic-security-settings)。
1. [重新配置 `opensearch.yml` 以使用你的证书](/security/configuration/tls)。
1. [重新配置 `config.yml` 以使用你的身份验证后端](/security/configuration/configuration)（如果你不打算使用内部用户数据库）。
1. [修改配置 YAML 文件](/security/configuration/yaml)。
1. 如果你计划使用内部用户数据库，请[在 `opensearch.yml` 中设置密码策略](/security/configuration/yaml#opensearchyml)。
1. [使用 `securityadmin` 脚本应用更改](/security/configuration/security-admin)。
1. 启动 OpenSearch。
1. [添加用户、角色、角色映射和租户](/security/access-control/)。

如果你不想使用该插件，请参阅[禁用安全](/security/configuration/disable)。

::: info NOTE
Security 插件有几个默认用户、角色、操作组、权限以及 OpenSearch Dashboards 的设置，这些设置在名称中使用 kibana。我们将在未来的版本中更改这些名称。
:::

::: info NOTE
有关 `opensearch.yml` Security 插件设置的完整列表，请参阅[安全设置](/install-and-configure/configuring-opensearch/security-settings)。
:::
