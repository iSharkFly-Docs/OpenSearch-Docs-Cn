---
layout: default
title: 查询重写
parent: 优化搜索质量
has_children: true
nav_order: 30
has_toc: false
---

# 查询重写

查询重写是在执行用户查询之前对其进行转换或修改的过程。查询重写的目标是通过解决拼写错误、同义词、歧义术语或低效查询结构等问题来提高搜索准确性、相关性或性能。查询重写通常用于搜索系统以提高搜索结果的质量。

您可以使用以下功能在 OpenSearch 中执行查询重写：

- [模板查询]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/template-query/)：创建带有动态占位符的查询，这些占位符在查询执行期间解析，对于机器学习推理和运行时参数生成很有用。

- [Querqy]({{site.url}}{{site.baseurl}}/search-plugins/querqy/)：一个用于高级查询重写的社区插件，具有用于提升、降权、过滤和重定向搜索结果的规则。
