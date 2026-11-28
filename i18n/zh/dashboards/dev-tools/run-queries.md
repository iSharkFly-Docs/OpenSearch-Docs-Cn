---
layout: default
title: 在开发工具控制台中运行查询
parent: 开发工具
nav_order: 10
redirect_from:
  - /dashboards/run-queries/
---

# 在开发工具控制台中运行查询

开发工具控制台可用于向 OpenSearch 发送查询。要访问控制台，请转到 OpenSearch Dashboards 主菜单并选择 **管理** > **开发工具**。

## 编写查询

OpenSearch 提供了一种称为 [Query DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/) 的查询领域特定语言 (DSL)。它是一种具有 JSON 接口的灵活语言。

要编写查询，请使用控制台左侧的编辑器窗格。要向 OpenSearch 发送查询，请通过将光标放在查询文本中来选择查询，然后选择请求右上角的播放图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/play-icon.png" class="inline-icon" alt="播放图标"/>{:/}) 或按 `Ctrl/Cmd+Enter`。OpenSearch 的响应会显示在控制台右侧的响应窗格中。要同时运行多个命令，请在编辑器窗格中选择所有命令，然后选择播放图标或按 `Ctrl/Cmd+Enter`。

下图显示了查询和响应窗格的示例。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-request-ui.png" alt="带有查询和请求的控制台 UI">

### 查询选项

使用控制台编写查询时，有一些常见操作可以帮助你更高效、更准确地编写查询。下表描述了这些功能及其使用方法。

功能 | 使用方法 |
--------|------------|
**折叠或展开查询** | 要隐藏或显示查询的详细信息，请选择行号旁边的展开箭头 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/arrow-down-icon.png" class="inline-icon" alt="向下箭头图标"/>{:/})。 |
**自动缩进** | 要使用自动缩进，请选择要格式化的查询，然后选择扳手图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/wrench-icon.png" class="inline-icon" alt="扳手图标"/>{:/})，并选择 **自动缩进**。 |
**自动补全** | 要定义自动补全建议的首选项，请在 **设置** 中进行配置。 |
**请求历史** | 要查看请求历史，请从顶部菜单中选择 **历史**。如果从左侧窗格中选择要查看的请求，查询将显示在右侧窗格中。要将查询复制到编辑器窗格，请选择查询文本，然后选择 **应用**。要清除历史，请选择 **清除**。 |
**键盘快捷键** | 要查看所有可用的键盘快捷键，请从顶部菜单中选择 **帮助**。 |
**从控制台访问文档** | 要从控制台访问 OpenSearch 文档，请选择扳手图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/wrench-icon.png" class="inline-icon" alt="扳手图标"/>{:/}) 并选择 **打开文档**。 |

## 使用 cURL 和控制台格式

控制台使用简化的语法来格式化 REST 请求，而不是使用 `curl` 命令。如果你直接将 `curl` 命令粘贴到控制台中，该命令会自动转换为控制台使用的格式。要以 cURL 格式导入查询，请选择查询，然后选择扳手图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/wrench-icon.png" class="inline-icon" alt="扳手图标"/>{:/})，并选择 **复制为 cURL**。

例如，以下 `curl` 命令运行一个搜索查询：

```bash
curl -XGET http://localhost:9200/shakespeare/_search?pretty -H 'Content-Type: application/json' -d'
{
  "query": {
    "match": {
      "text_entry": "To be, or not to be"
    }
  }
}'
```
{% include copy.html %}

同样的查询在控制台格式中有简化的语法，如以下示例所示：

```json
GET shakespeare/_search
{
  "query": {
    "match": {
      "text_entry": "To be, or not to be"
    }
  }
}
```
{% include copy-curl.html %}
