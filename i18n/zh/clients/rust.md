---
layout: default
title: Rust 客户端
nav_order: 100
---

# Rust 客户端

OpenSearch Rust 客户端允许你将 Rust 应用程序与 OpenSearch 集群中的数据连接起来。有关客户端的完整 API 文档和其他示例，请参阅 [OpenSearch docs.rs 文档](https://docs.rs/opensearch/)。

本入门指南说明了如何连接到 OpenSearch、索引文档和运行查询。有关客户端源代码，请参阅 [opensearch-rs 仓库](https://github.com/opensearch-project/opensearch-rs)。

## 设置

如果你要开始一个新项目，请将 `opensearch` crate 添加到 Cargo.toml：

```rust
[dependencies]
opensearch = "1.0.0"
```
{% include copy.html %}

此外，你可能还想添加以下 `serde` 依赖项，它们有助于将类型序列化为 JSON 并反序列化 JSON 响应：

```rust
serde = "~1"
serde_json = "~1"
```
{% include copy.html %}

Rust 客户端使用更高级别的 [`reqwest`](https://crates.io/crates/reqwest) HTTP 客户端库进行 HTTP 请求，reqwest 使用 [`tokio`](https://crates.io/crates/tokio) 平台来支持异步请求。如果你计划使用异步函数，需要将 `tokio` 依赖项添加到 Cargo.toml：

```rust
tokio = { version = "*", features = ["full"] }
```
{% include copy.html %}

有关完整的 Cargo.toml 文件，请参阅[示例程序](#示例程序)部分。

要使用 Rust 客户端 API，请导入所需的模块、结构体和枚举：

```rust
use opensearch::OpenSearch;
```
{% include copy.html %}

## 连接到 OpenSearch

要连接到默认的 OpenSearch 主机，请创建一个默认客户端对象，该对象连接到地址 `http://localhost:9200` 的 OpenSearch：

```rust
let client = OpenSearch::default();
```
{% include copy.html %}

要连接到运行在不同地址的 OpenSearch 主机，请创建一个具有指定地址的客户端：

```rust
let transport = Transport::single_node("http://localhost:9200")?;
let client = OpenSearch::new(transport);
```
{% include copy.html %}

或者，你可以通过创建 `TransportBuilder` 结构体并将其传递给 `OpenSearch::new` 来自定义 URL 和使用连接池，以创建客户端的新实例：

```rust
let url = Url::parse("http://localhost:9200")?;
let conn_pool = SingleNodeConnectionPool::new(url);
let transport = TransportBuilder::new(conn_pool).disable_proxy().build()?;
let client = OpenSearch::new(transport);
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Service

以下示例说明如何连接到 Amazon OpenSearch Service：

```rust
let url = Url::parse("https://...");
let service_name = "es";
let conn_pool = SingleNodeConnectionPool::new(url?);
let region_provider = RegionProviderChain::default_provider().or_else("us-east-1");
let aws_config = aws_config::from_env().region(region_provider).load().await.clone();
let transport = TransportBuilder::new(conn_pool)
    .auth(aws_config.clone().try_into()?)
    .service_name(service_name)
    .build()?;
let client = OpenSearch::new(transport);
```
{% include copy.html %}

## 连接到 Amazon OpenSearch Serverless

以下示例说明如何连接到 Amazon OpenSearch Serverless 服务：

```rust
let url = Url::parse("https://...");
let service_name = "aoss";
let conn_pool = SingleNodeConnectionPool::new(url?);
let region_provider = RegionProviderChain::default_provider().or_else("us-east-1");
let aws_config = aws_config::from_env().region(region_provider).load().await.clone();
let transport = TransportBuilder::new(conn_pool)
    .auth(aws_config.clone().try_into()?)
    .service_name(service_name)
    .build()?;
let client = OpenSearch::new(transport);
```
{% include copy.html %}


## 创建索引

要创建 OpenSearch 索引，请使用 `opensearch::indices::Indices` 结构体的 `create` 函数。你可以使用以下代码构建具有自定义映射的 JSON 对象：

```rust
let response = client
    .indices()
    .create(IndicesCreateParts::Index("movies"))
    .body(json!({
        "mappings" : {
            "properties" : {
                "title" : { "type" : "text" }
            }
        }
    }))
    .send()
    .await?;
```
{% include copy.html %}

## 索引文档

你可以使用客户端的 `index` 函数将文档索引到 OpenSearch：

```rust
let response = client
    .index(IndexParts::IndexId("movies", "1"))
    .body(json!({
        "id": 1,
        "title": "Moneyball",
        "director": "Bennett Miller",
        "year": "2011"
    }))
    .send()
    .await?;
```
{% include copy.html %}

## 执行批量操作

你可以使用客户端的 `bulk` 函数同时执行多个操作。首先，创建 Bulk API 调用的 JSON 体，然后将其传递给 `bulk` 函数：

```rust
let mut body: Vec<JsonBody<_>> = Vec::with_capacity(4);

// 添加第一个操作和文档
body.push(json!({"index": {"_id": "2"}}).into());
body.push(json!({
    "id": 2,
    "title": "Interstellar",
    "director": "Christopher Nolan",
    "year": "2014"
}).into());

// 添加第二个操作和文档
body.push(json!({"index": {"_id": "3"}}).into());
body.push(json!({
    "id": 3,
    "title": "Star Trek Beyond",
    "director": "Justin Lin",
    "year": "2015"
}).into());

let response = client
    .bulk(BulkParts::Index("movies"))
    .body(body)
    .send()
    .await?;
```
{% include copy.html %}

## 搜索文档

搜索文档最简单的方法是构建查询字符串。以下代码使用 `multi_match` 查询在 title 和 director 字段中搜索 "miller"。它会提升 title 字段中出现 "miller" 的文档的相关性：

```rust
response = client
    .search(SearchParts::Index(&["movies"]))
    .from(0)
    .size(10)
    .body(json!({
        "query": {
            "multi_match": {
                "query": "miller",
                "fields": ["title^2", "director"]
            }           
        }
    }))
    .send()
    .await?;
```
{% include copy.html %}

然后你可以将响应体读取为 JSON 并遍历 `hits` 数组以读取所有 `_source` 文档：

```rust
let response_body = response.json::<Value>().await?;
for hit in response_body["hits"]["hits"].as_array().unwrap() {
    // 打印源文档
    println!("{}", serde_json::to_string_pretty(&hit["_source"]).unwrap());
}
```
{% include copy.html %}

## 删除文档

你可以使用客户端的 `delete` 函数删除文档：

```rust
let response = client
    .delete(DeleteParts::IndexId("movies", "2"))
    .send()
    .await?;
```
{% include copy.html %}

## 删除索引

你可以使用 `opensearch::indices::Indices` 结构体的 `delete` 函数删除索引：

```rust
let response = client
    .indices()
    .delete(IndicesDeleteParts::Index(&["movies"]))
    .send()
    .await?;
```
{% include copy.html %}

## 示例程序

示例程序使用以下 Cargo.toml 文件，其中包含[设置](#设置)部分中描述的所有依赖项：

```rust
[package]
name = "os_rust_project"
version = "0.1.0"
edition = "2021"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
opensearch = "1.0.0"
tokio = { version = "*", features = ["full"] }
serde = "~1"
serde_json = "~1"
```
{% include copy.html %}

以下示例程序创建客户端、添加具有非默认映射的索引、插入文档、执行批量操作、搜索文档、删除文档，然后删除索引：

```rust
use opensearch::{DeleteParts, OpenSearch, IndexParts, http::request::JsonBody, BulkParts, SearchParts};
use opensearch::{indices::{IndicesDeleteParts, IndicesCreateParts}};
use serde_json::{json, Value};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = OpenSearch::default();

    // 创建索引
    let mut response = client
    .indices()
    .create(IndicesCreateParts::Index("movies"))
    .body(json!({
        "mappings" : {
            "properties" : {
                "title" : { "type" : "text" }
            }
        }
    }))
    .send()
    .await?;

    let mut successful = response.status_code().is_success();
    
    if successful {
        println!("Successfully created an index");
    }
    else {
        println!("Could not create an index");
    }

    // 索引单个文档
    println!("Indexing a single document...");
    response = client
    .index(IndexParts::IndexId("movies", "1"))
    .body(json!({
        "id": 1,
        "title": "Moneyball",
        "director": "Bennett Miller",
        "year": "2011"
    }))
    .send()
    .await?;

    successful = response.status_code().is_success();
    
    if successful {
        println!("Successfully indexed a document");
    }
    else {
        println!("Could not index document");
    }

    // 使用批量操作索引多个文档

    println!("Indexing multiple documents...");

    let mut body: Vec<JsonBody<_>> = Vec::with_capacity(4);

    // 添加第一个操作和文档
    body.push(json!({"index": {"_id": "2"}}).into());
    body.push(json!({
        "id": 2,
        "title": "Interstellar",
        "director": "Christopher Nolan",
        "year": "2014"
    }).into());

    // 添加第二个操作和文档
    body.push(json!({"index": {"_id": "3"}}).into());
    body.push(json!({
        "id": 3,
        "title": "Star Trek Beyond",
        "director": "Justin Lin",
        "year": "2015"
    }).into());

    response = client
        .bulk(BulkParts::Index("movies"))
        .body(body)
        .send()
        .await?;

    let mut response_body = response.json::<Value>().await?;
    successful = response_body["errors"].as_bool().unwrap() == false;

    if successful {
        println!("Successfully performed bulk operations");
    }
    else {
        println!("Could not perform bulk operations");
    }

    // 搜索文档

    println!("Searching for a document...");
    response = client
    .search(SearchParts::Index(&["movies"]))
    .from(0)
    .size(10)
    .body(json!({
        "query": {
            "multi_match": {
                "query": "miller",
                "fields": ["title^2", "director"]
            }           
        }
    }))
    .send()
    .await?;

    response_body = response.json::<Value>().await?;
    for hit in response_body["hits"]["hits"].as_array().unwrap() {
        // 打印源文档
        println!("{}", serde_json::to_string_pretty(&hit["_source"]).unwrap());
    }

    // 删除文档

    response = client
    .delete(DeleteParts::IndexId("movies", "2"))
    .send()
    .await?;

    successful = response.status_code().is_success();
    
    if successful {
        println!("Successfully deleted a document");
    }
    else {
        println!("Could not delete document");
    }

    // 删除索引

    response = client
    .indices()
    .delete(IndicesDeleteParts::Index(&["movies"]))
    .send()
    .await?;

    successful = response.status_code().is_success();

    if successful {
        println!("Successfully deleted the index");
    }
    else {
        println!("Could not delete the index");
    }
    
    Ok(())
}
```
{% include copy.html %}
