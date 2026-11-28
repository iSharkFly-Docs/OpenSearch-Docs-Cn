---
layout: default
title: 时间过滤器
parent: 分析数据
nav_order: 20
redirect_from:
  - /dashboards/get-started/time-filter/
  - /dashboards/discover/time-filter/
---

# 时间过滤器

时间过滤器用于设置仪表板上显示的时间范围，包括分钟、小时、天、周、月或年。

默认时间范围是 **最近 15 分钟**。你可以在仪表板级别或在 **Dashboards 管理** > **高级设置** > **时间过滤器默认值** 下更改时间范围。
{: .note}

要在仪表板级别更改时间范围，请按照以下步骤操作：

1. 从 OpenSearch Dashboards 应用程序（Discover、Dashboards 或 Visualize）中，选择搜索栏右侧的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/calendar-icon.png" class="inline-icon" alt="日历图标"/>{:/} 图标。
2. 选择以下时间过滤器选项之一，如下图所示：
   - **快速选择：** 根据最近或接下来的秒数、分钟数、小时数、天数或其他时间单位选择时间。
   - **常用：** 选择常用时间范围，如 **今天**、**最近 7 天** 或 **最近 30 天**。
   - **最近使用的日期范围：** 选择之前使用过的时间范围。
   - **每隔刷新：** 设置自动刷新周期。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/time-range.png" alt="时间范围界面" width="400"/>

3. 选择 **显示日期** 以设置开始和结束时间，然后选择工具栏内的任意位置以访问时间过滤器弹出窗口，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/dashboards/time-filter-popup.png" alt="时间过滤器弹出窗口" width="400"/>

4. 选择 **绝对**、**相对** 或 **现在** 并指定范围。
5. 选择 **更新** 以应用更改，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/dashboards/start-end-time.png" alt="开始和结束时间界面" width="400"/>
