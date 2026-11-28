---
layout: default
title: 应用配置文件更改
parent: 配置
nav_order: 25
redirect_from:
  - /security-plugin/configuration/security-admin/
---

# 应用配置文件更改

在 **Windows** 上，请使用 **securityadmin.bat** 代替 **securityadmin.sh**。有关更多信息，请参阅 [Windows 用法](#windows-用法)。
{: .note}

Security 插件将其配置——包括用户、角色、权限和后端设置——存储在 OpenSearch 集群上的[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices)中。将这些设置存储在索引中使你无需重启集群即可更改设置，并且无需在每个节点上编辑配置文件。这是通过运行 `securityadmin.sh` 脚本来完成的。

该脚本的首要任务是初始化 `.opendistro_security` 索引。这会使用 `/config/opensearch-security` 中的配置文件将初始配置加载到索引中。在 `.opendistro_security` 索引初始化后，你可以使用 OpenSearch Dashboards 或 REST API 来管理用户、角色和权限。

该脚本位于 `/plugins/opensearch-security/tools/securityadmin.sh`。这是一个显示 `securityadmin.sh` 脚本位置的相对路径。绝对路径取决于你安装 OpenSearch 的目录。例如，如果你使用 Docker 安装 OpenSearch，路径将类似于：`/usr/share/opensearch/plugins/opensearch-security/tools/securityadmin.sh`。

## 注意事项

如果你更改了 `config/opensearch-security` 中的配置文件，OpenSearch _不会_自动应用这些更改。相反，你必须运行 `securityadmin.sh` 将更新的文件加载到索引中。

运行 `securityadmin.sh` **会覆盖** `.opendistro_security` 索引的一个或多个部分。请务必谨慎运行，以避免丢失现有资源。考虑以下示例：

1. 你初始化 `.opendistro_security` 索引。
2. 你使用 REST API 创建了十个用户。
3. 你决定使用 `internal_users.yml` 创建一个新的[保留用户]({{site.url}}{{site.baseurl}}/security/access-control/api/#reserved-and-hidden-resources)。
4. 你再次运行 `securityadmin.sh` 将新的保留用户加载到索引中。
5. 你丢失了使用 REST API 创建的所有十个用户。

为避免这种情况，请在进行更改并重新运行脚本之前备份当前配置：

```bash
./securityadmin.sh -backup my-backup-directory \
  -icl \
  -nhnv \
  -cacert ../../../config/root-ca.pem \
  -cert ../../../config/kirk.pem \
  -key ../../../config/kirk-key.pem
```

如果你使用 `-f` 参数而不是 `-cd`，你可以将单个 YAML 文件加载到索引中，而不是整个 YAML 文件目录。例如，如果你创建了十个新角色，你可以安全地将 `internal_users.yml` 加载到索引中而不会丢失你的角色；只有内部用户会被覆盖。

```bash
./securityadmin.sh -f ../../../config/opensearch-security/internal_users.yml \
  -t internalusers \
  -icl \
  -nhnv \
  -cacert ../../../config/root-ca.pem \
  -cert ../../../config/kirk.pem \
  -key ../../../config/kirk-key.pem
```

要在应用安全配置之前解析所有环境变量，请使用 `-rev` 参数。

```bash
./securityadmin.sh -cd ../../../config/opensearch-security/ \
 -rev \
 -cacert ../../../root-ca.pem \
 -cert ../../../kirk.pem \
 -key ../../../kirk.key.pem
```

以下示例显示了 `config.yml` 文件中的环境变量：

```yml
password: ${env.LDAP_PASSWORD}
```

## 配置管理员证书

为了使用 `securityadmin.sh`，你必须将所有管理员证书的可分辨名称（DN）添加到 `opensearch.yml`。例如，如果你使用演示证书，`opensearch.yml` 可能包含以下 `kirk` 证书的行：

```yml
plugins.security.authcz.admin_dn:
  - CN=kirk,OU=client,O=client,L=test,C=DE
```

你不能将节点证书用作管理员证书。两者必须分开。另外，不要在 DN 的各部分之间添加空格。
{: .warning }


## 基本用法

`securityadmin.sh` 工具可以从任何能够访问 OpenSearch 集群 HTTP 端口（默认端口为 9200）的机器上运行。你可以更改 Security 插件配置，而无需通过 SSH 访问节点。

`securityadmin.sh` 要求在你的 opensearch 集群上启用 SSL/TLS 传输。换句话说，在继续之前，请确保在 `opensearch.yml` 中设置了 `plugins.security.ssl.http.enabled: true`。
{: .note}

每个节点还在 `plugins/opensearch-security/tools/securityadmin.sh` 中包含该工具。你可能需要在运行之前使脚本可执行：

```bash
chmod +x plugins/opensearch-security/tools/securityadmin.sh
```

要打印所有可用的命令行选项，请在不带参数的情况下运行脚本：

```bash
./plugins/opensearch-security/tools/securityadmin.sh
```

要加载初始配置（所有 YAML 文件），你可以使用以下命令：

```bash
./securityadmin.sh -cd ../../../config/opensearch-security/ -icl -nhnv \
  -cacert ../../../config/root-ca.pem \
  -cert ../../../config/kirk.pem \
  -key ../../../config/kirk-key.pem
```

- `-cd` 选项指定 Security 插件配置文件的位置。
- `-icl`（`--ignore-clustername`）选项告诉 Security 插件无论集群名称如何都上传配置。作为替代，你也可以使用 `-cn`（`--clustername`）选项指定集群名称。
- 由于演示证书是自签名的，此命令使用 `-nhnv`（`--disable-host-name-verification`）选项禁用主机名验证。
- `-cacert`、`-cert` 和 `-key` 选项定义根 CA 证书、管理员证书和管理员证书私钥的位置。如果私钥有密码，请使用 `-keypass` 选项指定。

下表显示了 PEM 选项。

名称 | 描述
:--- | :---
`-cert` | 包含管理员证书和所有中间证书（如果有）的 PEM 文件的位置。你可以使用绝对或相对路径。相对路径相对于 `securityadmin.sh` 的执行目录解析。
`-key` | 包含管理员证书私钥的 PEM 文件的位置。你可以使用绝对或相对路径。相对路径相对于 `securityadmin.sh` 的执行目录解析。密钥必须是 PKCS#8 格式。
`-keypass` | 管理员证书私钥的密码（如果有）。
`-cacert` | 包含根证书的 PEM 文件的位置。你可以使用绝对或相对路径。相对路径相对于 `securityadmin.sh` 的执行目录解析。


## 示例命令

使用 PEM 证书应用 `config/opensearch-security/` 中的所有 YAML 文件：

```bash
/usr/share/opensearch/plugins/opensearch-security/tools/securityadmin.sh \
  -cacert /etc/opensearch/root-ca.pem \
  -cert /etc/opensearch/kirk.pem \
  -key /etc/opensearch/kirk-key.pem \
  -cd /usr/share/opensearch/config/opensearch-security/
```

使用 PEM 证书应用单个 YAML 文件（`config.yml`）：

```bash
./securityadmin.sh \
  -f ../../../config/opensearch-security/config.yml \
  -icl -nhnv -cert /etc/opensearch/kirk.pem \
  -cacert /etc/opensearch/root-ca.pem \
  -key /etc/opensearch/kirk-key.pem \
  -t config
```

使用密钥库和信任库文件应用 `config/opensearch-security/` 中的所有 YAML 文件：

```bash
./securityadmin.sh \
  -cd /usr/share/opensearch/config/opensearch-security/ \
  -ks /path/to/keystore.jks \
  -kspass changeit \
  -ts /path/to/truststore.jks \
  -tspass changeit
  -nhnv
  -icl
```


## 使用密钥库和信任库文件运行 securityadmin

你还可以将 JKS 格式的密钥库文件与 `securityadmin.sh` 结合使用：

```bash
./securityadmin.sh -cd ../../../config/opensearch-security -icl -nhnv
  -ts <path/to/truststore> -tspass <truststore password>
  -ks <path/to/keystore> -kspass <keystore password>
```

使用以下选项控制密钥和信任库设置。

名称 | 描述
:--- | :---
`-ks` | 包含管理员证书和所有中间证书（如果有）的密钥库的位置。你可以使用绝对或相对路径。相对路径相对于 `securityadmin.sh` 的执行目录解析。
`-kspass` | 密钥库的密码。
`-kst` | 密钥库类型，JKS 或 PKCS#12/PFX。如果未指定，Security 插件会尝试从文件扩展名确定类型。
`-ksalias` | 管理员证书的别名（如果有）。
`-ts` | 包含根证书的信任库的位置。你可以使用绝对或相对路径。相对路径相对于 `securityadmin.sh` 的执行目录解析。
`-tspass` | 信任库的密码。
`-tst` | 信任库类型，JKS 或 PKCS#12/PFX。如果未指定，Security 插件会尝试从文件扩展名确定类型。
`-tsalias` | 根证书的别名（如果有）。


### OpenSearch 设置

如果你运行的是默认 OpenSearch 安装，它监听端口 9200 并使用 `opensearch` 作为集群名称，你可以完全省略以下设置。否则，使用以下开关指定你的 OpenSearch 设置。

名称 | 描述
:--- | :---
`-h` | OpenSearch 主机名。默认为 `localhost`。
`-p` | OpenSearch 端口。默认为 9200 - 不是 HTTP 端口。
`-cn` | 集群名称。默认为 `opensearch`。
`-icl` | 忽略集群名称。
`-sniff` | 嗅探集群节点。嗅探使用 OpenSearch `_cluster/state` API 检测可用节点。
`-arc,--accept-red-cluster` | 即使集群状态为红色也执行 `securityadmin.sh`。默认为 false，这意味着脚本不会在红色集群上执行。


### 证书验证设置

使用以下选项控制证书验证。

名称 | 描述
:--- | :---
`-nhnv` | 不验证主机名。默认为 false。
`-nrhn` | 不解析主机名。仅在未设置 `-nhnv` 时相关。


### 配置文件设置

以下开关定义你要推送到 Security 插件的配置文件。你可以推送单个文件或指定包含一个或多个配置文件的目录。

名称 | 描述
:--- | :---
`-cd` | 包含多个 Security 插件配置文件的目录。
`-f` | 单个配置文件。不能与 `-cd` 一起使用。
`-t` | 文件类型。
`-rl` | 重新加载当前配置并刷新内部缓存。

要上传目录中的所有配置文件，使用以下命令：

```bash
./securityadmin.sh -cd ../../../config/opensearch-security -ts ... -tspass ... -ks ... -kspass ...
```

如果你想推送单个配置文件，使用以下命令：

```bash
./securityadmin.sh -f ../../../config/opensearch-security/internal_users.yml -t internalusers  \
    -ts ... -tspass ... -ks ... -kspass ...
```

文件类型必须是以下之一：

* config
* roles
* rolesmapping
* internalusers
* actiongroups


### 密码设置

你可能不需要更改密码设置。如果需要，请使用以下选项。

名称 | 描述
:--- | :---
`-ec` | 以逗号分隔的启用 TLS 密码列表。
`-ep` | 以逗号分隔的启用 TLS 协议列表。


### 备份、恢复和迁移

你可以使用以下命令从集群下载所有当前配置文件：

```bash
./securityadmin.sh -backup my-backup-directory -ts ... -tspass ... -ks ... -kspass ...
```

此命令将当前 Security 插件配置从集群转储到你指定目录中的各个文件。然后，你可以将这些文件用作备份或将配置加载到不同的集群。当将概念验证迁移到生产环境或需要添加额外的[保留或隐藏资源]({{site.url}}{{site.baseurl}}/security/access-control/api/#reserved-and-hidden-resources)时，此命令非常有用：

```bash
./securityadmin.sh \
  -backup my-backup-directory \
  -icl \
  -nhnv \
  -cacert ../../../config/root-ca.pem \
  -cert ../../../config/kirk.pem \
  -key ../../../config/kirk-key.pem
```

要将转储的文件上传到另一个集群：

```bash
./securityadmin.sh -h production.example.com -p 9301 -cd /etc/backup/ -ts ... -tspass ... -ks ... -kspass ...
```

要将配置 YAML 文件从 Open Distro for Elasticsearch 0.x.x 格式迁移到 OpenSearch 1.x.x 格式：

```bash
./securityadmin.sh -migrate ../../../config/opensearch-security -ts ... -tspass ... -ks ... -kspass ...
```

名称 | 描述
:--- | :---
`-backup` | 从正在运行的集群检索当前 Security 插件配置并将其转储到工作目录。
`-migrate` | 将配置 YAML 文件从 Open Distro for Elasticsearch 0.x.x 迁移到 OpenSearch 1.x.x。


### 其他选项

名称 | 描述
:--- | :---
`-dci` | 删除 Security 插件配置索引并退出。如果集群状态由于损坏的 Security 插件索引而变红，此选项很有用。
`-esa` | 启用分片分配并退出。如果你在执行完整集群重启时禁用了分片分配并需要重新创建 Security 插件索引，此选项很有用。
`-w` | 显示有关使用的管理员证书的信息。
`-rl` | 默认情况下，Security 插件会将已验证的用户及其角色和权限缓存一小时。此选项重新加载存储在集群中的当前 Security 插件配置，使所有缓存的用户、角色和权限失效。
`-i` | Security 插件索引名称。默认为 `.opendistro_security`。
`-er` | 为 `opensearch_security` 索引设置显式副本数或自动扩展表达式。
`-era` | 启用副本自动扩展。
`-dra` | 禁用副本自动扩展。
`-us` | 更新副本设置。

## Windows 用法

在 Windows 上，`securityadmin.sh` 的等效工具是位于 `\path\to\opensearch-{{site.opensearch_version}}\plugins\opensearch-security\tools\` 目录中的 `securityadmin.bat` 脚本。

在运行前面部分中的示例命令时，请使用**命令提示符**或 **Powershell**。在任务栏上**开始**旁边的搜索框中输入 `cmd` 打开命令提示符，或输入 `powershell` 打开 Powershell。

例如，要打印所有可用的命令行选项，请在不带参数的情况下运行脚本：

```bat
.\plugins\opensearch-security\tools\securityadmin.bat
```

输入多行命令时，使用脱字符（`^`）字符转义命令行中的下一个字符。

例如，要加载初始配置（所有 YAML 文件），使用以下命令：

```bat
.\securityadmin.bat -cd ..\..\..\config\opensearch-security\ -icl -nhnv ^
  -cacert ..\..\..\config\root-ca.pem ^
  -cert ..\..\..\config\kirk.pem ^
  -key ..\..\..\config\kirk-key.pem
```
