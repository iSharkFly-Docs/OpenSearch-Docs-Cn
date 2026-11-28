---
layout: default
title: 客户端证书身份验证
parent: 身份验证后端
nav_order: 70
redirect_from:
  - /security/configuration/client-auth/
  - /security-plugin/configuration/client-auth/
---

# 客户端证书身份验证

在从证书颁发机构（CA）获取自己的证书或[使用 OpenSSL 生成自己的证书]({{site.url}}{{site.baseurl}}/security/configuration/generate-certificates)后，你可以开始配置 OpenSearch 以使用客户端证书对用户进行身份验证。

客户端证书身份验证比仅使用基本身份验证（用户名和密码）提供更多的安全优势。由于客户端证书身份验证需要客户端证书及其私钥（通常在用户手中），因此不太容易受到暴力攻击，在暴力攻击中，恶意个人试图猜测用户的密码。

客户端证书身份验证的另一个好处是你可以将它与基本身份验证一起使用，提供两层安全性。

## 启用客户端证书身份验证

要启用客户端证书身份验证，你必须首先在 `opensearch.yml` 中将 `clientauth_mode` 设置为 `OPTIONAL` 或 `REQUIRE`：

```yml
plugins.security.ssl.http.clientauth_mode: OPTIONAL
```

接下来，在 `config.yml` 的 `client_auth_domain` 部分启用客户端证书身份验证。

```yml
clientcert_auth_domain:
  description: "通过 SSL 客户端证书进行身份验证"
  http_enabled: true
  transport_enabled: true
  order: 1
  http_authenticator:
    type: clientcert
    config:
      username_attribute: cn #可选，如果省略，DN 将成为用户名
    challenge: false
  authentication_backend:
    type: noop
```

## 将角色分配给你的通用名称

你现在可以将证书的通用名称（CN）分配给角色。对于此步骤，你必须知道证书的 CN 和要分配的角色。要获取 OpenSearch 中所有预定义角色的列表，请参阅我们的[预定义角色列表]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/#predefined-roles)。如果你想先创建一个角色，请参阅[如何创建角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/#create-users)，然后将你的证书的 CN 映射到该角色。

在决定要将证书的 CN 映射到哪个角色后，你可以使用 [OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/#map-users-to-roles)、[`roles_mapping.yml`]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#roles_mappingyml) 或 [REST API]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-role-mapping) 将你的证书的 CN 映射到角色。以下示例使用 `REST API` 将通用名称 `CLIENT1` 映射到角色 `readall`。

**示例请求**

```json
PUT _plugins/_security/api/rolesmapping/readall
{
  "backend_roles" : ["sample_role" ],
  "hosts" : [ "example.host.com" ],
  "users" : [ "CLIENT1" ]
}
```

**示例响应**

```json
{
  "status": "OK",
  "message": "'readall' updated."
}
```

将角色映射到客户端证书的 CN 后，你就可以使用这些凭据连接到你的集群了。

下面的代码示例使用 Python `requests` 库连接到本地 OpenSearch 集群，并向 `movies` 索引发送 GET 请求。

```python
import requests
import json
base_url = 'https://localhost:9200/'
headers = {
  'Content-Type': 'application/json'
}
cert_file_path = "/full/path/to/client-cert.pem"
key_file_path = "/full/path/to/client-cert-key.pem"
root_ca_path = "/full/path/to/root-ca.pem"

# 发送请求。
path = 'movies/_doc/3'
url = base_url + path
response = requests.get(url, cert = (cert_file_path, key_file_path), verify=root_ca_path)
print(response.text)
```

## 在 Docker 中使用证书

虽然我们建议使用 ODFE 的 [tarball]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/tar/) 安装来测试客户端证书身份验证配置，但你也可以使用任何其他安装类型。有关使用 Docker 安全性的说明，请参阅[配置基本安全设置]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/docker/#configuring-basic-security-settings)。
