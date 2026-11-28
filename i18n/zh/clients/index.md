---
layout: default
title: 语言客户端
nav_order: 1
has_children: false
nav_exclude: true
permalink: /clients/
redirect_from:
  - /clients/index/
---

# OpenSearch 语言客户端

OpenSearch 提供 JavaScript、Python、Ruby、Java、PHP、.NET、Go 和 Rust 客户端。

## OpenSearch 客户端

OpenSearch 为以下编程语言和平台提供客户端：

* **Python**
  * [OpenSearch Python 高级客户端]({{site.url}}{{site.baseurl}}/clients/python-high-level/)
  * [OpenSearch Python 低级客户端]({{site.url}}{{site.baseurl}}/clients/python-low-level/)
  * [`opensearch-py-ml` 客户端]({{site.url}}{{site.baseurl}}/clients/opensearch-py-ml/)
* **Java**
  * [OpenSearch Java 客户端]({{site.url}}{{site.baseurl}}/clients/java/)
* **JavaScript**
  * [OpenSearch JavaScript (Node.js) 客户端]({{site.url}}{{site.baseurl}}/clients/javascript/index)
* **Go**
  * [OpenSearch Go 客户端]({{site.url}}{{site.baseurl}}/clients/go/)
* **Ruby**
  * [OpenSearch Ruby 客户端]({{site.url}}{{site.baseurl}}/clients/ruby/)
* **PHP**
  * [OpenSearch PHP 客户端]({{site.url}}{{site.baseurl}}/clients/php/)
* **.NET**
  * [OpenSearch .NET 客户端]({{site.url}}{{site.baseurl}}/clients/dot-net/)
* **Rust**
  * [OpenSearch Rust 客户端]({{site.url}}{{site.baseurl}}/clients/rust/)
* **Hadoop**
  * [OpenSearch Hadoop 客户端](https://github.com/opensearch-project/opensearch-hadoop)


有关客户端兼容性矩阵，请参阅客户端仓库中的 COMPATIBILITY.md 文件。
{: .note}

OpenSearch Java 高级 REST 客户端将从 OpenSearch 3.0.0 版本开始弃用，并将在未来版本中移除。我们建议改用 [Java 客户端]({{site.url}}{{site.baseurl}}/clients/java/)。
{: .warning}

## 旧版客户端

大多数与 Elasticsearch OSS 7.10.2 兼容的客户端*应该*也能与 OpenSearch 配合使用，但这些客户端的最新版本可能包含许可证或版本检查，会人为地破坏兼容性。本页提供了使用哪些客户端版本以获得与 OpenSearch 最佳兼容性的建议。

有关客户端兼容性矩阵，请参阅客户端仓库中的 COMPATIBILITY.md 文件。
{: .note}

客户端 | 推荐版本
:--- | :---
[Elasticsearch Java 低级 REST 客户端](https://search.maven.org/artifact/org.elasticsearch.client/elasticsearch-rest-client/7.13.4/jar) | 7.13.4
[Elasticsearch Java 高级 REST 客户端](https://search.maven.org/artifact/org.elasticsearch.client/elasticsearch-rest-high-level-client/7.13.4/jar) | 7.13.4
[Elasticsearch Python 客户端](https://pypi.org/project/elasticsearch/7.13.4/) | 7.13.4
[Elasticsearch Node.js 客户端](https://www.npmjs.com/package/@elastic/elasticsearch/v/7.13.0) | 7.13.0
[Elasticsearch Ruby 客户端](https://rubygems.org/gems/elasticsearch/versions/7.13.0) | 7.13.0

如果您测试了旧版客户端并验证其可以正常工作，请[提交 PR](https://github.com/opensearch-project/documentation-website/pulls) 并将其添加到此表中。


{% comment %}
## Python 3 test code

This code indexes a single document and is equivalent to `PUT /python-test-index1/_doc/1`.

```python
from elasticsearch import Elasticsearch

host = 'localhost'
port = 9200
# For testing only. Do not store credentials in code.
auth = ('admin', 'admin')

es = Elasticsearch(
  hosts = [{'host': host, 'port': port}],
  http_auth = auth,
  use_ssl = True,
  verify_certs = False
)

document = {
  "title": "Moneyball",
  "director": "Bennett Miller",
  "year": "2011"
}

response = es.index(index='python-test-index1', id='1', body=document, refresh=True)

print(response)
```


## Node.js test code

This code is equivalent to `GET /`.

```js
const { Client } = require('@elastic/elasticsearch')
const client = new Client({
  node: 'https://localhost:9200',
  auth: {
    // For testing only. Don't store credentials in code.
    username: 'admin',
    password: 'admin'
  },
  ssl: {
    // ca: fs.readFileSync('./cacert.pem'),
    rejectUnauthorized: false
  }
})

async function run () {
  const { body } = await client.info();
  console.log(body);
}

run().catch(console.log)
```
{% endcomment %}
