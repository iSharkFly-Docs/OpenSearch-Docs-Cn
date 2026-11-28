---
layout: default
title: 配置登录选项
parent: 配置
nav_order: 35
---

# 为多种身份验证选项配置 Dashboards 登录

你可以配置 OpenSearch Dashboards 的登录窗口，以在登录时提供单一的用户身份验证选项或多个选项。目前，Dashboards 支持基本身份验证、OpenID Connect 和 SAML 作为多个选项。

## 配置多种身份验证选项的一般步骤

在为多种身份验证选项配置登录窗口之前，请考虑以下步骤顺序。

1. 决定在登录时提供哪些类型的身份验证。
1. 配置每种身份验证类型，包括身份提供者（IdP）的身份验证域以及为每种类型提供 OpenSearch Dashboards 登录访问权限的基本设置。有关 OpenID Connect 后端配置，请参阅 [OpenID Connect]({{site.url}}{{site.baseurl}}/security/authentication-backends/openid-connect/)。有关 SAML 后端配置，请参阅 [SAML]({{site.url}}{{site.baseurl}}/security/authentication-backends/saml/)。
1. 在 `opensearch_dashboards.yml` 文件中添加、启用和配置多选项身份验证设置。

## 启用多种身份验证选项

默认情况下，Dashboards 提供基本身份验证进行登录。要启用多种身份验证选项，请首先将 `opensearch_security.auth.multiple_auth_enabled` 添加到 `opensearch_dashboards.yml` 文件中并将其设置为 `true`。

要将多种身份验证类型指定为登录时的选项，请将 `opensearch_security.auth.type` 设置添加到 `opensearch_dashboards.yml` 文件中，并输入多个类型作为值。当向设置添加多个身份验证类型时，Dashboards 登录窗口会识别多种类型并进行调整以适应登录选项。

在设置 Dashboards 以提供多种身份验证选项时，始终需要将基本身份验证作为设置的值之一。
{: .note }

当只需要一种身份验证类型时，向设置添加单个值。

```yml
opensearch_security.auth.type: "openid"
```

对于多种身份验证选项，将值作为以逗号分隔的数组添加到设置中。请注意，Dashboards 目前支持基本身份验证、OpenID Connect 和 SAML 的组合作为有效的值集。在设置中，这些值表示为 `"basicauth"`、`"openid"` 和 `"saml"`。

```yml
opensearch_security.auth.type: ["basicauth","openid"]
opensearch_security.auth.multiple_auth_enabled: true
```

```yml
opensearch_security.auth.type: ["basicauth","saml"]
opensearch_security.auth.multiple_auth_enabled: true
```

```yml
opensearch_security.auth.type: ["basicauth","saml","openid"]
opensearch_security.auth.multiple_auth_enabled: true
```

当 `opensearch_security.auth.type` 设置包含 `basicauth` 和另一种身份验证类型时，登录窗口如以下示例所示。

<img src="{{site.url}}{{site.baseurl}}/images/Security/OneOptionWithoutLogo.png" alt="登录窗口中的基本身份验证和另一种类型" width="350">

指定所有三种有效身份验证类型时，登录窗口如以下示例所示。

<img src="{{site.url}}{{site.baseurl}}/images/Security/TwoOptionWithoutLogo.png" alt="登录窗口中指定的所有三种身份验证类型" width="350">

## 自定义登录环境

除了每种身份验证类型的基本登录设置外，你还可以在 `opensearch_dashboards.yml` 文件中配置其他设置来自定义登录窗口，使其清楚地表示可用的选项。例如，你可以用 IdP 的名称和图标替换登录按钮上的标签。请参阅以下设置和描述。

<img src="{{site.url}}{{site.baseurl}}/images/Security/TwoOptionWithLogo.png" alt="带有一些自定义的多选项登录窗口" width="350">

### 基本身份验证设置

这些设置允许你自定义基本用户名和密码登录按钮。

设置 | 描述
:--- | :--- |:--- |:--- |
`opensearch_security.ui.basicauth.login.brandimage` | 登录按钮标志。支持的文件类型是 SVG、PNG 和 GIF。
`opensearch_security.ui.basicauth.login.showbrandimage` | 确定是否显示登录按钮的标志。默认为 `true`。

### OpenID Connect 身份验证设置

这些设置允许你自定义与 OpenID Connect 身份验证关联的登录按钮。有关使用 OpenID Connect 作为单一登录选项所需的基本设置，请参阅 [OpenSearch Dashboards 单点登录]({{site.url}}{{site.baseurl}}/security/authentication-backends/openid-connect/#opensearch-dashboards-single-sign-on)。

设置 | 描述
:--- | :--- |:--- |:--- |
`opensearch_security.ui.openid.login.buttonname` | 登录按钮的显示名称。默认为"Log in with single sign-on"。
`opensearch_security.ui.openid.login.brandimage` | 登录按钮标志。支持的文件类型是 SVG、PNG 和 GIF。
`opensearch_security.ui.openid.login.showbrandimage` | 确定是否显示登录按钮的标志。默认为 `false`。

### SAML 身份验证设置

这些设置允许你自定义与 SAML 身份验证关联的登录按钮。有关使用 SAML 作为登录选项所需的基本设置，请参阅 [OpenSearch Dashboards 配置]({{site.url}}{{site.baseurl}}/security/authentication-backends/saml/#opensearch-dashboards-configuration)。

设置 | 描述
:--- | :--- |:--- |:--- |
`opensearch_security.ui.saml.login.buttonname` | 登录按钮的显示名称。默认为"Log in with single sign-on"。
`opensearch_security.ui.saml.login.brandimage` | 登录按钮标志。支持的文件类型是 SVG、PNG 和 GIF。
`opensearch_security.ui.saml.login.showbrandimage` | 确定是否显示登录按钮的标志。默认为 `false`。

## 示例设置
以下示例显示了当 `opensearch_dashboards.yml` 文件配置为在登录时使用两种身份验证类型时的基本设置。

```yml
# 下面的几个设置是所有 `opensearch_dashboards.yml` 配置的典型设置。#
server.host: 0.0.0.0
server.port: 5601
opensearch.hosts: ["https://localhost:9200"]
opensearch.ssl.verificationMode: none
opensearch.username: <preferred username>
opensearch.password: <preferred password>
opensearch.requestHeadersAllowlist: ["securitytenant","Authorization"]
opensearch_security.multitenancy.enabled: true
opensearch_security.multitenancy.tenants.preferred: ["Private", "Global"]
opensearch_security.readonly_mode.roles: ["<role_for_read_only>"]

# 在登录窗口中启用多选项身份验证的设置 #
opensearch_security.auth.multiple_auth_enabled: true
opensearch_security.auth.type: ["basicauth","openid"]

# 基本身份验证自定义 #
opensearch_security.ui.basicauth.login.brandimage: <path/to/OSlogo.png>
opensearch_security.ui.basicauth.login.showbrandimage: true

# OIDC 身份验证自定义和启动设置 #
opensearch_security.ui.openid.login.buttonname: Log in with <IdP name or other> 
opensearch_security.ui.openid.login.brandimage: <path/to/brand-logo.png>
opensearch_security.ui.openid.login.showbrandimage: true

opensearch_security.openid.base_redirect_url: <"OIDC redirect URL">
opensearch_security.openid.verify_hostnames: false
opensearch_security.openid.refresh_tokens: false
opensearch_security.openid.logout_url: <"OIDC logout URL">

opensearch_security.openid.connect_url: <"OIDC connect URL">
opensearch_security.openid.client_id: <Client ID>
opensearch_security.openid.client_secret: <Client secret>
```
