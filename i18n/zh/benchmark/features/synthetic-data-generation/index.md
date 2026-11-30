---
layout: default
title: 合成数据生成
nav_order: 5
has_children: true
parent: 附加功能
has_toc: false
redirect_from:
  - /benchmark/features/synthetic-data-generation/
cards:
  - heading: "使用索引映射生成数据"
    description: "基于您的 OpenSearch 索引映射创建合成数据。"
    link: "/benchmark/features/synthetic-data-generation/mapping-sdg/"
  - heading: "使用自定义逻辑生成数据"
    description: "使用您自己的脚本或领域特定规则构建合成数据。"
    link: "/benchmark/features/synthetic-data-generation/custom-logic-sdg/"
more_cards:
  - heading: "生成向量"
    description: "生成具有可配置参数的合成密集向量和稀疏向量,用于逼真的 AI/ML 基准测试场景。"
    link: "/benchmark/features/synthetic-data-generation/generating-vectors/"
tip_cards:
  - heading: "提示和最佳实践"
    description: "了解实用指南和最佳实践,以优化您的合成数据生成工作流程。"
    link: "/benchmark/features/synthetic-data-generation/tips/"
---

# 合成数据生成
**2.0 版本引入**
{: .label .label-purple }

OpenSearch Benchmark 提供内置的合成数据生成器,可以为任何用例以任何规模创建数据集。它支持两种生成方法:

* **随机数据生成**生成具有随机值的字段。这对于压力测试和评估负载下的系统性能很有用。
* **基于规则的数据生成**根据用户定义的规则创建数据。这有助于测试特定场景、对查询行为进行基准测试或模拟领域特定的模式。

## 数据生成方法

OpenSearch Benchmark 支持以下数据生成方法。

{% include cards.html cards=page.cards %}

对于高级合成数据生成功能,请探索向量生成。

{% include cards.html cards=page.more_cards %}

## 提示和最佳实践

{% include cards.html cards=page.tip_cards %}
