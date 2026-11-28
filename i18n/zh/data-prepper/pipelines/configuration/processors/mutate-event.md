---
layout: default
title: 变更事件
parent: 处理器
grand_parent: 管道
nav_order: 65
---

# 变更事件处理器

变更事件处理器允许你在 Data Prepper 中修改事件。以下处理器可用：

* [add_entries]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/add-entries/) 允许你向事件添加条目。
* [copy_values]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/copy-values/) 允许你在事件内复制值。
* [delete_entries]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/delete-entries/) 允许你从事件中删除条目。
* [rename_keys]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/rename-keys/) 允许你重命名事件中的键。
* [convert_entry_type]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/convert_entry_type/) 允许你转换事件中的值类型。
* [list_to_map]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/list-to-map) 允许你将事件中的对象列表（其中每个对象包含一个 `key` 字段）转换为目标键的映射。
