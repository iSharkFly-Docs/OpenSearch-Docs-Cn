---
layout: default
title: 文档 API
has_children: true
nav_order: 25
redirect_from:
  - /opensearch/rest-api/document-apis/index/
---

# 文档 API
**1.0 版本引入**
{: .label .label-purple }

文档 API 允许你处理与索引相关的文档，例如添加、更新和删除文档。

文档 API 分为两类：单文档操作和多文档操作。多文档操作比提交许多单独请求具有性能优势，因此只要可行，我们建议你使用多文档操作。

## 单文档操作

- 索引
- 获取
- 删除
- 更新

## 多文档操作

- 批量
- 多重获取
- 按查询删除
- 按查询更新
- 重新索引
