---
layout: default
title: OpenSearch 密钥库
parent: 配置
nav_order: 50
---

# OpenSearch 密钥库

`opensearch-keystore` 是用于管理 OpenSearch 密钥库的实用脚本。OpenSearch 密钥库提供了一种安全方法来存储 OpenSearch 集群中使用的敏感信息，如密码和密钥。该脚本允许你安全地创建、列出、添加和删除设置。它包含在 OpenSearch 发行版中。

## 用法

要使用 `opensearch-keystore` 脚本，你必须能够访问包含 OpenSearch 安装的文件系统并能够执行 OpenSearch 脚本。

要使用 `opensearch-keystore`，请打开终端并使用以下命令语法：

```
opensearch-keystore [command] [options]
```
{% include copy.html %}

## 命令

`opensearch-keystore` 脚本支持以下命令：

- `create`：初始化一个新的密钥库。如果密钥库已存在，此命令将覆盖现有密钥库。
- `list`：列出密钥库中的所有设置。
- `add <setting-name>`：向当前密钥库添加新设置。添加新设置时，脚本会提示你输入该设置的值。添加设置和值后，两者都会安全存储在密钥库中。
- `add-file <file-name>`：向密钥库添加新文件。
- `remove <setting-name>`：从密钥库中删除现有设置。
- `upgrade <setting-name>`：升级密钥库中的现有设置。
- `passwd`：为密钥库设置密码。
- `has-passwd`：打印密钥库是否受密码保护。
- `help`：显示有关所有 `opensearch-keystore` 命令的帮助信息。

## 选项

你可以在每个命令后附加以下选项：

- `-h, --help`：显示有关脚本及其选项的帮助信息。
- `-s, --silent`：当脚本响应命令时提供最小输出。
- `-v, --verbose`：为调试目的提供详细输出。

## 示例

以下示例提供了常见 `opensearch-keystore` 命令的基本语法：

### 创建新密钥库

**命令**

```bash
./bin/opensearch-keystore create
```
{% include copy.html %}

如果密钥库已存在，脚本将询问你是否要覆盖现有密钥库。
   
**响应**

脚本响应确认密钥库已创建：
   
```bash
Created opensearch keystore in $OPENSEARCH_HOME/config/opensearch.keystore
```

### 列出密钥库中的设置

**命令**
   
```bash
./bin/opensearch-keystore list
```
{% include copy.html %}

**响应**

脚本响应密钥库中的设置列表：

```bash
keystore.seed
plugins.security.ssl.http.pemkey_password_secure
```

### 添加新设置

```bash
./bin/opensearch-keystore add plugins.security.ssl.http.pemkey_password_secure
```
{% include copy.html %}

**响应**

此命令后，你将被提示安全地输入密钥。

### 删除设置

**命令**

```bash
./bin/opensearch-keystore remove plugins.security.ssl.http.pemkey_password_secure
```
{% include copy.html %}

**响应**

此命令没有响应。要确认设置已删除，请使用 `opensearch-keystore list`。

## 密钥库条目作为 OpenSearch 设置

在设置添加到密钥库后，它会隐式添加到 OpenSearch 配置中，就像它是 `opensearch.yml` 中的另一个条目一样。要修改密钥库条目，请使用 `./bin/opensearch-keystore upgrade <setting>`。要删除条目，请使用 `./bin/opensearch-keystore remove <setting>`。
