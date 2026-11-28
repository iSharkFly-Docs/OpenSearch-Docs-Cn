---
layout: default
title: PHP 客户端
nav_order: 70
---

# PHP 客户端

OpenSearch PHP 客户端提供了一种更安全、更简单的方式来与 OpenSearch 集群交互。与其从浏览器使用 OpenSearch 并可能将数据暴露给公众，不如构建一个 OpenSearch 客户端来负责向集群发送请求。该客户端包含一个 API 库，让你可以在集群上执行不同的操作并返回标准响应体。

本入门指南说明了如何连接到 OpenSearch、索引文档和运行查询。有关客户端源代码，请参阅 [opensearch-php 仓库](https://github.com/opensearch-project/opensearch-php)。

## 设置

要将客户端添加到你的项目中，请使用 [composer](https://getcomposer.org/) 安装它：

```bash
composer require opensearch-project/opensearch-php
```
{% include copy.html %}

要安装客户端的特定主要版本，请运行以下命令：

```bash
composer require opensearch-project/opensearch-php:<version>
```
{% include copy.html %}

然后在代码中引入 composer 的自动加载文件：

```php
require __DIR__ . '/vendor/autoload.php';
```
{% include copy.html %}

## 连接到 OpenSearch

要连接到默认的 OpenSearch 主机，如果你使用安全插件，请创建一个地址为 `https://localhost:9200` 的客户端对象：

```php
$client = (new \OpenSearch\ClientBuilder())
    ->setHosts(['https://localhost:9200'])
    ->setBasicAuthentication('admin', 'admin') // 仅用于测试。不要在代码中存储凭据。
    ->setSSLVerification(false) // 仅用于测试。使用证书进行验证
    ->build();
```
{% include copy.html %} 

## 连接到 Amazon OpenSearch Service

以下示例说明如何连接到 Amazon OpenSearch Service：

```php
$client = (new \OpenSearch\ClientBuilder())
    ->setSigV4Region('us-east-2')

    ->setSigV4Service('es')
    
    // 默认凭据提供者。
    ->setSigV4CredentialProvider(true)
    
    // 使用自定义访问密钥和秘密密钥
    ->setSigV4CredentialProvider([
      'key' => 'awskeyid',
      'secret' => 'awssecretkey',
    ])
    
    ->build();
```
{% include copy.html %} 

## 连接到 Amazon OpenSearch Serverless

以下示例说明如何连接到 Amazon OpenSearch Serverless 服务：

```php
$client = (new \OpenSearch\ClientBuilder())
    ->setSigV4Region('us-east-2')

    ->setSigV4Service('aoss')
    
    // 默认凭据提供者。
    ->setSigV4CredentialProvider(true)
    
    // 使用自定义访问密钥和秘密密钥
    ->setSigV4CredentialProvider([
      'key' => 'awskeyid',
      'secret' => 'awssecretkey',
    ])
    
    ->build();
```
{% include copy.html %} 


## 创建索引

要创建具有自定义设置的 OpenSearch 索引，请使用以下代码：

```php
$indexName = 'test-index-name';

// 创建具有非默认设置的索引。
$client->indices()->create([
    'index' => $indexName,
    'body' => [
        'settings' => [
            'index' => [
                'number_of_shards' => 4
            ]
        ]
    ]
]);
```
{% include copy.html %}

## 索引文档

你可以使用以下代码将文档索引到 OpenSearch：

```php
$client->create([
    'index' => $indexName,
    'id' => 1,
    'body' => [
        'title' => 'Moneyball',
        'director' => 'Bennett Miller',
        'year' => 2011
    ]
]);
```
{% include copy.html %}

## 搜索文档

以下代码使用 `multi_match` 查询在 title 和 director 字段中搜索 "miller"。它会提升 title 字段中出现 "miller" 的文档的相关性：

```php
var_dump(
    $client->search([
        'index' => $indexName,
        'body' => [
            'size' => 5,
            'query' => [
                'multi_match' => [
                    'query' => 'miller',
                    'fields' => ['title^2', 'director']
                ]
            ]
        ]
    ])
);
```
{% include copy.html %}

## 删除文档

你可以使用以下代码删除文档：

```php
$client->delete([
    'index' => $indexName,
    'id' => 1,
]);
```
{% include copy.html %}

## 删除索引

你可以使用以下代码删除索引：

```php
$client->indices()->delete([
    'index' => $indexName
]);
```
{% include copy.html %}

## 示例程序

以下示例程序创建客户端、添加具有非默认设置的索引、插入文档、搜索文档、删除文档，然后删除索引：

```php
<?php

require __DIR__ . '/vendor/autoload.php';

$client = (new \OpenSearch\ClientBuilder())
    ->setHosts(['https://localhost:9200'])
    ->setBasicAuthentication('admin', 'admin') // 仅用于测试。不要在代码中存储凭据。
    ->setSSLVerification(false) // 仅用于测试。使用证书进行验证
    ->build();

$indexName = 'test-index-name';

// 在控制台打印 OpenSearch 版本信息。
var_dump($client->info());

// 创建具有非默认设置的索引。
$client->indices()->create([
    'index' => $indexName,
    'body' => [
        'settings' => [
            'index' => [
                'number_of_shards' => 4
            ]
        ]
    ]
]);

$client->create([
    'index' => $indexName,
    'id' => 1,
    'body' => [
        'title' => 'Moneyball',
        'director' => 'Bennett Miller',
        'year' => 2011
    ]
]);

// 搜索
var_dump(
    $client->search([
        'index' => $indexName,
        'body' => [
            'size' => 5,
            'query' => [
                'multi_match' => [
                    'query' => 'miller',
                    'fields' => ['title^2', 'director']
                ]
            ]
        ]
    ])
);

// 删除单个文档
$client->delete([
    'index' => $indexName,
    'id' => 1,
]);


// 删除索引
$client->indices()->delete([
    'index' => $indexName
]);

?>
```
{% include copy.html %}
