---
layout: default
title: 下载并安装报告 CLI 工具
nav_order: 10
parent: 使用 CLI 进行报告
grand_parent: 报告
redirect_from:
  - /reporting/rep-cli-install/
  - /dashboards/reporting-cli/rep-cli-install/
---

# 下载并安装报告 CLI 工具

从 `npm` 软件注册表或从 OpenSearch.org 下载的归档文件安装报告 CLI 工具。报告 CLI 需要 Node.js。

要了解有关 `npm` 软件注册表的更多信息，请参阅 [`npm`](https://docs.npmjs.com/about-npm) 文档。

## 从 npm 安装报告 CLI

要从 `npm` 安装报告 CLI，请运行以下命令:

```bash
npm install -g @opensearch-project/reporting-cli
```
{% include copy.html %}

`-g` 选项全局安装报告 CLI，以便 `opensearch-reporting-cli` 命令在每个目录中都可用。如果您在没有 `-g` 的情况下安装包，请使用 `npx opensearch-reporting-cli` 从安装目录运行命令。

## 从归档文件安装报告 CLI

下载[报告 CLI 归档文件](https://artifacts.opensearch.org/reporting-cli/opensearch-reporting-cli-1.1.0.tgz)，然后通过运行以下命令安装归档文件:

```bash
npm install -g opensearch-reporting-cli-1.1.0.tgz
```
{% include copy.html %}

要确认归档文件由 OpenSearch 项目发布且未被修改，请使用[报告 CLI 签名文件](https://artifacts.opensearch.org/reporting-cli/opensearch-reporting-cli-1.1.0.tgz.sig)验证其签名。
{: .important }

要了解有关验证签名的更多信息，请参阅[如何验证可下载工件的签名](https://opensearch.org/verify-signatures/)。

## 验证安装

要验证安装并列出所有可用选项，请运行以下命令:

```bash
opensearch-reporting-cli -h
```
{% include copy.html %}

## Chromium

报告 CLI 使用 Chromium 渲染报告，`npm` 在安装期间运行 Puppeteer 安装脚本时下载 Chromium。如果您的 `npm` 配置跳过安装脚本，则不会下载 Chromium。

在所有 macOS 计算机上，下载的 Chromium 是 x86-64 二进制文件。在配备 Apple 芯片的 Mac 上，除非安装了 Rosetta 2，否则报告 CLI 会失败并显示错误 `spawn Unknown system error -86`。

要使用不同的 Chromium 或 Chrome 二进制文件，例如 Arm64 版本或包管理器安装的浏览器，请将 `CHROMIUM_PATH` 环境变量设置为浏览器可执行文件的路径:

```bash
export CHROMIUM_PATH=<path-to-chromium-executable>
```
{% include copy.html %}
