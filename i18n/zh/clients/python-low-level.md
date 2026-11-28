---
layout: default
title: Python 低级客户端
nav_order: 10
redirect_from: 
  - /clients/python/
---

# Python 低级客户端

OpenSearch Python 低级客户端（`opensearch-py`）为 OpenSearch REST API 提供了包装方法，使你可以更自然地在 Python 中与集群交互。你可以为集群创建一个 OpenSearch 客户端并调用客户端的内置函数，而不是向给定的 URL 发送原始 HTTP 请求。有关客户端的完整 API 文档和其他示例，请参阅 [`opensearch-py` API 文档](https://opensearch-project.github.io/opensearch-py/)。

本入门指南说明了如何连接到 OpenSearch、索引文档和运行查询。有关客户端源代码，请参阅 [`opensearch-py` 仓库](https://github.com/opensearch-project/opensearch-py)。

## 设置

要将客户端添加到你的项目中，请使用 [pip](https://pip.pypa.io/) 安装它：

```bash
pip install opensearch-py
```
{% include copy.html %}

安装客户端后，你可以像导入任何其他模块一样导入它：

```python
from opensearchpy import OpenSearch
```
{% include copy.html %}

## 连接到 OpenSearch

要连接到默认的 OpenSearch 主机，如果你使用安全插件，请创建一个启用 SSL 的客户端对象。你可以使用默认凭据进行测试：

```python
host = 'localhost'
port = 9200
auth = ('admin', 'admin') # 仅用于测试。不要在代码中存储凭据。
ca_certs_path = '/full/path/to/root-ca.pem' # 如果使用中间 CA 和根 CA，请提供 CA 证书包。

# 创建启用 SSL/TLS 但禁用主机名验证的客户端。
client = OpenSearch(
    hosts = [{'host': host, 'port': port}],
    http_compress = True, # 为请求体启用 gzip 压缩
    http_auth = auth,
    use_ssl = True,
    verify_certs = True,
    ssl_assert_hostname = False,
    ssl_show_warn = False,
    ca_certs = ca_certs_path
)
```
{% include copy.html %}

如果你有自己的客户端证书，请在 `client_cert_path` 和 `client_key_path` 参数中指定它们：

```python
host = 'localhost'
port = 9200
auth = ('admin', 'admin') # 仅用于测试。不要在代码中存储凭据。
ca_certs_path = '/full/path/to/root-ca.pem' # 如果使用中间 CA 和根 CA，请提供 CA 证书包。

# 如果不想使用 HTTP 基本身份验证，可以使用可选的客户端证书。
client_cert_path = '/full/path/to/client.pem'
client_key_path = '/full/path/to/client-key.pem'

# 创建启用 SSL/TLS 但禁用主机名验证的客户端。
client = OpenSearch(
    hosts = [{'host': host, 'port': port}],
    http_compress = True, # 为请求体启用 gzip 压缩
    http_auth = auth,
    client_cert = client_cert_path,
    client_key = client_key_path,
    use_ssl = True,
    verify_certs = True,
    ssl_assert_hostname = False,
    ssl_show_warn = False,
    ca_certs = ca_certs_path
)
```
{% include copy.html %}

如果你不使用安全插件，请创建一个禁用 SSL 的客户端对象：

```python
host = 'localhost'
port = 9200

# 创建禁用 SSL/TLS 和主机名验证的客户端。
client = OpenSearch(
    hosts = [{'host': host, 'port': port}],
    http_compress = True, # 为请求体启用 gzip 压缩
    use_ssl = False,
    verify_certs = False,
    ssl_assert_hostname = False,
    ssl_show_warn = False
)
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Service

以下示例说明如何连接到 Amazon OpenSearch Service：

```python
from opensearchpy import OpenSearch, RequestsHttpConnection, AWSV4SignerAuth
import boto3

host = '' # 集群端点，例如：my-test-domain.us-east-1.es.amazonaws.com
region = 'us-west-2'
service = 'es'
credentials = boto3.Session().get_credentials()
auth = AWSV4SignerAuth(credentials, region, service)

client = OpenSearch(
    hosts = [{'host': host, 'port': 443}],
    http_auth = auth,
    use_ssl = True,
    verify_certs = True,
    connection_class = RequestsHttpConnection,
    pool_maxsize = 20
)
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Serverless

以下示例说明如何连接到 Amazon OpenSearch Serverless 服务：

```python
from opensearchpy import OpenSearch, RequestsHttpConnection, AWSV4SignerAuth
import boto3

host = '' # 集群端点，例如：my-test-domain.us-east-1.aoss.amazonaws.com
region = 'us-west-2'
service = 'aoss'
credentials = boto3.Session().get_credentials()
auth = AWSV4SignerAuth(credentials, region, service)

client = OpenSearch(
    hosts = [{'host': host, 'port': 443}],
    http_auth = auth,
    use_ssl = True,
    verify_certs = True,
    connection_class = RequestsHttpConnection,
    pool_maxsize = 20
)
```
{% include copy.html %}


## 创建索引

要创建 OpenSearch 索引，请使用 `client.indices.create()` 方法。你可以使用以下代码构建具有自定义设置的 JSON 对象：

```python
index_name = 'python-test-index'
index_body = {
  'settings': {
    'index': {
      'number_of_shards': 4
    }
  }
}

response = client.indices.create(index_name, body=index_body)
```
{% include copy.html %}

## 索引文档

你可以使用 `client.index()` 方法索引文档：

```python
document = {
  'title': 'Moneyball',
  'director': 'Bennett Miller',
  'year': '2011'
}

response = client.index(
    index = 'python-test-index',
    body = document,
    id = '1',
    refresh = True
)
```
{% include copy.html %}

## 执行批量操作

你可以使用客户端的 `bulk()` 方法同时执行多个操作。这些操作可以是相同类型或不同类型。请注意，操作必须用 `\n` 分隔，整个字符串必须是单行：

```python
movies = '{ "index" : { "_index" : "my-dsl-index", "_id" : "2" } } \n { "title" : "Interstellar", "director" : "Christopher Nolan", "year" : "2014"} \n { "create" : { "_index" : "my-dsl-index", "_id" : "3" } } \n { "title" : "Star Trek Beyond", "director" : "Justin Lin", "year" : "2015"} \n { "update" : {"_id" : "3", "_index" : "my-dsl-index" } } \n { "doc" : {"year" : "2016"} }'

client.bulk(movies)
```
{% include copy.html %}

## 搜索文档

搜索文档最简单的方法是构建查询字符串。以下代码使用多字段匹配查询在 title 和 director 字段中搜索 "miller"。它会提升 title 字段中出现 "miller" 的文档的相关性：

```python
q = 'miller'
query = {
  'size': 5,
  'query': {
    'multi_match': {
      'query': q,
      'fields': ['title^2', 'director']
    }
  }
}

response = client.search(
    body = query,
    index = 'python-test-index'
)
```
{% include copy.html %}

## 删除文档

你可以使用 `client.delete()` 方法删除文档：

```python
response = client.delete(
    index = 'python-test-index',
    id = '1'
)
```
{% include copy.html %}

## 删除索引

你可以使用 `client.indices.delete()` 方法删除索引：

```python
response = client.indices.delete(
    index = 'python-test-index'
)
```
{% include copy.html %}

## 示例程序

以下示例程序创建客户端、添加具有非默认设置的索引、插入文档、执行批量操作、搜索文档、删除文档，然后删除索引：

```python
from opensearchpy import OpenSearch

host = 'localhost'
port = 9200
auth = ('admin', 'admin') # 仅用于测试。不要在代码中存储凭据。
ca_certs_path = '/full/path/to/root-ca.pem' # 如果使用中间 CA 和根 CA，请提供 CA 证书包。

# 如果不想使用 HTTP 基本身份验证，可以使用可选的客户端证书。
# client_cert_path = '/full/path/to/client.pem'
# client_key_path = '/full/path/to/client-key.pem'

# 创建启用 SSL/TLS 但禁用主机名验证的客户端。
client = OpenSearch(
    hosts = [{'host': host, 'port': port}],
    http_compress = True, # 为请求体启用 gzip 压缩
    http_auth = auth,
    # client_cert = client_cert_path,
    # client_key = client_key_path,
    use_ssl = True,
    verify_certs = True,
    ssl_assert_hostname = False,
    ssl_show_warn = False,
    ca_certs = ca_certs_path
)

# 创建具有非默认设置的索引。
index_name = 'python-test-index'
index_body = {
  'settings': {
    'index': {
      'number_of_shards': 4
    }
  }
}

response = client.indices.create(index_name, body=index_body)
print('\nCreating index:')
print(response)

# 向索引添加文档。
document = {
  'title': 'Moneyball',
  'director': 'Bennett Miller',
  'year': '2011'
}
id = '1'

response = client.index(
    index = index_name,
    body = document,
    id = id,
    refresh = True
)

print('\nAdding document:')
print(response)

# 执行批量操作

movies = '{ "index" : { "_index" : "my-dsl-index", "_id" : "2" } } \n { "title" : "Interstellar", "director" : "Christopher Nolan", "year" : "2014"} \n { "create" : { "_index" : "my-dsl-index", "_id" : "3" } } \n { "title" : "Star Trek Beyond", "director" : "Justin Lin", "year" : "2015"} \n { "update" : {"_id" : "3", "_index" : "my-dsl-index" } } \n { "doc" : {"year" : "2016"} }'

client.bulk(movies)

# 搜索文档。
q = 'miller'
query = {
  'size': 5,
  'query': {
    'multi_match': {
      'query': q,
      'fields': ['title^2', 'director']
    }
  }
}

response = client.search(
    body = query,
    index = index_name
)
print('\nSearch results:')
print(response)

# 删除文档。
response = client.delete(
    index = index_name,
    id = id
)

print('\nDeleting document:')
print(response)

# 删除索引。
response = client.indices.delete(
    index = index_name
)

print('\nDeleting index:')
print(response)
```
{% include copy.html %}

## 后续步骤

- 有关 Python 客户端 API，请参阅 [`opensearch-py` API 文档](https://opensearch-project.github.io/opensearch-py/)。
- 有关 Python 代码示例，请参阅[示例](https://github.com/opensearch-project/opensearch-py/tree/main/samples)。
