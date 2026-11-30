---
layout: default
title: 保存对象 API
parent: 保存的对象
grand_parent: Dashboards 管理
nav_order: 15
---

# 保存对象 API

使用保存对象 API 列出、检索、创建、更新、导出和导入保存的对象，例如在集群之间复制一组可视化或清点集群包含的可视化。

这些端点由 OpenSearch Dashboards 而不是 OpenSearch 提供服务，因此将它们发送到 OpenSearch Dashboards 主机和端口(默认为 `5601`)，而不是 OpenSearch REST 端口。使用 `POST`、`PUT` 或 `DELETE` 的请求需要 `osd-xsrf: true` 标头。为 Kibana OSS 编写的脚本会发送 `kbn-xsrf: true` 标头，OpenSearch Dashboards 会拒绝这些请求并显示错误 `Request must contain a osd-xsrf header`。要修复此错误，请在脚本中将 `kbn-xsrf` 替换为 `osd-xsrf`。

使用 `curl` 发送这些请求，如本页示例所示。要在没有 `curl` 的情况下运行 `GET` 端点，请在您已登录 OpenSearch Dashboards 的浏览器地址栏中输入其完整 URL。

开发工具控制台无法调用这些端点，因为它将每个请求转发到 OpenSearch REST 端口，而该端口不存在保存对象路径。
{: .note}

如果启用了安全插件，请使用 `-u` 选项传递凭据，如果集群使用自签名证书，请添加 `-k`:

```bash
curl -k -u admin:<password> "https://localhost:5601/api/saved_objects/_find?type=visualization"
```
{% include copy.html %}

如果 OpenSearch Dashboards 从基本路径提供服务，例如在代理后面运行或在托管服务上运行时，请在请求中包含该基本路径，例如 `https://<host>/_dashboards/api/saved_objects/_find`。

这些 API 返回可视化的定义，例如其聚合和索引模式引用。它们不运行可视化或返回其显示的数据。要将保存的搜索的基础行导出为 CSV 或 Excel 文件，请参阅[报告 API]({{site.url}}{{site.baseurl}}/dashboards/reporting/api/)。
{: .note}

要从 OpenSearch Dashboards 导出和导入相同的对象，请参阅[导出和导入保存的对象]({{site.url}}{{site.baseurl}}/dashboards/management/saved-objects/)。

## 选择租户

启用多租户时，每个租户都有自己的保存对象集。在 `securitytenant` 标头中发送租户名称以使用特定租户的保存对象:

```bash
curl -k -u admin:<password> -H 'securitytenant: global' "https://localhost:5601/api/saved_objects/_find?type=dashboard&fields=title"
```
{% include copy.html %}

全局租户使用 `global`，请求用户的私有租户使用 `__user__`。

省略标头的请求由以下租户中第一个适用的租户提供服务:

1. 请求会话 cookie 中记录的租户。
2. 为集群配置的默认租户。
3. 用户可以访问的首选租户列表中的第一个租户。
4. 全局租户。
5. 请求用户的私有租户。

`curl` 请求不携带会话 cookie，因此在默认配置下由全局租户提供服务。

将租户作为查询参数传递不起作用，因为保存对象端点没有定义: `securitytenant` 或 `security_tenant` 查询参数会被拒绝并返回 `400` 错误。有关租户的更多信息，请参阅 [OpenSearch Dashboards 多租户]({{site.url}}{{site.baseurl}}/security/multi-tenancy/tenant-index/)。

## 查找保存的对象

查找保存对象 API 搜索一种或多种类型的保存对象。

### 端点

```json
GET {osd_host}:{port}/api/saved_objects/_find
```

### 查询参数

下表列出了可用的查询参数。除 `type` 外，所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `type` | String | 要搜索的保存对象类型，例如 `visualization`、`dashboard`、`search` 或 `index-pattern`。重复该参数以搜索多种类型。必需。|
| `search` | String | 用于过滤结果的查询字符串，例如 `Sales*`。|
| `search_fields` | String | 要与 `search` 值匹配的字段，例如 `title`。|
| `fields` | String | 要包含在响应中的对象属性。重复该参数以返回多个属性。仅返回 `title` 可保持响应较小。|
| `per_page` | Integer | 每页结果数。默认为 `20`。|
| `page` | Integer | 要返回的结果页面。默认为 `1`。|
| `sort_field` | String | 用于排序结果的字段，例如 `updated_at`。|

