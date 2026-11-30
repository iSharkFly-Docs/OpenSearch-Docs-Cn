---
layout: default
title: 用户行为洞察
parent: 优化搜索质量
has_children: true
nav_order: 10
description: "用户行为洞察（UBI）是一种用于捕获用户搜索行为的模式，包括用户提交的查询、显示的结果以及他们采取的操作。"
redirect_from:
  - /search-plugins/ubi/
---
# 用户行为洞察

**2.15 版本引入**
{: .label .label-purple }

**参考 UBI 规范 1.3.0**
{: .label .label-purple }

用户行为洞察（UBI）是一种用于捕获用户搜索行为的模式。搜索行为包括用户提交的查询、向他们呈现的结果以及他们对这些结果采取的操作。UBI 模式将所有用户交互（事件）与执行操作的搜索结果关联起来。也就是说，它不仅捕获事件的时间顺序，还捕获事件之间的因果关系。对这些行为的分析用于提高搜索结果的质量。

网页或应用程序等客户端应用程序捕获用户行为并将 UBI 数据发送到 UBI 端点。对于网页，这通常由 JavaScript 代码处理。

原则上，发送到服务器的查询和服务器返回的结果可以从客户端发送到 UBI 端点。但作为优化，它们可以直接从服务器发送到 UBI 端点，而无需往返客户端。这就是 UBI 插件的功能，不是采用 UBI 的必要条件。


> "我们的用户如何使用我们的产品，搜索结果对他们是否有用，他们是否点击了我们给出的前 N 个结果以及所有相关内容" -- 从事搜索工作的数据科学家。

UBI 包括以下元素：
* 一个机器可读的[模式](https://github.com/o19s/ubi)，促进 UBI 规范的互操作性。
* [ubi.js](https://github.com/opensearch-project/user-behavior-insights/tree/main/ubi-javascript-collector/ubi.js)：一个（可选的）客户端 JavaScript 库，用于捕获搜索和事件。
* 一个（可选的）OpenSearch [插件](https://github.com/opensearch-project/user-behavior-insights)，简化查询数据的记录。

OpenSearch 中的高级功能，如[搜索相关性工作台]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/using-search-relevance-workbench/)和[混合搜索优化器]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/optimize-hybrid-search/)，都建立在根据 UBI 规范收集的数据之上。

<!-- vale off -->

<table>
  <tr style="vertical-align: top;">
    <td>
      <h2>教程</h2>
      <ul>    
        <li><a href="{{site.url}}{{site.baseurl}}/search-plugins/ubi/ubi-aws-managed-services-tutorial/">学习使用 Amazon OpenSearch Ingestion</a> 管道在 Amazon OpenSearch Service 中收集 UBI 格式的数据。</li>        
        <li><a href="{{site.url}}{{site.baseurl}}/search-plugins/ubi/ubi-dashboard-tutorial/">学习创建自定义仪表板</a>来可视化 UBI 数据。</li>    
        <li> 基于 <a href="https://github.com/o19s/chorus-opensearch-edition">Chorus for OpenSearch</a> 演示：
          <ul>
            <li><a href="https://github.com/o19s/chorus-opensearch-edition/blob/main/katas/002_derive_interaction_data.md">从用户点击中派生交互数据。</a></li>
            <li><a href="https://github.com/o19s/chorus-opensearch-edition/blob/main/katas/006_protecting_sensitive_information.md">使用 UBI 时保护敏感信息。</a></li>
            <li><a href="https://github.com/o19s/chorus-opensearch-edition/blob/main/katas/007_configure_AB_with_TDI.md">使用团队草稿交错配置 A/B 测试</a></li>    
          </ul>
        </li>
      </ul>
    </td>
    <td>
      <h2>操作指南</h2>
      <ul>        
        <li>如何在 OpenSearch 中<a href="https://github.com/opensearch-project/user-behavior-insights?tab=readme-ov-file#user-quick-start">安装和使用 UBI 插件</a>。</li>          
        <li>如何使用 <a href="{{site.url}}{{site.baseurl}}/search-plugins/ubi/ubi-javascript-collector/">ubi.js</a>，一个用于捕获事件的客户端 JavaScript 库。</li>
        <li>如何<a href="{{site.url}}{{site.baseurl}}/search-plugins/ubi/dsl-queries/">使用 OpenSearch 查询 DSL 编写 UBI 数据查询。</a></li>
        <li>如何<a href="{{site.url}}{{site.baseurl}}/search-plugins/ubi/sql-queries/">使用 SQL 编写 UBI 数据的分析查询。</a></li>          
      </ul>
    </td>
  </tr>
  <tr style="vertical-align: top;">
    <td>
      <h2>说明</h2>
      <ul>
        <li><a href="https://docs.google.com/presentation/d/e/2PACX-1vTJ9wYhhRG2sHxB-pm2Pfcqv0AzwRzSgTn-VyKTV6bL4PyXQC9C9kE6Oyrkag2_Olb6Ugevs_kbflId/pub?start=true&loop=false&delayms=3000">为什么选择 UBI？</a> 演示文稿。</li>
        <li>通过 <a href="https://www.UBISearch.dev">https://www.UBISearch.dev</a> 了解更多关于此标准的信息，这是社区交流中心。</li>                
        <li>观看 <a href="https://youtu.be/0chun264PRQ">利用 UBI 增强搜索相关性</a> 演讲，了解如何使用这些数据来提高搜索质量。</li>
        <li>深入了解 UBI。观看 <a href="https://www.youtube.com/watch?v=xi261oUamXc">您已部署用户行为洞察。接下来呢？</a> 看看您还能做什么。</li>
      </ul>
    </td>
    <td>
        <h2>参考</h2>
        <ul>
            <li><a href="https://github.com/opensearch-project/user-behavior-insights">OpenSearch 的 UBI 插件</a></li>
              <li><a href="{{site.url}}{{site.baseurl}}/search-plugins/ubi/schemas/">OpenSearch 中的 UBI 模式</a></li>
            <li><a href="https://github.com/o19s/ubi">UBI 模式</a>的仓库。</li>                
            <li><a href="https://o19s.github.io/ubi/docs/html/1.3.0/query.request.schema.html">查询跟踪规范</a></li>
            <li><a href="https://o19s.github.io/ubi/docs/html/1.3.0/event.schema.html">事件跟踪规范</a></li>                
            
        </ul>
    </td>
  </tr>
</table>

<!-- vale on -->
文档类别是根据 [Diátaxis](https://diataxis.fr/) 的概念改编的。
{: .tip }
