---
layout: default
title: 下载并安装 Reporting CLI 工具
nav_order: 10
parent: 使用 CLI 生成报告
grand_parent: 报告
redirect_from:
  - /dashboards/reporting-cli/rep-cli-install/
---

# 下载并安装 Reporting CLI 工具

你可以从 npm 软件注册表或 OpenSearch.org [Artifacts](https://opensearch.org/artifacts) 中心下载并安装 Reporting CLI 工具。请参阅以下部分获取说明。

要了解更多关于 npm 软件注册表的信息，请参阅 [npm](https://docs.npmjs.com/about-npm) 文档。

## 从 npm 下载并安装 Reporting CLI

要从 npm 下载并安装 Reporting CLI，请运行以下命令启动安装：

```
npm i @opensearch-project/reporting-cli
```

## 从 OpenSearch.org 下载并安装 Reporting CLI

你可以从 OpenSearch.org [Artifacts](https://artifacts.opensearch.org/reporting-cli/opensearch-reporting-cli-1.0.0.tgz) 中心下载 `opensearch-reporting-cli` 工具。

接下来，运行以下命令安装 .tar 归档文件：

```
npm install -g opensearch-reporting-cli-1.0.0.tgz
```

为了更好地保护工件的安全性，我们建议你通过下载 [Reporting CLI 签名文件](https://artifacts.opensearch.org/reporting-cli/opensearch-reporting-cli-1.0.0.tgz.sig)来验证签名。
{: .important }

要了解更多关于验证签名的信息，请参阅[如何验证可下载工件的签名](https://opensearch.org/verify-signatures.html)。