### 示例请求

以下请求列出集群中的可视化并仅返回其标题:

```bash
curl "http://localhost:5601/api/saved_objects/_find?type=visualization&fields=title&per_page=5"
```
{% include copy.html %}

### 示例响应

```json
{
  "page": 1,
  "per_page": 5,
  "total": 1,
  "saved_objects": [
    {
      "type": "visualization",
      "id": "test-viz",
      "attributes": {
        "title": "Sales by customer"
      },
      "references": [
        {
          "name": "kibanaSavedObjectMeta.searchSourceJSON.index",
          "id": "ecommerce-test-pattern",
          "type": "index-pattern"
        }
      ],
      "migrationVersion": {
        "visualization": "7.10.0"
      },
      "updated_at": "2026-09-02T19:35:47.635Z",
      "version": "WzI5LDdd",
      "namespaces": ["default"],
      "score": null
    }
  ]
}
```

### 响应体字段

下表列出了响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `total` | Integer | 匹配搜索的保存对象数量。|
| `saved_objects` | Array | 匹配的保存对象。|
| `saved_objects.id` | String | 保存对象的 ID。创建报告定义时，使用此 ID 作为报告源 ID。|
| `saved_objects.type` | String | 保存对象的类型。|
| `saved_objects.attributes` | Object | 保存对象的定义，由 `fields` 参数过滤。|
| `saved_objects.references` | Array | 此对象依赖的其他保存对象，例如其索引模式。|
| `saved_objects.updated_at` | String | 保存对象上次更新的时间。|

## 获取保存的对象

获取保存对象 API 按类型和 ID 检索单个保存对象。

### 端点

```json
GET {osd_host}:{port}/api/saved_objects/{type}/{id}
```

### 示例请求

```bash
curl "http://localhost:5601/api/saved_objects/visualization/test-viz"
```
{% include copy.html %}

要在一个请求中检索多个保存对象，请将其类型和 ID 发送到 `_bulk_get` 端点:

```bash
curl -X POST "http://localhost:5601/api/saved_objects/_bulk_get" \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -d '[{"type": "visualization", "id": "test-viz", "fields": ["title"]}]'
```
{% include copy.html %}

## 创建保存的对象

创建保存对象 API 创建保存的对象。提供 ID 以控制对象的 ID，或省略以自动生成一个。

使用此 API 创建对象需要拥有类型的应用程序期望的相同属性，这些属性不是公共合同的一部分。从工作实例导出对象并将它们导入到其他地方，而不是手动组合可视化或仪表板。
{: .note}

### 端点

```json
POST {osd_host}:{port}/api/saved_objects/{type}
POST {osd_host}:{port}/api/saved_objects/{type}/{id}
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `overwrite` | Boolean | 是否替换已具有指定 ID 的对象。默认为 `false`，当 ID 正在使用时返回 `409` 错误。|

### 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `attributes` | Object | 对象的定义，采用对象类型期望的格式。必需。|
| `references` | Array | 此对象依赖的其他保存对象，每个都有 `name`、`type` 和 `id`。可选。|

### 示例请求

```bash
curl -X POST "http://localhost:5601/api/saved_objects/visualization/sales-by-region" \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -d '{
    "attributes": {
      "title": "Sales by region",
      "visState": "{\"type\":\"pie\"}",
      "kibanaSavedObjectMeta": {"searchSourceJSON": "{}"}
    },
    "references": [
      {
        "name": "kibanaSavedObjectMeta.searchSourceJSON.index",
        "type": "index-pattern",
        "id": "ecommerce-test-pattern"
      }
    ]
  }'
