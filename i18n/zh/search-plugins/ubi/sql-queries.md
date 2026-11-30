---
layout: default
title: UBI SQL 查询示例
parent: 用户行为洞察
grand_parent: 优化搜索质量
has_children: false
nav_order: 20
---

# UBI SQL 查询示例

您可以通过 OpenSearch Dashboards [查询工作台]({{site.url}}{{site.baseurl}}/dashboards/query-workbench/)运行用户行为洞察（UBI）SQL 查询示例。

## 零结果的查询

可以在查询索引（`ubi_queries`）或事件索引（`ubi_events`）上执行对事件的查询。

### 服务器端查询

启用 UBI 的搜索服务器在进行查询时记录查询及其结果，因此要查找*没有*结果的所有查询，请搜索空的 `query_response_hit_ids`：

```sql
select
   count(*)
from ubi_queries 
where query_response_hit_ids is null

```

### 客户端事件

虽然在服务器端查找没有结果的查询相对简单，但您也可以通过查询客户端记录的*事件属性*获得相同的结果。
客户端和服务器端查询都返回相同的结果。使用以下查询搜索没有结果的查询：

```sql
select
    count(0)
from ubi_events
where event_attributes.result_count > 0
```




## 热门查询

可以使用以下任一查询找到热门查询。

### 服务器端

```sql
select 
	user_query, count(0) Total  
from ubi_queries
group by user_query
order by Total desc
```

### 客户端

```sql
select 
	message, count(0) Total  
from ubi_events
where 
	action_name='on_search' 
group by message 
order by Total desc
```

两个查询都返回搜索字符串的分布，如下表所示。

<!-- vale off -->

消息|总计
|---|---|
User Behavior Insights|127
best Laptop|78
`camera`|21
`backpack`|17
`briefcase`|14
`camcorder`|11
`cabinet`|9
`bed`|9
`box`|8
`bottle`|8
`calculator`|8
`armchair`|7
`bench`|7
`blackberry`|6
`bathroom`|6
User Behavior Insights Mac|5
best Laptop Dell|5
User Behavior Insights VTech|5
`ayoolaolafenwa`|5
User Behavior Insights Dell|4
best Laptop Vaddio|4
agrega modelos intuitivas|4
bеуоnd|4
abraza metodologías B2C|3

<!-- vale on -->



## 事件类型分布计数

要创建一个可视化最常见事件的饼图小部件，请运行以下查询：

```sql
select 
	action_name, count(0) Total  
from ubi_events
group by action_name
order by Total desc
```

结果包括跨操作的分布，如下表所示。

<!-- vale off -->

`action_name`|总计
|---|---|
`on_search`|5425
`brand_filter`|3634
`global_click`|3571
`view_search_results`|3565
`product_sort`|3558
`type_filter`|3505
`product_hover`|820
`item_click`|708
`purchase`|407
`declined_product`|402
`add_to_cart`|373
`page_exit`|142
`user_feedback`|123
404_redirect|123

<!-- vale on -->

以下查询显示跨用户操作的利润分布：


```sql
select 
    action_name, 
    count(0) total,
    AVG( event_attributes.object.object_detail.cost ) average_cost,
    AVG( event_attributes.object.object_detail.margin ) average_margin
from ubi_events  
group by action_name
order by average_cost desc
```

结果包括操作以及跨平均成本和利润的分布，如下表所示。

<!-- vale off -->

`action_name`|总计|平均成本|平均利润
---|---|---|---
`declined_product`|395|8457.12|6190.96
`item_click`|690|7789.40|5862.70
`add_to_cart`|374|6470.22|4617.09
`purchase`|358|5933.83|5110.69
`global_click`|3555||
`product_sort`|3711||
`product_hover`|779||
`page_exit`|107||
`on_search`|5438||
`brand_filter`|3722||
`user_feedback`|120||
404_redirect|110||
`view_search_results`|3639||
`type_filter`|3691||

<!-- vale on -->

## 搜索旅程示例

要在查询日志中查找搜索，请运行以下查询：

```sql
select
  client_id, query_id, user_query, query_response_hit_ids, query_response_id, timestamp 
from ubi_queries where query_id = '7ae52966-4fd4-4ab1-8152-0fd0b52bdadf'
```

下表显示了上述查询的结果。

<!-- vale off -->

`client_id`|query_id|user_query|query_response_hit_ids|query_response_id|timestamp
---|---|---|---|---|---
`a15f1ef3-6bc6-4959-9b83-6699a4d29845`|7ae52966-4fd4-4ab1-8152-0fd0b52bdadf|notebook|0882780391659|6e92c90c-1eee-4dd6-b820-c522fd4126f3|2024-06-04 19:02:45.728

