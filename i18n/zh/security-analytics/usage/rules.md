---
layout: default
title: 使用检测规则
parent: 使用安全分析
nav_order: 40
---

# 使用检测规则

**检测规则**窗口列出了用于检测创建的所有安全规则，并提供筛选列表和查看每个规则详细信息的选项。进一步的选项允许你导入规则和通过先复制 Sigma 规则然后修改它来创建新规则。本节介绍**规则**页面的导航，并提供你可以执行的操作的描述。

<img src="{{site.url}}{{site.baseurl}}/images/Security/Rules.png" alt="规则页面" width="90%">

---
## 查看和筛选规则

当你打开**检测规则**页面时，所有规则都会列在表中。使用搜索栏通过输入完整或部分名称并按键盘上的 **Return/Enter** 来搜索特定规则。列表会被筛选并显示匹配的结果。

或者，你可以使用**规则类型**、**规则严重性**和**来源**下拉列表来深入挖掘告警并筛选首选结果。你可以从每个列表中选择多个选项，并将三个选项组合使用以缩小结果范围。

<img src="{{site.url}}{{site.baseurl}}/images/Security/rule-menu.png" alt="用于筛选结果的规则菜单" width="40%">

### 规则详细信息

要查看规则详细信息，请在列表的"规则名称"列中选择规则。规则详细信息窗格将打开。

<img src="{{site.url}}{{site.baseurl}}/images/Security/Rule_details.png" alt="规则详细信息窗格" width="50%">

在可视化视图中，规则详细信息以字段形式排列，链接处于活动状态。选择 **YAML** 以 YAML 文件格式显示规则。

<img src="{{site.url}}{{site.baseurl}}/images/Security/rule_detail_yaml.png" alt="YAML 文件视图中的规则详细信息窗格" width="50%">

