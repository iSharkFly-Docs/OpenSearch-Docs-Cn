---
layout: default
title: Go 客户端
nav_order: 50
---

# Go 客户端

OpenSearch Go 客户端允许你将 Go 应用程序与 OpenSearch 集群中的数据连接起来。本入门指南说明了如何连接到 OpenSearch、索引文档和运行查询。有关客户端的完整 API 文档和其他示例，请参阅 [Go 客户端 API 文档](https://pkg.go.dev/github.com/opensearch-project/opensearch-go/v2)。

有关客户端源代码，请参阅 [opensearch-go 仓库](https://github.com/opensearch-project/opensearch-go)。


## 设置

如果你要开始一个新项目，请运行以下命令创建一个新模块：

```go
go mod init <mymodulename>
```
{% include copy.html %}

要将 Go 客户端添加到你的项目中，像导入任何其他模块一样导入它：

```go
go get github.com/opensearch-project/opensearch-go
```
{% include copy.html %}

## 连接到 OpenSearch

要连接到默认的 OpenSearch 主机，如果你使用安全插件，请创建一个地址为 `https://localhost:9200` 的客户端对象：

```go
client, err := opensearch.NewClient(opensearch.Config{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{InsecureSkipVerify: true},
        },
        Addresses: []string{"https://localhost:9200"},
        Username:  "admin", // 仅用于测试。不要在代码中存储凭据。
        Password:  "admin",
    })
```
{% include copy.html %}

如果你不使用安全插件，请创建一个地址为 `http://localhost:9200` 的客户端对象：

```go
client, err := opensearch.NewClient(opensearch.Config{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{InsecureSkipVerify: true},
        },
        Addresses: []string{"http://localhost:9200"},
    })
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Service

以下示例说明如何连接到 Amazon OpenSearch Service：

```go
package main

import (
	"context"
	"log"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	opensearch "github.com/opensearch-project/opensearch-go/v2"
	opensearchapi "github.com/opensearch-project/opensearch-go/v2/opensearchapi"
	requestsigner "github.com/opensearch-project/opensearch-go/v2/signer/awsv2"
)

const endpoint = "" // 例如 https://opensearch-domain.region.com 或 Amazon OpenSearch Serverless 端点

func main() {
	ctx := context.Background()

	awsCfg, err := config.LoadDefaultConfig(ctx,
		config.WithRegion("<AWS_REGION>"),
		config.WithCredentialsProvider(
			getCredentialProvider("<AWS_ACCESS_KEY>", "<AWS_SECRET_ACCESS_KEY>", "<AWS_SESSION_TOKEN>"),
		),
	)
	if err != nil {
		log.Fatal(err) // 在生产就绪的应用程序中不要使用 log.fatal。
	}

	// 创建 AWS 请求签名器并使用默认配置文件夹或环境变量加载 AWS 配置。
	signer, err := requestsigner.NewSignerWithService(awsCfg, "es")
	if err != nil {
		log.Fatal(err) // 在生产就绪的应用程序中不要使用 log.fatal。
	}

	// 创建 opensearch 客户端并使用请求签名器
	client, err := opensearch.NewClient(opensearch.Config{
		Addresses: []string{endpoint},
		Signer:    signer,
	})
	if err != nil {
		log.Fatal("client creation err", err)
	}
}

func getCredentialProvider(accessKey, secretAccessKey, token string) aws.CredentialsProviderFunc {
	return func(ctx context.Context) (aws.Credentials, error) {
		c := &aws.Credentials{
			AccessKeyID:     accessKey,
			SecretAccessKey: secretAccessKey,
			SessionToken:    token,
		}
		return *c, nil
	}
}
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Serverless

以下示例说明如何连接到 Amazon OpenSearch Serverless 服务：

```go
package main

import (
	"context"
	"log"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	opensearch "github.com/opensearch-project/opensearch-go/v2"
	opensearchapi "github.com/opensearch-project/opensearch-go/v2/opensearchapi"
	requestsigner "github.com/opensearch-project/opensearch-go/v2/signer/awsv2"
)

const endpoint = "" // 例如 https://opensearch-domain.region.com 或 Amazon OpenSearch Serverless 端点

func main() {
	ctx := context.Background()

	awsCfg, err := config.LoadDefaultConfig(ctx,
		config.WithRegion("<AWS_REGION>"),
		config.WithCredentialsProvider(
			getCredentialProvider("<AWS_ACCESS_KEY>", "<AWS_SECRET_ACCESS_KEY>", "<AWS_SESSION_TOKEN>"),
		),
	)
	if err != nil {
		log.Fatal(err) // 在生产就绪的应用程序中不要使用 log.fatal。
	}

	// 创建 AWS 请求签名器并使用默认配置文件夹或环境变量加载 AWS 配置。
	signer, err := requestsigner.NewSignerWithService(awsCfg, "aoss")
	if err != nil {
		log.Fatal(err) // 在生产就绪的应用程序中不要使用 log.fatal。
	}

	// 创建 opensearch 客户端并使用请求签名器
	client, err := opensearch.NewClient(opensearch.Config{
		Addresses: []string{endpoint},
		Signer:    signer,
	})
	if err != nil {
		log.Fatal("client creation err", err)
	}
}

func getCredentialProvider(accessKey, secretAccessKey, token string) aws.CredentialsProviderFunc {
	return func(ctx context.Context) (aws.Credentials, error) {
		c := &aws.Credentials{
			AccessKeyID:     accessKey,
			SecretAccessKey: secretAccessKey,
			SessionToken:    token,
		}
		return *c, nil
	}
}
```
{% include copy.html %}

Go 客户端构造函数接受 `opensearch.Config{}` 类型，可以使用 OpenSearch 节点地址列表或用户名和密码组合等选项进行自定义。

要连接到多个 OpenSearch 节点，请在 `Addresses` 参数中指定它们：

```go
var (
    urls = []string{"http://localhost:9200", "http://localhost:9201", "http://localhost:9202"}
)

client, err := opensearch.NewClient(opensearch.Config{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{InsecureSkipVerify: true},
        },
        Addresses: urls,
})
```
{% include copy.html %}

Go 客户端默认最多重试请求三次。要自定义重试次数，请设置 `MaxRetries` 参数。此外，你可以通过设置 `RetryOnStatus` 参数来更改重试请求的响应码列表。以下代码片段创建一个具有自定义 `MaxRetries` 和 `RetryOnStatus` 值的新 Go 客户端：

```go
client, err := opensearch.NewClient(opensearch.Config{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{InsecureSkipVerify: true},
        },
        Addresses: []string{"http://localhost:9200"},
        MaxRetries: 5,
        RetryOnStatus: []int{502, 503, 504},
    })
```
{% include copy.html %}

## 创建索引

要创建 OpenSearch 索引，请使用 `IndicesCreateRequest` 方法。你可以使用以下代码构建具有自定义设置的 JSON 对象：

```go
settings := strings.NewReader(`{
    'settings': {
        'index': {
            'number_of_shards': 1,
            'number_of_replicas': 0
            }
        }
    }`)

res := opensearchapi.IndicesCreateRequest{
    Index: "go-test-index1", 
    Body:  settings,
}
```
{% include copy.html %}

## 索引文档

你可以使用 `IndexRequest` 方法将文档索引到 OpenSearch：

```go
document := strings.NewReader(`{
    "title": "Moneyball",
    "director": "Bennett Miller",
    "year": "2011"
}`)

docId := "1"
req := opensearchapi.IndexRequest{
    Index:      "go-test-index1",
    DocumentID: docId,
    Body:       document,
}
insertResponse, err := req.Do(context.Background(), client)
```
{% include copy.html %}

## 执行批量操作

你可以使用客户端的 `Bulk` 方法同时执行多个操作。这些操作可以是相同类型或不同类型。

```go
blk, err := client.Bulk(
		strings.NewReader(`
    { "index" : { "_index" : "go-test-index1", "_id" : "2" } }
    { "title" : "Interstellar", "director" : "Christopher Nolan", "year" : "2014"}
    { "create" : { "_index" : "go-test-index1", "_id" : "3" } }
    { "title" : "Star Trek Beyond", "director" : "Justin Lin", "year" : "2015"}
    { "update" : {"_id" : "3", "_index" : "go-test-index1" } }
    { "doc" : {"year" : "2016"} }
`),
	)
```
{% include copy.html %}

## 搜索文档

搜索文档最简单的方法是构建查询字符串。以下代码使用 `multi_match` 查询在 title 和 director 字段中搜索 "miller"。它会提升 title 字段中出现 "miller" 的文档的相关性：

```go
content := strings.NewReader(`{
    "size": 5,
    "query": {
        "multi_match": {
        "query": "miller",
        "fields": ["title^2", "director"]
        }
    }
}`)

search := opensearchapi.SearchRequest{
    Index: []string{"go-test-index1"},
    Body: content,
}

searchResponse, err := search.Do(context.Background(), client)
```
{% include copy.html %}

## 删除文档

你可以使用 `DeleteRequest` 方法删除文档：

```go
delete := opensearchapi.DeleteRequest{
    Index:      "go-test-index1",
    DocumentID: "1",
}

deleteResponse, err := delete.Do(context.Background(), client)
```
{% include copy.html %}

## 删除索引

你可以使用 `IndicesDeleteRequest` 方法删除索引：

```go
deleteIndex := opensearchapi.IndicesDeleteRequest{
    Index: []string{"go-test-index1"},
}

deleteIndexResponse, err := deleteIndex.Do(context.Background(), client)
```
{% include copy.html %}

## 示例程序

以下示例程序创建客户端、添加具有非默认设置的索引、插入文档、执行批量操作、搜索文档、删除文档，然后删除索引：

```go
package main
import (
    "os"
    "context"
    "crypto/tls"
    "fmt"
    opensearch "github.com/opensearch-project/opensearch-go"
    opensearchapi "github.com/opensearch-project/opensearch-go/opensearchapi"
    "net/http"
    "strings"
)
const IndexName = "go-test-index1"
func main() {
    // 初始化启用 SSL/TLS 的客户端。
    client, err := opensearch.NewClient(opensearch.Config{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{InsecureSkipVerify: true},
        },
        Addresses: []string{"https://localhost:9200"},
        Username:  "admin", // 仅用于测试。不要在代码中存储凭据。
        Password:  "admin",
    })
    if err != nil {
        fmt.Println("cannot initialize", err)
        os.Exit(1)
    }

    // 在控制台打印 OpenSearch 版本信息。
    fmt.Println(client.Info())

    // 定义索引设置。
    settings := strings.NewReader(`{
     'settings': {
       'index': {
            'number_of_shards': 1,
            'number_of_replicas': 2
            }
          }
     }`)

    // 创建具有非默认设置的索引。
    res := opensearchapi.IndicesCreateRequest{
        Index: IndexName, 
        Body:  settings,
    }
    fmt.Println("Creating index")
    fmt.Println(res)

    // 向索引添加文档。
    document := strings.NewReader(`{
        "title": "Moneyball",
        "director": "Bennett Miller",
        "year": "2011"
    }`)

    docId := "1"
    req := opensearchapi.IndexRequest{
        Index:      IndexName,
        DocumentID: docId,
        Body:       document,
    }
    insertResponse, err := req.Do(context.Background(), client)
    if err != nil {
        fmt.Println("failed to insert document ", err)
        os.Exit(1)
    }
    fmt.Println("Inserting a document")
    fmt.Println(insertResponse)
    defer insertResponse.Body.Close()
   
    // 执行批量操作。
    blk, err := client.Bulk(
		strings.NewReader(`
    { "index" : { "_index" : "go-test-index1", "_id" : "2" } }
    { "title" : "Interstellar", "director" : "Christopher Nolan", "year" : "2014"}
    { "create" : { "_index" : "go-test-index1", "_id" : "3" } }
    { "title" : "Star Trek Beyond", "director" : "Justin Lin", "year" : "2015"}
    { "update" : {"_id" : "3", "_index" : "go-test-index1" } }
    { "doc" : {"year" : "2016"} }
`),
	)

    if err != nil {
        fmt.Println("failed to perform bulk operations", err)
        os.Exit(1)
    }
    fmt.Println("Performing bulk operations")
    fmt.Println(blk)

    // 搜索文档。
    content := strings.NewReader(`{
       "size": 5,
       "query": {
           "multi_match": {
           "query": "miller",
           "fields": ["title^2", "director"]
           }
      }
    }`)

    search := opensearchapi.SearchRequest{
        Index: []string{IndexName},
        Body: content,
    }

    searchResponse, err := search.Do(context.Background(), client)
    if err != nil {
        fmt.Println("failed to search document ", err)
        os.Exit(1)
    }
    fmt.Println("Searching for a document")
    fmt.Println(searchResponse)
    defer searchResponse.Body.Close()

    // 删除文档。
    delete := opensearchapi.DeleteRequest{
        Index:      IndexName,
        DocumentID: docId,
    }

    deleteResponse, err := delete.Do(context.Background(), client)
    if err != nil {
        fmt.Println("failed to delete document ", err)
        os.Exit(1)
    }
    fmt.Println("Deleting a document")
    fmt.Println(deleteResponse)
    defer deleteResponse.Body.Close()

    // 删除之前创建的索引。
    deleteIndex := opensearchapi.IndicesDeleteRequest{
        Index: []string{IndexName},
    }

    deleteIndexResponse, err := deleteIndex.Do(context.Background(), client)
    if err != nil {
        fmt.Println("failed to delete index ", err)
        os.Exit(1)
    }
    fmt.Println("Deleting the index")
    fmt.Println(deleteIndexResponse)
    defer deleteIndexResponse.Body.Close()
}
```
{% include copy.html %}
