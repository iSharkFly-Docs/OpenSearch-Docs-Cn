---
layout: default
title: 表达式语法
parent: 管道
nav_order: 12
---

# 表达式语法

以下部分提供有关 Data Prepper 中表达式语法的信息。

## 支持的运算符

运算符按优先级列出（从上到下，从左到右）。

| 运算符               | 描述                                                  | 结合性      |
|----------------------|-------------------------------------------------------|-------------|
| `()`                 | 优先表达式                                            | 从左到右    |
| `not`<br> `+`<br>  `-`| 一元逻辑 NOT<br>一元正号<br>一元负号                  | 从右到左    |
| `<`, `<=`, `>`, `>=` | 关系运算符                                            | 从左到右    |
| `==`, `!=`           | 相等运算符                                            | 从左到右    |
| `and`, `or`          | 条件表达式                                            | 从左到右    |

## 保留用于可能的未来功能

保留符号集：`^`, `*`, `/`, `%`, `+`, `-`, `xor`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `++`, `--`, `${<text>}`

## 集合初始化器

集合初始化器定义一个集合或术语和/或表达式。

### 示例

以下是集合初始化器语法的示例。

#### HTTP 状态码

```
{200, 201, 202}
```

#### HTTP 响应负载

```
{"Created", "Accepted"}
```

#### 处理具有不同键的多种事件类型

```
{/request_payload, /request_message}
```

## 优先表达式

优先表达式标识将以最高优先级评估的表达式。优先表达式必须包含表达式或值；不支持空括号。

### 示例

```
/is_cool == (/name == "Steven")
```

## 关系运算符

关系运算符用于测试两个数值之间的关系。操作数必须是数字或解析为数字的 JSON 指针。

### 语法

```
<Number | JSON Pointer> < <Number | JSON Pointer>
<Number | JSON Pointer> <= <Number | JSON Pointer>
<Number | JSON Pointer> > <Number | JSON Pointer>
<Number | JSON Pointer> >= <Number | JSON Pointer>
```

### 示例

```
/status_code >= 200 and /status_code < 300
```

## 相等运算符

相等运算符用于测试两个值是否等价。

### 语法
```
<Any> == <Any>
<Any> != <Any>
```

### 示例
```
/is_cool == true
3.14 != /status_code
{1, 2} == /event/set_property
```
## 使用相等运算符检查 JSON 指针

相等运算符还可以通过将值与 `null` 比较来检查 JSON 指针是否存在。

### 语法
```
<JSON Pointer> == null
<JSON Pointer> != null
null == <JSON Pointer>
null != <JSON Pointer>
```

### 示例
```
/response == null
null != /response
```

#### 条件表达式

条件表达式用于将多个表达式和/或值链接在一起。

#### 语法
```
<Any> and <Any>
<Any> or <Any>
not <Any>
```

### 示例
```
/status_code == 200 and /message == "Hello world"
/status_code == 200 or /status_code == 202
not /status_code in {200, 202}
/response == null
/response != null
```

## 定义

本节提供表达式定义。

