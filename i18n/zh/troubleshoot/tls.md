---
title: TLS 故障排除
---

# TLS 故障排除

本页介绍在安全插件中配置 TLS 证书时的故障排除步骤。

---

#### 目录
- TOC

---

## 验证 YAML

`opensearch.yml` 以及 `config/opensearch-security/` 中的文件均为 YAML 格式。使用 [YAML Validator](https://codebeautify.org/yaml-validator) 之类的校验工具可以帮助你确认不存在任何格式错误。

## 查看 PEM 证书的内容

你可以使用 OpenSSL 显示每个 PEM 证书的内容：

```bash
openssl x509 -subject -nameopt RFC2253 -noout -in node1.pem
```

然后确保该值与 `opensearch.yml` 中的值一致。

要查看证书的更完整信息：

```bash
openssl x509 -in node1.pem -text -noout
```

### 检查 DN 中的特殊字符和空白

安全插件在验证节点证书时使用[可分辨名称（Distinguished Name）的字符串表示形式（RFC1779）](https://www.ietf.org/rfc/rfc1779.txt)。

如果 DN 的某些部分包含特殊字符（例如逗号），请确保在配置中对其进行转义：

```yml
plugins.security.nodes_dn:
  - 'CN=node-0.example.com,OU=SSL,O=My\, Test,L=Test,C=DE'
```

字段内部可以包含空白，但字段之间不能有空白。

#### 错误的配置

```yml
plugins.security.nodes_dn:
  - 'CN=node-0.example.com, OU=SSL,O=My\, Test, L=Test, C=DE'
```

#### 正确的配置

```yml
plugins.security.nodes_dn:
  - 'CN=node-0.example.com,OU=SSL,O=My\, Test,L=Test,C=DE'
```

### 检查证书中的 IP 地址

有时证书中的 IP 地址并不是与集群通信时所使用的 IP 地址。如果你的节点有多个网络接口，或者运行在双栈网络（IPv6 和 IPv4）上，就可能出现此问题。

出现此问题时，你可能会在该节点的 OpenSearch 日志中看到以下内容：

```
SSL Problem Received fatal alert: certificate_unknown javax.net.ssl.SSLException: Received fatal alert: certificate_unknown
```

当新节点尝试加入集群时，你还可能在集群主节点的日志中看到以下消息：

```
Caused by: java.security.cert.CertificateException: No subject alternative names matching IP address 10.0.0.42 found
```

检查证书中的 IP 地址：

```
IPAddress: 2001:db8:0:1:1.2.3.4
```

在此示例中，节点尝试使用 IPv4 地址 `10.0.0.42` 加入集群，但证书中包含的是 IPv6 地址 `2001:db8:0:1:1.2.3.4`。

### 验证证书链

TLS 证书以证书链的形式组织。你可以使用 `keytool` 检查每个证书的所有者（Owner）和签发者（Issuer），以确认证书链是否正确。如果你使用了安全插件自带的演示安装脚本，证书链如下所示：

#### 节点证书

```
Owner: CN=node-0.example.com, OU=SSL, O=Test, L=Test, C=DE
Issuer: CN=Example Com Inc. Signing CA, OU=Example Com Inc. Signing CA, O=Example Com Inc., DC=example, DC=com
```

#### 签名证书

```
Owner: CN=Example Com Inc. Signing CA, OU=Example Com Inc. Signing CA, O=Example Com Inc., DC=example, DC=com
Issuer: CN=Example Com Inc. Root CA, OU=Example Com Inc. Root CA, O=Example Com Inc., DC=example, DC=com
```

#### 根证书

```
Owner: CN=Example Com Inc. Root CA, OU=Example Com Inc. Root CA, O=Example Com Inc., DC=example, DC=com
Issuer: CN=Example Com Inc. Root CA, OU=Example Com Inc. Root CA, O=Example Com Inc., DC=example, DC=com
```

从这些条目可以看出，根证书签发了中间证书，中间证书又签发了节点证书。根证书由其自身签发，因此称为"自签名证书"。如果你使用了单独的密钥库（keystore）和信任库（truststore）文件，根 CA 很可能位于信任库中。

一般来说，密钥库包含客户端或节点证书以及所有中间证书，而信任库包含根证书。

### 检查所配置的别名

如果密钥库中有多个条目，并且你使用别名来引用它们，请确保 `opensearch.yml` 中配置的别名与密钥库中的别名一致。如果密钥库中只有一个条目，则无需配置别名。

## 查看密钥库和信任库的内容

要查看密钥库或信任库中所存储证书的信息，请使用如下 `keytool` 命令：

```bash
keytool -list -v -keystore keystore.jks
```

`keytool` 会提示你输入密钥库的密码，并列出所有条目。例如，你可以使用该输出检查 SAN 和 EKU 设置是否正确。

## 检查 SAN 主机名和 IP 地址

TLS 证书的有效主机名和 IP 地址以 `SAN` 条目的形式存储。请检查 `SAN` 部分中的主机名和 IP 条目是否正确，尤其是在使用主机名验证时：

```
Certificate[1]:
Owner: CN=node-0.example.com, OU=SSL, O=Test, L=Test, C=DE
...
Extensions:
...
#5: ObjectId: 2.5.29.17 Criticality=false
SubjectAlternativeName [
  DNSName: node-0.example.com
  DNSName: localhost
  IPAddress: 127.0.0.1
  ...
]
```

## 检查节点证书的 OID

如果你使用 OID 来标识有效的节点证书，请检查节点证书的 `SAN` 扩展中是否包含正确的 `OIDName`：

```
Certificate[1]:
Owner: CN=node-0.example.com, OU=SSL, O=Test, L=Test, C=DE
...
Extensions:
...
#5: ObjectId: 2.5.29.17 Criticality=false
SubjectAlternativeName [
  ...
  OIDName: 1.2.3.4.5.5
]
```

## 检查节点证书的 EKU 字段

节点证书的扩展密钥用法（extended key usage）字段中需要同时设置 `serverAuth` 和 `clientAuth`：

```
#3: ObjectId: 2.5.29.37 Criticality=false
ExtendedKeyUsages [
  serverAuth
  clientAuth
]
```

## TLS 版本

安全插件默认禁用 TLS 1.0 版本，因为它已经过时、不安全且存在漏洞。如果你需要使用 `TLSv1` 并愿意承担相应风险，可以在 `opensearch.yml` 中启用它：

```yml
plugins.security.ssl.http.enabled_protocols:
  - "TLSv1"
  - "TLSv1.1"
  - "TLSv1.2"
```

## 支持的加密套件

TLS 依赖于服务器和客户端协商出一个共同的加密套件。可用的加密套件因系统而异，取决于你所使用的 JDK 或 OpenSSL 版本，以及是否安装了 `JCE Unlimited Strength Jurisdiction Policy Files`。

出于法律原因，JDK 不包含 AES256 之类的强加密算法。要使用强加密算法，你需要下载并安装 [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](https://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)。如果未安装这些文件，你可能会在启动时看到如下错误消息：

```
[INFO ] AES-256 not supported, max key length for AES is 128 bit.
That is not an issue, it just limits possible encryption strength.
To enable AES 256 install 'Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files'
```

安全插件仍然可以正常工作，并会回退到较弱的加密套件。该插件还会在启动时打印出所有可用的加密套件：

```
[INFO ] sslTransportClientProvider:
JDK with ciphers [TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_RSA_WITH_AES_128_CBC_SHA256,
TLS_DHE_DSS_WITH_AES_128_CBC_SHA256, ...]
```
