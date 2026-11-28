---
layout: default
title: 删除脚本
parent: 脚本 API
nav_order: 4
---

# 删除脚本
**1.0 版本引入**
{: .label .label-purple }

删除存储脚本

## 路径参数

路径参数是可选的。

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| script-id | 字符串 | 要删除的脚本 ID。 |

## 查询参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| cluster_manager_timeout | 时间 | 等待连接到集群管理器的时间量。可选，默认为 `30s`。 |
| timeout | 时间 | 等待响应的时间段。如果在超时值之前未收到响应，请求将被丢弃。

#### 示例请求

以下请求删除 `my-first-script` 脚本：

````json
DELETE _scripts/my-script
````
{% include copy-curl.html %}

#### 示例响应

`DELETE _scripts/my-first-script` 请求返回以下字段：

````json
{
  "acknowledged" : true
}
````

要确定存储脚本是否成功删除，请使用[获取存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/get-stored-script/) API，将脚本名称作为 `script` 路径参数传递。

## 响应字段

请求返回以下响应字段：

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| acknowledged | 布尔值 | 删除脚本请求是否被接收。 |