* 规则详细信息根据 Sigma 规则规范格式化为 YAML 文件。
* 要复制规则，请选择窗格右上角的复制图标。要快速创建新的自定义规则，你可以将规则粘贴到 YAML 编辑器中，并在保存前进行任何修改。有关更多信息，请参阅[自定义规则](#自定义规则)。

---
## 创建检测规则

在**检测规则**页面上有多种创建规则的方法。这些方法包括手动创建自定义规则、导入规则以及复制现有规则进行自定义。以下部分详细讨论这些方法。

### 自定义规则

创建规则的第一种方法是通过手动填写完成规则所需的字段来创建自定义规则，可以使用可视化编辑器或 YAML 编辑器。为此，请选择屏幕右上角的**创建检测规则**。**创建检测规则**窗口将打开。

如果你选择手动创建规则，可以参考 Sigma 的[规则创建指南](https://github.com/SigmaHQ/sigma/wiki/Rule-Creation-Guide)以获取有关每个字段详细信息的更多信息。
{: .tip }

#### 可视化编辑器

当**创建检测规则**窗口打开时，默认显示**可视化编辑器**。**可视化编辑器**中的必填字段对应于格式化为 Sigma 规则的 YAML 文件中的基本字段。这些步骤中的描述在可能不是立即显而易见的情况下会提到这种对应关系。

1. 在**规则概述**部分，输入规则名称、描述（可选）和规则作者。**规则名称**对应于格式化为 YAML 文件的 Sigma 规则中的 [title](https://github.com/SigmaHQ/sigma/wiki/Rule-Creation-Guide#title)。以下图像提供了填充字段的示例。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/overview-rule.png" alt="创建检测规则窗口中的规则概述字段，包括规则名称、描述和作者字段。" width="50%">

1. 在**详细信息**部分，输入数据源的日志类型、规则级别和规则状态。**日志类型**对应于 [`logsource`](https://github.com/SigmaHQ/sigma/wiki/Rule-Creation-Guide#log-source) 字段（具体是 `logsource: product` 字段），而规则级别和规则状态分别对应于 [`level`](https://github.com/SigmaHQ/sigma/wiki/Rule-Creation-Guide#level) 和 [`status`](https://github.com/SigmaHQ/sigma/wiki/Rule-Creation-Guide#status)。Sigma 规则中的级别包括 *informational*、*low*、*medium*、*high* 和 *critical*。以下图像提供了一个示例。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/details-rule.png" alt="创建检测规则窗口中的详细信息字段，包括日志类型、规则级别和规则状态字段。" width="40%">

1. 在**检测**部分，指定键值对来表示日志源中的字段及其值，这将成为检测的目标。这些键值对定义了检测。你可以将键值表示为单个值或包含多个值的列表。

   要定义简单的键值对，首先将光标放在 **Selection_1** 标签上，并用描述键值对的选择名称替换它。接下来，输入日志源中的首选字段作为**键**，然后使用**修饰符**下拉列表定义如何处理值。可用的修饰符如下：
     * `contains` – 在值的两侧添加通配符，以便在字段中的任何位置匹配。
     * `all` – 在列表的情况下，逻辑不是用 OR 分隔值，而是变成 AND 并查找与所有值的匹配。
     * `endswith` – 表示当值出现在字段末尾时匹配。
     * `startswith` – 表示当值出现在字段开头时匹配。

   选择修饰符后，选择**值**单选按钮，然后在后面的文本字段中输入键的值。

   你可以通过选择**添加映射**来添加用于映射第二个键值对的字段。按照本步骤中的前面指导来映射键值对。以下图像显示了两个键值对的定义在**创建检测规则**窗口中的显示方式。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/detection1.png" alt="检测字段示例。" width="50%">

   要查看此定义与在 YAML 文件中如何配置的比较，请参考以下示例：

   ```yaml
   detection:
      selection:
       selection_schtasks:
         Image|endswith: \schtasks.exe
         CommandLine|contains: '/Create '
   ```

   要添加第二个选择，请使用第一个选择后面的**添加选择**栏来打开另一个键值对映射。对于此选择，值以列表形式提供。如第一个选择中所述，用选择名称替换 **Selection_2** 标签，输入日志中的字段名称作为键，并从**修饰符**下拉列表中选择修饰符。

   然后，要使用列表而不是单个值定义键值对，请选择**列表**单选按钮。**上传文件**按钮出现，文本框扩展以容纳列表。

   你可以以 .csv 或 .txt 格式上传现有的值列表。选择**上传文件**并按照提示将文件内容上传到文本字段中。作为替代，你可以直接在文本字段中手动编写列表。以下图像显示了包含值列表的键值对映射的显示方式。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/detection2.png" alt="检测字段示例。" width="50%">

   要查看包含前面两个选择的定义与在 YAML 文件中如何配置的比较，请参考以下示例：

   ```yml
   detection:
     selection:
       selection_schtasks:
         Image|endswith: \schtasks.exe
         CommandLine|contains: '/Create '
       selection_rare:
         CommandLine|contains:
         - ' bypass '
         - .DownloadString
         - .DownloadFile
         - FromBase64String
         - ' -w hidden '
         - ' IEX'
         - ' -enc '
         - ' -decode '
         - '/c start /min '
         - ' curl '
   ```

1. 在**条件**部分，为检测定义中包含的选择指定条件。这些条件决定了检测规则如何处理定义的选择。至少需要一个选择。在前面示例的情况下，这意味着至少必须在**条件**部分添加两个选择 `selection_schtasks` 和 `selection_rare` 中的一个。

   选择**选择**旁边的 `+` 号以添加第一个选择。再次选择 `+` 号以从检测定义中添加更多选择。一旦两个选择作为条件存在，布尔运算符 AND 会出现在它们之间，表示两者都将在检测规则查询中使用。你可以选择运算符的标签来打开运算符下拉列表，并从 `AND`、`OR` 和 `NOT` 选项中进行选择。以下图像显示了此选项的显示方式。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/condition1.png" alt="为检测定义中的选择指定条件。" width="50%">

1. 为检测规则指定可选字段。

   * 在**标签**部分，添加标签以将检测规则与网络安全知识库（如 [MITRE ATT&CK](https://attack.mitre.org/)）记录的任何攻击技术相关联。选择**添加标签**以添加多个标签。
   * 在**参考**部分，你可以添加规则参考的 URL。选择**添加 URL** 以添加多个 URL。
   * **误报案例**部分提供了一个空间，用于列出可能触发规则不需要的告警的误报条件的描述。选择**添加误报**以添加多个描述。

 1. 规则完成并满足你的要求后，选择窗口右下角的**创建检测规则**以保存规则。规则 ID 会自动分配给新规则，并出现在检测规则列表中。

#### YAML 编辑器

**创建检测规则**窗口还包含 YAML 编辑器，以便你可以直接以 YAML 文件格式创建新规则。选择 **YAML 编辑器**，然后为预填充的字段类型输入信息。规则的 `id` 在保存规则时提供并分配。以下示例显示了典型规则的基本元素：

```yml
title: RDP Sensitive Settings Changed
logsource:
  product: windows
description: 'Detects changes to RDP terminal service sensitive settings'
detection:
  selection:
    EventType: SetValue
    TargetObject|contains:
      - \services\TermService\Parameters\ServiceDll
      - \Control\Terminal Server\fSingleSessionPerUser
      - \Control\Terminal Server\fDenyTSConnections
      - \Policies\Microsoft\Windows NT\Terminal Services\Shadow
      - \Control\Terminal Server\WinStations\RDP-Tcp\InitialProgram
  condition: selection
level: high
tags:
  - attack.defense_evasion
  - attack.t1112
references:
  - https://blog.menasec.net/2019/02/threat-hunting-rdp-hijacking-via.html
  - https://knowledge.insourcess.com/Supporting_Technologies/Wonderware/Tech_Notes/TN_WW213_How_to_shadow_an_established_RDP_Session_on_Windows_10_Pro
  - https://twitter.com/SagieSec/status/1469001618863624194?t=HRf0eA0W1YYzkTSHb-Ky1A&s=03
  - http://etutorials.org/Microsoft+Products/microsoft+windows+server+2003+terminal+services/Chapter+6+Registry/Registry+Keys+for+Terminal+Services/
falsepositives:
  - Unknown
author:
  - Samir Bousseaden 
  - David ANDRE
status: experimental
```
{% include copy.html %}

要在使用 **YAML 编辑器**创建规则时获得帮助，你可以参考 Sigma 的[规则创建指南](https://github.com/SigmaHQ/sigma/wiki/Rule-Creation-Guide)，并使用每个字段的描述来了解更多关于定义规则的信息。

### 导入规则

安全分析还支持以 YAML 格式导入 Sigma 规则。在**检测规则**窗口中，按照以下步骤导入规则。

1. 首先，选择页面右上角的**导入检测规则**。**导入规则**页面将打开。
1. 将 YAML 格式的 Sigma 规则拖入窗口，或通过选择链接浏览文件并打开它。**导入规则**窗口打开，规则定义字段在可视化编辑器和 YAML 编辑器中都会自动填充。
1. 验证或修改字段中的信息。
1. 确认规则信息准确后，选择窗口右下角的**创建检测规则**。将创建一个新规则，并出现在检测规则列表中。

### 自定义规则

创建新检测规则的另一个选项是复制 Sigma 规则，然后修改它以创建自定义规则。首先在**规则名称**列表中搜索或筛选规则以找到要复制的规则。以下图像显示了使用关键字筛选的列表。

<img src="{{site.url}}{{site.baseurl}}/images/Security/rules-dup1.png" alt="在规则名称列表中选择规则" width="75%">

1. 首先，选择**规则名称**列中的规则。规则详细信息将显示。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/rule-dup2.png" alt="打开规则详细信息窗格" width="50%">

1. 选择窗格右上角的**复制**按钮。复制规则窗口在可视化编辑器视图中打开，所有字段都自动填充了规则的详细信息。详细信息也填充在 YAML 编辑器视图中。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/dupe-rule.png" alt="选择复制按钮打开复制规则窗口" width="50%">

1. 在可视化编辑器视图或 YAML 编辑器视图中，修改任何字段以自定义规则。
1. 对规则进行任何修改后，选择窗口右下角的**创建检测规则**。将创建一个新的自定义规则。它出现在**检测规则**窗口主页面的规则列表中。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/custom-rule.png" alt="自定义规则现在出现在规则列表中。" width="70%">

你无法修改 Sigma 规则本身。原始 Sigma 规则始终保留在系统中。其副本在修改后成为添加到规则列表的自定义规则。
{: .note }
