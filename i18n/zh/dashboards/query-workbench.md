---
layout: default
title: 查询工作台
nav_order: 125
redirect_from:
  - /search-plugins/sql/workbench/
---

# 查询工作台

查询工作台是 OpenSearch Dashboards 中的一个工具。你可以使用查询工作台运行按需 [SQL]({{site.url}}{{site.baseurl}}/search-plugins/sql/sql/index/) 和 [PPL]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/) 查询，将查询转换为等效的 REST API 调用，以及以不同的[响应格式]({{site.url}}{{site.baseurl}}/search-plugins/sql/response-formats/)查看和保存结果。

下图显示了 OpenSearch Dashboards 中查询工作台界面的视图。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-workbench-ui.png" alt="OpenSearch Dashboards 中的查询工作台界面" width="700">

## 前提条件

在开始之前，请确保你已[索引数据]({{site.url}}{{site.baseurl}}/im-plugin/index/)。

在本教程中，你可以索引以下示例文档。或者，你可以使用 [OpenSearch Playground](https://playground.opensearch.org/app/opensearch-query-workbench#/)，它有预加载的索引，你可以用来尝试查询工作台。

要索引示例文档，请发送以下 [Bulk API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/) 请求：

```json
PUT accounts/_bulk?refresh
{"index":{"_id":"1"}}
{"account_number":1,"balance":39225,"firstname":"Amber","lastname":"Duke","age":32,"gender":"M","address":"880 Holmes Lane","employer":"Pyrami","email":"amberduke@pyrami.com","city":"Brogan","state":"IL"}
{"index":{"_id":"6"}}
{"account_number":6,"balance":5686,"firstname":"Hattie","lastname":"Bond","age":36,"gender":"M","address":"671 Bristol Street","employer":"Netagy","email":"hattiebond@netagy.com","city":"Dante","state":"TN"}
{"index":{"_id":"13"}}
{"account_number":13,"balance":32838,"firstname":"Nanette","lastname":"Bates","age":28,"gender":"F","address":"789 Madison Street","employer":"Quility","email":"nanettebates@quility.com","city":"Nogal","state":"VA"}
{"index":{"_id":"18"}}
{"account_number":18,"balance":4180,"firstname":"Dale","lastname":"Adams","age":33,"gender":"M","address":"467 Hutchinson Court","email":"daleadams@boink.com","city":"Orick","state":"MD"}
```
{% include copy-curl.html %}

## 在查询工作台中运行 SQL 查询

按照以下步骤了解如何使用查询工作台对 OpenSearch 数据运行 SQL 查询：

1. 访问查询工作台。
    - 要访问查询工作台，请转到 OpenSearch Dashboards 并从主菜单中选择 **OpenSearch 插件** > **查询工作台**。

2. 运行查询。
    - 选择 **SQL** 按钮。在查询编辑器中，输入 SQL 表达式，然后选择 **运行** 按钮来运行查询。
    
    以下示例查询从 `accounts` 索引中检索余额大于 10,000 的账户的名字、姓氏和余额，并按余额降序排序：

    ```sql
    SELECT
      firstname,
      lastname,
      balance
    FROM
      accounts
    WHERE
      balance > 10000
    ORDER BY
      balance DESC;
    ```
    {% include copy.html %}
    
3. 查看结果。
    - 在 **结果** 窗格中查看结果，该窗格以表格格式显示查询输出。你可以根据需要过滤和下载结果。

   下图显示了上述 SQL 查询的查询编辑器窗格和结果窗格：

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-workbench-query-step2.png" alt="查询工作台 SQL 查询输入和结果输出窗格" width="800">

4. 清除查询编辑器。
    - 选择 **清除** 按钮以清除查询编辑器并运行新查询。

5. 检查查询的处理方式。
    - 选择 **解释** 按钮以检查 OpenSearch 如何处理查询，包括涉及的步骤和操作顺序。

    下图显示了步骤 2 中运行的 SQL 查询的解释。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-explain.png" alt="查询工作台 SQL 查询解释窗格" width="500">

## 在查询工作台中运行 PPL 查询

按照以下步骤了解如何使用查询工作台对 OpenSearch 数据运行 PPL 查询：

1. 访问查询工作台。
    - 要访问查询工作台，请转到 OpenSearch Dashboards 并从主菜单中选择 **OpenSearch 插件** > **查询工作台**。

2. 运行查询。
    - 选择 **PPL** 按钮。在查询编辑器中，输入 PPL 查询，然后选择 **运行** 按钮来运行查询。
    
    以下是一个示例查询，它从 `accounts` 索引中检索年龄大于 `18` 的文档的 `firstname` 和 `lastname` 字段：
    
    ```sql
    search source=accounts
    | where age > 18
    | fields firstname, lastname
    ```
    {% include copy.html %}
    
3. 查看结果。
    - 在 **结果** 窗格中查看结果，该窗格以表格格式显示查询输出。

   下图显示了步骤 2 中运行的 PPL 查询的查询编辑器窗格和结果窗格：

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-workbench-ppl.png" alt="查询工作台 PPL 查询输入和结果输出窗格">

4. 清除查询编辑器。
    - 选择 **清除** 按钮以清除查询编辑器并运行新查询。

5. 检查查询的处理方式。
    - 选择 **解释** 按钮以检查 OpenSearch 如何处理查询，包括涉及的步骤和操作顺序。

    下图显示了步骤 2 中运行的 PPL 查询的解释。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-PPL-explain.png" alt="查询工作台 PPL 查询解释窗格" width="500">

查询工作台不支持通过 SQL 或 PPL 进行删除或更新操作。对数据的访问是只读的。
{: .important}
