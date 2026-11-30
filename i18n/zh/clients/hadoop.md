---
layout: default
title: Hadoop 连接器
nav_order: 110
---

# Hadoop 连接器

OpenSearch Hadoop 连接器允许您在 [Apache Spark](http://spark.apache.org)、[Apache Hive](http://hive.apache.org)、Hadoop MapReduce 和 OpenSearch 之间读写数据。它使 Spark 作业能够直接将数据索引到 OpenSearch 并对其运行查询，通过跨 Spark 分区和 OpenSearch 分片的并行读写实现高效的分布式处理。

有关源代码，请参阅 [OpenSearch Hadoop](https://github.com/opensearch-project/opensearch-hadoop) 仓库。

## 设置

使用 `--packages` 将连接器添加到您的 Spark 应用程序：

- 对于 Spark 3.4.x，运行以下命令：

```bash
pyspark --packages org.opensearch.client:opensearch-spark-30_2.12:2.0.0
```
{% include copy.html %}

- 对于 Spark 3.5.x，运行以下命令：

```bash
pyspark --packages org.opensearch.client:opensearch-spark-35_2.12:2.0.0
```
{% include copy.html %}

- 对于 Spark 4.x，运行以下命令：

```bash
pyspark --packages org.opensearch.client:opensearch-spark-40_2.13:2.0.0
```
{% include copy.html %}

或者，在您的构建文件中将 Spark 添加为依赖项：

```xml
<dependency>
    <groupId>org.opensearch.client</groupId>
    <artifactId>opensearch-spark-30_2.12</artifactId>
    <version>2.0.0</version>
</dependency>
```
{% include copy.html %}

选择与您的 Spark 和 Scala 版本匹配的构件，如下表所列。

Spark 版本 | Scala 版本 | 构件
:--- | :--- | :---
3.4.x | 2.12 | `org.opensearch.client:opensearch-spark-30_2.12:2.0.0`
3.4.x | 2.13 | `org.opensearch.client:opensearch-spark-30_2.13:2.0.0`
3.5.x | 2.12 | `org.opensearch.client:opensearch-spark-35_2.12:2.0.0`
3.5.x | 2.13 | `org.opensearch.client:opensearch-spark-35_2.13:2.0.0`
4.x | 2.13 | `org.opensearch.client:opensearch-spark-40_2.13:2.0.0`

## 基本用法

以下示例演示了使用连接器与不同 Spark API 进行的基本读写操作。

### PySpark

无需额外的 Python 包。Java 连接器使用 `--packages` 或 `spark.jars` 加载：

```python
# 写入（将文档索引到 OpenSearch）
df = spark.createDataFrame([("John", 30), ("Jane", 25)], ["name", "age"])
df.write.format("opensearch").save("people")

# 读取（从 OpenSearch 查询文档）
df = spark.read.format("opensearch").load("people")
df.show()

# 使用查询读取（仅将匹配的文档传输到 Spark）
filtered = spark.read \
    .format("opensearch") \
    .option("opensearch.query", '{"query":{"match":{"name":"John"}}}') \
    .load("people")
```
{% include copy.html %}

### Scala

使用 Scala API 访问辅助方法，如 `saveToOpenSearch`，以获得更简洁的语法：

```scala
import org.opensearch.spark.sql._

// 写入（将文档索引到 OpenSearch）
val df = spark.createDataFrame(Seq(("John", 30), ("Jane", 25))).toDF("name", "age")
df.saveToOpenSearch("people")

// 读取（从 OpenSearch 查询文档）
val result = spark.read.format("opensearch").load("people")
result.show()

// 使用查询读取
val filtered = spark.read
  .format("opensearch")
  .option("opensearch.query", """{"query":{"match":{"name":"John"}}}""")
  .load("people")
```
{% include copy.html %}

### Java

使用 `JavaOpenSearchSparkSQL` 包装器用于 Java 应用程序：

```java
import org.opensearch.spark.sql.api.java.JavaOpenSearchSparkSQL;

// 写入
Dataset<Row> df = spark.createDataFrame(data, schema);
JavaOpenSearchSparkSQL.saveToOpenSearch(df, "people");

// 读取
Dataset<Row> result = spark.read().format("opensearch").load("people");
result.show();
```
{% include copy.html %}

### Spark SQL

您可以将 OpenSearch 索引注册为临时视图并使用 SQL 查询它：

```python
spark.sql("""
  CREATE TEMPORARY VIEW people
  USING opensearch
  OPTIONS (resource 'people')
""")

spark.sql("SELECT * FROM people WHERE age > 25").show()
```
{% include copy.html %}

## 写入操作

配置如何将文档写入 OpenSearch 索引，包括文档 ID、写入模式和路由策略。

### 指定文档 ID

使用 `opensearch.mapping.id` 控制每个文档的 `_id`：

```python
df.write.format("opensearch") \
    .option("opensearch.mapping.id", "id") \
    .save("my-index")
```
{% include copy.html %}

### 写入模式

使用 Spark 的写入模式控制数据如何写入 OpenSearch：

```python
# 追加（默认）：将文档添加到索引
df.write.format("opensearch").mode("append").save("my-index")

# 覆盖：删除索引并使用新数据重新创建它
df.write.format("opensearch").mode("overwrite").save("my-index")
```
{% include copy.html %}

### Upsert

如果文档存在则更新文档，如果不存在则将其插入为新文档。此操作需要指定文档 ID 字段：

```python
df.write.format("opensearch") \
    .option("opensearch.mapping.id", "id") \
    .option("opensearch.write.operation", "upsert") \
    .save("my-index")
```
{% include copy.html %}

### 动态索引路由

在索引名称中使用占位符根据字段值将文档路由到不同的索引。此功能需要 Scala `saveToOpenSearch` 方法：

```scala
import org.opensearch.spark.sql._

// 按字段值路由：{"category": "electronics", "name": "TV"} -> 索引 "electronics"
df.saveToOpenSearch("{category}")

// 前缀 + 字段值：{"env": "prod", "msg": "ok"} -> 索引 "logs-prod"
df.saveToOpenSearch("logs-{env}")

// 日期格式化：{"timestamp": "2026-02-16T10:30:00.000Z", "msg": "ok"} -> 索引 "logs-2026.02.16"
df.saveToOpenSearch("logs-{timestamp|yyyy.MM.dd}")
```
{% include copy.html %}

## 读取操作

通过过滤查询和选择特定字段来优化从 OpenSearch 检索数据，以减少数据传输。

### 使用查询读取

在 OpenSearch 级别过滤数据，以便仅将匹配的文档加载到 Spark：

```python
# Query DSL
df = spark.read.format("opensearch") \
    .option("opensearch.query", '{"query":{"range":{"age":{"gte":25}}}}') \
    .load("my-index")

# URI 查询
df = spark.read.format("opensearch") \
    .option("opensearch.query", "?q=name:John") \
    .load("my-index")
```
{% include copy.html %}

### 选择字段

仅加载特定字段以减少数据传输：

```python
df = spark.read.format("opensearch") \
    .option("opensearch.read.field.include", "name,age") \
    .load("my-index")
```
{% include copy.html %}

## 安全性

使用身份验证和加密保护与 OpenSearch 集群的连接。

### 基本身份验证

为启用了身份验证的 OpenSearch 集群提供凭据：

```python
df.write.format("opensearch") \
    .option("opensearch.net.http.auth.user", "<username>") \
    .option("opensearch.net.http.auth.pass", "<password>") \
    .save("my-index")
```
{% include copy.html %}

### HTTPS

启用 SSL/TLS 加密以实现安全连接：

```python
df.write.format("opensearch") \
    .option("opensearch.net.ssl", "true") \
    .save("my-index")
```
{% include copy.html %}

## 高级 Spark 功能

访问低级 Spark API 和流式处理功能以满足特定用例。

### Spark 弹性分布式数据集

对于低级访问，连接器提供基于弹性分布式数据集（RDD）的读写方法：

```scala
import org.opensearch.spark._

// 写入
val data = sc.makeRDD(Seq(
  Map("name" -> "John", "age" -> 30),
  Map("name" -> "Jane", "age" -> 25)
))
data.saveToOpenSearch("people")

// 读取
val rdd = sc.opensearchRDD("people")
rdd.collect().foreach(println)

// 使用查询读取
val filtered = sc.opensearchRDD("people", "?q=name:John")
```
{% include copy.html %}

### Spark Structured Streaming

连接器支持 Spark Structured Streaming 作为接收器：

```scala
val query = streamingDF.writeStream
  .format("opensearch")
  .option("checkpointLocation", "/tmp/checkpoint")
  .start("streaming-index")
```
{% include copy.html %}

## 替代接口

将连接器与 Hadoop MapReduce 和 Apache Hive 一起使用以实现替代工作流程。

### Hadoop MapReduce

对于 Hadoop MapReduce 作业，连接器提供 `OpenSearchInputFormat` 和 `OpenSearchOutputFormat`。将 `opensearch-hadoop-mr-2.0.0.jar` 添加到您的作业 `classpath`。

```java
// 写入
Configuration conf = new Configuration();
conf.set("opensearch.resource", "my-index");
Job job = new Job(conf);
job.setOutputFormatClass(OpenSearchOutputFormat.class);
job.waitForCompletion(true);

// 读取
Configuration conf = new Configuration();
conf.set("opensearch.resource", "my-index");
Job job = new Job(conf);
job.setInputFormatClass(OpenSearchInputFormat.class);
job.waitForCompletion(true);
```
{% include copy.html %}

### Apache Hive

连接器提供 Apache Hive 存储处理程序。将 `opensearch-hadoop-hive-2.0.0.jar` 添加到您的 Hive classpath：

```sql
ADD JAR /path/opensearch-hadoop-hive-2.0.0.jar;

CREATE EXTERNAL TABLE people (
    name STRING,
    age  INT)
STORED BY 'org.opensearch.hadoop.hive.OpenSearchStorageHandler'
TBLPROPERTIES('opensearch.resource' = 'people');

SELECT * FROM people;
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Service

要使用 IAM 身份验证连接到 Amazon OpenSearch Service，请启用 AWS Signature Version 4 签名和 HTTPS：

```python
df.write.format("opensearch") \
    .option("opensearch.nodes", "https://search-xxx.us-east-1.es.amazonaws.com") \
    .option("opensearch.port", "443") \
    .option("opensearch.net.ssl", "true") \
    .option("opensearch.nodes.wan.only", "true") \
    .option("opensearch.aws.sigv4.enabled", "true") \
    .option("opensearch.aws.sigv4.region", "us-east-1") \
    .save("my-index")
```
{% include copy.html %}

`classpath` 上需要以下 AWS SDK v2 依赖项：
- `software.amazon.awssdk:auth:2.31.59`（或更高版本）
- `software.amazon.awssdk:regions:2.31.59`（或更高版本）
- `software.amazon.awssdk:http-client-spi:2.31.59`（或更高版本）
- `software.amazon.awssdk:identity-spi:2.31.59`（或更高版本）
- `software.amazon.awssdk:sdk-core:2.31.59`（或更高版本）
- `software.amazon.awssdk:utils:2.31.59`（或更高版本）

## 连接到 Amazon OpenSearch Serverless

要连接到 Amazon OpenSearch Serverless，请添加 `opensearch.serverless` 并将 Signature Version 4 服务名称设置为 `aoss`：

```python
df.write.format("opensearch") \
    .option("opensearch.nodes", "https://xxx.us-east-1.aoss.amazonaws.com") \
    .option("opensearch.port", "443") \
    .option("opensearch.net.ssl", "true") \
    .option("opensearch.nodes.wan.only", "true") \
    .option("opensearch.aws.sigv4.enabled", "true") \
    .option("opensearch.aws.sigv4.region", "us-east-1") \
    .option("opensearch.aws.sigv4.service.name", "aoss") \
    .option("opensearch.serverless", "true") \
    .save("my-index")
```
{% include copy.html %}

## 配置属性

所有配置属性都以 `opensearch` 前缀开头。可以使用 Spark 配置（`--conf`）、作为 `DataFrame` 读取器/写入器的选项或在 Hadoop 配置中设置属性。

属性 | 默认值 | 描述
:--- | :--- | :---
`opensearch.resource` | （无） | OpenSearch 索引名称。也可以指定为 `saveToOpenSearch()` 或 `load()` 的参数。
`opensearch.nodes` | `localhost` | OpenSearch 主机地址。
`opensearch.port` | `9200` | OpenSearch REST 端口。
`opensearch.nodes.wan.only` | `false` | 通过负载均衡器或代理连接时设置为 `true`。
`opensearch.query` | match all | 用于读取的查询 DSL 或统一资源标识符（URI）查询。
`opensearch.net.ssl` | `false` | 启用 HTTPS。
`opensearch.mapping.id` | （无） | 用作 `_id` 的文档字段。
`opensearch.write.operation` | `index` | 写入操作：`index`、`create`、`update` 或 `upsert`。
`opensearch.scroll.size` | `1000` | 读取时每批获取的文档数。
`opensearch.read.field.include` | （无） | 要读取的字段的逗号分隔列表。

## 兼容性

下表列出了连接器版本及其兼容的运行时版本。

客户端版本 | 最低 Java 运行时版本 | OpenSearch 版本 | Spark 版本
:--- | :--- | :--- | :---
1.0.0--1.3.0 | Java 8 | 1.x, 2.x | 3.4.x
2.0.0 | Java 11 | 1.x, 2.x, 3.x | 3.4.x, 3.5.x, 4.x
