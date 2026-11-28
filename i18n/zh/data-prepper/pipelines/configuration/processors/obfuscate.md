---
layout: default
title: obfuscate
parent: 处理器
grand_parent: 管道
nav_order: 71
---

# obfuscate

`obfuscate` 处理器能够对文档中的字段进行混淆以保护敏感数据。

## 用法

在此示例中，文档包含一个 `log` 字段和一个 `phone` 字段，如以下对象所示：

```json
{
  "id": 1,
  "phone": "(555) 555 5555",
  "log": "My name is Bob and my email address is abc@example.com"
}
```


要混淆 `log` 和 `phone` 字段，添加 `obfuscate` 处理器并在 `source` 选项中调用每个字段。为了处理 `log` 和 `phone` 字段，以下示例使用多个 `obfuscate` 处理器，因为每个处理器只能混淆一个源。

在管道中的第一个 `obfuscate` 处理器中，源 `log` 使用多个配置选项来屏蔽日志字段中的数据，如以下示例所示。有关这些选项的更多详细信息，请参阅[配置](#配置)。

```yaml
pipeline:
  source:
    http:
  processor:
    - obfuscate:
        source: "log"
        target: "new_log"
        patterns:
          - "[A-Za-z0-9+_.-]+@([\\w-]+\\.)+[\\w-]{2,4}"
        action:
          mask:
            mask_character: "#"
            mask_character_length: 6
    - obfuscate:
        source: "phone"
  sink:
    - stdout:
```

运行时，`obfuscate` 处理器将字段解析为以下输出：

```json
{
  "id": 1,
  "phone": "***",
  "log": "My name is Bob and my email address is abc@example.com",
  "newLog": "My name is Bob and my email address is ######"
}
```

## 配置

使用以下配置选项与 `obfuscate` 处理器。

| 参数 | 是否必需 | 描述 |
| :--- | :---  | :---  |
| `source` | 是 | 要混淆的源字段。 |
| `target` | 否 | 存储混淆值的新字段。这使原始源字段保持不变。如果未提供 `target`，源字段将使用混淆值更新。 |
| `patterns` | 否 | 允许你混淆字段特定部分的正则表达式模式列表。只有与正则表达式模式匹配的部分才会被混淆。如果未提供，处理器将混淆整个字段。 |
| `action` | 否 | 混淆操作。从 Data Prepper 2.3 开始，仅支持 `mask` 操作。 |

你可以使用以下可选配置选项自定义 `mask` 操作。

| 参数 | 默认值 | 描述 |
| :--- | :---  | :---  |
`mask_character` | `*` | 屏蔽时使用的字符。有效字符为 !、#、$、%、&、* 和 @。 |
`mask_character_length` | `3` | 要在字段中屏蔽的字符数。值必须在 1 到 10 之间。 |


## 预定义模式

使用 `patterns` 配置选项时，你可以使用一组针对常见字段的预定义混淆模式。`obfuscate` 处理器支持以下预定义模式。

一个 obfuscate 处理器不能使用多个模式。每个 obfuscate 处理器使用一个模式。
{: .note}


| 模式名称          | 示例                                                                                                                                                                      |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| %{EMAIL_ADDRESS}      | abc@test.com<br/> 123@test.com<br/>abc123@test.com<br/>abc_123@test.com<br/>a-b@test.com<br/>a.b@test.com<br/>abc@test-test.com<br/>abc@test.com.cn<br/>abc@test.mail.com.org |
| %{IP_ADDRESS_V4}      | 1.1.1.1<br/>192.168.1.1<br/>255.255.255.0                                                                                                                                     |
| %{BASE_NUMBER}        | 1.1<br/>.1<br/>2000                                                                                                                                                           |
| %{CREDIT_CARD_NUMBER} | 5555555555554444<br/>4111111111111111<br/>1234567890123456<br/>1234 5678 9012 3456<br/> 1234-5678-9012-3456                                                                   |
| %{US_PHONE_NUMBER}    | 1555 555 5555<br/>5555555555<br/>1-555-555-5555<br/>1-(555)-555-5555<br/>1(555) 555 5555<br/>(555) 555 5555<br/>+1-555-555-5555<br/>                                          |
| %{US_SSN_NUMBER}      | 123-11-1234     