```
{% include copy.html %}

### 示例响应

```json
{
  "type": "visualization",
  "id": "sales-by-region",
  "attributes": {
    "title": "Sales by region",
    "visState": "{\"type\":\"pie\"}",
    "kibanaSavedObjectMeta": {
      "searchSourceJSON": "{}"
    }
  },
  "references": [
    {
      "name": "kibanaSavedObjectMeta.searchSourceJSON.index",
      "type": "index-pattern",
      "id": "ecommerce-test-pattern"
    }
  ],
  "migrationVersion": {
    "visualization": "7.10.0"
  },
  "updated_at": "2026-09-08T20:30:46.728Z",
  "version": "WzcxLDhd",
  "namespaces": ["default"]
}
```

要在一个请求中创建多个对象，请将它们发送到 `_bulk_create` 端点，该端点接受相同的 `overwrite` 参数:

```bash
curl -X POST "http://localhost:5601/api/saved_objects/_bulk_create" \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -d '[{"type": "visualization", "id": "sales-by-day", "attributes": {"title": "Sales by day", "visState": "{}", "kibanaSavedObjectMeta": {"searchSourceJSON": "{}"}}}]'
```
{% include copy.html %}

响应在 `saved_objects` 数组中包含创建的对象。

## 更新保存的对象

更新保存对象 API 更新现有保存对象的属性。您发送的字段替换对象的相应字段，您省略的字段保持不变。

### 端点

```json
PUT {osd_host}:{port}/api/saved_objects/{type}/{id}
```

### 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `attributes` | Object | 要更新的对象字段。必需。|
| `references` | Array | 要替换的引用。发送此字段会替换对象的整个引用列表。可选。|

### 示例请求

```bash
curl -X PUT "http://localhost:5601/api/saved_objects/visualization/sales-by-region" \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -d '{"attributes": {"title": "Sales by region and month"}}'
```
{% include copy.html %}

### 示例响应

响应包含更新的字段而不是完整对象:

```json
{
  "id": "sales-by-region",
  "type": "visualization",
  "updated_at": "2026-09-08T20:30:47.950Z",
  "version": "WzczLDhd",
  "namespaces": ["default"],
  "attributes": {
    "title": "Sales by region and month"
  }
}
```

## 删除保存的对象

删除保存对象 API 删除保存的对象。删除其他对象引用的对象(例如可视化使用的索引模式)会使这些对象缺少引用。在删除对象之前，使用 **Dashboards 管理** > **保存的对象**中的**关系**操作或[查找保存对象 API](#查找保存的对象) 返回的 `references` 字段检查依赖于该对象的内容。

### 端点

```json
DELETE {osd_host}:{port}/api/saved_objects/{type}/{id}
```

### 示例请求

```bash
curl -X DELETE "http://localhost:5601/api/saved_objects/visualization/sales-by-day" \
  -H 'osd-xsrf: true'
```
{% include copy.html %}

### 示例响应

```json
{}
```

## 导出保存的对象

导出保存对象 API 将保存的对象导出为换行符分隔的 JSON (NDJSON)。每行是一个保存对象，最后一行总结导出。

导出仅包含服务请求的租户的对象，因此每个租户的备份需要每个租户一个请求。有关更多信息，请参阅[选择租户](#选择租户)。

### 端点

```json
POST {osd_host}:{port}/api/saved_objects/_export
```

### 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `type` | String 或 Array | 要导出的保存对象类型，例如 `visualization`。提供 `type` 或 `objects`。|
| `objects` | Array | 要导出的特定保存对象，每个都有 `type` 和 `id`。提供 `type` 或 `objects`。|
| `includeReferencesDeep` | Boolean | 是否也导出导出对象依赖的对象，例如其索引模式。设置为 `true` 以便可以将导出导入到尚未包含这些引用的集群中。可选。默认为 `false`。|
| `search` | String | 将导出限制为匹配对象的查询字符串，例如 `Sales*`。与 `type` 一起使用。可选。|
| `excludeExportDetails` | Boolean | 是否省略输出末尾的摘要行。可选。默认为 `false`。|
| `workspaces` | Array | 要从中导出对象的工作区。与 `type` 一起使用。可选。|

发送到工作区路径的请求限于该工作区，即使请求体省略 `workspaces`:

```json
POST {osd_host}:{port}/w/{workspace_id}/api/saved_objects/_export
```
{% include copy.html %}

相同的路径前缀将导入的对象与工作区关联，因此您可以使用它代替[导入保存对象 API](#导入保存的对象) 的 `workspaces` 查询参数。

发送到工作区路径的请求可以导出该工作区的对象和不属于任何工作区的对象。在 `objects` 中请求不同工作区的对象会返回以下错误:

```json
{"statusCode": 400, "error": "Bad Request", "message": "Bad Request", "attributes": {"objects": [{"id": "test-viz", "type": "visualization", "attributes": {}, "references": [], "error": {"statusCode": 403, "error": "Forbidden", "message": "Saved object does not belong to the workspace"}}]}}
```

### 示例请求

以下请求导出一个可视化及其引用的索引模式:

```bash
curl -X POST "http://localhost:5601/api/saved_objects/_export" \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -d '{"objects": [{"type": "visualization", "id": "test-viz"}], "includeReferencesDeep": true}' \
  -o export.ndjson
