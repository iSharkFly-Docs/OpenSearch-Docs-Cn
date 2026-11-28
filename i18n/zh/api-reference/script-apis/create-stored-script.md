---
layout: default
title: 创建或更新存储脚本
parent: 脚本 API
nav_order: 1
---

# 创建或更新存储脚本
**1.0 版本引入**
{: .label .label-purple }

创建或更新存储脚本或搜索模板。

有关 Painless 脚本的更多信息，请参阅：

* [k-NN Painless 脚本扩展]({{site.url}}{{site.baseurl}}/search-plugins/knn/painless-functions/)。

* [k-NN]({{site.url}}{{site.baseurl}}/search-plugins/knn/index/)。


## 路径参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| script-id | 字符串 | 存储脚本或搜索模板 ID。在整个集群中必须是唯一的。必需。 |

## 查询参数

所有参数都是可选的。

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| context | 字符串 | 脚本或搜索模板运行的上下文。为防止错误，API 会立即在此上下文中编译脚本或模板。 |
| cluster_manager_timeout | 时间 | 等待连接到集群管理器的时间量。默认为 30 秒。 |
| timeout | 时间 | 等待响应的时间段。如果在超时值之前未收到响应，请求将失败并返回错误。默认为 30 秒。|

## 请求字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| script | 对象 | 定义脚本或搜索模板、其参数及其语言。请参阅下面的*脚本对象*。 |

*脚本对象*

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| lang | 字符串 | 脚本语言。必需。 |
| source | 字符串或对象 | 必需。<br /> <br /> 对于脚本，是包含脚本内容的字符串。<br /> <br /> 对于搜索模板，是定义搜索模板的对象。支持与[搜索]({{site.url}}{{site.baseurl}}/api-reference/search) API 请求正文相同的参数。搜索模板还支持 Mustache 变量。 |

#### 示例请求

示例使用名为 `books` 的索引，其中包含以下文档：

````json
{"index":{"_id":1}}
{"name":"book1","author":"Faustine","ratings":[4,3,5]}
{"index":{"_id":2}}
{"name":"book2","author":"Amit","ratings":[5,5,5]}
{"index":{"_id":3}}
{"name":"book3","author":"Gilroy","ratings":[2,1,5]}
````

以下请求创建 Painless 脚本 `my-first-script`。它对每本书的评分求和并在输出中显示总和。

````json
PUT _scripts/my-first-script
{
  "script": {
      "lang": "painless",
      "source": """
          int total = 0;
          for (int i = 0; i < doc['ratings'].length; ++i) {
            total += doc['ratings'][i];
          }
          return total;
        """
  }
}
````
{% include copy.html %}

上面的示例使用 OpenSearch Dashboards 中开发工具控制台的语法。你也可以使用 curl 请求。
{: .note }

以下 curl 请求等效于前面的 Dashboards 控制台示例：

````json
curl -XPUT "http://opensearch:9200/_scripts/my-first-script" -H 'Content-Type: application/json' -d'
{
  "script": {
      "lang": "painless",
      "source": "\n          int total = 0;\n          for (int i = 0; i < doc['\''ratings'\''].length; ++i) {\n            total += doc['\''ratings'\''][i];\n          }\n          return total;\n        "
  }
}'
````
{% include copy.html %}


以下请求创建 Painless 脚本 `my-first-script`，它对每本书的评分求和并在输出中显示总和：

````json
PUT _scripts/my-first-script
{
  "script": {
      "lang": "painless",
      "source": """
          int total = 0;
          for (int i = 0; i < doc['ratings'].length; ++i) {
            total += doc['ratings'][i];
          }
          return total;
        """
  }
}
````
{% include copy-curl.html %}

有关运行脚本的信息，请参阅[执行 Painless 存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/exec-stored-script/)。

#### 示例响应

`PUT _scripts/my-first-script` 请求返回以下字段：

````json
{
  "acknowledged" : true
}
````

要确定脚本是否成功创建，请使用[获取存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/get-stored-script/) API，将脚本名称作为 `script` 路径参数传递。
{: .note}

### 响应字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| acknowledged | 布尔值 | 请求是否被接收。 |

## 创建或更新带参数的存储脚本

Painless 脚本支持使用 `params` 将变量传递给脚本。

#### 示例

以下请求创建 Painless 脚本 `multiplier-script`。请求对每本书的评分求和，将求和值乘以 `multiplier` 参数，并在输出中显示结果：

````json
PUT _scripts/multiplier-script
{
  "script": {
      "lang": "painless",
      "source": """
          int total = 0;
          for (int i = 0; i < doc['ratings'].length; ++i) {
            total += doc['ratings'][i];
          }
          return total * params['multiplier'];
        """
  }
}
````
{% include copy-curl.html %}

### 示例响应

`PUT _scripts/multiplier-script` 请求返回以下字段：

````json
{
  "acknowledged" : true
}
````
