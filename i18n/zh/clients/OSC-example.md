---
layout: default
title: 高级 .NET 客户端的更多高级功能
nav_order: 12
has_children: false
parent: .NET 客户端
---

# 高级 .NET 客户端的更多高级功能 (OpenSearch.Client)

以下示例说明了 OpenSearch.Client 的更多高级功能。有关简单示例，请参阅[入门指南]({{site.url}}{{site.baseurl}}/clients/OSC-dot-net/)。此示例使用以下 Student 类。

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

## 映射

OpenSearch 使用动态映射来推断被索引文档的字段类型。但是，为了对文档的模式有更多控制，你可以向 OpenSearch 传递显式映射。你可以在此映射中为文档的部分或全部字段定义数据类型。

类似地，OpenSearch.Client 使用自动映射根据类属性的类型推断字段数据类型。要使用自动映射，请使用 AutoMap 的默认构造函数创建 `students` 索引：

```cs
var createResponse = await osClient.Indices.CreateAsync("students",
    c => c.Map(m => m.AutoMap<Student>()));
```
{% include copy.html %}

如果使用自动映射，Id 和 GradYear 被映射为整数，Gpa 被映射为双精度浮点数，FirstName 和 LastName 被映射为带有 keyword 子字段的文本。如果你想搜索 FirstName 和 LastName 并且只允许区分大小写的完全匹配，你可以通过将这些字段映射为仅 keyword 来抑制分析。在 Query DSL 中，你可以使用以下查询来完成此操作：

```json
PUT students
{
  "mappings" : {
    "properties" : {
      "firstName" : {
        "type" : "keyword"
      },
      "lastName" : {
        "type" : "keyword"
      }
    }
  }
}
```

在 OpenSearch.Client 中，你可以使用流式 lambda 语法将这些字段标记为 keyword：

```cs
var createResponse = await osClient.Indices.CreateAsync(index,
                c => c.Map(m => m.AutoMap<Student>()
                .Properties<Student>(p => p
                .Keyword(k => k.Name(f => f.FirstName))
                .Keyword(k => k.Name(f => f.LastName)))));
```
{% include copy.html %}

## 设置

除了映射之外，你还可以在创建索引时指定设置，如主分片和副本分片的数量。以下查询将主分片数设置为 1，副本分片数设置为 2：

```json
PUT students
{
  "mappings" : {
    "properties" : {
      "firstName" : {
        "type" : "keyword"
      },
      "lastName" : {
        "type" : "keyword"
      }
    }
  }, 
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 2
  }
}
```

在 OpenSearch.Client 中，上述查询的等效形式如下：

```cs
var createResponse = await osClient.Indices.CreateAsync(index,
                            c => c.Map(m => m.AutoMap<Student>()
                            .Properties<Student>(p => p
                            .Keyword(k => k.Name(f => f.FirstName))
                            .Keyword(k => k.Name(f => f.LastName))))
                            .Settings(s => s.NumberOfShards(1).NumberOfReplicas(2)));
```
{% include copy.html %}

## 使用 Bulk API 索引多个文档

除了使用 `Index` 和 `IndexDocument` 索引单个文档以及使用 `IndexMany` 索引多个文档之外，你还可以使用 `Bulk` 或 `BulkAll` 获得对文档索引的更多控制。单独索引文档效率低下，因为它为每个发送的文档创建一个 HTTP 请求。BulkAll 辅助方法使你无需处理重试、分块或退避请求功能。它会在请求失败时自动重试，在服务器宕机时退避，并控制在一个 HTTP 请求中发送多少文档。

在以下示例中，`BulkAll` 配置了索引名称、退避重试次数和退避时间。此外，最大并行度设置控制包含数据的并行 HTTP 请求数。最后，size 参数指示在一个 HTTP 请求中发送多少文档。

我们建议在生产环境中将 size 设置为 100–1000 个文档。
{: .tip}

`BulkAll` 接受数据流并返回一个 Observable，你可以使用它来观察后台操作。

```cs
var bulkAll = osClient.BulkAll(ReadData(), r => r
            .Index(index)
            .BackOffRetries(2)
            .BackOffTime("30s")
            .MaxDegreeOfParallelism(4)
            .Size(100));
```
{% include copy.html %}

## 使用布尔查询搜索

OpenSearch.Client 公开了完整的 OpenSearch 查询功能。除了使用 match 查询的简单搜索外，你还可以创建更复杂的布尔查询来搜索 2022 年毕业的学生并按姓氏排序。在下面的示例中，搜索限制为 10 个文档，并使用 scroll API 控制结果的分页。

```cs
var gradResponse = await osClient.SearchAsync<Student>(s => s
                        .Index(index)
                        .From(0)
                        .Size(10)
                        .Scroll("1m")
                        .Query(q => q
                        .Bool(b => b
                        .Filter(f => f
                        .Term(t => t.Field(fld => fld.GradYear).Value(2022)))))
                        .Sort(srt => srt.Ascending(f => f.LastName)));
```
{% include copy.html %}

响应包含 Documents 属性，其中包含来自 OpenSearch 的匹配文档。数据以 Student 类型的反序列化 JSON 对象的形式存在，因此你可以以强类型的方式访问它们的属性。所有序列化和反序列化都由 OpenSearch.Client 处理。

## 聚合

