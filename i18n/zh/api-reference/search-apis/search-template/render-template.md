---
layout: default
title: 渲染模板
parent: 搜索模板
grand_parent: 搜索 API
nav_order: 10
redirect_from:
  - /api-reference/render-template/
  - /api-reference/search-apis/render-template/
---

# 渲染模板 API
**引入版本 1.0**
{: .label .label-purple }

渲染模板 API 通过替换参数来预览从[搜索模板]({{site.url}}{{site.baseurl}}/search-plugins/search-template/)生成的最终查询，而不执行搜索。

## 端点

```json
GET /_render/template
POST /_render/template
GET /_render/template/{id}
POST /_render/template/{id}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `id` | 字符串 | 要渲染的搜索模板的 ID。|

## 请求体字段

下表列出了可用的请求体字段。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `id` | 条件性 | 字符串 | 要渲染的搜索模板的 ID。如果 ID 在路径中提供或通过 `source` 指定内联模板，则不需要。|
| `params` | 否 | 对象 | 替换模板中找到的 Mustache 变量的值列表（键值对）。键值对必须存在于要搜索的文档中。|
| `source` | 条件性 | 对象 | 如果未指定搜索模板，则要渲染的内联搜索模板。支持与[搜索]({{site.url}}{{site.baseurl}}/api-reference/search/) API 请求和 [Mustache](https://mustache.github.io/mustache.5.html) 变量相同的参数。|

## 示例请求

以下两个示例请求都使用模板 ID 为 `play_search_template` 的搜索模板：

```json
{
  "source": {
    "query": {
      "match": {
        "play_name": "{% raw %}{{play_name}}{% endraw %}"
      }
    }
  },
  "params": {
    "play_name": "Henry IV"
  }
}
```
{% include copy.html %}

### 使用模板 ID 渲染模板

以下示例请求验证 ID 为 `play_search_template` 的搜索模板：

<!-- spec_insert_start
component: example_code
rest: POST /_render/template
body: |
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV"
  }
}
-->
{% capture step1_rest %}
POST /_render/template
{
  "id": "play_search_template",
  "params": {
    "play_name": "Henry IV"
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.render_search_template(
  body =   {
    "id": "play_search_template",
    "params": {
      "play_name": "Henry IV"
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 使用 `_source` 渲染模板

如果您不想使用已保存的模板，或者想在保存之前测试模板，您可以使用 `_source` 参数使用 [Mustache](https://mustache.github.io/mustache.5.html) 变量测试模板，如以下示例所示：

```json
{
  "source": {
     "from": "{% raw %}{{from}}{{^from}}0{{/from}}{% endraw %}",
     "size": "{% raw %}{{size}}{{^size}}10{{/size}}{% endraw %}",
    "query": {
      "match": {
        "play_name": "{% raw %}{{play_name}}{% endraw %}"
      }
    }
  },
  "params": {
    "play_name": "Henry IV"
  }
}
```
{% include copy.html %}

## 示例响应

OpenSearch 响应有关模板输出的信息：

```json
{
  "template_output": {
    "from": "0",
    "size": "10",
    "query": {
      "match": {
        "play_name": "Henry IV"
      }
    }
  }
}
```
