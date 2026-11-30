---
layout: default
title: Bulk (gRPC)
parent: gRPC APIs
nav_order: 20
---

# Bulk API (gRPC)
**3.0 版本引入**
{: .label .label-purple }

gRPC Bulk API 为 [HTTP Bulk API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/) 提供了一种高效的二进制编码替代方案，用于在单次调用中执行多个文档操作（如索引、更新和删除）。此服务使用 protocol buffers，并在参数和结构方面与 REST API 保持一致。

## 前提条件

要提交 gRPC 请求，您必须在客户端拥有一套 protobufs。有关获取 protobufs 的方法，请参阅[使用 gRPC APIs]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。

## gRPC 服务和方法

gRPC Document APIs 位于 [DocumentService](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/services/document_service.proto#L22) 中。

您可以通过调用 [`Bulk`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/services/document_service.proto#L24) gRPC 方法提交批量请求。该方法接受一个 `DocumentService` 并返回一个 [`BulkRequest`](#bulkrequest-字段) [`BulkResponse`](#bulkresponse-字段)。

## 文档格式

在 gRPC 中，文档必须以字节形式提供和返回。请使用 Base64 编码在 gRPC 请求中提供文档。
{: .note }

例如，考虑常规 Bulk API 请求中的以下文档：

```json
"doc":  "{\"title\"： \"Inception\", \"year\"： 2010}"
```

对于 gRPC Bulk API 请求，请使用 Base64 编码提供相同的文档：

```json
"doc": "eyJ0aXRsZSI6ICJJbmNlcHRpb24iLCAieWVhciI6IDIwMTB9"
```

## BulkRequest 字段

The [`BulkRequest`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L851) 消息是 gRPC 批量操作的顶级容器。它接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `bulk_request_body` | `repeated `[`BulkRequestBody`](#bulkrequestbody-字段) | 该list of bulk operations, each containing one of the operation types (`index`/`create`/`update`/`delete`)。必需。|
| `index` | `string` | 该default index for all operations unless overridden in `bulk_request_body`。Specifying the `index` 指定为 `BulkRequest` means that you don't need to include it 指定为 [BulkRequestBody](#bulkrequestbody-字段)。可选。|
| `x_source` | [`SourceConfigParam`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1251) | Controls whether to return the full `_source`, no `_source`, or only specific fields from `_source` 指定为 response。可选。|
| `x_source_excludes` | `repeated string` | Fields to exclude from `source`。可选。|
| `x_source_includes` | `repeated string` | Fields to include from `source`。可选。|
| `pipeline` | `string` | 该preprocessing ingest pipeline ID。可选。|
| `refresh` | [`Refresh`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3552) | Whether to refresh shards after indexing。可选。|
| `require_alias` | `bool` | If `true`, actions must target an alias。可选。|
| `routing` | `string` | 该routing value for shard assignment。可选。|
| `timeout` | `string` | 该timeout duration (for example, `1m`)。可选。|
| `type` (Deprecated) | `string` | 该document type (always `_doc`)。可选。|
| `wait_for_active_shards` | [`WaitForActiveShards`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1162) | 该minimum number of active shards to wait for。可选。|
| `global_params` | [`GlobalParams`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1150) | Global parameters for the request。可选。|


## BulkRequestBody 字段

The [`BulkRequestBody`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L894) 消息表示 `BulkRequest`中的单个文档级操作。它接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `operation_container` | [`OperationContainer`](#operationcontainer-fields) | 该operation to perform (`index`, `create`, `update`, or `delete`)。必需。|
| `update_action` | [`UpdateAction`](#updateaction-fields) | Additional update-specific options。可选。|
| `object` | `bytes` | 该full document content used with `create` and `index` operations。可选。|

## OperationContainer 字段

The [`OperationContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L918) message contains exactly one operation type中的单个文档级操作。它接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `index` | [`IndexOperation`](#index) | Index a document。Replaces the document if it already exists。|
| `create` | [`WriteOperation`](#create) | Create a new document。Fails if the document already exists。|
| `update` | [`UpdateOperation`](#update) | Partially update a document or use upsert/script options。|
| `delete` | [`DeleteOperation`](#delete) | Delete a document by ID。|

## UpdateAction 字段

The [`UpdateAction`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L936) message provides additional options for update operations中的单个文档级操作。它接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `detect_noop` | `bool` | If `true`, skips the update if the document content hasn't changed。Optional。Default is `true`。|
| `doc` | `bytes` | Partial or full document data for `update` operations。可选。|
| `doc_as_upsert` | `bool` | If `true`, treats the document 中将 the full upsert document if the target document doesn't exist。Only valid for the `update` operation。可选。|
| `script` | [`Script`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1171) | A script to apply to the document (used with `update`)。可选。|
| `scripted_upsert` | `bool` | If `true`, executes the script whether or not the document exists。可选。|
| `upsert` | `bytes` | 该full document to use if the target does not exist。Used with `script`。可选。|
| `x_source` | [`SourceConfig`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1267) | Controls how the document source is fetched or filtered。可选。|


### Create

`WriteOperation` 仅在文档不存在时添加新文档。

文档本身必须在 `object` 字段中提供。`BulkRequestBody` 字段中提供。

还可以提供以下可选字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `x_id` | `string` | 该document ID。If omitted, one is auto-generated。可选。|
| `x_index` | `string` | 该target index。Required if not set globally 指定为 `BulkRequest`。可选。|
| `routing` | `string` | A custom routing value used to control shard placement。可选。|
| `pipeline` | `string` | 该preprocessing ingest pipeline ID。可选。|
| `require_alias` | `bool` | If `true`, requires that all actions target an index alias rather than an index。Default is `false`。可选。|

#### 示例请求

The following example shows a bulk request with a `create` operation。It creates a document with the ID `tt1375666` 指定为 `movies` index。The document content, provided in Base64 encoding, represents `{"title": "Inception", "year": 2010}`：

```json
{
  "index": "movies",
  "bulk_request_body": [
    {
      "operation_container": {
        "create": {
          "x_index": "movies",
          "x_id": "tt1375666"
        }
      },
      "object": "eyJ0aXRsZSI6ICJJbmNlcHRpb24iLCAieWVhciI6IDIwMTB9"
    }
  ]
}
```

### Delete

The `DeleteOperation` removes a document by ID中的单个文档级操作。它接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `x_id` | `string` | 该ID of the document to delete。必需。|
| `x_index` | `string` | 该target index。Required if not set globally 指定为 `BulkRequest`。可选。|
| `routing` | `string` | A custom routing value used to control shard placement。可选。|
| `if_primary_term` | `int64` | Used for concurrency control。The operation only runs if the document's primary term matches this value。可选。|
| `if_seq_no` | `int64` | Used for concurrency control。The operation only runs if the document's sequence number matches this value。可选。|
| `version` | `int64` | 该explicit document version for concurrency control。可选。|
| `version_type` | [`VersionType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3544) | Controls version matching behavior。可选。|

#### 示例请求

The following example shows a bulk request with a `delete` operation。It deletes a document with the ID `tt1392214` from the `movies` index：

```json
{
  "index": "movies",
  "bulk_request_body": [
    {
      "operation_container": {
        "delete": {
          "x_index": "movies",
          "x_id": "tt1392214"
        }
      }
    }
  ]
}
```
{% include copy。html %}

### Index

The `IndexOperation` 创建或覆盖文档。如果未提供 ID，将生成一个。

文档本身在 `object` 字段中提供。`BulkRequestBody` 字段中提供。

还可以提供以下可选字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `x_id` | `string` | 该document ID。If omitted, one is auto-generated。可选。|
| `x_index` | `string` | 该target index。Required only if not set globally 指定为 `BulkRequest`。|
| `routing` | `string` | A custom routing value used to control shard placement。可选。|
| `if_primary_term` | `int64` | Used for concurrency control。The operation only runs if the document's primary term matches this value。可选。|
| `if_seq_no` | `int64` | Used for concurrency control。The operation only runs if the document's sequence number matches this value。可选。|
| `op_type` | [`OpType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3538) | 该operation type。Controls the overwriting behavior。Valid values are `index` (default) and `create`。可选。|
| `version` | `int64` | 该explicit document version for concurrency control。可选。|
| `version_type` | [`VersionType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3544) | Controls version matching behavior。可选。|
| `pipeline` | `string` | 该preprocessing ingest pipeline ID。可选。|
| `require_alias` | `bool` | If `true`, requires that all actions target an index alias rather than an index。Default is `false`。可选。|


#### 示例请求

The following example shows a bulk request with an `index` operation。It indexes a Base64-encoded document with the ID `tt0468569` into the `movies` index：

```json
{
  "index": "movies",
  "bulk_request_body": [
    {
      "operation_container": {
        "index": {
          "x_index": "movies",
          "x_id": "tt0468569"
        }
      },
      "object": "eyJ0aXRsZSI6ICJUaGUgRGFyayBLbmlnaHQiLCAieWVhciI6IDIwMDh9"
    }
  ]
}
```
{% include copy。html %}

### Update

The `UpdateOperation` 执行部分文档更新。

更新选项在 `update_action` 消息中的 `BulkRequestBody` 字段中提供。

除了 `UpdateOperation` 之外，以下表中列出的所有 `x_id`。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `x_id` | `string` | 该ID of the document to update。必需。|
| `x_index` | `string` | 该target index。Required if not set globally 指定为 `BulkRequest`。可选。|
| `routing` | `string` | A custom routing value used to control shard placement。可选。|
| `if_primary_term` | `int64` | Used for concurrency control。The operation only runs if the document's primary term matches this value。可选。|
| `if_seq_no` | `int64` | Used for concurrency control。The operation only runs if the document's sequence number matches this value。可选。|
| `require_alias` | `bool` | If `true`, requires that all actions target an index alias rather than an index。Default is `false`。可选。|
| `retry_on_conflict` | `int32` | 该number of times to retry the operation if a version conflict occurs。可选。|


#### 示例请求

The following example shows a bulk request with an `update` operation。It will update a document with the ID `tt1375666` 指定为 `movies` index to `{"year": 2011}`：

```json
{
  "index": "movies",
  "bulk_request_body": [
    {
      "operation_container": {
        "update": {
          "x_index": "movies",
          "x_id": "tt1375666"
        }
      },
      "update_action": {
        "doc": "eyJ5ZWFyIjogMjAxMX0=",
        "detect_noop": true
      }
    }
  ]
}
```
{% include copy。html %}

### Upsert

The `upsert` operation updates the document if it already exists。Otherwise, it creates a new document using the provided document content。

要执行 upsert 操作，请提供 `UpdateOperation` 并在 `doc_as_upsert` 中将 `true` 指定为 `BulkRequestBody`。The document to be upserted should be provided 指定为 `doc` field。

#### 示例请求

The following example shows a bulk request with an `upsert` operation。It updates the `year` 字段中提供。document with ID `tt1375666` 指定为 `movies` index to `{"year": 2012}`：

```json
{
  "index": "movies",
  "bulk_request_body": [
    {
      "operation_container": {
        "update": {
          "x_index": "movies",
          "x_id": "tt1375666"
        }
      },
      "update_action": {
        "doc": "eyJ5ZWFyIjogMjAxMn0=",
        "doc_as_upsert": true
      }
    }
  ]
}
```
{% include copy。html %}

### Script

Run a stored or inline script to modify a document。

要指定脚本，请提供 `UpdateOperation` 并在 `script` field 指定为 `BulkRequestBody`。

#### 示例请求

The following example shows a bulk request with a `script` operation。It increments the `year` 字段中提供。document with the ID `tt1375666` 指定为 `movies` index by 1：

```json
{
  "index": "movies",
  "bulk_request_body": [
    {
      "operation_container": {
        "update": {
          "x_index": "movies",
          "x_id": "tt1375666"
        }
      },
      "update_action": {
        "script": {
          "inline": {
            "source": "ctx。_source。year += 1",
            "lang": {
              "builtin": "BUILTIN_SCRIPT_LANGUAGE_PAINLESS"
            }
          }
        }
      }
    }
  ]
}
```
{% include copy。html %}


## 响应字段

The gRPC Bulk API provides the following response fields。

### BulkResponse 字段

The [`BulkResponse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1059) 消息直接从 `Bulk` gRPC method and provides a summary and per-item result of a bulk operation。It contains the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `errors` | `bool` | Indicates whether any of the operations 指定为 bulk request failed。If any operation fails, the response's `errors` field will be `true`。You can iterate over the individual `Item` actions for more detailed information。|
| `items` | `repeated` [`Item`](#item-fields) | 该result of all operations 指定为 bulk request, 指定为 order they were submitted。|
| `took` | `int64` | 该amount of time taken to process the bulk request, in milliseconds。|
| `ingest_took` | `int64` | 该amount of time taken to process documents through an ingest pipeline, in milliseconds。|


### Item 字段

响应中的每个 `Item` 指定为 response corresponds to a single operation 指定为 request。For each operation, only one of the following fields is provided。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `create` | [`ResponseItem`](#responseitem-fields) | 该result of the `CreateOperation`。|
| `delete` | [`ResponseItem`](#responseitem-fields) | 该result of the `DeleteOperation`。  |
| `index` | [`ResponseItem`](#responseitem-fields) | 该result of the `IndexOperation`。 |
| `update` | [`ResponseItem`](#responseitem-fields) | 该result of the `UpdateOperation`。 |


### ResponseItem 字段

响应中的每个 `ResponseItem` corresponds to a single operation 指定为 request。It contains the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `type` | `string` | 该document type。|
| `id` | `string` | 该document ID associated with the operation。|
| `index` | `string` | 该name of the index associated with the operation。If a data stream was targeted, this is the backing index。|
| `status` | `int32` | 该HTTP status code returned for the operation。*(Note： This field may be replaced with a gRPC code 指定为 future。)* |
| `error` | [`ErrorCause`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1287) | Contains additional information about a failed operation。|
| `primary_term` | `int64` | 该primary term assigned to the document。|
| `result` | `string` | 该operation result。Valid values are `created`, `deleted`, and `updated`。|
| `seq_no` | `int64` | A sequence number assigned to the document to maintain version order。|
| `shards` | [`ShardInfo`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1332) | Shard information for the operation (only returned for successful actions)。|
| `version` | `int64` | 该document version (only returned for successful actions)。|
| `forced_refresh` | `bool` | If `true`, forces the document to become visible immediately after the operation。|
| `get` | [`InlineGetDictUserDefined`](#inlinegetdictuserdefined-fields) | Contains the document `source` returned from an inline get, if requested。|

### InlineGetDictUserDefined 字段

The [`InlineGetDictUserDefined`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1126) message contains the document source returned from an inline get operation。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `metadata_fields` | `optional` [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | 该document's metadata fields。|
| `fields` | `optional` [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | 该document's stored fields。|
| `found` | `bool` | Whether the document exists。|
| `x_seq_no` | `optional int64` | 该document's sequence number。|
| `x_primary_term` | `optional int64` | 该document's primary term。|
| `x_routing` | `optional string` | 该document's routing value。|
| `x_source` | `optional bytes` | 该document's source data。|

## 示例响应

```json
{
  "errors": false,
  "items": [
    {
      "index": {
        "x_id": "2",
        "x_index": "my_index",
        "status": 201,
        "x_primary_term": 1,
        "result": "created",
        "x_seq_no": 0,
        "x_shards": {
          "successful": 1,
          "total": 2
        },
        "x_version": 1,
        "forced_refresh": true
      }
    },
    {
      "create": {
        "x_id": "1",
        "x_index": "my_index",
        "status": 201,
        "x_primary_term": 1,
        "result": "created",
        "x_seq_no": 0,
        "x_shards": {
          "successful": 1,
          "total": 2
        },
        "x_version": 1,
        "forced_refresh": true
      }
    },
    {
      "update": {
        "x_id": "2",
        "x_index": "my_index",
        "status": 200,
        "x_primary_term": 1,
        "result": "updated",
        "x_seq_no": 1,
        "x_shards": {
          "successful": 1,
          "total": 2
        },
        "x_version": 2,
        "forced_refresh": true,
        "get": {
          "found": true,
          "x_seq_no": 1,
          "x_primary_term": 1,
          "x_source": "e30="
        }
      }
    },
    {
      "delete": {
        "x_id": "2",
        "x_index": "my_index",
        "status": 200,
        "x_primary_term": 1,
        "result": "deleted",
        "x_seq_no": 2,
        "x_shards": {
          "successful": 1,
          "total": 2
        },
        "x_version": 3,
        "forced_refresh": true
      }
    }
  ],
  "took": 87,
  "ingest_took": 0
}
```
{% include copy。html %}


## Java gRPC 客户端示例

The following example shows a Java client-side program that submits an example bulk gRPC request and then checks whether there were any errors 指定为 bulk response：

```java
import org。opensearch.protobufs。*;
import io。grpc。ManagedChannel;
import io。grpc。ManagedChannelBuilder;
import com。google.protobuf。ByteString;

public class BulkClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder。forAddress("localhost", 9400)
               。usePlaintext()
               。build();

        DocumentServiceGrpc。DocumentServiceBlockingStub stub = DocumentServiceGrpc。newBlockingStub(channel);

        // Create an index operation
        IndexOperation indexOp = IndexOperation。newBuilder()
               。setXIndex("my-index")
               。setXId("1")
               。build();

        BulkRequestBody indexBody = BulkRequestBody。newBuilder()
               。setOperationContainer(OperationContainer。newBuilder()。setIndex(indexOp)。build())
               。setObject(ByteString。copyFromUtf8("{\"field\"： \"value\"}"))
               。build();

        // Create a delete operation
        DeleteOperation deleteOp = DeleteOperation。newBuilder()
               。setXIndex("my-index")
               。setXId("2")
               。build();

        BulkRequestBody deleteBody = BulkRequestBody。newBuilder()
               。setOperationContainer(OperationContainer。newBuilder()。setDelete(deleteOp)。build())
               。build();

        // Build the bulk request
        BulkRequest request = BulkRequest。newBuilder()
               。setIndex("my-index")
               。addBulkRequestBody(indexBody)
               。addBulkRequestBody(deleteBody)
               。build();

        // Execute the bulk request
        try {
            BulkResponse response = stub。bulk(request);

            // Handle the response
            System。out。println("Bulk errors： " + response。getErrors());
            System。out。println("Bulk took： " + response。getTook() + " ms");
            if (response。hasIngestTook()) {
                System。out。println("Ingest took： " + response。getIngestTook() + " ms");
            }

            // Process individual items
            for (Item item ： response。getItemsList()) {
                if (item。hasIndex()) {
                    System。out。println("Index operation： " + item。getIndex()。getStatus());
                } else if (item。hasDelete()) {
                    System。out。println("Delete operation： " + item。getDelete()。getStatus());
                } else if (item。hasCreate()) {
                    System。out。println("Create operation： " + item。getCreate()。getStatus());
                } else if (item。hasUpdate()) {
                    System。out。println("Update operation： " + item。getUpdate()。getStatus());
                }
            }
        } catch (io。grpc。StatusRuntimeException e) {
            System。err。println("gRPC request failed with status： " + e。getStatus());
            System。err。println("Error message： " + e。getMessage());
        }

        channel。shutdown();
    }
}
```
{% include copy。html %}

## Python gRPC 客户端示例

The following example shows how to send the same request using a Python client application。

首先，使用 `opensearch-protobufs` 安装 `pip`：

```bash
pip install opensearch-protobufs==1。2。0
```
{% include copy。html %}

Use the following code to send the request：

```python
import grpc

from opensearch.protobufs。schemas import *
from opensearch.protobufs。services import DocumentServiceStub

channel = grpc。insecure_channel(
    target="localhost：9400",
)

document_stub = DocumentServiceStub(channel)

# Add documents to a request body
requestBody = BulkRequestBody(
    operation_container=OperationContainer(index=IndexOperation())
)
requestBody。object = "{\"field\"： \"value\"}"。encode('utf-8')

# Append to a bulk request
request = BulkRequest()
request。index = "my-index"
request。bulk_request_body。append(requestBody)

# Send request and handle response
try：
    response = document_stub。Bulk(request=request)
    if response。items：
        print("Received {} response items"。format(len(response。items)))
        print(response。items)
except grpc。RpcError 中将 e：
    if e。code() == StatusCode。UNAVAILABLE：
        print("Failed to reach server： {}"。format(e))
    elif e。code() == StatusCode。PERMISSION_DENIED：
        print("Permission denied： {}"。format(e))
    elif e。code() == StatusCode。INVALID_ARGUMENT：
        print("Invalid argument： {}"。format(e))
finally：
    channel。close()
```
{% include copy。html %}