```
{% include copy.html %}

要导出每个可视化而不是特定的，请将 `objects` 替换为 `"type": "visualization"`。

### 示例响应

NDJSON 输出的最后一行总结导出:

```json
{"exportedCount": 2, "missingRefCount": 0, "missingReferences": []}
```

### 导出所有保存的对象

要备份整个 OpenSearch Dashboards 实例，请列出要导出的类型:

```bash
curl -X POST "http://localhost:5601/api/saved_objects/_export" \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -d '{"type": ["config", "index-pattern", "search", "visualization", "dashboard", "url", "query"], "includeReferencesDeep": true}' \
  -o backup.ndjson
```
{% include copy.html %}

启用多租户时，如[选择租户](#选择租户)中所述，对每个租户重复请求。

已安装的插件注册其他类型，因此一个实例中可用的类型可能与另一个实例中的不同。要查看实例包含的类型，请查看 **Dashboards 管理** > **保存的对象**中的**类型**过滤器。请求无法导出的类型会返回以下错误:

```json
{"statusCode": 400, "error": "Bad Request", "message": "Trying to export non-exportable type(s): bogus-type"}
```

## 导入保存的对象

导入保存对象 API 从[导出保存对象 API](#导出保存的对象) 或从 **Dashboards 管理** > **保存的对象**导出生成的 NDJSON 文件导入保存的对象。将文件作为 `file` 字段中的多部分表单数据发送。文件必须使用 `.ndjson` 扩展名。

### 端点

```json
POST {osd_host}:{port}/api/saved_objects/_import
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `overwrite` | Boolean | 是否替换已存在的保存对象。默认为 `false`，这会导致冲突的对象被报告为错误而不是导入。不能与 `createNewCopies` 结合使用。|
| `createNewCopies` | Boolean | 是否以新 ID 导入对象，保留现有对象。不能与 `overwrite` 结合使用。|
| `dataSourceId` | String | 启用多数据源时，要将导入对象附加到的数据源 ID。|
| `workspaces` | String 或 Array | 要将对象导入到的工作区。|

### 示例请求

```bash
curl -X POST "http://localhost:5601/api/saved_objects/_import?overwrite=true" \
  -H 'osd-xsrf: true' \
  --form file=@export.ndjson
```
{% include copy.html %}

### 示例响应

```json
{
  "successCount": 2,
  "success": true,
  "successResults": [
    {
      "type": "index-pattern",
      "id": "ecommerce-test-pattern",
      "meta": {
        "title": "ecommerce-test",
        "icon": "indexPatternApp"
      },
      "overwrite": true
    },
    {
      "type": "visualization",
      "id": "test-viz",
      "meta": {
        "title": "Sales by customer",
        "icon": "visualizeApp"
      },
      "overwrite": true
    }
  ]
}
```

### 导入错误

导入可能对某些对象失败而对其他对象成功。当任何对象失败时，`success` 为 `false`，每个失败都出现在 `errors` 中，带有标识原因的 `error.type` 字段:

```json
{
  "successCount": 0,
  "success": false,
  "errors": [
    {
      "id": "orphan-viz",
      "type": "visualization",
      "title": "Orphan",
      "meta": {
        "title": "Orphan",
        "icon": "visualizeApp"
      },
      "error": {
        "type": "missing_references",
        "references": [
          {
            "type": "index-pattern",
            "id": "does-not-exist"
          }
        ]
      }
    }
  ]
}
```

下表列出了最常见的错误类型。

