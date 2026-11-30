---
layout: default
title: 核心索引 API
parent: 索引 API
nav_order: 20
has_children: true
has_toc: false
---

# 核心索引 API

核心索引 API 提供用于管理 OpenSearch 集群中索引生命周期的基本操作。这些 API 允许您创建、删除索引以及对索引执行基本操作。

## 可用 API

OpenSearch 支持以下核心索引 API。

| API | 描述 |
|-----|-------------|
| [创建索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index/) | 创建新索引。 |
| [删除索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-index/) | 删除现有索引。 |
| [获取索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/get-index/) | 返回有关一个或多个索引的信息。 |
| [索引存在]({{site.url}}{{site.baseurl}}/api-reference/index-apis/exists/) | 检查索引是否存在。 |
| [打开索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/open-index/) | 打开已关闭的索引。 |
| [关闭索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/close-index/) | 关闭已打开的索引。 |
| [解析索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/resolve-index/) | 将索引名称和别名解析为其具体索引。 |
