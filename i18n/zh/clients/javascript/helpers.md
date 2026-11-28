---
layout: default
title: 辅助方法
parent: JavaScript 客户端
nav_order: 2
---

# 辅助方法

辅助方法简化了复杂 API 任务的使用。有关客户端的完整 API 文档和其他示例，请参阅 [JS 客户端 API 文档](https://opensearch-project.github.io/opensearch-js/2.2/index.html)。

## 批量辅助方法

批量辅助方法简化了复杂批量 API 请求的创建。批量辅助方法支持相同类型的操作。或者，你可以使用 `client.bulk` 方法执行多种类型的批量操作。例如，你可以在一个批量请求中发送 `delete` 和 `index` 操作。有关更多信息，请参阅[批量指南](https://github.com/opensearch-project/opensearch-js/blob/main/guides/bulk.md)。

### 用法

以下代码创建一个批量辅助实例：

```javascript
const { Client } = require('@opensearch-project/opensearch')
const documents = require('./docs.json')

const client = new Client({ ... })

const result = await client.helpers.bulk({
  datasource: documents,
  onDocument (doc) {
    return {
      index: { _index: 'example-index' }
    }
  }
})

console.log(result)
```
{% include copy.html %}

批量辅助操作返回一个包含以下字段的对象：

```json
{
  total: number,
  failed: number,
  retry: number,
  successful: number,
  time: number,
  bytes: number,
  aborted: boolean
}
```

#### 批量辅助配置选项

创建新的批量辅助实例时，你可以使用以下配置选项。

| 选项 | 数据类型 | 必需/默认值 | 描述
| :--- | :--- | :--- | :---
| `datasource` | 字符串或对象的数组、异步生成器或可读流 | 必需 | 表示你需要创建、删除、索引或更新的文档。
| `onDocument` | 函数 | 必需 | 对给定 `datasource` 中的每个文档调用的函数。它返回要为此文档执行的操作。对于 `create` 和 `index` 操作，可以通过在函数结果中返回新文档来选择性地操作文档。
| `concurrency` | 整数 | 可选。默认为 5。 | 并行执行的请求数。
| `flushBytes` | 整数 | 可选。默认为 5,000,000。 | 要发送的最大批量体大小（以字节为单位）。
| `flushInterval` | 整数 | 可选。默认为 30,000。 | 读取最后一个文档后等待刷新主体的时间（以毫秒为单位）。
| `onDrop` | 函数 | 可选。默认为 `noop`。 | 对于达到最大重试次数后仍无法索引的每个文档调用的函数。
| `refreshOnCompletion` | 布尔值 | 可选。默认为 false。 | 是否在批量操作结束时对所有受影响的索引运行刷新。
| `retries` | 整数 | 可选。默认为客户端的 `maxRetries` 值。 | 在为该文档调用 `onDrop` 之前重试操作的次数。
| `wait` | 整数 | 可选。默认为 5,000。 | 重试操作前等待的时间（以毫秒为单位）。

### 示例

以下示例说明了索引、创建、更新和删除批量辅助操作。有关更多信息和高级索引操作，请参阅 GitHub 上的 [`opensearch-js` 指南](https://github.com/opensearch-project/opensearch-js/tree/main/guides)。

#### 索引

索引操作会在文档不存在时创建新文档，如果文档已存在则重新创建。

以下批量操作将文档索引到 `example-index`：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    return {
      index: { _index: 'example-index' }
    }
  }
})
```
{% include copy.html %}

以下批量操作将文档索引到 `example-index` 并覆盖文档：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    return [
      {
        index: { _index: 'example-index' }
      },
      { ...doc, createdAt: new Date().toISOString() }
    ]
  }
})
```
{% include copy.html %}

#### 创建

创建操作仅在文档不存在时创建新文档。

以下批量操作在 `example-index` 中创建文档：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    return {
      create: { _index: 'example-index', _id: doc.id }
    }
  }
})
```
{% include copy.html %}

以下批量操作在 `example-index` 中创建文档并覆盖文档：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    return [
      {
        create: { _index: 'example-index', _id: doc.id }
      },
      { ...doc, createdAt: new Date().toISOString() }
    ]
  }
})
```
{% include copy.html %}

#### 更新

更新操作使用发送的字段更新文档。文档必须已存在于索引中。

以下批量操作更新 `arrayOfDocuments` 中的文档：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    // 更新操作始终需要返回一个元组，
    // 第一个元素是操作，第二个元素是更新选项。
    return [
      {
        update: { _index: 'example-index', _id: doc.id }
      },
      { doc_as_upsert: true }
    ]
  }
})
```
{% include copy.html %}

以下批量操作更新 `arrayOfDocuments` 中的文档并覆盖文档：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    return [
      {
        update: { _index: 'example-index', _id: doc.id }
      },
      {
        doc: { ...doc, createdAt: new Date().toISOString() },
        doc_as_upsert: true
      }
    ]
  }
})
```
{% include copy.html %}

#### 删除

删除操作删除文档。

以下批量操作从 `example-index` 中删除文档：

```javascript
client.helpers.bulk({
  datasource: arrayOfDocuments,
  onDocument (doc) {
    return {
      delete: { _index: 'example-index', _id: doc.id }
    }
  }
})
```
{% include copy.html %}

## 相关文章
https://github.com/opensearch-project/opensearch-js/tree/main/guides
