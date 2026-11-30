---
layout: default
title: 索引设置和映射
parent: 索引 API
nav_order: 40
has_children: true
has_toc: false
---

# 索引设置和映射

索引设置和映射 API 允许您配置和修改索引的行为和结构。这些 API 提供对索引级别设置和字段映射的控制，这些设置和映射决定了数据的存储和索引方式。

## 可用 API

OpenSearch 支持以下索引设置和映射 API。

| API | 描述 |
|-----|-------------|
| [获取设置]({{site.url}}{{site.baseurl}}/api-reference/index-apis/get-settings/) | 返回一个或多个索引的设置信息。 |
| [更新设置]({{site.url}}{{site.baseurl}}/api-reference/index-apis/update-settings/) | 更新一个或多个索引的设置。 |
| [放置映射]({{site.url}}{{site.baseurl}}/api-reference/index-apis/put-mapping/) | 添加新字段或更新现有字段映射。 |
