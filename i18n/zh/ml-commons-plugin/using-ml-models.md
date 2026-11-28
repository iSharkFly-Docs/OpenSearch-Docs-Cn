---
layout: default
title: 在 OpenSearch 中使用机器学习模型
parent: 集成机器学习模型
has_children: true
nav_order: 50
redirect_from:
   - /ml-commons-plugin/model-serving-framework/
   - /ml-commons-plugin/ml-framework/
---

# 在 OpenSearch 中使用机器学习模型
**2.9 版本正式发布**
{: .label .label-purple }

要将机器学习（ML）模型集成到您的 OpenSearch 集群中，您可以在本地上传和提供服务。选择以下选项之一：

- **OpenSearch 提供的预训练模型**：要了解更多信息，请参阅 [OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)。有关支持的模型列表，请参阅[支持的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#supported-pretrained-models)。

- **自定义模型**，如 PyTorch 深度学习模型：要了解更多信息，请参阅[自定义模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/custom-local-models/)。

在 CentOS 7 操作系统上运行本地模型不受支持。此外，并非所有本地模型都可以在所有硬件和操作系统上运行。
{: .important}

## GPU 加速

为了获得更好的性能，您可以利用 ML 节点上的 GPU 加速。更多信息，请参阅 [GPU 加速]({{site.url}}{{site.baseurl}}/ml-commons-plugin/gpu-acceleration/)。
