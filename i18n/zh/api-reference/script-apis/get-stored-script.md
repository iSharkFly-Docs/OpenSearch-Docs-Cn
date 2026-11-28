---
layout: default
title: 获取存储脚本
parent: 脚本 API
nav_order: 3
---

# 获取存储脚本
**1.0 版本引入**
{: .label .label-purple }

检索存储脚本。

## 路径参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| script | 字符串 | 存储脚本或搜索模板名称。必需。|

## 查询参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| cluster_manager_timeout | 时间 | 等待连接到集群管理器的时间量。可选，默认为 `30s`。 |

#### 示例请求

以下请求检索 `my-first-script` 存储脚本。

````json
GET _scripts/my-first-script
````
{% include copy-curl.html %}

#### 示例响应

`GET _scripts/my-first-script` 请求返回以下字段：

````json
{
  "_id" : "my-first-script",
  "found" : true,
  "script" : {
    "lang" : "painless",
    "source" : """
          int total = 0;
          for (int i = 0; i < doc['ratings'].length; ++i) {
            total += doc['ratings'][i];
          }
          return total;
        """
  }
}
````

## 响应字段

`GET _scripts/my-first-script` 请求返回以下响应字段：

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| _id | 字符串 | 脚本的名称。 |
| found | 布尔值 | 请求的脚本存在并已检索到。 |
| script | 对象 | 脚本定义。请参阅[脚本对象](#脚本对象)。  |

#### 脚本对象

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| lang | 字符串 | 脚本的语言。 |
|  source | 字符串 | 脚本的正文。 |
