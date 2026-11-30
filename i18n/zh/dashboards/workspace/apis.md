---
layout: default
title: 工作区 API
parent: 工作区
nav_order: 10
---

# 工作区 API
**2.18 版本引入**
{: .label .label-purple }

使用工作区 API 管理 OpenSearch Dashboards 中的工作区。

这些端点由 OpenSearch Dashboards 提供服务，因此将请求发送到 OpenSearch Dashboards 主机和端口 (默认为 `5601`)。使用 `POST`、`PUT` 或 `DELETE` 的请求需要 `osd-xsrf: true` 标头。为 Kibana OSS 编写的脚本会发送 `kbn-xsrf: true` 标头，OpenSearch Dashboards 会拒绝这些请求并显示错误 `Request must contain a osd-xsrf header`。要修复此错误，请在脚本中将 `kbn-xsrf` 替换为 `osd-xsrf`。

## 列出工作区

您可以使用以下端点检索工作区列表:

```json
POST {osd_host}:{port}/api/workspaces/_list
```
{% include copy.html %}

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `search` | String | 可选 | 用于使用简单查询语法过滤工作区的查询字符串，例如 `simple_query_string`。|
| `searchFields` | Array | 可选 | 指定对哪些字段执行搜索查询。|
| `sortField` | String | 可选 | 用于排序结果的字段名称。|
| `sortOrder` | String | 可选 | 指定升序或降序排序顺序。|
| `perPage` | Number | 可选 | 每页工作区结果的数量。|
| `page` | Number | 可选 | 要检索的结果页数。|
| `permissionModes` | Array | 可选 | 要过滤的权限列表。|

#### 示例请求

```json
curl -k -u admin:admin \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -X POST 'https://localhost:5601/api/workspaces/_list' \
  -d '{}'
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
  "success": true,
  "result": {
    "page": 1,
    "per_page": 20,
    "total": 1,
    "workspaces": [
      {
        "name": "test4",
        "description": "test4",
        "features": [
          "use-case-all"
        ],
        "lastUpdatedTime": "2025-09-10T14:47:04.741Z",
        "id": "B9Le1w",
        "permissionMode": "read"
      }
    ]
  }
}
```

## 获取工作区

您可以使用以下端点检索单个工作区:

```json
GET {osd_host}:{port}/api/workspaces/{id}
```
{% include copy.html %}

下表列出了可用的路径参数。所有路径参数都是必需的。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `<id>` | String | 必需 | 标识要检索的唯一工作区。|

#### 示例请求

```json
curl -k -u admin:admin -X GET 'https://localhost:5601/api/workspaces/B9Le1w'
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
  "success": true,
  "result": {
    "name": "test4",
    "description": "test4",
    "features": [
      "use-case-all"
    ],
    "lastUpdatedTime": "2025-09-10T14:47:04.741Z",
    "id": "B9Le1w"
  }
}
```

## 创建工作区

您可以使用以下端点创建工作区:

```json
POST {osd_host}:{port}/api/workspaces
```
{% include copy.html %}

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `attributes` | Object | 必需 | 定义工作区属性。|
| `attributes.id` | String | 可选 | 工作区的 ID。|
| `permissions` | Object | 可选 | 指定工作区的权限。|
| `settings` | Object | 可选 | 指定工作区的设置。|

#### 示例请求

```json
curl -k -XPOST "https://localhost:5601/api/workspaces" \
  -H "Content-Type: application/json" \
  -H "osd-xsrf: true" \
  -d '{
    "attributes": {
      "id": "my_workspace",
      "name": "test4",
      "description": "test4",
      "features": ["use-case-all"]
    }
  }' -u admin:admin
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
    "success": true,
    "result": {
        "id": "B9Le1w"
    }
}
```

## 更新工作区

您可以使用以下端点更新工作区的属性和权限:

```json
PUT {osd_host}:{port}/api/workspaces/{id}
```
{% include copy.html %}

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `<id>` | String | 必需 | 标识要检索的唯一工作区。|
| `attributes` | Object | 必需 | 定义工作区属性。|
| `permissions` | Object | 可选 | 指定工作区的权限。|

#### 不带 permissions 对象的示例请求

```json
curl -k -XPUT "https://localhost:5601/api/workspaces/B9Le1w" \
  -H "Content-Type: application/json" \
  -H "osd-xsrf: true" \
  -d '{
    "attributes": {
      "name": "test5",
      "description": "Updated description"
    }
  }' -u admin:admin
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
    "success": true,
    "result": true
}
```

#### 带 permissions 对象的示例请求

当请求包含 `permissions` 对象时，每个用户或组必须分配所需访问级别所需的权限模式集。例如，只读访问需要 `library_read` 和 `read` 权限模式:

