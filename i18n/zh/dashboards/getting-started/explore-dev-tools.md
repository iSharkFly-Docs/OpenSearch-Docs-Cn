---
layout: default
title: 在开发工具控制台中运行查询
parent: 入门指南
nav_order: 50
---

# 在开发工具控制台中运行查询

开发工具控制台允许您向 OpenSearch 发送 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/) 查询，而不是在终端中使用 cURL。

## 试一试: 编写并运行查询

1. 要打开开发工具控制台，请在 OpenSearch Dashboards 主页上选择 **Dev Tools**，或从左侧导航菜单选择**管理** > **Dev Tools**。在启用工作区的安装中，选择导航面板左下角的代码图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/code-icon.png" class="inline-icon" alt="代码图标"/>{:/})。

2. 在控制台左侧的编辑器窗格中编写查询。例如，输入以下查询来索引一些文档:

   ```json
   POST _bulk
   { "create": { "_index": "students", "_id": "2" } }
   { "name": "Jonathan Powers", "gpa": 3.85, "grad_year": 2025 }
   { "create": { "_index": "students", "_id": "3" } }
   { "name": "Jane Doe", "gpa": 3.52, "grad_year": 2024 }
   ```
   {% include copy.html %}

3. 要发送查询，将光标放在查询文本中的任意位置，然后选择请求右上角的播放图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dev-tools/play-icon.png" class="inline-icon" alt="播放图标"/>{:/})，或按 `Ctrl/Cmd+Enter`。

   OpenSearch 在控制台右侧的窗格中显示响应。

    ![示例查询]({{site.url}}{{site.baseurl}}/images/dashboards/dev-tools-example.png)

4. 尝试搜索查询。输入以下请求以从 `students` 索引检索所有文档:

   ```json
   GET students/_search
   {
     "query": {
       "match_all": {}
     }
   }
   ```
   {% include copy.html %}

5. 选择播放图标发送请求并查看结果。

## 后续步骤

- 有关完整的开发工具参考，请参阅[开发工具]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/index/)。
- 有关完整的查询语言参考，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。
