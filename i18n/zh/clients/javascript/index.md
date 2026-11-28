---
layout: default
title: JavaScript 客户端
has_children: true
nav_order: 40
redirect_from:
  - /clients/javascript/
---

# JavaScript 客户端

OpenSearch JavaScript (JS) 客户端提供了一种更安全、更简单的方式来与 OpenSearch 集群交互。与其从浏览器使用 OpenSearch 并可能将数据暴露给公众，不如构建一个 OpenSearch 客户端来负责向集群发送请求。有关客户端的完整 API 文档和其他示例，请参阅 [JS 客户端 API 文档](https://opensearch-project.github.io/opensearch-js/2.2/index.html)。

该客户端包含一个 API 库，让你可以在集群上执行不同的操作并返回标准响应体。这里的示例演示了一些基本操作，如创建索引、添加文档和搜索数据。

你可以使用辅助方法简化复杂 API 任务的使用。有关更多信息，请参阅[辅助方法]({{site.url}}{{site.baseurl}}/clients/javascript/helpers/)。有关更高级的索引操作，请参阅 GitHub 上的 [`opensearch-js` 指南](https://github.com/opensearch-project/opensearch-js/tree/main/guides)。

## 设置

要将客户端添加到你的项目中，请从 [`npm`](https://www.npmjs.com) 安装它：

```bash
npm install @opensearch-project/opensearch
```
{% include copy.html %}

要安装客户端的特定主要版本，请运行以下命令：

```bash
npm install @opensearch-project/opensearch@<version>
```
{% include copy.html %}

如果你更喜欢手动添加客户端或只想查看源代码，请参阅 GitHub 上的 [`opensearch-js`](https://github.com/opensearch-project/opensearch-js)。

然后引入客户端：

```javascript
const { Client } = require("@opensearch-project/opensearch");
```
{% include copy.html %}

## 连接到 OpenSearch

要连接到默认的 OpenSearch 主机，如果你使用安全插件，请创建一个地址为 `https://localhost:9200` 的客户端对象：

```javascript
var host = "localhost";
var protocol = "https";
var port = 9200;
var auth = "admin:<custom-admin-password>"; // 仅用于测试。不要在代码中存储凭据。
var ca_certs_path = "/full/path/to/root-ca.pem";

// 如果不想使用 HTTP 基本身份验证，可以使用可选的客户端证书。
// var client_cert_path = '/full/path/to/client.pem'
// var client_key_path = '/full/path/to/client-key.pem'

// 创建启用 SSL/TLS 的客户端。
var { Client } = require("@opensearch-project/opensearch");
var fs = require("fs");
var client = new Client({
  node: protocol + "://" + auth + "@" + host + ":" + port,
  ssl: {
    ca: fs.readFileSync(ca_certs_path),
    // 如果使用的是与主机名不匹配的自签名证书，可以关闭证书验证（rejectUnauthorized: false）。
    // cert: fs.readFileSync(client_cert_path),
    // key: fs.readFileSync(client_key_path)
  },
});
```
{% include copy.html %}

如果你不使用安全插件，请创建一个地址为 `http://localhost:9200` 的客户端对象：

```javascript
var host = "localhost";
var protocol = "http";
var port = 9200;

// 创建客户端
var { Client } = require("@opensearch-project/opensearch");
var client = new Client({
  node: protocol + "://" + host + ":" + port
});
```
{% include copy.html %}

## 使用 Amazon OpenSearch Service 进行身份验证���AWS 签名版本 4

使用以下代码使用 AWS V2 SDK 进行身份验证：

```javascript
const AWS = require('aws-sdk'); // V2 SDK。
const { Client } = require('@opensearch-project/opensearch');
const { AwsSigv4Signer } = require('@opensearch-project/opensearch/aws');

const client = new Client({
  ...AwsSigv4Signer({
    region: 'us-west-2',
    service: 'es',
    // 必须返回一个解析为 AWS.Credentials 对象的 Promise。
    // 此函数用于在客户端启动时和凭据过期时获取凭据。
    // 客户端仅在凭据过期时刷新凭据。
    // 使用 AWS SDK V2 时，如果可用，将使用 Credentials.refreshPromise 刷新凭据。

    // AWS SDK V2 示例：
    getCredentials: () =>
      new Promise((resolve, reject) => {
        // 可以使用任何其他方法获取新的 Credentials 对象。
        AWS.config.getCredentials((err, credentials) => {
          if (err) {
            reject(err);
          } else {
            resolve(credentials);
          }
        });
      }),
  }),
  node: 'https://search-xxx.region.es.amazonaws.com', // OpenSearch 域 URL
});
```
{% include copy.html %}

使用以下代码使用 AWS V2 SDK 对 Amazon OpenSearch Serverless 进行身份验证：

```javascript
const AWS = require('aws-sdk'); // V2 SDK。
const { Client } = require('@opensearch-project/opensearch');
const { AwsSigv4Signer } = require('@opensearch-project/opensearch/aws');

const client = new Client({
  ...AwsSigv4Signer({
    region: 'us-west-2',
    service: 'aoss',
    // 必须返回一个解析为 AWS.Credentials 对象的 Promise。
    // 此函数用于在客户端启动时和凭据过期时获取凭据。
    // 客户端仅在凭据过期时刷新凭据。
    // 使用 AWS SDK V2 时，如果可用，将使用 Credentials.refreshPromise 刷新凭据。

    // AWS SDK V2 示例：
    getCredentials: () =>
      new Promise((resolve, reject) => {
        // 可以使用任何其他方法获取新的 Credentials 对象。
        AWS.config.getCredentials((err, credentials) => {
          if (err) {
            reject(err);
          } else {
            resolve(credentials);
          }
        });
      }),
  }),
  node: "https://xxx.region.aoss.amazonaws.com" // OpenSearch 域 URL
});
```
{% include copy.html %}

使用以下代码使用 AWS V3 SDK 进行身份验证：

```javascript
const { defaultProvider } = require('@aws-sdk/credential-provider-node'); // V3 SDK。
const { Client } = require('@opensearch-project/opensearch');
const { AwsSigv4Signer } = require('@opensearch-project/opensearch/aws');

const client = new Client({
  ...AwsSigv4Signer({
    region: 'us-east-1',
    service: 'es',  // 'aoss' 用于 OpenSearch Serverless
    // 必须返回一个解析为 AWS.Credentials 对象的 Promise。
    // 此函数用于在客户端启动时和凭据过期时获取凭据。
    // 客户端仅在凭据过期时刷新凭据。
    // 使用 AWS SDK V2 时，如果可用，将使用 Credentials.refreshPromise 刷新凭据。

    // AWS SDK V3 示例：
    getCredentials: () => {
      // 可以使用任何其他方法获取新的 Credentials 对象。
      const credentialsProvider = defaultProvider();
      return credentialsProvider();
    },
  }),
  node: 'https://search-xxx.region.es.amazonaws.com', // OpenSearch 域 URL
  // node: "https://xxx.region.aoss.amazonaws.com" 用于 OpenSearch Serverless
});
```
{% include copy.html %}

使用以下代码使用 AWS V3 SDK 对 Amazon OpenSearch Serverless 进行身份验证：

```javascript
const { defaultProvider } = require('@aws-sdk/credential-provider-node'); // V3 SDK。
const { Client } = require('@opensearch-project/opensearch');
const { AwsSigv4Signer } = require('@opensearch-project/opensearch/aws');

const client = new Client({
  ...AwsSigv4Signer({
    region: 'us-east-1',
    service: 'aoss',
    // 必须返回一个解析为 AWS.Credentials 对象的 Promise。
    // 此函数用于在客户端启动时和凭据过期时获取凭据。
    // 客户端仅在凭据过期时刷新凭据。
    // 使用 AWS SDK V2 时，如果可用，将使用 Credentials.refreshPromise 刷新凭据。

    // AWS SDK V3 示例：
    getCredentials: () => {
      // 可以使用任何其他方法获取新的 Credentials 对象。
      const credentialsProvider = defaultProvider();
      return credentialsProvider();
    },
  }),
  node: "https://xxx.region.aoss.amazonaws.com" // OpenSearch 域 URL
});
```
{% include copy.html %}

### 从 AWS Lambda 函数内部进行身份验证

在 AWS Lambda 函数中，在处理程序函数外部声明的对象会保留其初始化状态。有关更多信息，请参阅 [Lambda 执行环境](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)。因此，你必须在处理程序函数外部初始化 OpenSearch 客户端，以确保在后续调用中重用原始连接。这提高了效率，消除了每次创建新连接的需要。

在处理程序函数内部初始化客户端存在潜在风险，可能会遇到 `ConnectionError: getaddrinfo EMFILE error`。此错误发生在后续调用中创建多个连接时，超过了系统的文件描述符限制。

以下示例 AWS Lambda 函数代码演示了 OpenSearch 客户端的正确初始化：

```javascript
const { defaultProvider } = require('@aws-sdk/credential-provider-node'); // V3 SDK。
const { Client } = require('@opensearch-project/opensearch');
const { AwsSigv4Signer } = require('@opensearch-project/opensearch/aws');

const client = new Client({
  ...AwsSigv4Signer({
    region: 'us-east-1',
    service: 'es',  // 'aoss' 用于 OpenSearch Serverless
    // 必须返回一个解析为 AWS.Credentials 对象的 Promise。
    // 此函数用于在客户端启动时和凭据过期时获取凭据。
    // 客户端仅在凭据过期时刷新凭据。
    // 使用 AWS SDK V2 时，如果可用，将使用 Credentials.refreshPromise 刷新凭据。

    // AWS SDK V3 示例：
    getCredentials: () => {
      // 可以使用任何其他方法获取新的 Credentials 对象。
      const credentialsProvider = defaultProvider();
      return credentialsProvider();
    },
  }),
  node: 'https://search-xxx.region.es.amazonaws.com', // OpenSearch 域 URL
  // node: "https://xxx.region.aoss.amazonaws.com" 用于 OpenSearch Serverless
});

export const handler = async (event, context) => {
  const indexName = "books";

  const settings = {
    settings: {
      index: {
        number_of_shards: 4,
        number_of_replicas: 3,
      },
    },
  };

  // 使用已初始化的客户端
  const response = await client.indices.create({
    index: indexName,
    body: settings,
  });

};
```
{% include copy.html %}


## 创建索引

要创建 OpenSearch 索引，请使用 `indices.create()` 方法。你可以使用以下代码构建具有自定义设置的 JSON 对象：

```javascript
var index_name = "books";

var settings = {
  settings: {
    index: {
      number_of_shards: 4,
      number_of_replicas: 3,
    },
  },
};

var response = await client.indices.create({
  index: index_name,
  body: settings,
});
```
{% include copy.html %}

## 索引文档

你可以使用客户端的 `index` 方法将文档索引到 OpenSearch：

```javascript
var document = {
  title: "The Outsider",
  author: "Stephen King",
  year: "2018",
  genre: "Crime fiction",
};

var id = "1";

var response = await client.index({
  id: id,
  index: index_name,
  body: document,
  refresh: true,
});
```
{% include copy.html %}

## 搜索文档

搜索文档最简单的方法是构建查询字符串。以下代码使用 `match` 查询在 title 字段中搜索 "The Outsider"：

```javascript
var query = {
  query: {
    match: {
      title: {
        query: "The Outsider",
      },
    },
  },
};

var response = await client.search({
  index: index_name,
  body: query,
});
```
{% include copy.html %}

## 更新文档

你可以使用客户端的 `update` 方法更新文档：

```javascript
var response = await client.update({
  index: index_name,
  id: id,
  body: {
    doc: {
      // 在此处指定字段及其更新值
      field1: "new_value1",
      field2: "new_value2",
      // 根据需要添加更多字段
    }
  }
});
```
{% include copy.html %}

例如，以下代码更新由 `id` 指定的文档的 `genre` 字段并添加 `tv_adapted` 字段：

```javascript
var response = await client.update({
    index: index_name,
    id: id,
    body: {
      doc: {
        genre: "Detective fiction",
        tv_adapted: true
      }
    },
    refresh: true
  });
```
{% include copy.html %}

## 删除文档

你可以使用客户端的 `delete` 方法删除文档：

```javascript
var response = await client.delete({
  index: index_name,
  id: id,
});
```
{% include copy.html %}

## 删除索引

你可以使用 `indices.delete()` 方法删除索引：

```javascript
var response = await client.indices.delete({
  index: index_name,
});
```
{% include copy.html %}

## 示例程序

以下示例程序创建客户端、添加具有非默认设置的索引、插入文档、搜索文档、删除文档，然后删除索引：

```javascript
"use strict";

var host = "localhost";
var protocol = "https";
var port = 9200;
var auth = "admin:<custom-admin-password>"; // 仅用于测试。不要在代码中存储凭据。
var ca_certs_path = "/full/path/to/root-ca.pem";

// 如果不想使用 HTTP 基本身份验证，可以使用可选的客户端证书
// var client_cert_path = '/full/path/to/client.pem'
// var client_key_path = '/full/path/to/client-key.pem'

// 创建启用 SSL/TLS 的客户端
var { Client } = require("@opensearch-project/opensearch");
var fs = require("fs");
var client = new Client({
  node: protocol + "://" + auth + "@" + host + ":" + port,
  ssl: {
    ca: fs.readFileSync(ca_certs_path),
    // 如果使用的是与主机名不匹配的自签名证书，可以关闭证书验证（rejectUnauthorized: false）。
    // cert: fs.readFileSync(client_cert_path),
    // key: fs.readFileSync(client_key_path)
  },
});

async function search() {
  // 创建具有非默认设置的索引
  var index_name = "books";
  
  var settings = {
    settings: {
      index: {
        number_of_shards: 4,
        number_of_replicas: 3,
      },
    },
  };

  var response = await client.indices.create({
    index: index_name,
    body: settings,
  });

  console.log("Creating index:");
  console.log(response.body);

  // 向索引添加文档
  var document = {
    title: "The Outsider",
    author: "Stephen King",
    year: "2018",
    genre: "Crime fiction",
  };

  var id = "1";

  var response = await client.index({
    id: id,
    index: index_name,
    body: document,
    refresh: true,
  });

  console.log("Adding document:");
  console.log(response.body);

  // 搜索文档
  var query = {
    query: {
      match: {
        title: {
          query: "The Outsider",
        },
      },
    },
  };

  var response = await client.search({
    index: index_name,
    body: query,
  });

  console.log("Search results:");
  console.log(JSON.stringify(response.body.hits, null, "  "));

  // 更新文档
  var response = await client.update({
    index: index_name,
    id: id,
    body: {
      doc: {
        genre: "Detective fiction",
        tv_adapted: true
      }
    },
    refresh: true
  });

  // 搜索更新后的文档
  var query = {
    query: {
      match: {
        title: {
          query: "The Outsider",
        },
      },
    },
  };

  var response = await client.search({
    index: index_name,
    body: query,
  });

  console.log("Search results:");
  console.log(JSON.stringify(response.body.hits, null, "  "));

  // 删除文档
  var response = await client.delete({
    index: index_name,
    id: id,
  });

  console.log("Deleting document:");
  console.log(response.body);

  // 删除索引
  var response = await client.indices.delete({
    index: index_name,
  });

  console.log("Deleting index:");
  console.log(response.body);
}

search().catch(console.log);
```
{% include copy.html %}

## 熔断器

`memoryCircuitBreaker` 选项可用于防止响应负载过大而无法放入客户端可用的堆内存中导致的错误。

`memoryCircuitBreaker` 对象包含两个字段：

- `enabled`：用于打开或关闭熔断器的布尔值。默认为 `false`。
- `maxPercentage`：确定熔断器是否触发的阈值。有效值是 [0, 1] 范围内表示十进制百分比的浮点数。超出该范围的任何值都将修正为 `1.0`。

以下示例实例化一个启用熔断器且阈值设置为可用堆大小限制的 80% 的客户端：

```javascript
var client = new Client({
  memoryCircuitBreaker: {
    enabled: true,
    maxPercentage: 0.8,
  },
});
```
{% include copy.html %}
