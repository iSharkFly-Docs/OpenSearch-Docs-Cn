---
layout: default
title: OpenSearch Dashboards 的 OpenSearch Assistant
nav_order: 3
has_children: false
has_toc: false
---

这是一项实验性功能，不建议在生产环境中使用。有关该功能进展的更新或留下反馈，请访问 GitHub 上的 [`dashboards-assistant` 仓库](https://github.com/opensearch-project/dashboards-assistant)或相关的 [OpenSearch 论坛帖子](https://forum.opensearch.org/t/feedback-opensearch-assistant/16741)。
{: .warning}

请注意，机器学习模型是概率性的，有些模型可能比其他模型表现更好，因此 OpenSearch Assistant 有时可能会产生不准确的信息。我们建议根据你的用例适当评估输出的准确性，包括审查输出或将其与其他验证因素相结合。
{: .important}

# OpenSearch Dashboards 的 OpenSearch Assistant
引入于 2.12 版本
{: .label .label-purple }

OpenSearch Assistant 工具包帮助你为 OpenSearch Dashboards 创建 AI 驱动的助手，无需专门的查询工具或技能。

## 启用 OpenSearch Assistant

要在 OpenSearch Dashboards 中启用 **OpenSearch Assistant**，请找到你的 `opensearch_dashboards.yml` 文件副本并设置以下选项：

```
assistant.chat.enabled: true
```
{% include copy-curl.html %}

然后通过以下 API 配置根 `agent_id`：

```
PUT .plugins-ml-config/_doc/os_chat
{
    "type":"os_chat_root_agent",
    "configuration":{
        "agent_id": "your root agent id"
    }
}
```
{% include copy-curl.html %}

此示例显示的是系统索引。在启用安全性的域中，只有超级管理员有权执行此代码。有关进行超级管理员调用的信息，请参阅[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)指南。有关访问权限，请联系你的 IT 管理员。
{: .warning}

接下来，重新启动 OpenSearch Dashboards 服务器。成功重启后，**OpenSearch Assistant** 会出现在 OpenSearch Dashboards 界面中。

以下图像显示了界面的屏幕截图。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-full-frame.png" alt="OpenSearch Assistant 界面">

有关启用实验性功能的更多方法，请参阅[实验性功能标志]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/experimental/)。
{: .note}

## 配置 OpenSearch Assistant

你可以使用 OpenSearch Dashboards 界面配置 OpenSearch Assistant。转到[入门指南](https://github.com/opensearch-project/dashboards-assistant/blob/main/GETTING_STARTED_GUIDE.md)获取分步说明。有关聊天机器人模板，请转到 [Flow Framework 插件](https://github.com/opensearch-project/flow-framework)文档。你可以修改此模板以使用你自己的模型并自定义聊天机器人工具。

有关通过 REST API 配置 OpenSearch Assistant 的信息，请参阅 [OpenSearch Assistant 工具包]({{site.url}}{{site.baseurl}}/ml-commons-plugin/opensearch-assistant/)。

## 在 OpenSearch Dashboards 中使用 OpenSearch Assistant

以下教程指导你在 OpenSearch Dashboards 中使用 OpenSearch Assistant。OpenSearch Assistant 可以全屏查看或在右侧边栏中查看。默认是侧边栏。要全屏查看，请选择工具栏中的框架图标 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/frame-icon.png" class="inline-icon" alt="框架图标"/>{:/}。

### 开始对话

通过在 **提问** 搜索框中输入提示或使用快捷键 `ctrl + /` 来开始对话。选择 **Go** 以启动对话。将生成响应。

以下屏幕截图显示了示例提示和响应。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-QandA.png" alt="在 OpenSearch Dashboards 中使用 OpenSearch Assistant 的提示和响应">

### 重新生成响应

在响应下方，选择重新生成图标以生成对原始问题的替代答案。新答案将替换之前的答案，同时出现在界面和聊天历史记录中。重新生成的示例如下图所示。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-regenerate.png" alt="重新生成的响应">

### 建议的提示

OpenSearch Assistant 建议提示以帮助你入门、在现有提示的基础上构建，或探索你可能未考虑过的其他查询等。选择响应字段下方列出的建议提示。屏幕截图如下图所示。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-suggestions.png" alt="建议的提示">

### 评价响应

要评价响应，请选择点赞或点踩图标。界面的屏幕截图如下图所示。反馈存储在消息索引的 `additional_info` 字段中。

### 响应生成

通过选择 **这是如何生成的？** 选项了解响应是如何生成的。此选项包含在可用建议中，以帮助你了解哪些工具参与了创建响应。如果涉及多个工具，每个步骤将显示工具名称及其输入和输出。此功能可用于故障排除。屏幕截图如下图所示。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-how-generated.png" alt="响应生成详情">

### 恢复以前的对话

要查看以前的对话，请选择时钟图标以打开对话历史记录面板并显示聊天历史记录。对话历史记录也可以按对话名称搜索。屏幕截图如下图所示。

<img width="400" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-conversation-history.png" alt="对话历史记录">

#### 编辑和删除以前的对话

选择铅笔图标以编辑对话名称并重命名。选择 **确认名称** 按钮以保存新名称。屏幕截图如下图所示。

<img width="300" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-edit-convo.png" alt="编辑对话名称">

选择垃圾桶图标以删除对话。确认对话框出现后，选择 **删除对话**。对话现在已从你的聊天历史记录中删除。屏幕截图如下图所示。

<img width="300" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-delete-convo.png" alt="删除对话">

### 通过 Notebooks 分享对话

你可以使用 [Notebooks]({{site.url}}{{site.baseurl}}/observing-your-data/notebooks/) 保存对话。要使用此选项，请从 **OpenSearch Assistant** 右侧的下拉菜单中选择 **保存到笔记本**。输入笔记本的名称，然后选择 **保存**。右下角的弹出消息确认对话已保存。

你与大型语言模型 (LLM) 之间的所有对话（提示和响应/问题和答案）都将保存到此笔记本。

要打开保存的笔记本或查看其他笔记本的列表，请从 OpenSearch Dashboards 导航菜单中选择 **可观测性** > **Notebooks**。

以下图像显示了带有已保存对话列表的 Notebooks 界面的屏幕截图。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-notebooks.png" alt="带有已保存 OpenSearch Assistant 对话的 Notebooks 界面">

以下屏幕截图显示了一个已保存的对话，以及你可以对已保存对话执行的操作。

<img width="700" src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-assistant-save-notebook.png" alt="带有已保存 OpenSearch Assistant 对话的 Notebooks 界面">

## 相关文章

- [OpenSearch Dashboards 中 OpenSearch Assistant 的入门指南](https://github.com/opensearch-project/dashboards-assistant/blob/main/GETTING_STARTED_GUIDE.md)
- [通过 REST API 配置 OpenSearch Assistant]({{site.url}}{{site.baseurl}}/ml-commons-plugin/opensearch-assistant/)
