---
layout: default
title: 获取记忆
parent: 记忆 API
grand_parent: ML Commons API
nav_order: 20
---

# 获取记忆
**2.12 版本引入**
{: .label .label-purple }

使用此 API 检索[对话式搜索]({{site.url}}{{site.baseurl}}/search-plugins/conversational-search/)的对话记忆。

要检索记忆信息，您可以：

- [通过 ID 获取记忆](#通过-id-获取记忆)。
- [获取所有记忆](#获取所有记忆)。

要检索记忆的消息信息，您可以：

- [获取记忆中的所有消息]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/get-message#get-all-messages-within-a-memory)。
- [搜索记忆中的消息]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/search-message/)。

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}

## 通过 ID 获取记忆

您可以使用 `memory_id` 检索记忆信息。响应包含记忆中的所有消息。

### 路径和 HTTP 方法

```json
GET /_plugins/_ml/memory/<memory_id>
```
### 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`memory_id` | 字符串 | 要检索的记忆的 ID。

#### 请求示例

```json
GET /_plugins/_ml/memory/N8AE1osB0jLkkocYjz7D
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "memory_id": "gW8Aa40BfUsSoeNTvOKI",
  "create_time": "2024-02-02T18:07:06.887061463Z",
  "updated_time": "2024-02-02T19:01:32.121444968Z",
  "name": "Conversation for a RAG pipeline",
  "user": "admin"
}
```

## 获取所有记忆

使用此命令获取所有记忆。

### 路径和 HTTP 方法

```json
GET /_plugins/_ml/memory
```

### 查询参数

使用以下查询参数自定义结果。所有查询参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`max_results` | 整数 | 要返回的最大结果数。如果记忆数量少于 `max_results` 中设置的数量，响应仅返回存在的记忆数量。默认值为 `10`。
`next_token` | 整数 | 要返回的记忆排序列表中第一个记忆的索引。记忆按 `create_time` 排序。例如，如果存在记忆 A、B 和 C，`next_token=1` 返回记忆 B 和 C。默认值为 `0`（返回所有记忆）。

### 分页结果

`next_token` 参数提供要在结果中返回的记忆排序列表中第一个记忆的有序位置。当在后续的获取记忆调用之间添加了记忆时，列出的记忆之一将在结果中重复。例如，假设当前的记忆有序列表是 `BCDEF`，其中 `B` 是最近创建的记忆。当您使用 `next_token=0` 和 `max_results=3` 调用获取记忆 API 时，API 返回 `BCD`。假设您随后创建了另一个记忆 A。记忆列表现在显示为 `ABCDEF`。下次您使用 `next_token=3` 和 `max_results=3` 调用获取记忆 API 时，您将在结果中收到 `DEF`。请注意，`D` 将在第一批和第二批结果中返回。下图说明了重复情况。

请求 | 记忆列表（返回的记忆用括号括起来） | 响应中返回的结果
:--- | :--- | :---
获取记忆 (next_token = 0, max_results = 3) | [BCD]EF | BCD
创建记忆            | ABCDEF | -
获取记忆 (next_token = 3, max_results = 3) -> ABC[DEF] | DEF


#### 请求示例：获取所有记忆

```json
GET /_plugins/_ml/memory/
```
{% include copy-curl.html %}

#### 请求示例：分页结果

```json
GET /_plugins/_ml/memory?max_results=2&next_token=1
```

#### 响应示例

```json
{
  "memories": [
    {
      "memory_id": "gW8Aa40BfUsSoeNTvOKI",
      "create_time": "2024-02-02T18:07:06.887061463Z",
      "updated_time": "2024-02-02T19:01:32.121444968Z",
      "name": "Conversation for a RAG pipeline",
      "user": "admin"
    }
  ]
}
```

## 响应字段

下表列出了可用的响应字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `memory_id` | 字符串 | 记忆 ID。 |
| `create_time` | 字符串 | 记忆创建的时间。 |
| `updated_time` | 字符串 | 记忆最后更新的时间。 |
| `name` | 字符串 | 记忆名称。 |
| `user` | 字符串 | 创建记忆的用户的用户名。 |
