---
layout: default
title: 配置 TLS 证书
parent: 配置
nav_order: 15
redirect_from:
  - /security-plugin/configuration/tls/
---

# 配置 TLS 证书

TLS 在 `opensearch.yml` 中配置。证书用于保护传输层流量（集群内节点到节点的通信）和 REST 层流量（客户端与集群内节点之间的通信）。TLS 对 REST 层是可选的，对传输层是强制的。

你可以在 [GitHub](https://github.com/opensearch-project/security/blob/main/config/opensearch.yml.example) 上找到包含所有选项的示例配置模板。
{: .note }


## X.509 PEM 证书和 PKCS \#8 密钥

以下表格包含可用于配置 PEM 证书和私钥位置的设置。


### 传输层 TLS

名称 | 描述
:--- | :---
`plugins.security.ssl.transport.pemkey_filepath` | 证书密钥文件（PKCS \#8）的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.transport.pemkey_password` | 密钥密码。如果密钥没有密码，请省略此设置。可选。
`plugins.security.ssl.transport.pemcert_filepath` | X.509 节点证书链（PEM 格式）的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.transport.pemtrustedcas_filepath` | 根 CA（PEM 格式）的路径，必须在 `config` 目录下，使用相对路径指定。必需。


### REST 层 TLS

名称 | 描述
:--- | :---
`plugins.security.ssl.http.enabled` | 是否在 REST 层启用 TLS。如果启用，只允许 HTTPS。可选。默认为 `false`。
`plugins.security.ssl.http.pemkey_filepath` | 证书密钥文件（PKCS \#8）的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.http.pemkey_password` | 密钥密码。如果密钥没有密码，请省略此设置。可选。
`plugins.security.ssl.http.pemcert_filepath` | X.509 节点证书链（PEM 格式）的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.http.pemtrustedcas_filepath` | 根 CA（PEM 格式）的路径，必须在 `config` 目录下，使用相对路径指定。必需。


## 密钥库和信任库文件

作为 PEM 格式证书和私钥的替代方案，你可以使用 JKS 或 PKCS12/PFX 格式的密钥库和信任库文件。要使 Security 插件运行，你需要证书和私钥。

以下设置配置密钥库和信任库文件的位置和密码。如果你愿意，可以为 REST 层和传输层使用不同的密钥库和信任库文件。


### 传输层 TLS

名称 | 描述
:--- | :---
`plugins.security.ssl.transport.keystore_type` | 密钥库文件的类型，JKS 或 PKCS12/PFX。可选。默认为 JKS。
`plugins.security.ssl.transport.keystore_filepath` | 密钥库文件的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.transport.keystore_alias: my_alias` | 别名名称。可选。默认为第一个别名。
`plugins.security.ssl.transport.keystore_password` | 密钥库密码。默认为 `changeit`。
`plugins.security.ssl.transport.truststore_type` | 信任库文件的类型，JKS 或 PKCS12/PFX。默认为 JKS。
`plugins.security.ssl.transport.truststore_filepath` | 信任库文件的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.transport.truststore_alias` | 别名名称。可选。默认为所有证书。
`plugins.security.ssl.transport.truststore_password` | 信任库密码。默认为 `changeit`。


### REST 层 TLS

名称 | 描述
:--- | :---
`plugins.security.ssl.http.enabled` | 是否在 REST 层启用 TLS。如果启用，只允许 HTTPS。可选。默认为 false。
`plugins.security.ssl.http.keystore_type` | 密钥库文件的类型，JKS 或 PKCS12/PFX。可选。默认为 JKS。
`plugins.security.ssl.http.keystore_filepath` | 密钥库文件的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.http.keystore_alias` | 别名名称。可选。默认为第一个别名。
`plugins.security.ssl.http.keystore_password` | 密钥库密码。默认为 `changeit`。
`plugins.security.ssl.http.truststore_type` | 信任库文件的类型，JKS 或 PKCS12/PFX。默认为 JKS。
`plugins.security.ssl.http.truststore_filepath` | 信任库文件的路径，必须在 `config` 目录下，使用相对路径指定。必需。
`plugins.security.ssl.http.truststore_alias` | 别名名称。可选。默认为所有证书。
`plugins.security.ssl.http.truststore_password` | 信任库密码。默认为 `changeit`。


## 配置节点证书

OpenSearch Security 需要识别集群中节点之间的请求。它使用节点证书来保护这些请求。配置节点证书最简单的方法是在 `opensearch.yml` 中列出这些证书的可分辨名称（DN）。所有 DN 必须在所有节点的 `opensearch.yml` 中都包含。请记住，Security 插件支持通配符和正则表达式：

```yml
plugins.security.nodes_dn:
  - 'CN=node.other.com,OU=SSL,O=Test,L=Test,C=DE'
  - 'CN=*.example.com,OU=SSL,O=Test,L=Test,C=DE'
  - 'CN=elk-devcluster*'
  - '/CN=.*regex/'
```

如果你的节点证书在 SAN 部分有对象 ID（OID）标识符，你可以省略此配置。


## 配置管理员证书

管理员证书是具有提升权限的常规客户端证书，用于执行管理任务。你需要管理员证书才能使用 [`plugins/opensearch-security/tools/securityadmin.sh`]({{site.url}}{{site.baseurl}}/security/configuration/security-admin/) 或 REST API 更改 Security 插件配置。管理员证书在 `opensearch.yml` 中通过声明其 DN 来配置：

```yml
plugins.security.authcz.admin_dn:
  - CN=admin,OU=SSL,O=Test,L=Test,C=DE
```

出于安全原因，此处不能使用通配符或正则表达式。


## （高级）OpenSSL

Security 插件支持 OpenSSL，但我们仅在使用 Java 8 时推荐使用。如果你使用 Java 11，我们建议使用默认配置。

要使用 OpenSSL，你必须在所有节点上安装 OpenSSL、Apache Portable Runtime 和与你的平台匹配的支持 OpenSSL 的 Netty 版本。

如果启用了 OpenSSL，但由于某种原因安装不起作用，Security 插件将回退到 Java JCE 作为安全引擎。

名称 | 描述
:--- | :---
`plugins.security.ssl.transport.enable_openssl_if_available` | 如果可用，在传输层启用 OpenSSL。可选。默认为 true。
`plugins.security.ssl.http.enable_openssl_if_available` | 如果可用，在 REST 层启用 OpenSSL。可选。默认为 true。


## （高级）主机名验证和 DNS 查找

除了根据根 CA 和/或中间 CA 验证 TLS 证书外，Security 插件还可以在传输层应用额外的检查。

启用 `enforce_hostname_verification` 后，Security 插件会验证通信伙伴的主机名是否与证书中的主机名匹配。主机名取自证书的 `subject` 或 `SAN` 条目。例如，如果你的节点主机名是 `node-0.example.com`，那么 TLS 证书中的主机名也必须设置为 `node-0.example.com`。否则会抛出错误：

```
[ERROR][c.a.o.s.s.t.opensearchSecuritySSLNettyTransport] [WX6omJY] SSL Problem No name matching <hostname> found
[ERROR][c.a.o.s.s.t.opensearchSecuritySSLNettyTransport] [WX6omJY] SSL Problem Received fatal alert: certificate_unknown
```

此外，当启用 `resolve_hostname` 时，Security 插件会根据你的 DNS 解析（已验证的）主机名。如果主机名无法解析，则会抛出错误：


名称 | 描述
:--- | :---
`plugins.security.ssl.transport.enforce_hostname_verification` | 是否在传输层验证主机名。可选。默认为 true。
`plugins.security.ssl.transport.resolve_hostname` | 是否在传输层根据 DNS 解析主机名。可选。默认为 true。仅当主机名验证也启用时才有效。


## （高级）客户端身份验证

启用 TLS 客户端身份验证后，REST 客户端可以在 HTTP 请求中发送 TLS 证书，向 Security 插件提供身份信息。TLS 客户端身份验证有三个主要使用场景：

- 在使用 REST 管理 API 时提供管理员证书。
- 基于客户端证书配置角色和权限。
- 为 OpenSearch Dashboards、Logstash 或 Beats 等工具提供身份信息。

TLS 客户端身份验证有三种模式：

* `NONE`：Security 插件不接受 TLS 客户端证书。如果发送了证书，它会被丢弃。
* `OPTIONAL`：Security 插件接受发送的 TLS 客户端证书，但不要求它们。
* `REQUIRE`：Security 插件仅在发送有效客户端 TLS 证书时接受 REST 请求。

对于 REST 管理 API，客户端身份验证模式必须至少为 OPTIONAL。

你可以使用以下设置配置客户端身份验证模式：

名称 | 描述
:--- | :---
plugins.security.ssl.http.clientauth_mode | 要使用的 TLS 客户端身份验证模式。可以是 `NONE`、`OPTIONAL`（默认）或 `REQUIRE` 之一。可选。


## （高级）启用的密码套件和协议

你可以限制 REST 层允许的密码套件和 TLS 协议。例如，你可以只允许强密码套件并将 TLS 版本限制为最新版本。

如果未启用此设置，密码套件和 TLS 版本会在浏览器和 Security 插件之间自动协商，这在某些情况下可能导致使用较弱的密码套件。你可以使用以下设置配置密码套件和协议。

名称 | 数据类型 | 描述
:--- | :--- | :---
`plugins.security.ssl.http.enabled_ciphers` | 数组 | REST 层启用的 TLS 密码套件。仅支持 Java 格式。
`plugins.security.ssl.http.enabled_protocols` | 数组 | REST 层启用的 TLS 协议。仅支持 Java 格式。
`plugins.security.ssl.transport.enabled_ciphers` | 数组 | 传输层启用的 TLS 密码套件。仅支持 Java 格式。
`plugins.security.ssl.transport.enabled_protocols` | 数组 | 传输层启用的 TLS 协议。仅支持 Java 格式。

### 示例设置

```yml
plugins.security.ssl.http.enabled_ciphers:
  - "TLS_DHE_RSA_WITH_AES_256_CBC_SHA"
  - "TLS_DHE_DSS_WITH_AES_128_CBC_SHA256"
plugins.security.ssl.http.enabled_protocols:
  - "TLSv1.1"
  - "TLSv1.2"
```

由于不安全，Security 插件默认禁用 `TLSv1`。如果你需要使用 `TLSv1` 并接受风险，仍然可以启用它：

```yml
plugins.security.ssl.http.enabled_protocols:
  - "TLSv1"
  - "TLSv1.1"
  - "TLSv1.2"
```


## （高级）为 Java 8 禁用客户端发起的重新协商

设置 `-Djdk.tls.rejectClientInitiatedRenegotiation=true` 以禁用默认启用的安全客户端发起的重新协商。这可以通过 `config/jvm.options` 中的 `OPENSEARCH_JAVA_OPTS` 设置。

## （高级）使用 SSL 的加密密码设置

默认的不安全 SSL 密码设置已被弃用。为了使用这些设置的安全替代方案，用户可以使用其替代形式。具体来说，用户可以在 SSL 设置后附加 `_secure` 后缀。生成的安全替代方案是：

* plugins.security.ssl.http.pemkey_password_secure
* plugins.security.ssl.http.keystore_password_secure
* plugins.security.ssl.http.keystore_keypassword_secure
* plugins.security.ssl.http.truststore_password_secure
* plugins.security.ssl.transport.pemkey_password_secure
* plugins.security.ssl.transport.server.pemkey_password_secure
* plugins.security.ssl.transport.client.pemkey_password_secure
* plugins.security.ssl.transport.keystore_password_secure
* plugins.security.ssl.transport.keystore_keypassword_secure
* plugins.security.ssl.transport.server.keystore_keypassword_secure
* plugins.security.ssl.transport.client.keystore_keypassword_secure
* plugins.security.ssl.transport.truststore_password_secure

这些设置允许在设置中使用加密密码。