| 错误类型 | 原因 | 解决方案 |
| :--- | :--- | :--- |
| `missing_references` | 对象引用导入不包含且目标实例没有的对象，例如索引模式。| 将 `includeReferencesDeep` 设置为 `true` 再次导出源对象，创建缺失的对象，或使用[解决导入错误 API](#解决导入错误) 忽略引用。|
| `conflict` | 具有相同类型和 ID 的对象已存在。| 使用 `overwrite=true` 或 `createNewCopies=true` 重试。|
| `unsupported_type` | 没有已安装的插件注册该对象的类型。| 安装提供该类型的插件或从文件中删除该对象。|

因为即使对象导入失败，响应也返回 `200` 状态代码，所以在编写导入脚本时检查 `success` 字段而不是状态代码。
{: .note}

## 解决导入错误

解决导入错误 API 使用每个对象的指令重试失败的导入，例如覆盖特定对象或忽略缺失的引用。发送导入使用的相同 NDJSON 文件，以及列出要重试的对象的 `retries` 字段。

### 端点

```json
POST {osd_host}:{port}/api/saved_objects/_resolve_import_errors
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `createNewCopies` | Boolean | 是否以新 ID 导入重试的对象。默认为 `false`。|
| `dataSourceId` | String | 要将导入对象附加到的数据源 ID。|
| `workspaces` | String 或 Array | 要将对象导入到的工作区。|

### 请求体字段

将以下字段作为多部分表单数据发送。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `file` | File | 失败导入使用的 NDJSON 文件。必需。|
| `retries` | Array | 要重试的对象。必需。|
| `retries.type` | String | 要重试的对象类型。必需。|
| `retries.id` | String | 要重试的对象 ID。必需。|
| `retries.overwrite` | Boolean | 是否替换现有对象。默认为 `false`。|
| `retries.destinationId` | String | 要分配给导入对象的 ID。|
| `retries.replaceReferences` | Array | 要重定向的引用，每个都有 `type`、`from` ID 和 `to` ID。|
| `retries.ignoreMissingReferences` | Boolean | 即使引用缺失也导入对象。|

### 示例请求

以下请求重试索引模式缺失的可视化，导入它而不带引用:

```bash
curl -X POST "http://localhost:5601/api/saved_objects/_resolve_import_errors" \
  -H 'osd-xsrf: true' \
  --form file=@export.ndjson \
  --form 'retries=[{"type": "visualization", "id": "orphan-viz", "ignoreMissingReferences": true}]'
```
{% include copy.html %}

### 示例响应

```json
{
  "successCount": 1,
  "success": true,
  "successResults": [
    {
      "type": "visualization",
      "id": "orphan-viz",
      "meta": {
        "title": "Orphan",
        "icon": "visualizeApp"
      }
    }
  ]
}
```

## 限制

以下限制和注意事项适用于保存对象 API。

### 文件格式

导入端点仅接受扩展名为 `.ndjson` 的文件。具有任何其他扩展名的文件会返回 `{"statusCode": 400, "error": "Bad Request", "message": "Invalid file extension .json"}`。旧版 `/api/opensearch-dashboards/dashboards/export` 端点生成单个 JSON 文档而不是 NDJSON，因此其输出无法使用 `_import` 导入。使用 `_export` 或从 **Dashboards 管理** > **保存的对象**导出对象，然后导入生成的 NDJSON 文件。

### 请求大小

导入端点受 `savedObjects.maxImportPayloadBytes` 设置限制，默认为 `26214400` (25 MB)。`server.maxPayloadBytes` 设置默认为 `1048576` (1 MB)，适用于其他 OpenSearch Dashboards 路由，不会提高或降低导入限制。

小于 25 MB 的文件收到 `413 Request Entity Too Large` 响应通常来自 OpenSearch Dashboards 前面的代理，而不是来自 OpenSearch Dashboards 本身。提高代理的正文大小限制，例如 NGINX 中的 `client_max_body_size` 或 NGINX Ingress 控制器中的 `proxy-body-size`。

### 对象数量

单次导出或导入受 `savedObjects.maxImportExportSize` 设置限制为 `10000` 个对象。按类型或搜索词拆分较大的传输。

### 冲突参数

`overwrite` 和 `createNewCopies` 参数不能一起使用。同时发送两者会返回以下错误:

```json
{"statusCode": 400, "error": "Bad Request", "message": "[request query]: cannot use [overwrite] with [createNewCopies]"}
```

### 版本兼容性

将 NDJSON 文件导入运行与导出它的实例相同版本的 OpenSearch Dashboards 的实例，或更高版本。对象在导入时向前迁移，但不能向后迁移。从较新版本导出的对象会失败并显示类似以下的错误:

```
Document "test-viz" has property "visualization" which belongs to a more recent version of OpenSearch Dashboards [7.10.0]. The last known version is [7.9.3]
```

## 相关文档

- [导出和导入保存的对象]({{site.url}}{{site.baseurl}}/dashboards/management/saved-objects/)
- [报告 API]({{site.url}}{{site.baseurl}}/dashboards/reporting/api/)
- [保存对象的访问控制列表]({{site.url}}{{site.baseurl}}/dashboards/management/acl/)
- [索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)
