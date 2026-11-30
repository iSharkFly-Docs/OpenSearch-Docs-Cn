---
layout: default
title: 常见问题
nav_order: 1000
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# 常见问题

为了充分利用学习排序（LTR），请考虑这些有用的见解。

## 负分数

Lucene 不允许负查询分数。如果您的原始特征包含负值，这可能会有问题。为了解决这个问题，请在训练模型_之前_确认您的特征是非负的。您可以通过创建值按最小值偏移的归一化字段，或者通过将分数传递给产生大于或等于 `0` 的值的函数来实现这一点。

## 错误

如果您在使用插件时遇到错误，可以在 [`opensearch-learning-to-rank-base` 存储库](https://github.com/opensearch-project/opensearch-learning-to-rank-base/issues)中开一个问题。项目团队会定期调查和解决问题。如果您正在寻求一般支持，该问题可能会被关闭，您可能会被引导到相关的支持渠道。

## 进一步帮助

如果您需要进一步帮助，请加入[相关性 Slack 社区](https://opensourceconnections.com/slack)并参与 `#opensearch-learn-to-rank` 频道，以获得社区的指导和支持。
