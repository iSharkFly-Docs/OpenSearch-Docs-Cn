---
layout: default
title: 记忆 API
parent: ML Commons API
has_children: true
has_toc: false
nav_order: 28
redirect_from: /ml-commons-plugin/api/memory-apis/
---

# 记忆 API
**2.12 版本引入**
{: .label .label-purple }

记忆 API 提供实现[对话式搜索]({{site.url}}{{site.baseurl}}/search-plugins/conversational-search/)所需的操作。记忆存储当前对话的对话历史。消息表示用户与大语言模型之间的一次问答交互。消息被组织到记忆中。

ML Commons 支持以下记忆级别的 API：

- [创建或更新记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/create-memory/)
- [获取记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/get-memory/)
- [搜索记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/search-memory/)
- [删除记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/delete-memory/)

ML Commons 支持以下消息级别的 API：

- [创建或更新消息]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/create-message/)
- [获取消息]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/get-message/)
- [搜索消息]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/search-message/)
- [获取消息追踪]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/get-message-traces/)

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}