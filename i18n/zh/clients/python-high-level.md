---
layout: default
title: Python 高级客户端
nav_order: 5
---

OpenSearch Python 高级客户端（`opensearch-dsl-py`）将在 2.1.0 版本后弃用。我们建议切换到 [Python 客户端（`opensearch-py`）]({{site.url}}{{site.baseurl}}/clients/python-low-level/)，它现在包含了 `opensearch-dsl-py` 的功能。
{: .warning}

# Python 高级客户端

OpenSearch Python 高级客户端（`opensearch-dsl-py`）为常见的 OpenSearch 实体（如文档）提供包装类，使你可以将它们作为 Python 对象来处理。此外，高级客户端简化了查询编写，并为常见的 OpenSearch 操作提供了便捷的 Python 方法。高级 Python 客户端支持创建和索引文档、带过滤器和不带过滤器的搜索，以及使用查询更新文档。

本入门指南说明了如何连接到 OpenSearch、索引文档和运行查询。有关客户端源代码，请参阅 [opensearch-dsl-py 仓库](https://github.com/opensearch-project/opensearch-dsl-py)。

## 设置

要将客户端添加到你的项目中，请使用 [pip](https://pip.pypa.io/) 安装它：

```bash
pip install opensearch-dsl
```
{% include copy.html %}

安装客户端后，你可以像导入任何其他模块一样导入它：

```python
from opensearchpy import OpenSearch
from opensearch_dsl import Search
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

## 创建索引

要创建 OpenSearch 索引，请使用 `client.indices.create()` 方法。你可以使用以下代码构建具有自定义设置的 JSON 对象：

```python
index_name = 'my-dsl-index'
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

你可以通过扩展 `Document` 类来创建一个表示将在 OpenSearch 中索引的文档的类：

```python
class Movie(Document):
    title = Text(fields={'raw': Keyword()})
    director = Text()
    year = Text()

    class Index:
        name = index_name

    def save(self, ** kwargs):
        return super(Movie, self).save(** kwargs)
```
{% include copy.html %}

要索引文档，请创建新类的对象并调用其 `save()` 方法：

```python
# 设置 opensearch-py 版本的文档
Movie.init(using=client)
doc = Movie(meta={'id': 1}, title='Moneyball', director='Bennett Miller', year='2011')
response = doc.save(using=client)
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

你可以使用 `Search` 类来构建查询。以下代码创建一个带有过滤器的布尔查询：

```python
s = Search(using=client, index=index_name) \
    .filter("term", year="2011") \
    .query("match", title="Moneyball")

response = s.execute()
```
{% include copy.html %}

上述查询等同于以下 OpenSearch 领域特定语言（DSL）查询：

```json
GET my-dsl-index/_search 
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "title": "Moneyball"
        }
      },
      "filter": {
        "term" : {
          "year": 2011
        }
      }
    }
  }
}
```

## 删除文档

你可以使用 `client.delete()` 方法删除文档：

```python
response = client.delete(
    index = 'my-dsl-index',
    id = '1'
)
```
{% include copy.html %}

## 删除索引

你可以使用 `client.indices.delete()` 方法删除索引：

```python
response = client.indices.delete(
    index = 'my-dsl-index'
)
```
{% include copy.html %}

## 示例程序

以下示例程序创建客户端、添加具有非默认设置的索引、插入文档、执行批量操作、搜索文档、删除文档，然后删除索引：

```python
from opensearchpy import OpenSearch
from opensearch_dsl import Search, Document, Text, Keyword

host = 'localhost'
port = 9200

auth = ('admin', 'admin')  # 仅用于测试。不要在代码中存储凭据。
ca_certs_path = 'root-ca.pem'

# 创建启用 SSL/TLS 但禁用主机名验证的客户端。
client = OpenSearch(
    hosts=[{'host': host, 'port': port}],
    http_compress=True,  # 为请求体启用 gzip 压缩
    # http_auth=auth,
    use_ssl=False,
    verify_certs=False,
    ssl_assert_hostname=False,
    ssl_show_warn=False,
    # ca_certs=ca_certs_path
)
index_name = 'my-dsl-index'

index_body = {
  'settings': {
    'index': {
      'number_of_shards': 4
    }
  }
}

response = client.indices.create(index_name, index_body)
print('\nCreating index:')
print(response)

# 创建文档的结构
class Movie(Document):
    title = Text(fields={'raw': Keyword()})
    director = Text()
    year = Text()

    class Index:
        name = index_name

    def save(self, ** kwargs):
        return super(Movie, self).save(** kwargs)

# 设置 opensearch-py 版本的文档
Movie.init(using=client)
doc = Movie(meta={'id': 1}, title='Moneyball', director='Bennett Miller', year='2011')
response = doc.save(using=client)

print('\nAdding document:')
print(response)

# 执行批量操作

movies = '{ "index" : { "_index" : "my-dsl-index", "_id" : "2" } } \n { "title" : "Interstellar", "director" : "Christopher Nolan", "year" : "2014"} \n { "create" : { "_index" : "my-dsl-index", "_id" : "3" } } \n { "title" : "Star Trek Beyond", "director" : "Justin Lin", "year" : "2015"} \n { "update" : {"_id" : "3", "_index" : "my-dsl-index" } } \n { "doc" : {"year" : "2016"} }'

client.bulk(movies)

# 搜索文档。
s = Search(using=client, index=index_name) \
    .filter('term', year='2011') \
    .query('match', title='Moneyball')

response = s.execute()

print('\nSearch results:')
for hit in response:
    print(hit.meta.score, hit.title)
    
# 删除文档。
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
