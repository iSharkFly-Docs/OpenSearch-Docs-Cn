---
layout: default
title: 设置演示配置
parent: 配置
nav_order: 4
---

# 设置演示配置

欢迎阅读 OpenSearch Security 插件演示配置设置指南。此工具提供了一种快速简便的方法来复制生产环境以进行测试。演示配置包括安全相关组件的设置，如内部用户、角色、角色映射、审计配置、基本身份验证、租户和允许列表。


演示配置工具执行以下任务：

1. 配置安全设置，然后将其加载到安全索引中。
2. 生成演示证书。
3. 将安全相关设置添加到 `opensearch.yml` 文件中。

## 安装演示配置

演示配置会作为每个支持的 OpenSearch 发行版设置的一部分自动调用。以下是每个发行版的说明。

**注意**：从 OpenSearch 2.12 开始，安装演示配置需要自定义管理员密码。如果未提供，集群将无法启动。请注意，此更改仅影响新集群。现有集群不受影响，因为它们已经配置了 `opensearch.yml`，因此安装工具不会运行。

### Docker

使用以下步骤通过 Docker 设置 Security 插件：

1. 下载 [docker-compose.yml](https://opensearch.org/downloads.html)。
2. 在 `docker-compose.yml` 文件中，将 `DISABLE_SECURITY_PLUGIN` 设置为 `false`。
3. 运行以下命令：

```bash
docker-compose up
```
{% include copy.html %}

### 设置自定义管理员密码
**注意**：对于 OpenSearch 2.12 及更高版本，你必须在安装前设置初始管理员密码。要自定义管理员密码，可以执行以下步骤：

1. 下载以下示例 [docker-compose.yml](https://github.com/opensearch-project/documentation-website/blob/{{site.opensearch_major_minor_version}}/assets/examples/docker-compose.yml) 文件。
2. 创建一个 `.env` 文件。
3. 添加变量 `OPENSEARCH_INITIAL_ADMIN_PASSWORD` 并使用强字符串密码设置该变量。
4. 运行 `docker-compose up`。

### TAR（Linux）

对于 Linux 上的 TAR 发行版，请从 OpenSearch [下载和入门](https://opensearch.org/downloads.html)页面下载 Linux 设置文件。然后使用以下命令运行演示配置：

```bash
./opensearch-tar-install.sh
```
{% include copy.html %}

对于 OpenSearch 2.12 或更高版本，请在安装前使用以下命令设置新的自定义管理员密码：

```bash
export OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>
```
{% include copy.html %}

### Windows

对于 Windows 上的 ZIP 发行版，下载并解压设置文件后，运行以下命令：

```powershell
> .\opensearch-windows-install.bat
```
{% include copy.html %}

对于 OpenSearch 2.12 或更高版本，请在安装前运行以下命令设置新的自定义管理员密码：

```powershell
> set OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>
```
{% include copy.html %}

### Helm

对于 Helm charts，演示配置会在 OpenSearch 安装期间自动安装。对于 OpenSearch 2.12 或更高版本，请在 `values.yaml` 中的 `extraEnvs` 下自定义管理员密码：

```yaml
extraEnvs:
  - name: OPENSEARCH_INITIAL_ADMIN_PASSWORD
    value: <custom-admin-password>
```

### RPM

对于 RPM 包，运行以下命令安装 OpenSearch 并设置演示配置：

```bash
sudo yum install opensearch-{{site.opensearch_version}}-linux-x64.rpm
```
{% include copy.html %}

对于 OpenSearch 2.12 或更高版本，请在安装前使用以下命令设置新的自定义管理员密码：

```bash
sudo env OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password> yum install opensearch-{{site.opensearch_version}}-linux-x64.rpm
```
{% include copy.html %}

### DEB

对于 DEB 包，运行以下命令安装 OpenSearch 并设置演示配置：

```bash
sudo dpkg -i opensearch-{{site.opensearch_version}}-linux-arm64.deb
```
{% include copy.html %}

对于 OpenSearch 2.12 或更高版本，请在安装前使用以下命令设置新的自定义管理员密码：

```bash
sudo env OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password> dpkg -i opensearch-{{site.opensearch_version}}-linux-arm64.deb
```
{% include copy.html %}

## 本地发行版

如果你正在构建本地发行版，请参阅 [DEVELOPER_GUIDE.md](https://github.com/opensearch-project/security/blob/main/DEVELOPER_GUIDE.md) 以获取有关为 Security 插件构建本地二进制文件的说明。

对于 OpenSearch 2.12 或更高版本，请确保在安装前设置强密码。
