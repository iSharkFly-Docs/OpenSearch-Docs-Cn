---
layout: default
title: 支持的算法
has_children: false
nav_order: 125
---

# 支持的算法

ML Commons 支持各种算法来帮助训练和预测机器学习（ML）模型，或在没有模型的情况下测试数据驱动的预测。本页概述了 ML Commons 插件支持的算法及其支持的 API 操作。

## 通用限制

除了定位算法外，以下所有算法只能支持从索引中检索 10,000 个文档作为输入。

## K-means

K-means 是一种简单且流行的无监督聚类机器学习算法，构建在 [Tribuo](https://tribuo.org/) 库之上。K-means 会随机选择质心，然后迭代计算以优化质心的位置，直到每个观测值都属于具有最近均值的集群。

### 参数

参数 | 类型 | 描述 | 默认值
:--- |:--- | :--- | :---
`centroids` | integer | 生成数据分组的集群数量 | `2` 
`iterations` | integer | 对数据执行的迭代次数，直到生成均值 | `10`
`distance_type` | enum，如 `EUCLIDEAN`、`COSINE` 或 `L1` | 用于测量质心之间距离的测量类型 | `EUCLIDEAN`

### 支持的 API

* [训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)
* [预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)
* [训练和预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train-and-predict/)

### 示例

以下示例使用 Iris 数据索引同步训练 k-means。

```json
POST /_plugins/_ml/_train/kmeans
{
    "parameters": {
        "centroids": 3,
        "iterations": 10,
        "distance_type": "COSINE"
    },
    "input_query": {
        "_source": ["petal_length_in_cm", "petal_width_in_cm"],
        "size": 10000
    },
    "input_index": [
        "iris_data"
    ]
}
```

### 限制

训练过程支持多线程，但线程数必须少于 CPU 数量的一半。

## 线性回归

线性回归映射输入和输出之间的线性关系。在 ML Commons 中，线性回归算法采用自公共机器学习库 [Tribuo](https://tribuo.org/)，该库提供多维线性回归模型。该模型支持训练中的线性优化器，包括 Linear Decay、SQRT_DECAY、[ADA](https://www.jmlr.org/papers/volume12/duchi11a/duchi11a.pdf)、[ADAM](https://tribuo.org/learn/4.1/javadoc/org/tribuo/math/optimisers/Adam.html) 和 [RMS_DROP](https://tribuo.org/learn/4.1/javadoc/org/tribuo/math/optimisers/RMSProp.html) 等流行方法。

### 参数

参数 | 类型 | 描述 | 默认值
:--- |:--- | :--- | :---
`learningRate` | Double | 迭代优化算法中使用的初始步长。 | `0.01`
`momentumFactor` | Double | 加速权重调整速率的额外权重因子。这有助于使最小化程序跳出局部最小值。 | `0`
`epsilon` | Double | 用于稳定梯度反演的值。 | `1.00E-06`
`beta1` | Double | 矩估计的指数衰减率。 | `0.9`
`beta2` | Double | 矩估计的指数衰减率。 | `0.99`
`decayRate` | Double | 均方根传播（RMSProp）。 | `0.9`
`momentumType` | String | 定义的随机梯度下降（SGD）动量类型，有助于加速梯度向量朝正确方向移动，从而实现快速收敛。 | `STANDARD`
`optimizerType` | String | 模型中使用的优化器。 | `SIMPLE_SGD`


### 支持的 API

* [训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)
* [预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)

### 示例

以下示例基于先前训练的线性回归模型创建新的预测。

#### 示例请求

```json
POST _plugins/_ml/_predict/LINEAR_REGRESSION/ROZs-38Br5eVE0lTsoD9
{
  "parameters": {
    "target": "price"
  },
  "input_data": {
    "column_metas": [
      {
        "name": "A",
        "column_type": "DOUBLE"
      },
      {
        "name": "B",
        "column_type": "DOUBLE"
      }
    ],
    "rows": [
      {
        "values": [
          {
            "column_type": "DOUBLE",
            "value": 3
          },
          {
            "column_type": "DOUBLE",
            "value": 5
          }
        ]
      }
    ]
  }
}
```

#### 示例响应

```json
{
  "status": "COMPLETED",
  "prediction_result": {
    "column_metas": [
      {
        "name": "price",
        "column_type": "DOUBLE"
      }
    ],
    "rows": [
      {
        "values": [
          {
            "column_type": "DOUBLE",
            "value": 17.25701855310131
          }
        ]
      }
    ]
  }
}
```

### 限制

ML Commons 仅支持线性随机梯度训练器或优化器，该优化器无法有效映射训练数据中的非线性关系。当与复杂数据集一起使用时，线性随机训练器可能会导致一些收敛问题和不准确的结果。

## RCF

[随机切割森林](https://github.com/aws/random-cut-forest-by-aws)（RCF）是一种主要用于无监督异常检测的概率数据结构。它的用途还扩展到密度估计和预测。OpenSearch 利用 RCF 进行异常检测。ML Commons 支持两种新的 RCF 变体，适用于不同的用例：

* 批量 RCF：检测非时间序列数据中的异常。
* 固定时间（FIT）RCF：检测时间序列数据中的异常。

### 参数

RCF 支持以下参数。

#### 批量 RCF

参数 | 类型 | 描述 | 默认值
:--- |:--- | :--- | :---
`number_of_trees` | integer | 森林中的树的数量。 | `30`
`sample_size` | integer | 森林中流采样器使用的样本大小。 | `256`
`output_after` | integer | 流采样器在返回结果之前所需的点数。 | `32`
`training_data_size` | integer | 训练数据的大小。 | 数据集大小
`anomaly_score_threshold` | double | 异常分数的阈值。 | `1.0` 

#### Fit RCF

除 `time_field` 外，所有参数都是可选的。

参数 | 类型 | 描述 | 默认值
:--- |:--- | :--- | :---
`number_of_trees` | integer | 森林中的树的数量。 | `30`
`shingle_size` | integer | 分片，即最近记录的连续序列。 | `8`
`sample_size` | integer | 森林中流采样器使用的样本大小。 | `256`
`output_after` | integer | 流采样器在返回结果之前所需的点数。 | `32`
`time_decay` | double | 森林中流采样器使用的衰减因子。 | `0.0001` 
`anomaly_rate` | double | 异常率。 | `0.005`
`time_field` | string | （**必需**）RCF 用作时间序列数据的时间字段。 | 不适用
`date_format` | string | `time_field` 字段的日期和时间格式。 | `yyyy-MM-ddHH:mm:ss`
`time_zone` | string | `time_field` 字段的时区。 | `UTC` 


### 支持的 API

* [训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)
* [预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)
* [训练和预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train-and-predict/)

### 限制

对于 FIT RCF，您可以使用历史数据训练模型并将训练好的模型存储在索引中。使用预测 API 时，模型将被反序列化并预测新的数据点。但是，索引中的模型不会随着新数据刷新，因为模型是固定在时间点上的。

## RCF 汇总

RCF 汇总是一种基于使用代表聚类（CURE）算法的聚类算法。与使用随机迭代进行聚类的 [k-means](#k-means) 相比，RCF 汇总使用层次聚类技术。该算法开始时使用一组随机选择的质心，这些质心比质心的真实分布大。在迭代过程中，彼此太近的质心对会自动合并。因此，质心数量（`max_k`）会收敛到符合真实情况的合理集群数量，而不是固定的 `k` 个集群。

### 参数

| 参数 | 类型 | 描述 | 默认值 |
|---|---|---|---|
| `max_k` | Integer | 允许的最大质心数量。 | 2 |
| `distance_type` | String。有效值为 `EUCLIDEAN`、`L1`、`L2` 和 `LInfinity` | 用于测量质心之间距离的测量类型。 | `EUCLIDEAN` |

### 支持的 API

* [训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)
* [预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)
* [训练和预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train-and-predict/)

### 示例：训练和预测

以下示例估计集群中心并为给定数据框中的每个样本提供集群标签。

#### 示例请求

```json
POST _plugins/_ml/_train_predict/RCF_SUMMARIZE
{
  "parameters": {
    "centroids": 3,
    "max_k": 15,
    "distance_type": "L2"
  },
  "input_data": {
    "column_metas": [
      {
        "name": "d0",
        "column_type": "DOUBLE"
      },
      {
        "name": "d1",
        "column_type": "DOUBLE"
      }
    ],
    "rows": [
      {
        "values": [
          {
            "column_type": "DOUBLE",
            "value": 6.2
          },
          {
            "column_type": "DOUBLE",
            "value": 3.4
          }
        ]
      }
    ]
  }
}
```

#### 示例响应

预测结果中的 `rows` 参数已修改长度。在您的响应中，预期响应正文中会包含更多的行和列。

```json
{
  "status": "COMPLETED",
  "prediction_result": {
    "column_metas": [
      {
        "name": "ClusterID",
        "column_type": "INTEGER"
      }
    ],
    "rows": [
      {
        "values": [
          {
            "column_type": "DOUBLE",
            "value": 0
          }
        ]
      }
    ]
  }
}
```
  

## 定位

定位算法查找聚合数据（例如，随时间聚合的数据）的子集级信息，这些信息展示了感兴趣的活动，如峰值、下降、变化或异常。定位可以应用于不同的场景，如数据探索或根本原因分析，以揭示驱动聚合数据中感兴趣活动的因素。

### 参数

除 `filter_query` 和 `anomaly_start` 外，所有参数都是必需的。

参数 | 类型 | 描述 | 默认值
:--- | :--- | :--- | :---
`index_name` | String | 要分析的数据集合。 | 不适用
`attribute_field_names` | List | 实体键的字段。 | 不适用
`aggregations` | List | 值的字段和聚合。 | 不适用
`time_field_name` | String | 时间戳字段。 | `null`
`start_time` | Long | 时间范围的开始。 | `0` 
`end_time` | Long | 时间范围的结束。 | `0`
`min_time_interval` | Long | 分析的最小时间间隔/刻度。 | `0`
`num_outputs` | Integer | 定位/切片的最大值数量。 | `0`
`filter_query` | Long | （可选）减少用于分析的数据集合。 | 不适用
`anomaly_start` | 时间单位 | （可选）数据将在此时间之后进行分析。 | 不适用

### 示例：执行定位

以下示例针对 RCA 索引执行定位。

#### 示例请求

```bash
POST /_plugins/_ml/_execute/anomaly_localization
{
  "index_name": "rca-index",
  "attribute_field_names": [
    "attribute"
  ],
  "aggregations": [
    {
      "sum": {
        "sum": {
          "field": "value"
        }
      }
    }
  ],
  "time_field_name": "timestamp",
  "start_time": 1620630000000,
  "end_time": 1621234800000,
  "min_time_interval": 86400000,
  "num_outputs": 10
}
```

#### 示例响应

API 返回每次聚合的贡献值和基础值的总和，每次算法在指定的时间间隔内执行时。

```json
{
  "results" : [
    {
      "name" : "sum",
      "result" : {
        "buckets" : [
          {
            "start_time" : 1620630000000,
            "end_time" : 1620716400000,
            "overall_aggregate_value" : 65.0
          },
          {
            "start_time" : 1620716400000,
            "end_time" : 1620802800000,
            "overall_aggregate_value" : 75.0,
            "entities" : [
              {
                "key" : [
                  "attr0"
                ],
                "contribution_value" : 1.0,
                "base_value" : 2.0,
                "new_value" : 3.0
              },
              {
                "key" : [
                  "attr1"
                ],
                "contribution_value" : 1.0,
                "base_value" : 3.0,
                "new_value" : 4.0
              },
              {
                ...
              },
             {
                "key" : [
                  "attr8"
                ],
                "contribution_value" : 6.0,
                "base_value" : 10.0,
                "new_value" : 16.0
              },
              {
                "key" : [
                  "attr9"
                ],
                "contribution_value" : 6.0,
                "base_value" : 11.0,
                "new_value" : 17.0
              }
            ]
          }
        ]
      }
    }
  ]
}
```  

### 限制

定位算法只能直接执行。因此，它不能与 ML Commons 训练和预测 API 一起使用。

## 逻辑回归

逻辑回归是一种分类算法，它对给定输入变量的离散结果的概率进行建模。在 ML Commons 中，这些分类包括二元分类和多类分类。最常见的是二元分类，它接受两个值，如"真/假"或"是/否"，并根据指定的值预测结果。或者，多类输出可以根据类型对不同的输入进行分类。这使得逻辑回归在您尝试确定输入如何最佳地适应指定类别的情况下最为有用。

### 参数

| 参数 | 类型 | 描述 | 默认值 |
|---|---|---|---|
| `learningRate` | Double | 迭代优化算法中使用的初始步长。 | `1` |
| `momentumFactor` | Double | 加速权重调整速率的额外权重因子。这有助于使最小化程序跳出局部最小值。 | `0` |
| `epsilon` | Double | 用于稳定梯度反演的值。 | `0.1` |
| `beta1` | Double | 矩估计的指数衰减率。 | `0.9` |
| `beta2` | Double | 矩估计的指数衰减率。 | `0.99` |
| `decayRate` | Double | 均方根传播（RMSProp）。 | `0.9` |
| `momentumType` | String | 随机梯度下降（SGD）动量，有助于加速梯度向量朝正确方向移动，从而实现向量之间更快的收敛。 | `STANDARD` |
| `optimizerType` | String | 模型中使用的优化器。 | `AdaGrad` |
| `target` | String | 目标字段。 | null |
| `objectiveType` | String | 目标函数类型。 | `LogMulticlass` |
| `epochs` | Integer | 迭代次数。 | `5` |
| `batchSize` | Integer | 最小批次的大小。 | `1` |
| `loggingInterval` | Integer | 多次迭代后丢失日志的间隔。如果算法不包含日志，则间隔为 `1`。 | `1000` |

### 支持的 API

* [训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)
* [预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)

### 示例：使用 Iris 数据进行训练/预测

以下示例使用 [Iris 数据集](https://en.wikipedia.org/wiki/Iris_flower_data_set)在 OpenSearch 中创建索引，然后使用逻辑回归训练数据。最后，它使用训练好的模型按行预测 Iris 类型。

#### 创建 Iris 索引

在使用此请求之前，请确保您已下载 [Iris 数据](https://archive.ics.uci.edu/dataset/53/iris)。

```bash
PUT /iris_data
{
  "mappings": {
    "properties": {
      "sepal_length_in_cm": {
        "type": "double"
      },
      "sepal_width_in_cm": {
        "type": "double"
      },
      "petal_length_in_cm": {
        "type": "double"
      },
      "petal_width_in_cm": {
        "type": "double"
      },
      "class": {
        "type": "keyword"
      }
    }
  }
}
```

#### 从 IRIS_data.txt 导入数据

```bash
POST _bulk
{ "index" : { "_index" : "iris_data" } }
{"sepal_length_in_cm":5.1,"sepal_width_in_cm":3.5,"petal_length_in_cm":1.4,"petal_width_in_cm":0.2,"class":"Iris-setosa"}
{ "index" : { "_index" : "iris_data" } }
{"sepal_length_in_cm":4.9,"sepal_width_in_cm":3.0,"petal_length_in_cm":1.4,"petal_width_in_cm":0.2,"class":"Iris-setosa"}
...
...
```

#### 训练逻辑回归模型

此示例使用多类逻辑回归分类方法。这里，萼片和花瓣的长度和宽度输入用于训练模型，以根据 `class`（由 `target` 参数指示）对质心进行分类。

**请求**

```bash
{
  "parameters": {
    "target": "class"
  },
  "input_query": {
    "query": {
      "match_all": {}
    },
    "_source": [
      "sepal_length_in_cm",
      "sepal_width_in_cm",
      "petal_length_in_cm",
      "petal_width_in_cm",
      "class"
    ],
    "size": 200
  },
  "input_index": [
    "iris_data"
  ]
}
```

#### 示例响应

`model_id` 将用于预测 Iris 的类别。

```json
{
  "model_id" : "TOgsf4IByBqD7FK_FQGc",
  "status" : "COMPLETED"
}
```

#### 预测结果

使用训练好的 Iris 数据集的 `model_id`，逻辑回归将根据输入数据预测 Iris 的类别。

```bash
POST _plugins/_ml/_predict/logistic_regression/SsfQaoIBEoC4g4joZiyD
{
  "parameters": {
    "target": "class"
  },
  "input_data": {
    "column_metas": [
      {
        "name": "sepal_length_in_cm",
        "column_type": "DOUBLE"
      },
      {
        "name": "sepal_width_in_cm",
        "column_type": "DOUBLE"
      },
      {
        "name": "petal_length_in_cm",
        "column_type": "DOUBLE"
      },
      {
        "name": "petal_width_in_cm",
        "column_type": "DOUBLE"
      }
    ],
    "rows": [
      {
        "values": [
          {
            "column_type": "DOUBLE",
            "value": 6.2
          },
          {
            "column_type": "DOUBLE",
            "value": 3.4
          },
          {
            "column_type": "DOUBLE",
            "value": 5.4
          },
          {
            "column_type": "DOUBLE",
            "value": 2.3
          }
        ]
      },
      {
        "values": [
          {
            "column_type": "DOUBLE",
            "value": 5.9
          },
          {
            "column_type": "DOUBLE",
            "value": 3.0
          },
          {
            "column_type": "DOUBLE",
            "value": 5.1
          },
          {
            "column_type": "DOUBLE",
            "value": 1.8
          }
        ]
      }
    ]
  }
}
```

#### 示例响应

```json
{
  "status" : "COMPLETED",
  "prediction_result" : {
    "column_metas" : [
      {
        "name" : "result",
        "column_type" : "STRING"
      }
    ],
    "rows" : [
      {
        "values" : [
          {
            "column_type" : "STRING",
            "value" : "Iris-virginica"
          }
        ]
      },
      {
        "values" : [
          {
            "column_type" : "STRING",
            "value" : "Iris-virginica"
          }
        ]
      }
    ]
  }
}
```

### 限制

Tribuo 的训练器中没有内置收敛指标。因此，ML Commons 无法通过 ML Commons API 指示收敛状态。

## 指标关联

指标关联功能是在 OpenSearch 2.7 中发布的实验性功能。它不能在生产环境中使用。要对改进该功能提出反馈，请在 [ML Commons 仓库](https://github.com/opensearch-project/ml-commons)中创建问题。
{: .warning }

指标关联算法在一组指标数据中查找事件。该算法将事件定义为多个指标同时显示异常行为的时间窗口。给定一组指标时，该算法会计算发生的事件数量、每个事件发生的时间，并确定哪些指标参与了每个事件。

要启用指标关联算法，请更新以下集群设置：

```json
PUT /_cluster/settings
{
  "persistent" : {
    "plugins.ml_commons.enable_inhouse_python_model": true
  }
}
```

### 参数

要使用指标关联算法，请包含以下参数。

| 参数 | 类型 | 描述 | 默认值 |
|---|---|---|---|
metrics | Array | 时间序列中可以与异常行为相关联的指标列表 | 不适用

### 输入

指标关联输入是一个 M x T 的指标数据数组，其中 M 是指标数量，T 是每个指标值序列的长度。

输入指标到算法时，请假设以下几点：

1. 对于每个指标，输入序列具有相同的长度 T。
2. 所有输入指标应具有相同的对应时间戳集。
3. 数据点的总数为 M * T <= 10000。

### 示例：简单指标关联

以下示例输入指标数量（M）为 3，时间步数（T）为 128：

```json
POST /_plugins/_ml/_execute/METRICS_CORRELATION
{"metrics": [[-1.1635416, -1.5003631, 0.46138194, 0.5308311, -0.83149344, -3.7009873, -3.5463789, 0.22571462, -5.0380244, 0.76588845, 1.236113, 1.8460795, 1.7576948, 0.44893077, 0.7363948, 0.70440894, 0.89451003, 4.2006273, 0.3697659, 2.2458954, -2.302939, -1.7706926, 1.7445002, -1.5246059, 0.07985192, -2.7756078, 1.0002468, 1.5977372, 2.9152713, 1.4172368, -0.26551363, -2.2883027, 1.5882446, 2.0145164, 3.4862874, -1.2486862, -2.4811826, -0.17609037, -2.1095612, -1.2184235, 0.63118523, -1.8909532, 2.039797, -0.5317177, -2.2922578, -2.0179775, -0.07992507, -0.12554549, -0.2553092, 1.1450123, -0.4640453, -2.190223, -4.671612, -1.5076426, 1.635445, -1.1394824, -0.7503817, 0.98424894, -0.38896716, 1.0328646, 1.9543738, -0.5236269, 0.14298044, 3.2963762, 8.1641035, 5.717064, 7.4869685, 2.5987444, 11.018798, 9.151356, 5.7354255, 6.862203, 3.0524514, 4.431755, 5.1481285, 7.9548607, 7.4519925, 6.09533, 7.634116, 8.898271, 3.898491, 9.447067, 8.197385, 5.8284273, 5.804283, 7.7688456, 10.574343, 7.5679493, 7.1888094, 7.1107903, 8.454468, 8.066334, 8.83665, 7.11204, 4.4898267, 8.614764, 6.336754, 11.577503, 3.3998494, 9.501525, 13.17289, 6.1116023, 5.143777, 2.7813284, 3.7917604, 7.1683135, 7.627272, 7.290255, 3.1299121, 7.089733, 9.140584, 8.844729, 9.403275, 10.220029, 8.039719, 8.85549, 4.034555, 4.412663, 7.54451, 7.2116737, 4.6346946, 7.0044127, 9.7557, 10.982841, 5.897937, 6.870126, 3.5638695, 5.7872133], [1.3037996, 2.7976995, -0.12042701, 1.3688855, 1.6955005, -2.2575269, 0.080582514, 3.011721, -0.4320283, 3.2440786, -1.0321085, 1.2346085, -2.3152106, -0.9783513, 0.6837618, 1.5320586, -1.6148578, -0.94538075, 0.55978125, -4.7430468, 3.466028, 2.3792691, 1.3269067, -0.35359794, -1.5547276, 0.5202475, 1.0269136, -1.7531714, 0.43987304, -0.18845831, 2.3086758, 2.519588, 2.0116413, 0.019745048, -0.010070452, 2.496933, 1.1557871, 0.08433053, 1.375894, -1.2135965, -1.2588277, -0.31454003, 0.045949124, -1.7518936, -2.3533764, -2.0125146, 0.10255043, 1.1782314, 2.4579153, -0.8780899, -4.1442213, 3.8300152, 2.772975, 2.6803262, 0.9867382, 0.77618766, 0.46541777, 3.8959959, -2.1713195, 0.10609512, -0.26438138, -2.145317, 3.6734529, 1.4830295, -5.3445525, -10.6427765, -8.300354, -1.9608921, -6.6779685, -10.019544, -8.341513, -9.607174, -7.2441607, -3.411102, -6.180552, -8.318714, -6.060591, -7.790343, -5.9695, -7.9429936, -3.775652, -5.2827606, -3.7168224, -6.729588, -9.761094, -7.4683576, -7.2595067, -6.6790915, -9.832726, -8.352172, -6.936336, -8.252518, -6.787475, -9.091013, -11.465944, -6.712504, -8.987438, -6.946672, -8.877166, -6.7854185, -3.6417139, -6.1036086, -5.360772, -4.0435786, -4.5864973, -6.971063, -10.522461, -6.3692527, -4.387658, -9.723745, -4.7020173, -5.097396, -9.903703, -4.882414, -4.1999683, -6.7829437, -6.2555966, -8.121125, -5.334131, -9.174302, -3.9752126, -4.179469, -8.335524, -9.359406, -6.4938803, -6.794677, -8.382997, -9.879416], [1.8792984, -3.1561708, -0.8443318, -1.998743, -0.6319316, 2.4614046, -0.44511616, 0.82785237, 1.7911717, -1.8172283, 0.46574894, -1.8691323, 3.9586513, 0.8078605, 0.9049874, 5.4086914, -0.7425967, -0.20115769, -1.197923, 2.741789, 0.85432875, -1.1688408, -1.7771784, 1.615249, -4.1103697, 0.4721327, -2.75669, -0.38393462, -3.1137516, -2.2572582, 0.9580673, -3.7139492, -0.68303126, 1.6007807, 0.6313973, -2.5115106, 0.703251, 2.4844077, -1.7405633, -3.007687, 2.372802, 2.4684637, 0.6443977, -3.1433117, 0.05976736, -1.9809214, 3.514713, 2.1880944, 1.242541, 1.8236228, 0.8642841, -0.17313614, 1.7042321, 0.8298376, 4.2443194, 0.13983983, 1.1940852, 2.5076652, 39.285202, 82.73858, 44.707516, -4.267148, 0.25930226, 0.20799652, -3.7213502, 1.475217, -1.2394199, -0.0034497892, 1.1413965, 55.18923, -2.2969518, -4.1400924, -2.4707043, 43.193188, -0.19258368, 3.471275, 1.1374166, 1.2147579, 4.13017, -2.0576499, 2.1529694, -0.28360432, 0.8477302, -0.63012695, 1.2569811, 1.943168, 0.17070436, 3.2358394, -2.3737662, 0.77060974, 4.99065, 3.1079204, 3.6347675, 0.6801177, -2.2205186, 1.0961101, -2.4445753, -2.0919478, -2.895031, 2.5458927, 0.38599384, 1.0492333, -0.081834644, -7.4079595, -2.1785216, -0.7277175, -2.7413428, -3.2083786, 3.2958643, -1.1839997, 5.4849496, 2.0259023, 5.607272, -1.0125756, 3.721461, 2.5715313, 0.7741753, -0.55034757, 0.7526307, -2.6758716, -2.964664, -0.57379586, -0.28817406, -3.2334063, -0.22387607, -2.0793931, -6.4562697, 0.80134094]]}
```

#### 示例响应

API 返回以下信息：

- `event_window`：事件间隔
- `event_pattern`：跨时间窗口的强度分数和事件的整体严重程度
- `suspected_metrics`：涉及的指标集

在以下示例响应中，每个项目对应于在指标数据中发现的一个事件。该算法在请求的输入数据中发现一个事件，如 `event_pattern` 中的输出长度为 `1` 所示。`event_window` 显示事件发生在时间点 $t$ = 52 和 $t$ = 72 之间。最后，`suspected_metrics` 显示该事件涉及所有三个指标。

```json
{
  "function_name": "METRICS_CORRELATION",
  "output": {
    "inference_results": [
      {
        "event_window": [
          52,
          72
        ],
        "event_pattern": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 3.99625e-05, 0.0001052875, 0.0002605894, 0.00064648513, 0.0014303402, 0.002980127, 0.005871893, 0.010885878, 0.01904726, 0.031481907, 0.04920215, 0.07283493, 0.10219432, 0.1361888, 0.17257516, 0.20853643, 0.24082609, 0.26901975, 0.28376183, 0.29364157, 0.29541212, 0.2832976, 0.29041746, 0.2574534, 0.2610143, 0.22938538, 0.19999361, 0.18074994, 0.15539801, 0.13064545, 0.10544432, 0.081248805, 0.05965102, 0.041305058, 0.027082501, 0.01676033, 0.009760197, 0.005362286, 0.0027713624, 0.0013381141, 0.0006126331, 0.0002634901, 0.000106459476, 4.0407333e-05, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
        "suspected_metrics": [0,1,2]
      }
    ]
  }
}
```
