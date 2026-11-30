---
layout: default
title: UBI JavaScript 收集器
parent: 用户行为洞察
grand_parent: 优化搜索质量
has_children: false
nav_order: 10
---

# 如何使用 UBI JavaScript 收集器

UBI 附带一个非常基础的 JavaScript 客户端，用于管理特定搜索的 `query_id` 生命周期，并可以创建 UBI 事件数据结构并为特定操作存储它们。

有关模式的更多信息，请参阅 [UBI 索引模式]({{site.url}}{{site.baseurl}}/search-plugins/ubi/schemas/)。

我们建议使用客户端作为起点来满足您的特定需求。

## 安装

客户端是一个单独的文件（[ubi.js](https://github.com/opensearch-project/user-behavior-insights/tree/main/ubi-javascript-collector/ubi.js)），仅依赖于 `axios` 库。
<!-- vale off -->
从 [https://github.com/opensearch-project/user-behavior-insights/tree/main/ubi-javascript-collector/ubi.js](https://github.com/opensearch-project/user-behavior-insights/tree/main/ubi-javascript-collector/ubi.js) 下载。
<!-- vale on -->

要引用事件并创建客户端，请使用以下代码：

```js
import { UbiEvent } from './ubi';
import { UbiEventAttributes } from './ubi'
import { UbiClient } from './ubi'

const ubiClient = new  UbiClient('http://localhost:9200');
```
{% include copy.html %}


## 创建事件

以下代码跟踪在电子商务应用程序中将商品添加到购物车。它使用 `UbiEvent` 和 `UbiEventAttributes` 类来封装事件详情，然后可以发送到跟踪系统：
```js
var event = new UbiEvent(
    'add_to_cart', 
    client_id, 
    session_id, 
    getQueryId(), 
    new UbiEventAttributes('product', item.primary_ean, item.title, item), 
    item.title + ' (' + item.id + ')'
);
```
{% include copy.html %}

### 参数

1. **事件名称**：
   - `'add_to_cart'` -- 此字符串表示正在跟踪的事件类型。

2. **客户端 ID**：
   - `client_id` -- 保存客户端唯一标识符的变量。这有助于区分不同的用户或会话。

3. **会话 ID**：
   - `session_id` -- 包含用户会话唯一标识符的变量。这用于跟踪特定会话内的用户交互。

4. **查询 ID**：
   - `getQueryId()` -- 检索当前查询 ID 的函数调用，它可能代表特定的搜索或交互上下文。

5. **UbiEventAttributes**：
   - 这是 `UbiEventAttributes` 类的实例，它封装了关于事件的额外详情：
     - **类型**：
       - `'product'` -- 指定属性类型与产品相关。
     - **主 EAN**：
       - `item.primary_ean` -- 产品的 EAN 格式唯一标识符。
     - **标题**：
       - `item.title` -- 产品的名称或描述。
     - **商品**：
       - `item` -- 包含所有相关详情的完整产品对象。

6. **事件标签**：
   - `item.title + ' (' + item.id + ')'` -- 这创建了一个描述性标签，包含产品标题及其唯一标识符（ID）。

方法 `getQueryId()` 指的是一个辅助方法，它生成唯一的查询 ID（并将其存储在会话中）。
以下是一个示例方法：

```js
function generateQueryId(){
  const query_id = generateGuid();
  sessionStorage.setItem('query_id', query_id);
  return query_id;
}

function generateGuid() {
  let id = '';
  try{
    id = crypto.randomUUID();
  }
  catch(error){
    // crypto.randomUUID 仅在 https 上下文中工作，不在 http 上下文中，因此回退。
    id ='10000000-1000-4000-8000-100000000000'.replace(/[018]/g, c =>
      (c ^ crypto.getRandomValues(new Uint8Array(1))[0] & 15 >> c / 4).toString(16)
    );
  }
  return id;
};
```
{% include copy.html %}

## 跟踪事件

您可以通过调用 `trackEvent` 方法将事件发送到后端：

```js
ubiClient.trackEvent(event);
```


## 跟踪查询

您可以选择使用客户端跟踪查询（而不是使用 OpenSearch 的 UBI 插件）。

代码类似于跟踪事件使用的代码：

```js
const query = new UbiQuery(APPLICATION, client_id, query_id, value, "_id", {});
ubiClient.trackQuery(query)
```