```json
curl -k -u admin:admin \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -X PUT 'https://localhost:5601/api/workspaces/B9Le1w' \
  -d '{
    "attributes": {},
    "settings": {
      "permissions": {
        "library_write": { "users": ["obs-admin-user"] },
        "write": { "users": ["obs-admin-user"] },
        "library_read": { "groups": ["obs-read-users"] },
        "read": { "groups": ["obs-read-users"] }
      }
    }
  }'
```
{% include copy.html %}

有关权限模式及其提供的访问级别的完整列表，请参阅[定义工作区协作者]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#defining-workspace-collaborators)。

## 删除工作区

您可以使用以下端点删除工作区:

```json
DELETE {osd_host}:{port}/api/workspaces/{id}
```
{% include copy.html %}

下表列出了可用的路径参数。所有路径参数都是必需的。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `<id>` | String | 必需 | 标识要检索的唯一工作区。|

#### 示例请求

```json
curl -k -u admin:admin \
  -H 'osd-xsrf: true' \
  -X DELETE 'https://localhost:5601/api/workspaces/B9Le1w'
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
    "success": true,
    "result": true
}
```

## 复制保存的对象

您可以使用以下端点在工作区之间复制保存的对象:

```json
POST {osd_host}:{port}/api/workspaces/_duplicate_saved_objects
```
{% include copy.html %}

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `objects` | Array | 必需 | 指定要复制的保存对象。|
| `targetWorkspace` | String | 必需 | 标识复制的目标工作区。|
| `includeReferencesDeep` | Boolean | 可选 | 确定是否将所有引用的对象复制到目标工作区。默认为 `true`。|

下表列出了 `objects` 参数中对象的属性。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `type` | String | 必需 | 定义保存对象的分类，如 `index-pattern`、`config` 或 `dashboard`。|
| `id` | String | 必需 | 保存对象的 ID。|

#### 示例请求

```json
curl -k -u admin:admin \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -X POST 'https://localhost:5601/api/workspaces/_duplicate_saved_objects' \
  -d '{
    "objects": [
      { "type": "index-pattern", "id": "619cc200-ecd0-11ee-95b1-e7363f9e289d" }
    ],
    "targetWorkspace": "9gt4lB"
  }'
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
    "successCount": 1,
    "success": true,
    "successResults": [
        {
            "type": "index-pattern",
            "id": "619cc200-ecd0-11ee-95b1-e7363f9e289d",
            "meta": {
                "title": "test*",
                "icon": "indexPatternApp"
            },
            "destinationId": "f4b724fd-9647-4bbf-bf59-610b43a62c75"
        }
    ]
}
```

## 关联保存的对象

您可以使用以下端点将保存的对象与工作区关联:

```json
POST {osd_host}:{port}/api/workspaces/_associate
```
{% include copy.html %}

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `workspaceId` | String | 必需 | 标识对象关联的目标工作区。|
| `savedObjects` | Array | 必需 | 指定要复制的保存对象列表。|

下表列出了 `savedObjects` 参数中对象的属性。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `type` | String | 必需 | 定义保存对象的分类，如 `index-pattern`、`config` 或 `dashboard`。|
| `id` | String | 必需 | 保存对象的 ID。|

#### 示例请求

```json
curl -k -u admin:admin \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -X POST 'https://localhost:5601/api/workspaces/_associate' \
  -d '{
    "savedObjects": [
      { "type": "index-pattern", "id": "619cc200-ecd0-11ee-95b1-e7363f9e289d" }
    ],
    "workspaceId": "9gt4lB"
  }'
```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
    "success": true,
    "result": [
        {
            "id": "619cc200-ecd0-11ee-95b1-e7363f9e289d",
        }
    ]
}
```

## 取消关联保存的对象

您可以使用以下端点将保存的对象与工作区取消关联:

```json
POST {osd_host}:{port}/api/workspaces/_dissociate
```
{% include copy.html %}

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `workspaceId` | String | 必需 | 要与对象关联的目标工作区。|
| `savedObjects` | Array | 必需 | 要复制的保存对象列表。|

下表列出了 `savedObjects` 参数的属性。

| 参数 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `type` | String | 必需 | 保存对象的类型，如 `index-pattern`、`config` 或 `dashboard`。|
| `id` | String | 必需 | 保存对象的 ID。|

#### 示例请求

```json
curl -k -u admin:admin \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  -X POST 'https://localhost:5601/api/workspaces/_dissociate' \
  -d '{
    "savedObjects": [
      { "type": "index-pattern", "id": "619cc200-ecd0-11ee-95b1-e7363f9e289d" }
    ],
    "workspaceId": "9gt4lB"
  }'

```
{% include copy.html %}

以下示例响应显示成功的 API 调用:

```json
{
    "success": true,
    "result": [
        {
            "id": "619cc200-ecd0-11ee-95b1-e7363f9e289d",
        }
    ]
}
```