OpenSearch.Client 包含完整的 OpenSearch 查询功能，包括聚合。除了将搜索结果分组到桶中（例如，按 GPA 范围分组学生）之外，你还可以计算总和或平均值等指标。以下查询计算索引中所有学生的平均 GPA。

将 Size 设置为 0 意味着 OpenSearch 只返回聚合，不返回实际文档。
{: .tip}

```cs
var aggResponse = await osClient.SearchAsync<Student>(s => s
                                .Index(index)
                                .Size(0)
                                .Aggregations(a => a
                                .Average("average gpa", 
                                            avg => avg.Field(fld => fld.Gpa))));
```
{% include copy.html %}

## 创建索引和索引数据的示例程序

以下程序创建索引，从逗号分隔的文件中读取学生记录流，并将此数据索引到 OpenSearch 中。

```cs
using OpenSearch.Client;

namespace NetClientProgram;

internal class Program
{
    private const string index = "students";

    public static IOpenSearchClient osClient = new OpenSearchClient();

    public static async Task Main(string[] args)
    {
        // 检查名为 "students" 的索引是否存在
        var existResponse = await osClient.Indices.ExistsAsync(index);

        if (!existResponse.Exists)  // 不存在此名称的索引
        {
            // 创建 "students" 索引
            // 将 FirstName 和 LastName 映射为 keyword
            var createResponse = await osClient.Indices.CreateAsync(index,
                c => c.Map(m => m.AutoMap<Student>()
                .Properties<Student>(p => p
                .Keyword(k => k.Name(f => f.FirstName)) 
                .Keyword(k => k.Name(f => f.LastName))))
                .Settings(s => s.NumberOfShards(1).NumberOfReplicas(1)));

            if (!createResponse.IsValid && !createResponse.Acknowledged)
            {
                throw new Exception("Create response is invalid.");
            }

            // 获取数据流并发送到 OpenSearch
            var bulkAll = osClient.BulkAll(ReadData(), r => r
            .Index(index)
            .BackOffRetries(2)
            .BackOffTime("20s")
            .MaxDegreeOfParallelism(4)
            .Size(10));

            // 等待数据上传完成。
            // FromMinutes 指定超时时间。
            // r 是索引数据时返回的响应对象。
            bulkAll.Wait(TimeSpan.FromMinutes(10), r => 
                Console.WriteLine("Data chunk indexed"));
        }
    }

    // 读取 "Id,FirsName,LastName,GradYear,Gpa" 形式的学生数据
    public static IEnumerable<Student> ReadData()
    {
        var file = new StreamReader("C:\\search\\students.csv");

        string s;
        while ((s = file.ReadLine()) is not null)
        {
            yield return new Student(s);
        }
    }
}
```
{% include copy.html %}

## 搜索的示例程序

以下程序按姓名和毕业日期搜索学生并计算平均 GPA。

```cs
using OpenSearch.Client;

namespace NetClientProgram;

internal class Program
{
    private const string index = "students";

    public static IOpenSearchClient osClient = new OpenSearchClient();

    public static async Task Main(string[] args)
    {
        await SearchByName();

        await SearchByGradDate();

        await CalculateAverageGpa();
    }

    private static async Task SearchByName()
    {
        Console.WriteLine("Searching for name......");

        var nameResponse = await osClient.SearchAsync<Student>(s => s
                                .Index(index)
                                .Query(q => q
                                .Match(m => m
                                .Field(fld => fld.FirstName)
                                .Query("Zhang"))));

        if (!nameResponse.IsValid)
        {
            throw new Exception("Aggregation query response is not valid.");
        }

        foreach (var s in nameResponse.Documents)
        {
            Console.WriteLine($"{s.Id} {s.LastName} " +
                $"{s.FirstName} {s.Gpa} {s.GradYear}");
        }
    }

    private static async Task SearchByGradDate()
    {
        Console.WriteLine("Searching for grad date......");

        // 搜索 2022 年毕业的所有学生
        var gradResponse = await osClient.SearchAsync<Student>(s => s
                                .Index(index)
                                .From(0)
                                .Size(2)
                                .Scroll("1m")
                                .Query(q => q
                                .Bool(b => b
                                .Filter(f => f
                                .Term(t => t.Field(fld => fld.GradYear).Value(2022)))))
                                .Sort(srt => srt.Ascending(f => f.LastName))
                                .Size(10));


        if (!gradResponse.IsValid)
        {
            throw new Exception("Grad date query response is not valid.");
        }

        while (gradResponse.Documents.Any())
        {
            foreach (var data in gradResponse.Documents)
            {
                Console.WriteLine($"{data.Id} {data.LastName} {data.FirstName} " +
                    $"{data.Gpa} {data.GradYear}");
            }
            gradResponse = osClient.Scroll<Student>("1m", gradResponse.ScrollId);
        }
    }

    public static async Task CalculateAverageGpa()
    {
        Console.WriteLine("Calculating average GPA......");

        // 搜索和聚合
        // Size 0 表示不返回文档，只返回聚合
        var aggResponse = await osClient.SearchAsync<Student>(s => s
                                .Index(index)
                                .Size(0)
                                .Aggregations(a => a
                                .Average("average gpa", 
                                            avg => avg.Field(fld => fld.Gpa))));
       
        if (!aggResponse.IsValid) throw new Exception("Aggregation response not valid");

        var avg = aggResponse.Aggregations.Average("average gpa").Value;
        Console.WriteLine($"Average GPA is {avg}");
    }
}
```
{% include copy.html %}
