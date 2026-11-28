---
title: CAT 字段数据
---

# CAT 字段数据
<Badge type="tip" text="1.0 版本引入" />

CAT 字段数据操作列出每个节点上每个字段使用的内存大小。

## 示例

```json
GET _cat/fielddata?v
```

要将信息限制为特定字段，请在查询后添加字段名称：

```json
GET _cat/fielddata/<field_name>?v
```

如果你想获取多个字段的信息，请用逗号分隔字段名称：

```json
GET _cat/fielddata/field_name_1,field_name_2,field_name_3
```

## 路径和 HTTP 方法

```
GET _cat/fielddata?v
GET _cat/fielddata/<field_name>?v
```

## URL 参数

所有 CAT 字段数据 URL 参数都是可选的。

除了[通用 URL 参数](/api-reference/cat/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位](/api-reference/units)。

## 响应

以下响应显示所有字段的内存大小为 284 字节：

```json
id                     host       ip         node       field size
1vo54NuxSxOrbPEYdkSF0w 172.18.0.4 172.18.0.4 odfe-node1 _id   284b
ZaIkkUd4TEiAihqJGkp5CA 172.18.0.3 172.18.0.3 odfe-node2 _id   284b
```
