---
layout: default
title: 笔记本
nav_order: 74
redirect_from:
  - /observability-plugin/notebooks/
  - /observing-your-data/notebooks/
has_children: false
---

# 笔记本

OpenSearch Dashboards 笔记本是一个界面，可让您在单个笔记本界面中轻松组合代码片段、实时可视化和叙述性文本。

笔记本让您可以通过运行不同的可视化来交互式探索数据，您可以与团队成员共享以协作完成项目。

笔记本是由两个元素组成的文档:代码块(Markdown/SQL/管道处理语言(PPL))和可视化。选择多个时间线来比较和对比可视化。

您还可以直接从笔记本生成[报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-dashboard-index/)。

常见用例包括创建事后报告、设计运行手册、构建实时基础设施报告和编写文档。

OpenSearch Dashboards 中的租户是用于保存笔记本和其他 OpenSearch Dashboards 对象的空间。有关更多信息，请参阅 [OpenSearch Dashboards 多租户]({{site.url}}{{site.baseurl}}/security/multi-tenancy/tenant-index/)。
{: .note }


## 开始使用笔记本

要打开笔记本，在顶部菜单上，转到**可观测性** > **笔记本**。在工作区中，笔记本位于**可视化和报告**菜单类别中。在使用图标侧边导航的可观测性工作区中，笔记本位于**更多**菜单中。


### 步骤 1: 创建笔记本

笔记本是创建报告的界面。

1. 选择**创建笔记本**并输入描述性名称。
1. 选择**创建**。

选择**操作**以重命名、复制或删除笔记本。

![创建笔记本]({{site.url}}{{site.baseurl}}/images/create_notebook.gif)

### 步骤 2: 添加段落

段落结合了代码块和可视化来描述数据。

#### 添加代码块

代码块支持 Markdown、SQL 和 PPL 语言。

使用 `%[语言类型]` 语法在第一行指定输入语言。
例如，为 Markdown 输入 `%md`，为 SQL 输入 `%sql`，为 PPL 输入 `%ppl`。

##### 示例 Markdown 块

```
%md
添加 Markdown 格式的文本。
```

![Markdown 段落]({{site.url}}{{site.baseurl}}/images/markdown_notebooks.gif)

##### 示例 SQL 块

```sql
%sql
Select * from opensearch_dashboards_sample_data_flights limit 20;
```

![SQL 段落]({{site.url}}{{site.baseurl}}/images/sql_notebooks.gif)

##### 示例 PPL 块

```
%ppl
source=opensearch_dashboards_sample_data_logs | head 20
```

![PPL 段落]({{site.url}}{{site.baseurl}}/images/ppl_notebooks.gif)


#### 添加可视化

1. 要添加可视化，选择**添加段落**并选择**可视化**。
1. 在**标题**中，选择您的可视化并选择日期范围。您可以选择多个时间线来比较和对比可视化。
1. 要运行和保存段落，选择**运行**。

![可视化段落]({{site.url}}{{site.baseurl}}/images/visualization_notebooks.gif)

## 段落操作

您可以对段落执行以下操作:

- 在报告顶部添加新段落。
- 在报告底部添加新段落。
- 同时运行所有段落。
- 清除所有段落的输出。
- 删除所有段落。

![示例笔记本]({{site.url}}{{site.baseurl}}/images/paragraphs_notebooks.gif)

## 示例笔记本

我们准备了以下示例笔记本，展示了各种用例:

- 使用 SQL 查询 OpenSearch Dashboards 示例航班数据。
- 使用 PPL 查询 OpenSearch Dashboards 示例网络日志数据。
- 使用 PPL 和可视化对 OpenSearch Dashboards 示例网络日志数据执行示例根本原因事件分析。

要添加示例笔记本，选择**操作**并选择**添加示例笔记本**。

![示例笔记本]({{site.url}}{{site.baseurl}}/images/sample_notebooks.gif)

## 创建报告

您可以使用笔记本创建 PNG 和 PDF 报告:

1. 从顶部菜单栏，选择**报告操作**。
1. 您可以选择**下载 PDF** 或**下载 PNG**。

   报告在后台异步生成，可能需要几分钟，具体取决于报告的大小。当您的报告准备好下载时，会出现通知。

1. 要创建基于计划的报告，选择**创建报告定义**。有关创建报告定义的步骤，请参阅[使用定义创建报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-dashboard-index/#creating-reports-using-a-definition)。
1. 要查看所有报告，选择**查看所有报告**。

![报告笔记本]({{site.url}}{{site.baseurl}}/images/report_notebooks.gif)
