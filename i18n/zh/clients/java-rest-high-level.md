---
layout: default
title: Java 高级 REST 客户端
nav_order: 20
---

# Java 高级 REST 客户端

OpenSearch Java 高级 REST 客户端已弃用。将在 OpenSearch 3.0.0 版本中移除支持。我们建议改用 [Java 客户端]({{site.url}}{{site.baseurl}}/clients/java/)。
{: .warning}

OpenSearch Java 高级 REST 客户端允许你通过 Java 方法和数据结构（而不是 HTTP 方法和 JSON）与 OpenSearch 集群和索引进行交互。

## 设置

要开始使用 OpenSearch Java 高级 REST 客户端，请确保项目的 `pom.xml` 文件中包含以下依赖项：

```
<dependency>
  <groupId>org.opensearch.client</groupId>
  <artifactId>opensearch-rest-high-level-client</artifactId>
  <version>{{site.opensearch_version}}</version>
</dependency>
```

现在你可以启动 OpenSearch 集群。OpenSearch 1.x 高级 REST 客户端与 1.x 版本的 OpenSearch 兼容。

## 安全配置

在 Java 应用程序中使用 REST 客户端之前，必须配置应用程序的信任库以连接到安全插件。如果你使用自签名证书或演示配置，可以使用以下命令创建自定义信任库并添加根证书颁发机构证书。

如果你使用来自受信任证书颁发机构（CA）的证书，则无需配置信任库。

```bash
keytool -import <path-to-cert> -alias <alias-to-call-cert> -keystore <truststore-name>
```

现在你可以将 Java 客户端指向信任库，并设置可以访问安全集群的基本身份验证凭据（请参阅下面的示例代码了解如何操作）。

如果在配置安全性时遇到问题，请参阅[常见问题]({{site.url}}{{site.baseurl}}/troubleshoot/index)和 [TLS 故障排除]({{site.url}}{{site.baseurl}}/troubleshoot/tls)。

## 示例程序

此代码示例使用 OpenSearch 默认配置附带的基本凭据。如果你在自己的 OpenSearch 集群中使用 OpenSearch Java 高级 REST 客户端，请确保更改代码以使用你自己的凭据。

```java
import org.apache.http.HttpHost;
import org.apache.http.auth.AuthScope;
import org.apache.http.auth.UsernamePasswordCredentials;
import org.apache.http.client.CredentialsProvider;
import org.apache.http.impl.client.BasicCredentialsProvider;
import org.apache.http.impl.nio.client.HttpAsyncClientBuilder;
import org.opensearch.action.admin.indices.delete.DeleteIndexRequest;
import org.opensearch.action.delete.DeleteRequest;
import org.opensearch.action.delete.DeleteResponse;
import org.opensearch.action.get.GetRequest;
import org.opensearch.action.get.GetResponse;
import org.opensearch.action.index.IndexRequest;
import org.opensearch.action.index.IndexResponse;
import org.opensearch.action.support.master.AcknowledgedResponse;
import org.opensearch.client.RequestOptions;
import org.opensearch.client.RestClient;
import org.opensearch.client.RestClientBuilder;
import org.opensearch.client.RestHighLevelClient;
import org.opensearch.client.indices.CreateIndexRequest;
import org.opensearch.client.indices.CreateIndexResponse;
import org.opensearch.common.settings.Settings;

import java.io.IOException;
import java.util.HashMap;

public class RESTClientSample {

  public static void main(String[] args) throws IOException {

    // 指向具有适当安全证书的信任库。
    System.setProperty("javax.net.ssl.trustStore", "/full/path/to/keystore");
    System.setProperty("javax.net.ssl.trustStorePassword", "password-to-keystore");

    // 建立使用基本身份验证的凭据。
    // 仅用于演示目的。不要在代码中指定凭据。
    final CredentialsProvider credentialsProvider = new BasicCredentialsProvider();

    credentialsProvider.setCredentials(AuthScope.ANY,
      new UsernamePasswordCredentials("admin", "admin"));

    // 创建客户端。
    RestClientBuilder builder = RestClient.builder(new HttpHost("localhost", 9200, "https"))
      .setHttpClientConfigCallback(new RestClientBuilder.HttpClientConfigCallback() {
        @Override
        public HttpAsyncClientBuilder customizeHttpClient(HttpAsyncClientBuilder httpClientBuilder) {
          return httpClientBuilder.setDefaultCredentialsProvider(credentialsProvider);
            }
          });
    RestHighLevelClient client = new RestHighLevelClient(builder);

    // 创建具有自定义设置和映射的非默认索引。
    CreateIndexRequest createIndexRequest = new CreateIndexRequest("custom-index");

    createIndexRequest.settings(Settings.builder() // 在设置中指定索引需要多少分片。
      .put("index.number_of_shards", 4)
      .put("index.number_of_replicas", 3)
      );
    // 为索引的映射创建一组映射。
    HashMap<String, String> typeMapping = new HashMap<String,String>();
    typeMapping.put("type", "integer");
    HashMap<String, Object> ageMapping = new HashMap<String, Object>();
    ageMapping.put("age", typeMapping);
    HashMap<String, Object> mapping = new HashMap<String, Object>();
    mapping.put("properties", ageMapping);
    createIndexRequest.mapping(mapping);
    CreateIndexResponse createIndexResponse = client.indices().create(createIndexRequest, RequestOptions.DEFAULT);

    // 向索引添加数据。
    IndexRequest request = new IndexRequest("custom-index"); // 向我们创建的 custom-index 添加文档。
    request.id("1"); // 为文档分配 ID。

    HashMap<String, String> stringMapping = new HashMap<String, String>();
    stringMapping.put("message:", "Testing Java REST client");
    request.source(stringMapping); // 将内容放入索引的源。
    IndexResponse indexResponse = client.index(request, RequestOptions.DEFAULT);

    // 获取文档
    GetRequest getRequest = new GetRequest("custom-index", "1");
    GetResponse response = client.get(getRequest, RequestOptions.DEFAULT);

    System.out.println(response.getSourceAsString());

    // 删除文档
    DeleteRequest deleteDocumentRequest = new DeleteRequest("custom-index", "1"); // 索引名称后跟 ID。
    DeleteResponse deleteResponse = client.delete(deleteDocumentRequest, RequestOptions.DEFAULT);

    // 删除索引
    DeleteIndexRequest deleteIndexRequest = new DeleteIndexRequest("custom-index"); // 索引名称。
    AcknowledgedResponse deleteIndexResponse = client.indices().delete(deleteIndexRequest, RequestOptions.DEFAULT);

    client.close();
  }
}
```

## Elasticsearch OSS Java 高级 REST 客户端

我们建议使用 OpenSearch 客户端连接到 OpenSearch 集群，但如果必须使用 Elasticsearch OSS Java 高级 REST 客户端，Elasticsearch OSS 客户端的 7.10.2 版本也可以与 1.x 版本的 OpenSearch 兼容。

### 迁移到 OpenSearch Java 高级 REST 客户端

从 Elasticsearch OSS 客户端迁移到 OpenSearch 高级 REST 客户端很简单，只需将 Maven 依赖项更改为引用 [OpenSearch 的依赖项](#设置)即可。

之后，将所有 `org.elasticsearch` 的引用更改为 `org.opensearch`，你就可以开始向 OpenSearch 集群提交请求了。
