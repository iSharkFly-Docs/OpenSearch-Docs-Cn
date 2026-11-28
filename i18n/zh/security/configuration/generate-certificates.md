---
layout: default
title: 生成自签名证书
parent: 配置
nav_order: 20
redirect_from:
  - /security-plugin/configuration/generate-certificates/
---

# 生成自签名证书

如果你无法访问组织的证书颁发机构（CA）并希望将 OpenSearch 用于非演示目的，你可以使用 [OpenSSL](https://www.openssl.org/){:target='\_blank'} 生成自己的自签名证书。

你可能可以在操作系统的包管理器中找到 OpenSSL。

在 CentOS 上，使用 Yum：

```bash
sudo yum install openssl
```

在 macOS 上，使用 [Homebrew](https://brew.sh/){:target='\_blank'}：

```bash
brew install openssl
```


## 生成私钥

此过程的第一步是使用 `openssl genrsa` 命令生成私钥。顾名思义，你应该保持此文件的私密性。

私钥必须足够长才能安全，因此请指定 `2048`：

```bash
openssl genrsa -out root-ca-key.pem 2048
```

你可以选择添加 `-aes256` 选项，使用 AES-256 标准加密密钥。此选项需要密码。


## 生成根证书

接下来，使用私钥为根 CA 生成自签名证书：

```bash
openssl req -new -x509 -sha256 -key root-ca-key.pem -out root-ca.pem -days 730
```

`-days` 的默认值 30 仅适用于测试目的。此示例命令为证书到期日期指定 730（两年），但请使用对你的组织有意义的任何值。

- `-x509` 选项指定你需要自签名证书而不是证书请求。
- `-sha256` 选项将哈希算法设置为 SHA-256。SHA-256 是较新版本 OpenSSL 中的默认值，但较早版本可能使用 SHA-1。

按照提示指定组织的详细信息。这些详细信息共同构成 CA 的可分辨名称（DN）。


## 生成管理员证书

要生成管理员证书，首先创建一个新密钥：

```bash
openssl genrsa -out admin-key-temp.pem 2048
```

然后使用 PKCS#12 兼容算法（3DES）将该密钥转换为 PKCS#8 格式以在 Java 中使用：

```bash
openssl pkcs8 -inform PEM -outform PEM -in admin-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out admin-key.pem
```

接下来，创建证书签名请求（CSR）。此文件作为向 CA 申请签名证书的申请：

```bash
openssl req -new -key admin-key.pem -out admin.csr
```

按照提示填写详细信息。你不需要指定挑战密码。正如 [OpenSSL Cookbook](https://www.feistyduck.com/books/openssl-cookbook/){:target='\_blank'} 中所述，"拥有挑战密码不会以任何方式增加 CSR 的安全性。"

如果你生成 TLS 证书并通过将 `plugins.security.ssl.transport.enforce_hostname_verification` 设置为 `true`（默认）启用了主机名验证，请确保为每个证书签名请求（CSR）指定一个与预期节点的相应 DNS A 记录匹配的通用名称（CN）。

如果你想在所有节点上使用相同的节点证书（不推荐），请将主机名验证设置为 `false`。有关更多信息，请参阅[配置 TLS 证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/#advanced-hostname-verification-and-dns-lookup)。

现在私钥和签名请求已创建，生成证书：

```bash
openssl x509 -req -in admin.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out admin.pem -days 730
```

就像根证书一样，使用 `-days` 选项指定超过 30 天的到期日期。


## （可选）生成节点和客户端证书

与[生成管理员证书](#生成管理员证书)中的步骤类似，你将使用新的文件名为每个节点生成密钥和 CSR，以及所需数量的客户端证书。例如，你可能为 OpenSearch Dashboards 生成一个客户端证书，为 Python 客户端生成另一个。每个证书应使用自己的私钥，并应从具有特定于预期主机的匹配 SAN 扩展的唯一 CSR 生成。管理员证书不需要 SAN 扩展，因为该证书不绑定到特定主机。

要生成节点或客户端证书，首先创建一个新密钥：

```bash
openssl genrsa -out node1-key-temp.pem 2048
```

然后使用 PKCS#12 兼容算法（3DES）将该密钥转换为 PKCS#8 格式以在 Java 中使用：

```bash
openssl pkcs8 -inform PEM -outform PEM -in node1-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node1-key.pem
```

接下来，创建 CSR：

```bash
openssl req -new -key node1-key.pem -out node1.csr
```

对于所有主机和客户端证书，你应该指定主题备用名称（SAN）以确保符合 [RFC 2818（HTTP Over TLS）](https://datatracker.ietf.org/doc/html/rfc2818)。SAN 应与相应的 CN 匹配，以便两者都引用相同的 DNS A 记录。
{: .note }

在生成签名证书之前，创建一个描述主机 DNS A 记录的 SAN 扩展文件：

```bash
echo 'subjectAltName=DNS:node1.dns.a-record' > node1.ext
```

生成证书：

```bash
openssl x509 -req -in node1.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node1.pem -days 730 -extfile node1.ext
```


## 示例脚本

如果你已经知道证书详细信息并且不想以交互方式指定它们，请在 `root-ca.pem` 和 CSR 命令中使用 `-subj` 选项。此脚本创建一个根证书、管理员证书、两个节点证书和一个客户端证书，所有证书的到期日期都为两年（730 天）：

```bash
#!/bin/sh
# 根 CA
openssl genrsa -out root-ca-key.pem 2048
openssl req -new -x509 -sha256 -key root-ca-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=root.dns.a-record" -out root-ca.pem -days 730
# 管理员证书
openssl genrsa -out admin-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in admin-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out admin-key.pem
openssl req -new -key admin-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=A" -out admin.csr
openssl x509 -req -in admin.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out admin.pem -days 730
# 节点证书 1
openssl genrsa -out node1-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node1-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node1-key.pem
openssl req -new -key node1-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=node1.dns.a-record" -out node1.csr
echo 'subjectAltName=DNS:node1.dns.a-record' > node1.ext
openssl x509 -req -in node1.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node1.pem -days 730 -extfile node1.ext
# 节点证书 2
openssl genrsa -out node2-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node2-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node2-key.pem
openssl req -new -key node2-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=node2.dns.a-record" -out node2.csr
echo 'subjectAltName=DNS:node2.dns.a-record' > node2.ext
openssl x509 -req -in node2.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node2.pem -days 730 -extfile node2.ext
# 客户端证书
openssl genrsa -out client-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in client-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out client-key.pem
openssl req -new -key client-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=client.dns.a-record" -out client.csr
echo 'subjectAltName=DNS:client.dns.a-record' > client.ext
openssl x509 -req -in client.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out client.pem -days 730 -extfile client.ext
# 清理
rm admin-key-temp.pem
rm admin.csr
rm node1-key-temp.pem
rm node1.csr
rm node1.ext
rm node2-key-temp.pem
rm node2.csr
rm node2.ext
rm client-key-temp.pem
rm client.csr
rm client.ext
```


## 将可分辨名称添加到 opensearch.yml

你必须在所有节点的 `opensearch.yml` 中指定所有管理员和节点证书的可分辨名称（DN）。使用上述示例脚本中的证书，`opensearch.yml` 的部分内容可能如下所示：

```yml
plugins.security.authcz.admin_dn:
  - 'CN=A,OU=UNIT,O=ORG,L=TORONTO,ST=ONTARIO,C=CA'
plugins.security.nodes_dn:
  - 'CN=node1.dns.a-record,OU=UNIT,O=ORG,L=TORONTO,ST=ONTARIO,C=CA'
  - 'CN=node2.dns.a-record,OU=UNIT,O=ORG,L=TORONTO,ST=ONTARIO,C=CA'
```

但是，如果你在创建证书后查看其 `subject`，你可能会看到不同的格式：

```
subject=/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=node1.dns.a-record
```

如果你将此字符串与上面的字符串进行比较，你会发现需要反转元素的顺序并使用逗号而不是斜杠。输入以下命令以获取正确的字符串：

```bash
openssl x509 -subject -nameopt RFC2253 -noout -in node.pem
```

然后将输出复制并粘贴到 `opensearch.yml` 中。


## 将证书文件添加到 opensearch.yml

此过程会生成许多文件，但这些是你需要添加到每个节点的文件：

- `root-ca.pem`
- （可选）`admin.pem`
- （可选）`admin-key.pem`
- （可选）`node1.pem`
- （可选）`node1-key.pem`

对于大多数用户，`admin.pem` 和 `admin-key.pem` 文件只需要添加到你计划运行 `securityadmin` 脚本或从中重新加载证书的节点。有关如何使用 `securityadmin` 脚本的信息，请参阅[应用配置文件更改]({{site.url}}{{site.baseurl}}/security/configuration/security-admin/)。如果你打算直接从节点运行 `securityadmin` 脚本，该节点需要有 `admin.pem` 和 `admin-key.pem` 的副本。

在一个节点上，`opensearch.yml` 的安全配置部分可能如下所示：

```yml
plugins.security.ssl.transport.pemcert_filepath: node1.pem
plugins.security.ssl.transport.pemkey_filepath: node1-key.pem
plugins.security.ssl.transport.pemtrustedcas_filepath: root-ca.pem
plugins.security.ssl.transport.enforce_hostname_verification: false
plugins.security.ssl.http.enabled: true
plugins.security.ssl.http.pemcert_filepath: node1.pem
plugins.security.ssl.http.pemkey_filepath: node1-key.pem
plugins.security.ssl.http.pemtrustedcas_filepath: root-ca.pem
plugins.security.authcz.admin_dn:
  - 'CN=A,OU=UNIT,O=ORG,L=TORONTO,ST=ONTARIO,C=CA'
plugins.security.nodes_dn:
  - 'CN=node1.dns.a-record,OU=UNIT,O=ORG,L=TORONTO,ST=ONTARIO,C=CA'
  - 'CN=node2.dns.a-record,OU=UNIT,O=ORG,L=TORONTO,ST=ONTARIO,C=CA'
```

有关在自己的设置中添加和使用这些证书的更多信息，请参阅 Docker 的[配置基本安全设置]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/docker/#configuring-basic-security-settings)、[配置 TLS 证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/)和[客户端证书身份验证]({{site.url}}{{site.baseurl}}/security/configuration/client-auth/)。

## OpenSearch Dashboards

有关使用根 CA 和客户端证书为 OpenSearch Dashboards 启用 TLS 的信息，请参阅[为 OpenSearch Dashboards 配置 TLS]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/tls/)。
