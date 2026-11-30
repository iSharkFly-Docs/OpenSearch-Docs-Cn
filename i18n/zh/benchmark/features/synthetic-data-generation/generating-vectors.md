---
layout: default
title: 生成向量
nav_order: 40
parent: 合成数据生成
grand_parent: 其他功能
---

# 生成向量

您可以使用 OpenSearch 基准测试的合成数据生成器从映射生成合成密集向量和稀疏向量。

## 密集向量

密集向量（在 OpenSearch 中由 [`knn_vector`]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/knn-vector/) 字段类型表示）是数据（如文本或图像）的数值表示，其中大多数或所有维度都具有非零值。这些向量通常包含 -1.0 和 1.0 之间的浮点数，每个维度都对整体意义有贡献。

单词"dog"的嵌入示例：

```json
{
  "embedding": [0.234, -0.567, 0.123, 0.891, -0.234, 0.456, ..., 0.789]
}
```

## 稀疏向量

稀疏向量（在 OpenSearch 中由 [`sparse_vector`]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/sparse-vector/) 字段类型表示）是大多数维度为零的向量，表示为非零令牌 ID 及其权重的键值对。

示例文本：`Korean jindos are hunting dogs that have a reputation for being loyal, independent, and confident`。

示例文本的稀疏向量表示：

```json
{
  "5432": 0.85,   // "korean" - 非常重要（特定描述符）
  "7821": 0.78,   // "jindos" - 非常重要（品种名称）
  "2": 0.45,      // "dog" - 中等重要（一般类别）
  "9999": 0.32,   // "loyal" - 有些重要（特征）
  "1111": 0.12    // "things" - 不太重要（常见词）
}
```
---

## 基本用法

以下示例展示了如何仅使用 OpenSearch 索引映射以最少的配置生成向量。

### 生成密集向量

以最小配置生成随机的 128 维向量。

**1. 创建映射文件**（`simple-knn-mapping.json`）：

```json
{
  "settings": {
    "index.knn": true
  },
  "mappings": {
    "properties": {
      "title": {"type": "text"},
      "my_embedding": {
        "type": "knn_vector",
        "dimension": 128
      }
    }
  }
}
```
{% include copy.html %}

**2. 生成数据**：

```bash
opensearch-benchmark generate-data \
  --index-name my-vectors \
  --index-mappings simple-knn-mapping.json \
  --output-path ./output \
  --total-size 1
```
{% include copy.html %}

#### 生成的输出

在每个生成的文档中，`my_embedding` 字段可能如下所示：

```json
{
  "title": "Sample text 42",
  "my_embedding": [0.234, -0.567, 0.123, ..., 0.891]  // 128 个随机浮点数 [-1.0, 1.0]
}
```

### 生成稀疏向量

使用默认配置（10 个令牌）生成稀疏向量。

**1. 创建映射文件**（`simple-sparse-mapping.json`）：

```json
{
  "mappings": {
    "properties": {
      "content": {"type": "text"},
      "sparse_embedding": {
        "type": "sparse_vector"
      }
    }
  }
}
```
{% include copy.html %}

**2. 生成数据**（相同的命令模式）：

```bash
opensearch-benchmark generate-data \
  --index-name my-sparse \
  --index-mappings simple-sparse-mapping.json \
  --output-path ./output \
  --total-size 1
```
{% include copy.html %}

#### 生成的输出

在每个生成的文档中，`sparse_embedding` 字段可能如下所示：

```json
{
  "content": "Sample text content",
  "sparse_embedding": {
    "1000": 0.3421,
    "1100": 0.5234,
    "1200": 0.7821,
    "1300": 0.1523,
    "1400": 0.9102,
    "1500": 0.4567,
    "1600": 0.2341,
    "1700": 0.6789,
    "1800": 0.8123,
    "1900": 0.3456
  }
}
```

仅使用 OpenSearch 索引映射，OpenSearch 基准测试可以生成合成的密集和稀疏向量。但是，这会产生基本的合成向量。为了获得更真实的分布和聚类，我们建议配置下一节中描述的参数。

---

## 密集向量（k-NN 向量）参数

