---
title: securityadmin.sh 故障排除
---

# securityadmin.sh 故障排除 {#securityadminsh-troubleshooting}

本页介绍 `securityadmin.sh` 的故障排除步骤。该脚本位于 `/plugins/opensearch-security/tools/securityadmin.sh`。有关使用此工具的更多信息，请参阅[应用配置文件的更改](/security/configuration/security-admin)。

---

#### 目录
- TOC

---

## 无法访问集群

如果 `securityadmin.sh` 无法访问集群，会输出以下内容：

```
OpenSearch Security Admin v6
Will connect to localhost:9300
ERR: Seems there is no opensearch running on localhost:9300 - Will exit
```

### 检查主机名

默认情况下，`securityadmin.sh` 使用 `localhost`。如果你的集群运行在其他主机上，请使用 `-h` 选项指定主机名。

### 检查端口

请确认你运行 `securityadmin.sh` 时连接的是传输（transport）端口，**而不是** HTTP 端口。

默认情况下，`securityadmin.sh` 使用 `9300` 端口。如果你的集群运行在其他端口上，请使用 `-p` 选项指定端口号。

## 所配置的节点均不可用

如果 `securityadmin.sh` 能够访问集群但无法更新配置，会输出以下错误：

```
Contacting opensearch cluster 'opensearch' and wait for YELLOW clusterstate ...
Cannot retrieve cluster state due to: None of the configured nodes are available: [{#transport#-1}{mr2NlX3XQ3WvtVG0Dv5eHw}{localhost}{127.0.0.1:9300}]. This is not an error, will keep on trying ...
```

* 尝试使用 `-icl` 和 `-nhnv` 运行 `securityadmin.sh`。

  如果这样可以运行，请检查集群名称以及 SSL 证书中的主机名。如果仍然无法运行，请尝试使用 `--diagnose` 运行 `securityadmin.sh`，并查看诊断跟踪日志文件。

* 添加 `--accept-red-cluster`，允许 `securityadmin.sh` 在红色（red）状态的集群上运行。

### 检查集群名称

默认情况下，`securityadmin.sh` 使用 `opensearch` 作为集群名称。

如果你的集群使用其他名称，可以使用 `-icl` 选项完全忽略集群名称，或者使用 `-cn` 选项指定名称。

### 检查主机名验证

默认情况下，`securityadmin.sh` 会验证节点证书中的主机名是否与节点的实际主机名一致。

如果两者不一致（例如你使用的是演示证书），可以添加 `-nhnv` 选项来禁用主机名验证。

### 检查集群状态

默认情况下，只有当集群状态至少为黄色（yellow）时，`securityadmin.sh` 才会执行。

如果你的集群状态为红色（red），仍然可以执行 `securityadmin.sh`，但需要添加 `-arc` 选项。

### 检查安全索引名称

默认情况下，安全插件使用 `.opendistro_security` 作为配置索引的名称。如果你在 `opensearch.yml` 中配置了其他索引名称，请使用 `-i` 选项指定该名称。

## "ERR: DN is not an admin user"

如果用于启动 `securityadmin.sh` 的 TLS 证书不是管理员证书，脚本会输出：

```
Connected as CN=node-0.example.com,OU=SSL,O=Test,L=Test,C=DE
ERR: CN=node-0.example.com,OU=SSL,O=Test,L=Test,C=DE is not an admin user
```

执行该脚本时必须使用管理员证书。要了解更多信息，请参阅[配置管理员证书](/security/configuration/tls#configuring-admin-certificates)。

## 使用诊断选项

要进一步了解 `securityadmin.sh` 无法执行的原因，请添加 `--diagnose` 选项：

```
./securityadmin.sh -diagnose -cd ../../../config/opensearch-security/ -cacert ... -cert ... -key ... -keypass ...
```

该脚本会打印所生成诊断文件的位置。