<!-- vale on -->

`query_id` 中的 `query` 字段具有以下嵌套结构：

```json
{
	"query": {
		"size": 25,
		"query": {
			"query_string": {
				"query": "(title:\"notebook\" OR attr_t_device_type:\"notebook\" OR name:\"notebook\")",
				"fields": [],
				"type": "best_fields",
				"default_operator": "or",
				"max_determinized_states": 10000,
				"enable_position_increments": true,
				"fuzziness": "AUTO",
				"fuzzy_prefix_length": 0,
				"fuzzy_max_expansions": 50,
				"phrase_slop": 0,
				"analyze_wildcard": false,
				"escape": false,
				"auto_generate_synonyms_phrase_query": true,
				"fuzzy_transpositions": true,
				"boost": 1.0
			}
		},
		"ext": {
			"query_id": "7ae52966-4fd4-4ab1-8152-0fd0b52bdadf",
			"user_query": "notebook",
			"client_id": "a15f1ef3-6bc6-4959-9b83-6699a4d29845",
			"object_id_field": "primary_ean",
			"query_attributes": {
				"application": "ubi-demo"
			}
		}
	}
}
```

在事件日志 `ubi_events` 中，搜索与上述查询对应的事件（其查询 ID 为 `7ae52966-4fd4-4ab1-8152-0fd0b52bdadf`）：

```sql
select 
 application, query_id, action_name, message_type, message, client_id, timestamp
from ubi_events
where query_id = '7ae52966-4fd4-4ab1-8152-0fd0b52bdadf'
order by timestamp
```

<!-- vale off -->

结果包括与用户查询关联的所有事件，如下表所示。

`application`|query_id|action_name|message_type|message|client_id|timestamp
---|---|---|---|---|---|---
`ubi-demo`|7ae52966-4fd4-4ab1-8152-0fd0b52bdadf|on_search|QUERY|notebook|a15f1ef3-6bc6-4959-9b83-6699a4d29845|2024-06-04 19:02:45.777
`ubi-demo`|7ae52966-4fd4-4ab1-8152-0fd0b52bdadf|product_hover|INFO|orquesta soluciones uno-a-uno|a15f1ef3-6bc6-4959-9b83-6699a4d29845|2024-06-04 19:02:45.816
`ubi-demo`|7ae52966-4fd4-4ab1-8152-0fd0b52bdadf|item_click|INFO|innova relaciones centrado al usuario|a15f1ef3-6bc6-4959-9b83-6699a4d29845|2024-06-04 19:02:45.86
`ubi-demo`|7ae52966-4fd4-4ab1-8152-0fd0b52bdadf|add_to_cart|CONVERSION|engineer B2B platforms|a15f1ef3-6bc6-4959-9b83-6699a4d29845|2024-06-04 19:02:45.905
`ubi-demo`|7ae52966-4fd4-4ab1-8152-0fd0b52bdadf|purchase|CONVERSION|Purchase item 0884420136132|a15f1ef3-6bc6-4959-9b83-6699a4d29845|2024-06-04 19:02:45.913

<!-- vale on -->


## 用户会话

要查找更多相同用户的会话（客户端 ID 为 `a15f1ef3-6bc6-4959-9b83-6699a4d29845`），请运行以下查询：

```sql
select
 application, event_attributes.session_id, query_id, 
 action_name, message_type, event_attributes.dwell_time,
 event_attributes.object.object_id, 
 event_attributes.object.description,
 timestamp
from ubi_events
where client_id = 'a15f1ef3-6bc6-4959-9b83-6699a4d29845'
order by query_id, timestamp
```

结果被截断以显示会话示例，如下表所示。

<!-- vale off -->

