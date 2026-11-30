---
layout: default
title: 时间线可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 160
redirect_from:
  - /dashboards/visualize/timeline/
---

# 时间线可视化

**时间线**是 OpenSearch Dashboards 中基于表达式的数据可视化工具，您可以使用简单的表达式语言创建时间序列可视化。与使用图形界面的其他可视化类型不同，**时间线**使用基于文本的表达式语法来定义数据源、转换和显示选项。使用此语法，您可以比较多个时间序列、应用数学函数并叠加来自不同时间段的数据。

## 何时使用时间线可视化

使用**时间线**进行专门的基于时间的数据分析，特别是使用其表达式语法揭示时间模式和事件序列。

**时间线**是一个遗留可视化工具。对于新的基于时间的可视化，请考虑使用 [TSVB]({{site.url}}{{site.baseurl}}/dashboards/visualize/tsvb/) 或 [Vega]({{site.url}}{{site.baseurl}}/dashboards/visualize/vega/)。
{: .note}

**时间线**最适合需要对可视化进行基于表达式控制的场景，例如使用偏移量比较跨时间段的数据、对系列应用数学转换或在单个图表上组合多个数据源。
{: .tip}

## 先决条件

在创建时间线可视化之前，请确保您具备以下条件：

- 正在运行且可访问的 OpenSearch Dashboards 实例。
- 已加载示例数据或可用的时间序列索引。本文档中的示例使用电子商务示例数据集。要了解添加示例数据集，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

## 创建时间线可视化

要创建时间线可视化，请按照以下步骤操作：

1. 从顶部菜单中，选择 **OpenSearch Dashboards > 可视化**。
1. 选择**创建可视化**。
1. 选择**时间线**。

时间线编辑器由以下组件组成：

- **图表区域**：显示渲染的可视化。
- **间隔**：设置数据聚合的时间桶大小（例如，`1d`、`1h` 或 `auto`）。
- **时间线表达式**：编写时间线表达式以定义可视化的数据和外观的文本编辑器。
- **更新和放弃按钮**：应用或还原对表达式的更改。

下图显示了包含查询电子商务数据的基本表达式的时间线编辑器。

![时间线编辑器显示具有随时间变化订单数量的基本 OpenSearch 表达式]({{site.url}}{{site.baseurl}}/images/dashboards/timeline-basic-expression.png){: width="700" }

## 时间线表达式语法

时间线表达式由一个或多个用逗号分隔的函数链组成。每个链以数据源函数开头，后跟使用点表示法链接的其他函数。多个链用逗号分隔，并在同一图表上生成多个系列。

基本语法如下：

```js
.function1(arg1=value1, arg2=value2).function2(arg1=value1)
```
{% include copy.html %}

要在同一图表上显示多个系列，请用逗号分隔表达式：

```js
.opensearch(index=my-index).label("系列 1"), .opensearch(index=my-index, metric=avg:price).label("系列 2")
```
{% include copy.html %}

## 数据源函数

`.opensearch()` 函数是时间线表达式的主要数据源。它从 OpenSearch 索引提取时间序列数据。

<!-- vale off -->
### .opensearch() 参数
<!-- vale on -->

