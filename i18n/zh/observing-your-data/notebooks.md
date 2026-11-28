---
layout: default
title: 笔记本
nav_order: 50
redirect_from: 
  - /dashboards/notebooks/
  - /observability-plugin/notebooks/
has_children: false
---

# 笔记本

OpenSearch Dashboards 笔记本是一个界面，让你可以轻松地在单个笔记本界面中组合代码片段、实时可视化和叙述性文本。

笔记本让你可以通过运行不同的可视化来交互式地探索数据，你可以与团队成员共享以协作完成项目。

笔记本是由两个元素组成的文档：代码块（Markdown/SQL/PPL）和可视化。选择多个时间线来比较和对比可视化。

你也可以直接从笔记本生成[报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/)。

常见用例包括创建事后分析报告、设计运维手册、构建实时基础设施报告和编写文档。

OpenSearch Dashboards 中的租户是用于保存笔记本和其他 OpenSearch Dashboards 对象的空间。有关更多信息，请参阅 [OpenSearch Dashboards 多租户]({{site.url}}{{site.baseurl}}/security/multi-tenancy/tenant-index/)。
{: .note }


## 笔记本入门

要开始，请在 OpenSearch Dashboards 中选择 **笔记本**。


### 步骤 1：创建笔记本

笔记本是创建报告的界面。

1. 选择 **创建笔记本** 并输入描述性名称。
1. 选择 **创建**。

选择 **操作** 来重命名、复制或删除笔记本。

![创建笔记本]({{site.url}}{{site.baseurl}}/images/create_notebook.gif)

### 步骤 2：添加段落

段落结合代码块和可视化来描述数据。

#### 添加代码块

代码块支持 markdown、SQL 和 PPL 语言。

使用 `%[语言类型]` 语法在第一行指定输入语言。
例如，键入 `%md` 表示 markdown，`%sql` 表示 SQL，`%ppl` 表示 PPL。

##### Markdown 块示例

```
%md
添加以 markdown 格式化的文本。
```

![Markdown 段落]({{site.url}}{{site.baseurl}}/images/markdown_notebooks.gif)

##### SQL 块示例

```sql
%sql
Select * from opensearch_dashboards_sample_data_flights limit 20;
```

![SQL 段落]({{site.url}}{{site.baseurl}}/images/sql_notebooks.gif)

##### PPL 块示例

```
%ppl
source=opensearch_dashboards_sample_data_logs | head 20
```

![PPL 段落]({{site.url}}{{site.baseurl}}/images/ppl_notebooks.gif)


#### 添加可视化

1. 要添加可视化，请选择 **添加段落** 并选择 **可视化**。
1. 在 **标题** 中，选择你的可视化并选择日期范围。你可以选择多个时间线来比较和对比可视化。
1. 要运行和保存段落，请选择 **运行**。

![可视化段落]({{site.url}}{{site.baseurl}}/images/visualization_notebooks.gif)

## 段落操作

你可以对段落执行以下操作：

- 在报告顶部添加新段落。
- 在报告底部添加新段落。
- 同时运行所有段落。
- 清除所有段落的输出。
- 删除所有段落。

![示例笔记本]({{site.url}}{{site.baseurl}}/images/paragraphs_notebooks.gif)

## 示例笔记本

我们准备了以下示例笔记本，展示了各种用例：

- 使用 SQL 查询 OpenSearch Dashboards 示例航班数据。
- 使用 PPL 查询 OpenSearch Dashboards 示例 Web 日志数据。
- 使用 PPL 和可视化对 OpenSearch Dashboards 示例 Web 日志数据执行示例根本原因事件分析。

要添加示例笔记本，请选择 **操作** 并选择 **添加示例笔记本**。

![示例笔记本]({{site.url}}{{site.baseurl}}/images/sample_notebooks.gif)

## 创建报告

你可以使用笔记本创建 PNG 和 PDF 报告：

1. 从顶部菜单栏，选择 **报告操作**。
1. 你可以选择 **下载 PDF** 或 **下载 PNG**。

   报告在后台异步生成，可能需要几分钟，具体取决于报告的大小。当报告准备好下载时会出现通知。

1. 要创建基于计划的报告，请选择 **创建报告定义**。有关创建报告定义的步骤，请参阅[使用定义创建报告]({{site.url}}{{site.baseurl}}/dashboards/reporting#creating-reports-using-a-definition)。
1. 要查看所有报告，请选择 **查看所有报告**。

![报告笔记本]({{site.url}}{{site.baseurl}}/images/report_notebooks.gif)
