---
layout: default
title: REST 层授权
parent: 访问控制
nav_order: 80
---


# REST 层授权

REST 层授权通过为 REST 层上的授权检查提供机制，为插件和扩展 API 请求提供了额外的安全级别。这一安全级别位于传输层之上，提供了一种补充授权方法，而不会替换、修改或以任何方式更改传输层上的相同过程。REST 层授权最初是为了满足扩展的授权检查需求而创建的，因为扩展不在传输层上通信。但是，该功能也可供希望在为 OpenSearch 创建未来插件时使用它的开发人员使用。

对于使用 REST 层授权的用户，分配角色以及映射用户和角色的方法，以及插件和扩展的一般使用方式保持不变——唯一的额外要求是用户需要熟悉新的权限方案。

另一方面，开发人员需要了解 `NamedRoute` 背后的理念以及新路由方案是如何构建的。有关详细信息，请参阅[插件的 REST 层授权](https://github.com/opensearch-project/security/blob/main/REST_AUTHZ_FOR_PLUGINS.md)。

使用 REST 层进行授权的好处包括能够在 REST 层授权请求并过滤掉未授权的请求。因此，这减少了传输层的处理负担，同时允许对 API 访问进行精细控制。

你必须启用 Security 插件才能使用 REST 层授权。
{: .note }


## NamedRoute

REST 层授权为集群管理员提供了授予或撤销对集群中特定端点访问权限的能力。为实现这一点，到资源的路由使用唯一名称。

为了促进 REST 层授权，OpenSearch 项目引入了 [`NamedRoute`](https://github.com/opensearch-project/OpenSearch/blob/main/server/src/main/java/org/opensearch/rest/NamedRoute.java) 的概念用于路由注册。对于开发人员，此标准需要一种使用唯一名称注册路由的新方法。虽然传输操作通常由方法名称、部分和相应的传输操作组成，但此新实现需要方法名称、部分和路由的唯一名称。顾名思义，该名称必须在所有插件和扩展中是唯一的，换句话说，不能注册到任何其他路由。

例如，考虑异常检测资源的以下路由：

`_/detectors/<detectorId>/profile`

对于扩展，你可以通过引用资源的 `settings.yml` 文件中的 `routeNamePrefix` 值（在本例中为 `ad`）并将其添加到路由中来从中创建 `NamedRoute` 以完成唯一名称。结果如以下示例所示：

`ad:detectors/profile`

对于插件，你可以使用插件的名称代替 `routeNamePrefix` 值。

然后，可以像映射传统权限一样将路由名称映射到角色。这在以下示例中演示：

```yml
ad_role:
  reserved: true
  cluster_permissions:
    - 'ad:detectors/profile'
```


## 映射用户和角色

使用 `NamedRoute` 映射用户和角色的方式没有变化。此外，权限的新格式与现有配置兼容。本节提供了用户和角色映射在旧版和 `NamedRoute` 配置中如何显示以及它们如何授权已注册的操作路由的示例。

当用户发起 REST 请求时，会检查用户的角色，并评估与用户关联的每个权限，以确定是否与分配给路由的唯一名称匹配，或与路由注册期间定义的任何旧版操作匹配。用户可以映射到包含为唯一名称或旧版操作格式化的权限的角色。考虑虚构插件 `abc` 的以下角色：

```yml
abcplugin_read_access:
   reserved: true
   cluster_permissions:
     - 'cluster:admin/opensearch/abcplugin/route/get'
```

另外考虑以下角色映射：

```yml
abcplugin_read_access:
     reserved: true
     users:
         - "user-A"
```

如果 `user-A` 对路由 `/_plugins/_abcplugin/route/get` 进行 REST API 调用，则该用户被授予操作授权。但是，对于不同的路由，如 `/_plugins/_abcplugin/route/delete`，请求将被拒绝。

对于使用路由唯一名称和 `NamedRoute` 概念的角色和角色映射，同样的逻辑也适用。考虑同一插件 `abc` 的以下角色：

```yml
abcplugin_read_access_nr:
   reserved: true
   cluster_permissions:
     - 'abcplugin:routeGet'
     - 'abcplugin:routePut'
     - 'abcplugin:routeDelete'
```

另外考虑以下角色映射：

```yml
abcplugin_read_access_nr:
     reserved: true
     users:
         - "user-B"
```

在第二种情况下，如果 `user-B` 对任何路由 `/_plugins/_abcplugin/route/get`、`/_plugins/_abcplugin/route/put` 或 `/_plugins/_abcplugin/route/delete` 进行 REST API 调用，该用户将被授予操作授权。
