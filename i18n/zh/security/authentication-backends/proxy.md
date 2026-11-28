---
layout: default
title: 基于代理的身份验证
parent: 身份验证后端
nav_order: 65
redirect_from:
 - /security-plugin/configuration/proxy/
---

# 基于代理的身份验证

如果你已经有单点登录（SSO）解决方案，你可能希望将其用作身份验证后端。

大多数解决方案作为 OpenSearch 和 Security 插件前面的代理工作。如果代理身份验证成功，代理会在 HTTP 头字段中添加（已验证的）用户名及其（已验证的）角色。这些字段的名称取决于你拥有的 SSO 解决方案。

Security 插件然后从请求中提取这些 HTTP 头字段并使用这些值来确定用户的权限。


## 启用代理检测

要为 OpenSearch 启用代理检测，请在 `config.yml` 的 `xff` 部分进行配置：

```yml
---
_meta:
  type: "config"
  config_version: 2

config:
  dynamic:
    http:
      anonymous_auth_enabled: false
      xff:
        enabled: true
        internalProxies: '192\.168\.0\.10|192\.168\.0\.11'
        remoteIpHeader: 'x-forwarded-for'
```

你可以配置以下设置：

名称 | 描述
:--- | :---
`enabled` | 启用或禁用代理支持。默认为 false。
`internalProxies` | 包含所有受信任代理 IP 地址的正则表达式。模式 `.*` 信任所有内部代理。
`remoteIpHeader` | 包含主机名链的 HTTP 头字段名称。默认为 `x-forwarded-for`。

为了确定请求是否来自受信任的内部代理，Security 插件将 HTTP 请求的远程地址与配置的内部代理列表进行比较。如果远程地址不在列表中，插件将请求视为客户端请求。


## 启用代理身份验证

在 `proxy` HTTP 身份验证器部分配置携带已验证用户名和角色的 HTTP 头字段名称：

```yml
proxy_auth_domain:
  http_enabled: true
  transport_enabled: true
  order: 0
  http_authenticator:
    type: proxy
    challenge: false
    config:
      user_header: "x-proxy-user"
      roles_header: "x-proxy-roles"
  authentication_backend:
    type: noop
```

名称 | 描述
:--- | :---
`user_header` | 包含已验证用户名的 HTTP 头字段。默认为 `x-proxy-user`。
`roles_header` | 包含以逗号分隔的已验证角色名称列表的 HTTP 头字段。Security 插件使用此头字段中找到的角色作为后端角色。默认为 `x-proxy-roles`。
`roles_separator` | 角色的分隔符。默认为 `,`。


## 启用扩展代理身份验证

Security 插件有一个扩展版本的 `proxy` 类型，允许你传递额外的用户属性以与文档级安全性一起使用。除了 `type: extended-proxy` 和 `attr_header_prefix` 之外，配置相同：

```yml
proxy_auth_domain:
  http_enabled: true
  transport_enabled: true
  order: 0
  http_authenticator:
    type: extended-proxy
    challenge: false
    config:
      user_header: "x-proxy-user"
      roles_header: "x-proxy-roles"
      attr_header_prefix: "x-proxy-ext-"
  authentication_backend:
    type: noop
```

名称 | 描述
:--- | :---
`attr_header_prefix` | 代理用于提供用户属性的头前缀。例如，如果代理提供 `x-proxy-ext-namespace: my-namespace`，则在文档级安全查询中使用 `${attr.proxy.namespace}`。


## 示例

以下示例在三节点 OpenSearch 集群前面使用 nginx 代理。为简单起见，我们为 `x-proxy-user` 和 `x-proxy-roles` 使用硬编码值。在实际示例中，你会动态设置这些头。该示例还包含一个用于扩展代理的注释头。

```
events {
  worker_connections  1024;
}

http {

  upstream opensearch {
    server node1.example.com:9200;
    server node2.example.com:9200;
    server node3.example.com:9200;
    keepalive 15;
  }

  server {
    listen       8090;
    server_name  nginx.example.com;

    location / {
      proxy_pass https://opensearch;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header x-proxy-user test;
      proxy_set_header x-proxy-roles test;
      #proxy_set_header x-proxy-ext-namespace my-namespace;
    }
  }

}
```

相应的最小 `config.yml` 如下所示：

```yml
---
_meta:
  type: "config"
  config_version: 2

config:
  dynamic:
    http:
      xff:
        enabled: true
        internalProxies: '172.16.0.203' # nginx 代理
    authc:
      proxy_auth_domain:
        http_enabled: true
        transport_enabled: true
        order: 0
        http_authenticator:
          type: proxy
          #type: extended-proxy
          challenge: false
          config:
            user_header: "x-proxy-user"
            roles_header: "x-proxy-roles"
            #attr_header_prefix: "x-proxy-ext-"
        authentication_backend:
          type: noop
```

重要的部分是启用 `X-Forwarded-For (XFF)` 解析并正确设置内部代理的 IP：

```yml
enabled: true
internalProxies: '172.16.0.203' # nginx 代理
```

在这种情况下，`nginx.example.com` 运行在 `172.16.0.203` 上，因此将此 IP 添加到内部代理列表中。请确保将 `internalProxies` 设置为最小 IP 地址数，以便 Security 插件仅接受来自受信任 IP 的请求。


## OpenSearch Dashboards 代理身份验证

要将代理身份验证与 OpenSearch Dashboards 一起使用，最常见的配置是将代理放在 OpenSearch Dashboards 前面，让 OpenSearch Dashboards 将用户和角色头传递给 Security 插件。

在这种情况下，HTTP 调用的远程地址是 OpenSearch Dashboards 的 IP，因为它直接位于 OpenSearch 前面。将 OpenSearch Dashboards 的 IP 添加到内部代理列表：

```yml
---
_meta:
  type: "config"
  config_version: 2

config:
  dynamic:
    http:
      xff:
        enabled: true
        remoteIpHeader: "x-forwarded-for"
        internalProxies: '<opensearch-dashboards-ip-address>'
```

要将身份验证代理添加的用户和角色头从 OpenSearch Dashboards 传递到 Security 插件，请将它们添加到 `opensearch_dashboards.yml` 中的 HTTP 头允许列表：

```yml
opensearch.requestHeadersAllowlist: ["securitytenant","Authorization","x-forwarded-for","x-proxy-user","x-proxy-roles"]
```

你还必须在 `opensearch_dashboards.yml` 中启用身份验证类型：

```yml
opensearch_security.auth.type: "proxy"
opensearch_security.proxycache.user_header: "x-proxy-user"
opensearch_security.proxycache.roles_header: "x-proxy-roles"
```
