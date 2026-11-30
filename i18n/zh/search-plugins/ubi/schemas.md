---
layout: default
title: UBI 索引模式
parent: 用户行为洞察
grand_parent: 优化搜索质量
has_children: false
nav_order: 5
redirect_from:
  - /search-plugins/ubi/data-structures/
---

# UBI 索引模式

用户行为洞察（UBI）数据收集过程涉及跟踪和记录用户提交的查询，以及监控和记录用户在收到搜索结果后的后续操作或事件。数据收集过程涉及两个 UBI 索引模式：
* [查询索引](#ubi-查询索引)，存储搜索和结果。
* [事件索引](#ubi-事件索引)，存储用户查询后的所有后续用户操作。

## 关键标识符

为了使 UBI 正常运行，在启用 UBI 的应用程序中，以下字段之间的连接必须始终保持一致：

- [`object_id`](#object_id) 表示用户响应查询收到的任何对象的 ID。例如，如果您搜索书籍，它可能是书籍的 ISBN，如 `978-3-16-148410-0`。
- [`query_id`](#query_id) 是执行的原始查询的唯一 ID，而 `object_id` 映射到用户查询返回的_命中_的主要标识符。
- [`client_id`](#client_id) 表示唯一的查询来源。这通常是唯一用户使用的 Web 浏览器。
- [`object_id_field`](#object_id_field) 指定索引中提供 `object_id` 的字段名称。例如，如果您搜索书籍，该值可能是 `isbn_code`。
- [`action_name`](#action_name) 虽然技术上不是 ID，但指定了对具有给定 `object_id` 的对象采取（或未采取）的确切用户操作（如 `click`、`add_to_cart`、`watch`、`view` 或 `purchase`）。

总结一下，`query_id` 表示通过 `client_id` 跟踪的客户端的唯一搜索的开始。搜索返回各种对象，每个对象都有唯一的 `object_id`。`action_name` 指定用户正在执行的操作，并连接到每个具有特定 `object_id` 的对象。您可以通过检查 `object_id_field` 来区分不同类型的对象。

通常，您可以通过检索用户 `client_id` 的所有数据并检查各个 `query_id` 数据来推断用户的整体搜索历史。每个应用程序通过检查后端数据来确定什么构成搜索会话。

## 重要的 UBI 角色

下图说明了**用户**与**搜索客户端**和**UBI 客户端**交互的过程，
以及这些如何与包含**UBI 事件**和**UBI 查询**索引的**OpenSearch 集群**交互。

蓝色箭头说明标准搜索，粗虚线说明 UBI 特定的添加，
红色箭头说明 `query_id` 到和从 OpenSearch 的流动。

![]({{site.url}}{{site.baseurl}}/images/ubi/ubi-schema-interactions_legend.png)
![]({{site.url}}{{site.baseurl}}/images/ubi/ubi-schema-interactions.png)

{% comment %}
下面的 mermaid 源代码被转换为 PNG，位于 
.../images/ubi/ubi-schema-interactions.png


```mermaid
graph LR
style L fill:none,stroke-dasharray: 5 5
subgraph L["`*图例*`"]
  style ss height:150px
  subgraph ss["标准搜索"]
   direction LR
    
   style ln1a fill:blue
   ln1a[ ]--->ln1b[ ];
  end
  subgraph ubi-leg["UBI 数据流"]
   direction LR
   
   ln2a[ ].->|"`**UBI 交互**`"|ln2b[ ];
   style ln1c fill:red
   ln1c[ ]-->|<span style="font-family:Courier New">query_id</span> 流|ln1d[ ];
  end
end
linkStyle 0 stroke-width:2px,stroke:#0A1CCF
linkStyle 2 stroke-width:2px,stroke:red
```
```mermaid
%%{init: {
  "flowchart": {"htmlLabels": false},

  } 
}%%
graph TB

User--1) <i>原始搜索字符串</i>-->Search;  
Search--2) <i>搜索字符串</i>-->Docs 
style OS stroke-width:2px, stroke:#0A1CCF, fill:#62affb, opacity:.5
subgraph OS[OpenSearch 集群 fa:fa-database]
  style E stroke-width:1px,stroke:red
  E[(&emsp;<b>UBI 事件</b>&emsp;)]
  style Docs stroke-width:1px,stroke:#0A1CCF
  style Q stroke-width:1px,stroke:red
  Docs[(文档索引)] -."3) {<i>DSL</i>...} & [<i>object_id's</i>,...]".-> Q[(&emsp;<b>UBI 查询</b>&emsp;)]; 
  Q -.4) <span style="font-family:Courier New">query_id</span>.-> Docs ;  
end

Docs -- "5) <i>返回</i> <span style="font-family:Courier New">query_id</span> 和 [<i>objects</i>,...]" --->Search ;
Search-.6) <span style="font-family:Courier New">query_id</span>.->U;
Search --7) [<i>结果</i>, ...]--> User

style *客户端* stroke-width:1px, stroke:#D35400
subgraph "`*客户端*`"
  style User stroke-width:4px, stroke:#EC636
  User["`**用户**`" fa:fa-user]
  App
  Search  
  U
  style App fill:#D35400,opacity:.35, stroke:#0A1CCF, stroke-width:2px
  subgraph App[&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;用户应用 fa:fa-store]
    style Search stroke-width:2px, stroke:#0A1CCF
    Search(&emsp;搜索客户端&emsp;)    
    style U stroke-width:1px,stroke:red
    U(&emsp;<b>UBI 客户端</b>&emsp;)
  end
end

User -.8) <i>选择</i> <span style="font-family:Courier New">object_id:123</span>.->U;
U-."9) <i>索引</i> event:{<span style="font-family:Courier New">query_id, onClick, object_id:123</span>}".->E;

linkStyle 1,2,0,6 stroke-width:2px,fill:none,stroke:#0A1CCF
linkStyle 3,4,5,8 stroke-width:2px,fill:none,stroke:red
```
{% endcomment %}
以下是关于角色的一些关键点：
- **搜索客户端**负责搜索并从 OpenSearch 文档索引接收*对象*（上图中的 1、2、**5** 和 7）。

步骤 **5** 是粗体的，因为它表示 UBI 特定的添加，如 `query_id`，到标准 OpenSearch 交互。
 {: .note}
- 如果在搜索请求的 `ext.ubi` 节中激活，**用户行为洞察**插件在后台管理**UBI 查询**存储，索引每个查询，确保所有返回的 `object_id` 值都有唯一的 `query_id`，然后将 `query_id` 传回**搜索客户端**，以便事件可以链接到查询（上图中的 3、4 和 **5**）。
- **对象**代表用户使用查询搜索的项目。激活 UBI 涉及将您的真实世界对象（使用其标识符，如 `isbn` 或 `sku`）映射到搜索的索引中的 `object_id` 字段。
- **搜索客户端**（如果与**UBI 客户端**分开）将索引的 `query_id` 转发到**UBI 客户端**。
    即使在此图中*搜索*和*UBI 事件索引*角色是分开的，许多实现可以对这两个角色使用相同的 OpenSearch 客户端实例（上图中的 6）。
- **UBI 客户端**然后使用指定的 `query_id` 索引所有用户事件，直到执行新搜索。此时，**用户行为洞察**插件生成新的 `query_id` 并传回**UBI 客户端**。
- 如果**UBI 客户端**与结果**对象**交互，例如在**添加到购物车**事件期间，则 `object_id`、`add_to_cart` `action_name` 和 `query_id` 都一起索引，表示*搜索*和*对象*之间的因果关系（上图中的 8 和 9）。



## UBI 存储

支持 UBI 数据收集涉及两个独立的存储：
* UBI 查询
* UBI 事件

### UBI 查询索引

所有底层查询信息和结果（`object_ids`）都存储在 `ubi_queries` 索引中，并且在后台基本上不可见。


`ubi_queries` 索引[模式](https://github.com/OpenSearch-project/user-behavior-insights/tree/main/src/main/resources/queries-mapping.json)包括以下字段：

- `timestamp`（事件和查询）：ISO 8601 格式的时间戳，表示收到查询的时间。

- `query_id`（事件和查询）：客户端提供或搜索引擎生成的查询的唯一 ID。具有相同文本的不同查询会生成不同的 `query_id` 值。

- `client_id`（事件和查询）：客户端应用程序提供的客户端 ID。

- `query_response_hit_ids`（查询）：对象 ID 数组。ID 可以与 `_id` 具有相同的值，但它旨在作为文档、项目或产品的外部有效 ID。

因为 UBI 管理 `ubi_queries` 索引，您永远不需要直接写入此索引（除非导入数据时）。

### UBI 事件索引

客户端直接将事件索引到 `ubi_events` 索引，链接事件 [`action_name`](#action_name)、对象（每个都有 `object_id`）和查询（每个都有 `query_id`），以及任何其他重要的事件信息。
因为此模式是动态的，您可以在索引时添加当前**UBI 事件**[模式](https://github.com/opensearch-project/user-behavior-insights/tree/main/src/main/resources/events-mapping.json)中不存在的任何新字段或结构（如用户信息或地理位置信息）。

开发者可以在 [`event_attributes`](#event_attributes) 下定义新字段。
{: .note}

以下是 `ubi_events` 索引中的预定义最小字段：

 <p id="application"> </p>

- `application`（大小 100）：跟踪 UBI 事件的应用程序名称（例如，`amazon-shop` 或 `ABC-microservice`）。
 
 <p id="action_name"> </p>

- `action_name`（大小 100）：触发事件的操作名称。UBI 规范定义了一些常见的操作名称，但您可以使用任何名称。

 <p id="query_id"> </p>

- `query_id`（大小 100）：查询的唯一标识符，通常是 UUID，但可以是任何字符串。
 `query_id` 由客户端提供或由 UBI 插件在查询时生成。**UBI 查询**和**UBI 事件**索引中的 `query_id` 值必须一致。

<p id="client_id"> </p>

- `client_id`：发出查询的客户端。这通常是唯一用户使用的 Web 浏览器。
 **UBI 查询**和**UBI 事件**索引中的 `client_id` 必须一致。

- `timestamp`：事件发生的时间，ISO 8601 格式，如 `2018-11-13T20:20:39+00:00Z`。

- `message_type`（大小 100）：用于对操作（每个都有 `action_name`）进行分组的逻辑桶。例如，`QUERY` 或 `CONVERSION`。

- `message`（大小 1,024）：日志条目的可选文本消息。例如，对于 `message_type` `QUERY`，`message` 可以包含与用户搜索相关的文本。

 <p id="event_attributes"> </p>

- `event_attributes`：描述事件重要上下文的可扩展结构。此结构由两个主要结构组成：`position` 和 `object`。该结构是可扩展的，因此您可以添加有关事件的自定义信息，如事件的时间、用户或会话。
  
 因为 `ubi_events` 索引配置为执行动态映射，索引可能会因许多新字段而变得臃肿。
  {: .warning} 

 - `event_attributes.position`：包含关于事件来源位置的信息的结构，如屏幕 x、y 坐标，或对象在结果列表中的位置：
 
   - `event_attributes.position.ordinal`：跟踪用户可以选择的列表位置（例如，选择第三个元素可以描述为 `event{onClick, results[4]}`）。

    - `event_attributes.position.xy.{x,y}`：跟踪客户端定义的 x 和 y 值。
    
  - `event_attributes.object`：包含关于查询返回的对象（例如，书籍、产品或帖子）的识别信息。
   `object` 结构可以通过内部 ID 或对象 ID 引用对象。`object_id` 是将先前查询链接到此对象的 ID。此字段包含以下子字段：
  
    - `event_attributes.object.internal_id`：OpenSearch 用于内部索引对象的唯一 ID，例如索引中的 `_id` 字段。

      <p id="object_id">

    - `event_attributes.object.object_id`：用户可以通过该 ID 在**文档语料库**中找到对象实例。示例包括 `ssn`、`isbn` 或 `ean`。变体需要包含在 `object_id` 中，因此红色 T 恤的 `object_id` 应该是其 SKU。
      初始化 UBI 需要将文档索引的主键映射到此 `object_id`。
      </p>

      <p id="object_id_field">
         
    - `event_attributes.object.object_id_field`：指示对象的类型/类别以及包含 `object_id` 的搜索索引字段的名称，如 `ssn`、`isbn` 或 `ean`。

    - `event_attributes.object.description`：对象的可选描述。

    - `event_attributes.object.object_detail`：关于对象的可选附加信息。
          
    - *可扩展字段*：请注意，`object` 中任何新索引的字段都将动态扩展此模式。