下表列出了 `.opensearch()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `q` | 字符串 | Apache Lucene [查询字符串]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)语法中的查询。默认为 `*`（匹配所有）。 |
| `metric` | 字符串 | OpenSearch 指标聚合：`avg`、`sum`、`min`、`max`、`percentiles` 或 `cardinality`，后跟字段名称。例如，`sum:bytes` 或 `percentiles:bytes:95,99,99.9`。默认为 `count`。 |
| `split` | 字符串 | 用于拆分系列的字段和限制。例如，`hostname:10` 检索前 10 个主机名。 |
| `index` | 字符串 | 要查询的索引。接受通配符。为脚本字段和字段名称建议提供索引模式名称。 |
| `timefield` | 字符串 | 用于 x 轴的 `date` 类型字段。 |
| `offset` | 字符串 | 通过日期表达式偏移系列检索，例如，`-1M` 使一个月前的事件显示为好像正在现在发生。使用 `timerange:-2` 将整个图表时间范围偏移到过去两倍。 |
| `opensearchDashboards` | 布尔值 | 设置为 `true` 时，遵守 OpenSearch Dashboards 仪表板上应用的过滤器。仅在仪表板上使用时有效。 |
| `data_source_name` | 字符串 | 要查询的数据源。仅在启用多个数据源时有效。 |
| `fit` | 字符串 | 用于将系列拟合到目标时间跨度和间隔的算法。`average`、`carry`、`nearest`、`none` 或 `scale` 之一。 |

### 基本查询示例

以下表达式随时间从电子商务示例数据索引检索文档计数：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date)
```
{% include copy.html %}

### 指标聚合示例

以下表达式计算 `taxful_total_price` 字段的平均值：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=avg:taxful_total_price)
```
{% include copy.html %}

### 查询过滤器示例

以下表达式使用 `q` 参数使用 Lucene 查询语法过滤数据：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, q="customer_gender:MALE").label("男性订单"),
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, q="customer_gender:FEMALE").label("女性订单")
```
{% include copy.html %}

### 拆分示例

以下表达式按 `customer_gender` 字段拆分数据，返回前 2 个值：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, split=customer_gender:2)
```
{% include copy.html %}

### 偏移示例

以下表达式将当前时间范围与一周前的数据叠加以进行比较：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).label("本周"),
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, offset=-1w).label("上周")
```
{% include copy.html %}

下图显示了使用偏移将当前周与上周进行比较。

![使用偏移将当前时期与上周进行比较的时间线可视化]({{site.url}}{{site.baseurl}}/images/dashboards/timeline-offset.png){: width="700" }

## 显示函数

显示函数控制用于渲染系列的图表类型（折线、条形或点）。

<!-- vale off -->
### .lines()
<!-- vale on -->

将系列渲染为折线。下表列出了 `.lines()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `width` | 数字 | 线条粗细，以像素为单位。 |
| `fill` | 数字 | 控制填充不透明度的 0 到 10 之间的数字。用于创建面积图。 |
| `stack` | 布尔值 | 设置为 `true` 时，堆叠线条。 |
| `show` | 布尔值 | 显示或隐藏线条。 |
| `steps` | 布尔值 | 设置为 `true` 时，将线条渲染为阶梯而不是在点之间插值。 |

#### 示例

以下表达式渲染具有自定义宽度和填充的折线图：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).lines(width=2, fill=1)
```
{% include copy.html %}

<!-- vale off -->
### .bars()
<!-- vale on -->

将系列渲染为条形。下表列出了 `.bars()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `width` | 数字 | 条形宽度，以像素为单位。 |
| `stack` | 布尔值 | 设置为 `true` 时，堆叠条形。默认为 `true`。 |

#### 示例

以下表达式渲染总收入的条形图：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=sum:taxful_total_price).bars(width=2)
```
{% include copy.html %}

<!-- vale off -->
### .points()
<!-- vale on -->

将系列渲染为点。下表列出了 `.points()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `radius` | 数字 | 点大小。 |
| `weight` | 数字 | 点周围线条的粗细。 |
| `fill` | 数字 | 表示填充不透明度的 0 到 10 之间的数字。 |
| `fillColor` | 字符串 | 填充点的颜色。 |
| `symbol` | 字符串 | 点符号。`triangle`、`cross`、`square`、`diamond` 或 `circle` 之一。 |
| `show` | 布尔值 | 显示或隐藏点。 |

#### 示例

以下表达式将数据渲染为十字形点：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=max:taxful_total_price).points(symbol=cross, radius=3)
```
{% include copy.html %}

## 样式函数

样式函数控制系列的标签、颜色和图例，而不更改图表类型。

<!-- vale off -->
### .label()
<!-- vale on -->

