---
layout: default
title: OpenSearch Dashboards 中的动态配置
parent: OpenSearch Dashboards 多租户
nav_order: 147
---


# OpenSearch Dashboards 中的动态配置

多租户在 OpenSearch Dashboards 中包含动态配置选项，因此你可以管理租户的常见设置，而无需更改每个节点上的配置 YAML 文件然后重启集群。你可以使用 Dashboards 界面或 REST API 利用此功能。以下列表包括当前动态配置涵盖的选项描述：

- **禁用或启用多租户**：管理员可以动态禁用和启用多租户。禁用多租户不会带来数据丢失的风险。如果管理员选择重新启用租户，所有之前保存的对象都会被保留并可用。默认值为 `multitenancy_enabled: true`。
  
  此设置不会影响全局租户，全局租户始终保持启用状态。
  {: .note }

- **禁用或启用私有租户**：此选项允许管理员启用和禁用私有租户。与启用多租户设置一样，当私有租户重新启用时，所有之前保存的对象都会被保留并可用。
- **默认租户**：此选项允许管理员在用户登录时选择全局、私有或自定义租户作为默认租户。在用户无法访问默认租户的情况下（例如，如果指定了用户不可用的自定义租户作为默认租户），默认值将转换为首选租户，该租户由 `opensearch_dashboards.yml` 文件中的 `opensearch_security.multitenancy.tenants.preferred` 设置指定。有关此设置的更多信息，请参阅[多租户配置]({{site.url}}{{site.baseurl}}/security/multi-tenancy/multi-tenancy-config/)。

根据使用动态配置对多租户进行的具体更改，一旦保存更改，某些用户可能会从其 Dashboards 会话中注销。例如，如果管理员用户禁用多租户，将私有或自定义租户作为其选定租户的用户将被注销并需要重新登录。同样，如果管理员用户禁用私有租户，选择了私有租户的用户将被注销并需要重新登录。

然而，全局租户是一个特例。由于此租户永远不会被禁用，因此将全局租户选为其活动租户的用户不会遇到会话中断。此外，更改默认租户不会影响用户的会话。


## 在 OpenSearch Dashboards 中配置多租户

要在 Dashboards 中配置多租户，请按照以下步骤操作：

1. 首先在 Dashboards 主页菜单中选择 **Security**。然后从屏幕左侧的 Security 菜单中选择 **Tenancy**。显示 **Multi-tenancy** 页面。
1. 默认情况下，显示 **Manage** 选项卡。选择 **Configure** 选项卡以显示多租户的动态设置。
   * 在 **Multi-tenancy** 字段中，选中 **Enable tenancy** 复选框以启用多租户。清除复选框以禁用该功能。默认值为 `true`。
   * 在 **Tenants** 字段中，你可以为用户启用或禁用私有租户。默认情况下，复选框已选中且功能已启用。
   * 在 **Default tenant** 字段中，使用下拉菜单选择默认租户。菜单包括 Global、Private 以及用户可用的任何其他自定义租户。
1. 完成首选更改后，选择窗口右下角的 **Save changes**。将出现一个弹出窗口，列出你更改的配置项并要求你查看更改。
1. 选中要确认的项目旁边的复选框，然后选择 **Apply changes**。更改将动态实施。


## 使用 REST API 配置多租户

除了使用 Dashboards 界面外，你还可以使用 REST API 管理动态配置。

### 获取租户配置

GET 调用检索动态配置的设置：

```json
GET /_plugins/_security/api/tenancy/config
```
{% include copy-curl.html %}

#### 示例响应

```json
{
    "mulitenancy_enabled": true,
    "private_tenant_enabled": true,
    "default_tenant": "global tenant"
}
```

### 更新租户配置

PUT 调用更新动态配置的设置：

```json
PUT /_plugins/_security/api/tenancy/config
{
    "default_tenant": "custom tenant 1",
    "private_tenant_enabled": false,
    "mulitenancy_enabled": true
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
    "mulitenancy_enabled": true,
    "private_tenant_enabled": false,
    "default_tenant": "custom tenant 1"
}
```

### Dashboardsinfo API

你还可以使用 Dashboardsinfo API 检索登录到 Dashboards 的用户的多租户设置状态：

```json
GET /_plugins/_security/dashboardsinfo
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "user_name" : "admin",
  "not_fail_on_forbidden_enabled" : false,
  "opensearch_dashboards_mt_enabled" : true,
  "opensearch_dashboards_index" : ".kibana",
  "opensearch_dashboards_server_user" : "kibanaserver",
  "multitenancy_enabled" : true,
  "private_tenant_enabled" : true,
  "default_tenant" : "Private"
}
```
