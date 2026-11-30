---
layout: default
title: 添加评论
nav_order: 30
parent: 告警
has_children: false
redirect_from:
  - /monitoring-plugins/alerting/comments/
---

# 添加告警评论

当生成告警时，添加评论以共享有关其根本原因的信息并促进解决。通过使用 [`cluster/settings` API]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/settings/) 将 `plugins.alerting.comments_enabled` 设置为 `true` 来启用评论。

可以通过在告警行中选择评论图标，从告警表视图访问评论。从那里，可以添加、编辑或删除评论。还提供告警评论 API 用于程序化评论管理。有关更多信息，请参阅[告警 API]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/api/)。

## 查看评论作者

如果安装了安全插件，则显示评论的作者。否则，显示 `Unknown`。

## 分配权限

评论权限由与告警关联的后端角色决定。这些后端角色从生成告警的监控器继承。有关如何根据后端角色限制访问的更多信息，请参阅[按后端角色限制访问]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/security/#advanced-limit-access-by-backend-role)。
