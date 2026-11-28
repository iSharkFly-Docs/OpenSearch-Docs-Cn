---
layout: default
title: 将事件发送到 OpenSearch
parent: Logstash
nav_order: 220
redirect_from:
 - /clients/logstash/ship-to-opensearch/
---

# 将事件发送到 OpenSearch

你可以将 Logstash 事件发送到 OpenSearch 集群，然后使用 OpenSearch Dashboards 可视化你的事件。

确保你已安装 [Logstash]({{site.url}}{{site.baseurl}}/tools/logstash/index#install-logstash)、[OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/) 和 [OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/index/)。
{: .note }

## OpenSearch 输出插件

要运行 OpenSearch 输出插件，请在 `pipeline.conf` 文件中添加以下配置：

```yml
output {
  opensearch {
    hosts       => "https://localhost:9200"
    user        => "admin"
    password    => "admin"
    index       => "logstash-logs-%{+YYYY.MM.dd}"
    ssl_certificate_verification => false
  }
}
```


## 示例演练

1.  打开 `config/pipeline.conf` 文件并添加以下配置：

    ```yml
    input {
      stdin {
        codec => json
      }
    }

    output {
      opensearch {
        hosts       => "https://localhost:9200"
        user        => "admin"
        password    => "admin"
        index       => "logstash-logs-%{+YYYY.MM.dd}"
        ssl_certificate_verification => false
      }
    }
    ```

    此 Logstash 管道通过终端接受 JSON 输入并将事件发送到本地运行的 OpenSearch 集群。Logstash 使用 `logstash-logs-%{+YYYY.MM.dd}` 命名约定将事件写入索引。

2. 启动 Logstash：

    ```bash
    $ bin/logstash -f config/pipeline.conf --config.reload.automatic
    ```

    `config/pipeline.conf` 是 `pipeline.conf` 文件的相对路径。你也可以使用绝对路径。

3. 在终端中添加一个 JSON 对象：

    ```json
    { "amount": 10, "quantity": 2}
    ```

4. 启动 OpenSearch Dashboards 并选择 **Dev Tools**：

    ```json
    GET _cat/indices?v

    health | status | index | uuid | pri | rep | docs.count | docs.deleted | store.size | pri.store.size
    green | open | logstash-logs-2021.07.01 | iuh648LYSnmQrkGf70pplA | 1 | 1 | 1 | 0 | 10.3kb | 5.1kb
    ```

## 在输出插件中添加不同的认证机制

## 使用 auth_type 支持不同的认证机制

除了现有的认证机制，如果我们想添加新的认证，我们将通过使用 auth_type 在配置中添加它们

基本认证的示例配置：

```yml
output {    
    opensearch {        
          hosts  => ["https://hostname:port"]     
          auth_type => {            
              type => 'basic'           
              user => 'admin'           
              password => 'admin'           
          }             
          index => "logstash-logs-%{+YYYY.MM.dd}"       
   }            
}               
```
### auth_type 内的参数

- type（字符串）- 我们应该指定认证类型
- 我们应该添加该认证所需的凭据，如 'basic' 认证的 'user' 和 'password'
- 我们还应该添加该认证机制所需的其他参数，如我们为 'aws_iam' 认证添加的 'region'

## AWS IAM 认证配置

要使用 aws_iam 认证运行 Logstash 输出 OpenSearch 插件，只需按照以下文档添加配置。

示例配置：

```yml
output {        
   opensearch {     
          hosts => ["https://hostname:port"]              
          auth_type => {    
              type => 'aws_iam'     
              aws_access_key_id => 'ACCESS_KEY'     
              aws_secret_access_key => 'SECRET_KEY'     
              region => 'us-west-2'    
              service_name => 'es'     
          }         
          index  => "logstash-logs-%{+YYYY.MM.dd}"      
   }            
}
```

### 必需参数

- hosts（字符串数组）- AmazonOpensearchService 域端点：端口号
- auth_type（Json 对象）- 包含认证所需的其他参数
    - type（字符串）- "aws_iam"
    - aws_access_key_id（字符串）- AWS 访问密钥
    - aws_secret_access_key（字符串）- AWS 秘密访问密钥
    - region（字符串，:default => "us-east-1"）- 域所在的区域
    - 如果我们想传递其他可选参数如 profile、session_token 等，它们需要添加在 auth_type 中
- port（字符串）- AmazonOpensearchService 在端口 443 上监听 HTTPS
- protocol（字符串）- 连接到 AmazonOpensearchService 使用的协议是 'https'

### 可选参数
- 凭据解析逻辑可以描述如下：
    - 用户在配置中传递 aws_access_key_id 和 aws_secret_access_key
    - 环境变量 - AWS_ACCESS_KEY_ID 和 AWS_SECRET_ACCESS_KEY（推荐，因为它们被所有 AWS SDK 和 CLI 识别，除了 .NET），或 AWS_ACCESS_KEY 和 AWS_SECRET_KEY（仅被 Java SDK 识别）
    - 默认位置（~/.aws/credentials）的凭据配置文件，由所有 AWS SDK 和 AWS CLI 共享
    - 通过 Amazon EC2 元数据服务交付的实例配置文件凭据
- template（路径）- 你可以在这里设置你自己模板的路径。如果未指定模板，插件使用默认模板。
- template_name（字符串，默认 => "logstash"）- 定义模板在 Opensearch 内部的命名方式
- service_name（字符串，默认 => "es"）- 定义用于 `aws_iam` 认证的服务名称。
- legacy_template（布尔值，默认 => true）- 选择 OpenSearch 模板 API。当为 `true` 时，通过 _template API 使用旧模板。当为 `false` 时，通过 _index_template API 使用可组合模板。
- default_server_major_version（数字）- 当无法从 OpenSearch 根 URL 获取时使用的 OpenSearch 服务器主版本。如果未设置，当无法获取版本时，插件会抛出异常。

## 数据流

OpenSearch 输出插件可以在 OpenSearch 中存储时间序列数据集（如日志、事件和指标）和非时间序列数据。
建议使用数据流将时间序列数据集（如日志、指标和事件）索引到 OpenSearch 中。

要了解更多关于数据流的信息，请参阅此[文档](https://opensearch.org/docs/latest/opensearch/data-streams/)。

我们可以通过 logstash 将数据摄取到数据流中。我们需要创建数据流并在输出配置中指定数据流的名称和 `create` 的 `op_type`。示例配置如下所示：

```yml
output {    
    opensearch {        
          hosts  => ["https://hostname:port"]     
          auth_type => {            
              type => 'basic'           
              user => 'admin'           
              password => 'admin'           
          }
          index => "my-data-stream"
          action => "create"
   }            
}               
```