`application`|event_attributes.session_id|query_id|action_name|message_type|event_attributes.dwell_time|event_attributes.object.object_id|event_attributes.object.description|timestamp
---|---|---|---|---|---|---|---|---
`ubi-demo`|00731779-e290-4709-8af7-d495ae42bf48|0254a9b7-1d83-4083-aa46-e12dff86ec98|on_search|QUERY|46.6398|||2024-06-04 19:06:36.239
`ubi-demo`|00731779-e290-4709-8af7-d495ae42bf48|0254a9b7-1d83-4083-aa46-e12dff86ec98|product_hover|INFO|53.681877|0065030834155|USB 2.0 S-Video and Composite Video Capture Cable|2024-06-04 19:06:36.284
`ubi-demo`|00731779-e290-4709-8af7-d495ae42bf48|0254a9b7-1d83-4083-aa46-e12dff86ec98|item_click|INFO|40.699997|0065030834155|USB 2.0 S-Video and Composite Video Capture Cable|2024-06-04 19:06:36.334
`ubi-demo`|00731779-e290-4709-8af7-d495ae42bf48|0254a9b7-1d83-4083-aa46-e12dff86ec98|declined_product|REJECT|5.0539055|0065030834155|USB 2.0 S-Video and Composite Video Capture Cable|2024-06-04 19:06:36.373
`ubi-demo`|844ca4b5-b6f8-4f7b-a5ec-7f6d95788e0b|0cf185be-91a8-49cf-9401-92ad079ce43b|on_search|QUERY|26.422775|||2024-06-04 19:04:40.832
`ubi-demo`|844ca4b5-b6f8-4f7b-a5ec-7f6d95788e0b|0cf185be-91a8-49cf-9401-92ad079ce43b|on_search|QUERY|17.1094|||2024-06-04 19:04:40.837
`ubi-demo`|844ca4b5-b6f8-4f7b-a5ec-7f6d95788e0b|0cf185be-91a8-49cf-9401-92ad079ce43b|brand_filter|FILTER|40.090374|OBJECT-6c91da98-387b-45cb-8275-e90d1ea8bc54|supplier_name|2024-06-04 19:04:40.852
`ubi-demo`|844ca4b5-b6f8-4f7b-a5ec-7f6d95788e0b|0cf185be-91a8-49cf-9401-92ad079ce43b|type_filter|INFO|37.658962|OBJECT-32d9bb39-b17d-4611-82c1-5aaa14368060|filter_product_type|2024-06-04 19:04:40.856
`ubi-demo`|844ca4b5-b6f8-4f7b-a5ec-7f6d95788e0b|0cf185be-91a8-49cf-9401-92ad079ce43b|product_sort|SORT|3.6380951|||2024-06-04 19:04:40.923
`ubi-demo`|844ca4b5-b6f8-4f7b-a5ec-7f6d95788e0b|0cf185be-91a8-49cf-9401-92ad079ce43b|view_search_results|INFO|46.436115|||2024-06-04 19:04:40.942

<!-- vale on -->


## 列出未提交任何查询就登出的用户会话

以下查询搜索没有关联 `query_id` 的用户。请注意，如果客户端没有将返回的查询传递给其他事件，可能会发生这种情况。

```sql
select 
    client_id, session_id, count(0) EventTotal
from ubi_events
where action_name='logout' and query_id is null
group by client_id, session_id
order by EventTotal desc
```

<!-- vale off -->

下表显示了客户端 ID、会话 ID，以及有 1 个事件 `logout`。

`client_id`|session_id|EventTotal
---|---|---
100_15c182f2-05db-4f4f-814f-46dc0de6b9ea|1c36712c-44b8-4fdd-8f0d-fdfeab5bd794_1290|1
175_e5f262f1-0db3-4948-b349-c5b95ff31259|816f94d6-8966-4a8b-8984-a2641d5865b2_2251|1
175_e5f262f1-0db3-4948-b349-c5b95ff31259|314dc1ff-ef38-4da4-b4b1-061f62dddcbb_2248|1
175_e5f262f1-0db3-4948-b349-c5b95ff31259|1ce5dc30-31bb-4759-9451-5a99b28ba91b_2255|1
175_e5f262f1-0db3-4948-b349-c5b95ff31259|10ac0fc0-409e-4ba0-98e9-edb323556b1a_2249|1

<!-- vale on -->

您可能想要识别多次未提交查询就登出的用户。以下查询可让您查看哪些用户这样做最多：

```sql
select 
    client_id, count(0) EventTotal
from ubi_events
where action_name='logout' and query_id is null
group by client_id
order by EventTotal desc
```

下表显示了用户客户端 ID 和没有任何查询的登出次数。

<!-- vale off -->

`client_id`|EventTotal
---|---
87_5a6e1f8c-4936-4184-a24d-beddd05c9274|8
127_829a4246-930a-4b24-8165-caa07ee3fa47|7
49_5da537a3-8d94-48d1-a0a4-dcad21c12615|6
56_6c7c2525-9ca5-4d5d-8ac0-acb43769ac0b|6
140_61192c8e-c532-4164-ad1b-1afc58c265b7|6
149_3443895e-6f81-4706-8141-1ebb0c2470ca|6
196_4359f588-10be-4b2c-9e7f-ee846a75a3f6|6
173_39d4cbfd-0666-4e77-84a9-965ed785db49|5

<!-- vale on -->
