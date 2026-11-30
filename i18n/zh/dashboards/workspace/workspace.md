---
layout: default
title: 工作区
nav_order: 120
has_children: true
---

# 工作区
**2.18 版本引入**
{: .label .label-purple }

工作区使您能够使用特定用例的配置来定制您的环境。例如，您可以为可观测性场景创建专用工作区，让您专注于相关功能。此外，您可以在具有隔离存储的工作区中组织可视化资产，如仪表板和可视化。

## 工作区数据模型

工作区数据模型由以下结构定义: 

```typescript
interface Workspace {
  id: string;
  name: string;
  description?: string;
  features?: string[];
  color: string;
  uiSettings: Record<string, unknown>;
}
```
{% include copy.html %}

工作区数据模型由以下关键属性组成:

- `id`: String 类型；每个工作区的唯一 ID。
- `name`: String 类型；指定工作区的名称。
- `description`: 可选 String 类型；为工作区提供上下文信息。
- `features`: 可选字符串数组；包含与工作区链接的用例 ID。

---

#### 示例工作区对象

以下对象显示了典型的工作区配置:

```typescript
{
  id: "M5NqCu",
  name: "Analytics team",
  description: "Analytics team workspace",
  features: ["use-case-analytics"],
}
```
{% include copy.html %}

该配置使用 `use-case-observability` 功能集创建 `Analytics team`。用例映射到特定功能组，将功能限制为每个工作区内定义的集合。

以下是预定义的用例选项:

- `use-case-observability`
- `use-case-security-analytics`
- `use-case-search`
- `use-case-essentials`
- `use-case-all`

---

## 将保存的对象与工作区关联

OpenSearch Dashboards 中的保存对象，如仪表板、可视化和索引模式，可以与特定工作区关联，随着对象数量的增长，改善组织和可访问性。

`workspaces` 属性是一个字符串数组，被添加到保存的对象以与一个或多个工作区链接。因此，仪表板和可视化等保存对象只能在其指定的工作区中访问。

以下保存对象显示了与工作区 `M5NqCu` 关联的仪表板对象:

```typescript
{
  type: "dashboard",
  id: "da123f20-6680-11ee-93fa-df944ec23359",
  workspaces: ["M5NqCu"]
}
```
{% include copy.html %}

保存的对象支持与多个工作区关联，促进跨团队协作和资源共享。当对象与多个团队、项目或用例相关时，此功能非常有用。

以下示例显示了链接到多个工作区的数据源对象:

```typescript
{
  type: "data-source",
  id: "da123f20-6680-11ee-93fa-df944ec23359",
  workspaces: ["M5NqCu", "<TeamA-workspace-id>", "<Analytics-workspace-id>"]
}
```
{% include copy.html %}

## 非工作区保存对象

并非 OpenSearch Dashboards 中的所有保存对象都与工作区关联。某些对象独立于工作区框架运行。这些对象缺少 `workspace` 属性，并服务于系统范围的功能。例如，全局用户界面设置对象管理影响整个 OpenSearch Dashboards 界面的配置，以保持所有工作区之间的功能一致性。

这种双重方法允许 OpenSearch Dashboards 在细粒度、特定上下文的自定义与整体系统一致性之间取得平衡。

## 启用工作区

在您的 `opensearch_dashboards.yml` 文件中，设置以下选项:

```yaml
workspace.enabled: true
uiSettings:
  overrides:
    "home:useNewHomePage": true
```
{% include copy.html %}

如果您的集群安装了安全插件，则必须禁用多租户以避免与类似工作区的冲突:

```yaml
opensearch_security.multitenancy.enabled: false
```
{% include copy.html %}

更新配置文件后，重新启动 OpenSearch Dashboards 以使更改生效。