以下是您可以添加到合成数据生成配置文件（YAML 配置）以微调密集向量生成的参数。这些参数在 `field_overrides` 部分与 `generate_knn_vector` 生成器一起使用。有关完整配置详细信息，请参阅[高级配置](/benchmark/features/synthetic-data-generation/mapping-sdg/#advanced-configuration)。

<!-- vale off -->
#### dimension
<!-- vale on -->

此参数指定向量中的维数。可选。

**如何指定**：必须在 OpenSearch 索引映射文件中定义 `dimension`。您可以选择在 YAML 配置中使用 `field_overrides` 中的 `dimension` 参数覆盖此值。

**影响**：
- **内存**：更高的维度 = 更多存储
  - 128 维 ≈ 每个向量 0.5 KB
  - 768 维 ≈ 每个向量 3 KB
  - 1536 维 ≈ 每个向量 6 KB
- **性能**：更多维度 = 更慢的索引和搜索
- **质量**：必须匹配实际嵌入模型的输出

下表显示了常见的维度值及其典型用例。

| 维度 | 用例 | 示例模型 |
|-----------|----------|----------------|
| 128 | 轻量级、自定义模型 | 自定义嵌入、快速搜索 |
| 384 | 通用 | sentence-transformers/all-MiniLM-L6-v2 |
| 768 | 标准 NLP | BERT-Base、DistilBERT、MPNet |
| 1,024 | 高质量 NLP | BERT-Large |
| 1,536 | OpenAI 标准 | text-embedding-ada-002、text-embedding-3-small |
| 3,072 | OpenAI 高级 | text-embedding-3-large |

**示例**：

```yaml
field_overrides:
  my_embedding:
    generator: generate_knn_vector
    params:
      dimension: 768  # 如果需要，覆盖映射维度
```
{% include copy.html %}

**最佳实践**：此参数必须与您的嵌入模型的维度匹配。

---

#### sample_vectors

此参数提供基础向量，生成器会向其添加噪声，创建真实的变化和聚类。可选但强烈推荐。

如果没有样本向量，OpenSearch 基准测试的合成数据生成器会在整个空间中生成随机均匀向量，这是不现实的，并且搜索质量较差。提供样本向量允许 OpenSearch 基准测试的合成数据生成器创建更真实和自然的聚类。

准备好样本向量列表后，将其作为**列表的列表**插入，其中每个内部列表是一个完整的向量。以下示例在合成数据生成配置文件中提供样本向量：

```yaml
field_overrides:
  product_embedding:
    generator: generate_knn_vector
    params:
      dimension: 768
      sample_vectors:
        - [0.12, -0.34, 0.56, ..., 0.23]  # 向量 1（768 个值）
        - [-0.23, 0.45, -0.12, ..., -0.15]  # 向量 2（768 个值）
        - [0.34, 0.21, -0.45, ..., 0.42]  # 向量 3（768 个值）
```
{% include copy.html %}

使用以下指南确定您提供的向量数量：

- **最小值**：3-5 个用于基本聚类
- **推荐**：5-10 个用于真实分布
- **最大值**：20+ 个用于复杂的多聚类场景

**如何获取样本向量**：

**选项 1（推荐）：使用来自您领域的实际嵌入**：使用来自您领域的实际嵌入，代表不同的语义聚类。没有样本向量的随机生成会产生不适合搜索质量测试的不现实数据。

**选项 2：在 Python 中使用 sentence-transformers**：

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')

# 从不同类别创建代表性文本
texts = [
    "Electronics and gadgets",
    "Clothing and fashion",
    "Home and kitchen appliances",
    "Books and literature",
    "Sports and outdoor equipment"
]

embeddings = model.encode(texts)
print(embeddings.tolist())  # 复制到您的合成数据生成配置文件（YAML 配置）
```
{% include copy.html %}

---

#### distribution_type

此参数指定噪声分布的类型。可选。默认为 `gaussian`。

**有效值**：
- `gaussian`：正态分布 N(0, `noise_factor`)
  - 最真实（带有偶尔异常值的自然变化）
  - 产生平滑的聚类
  - 某些值可能超出预期范围

- `uniform`：均匀分布 [-`noise_factor`, +`noise_factor`]
  - 有界变化（无极端异常值）
  - 更可预测的结果
  - 整个范围内的平坦概率

**配置**：
```yaml
field_overrides:
  realistic_embedding:
    generator: generate_knn_vector
    params:
      sample_vectors: [...]
      noise_factor: 0.1
      distribution_type: gaussian  # 更真实

  controlled_embedding:
    generator: generate_knn_vector
    params:
      sample_vectors: [...]
      noise_factor: 0.1
      distribution_type: uniform   # 更可预测
```
{% include copy.html %}

**最佳实践**：对于类似生产的基准测试，使用 `gaussian`。

---

<!-- vale off -->
#### noise_factor
<!-- vale on -->

此参数控制添加到基础向量的噪声量：
- 对于 `gaussian`：正态分布的标准差
- 对于 `uniform`：均匀分布的范围（±`noise_factor`）

可选。默认为 `0.1`。

下表显示了不同 `noise_factor` 值如何影响生成的数据。

| `noise_factor` | 效果 | 用例 |
|--------------|--------|----------|
| 0.01-0.05 | 紧密聚类，最小变化 | 重复检测、近似精确匹配 |
| 0.1-0.2 | 主题内的自然变化 | 一般语义搜索、推荐 |
| 0.3-0.5 | 广泛分散，多样化概念 | 广泛主题匹配、发现 |
| > 0.5 | 非常分散，重叠聚类 | 测试边缘情况、压力测试 |

**配置**：

```yaml
field_overrides:
  tight_clustering:
    generator: generate_knn_vector
    params:
      sample_vectors: [...]
      noise_factor: 0.05  # 紧密聚类

  diverse_results:
    generator: generate_knn_vector
    params:
      sample_vectors: [...]
      noise_factor: 0.2   # 更多变化
```
{% include copy.html %}

**最佳实践**：从 `0.1` 开始，然后根据搜索召回率或精确度要求进行调整。

---

<!-- vale off -->
#### normalize
<!-- vale on -->

此参数在噪声添加后对向量进行归一化，使其大小（长度）恰好为 `1.0`。可选。默认为 `false`。

下表显示何时根据您的索引配置将 `normalize` 设置为 `true`。

| 索引映射中的 `space_type` | `normalize` 值 | 解释 |
| --------------------------------- | ----------------- | --------------------------------------------------------------------------------------- |
| `cosinesimil` | `true` | 余弦相似度仅取决于向量方向。预归一化可提高性能，因为点积直接表示余弦相似度。 |
| `l2` | `false` | L2 距离依赖于向量大小。归一化会删除大小信息并降低准确性。 |
| `innerproduct` | `false` | 内积将向量大小纳入相似度分数，因此归一化会改变预期的评分行为。 |

**真实世界模型指南**：

* **OpenAI 嵌入**：这些向量已经过预归一化，因此将 `normalize` 设置为 `true`。
* **sentence-transformers**：许多模型输出归一化向量。查看模型文档；在大多数情况下，`normalize` 应设置为 `true`。
* **BERT（原始输出）**：原始 BERT 嵌入未归一化。将 `normalize` 设置为 `false`，并依赖索引配置在需要时执行归一化。

**配置**：

```yaml
field_overrides:
  # 用于余弦相似度搜索
  cosine_embedding:
    generator: generate_knn_vector
    params:
      dimension: 384
      sample_vectors: [...]
      normalize: true  # 准确的余弦相似度所需

  # 用于 L2 距离搜索
  l2_embedding:
    generator: generate_knn_vector
    params:
      dimension: 768
      sample_vectors: [...]
      normalize: false  # 保持原始大小
```
{% include copy.html %}

**最佳实践**：匹配 OpenSearch 索引的 `space_type` 设置。

---

## 稀疏向量参数

以下是您可以添加到合成数据生成配置文件以微调稀疏向量生成方式的参数。这些参数在 `field_overrides` 部分与 `generate_sparse_vector` 生成器一起使用。有关完整配置详细信息，请参阅[高级配置](/benchmark/features/synthetic-data-generation/mapping-sdg/#advanced-configuration)。

<!-- vale off -->
#### num_tokens
<!-- vale on -->

此参数指定每个向量要生成的令牌-权重对的数量。可选。默认为 `10`。

**影响**：
- **低（5-10）**：非常稀疏，快速搜索；可能会遗漏一些相关文档
- **中（10-25）**：平衡的性能和召回率
- **高（50-100）**：密集的稀疏表示；全面但较慢

下表显示了不同模型和方法的典型 `num_tokens` 值。

| 模型/方法 | 典型 `num_tokens` | 用例 |
|----------------|-------------------|----------|
| SPLADE v1 | 10-15 | 标准神经稀疏搜索 |
| SPLADE v2 | 15-25 | 改进的召回率 |
| DeepImpact | 8-12 | 高效稀疏搜索 |
| 自定义/混合 | 20-50 | 丰富的表示 |

**配置**：

```yaml
field_overrides:
  sparse_standard:
    generator: generate_sparse_vector
    params:
      num_tokens: 15  # 类似标准 SPLADE

  sparse_rich:
    generator: generate_sparse_vector
    params:
      num_tokens: 30  # 更丰富的表示
```
{% include copy.html %}

**最佳实践**：从 `10-15` 开始；如果召回率不足则增加。

---

<!-- vale off -->
#### min_weight and max_weight
<!-- vale on -->

这些参数定义令牌重要性权重的范围。可选。默认 `min_weight` 为 `0.01`；默认 `max_weight` 为 `1.0`。

**影响**：
- `min_weight`：从生成中排除低重要性令牌。不包括权重低于此值的令牌。
- `max_weight`：限制令牌影响的上限，以防止任何单个令牌支配向量。

下表显示了常见的权重范围配置及其用例。

| 配置 | `min_weight` | `max_weight` | 用例 |
|---------------|-----|-----|----------|
| 标准 SPLADE | `0.01` | `1.0` | 默认，平衡的重要性 |
| 窄范围 | `0.1` | `0.9` | 更均匀的重要性 |
| 宽范围 | `0.01` | `2.0` | 强重要性信号 |
| 高阈值 | `0.05` | `1.0` | 过滤低置信度令牌 |

**配置**：

```yaml
field_overrides:
  sparse_balanced:
    generator: generate_sparse_vector
    params:
      num_tokens: 15
      min_weight: 0.01
      max_weight: 1.0

  sparse_uniform:
    generator: generate_sparse_vector
    params:
      num_tokens: 20
      min_weight: 0.2   # 更高的最小值
      max_weight: 0.8   # 更低的最大值
```
{% include copy.html %}

**约束**：
- `min_weight` 必须 > `0.0`（OpenSearch 需要正权重）。
- `max_weight` 必须 > `min_weight`。
- 权重四舍五入到 `4` 位小数。

**最佳实践**：保持 `min_weight` 较小（`0.01-0.05`）以允许细微的权重。

---

<!-- vale off -->
#### token_id_start and token_id_step
<!-- vale on -->

这些参数定义向量生成期间如何分配令牌 ID：

- `token_id_start`：设置生成序列中的起始令牌 ID。默认为 `1000`。

- `token_id_step`：指定每个连续令牌 ID 之间应用的增量。默认为 `100`。

**生成的序列**：`start, start+step, start+2*step, ...`

**示例**，使用 `start=1000`、`step=100`、`num_tokens=5`：

```json
{
  "1000": 0.3421,  // token_id_start
  "1100": 0.5234,  // start + 1*step
  "1200": 0.7821,  // start + 2*step
  "1300": 0.1523,  // start + 3*step
  "1400": 0.9102   // start + 4*step
}
```
{% include copy.html %}

下表显示了不同的令牌 ID 配置及其用例。

| 配置 | `token_id_start` | `token_id_step` | 用例 |
| --------------------------- | ----------------- | --------------- | ------------------------------------------------------------------ |
| 默认测试 | `1000` | `100` | 有助于在视觉上区分生成的令牌范围。 |
| 真实词汇表 | `0` | `1` | 使令牌 ID 与真实模型的词汇表索引对齐。 |
| 多字段生成 | `1000`、`5000`、`10000` | `1` | 在不同字段之间保持令牌 ID 范围分离。 |
| 大词汇表模拟 | `0` | `1` | 支持具有 `50,000`+ 令牌词汇表的生成场景。 |

**配置**：

```yaml
field_overrides:
  # 默认：易于调试
  sparse_debug:
    generator: generate_sparse_vector
    params:
      num_tokens: 10
      token_id_start: 1000
      token_id_step: 100

  # 真实：实际词汇索引
  sparse_realistic:
    generator: generate_sparse_vector
    params:
      num_tokens: 15
      token_id_start: 0
      token_id_step: 1

  # 多字段：分离的范围
  sparse_field1:
    generator: generate_sparse_vector
    params:
      token_id_start: 1000

  sparse_field2:
    generator: generate_sparse_vector
    params:
      token_id_start: 5000
```
{% include copy.html %}

**注意**：生成的数据中的令牌 ID 是顺序的。在真实的稀疏向量中，ID 可能基于实际词汇表而不是顺序的。这种差异不会影响 OpenSearch 索引或搜索功能。

**最佳实践**：使用更大的 `token_id_step`（例如 `100`）进行调试，并将 `token_id_step` 设置为 `1` 用于类似生产的数据。

---

## 选择简单或复杂的生成方法

下表概述了何时根据您的测试目标使用简单生成与更复杂、可配置的方法。

| 场景 | 推荐方法 | 理由 |
| ------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 学习或快速测试 | 简单生成（无额外配置） | 提供最快的设置，足以进行基本验证。 |
| 负载测试 | 简单生成 | 优先考虑数据量和吞吐量而不是向量真实性。 |
| 真实基准测试 | 复杂生成（带配置） | 需要真实的向量聚类和分布以反映真实世界的行为。 |
| 生产模拟 | 复杂生成 | 需要与实际嵌入模型产生的向量特征密切匹配的向量特征。 |
| 搜索质量测试 | 复杂生成 | 需要有意义的向量聚类以准确评估召回率和精确度。 |


**推荐**：对于搜索质量测试或算法比较，使用带有样本向量的复杂配置以确保真实的数据分布。