更改图例中显示的系列标签。使用 `$1`、`$2` 等引用正则表达式捕获组。下表列出了 `.label()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `label` | 字符串 | 系列的图例值。使用 `$1`、`$2` 等引用正则表达式捕获组。 |
| `regex` | 字符串 | 支持捕获组的正则表达式。 |

#### 示例

以下表达式为系列设置自定义标签：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).label("每日订单数")
```
{% include copy.html %}

<!-- vale off -->
### .color()
<!-- vale on -->

更改系列的颜色。接受十六进制颜色值。要在多个系列之间创建渐变，请指定用冒号分隔的多种颜色。

#### 示例

以下表达式将系列颜色设置为蓝色：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).color(#1E88E5)
```
{% include copy.html %}

<!-- vale off -->
### .legend()
<!-- vale on -->

设置图例的位置和样式。下表列出了 `.legend()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `position` | 字符串或布尔值 | 放置图例的角落：`nw`、`ne`、`se` 或 `sw`。设置为 `false` 以禁用图例。 |
| `columns` | 数字 | 将图例分成的列数。 |
| `showTime` | 布尔值 | 设置为 `true` 时，在悬停在图表上时在图例中显示时间值。默认为 `true`。 |
| `timeFormat` | 字符串 | moment.js 格式模式。默认为 `MMMM Do YYYY, HH:mm:ss.SSS`。 |

<!-- vale off -->
### .title()
<!-- vale on -->

在绑定图顶部添加标题。如果在多个系列上调用，则使用最后一次调用。下表列出了 `.title()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `title` | 字符串 | 绑定图的标题。 |

<!-- vale off -->
### .hide()
<!-- vale on -->

默认隐藏系列。系列仍在图例中可用，可以切换打开。下表列出了 `.hide()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `hide` | 布尔值 | 设置为 `true` 时，隐藏系列。默认为 `true`。 |

## Y 轴配置

您可以配置一个或多个 y 轴来控制刻度、定位和格式。

<!-- vale off -->
### .yaxis()
<!-- vale on -->

配置 y 轴选项。使用 `.yaxis(2)` 在辅助 y 轴上绑定系列。下表列出了 `.yaxis()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `yaxis` | 数字 | 在其上绑定此系列的编号 y 轴。例如，`2` 表示辅助 y 轴。 |
| `min` | 数字 | 最小值。 |
| `max` | 数字 | 最大值。 |
| `position` | 字符串 | 轴位置：`left` 或 `right`。 |
| `label` | 字符串 | 轴的标签。 |
| `color` | 字符串 | 轴标签的颜色。 |
| `units` | 字符串 | y 轴标签的格式。`bits`、`bits/s`、`bytes`、`bytes/s`、`currency(:ISO 4217 code)`、`percent` 或 `custom(:prefix:suffix)` 之一。 |
| `tickDecimals` | 数字 | y 轴刻度标签的小数位数。 |

#### 示例

以下表达式将收入显示为左侧 y 轴上的条形，将订单数显示为右侧 y 轴上的折线：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=sum:taxful_total_price).label("总收入").bars(width=2),
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).label("订单数").lines(fill=1, width=1).yaxis(2)
```
{% include copy.html %}

下图显示了双 y 轴可视化，收入为条形，订单数为折线。

![具有双 y 轴的时间线可视化，显示总收入为条形和订单数为折线]({{site.url}}{{site.baseurl}}/images/dashboards/timeline-multi-series.png){: width="700" }

## 数据转换函数

数据转换函数修改、平滑或分析系列数据。

<!-- vale off -->
### .movingaverage()
<!-- vale on -->

计算给定窗口的移动平均值。使用此函数平滑嘈杂的系列。别名：`.mvavg()`。下表列出了 `.movingaverage()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `window` | 数字或字符串 | 要平均的点数，或日期数学表达式（例如，`1d` 或 `1M`）。 |
| `position` | 字符串 | 相对于结果时间的平均点位置。`left`、`right` 或 `center` 之一。 |

#### 示例

以下表达式将每日收入与 7 天移动平均值叠加：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=sum:taxful_total_price).label("每日收入"),
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=sum:taxful_total_price).movingaverage(window=7).label("7 天移动平均").color(#F04E37).lines(width=3)
```
{% include copy.html %}

下图显示了带有 7 天移动平均叠加的每日收入。

![显示每日收入与 7 天移动平均叠加的时间线可视化]({{site.url}}{{site.baseurl}}/images/dashboards/timeline-moving-average.png){: width="700" }

<!-- vale off -->
### .derivative()
<!-- vale on -->

绘制随时间的值变化。

#### 示例

以下表达式绘制订单数随时间的变化：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).derivative().label("订单数变化")
```
{% include copy.html %}

<!-- vale off -->
### .trend()
<!-- vale on -->

使用指定的回归算法绘制趋势线。下表列出了 `.trend()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `mode` | 字符串 | 要使用的算法。`linear` 或 `log` 之一。 |
| `start` | 数字 | 开始计算的位置。负值从末尾计数。默认为 `0`。 |
| `end` | 数字 | 停止计算的位置。负值从末尾计数。默认为 `0`。 |

