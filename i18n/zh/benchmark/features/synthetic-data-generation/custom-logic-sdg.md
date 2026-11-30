---
layout: default
title: 使用自定义逻辑生成数据
nav_order: 35
parent: 合成数据生成
grand_parent: 其他功能
---

# 使用自定义逻辑生成数据

您可以使用 Python 模块中定义的自定义逻辑生成合成数据。这种方法为您提供对 OpenSearch 基准测试中合成数据生成方式的最细粒度控制。如果您了解数据的分布和不同字段之间的关系，这将特别有用。

## generate_synthetic_document 函数

提供给 OpenSearch 基准测试的每个自定义模块都必须定义 `generate_synthetic_document(providers, **custom_lists)` 函数。此函数定义 OpenSearch 基准测试如何生成每个合成文档。

### 函数参数

| 参数 | 必需/可选 | 描述 |
|---|---|---|
| `providers` | 必需 | 包含数据生成工具的字典。可用的提供者包括 `generic`（Mimesis [Generic provider](https://mimesis.name/master/api.html#generic-providers)）和 `random`（Mimesis [Random class](https://mimesis.name/master/random_and_seed.html)）。要添加自定义提供者，请参阅[高级配置](#advanced-configuration)。 |
| `custom_lists` | 可选 | 包含预定义值列表的关键字参数，您可以在数据生成逻辑中使用这些值。这些值在 YAML 配置文件的 `custom_lists` 下定义，允许您将数据值与 Python 代码分离。例如，如果您在 YAML 中定义 `dog_names: [Buddy, Max, Luna]`，您可以在函数中通过 `custom_lists['dog_names']` 访问它。这样可以轻松修改数据值而无需更改 Python 代码。 |

### 基本函数模板

```python
def generate_synthetic_document(providers, **custom_lists):
    # 访问可用的提供者
    generic = providers['generic']
    random_provider = providers['random']

    # 使用提供者生成文档
    document = {
        'name': generic.person.full_name(),
        'age': random_provider.randint(18, 80),
        'email': generic.person.email(),
        'timestamp': generic.datetime.datetime()
    }

    # 如果提供了自定义列表，可选择使用
    if 'categories' in custom_lists:
        document['category'] = random_provider.choice(custom_lists['categories'])

    return document
```
{% include copy.html %}

有关更多信息，请参阅 [Mimesis 文档](https://mimesis.name/master/api.html)。

## Python 模块示例

以下示例 Python 模块演示了为虚构的拼车公司 *Pawber* 生成狗司机文档的自定义逻辑，该公司使用 OpenSearch 存储和搜索大量拼车数据。

此示例展示了几个高级概念：
- **[自定义提供者类](#advanced-configuration)**（`NumericString`、`MultipleChoices`），扩展 Mimesis 功能
- 用于数据值（如狗名、品种和零食）的**[自定义列表](#advanced-configuration)**（作为 `custom_lists['dog_names']` 引用）
- 用于真实位置数据的**地理聚类**逻辑
- 具有嵌套对象和关系的**复杂文档结构**

将此代码保存到您所需目录中名为 `pawber.py` 的文件（例如 `~/pawber.py`）：

```python
from mimesis.providers.base import BaseProvider
from mimesis.enums import TimestampFormat

import random

GEOGRAPHIC_CLUSTERS = {
    'Manhattan': {
        'center': {'lat': 40.7831, 'lon': -73.9712},
        'radius': 0.05  # degrees
    },
    'Brooklyn': {
        'center': {'lat': 40.6782, 'lon': -73.9442},
        'radius': 0.05
    },
    'Austin': {
        'center': {'lat': 30.2672, 'lon': -97.7431},
        'radius': 0.1  # Increased radius to cover more of Austin
    }
}

def generate_location(cluster):
    """Generate a random location within a cluster"""
    center = GEOGRAPHIC_CLUSTERS[cluster]['center']
    radius = GEOGRAPHIC_CLUSTERS[cluster]['radius']
    lat = center['lat'] + random.uniform(-radius, radius)
    lon = center['lon'] + random.uniform(-radius, radius)
    return {'lat': lat, 'lon': lon}

class NumericString(BaseProvider):
    class Meta:
        name = "numeric_string"

    @staticmethod
    def generate(length=5) -> str:
        return ''.join([str(random.randint(0, 9)) for _ in range(length)])

class MultipleChoices(BaseProvider):
    class Meta:
        name = "multiple_choices"

    @staticmethod
    def generate(choices, num_of_choices=5) -> str:
        import logging
        logger = logging.getLogger(__name__)
        logger.info("Choices: %s", choices)
        logger.info("Length: %s", num_of_choices)
        total_choices_available = len(choices) - 1

        return [choices[random.randint(0, total_choices_available)] for _ in range(num_of_choices)]

def generate_synthetic_document(providers, **custom_lists):
    generic = providers['generic']
    random_mimesis = providers['random']

    first_name = generic.person.first_name()
    last_name = generic.person.last_name()
    city = random.choice(list(GEOGRAPHIC_CLUSTERS.keys()))

    # Driver Document
    document = {
        "dog_driver_id": f"DD{generic.numeric_string.generate(length=4)}",
        "dog_name": random_mimesis.choice(custom_lists['dog_names']),
        "dog_breed": random_mimesis.choice(custom_lists['dog_breeds']),
        "license_number": f"{random_mimesis.choice(custom_lists['license_plates'])}{generic.numeric_string.generate(length=4)}",
        "favorite_treats": random_mimesis.choice(custom_lists['treats']),
        "preferred_tip": random_mimesis.choice(custom_lists['tips']),
        "vehicle_type": random_mimesis.choice(custom_lists['vehicle_types']),
        "vehicle_make": random_mimesis.choice(custom_lists['vehicle_makes']),
        "vehicle_model": random_mimesis.choice(custom_lists['vehicle_models']),
        "vehicle_year": random_mimesis.choice(custom_lists['vehicle_years']),
        "vehicle_color": random_mimesis.choice(custom_lists['vehicle_colors']),
        "license_plate": random_mimesis.choice(custom_lists['license_plates']),
        "current_location": generate_location(city),
        "status": random.choice(['available', 'busy', 'offline']),
        "current_ride": f"R{generic.numeric_string.generate(length=6)}",
        "account_status": random_mimesis.choice(custom_lists['account_status']),
        "join_date": generic.datetime.formatted_date(),
        "total_rides": generic.numeric.integer_number(start=1, end=200),
        "rating": generic.numeric.float_number(start=1.0, end=5.0, precision=2),
        "earnings": {
            "today": {
                "amount": generic.numeric.float_number(start=1.0, end=5.0, precision=2),
                "currency": "USD"
            },
            "this_week": {
                "amount": generic.numeric.float_number(start=1.0, end=5.0, precision=2),
                "currency": "USD"
            },
            "this_month": {
                "amount": generic.numeric.float_number(start=1.0, end=5.0, precision=2),
                "currency": "USD"
            }
        },
        "last_grooming_check": "2023-12-01",
        "owner": {
            "first_name": first_name,
            "last_name": last_name,
            "email": f"{first_name}{last_name}@gmail.com"
        },
        "special_skills": generic.multiple_choices.generate(custom_lists['skills'], num_of_choices=3),
        "bark_volume": generic.numeric.float_number(start=1.0, end=10.0, precision=2),
        "tail_wag_speed": generic.numeric.float_number(start=1.0, end=10.0, precision=1)
    }

    return document
```
{% include copy.html %}

## 生成数据

要使用自定义逻辑生成合成数据，请使用 `generate-data` 子命令并提供所需的自定义 Python 模块、索引名称、输出路径和要生成的数据总量：

```shell
osb generate-data --custom-module ~/pawber.py --index-name pawber-data --output-path ~/Desktop/sdg_outputs/ --total-size 2
```
{% include copy.html %}

有关可用参数及其描述的完整列表，请参阅 [`generate-data` 命令参考]({{site.url}}{{site.baseurl}}/benchmark/reference/commands/generate-data/)。

## 示例输出

以下是生成 100 GB 数据时的示例输出：

```
   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/


[NOTE] ✨ Dashboard link to monitor processes and task streams: [http://127.0.0.1:8787/status]
[NOTE] ✨ For users who are running generation on a virtual machine, consider SSH port forwarding (tunneling) to localhost to view dashboard.
[NOTE] Example of localhost command for SSH port forwarding (tunneling) from an AWS EC2 instance:
ssh -i <PEM_FILEPATH> -N -L localhost:8787:localhost:8787 ec2-user@<DNS>

Total GB to generate: [1]
Average document size in bytes: [412]
Max file size in GB: [40]

100%|███████████████████████████████████████████████████████████████████| 100.07G/100.07G [3:35:29<00:00, 3.98MB/s]

Generated 24271844660 docs in 12000 seconds. Total dataset size is 100.21GB.
✅ Visit the following path to view synthetically generated data: /home/ec2-user/

-----------------------------------
[INFO] ✅ SUCCESS (took 272 seconds)
-----------------------------------
```

## 高级配置

您可以选择创建 YAML 配置文件来存储自定义数据和提供者。配置文件必须定义 `CustomGenerationValues` 参数。

`CustomGenerationValues` 中可以使用以下参数。这两个参数都是可选的。

| 参数 | 必需/可选 | 描述 |
|---|---|---|
| `custom_lists` | 可选 | 预定义的值数组，您可以在 Python 模块中使用 `custom_lists['list_name']` 引用它们。这允许您将数据值与代码逻辑分离，使修改数据值变得容易而无需更改 Python 文件。例如，`dog_names: [Buddy, Max, Luna]` 可以通过 `custom_lists['dog_names']` 访问。 |
| `custom_providers` | 可选 | 扩展 Mimesis 功能的自定义数据生成类。这些应该在您的 Python 模块中定义为类（如[示例](#python-module-example)中的 `NumericString` 或 `MultipleChoices`），然后在此参数中按名称列出。这允许您创建超出 Mimesis 默认提供的专门数据生成器。 |

### 示例配置文件

将您的配置保存在 YAML 文件中：

```yml
CustomGenerationValues:
  # 使用自定义 Python 模块生成数据
  custom_lists:
  # 自定义列表，用于在此 YAML 文件中整合所有值
    dog_names: [Hana, Youpie, Charlie, Lucy, Cooper, Luna, Rocky, Daisy, Buddy, Molly]
    dog_breeds: [Jindo, Labrador, German Shepherd, Golden Retriever, Bulldog, Poodle, Beagle, Rottweiler, Boxer, Dachshund, Chihuahua]
    treats: [cookies, pup_cup, jerky]
  custom_providers:
  # OSB 的合成数据生成器使用 Mimesis；自定义提供者本质上是为 Mimesis 添加更多功能的自定义 Python 类
    - NumericString
    - MultipleChoices
```
{% include copy.html %}


### 使用配置

要使用您的配置文件，请将 `--custom-config` 参数添加到 `generate-data` 命令：

```shell
osb generate-data --custom-module ~/pawber.py --index-name pawber-data --output-path ~/Desktop/sdg_outputs/ --total-size 2 --custom-config ~/Desktop/sdg-config.yml
```
{% include copy.html %}

## 相关文档

- [`generate-data` 命令参考]({{site.url}}{{site.baseurl}}/benchmark/reference/commands/generate-data/)
- [使用索引映射生成数据]({{site.url}}{{site.baseurl}}/benchmark/features/synthetic-data-generation/mapping-sdg/)
