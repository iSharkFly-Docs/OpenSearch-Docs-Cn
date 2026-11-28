---
layout: default
title: .NET 低级客户端
nav_order: 30
has_children: false
parent: .NET 客户端
---

# .NET 低级客户端 (OpenSearch.Net)

OpenSearch.Net 是一个低级 .NET 客户端，提供与 OpenSearch 通信的基础层。它没有依赖项，可以处理轮询负载均衡、传输以及基本的请求/响应周期。OpenSearch.Net 包含所有 OpenSearch API 端点作为方法。使用 OpenSearch.Net 时，你需要自己构建查询。

本入门指南说明了如何连接到 OpenSearch、索引文档和运行查询。有关客户端源代码，请参阅 [opensearch-net 仓库](https://github.com/opensearch-project/opensearch-net)。

## 稳定版本

本文档反映了 [GitHub 仓库](https://github.com/opensearch-project/opensearch-net)中可用的最新更新，可能包含当前稳定版本中不可用的更改。NuGet 中当前的稳定版本是 [1.2.0](https://www.nuget.org/packages/OpenSearch.Net.Auth.AwsSigV4/1.2.0)。

## 示例

以下示例说明了如何连接到 OpenSearch、索引文档以及对数据进行查询。它使用 Student 类来表示一个学生，相当于索引中的一个文档。

```cs
public class Student
{
    public int Id { get; init; }
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int GradYear { get; init; }
    public double Gpa { get; init; }
}
```
{% include copy.html %}

## 安装 Opensearch.Net 客户端

要安装 Opensearch.Net，请下载 [Opensearch.Net NuGet 包](https://www.nuget.org/packages/OpenSearch.Net)并将其添加到���选择的 IDE 中的项目中。在 Microsoft Visual Studio 中，请按照以下步骤操作：
- 在**解决方案资源管理器**面板中，右键单击你的解决方案或项目，然后选择**管理解决方案的 NuGet 包**。
- 搜索 OpenSearch.Net NuGet 包，然后选择**安装**。

或者，你可以将 OpenSearch.Net 添加到你的 .csproj 文件中：

```xml
<Project>
  ...
  <ItemGroup>
    <PackageReference Include="Opensearch.Net" Version="1.0.0" />
  </ItemGroup>
</Project>
```
{% include copy.html %}

## 连接到 OpenSearch

创建 OpenSearchLowLevelClient 对象时使用默认构造函数连接到默认的 OpenSearch 主机（`http://localhost:9200`）。

```cs
var client  = new OpenSearchLowLevelClient();
```
{% include copy.html %}

要通过具有已知地址的单个节点连接到 OpenSearch 集群，请创建一个具有该地址的 ConnectionConfiguration 对象并将其传递给 OpenSearch.Net 构造函数：

```cs
var nodeAddress = new Uri("http://myserver:9200");
var config = new ConnectionConfiguration(nodeAddress);
var client = new OpenSearchLowLevelClient(config);
```
{% include copy.html %}

你还可以使用[连接池]({{site.url}}{{site.baseurl}}/clients/dot-net-conventions#connection-pools)来管理集群中的节点。此外，你可以设置连接配置以让 OpenSearch 返回格式化的 JSON 响应。

```cs
var uri = new Uri("http://localhost:9200");
var connectionPool = new SingleNodeConnectionPool(uri);
var settings = new ConnectionConfiguration(connectionPool).PrettyJson();
var client = new OpenSearchLowLevelClient(settings);
```
{% include copy.html %}

要使用多个节点连接到 OpenSearch 集群，请创建一个包含其地址的连接池。在此示例中，使用 [`SniffingConnectionPool`]({{site.url}}{{site.baseurl}}/clients/dot-net-conventions#connection-pools)，因为它会跟踪从集群中移除或添加的节点，因此最适合自动扩展的集群。

```cs
var uris = new[]
{
    new Uri("http://localhost:9200"),
    new Uri("http://localhost:9201"),
    new Uri("http://localhost:9202")
};
var connectionPool = new SniffingConnectionPool(uris);
var settings = new ConnectionConfiguration(connectionPool).PrettyJson();
var client = new OpenSearchLowLevelClient(settings);
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Service

以下示例说明如何连接到 Amazon OpenSearch Service：

```cs
using OpenSearch.Client;
using OpenSearch.Net.Auth.AwsSigV4;

namespace Application
{
    class Program
    {
        static void Main(string[] args)
        {
            var endpoint = new Uri("https://search-xxx.region.es.amazonaws.com");
            var connection = new AwsSigV4HttpConnection(RegionEndpoint.APSoutheast2, service: AwsSigV4HttpConnection.OpenSearchService);
            var config = new ConnectionSettings(endpoint, connection);
            var client = new OpenSearchClient(config);

            Console.WriteLine($"{client.RootNodeInfo().Version.Distribution}: {client.RootNodeInfo().Version.Number}");
        }
    }
}
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Serverless

以下示例说明如何连接到 Amazon OpenSearch Serverless 服务：

```cs
using OpenSearch.Client;
using OpenSearch.Net.Auth.AwsSigV4;

namespace Application
{
    class Program
    {
        static void Main(string[] args)
        {
            var endpoint = new Uri("https://search-xxx.region.aoss.amazonaws.com");
            var connection = new AwsSigV4HttpConnection(RegionEndpoint.APSoutheast2, service: AwsSigV4HttpConnection.OpenSearchServerlessService);
            var config = new ConnectionSettings(endpoint, connection);
            var client = new OpenSearchClient(config);

            Console.WriteLine($"{client.RootNodeInfo().Version.Distribution}: {client.RootNodeInfo().Version.Number}");
        }
    }
}
```
{% include copy.html %}


## 使用 ConnectionSettings

`ConnectionConfiguration` 用于向 OpenSearch.Net 客户端传递配置选项。`ConnectionSettings` 继承自 `ConnectionConfiguration` 并提供额外的配置选项。
以下示例使用 `ConnectionSettings` 来：
- 为不指定索引名称的请求设置默认索引名称。
- 启用 gzip 压缩的请求和响应。
- 通知 OpenSearch 返回格式化的 JSON。
- 将字段名称转换为小写。

```cs
var uri = new Uri("http://localhost:9200");
var connectionPool = new SingleNodeConnectionPool(uri);
var settings = new ConnectionSettings(connectionPool)
    .DefaultIndex("students")
    .EnableHttpCompression()
    .PrettyJson()
    .DefaultFieldNameInferrer(f => f.ToLower());

var client = new OpenSearchLowLevelClient(settings);
```
{% include copy.html %}

## 索引单个文档

要索引文档，首先需要创建 Student 类的实例：

```cs
var student = new Student { 
    Id = 100, 
    FirstName = "Paulo", 
    LastName = "Santos", 
    Gpa = 3.93, 
    GradYear = 2021 
};
```
{% include copy.html %}

或者，你可以使用匿名类型创建 Student 实例：

```cs
var student = new { 
    Id = 100, 
    FirstName = "Paulo", 
    LastName = "Santos", 
    Gpa = 3.93, 
    GradYear = 2021 
};
```
{% include copy.html %}

接下来，使用 `Index` 方法将此 Student 上传到 `students` 索引中：

```cs
var response = client.Index<StringResponse>("students", "100", 
                                PostData.Serializable(student));
Console.WriteLine(response.Body);
```
{% include copy.html %}

`Index` 方法的泛型类型参数指定响应体类型。在上面的示例中，响应是字符串。

## 使用 Bulk API 索引多个文档

要索引多个文档，请使用 Bulk API 将多个操作捆绑到一个请求中：

```cs
var studentArray = new object[]
{
    new {index = new { _index = "students", _type = "_doc", _id = "200"}},
    new {   Id = 200, 
            FirstName = "Shirley", 
            LastName = "Rodriguez", 
            Gpa = 3.91, 
            GradYear = 2019
    },
    new {index = new { _index = "students", _type = "_doc", _id = "300"}},
    new {   Id = 300, 
            FirstName = "Nikki", 
            LastName = "Wolf", 
            Gpa = 3.87, 
            GradYear = 2020
    }
};

var manyResponse = client.Bulk<StringResponse>(PostData.MultiJson(studentArray));
```
{% include copy.html %}

你可以在接受请求体的 API 中将请求体作为匿名对象、字符串、字节数组或流发送。对于接受多行 JSON 的 API，你可以像上面的示例一样将请求体作为字节列表或对象列表发送。`PostData` 类具有以所有这些形式发送请求体的静态方法。

## 搜索文档

要构建 Query DSL 查询，请在请求体中使用匿名类型。以下查询搜索 2021 年毕业的所有学生：

```cs
var searchResponseLow = client.Search<StringResponse>("students",
    PostData.Serializable(
    new
    {
        from = 0,
        size = 20,

        query = new
        {
            term = new
            {
                gradYear = new
                {
                    value = 2019
                }
            }
        }
    })); 

Console.WriteLine(searchResponseLow.Body);
```
{% include copy.html %}

或者，你可以使用字符串构建请求。使用字符串时，你必须转义 `"` 字符：

```cs
var searchResponse = client.Search<StringResponse>("students",
    @" {
    ""query"":
        {
            ""match"":
            {
                ""lastName"":
                {
                    ""query"": ""Santos""
                }
            }
        }
    }");

Console.WriteLine(searchResponse.Body);
```
{% include copy.html %}

## 异步使用 OpenSearch.Net 方法

对于需要异步代码的应用程序，OpenSearch.Client 中的所有方法调用都有异步对应方法：

```cs
// 同步方法
var response = client.Index<StringResponse>("students", "100", 
                                PostData.Serializable(student));

// 异步方法
var response = client.IndexAsync<StringResponse>("students", "100", 
                                    PostData.Serializable(student));
```
{% include copy.html %}

## 处理异常

默认情况下，当操作不成功时，OpenSearch.Net 不会抛出异常。特别是，如果响应状态码具有此请求的预期值之一，OpenSearch.Net 不会抛出异常。例如，以下查询在不存在的索引中搜索文档：

```cs
var searchResponse = client.Search<StringResponse>("students1",
    @" {
    ""query"":
        {
            ""match"":
            {
                ""lastName"":
                {
                    ""query"": ""Santos""
                }
            }
        }
    }");

Console.WriteLine(searchResponse.Body);
```
{% include copy.html %}

响应包含错误状态码 404，这是搜索请求的预期错误码之一，因此不会抛出异常。你可以在 `status` 字段中看到状态码：

```json
{
  "error" : {
    "root_cause" : [
      {
        "type" : "index_not_found_exception",
        "reason" : "no such index [students1]",
        "index" : "students1",
        "resource.id" : "students1",
        "resource.type" : "index_or_alias",
        "index_uuid" : "_na_"
      }
    ],
    "type" : "index_not_found_exception",
    "reason" : "no such index [students1]",
    "index" : "students1",
    "resource.id" : "students1",
    "resource.type" : "index_or_alias",
    "index_uuid" : "_na_"
  },
  "status" : 404
}
```

要配置 OpenSearch.Net 抛出异常，请在 `ConnectionConfiguration` 上启用 `ThrowExceptions()` 设置：

```cs
var uri = new Uri("http://localhost:9200");
var connectionPool = new SingleNodeConnectionPool(uri);
var settings = new ConnectionConfiguration(connectionPool)
                        .PrettyJson().ThrowExceptions();
var client = new OpenSearchLowLevelClient(settings);
```
{% include copy.html %}

你可以使用响应对象的以下属性来确定响应是否成功：

```cs
Console.WriteLine("Success: " + searchResponse.Success);
Console.WriteLine("SuccessOrKnownError: " + searchResponse.SuccessOrKnownError);
Console.WriteLine("Original Exception: " + searchResponse.OriginalException);
```

- `Success` 在响应码在 2xx 范围内或响应码具有此请求的预期值之一时返回 true。
- `SuccessOrKnownError` 在响应成功或响应码在 400–501 或 505–599 范围内时返回 true。如果 SuccessOrKnownError 为 true，则不会重试请求。
- `OriginalException` 保存不成功响应的原始异常。

## 示例程序

以下程序创建索引、索引数据并搜索文档。

```cs
using OpenSearch.Net;
using OpenSearch.Client;

namespace NetClientProgram;

internal class Program
{
    public static void Main(string[] args)
    {
        // 创建具有自定义设置的客户端
        var uri = new Uri("http://localhost:9200");
        var connectionPool = new SingleNodeConnectionPool(uri);
        var settings = new ConnectionSettings(connectionPool)
            .PrettyJson();
        var client = new OpenSearchLowLevelClient(settings);


        Console.WriteLine("Indexing one student......");
        var student = new Student { 
            Id = 100, 
            FirstName = "Paulo", 
            LastName = "Santos", 
            Gpa = 3.93, 
            GradYear = 2021 };
        var response = client.Index<StringResponse>("students", "100",  
                                        PostData.Serializable(student));
        Console.WriteLine(response.Body);

        Console.WriteLine("Indexing many students......");
        var studentArray = new object[]
        {
            new { index = new { _index = "students", _type = "_doc", _id = "200"}},
            new {
                Id = 200, 
                FirstName = "Shirley", 
                LastName = "Rodriguez", 
                Gpa = 3.91, 
                GradYear = 2019},
            new { index = new { _index = "students", _type = "_doc", _id = "300"}},
            new {
                Id = 300, 
                FirstName = "Nikki", 
                LastName = "Wolf", 
                Gpa = 3.87, 
                GradYear = 2020}
        };

        var manyResponse = client.Bulk<StringResponse>(PostData.MultiJson(studentArray));

        Console.WriteLine(manyResponse.Body);


        Console.WriteLine("Searching for students who graduated in 2019......");
        var searchResponseLow = client.Search<StringResponse>("students",
            PostData.Serializable(
            new
            {
                from = 0,
                size = 20,

                query = new
                {
                    term = new
                    {
                        gradYear = new
                        {
                            value = 2019
                        }
                    }
                }
            }));

        Console.WriteLine(searchResponseLow.Body);

        Console.WriteLine("Searching for a student with the last name Santos......");

        var searchResponse = client.Search<StringResponse>("students",
            @" {
            ""query"":
                {
                    ""match"":
                    {
                        ""lastName"":
                        {
                            ""query"": ""Santos""
                        }
                    }
                }
            }");

        Console.WriteLine(searchResponse.Body);
    }
}
```
{% include copy.html %}