#### 示例

以下表达式在订单数上叠加线性趋势线：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).label("订单数"),
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).trend(mode=linear).label("趋势").color(#E53935)
```
{% include copy.html %}

## 数学函数

时间线支持以下用于组合或转换系列的数学函数。数学函数接受数字或另一个系列作为参数。

| 函数 | 描述 |
| :--- | :--- |
| `.add()`（别名：`.plus()`、`.sum()`） | 将一个或多个系列的值添加到输入系列的每个位置。 |
| `.subtract()` | 从输入系列的每个位置减去一个或多个系列的值。 |
| `.multiply()` | 将一个或多个系列的值乘以输入系列的每个位置。 |
| `.divide()` | 将一个或多个系列的值除以输入系列的每个位置。 |
| `.abs()` | 返回系列中每个值的绝对值。 |
| `.log()` | 返回每个值的对数（默认底数：10）。 |
| `.min()` | 返回当前值与提供的系列或数字在每个位置的最小值。 |
| `.max()` | 返回当前值与提供的系列或数字在每个位置的最大值。 |
| `.precision()` | 将值的小数部分截断到指定的位数。 |
| `.scale_interval()` | 将值（通常是总和或计数）缩放到新间隔，例如，每秒速率。 |
| `.range()` | 更改系列的最大值和最小值，同时保持相同的形状。 |

#### 示例

以下表达式通过将总收入除以订单数来计算每个订单的收入：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date, metric=sum:taxful_total_price).divide(value=.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date)).label("每订单收入")
```
{% include copy.html %}

## 静态值

使用静态值在图表上绘制参考线，例如目标或阈值。

<!-- vale off -->
### .static()
<!-- vale on -->

在图表上绘制作为水平线的单个值。别名：`.value()`。下表列出了 `.static()` 函数参数。

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `value` | 数字或字符串 | 要显示的单个值。您可以传递多个值以在时间范围内均匀插值。 |
| `label` | 字符串 | 系列的标签。 |
| `offset` | 字符串 | 通过日期表达式偏移系列检索。 |
| `fit` | 字符串 | 用于拟合的算法。`average`、`carry`、`nearest`、`none` 或 `scale` 之一。 |

#### 示例

以下表达式在 150 个订单处添加目标线：

```js
.opensearch(index=opensearch_dashboards_sample_data_ecommerce, timefield=order_date).label("订单数").lines(fill=2, width=1),
.static(value=150, label="目标").color(#E53935).lines(width=2)
```
{% include copy.html %}

下图显示了带有 150 个订单静态目标线的订单数。

![带有 150 个订单静态目标线的时间线可视化]({{site.url}}{{site.baseurl}}/images/dashboards/timeline-static-line.png){: width="700" }

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