### 字面量
字面量是没有子元素的基本值：
- Float：支持从 3.40282347 &times; 10<sup>38</sup> 到 1.40239846 &times; 10<sup>&minus;45</sup> 的值。
- Integer：支持从 &minus;2,147,483,648 到 2,147,483,647 的值。
- Boolean：支持 true 或 false。
- JSON Pointer：有关详细信息，请参阅 [JSON Pointer](#json-pointer) 部分。
- String：支持有效的 Java 字符串。
- Null：支持 null 检查以查看 JSON 指针是否存在。

### 表达式字符串
表达式字符串在 Data Prepper 表达式中具有最高优先级，只支持一个表达式字符串产生返回值。_表达式字符串_与_表达式_不同。

### 语句
语句是表达式字符串的最高优先级组件。

### 表达式
表达式是包含 _Primary_ 或 _Operator_ 的通用组件。表达式可以包含表达式。表达式的直接子元素可以包含 0-1 个 _Operators_。

### Primary

- _Set_
- _Priority Expression_
- _Literal_

### Operator
运算符是标识_表达式_中使用的操作的硬编码标记。

### JSON Pointer
JSON Pointer 是用于引用事件中的值并作为_表达式字符串_的上下文提供的字面量。JSON 指针由以 `/` 开头的字母数字字符或下划线标识，以 `/` 分隔。如果用双引号（`"`）包装并使用转义字符 `\`，JSON 指针可以使用扩展字符集。请注意，JSON 指针需要 `~` 和 `/` 字符，它们应该用作路径的一部分而不是需要转义的分隔符。

以下是 JSON 指针的示例：

- `~0` 表示 `~`
- `~1` 表示 `/`

#### 简写语法（正则表达式，`\w` = `[A-Za-z_]`）
```
/\w+(/\w+)*
```

#### 简写示例

以下是简写示例：

```
/Hello/World/0
```

#### 转义语法示例

以下是转义语法示例：
```
"/<Valid String Characters | Escaped Character>(/<Valid String Characters | Escaped Character>)*"
```

#### 转义的 JSON Pointer 示例

以下是转义的 JSON Pointer 示例：
```
# 路径
# { "Hello - 'world/" : [{ "\"JsonPointer\"": true }] }
"/Hello - 'world\//0/\"JsonPointer\""
```

## 空白

空白在关系运算符、正则表达式相等运算符、相等运算符和逗号周围是**可选的**。
空白在集合初始化器、优先表达式、集合运算符和条件表达式周围是**必需的**。


| 运算符               | 描述                 | 需要空白 | ✅ 有效示例                                                   | ❌ 无效示例                           |
|----------------------|----------------------|----------|--------------------------------------------------------------|---------------------------------------|
| `{}`                 | 集合初始化器         | 是       | `/status in {200}`                                           | `/status in{200}`                     |
| `()`                 | 优先表达式           | 是       | `/a==(/b==200)`<br>`/a in ({200})`                           | `/status in({200})`                   |
| `in`, `not in`       | 集合运算符           | 是       | `/a in {200}`<br>`/a not in {400}`                           | `/a in{200, 202}`<br>`/a not in{400}` |
| `<`, `<=`, `>`, `>=` | 关系运算符           | 否       | `/status < 300`<br>`/status>=300`                            |                                       |
| `=~`, `!~`           | 正则表达式相等运算符 | 否       | `/msg =~ "^\w*$"`<br>`/msg=~"^\w*$"`                         |                                       |
| `==`, `!=`           | 相等运算符           | 否       | `/status == 200`<br>`/status_code==200`                      |                                       |
| `and`, `or`, `not`   | 条件运算符           | 是       | `/a<300 and /b>200`                                          | `/b<300and/b>200`                     |
| `,`                  | 集合值分隔符         | 否       | `/a in {200, 202}`<br>`/a in {200,202}`<br>`/a in {200 , 202}` | `/a in {200,}`                        |


## 函数

Data Prepper 支持以下可在表达式中使用的内置函数。

### `length()`

`length()` 函数接受一个 JSON 指针类型的参数并返回传递的值的长度。例如，当事件中存在键 message 且值为 `1234567890` 时，`length(/message)` 返回长度 `10`。

### `hasTags()`

`hastags()` 函数接受一个或多个字符串类型参数，如果传递的所有参数都存在于事件的标签中，则返回 `true`。当参数不存在于事件的标签中时，函数返回 `false`。例如，如果你使用表达式 `hasTags("tag1")` 且事件包含 `tag1`，Data Prepper 返回 `true`。如果你使用表达式 `hasTags("tag2")` 但事件只包含 `tag1` 标签，Data Prepper 返回 `false`。

### `getMetadata()`

`getMetadata()` 函数接受一个字面字符串参数来查找事件元数据中的特定键。如果键包含 `/`，则函数递归查找元数据。传递时，表达式返回与键对应的值。返回的值可以是任何类型。例如，如果元数据包含 `{"key1": "value2", "key2": 10}`，则函数 `getMetadata("key1")` 返回 `value2`。函数 `getMetadata("key2")` 返回 10。

### `contains()`

`contains()` 函数接受两个字符串参数，并确定字面字符串或 JSON 指针是否包含在事件中。当第二个参数包含第一个参数的子字符串时，如 `contains("abcde", "abcd")`，函数返回 `true`。如果第二个参数不包含任何子字符串，如 `contains("abcde", "xyz")`，则返回 `false`。

### `cidrContains()`

`cidrContains()` 函数接受两个或更多参数。第一个参数是 JSON 指针，表示要检查的 IP 地址的键。它同时支持 IPv4 和 IPv6 地址。键之后的每个参数都是字符串类型，表示要检查的 CIDR 块。

如果第一个参数中的 IP 地址在任何给定 CIDR 块的范围内，函数返回 `true`。如果 IP 地址不在 CIDR 块的范围内，函数返回 `false`。例如，如果 JSON 指针中指示的 `sourceIp` 字段的值为 `192.0.2.5`，`cidrContains(/sourceIp,"192.0.2.0/24","10.0.1.0/16")` 将返回 `true`。
