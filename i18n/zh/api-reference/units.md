---
layout: default
title: 支持的单位
nav_order: 90
redirect_from:
  - /opensearch/units/
---

# 支持的单位
**1.0 版本引入**
{: .label .label-purple }

OpenSearch 支持以下所有 REST 操作的单位：

单位 | 描述 | 示例
:--- | :--- | :---
时间 | 支持的时间单位有 `d` 表示天，`h` 表示小时，`m` 表示分钟，`s` 表示秒，`ms` 表示毫秒，`micros` 表示微秒，`nanos` 表示纳秒。 | `5d` 或 `7h`
字节 | 支持的字节大小单位有 `b` 表示字节，`kb` 表示 KiB，`mb` 表示 MiB，`gb` 表示 GiB，`tb` 表示 TiB，`pb` 表示 PiB。尽管使用十进制缩写，这些单位是二进制的；`1kb` 是 1,024 字节，`1mb` 是 1,048,576 字节，等等。 | `7kb` 或 `6gb`
距离 | 支持的距离单位有 `mi` 表示英里，`yd` 表示码，`ft` 表示英尺，`in` 表示英寸，`km` 表示公里，`m` 表示米，`cm` 表示厘米，`mm` 表示毫米，`nmi` 或 `NM` 表示海里。 | `5mi` 或 `4ft`
无单位的数量 | 对于没有单位的大数值，使用 `k` 表示千，`m` 表示百万，`g` 表示十亿，`t` 表示万亿，`p` 表示千万亿。 | `5k` 表示 5,000

要将输出单位转换为人类可读的值，请参阅[通用 REST 参数]({{site.url}}{{site.baseurl}}/opensearch/common-parameters/)。
