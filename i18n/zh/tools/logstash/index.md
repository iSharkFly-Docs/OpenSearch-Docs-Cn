---
layout: default
title: Logstash
nav_order: 150
has_children: true
has_toc: true
redirect_from:
  - /clients/logstash/
  - /clients/logstash/index/
---

# Logstash

Logstash 是一个实时事件处理引擎。它是 OpenSearch 技术栈的一部分，该技术栈包括 OpenSearch、Beats 和 OpenSearch Dashboards。

你可以从许多不同的来源向 Logstash 发送事件。Logstash 处理事件并将其发送到一个或多个目标。例如，你可以将 Web 服务器的访问日志发送到 Logstash。Logstash 从每个日志中提取有用信息并将其发送到目标，如 OpenSearch。

向 Logstash 发送事件可以让你将事件处理与应用程序解耦。你的应用程序只需要向 Logstash 发送事件，而不需要知道事件之后会发生什么。

开源社区最初构建 Logstash 是为了处理日志数据，但现在你可以处理任何类型的事件，包括 XML 或 JSON 格式的事件。

## 管道结构

Logstash 的工作方式是你配置一个具有三个阶段的管道——输入、过滤器和输出。

每个阶段使用一个或多个插件。Logstash 有超过 200 个内置插件，所以你很可能找到你需要的。除了内置插件，你还可以使用社区的插件，甚至编写自己的插件。

管道的结构如下：

```yml
input {
  input_plugin => {}
}

filter {
  filter_plugin => {}
}

output {
  output_plugin => {}
}
```

其中：

* `input` 同时从多个来源接收事件，如日志。Logstash 支持多种输入插件，包括 TCP/UDP、文件、syslog、Microsoft Windows EventLogs、stdin、HTTP 等。你还可以使用名为 Beats 的开源输入工具集合来收集事件。输入插件将事件发送到过滤器。
* `filter` 以某种方式解析和丰富事件。Logstash 拥有大量修改事件并将其传递给输出的过滤器插件。例如，`grok` 过滤器将非结构化事件解析为字段，`mutate` 过滤器更改字段。过滤器按顺序执行。
* `output` 将过滤后的事件发送到一个或多个目标。Logstash 支持多种输出插件，目标包括 OpenSearch、TCP/UDP、电子邮件、文件、stdout、HTTP、Nagios 等。

输入和输出阶段都支持编解码器，用于在事件进入或离开管道时处理它们。
一些流行的编解码器是 `json` 和 `multiline`。`json` 编解码器处理 JSON 格式的数据，`multiline` 编解码器将多行事件合并为单行。

你还可以在管道配置中编写条件语句，以便在满足某些条件时执行某些操作。

## 安装 Logstash

要在 OpenSearch 上安装 Logstash，首先在集群上安装 Logstash，然后安装 OpenSearch Logstash 插件，如以下步骤所述。

### Tarball

确保已安装 [Java Development Kit (JDK)](https://www.oracle.com/java/technologies/javase-downloads.html) 版本 8 或 11。

1. 从 [Logstash 下载](https://www.elastic.co/downloads/logstash) 下载 Logstash tarball。

2. 在终端中导航到下载的文件夹并解压文件。确保你的 Logstash 版本和平台与下载的匹配：

     ```bash
     tar -zxvf logstash-8.8.2-linux-x86_64.tar.gz
     ```

3. 导航到 `logstash-8.8.2` 目录。

4. 使用以下命令安装插件：

     ```bash
     bin/logstash-plugin install logstash-output-opensearch
     ```
  
   你应该收到以下输出：

     ```
     Validating logstash-output-opensearch
     Resolving mixin dependencies
     Updating mixin dependencies logstash-mixin-ecs_compatibility_support
     Bundler attempted to update logstash-mixin-ecs_compatibility_support but its version stayed the same
     Installing logstash-output-opensearch
     Installation successful
     ```

你可以将管道配置添加到 `config` 目录。Logstash 在 `data` 目录中保存来自插件的任何数据。`bin` 目录包含用于启动 Logstash 和管理插件的二进制文件。

### Docker

1. 按照 [Logstash 下载](https://www.elastic.co/downloads/logstash) 中所述拉取最新的 Logstash 镜像。

    ```
    docker pull docker.elastic.co/logstash/logstash:8.8.2
    ```

1. 创建 Docker 网络：

    ```
    docker network create test
    ```

1. 使用此网络启动 OpenSearch：

    ```
    docker run -p 9200:9200 -p 9600:9600 --name opensearch --net test -e "discovery.type=single-node" opensearchproject/opensearch:1.2.0
    ```

1. 启动 Logstash：

    ```
    docker run -it --rm --name logstash --net test opensearchproject/logstash-oss-with-opensearch-output-plugin:7.16.2 -e 'input { stdin { } } output {
      opensearch {
        hosts => ["https://opensearch:9200"]
        index => "opensearch-logstash-docker-%{+YYYY.MM.dd}"
        user => "admin"
        password => "admin"
        ssl => true
        ssl_certificate_verification => false
      }
    }'
    ```

## 从终端处理文本

你可以定义一个在 `stdin` 上监听事件并在 `stdout` 上输出事件的管道。`stdin` 和 `stdout` 指的是你运行 Logstash 的终端。

要在终端中输入一些文本并在输出中查看事件数据：

1. 使用 `-e` 参数直接将管道配置传递给 Logstash 二进制文件。在这种情况下，`stdin` 是输入插件，`stdout` 是输出插件：

    ```bash
    bin/logstash -e "input { stdin { } } output { stdout { } }"
    ```
    添加 `—debug` 标志以查看更详细的输出。

2. 在终端中输入 "hello world"。Logstash 处理文本并将其输出回终端：

    ```yml
    {
     "message" => "hello world",
     "host" => "a483e711a548.ant.amazon.com",
     "@timestamp" => 2021-05-30T05:15:56.816Z,
     "@version" => "1"
    }
    ```

    `message` 字段包含你的原始输入。`host` 字段是一个 IP 地址，当你不在本地运行 Logstash 时。`@timestamp` 显示事件处理的日期和时间。Logstash 使用 `@version` 字段进行内部处理。

3. 按 `Ctrl + C` 关闭 Logstash。

### 故障排除

如果你已经有一个 Logstash 进程在运行，你会收到一个错误。要解决此问题：

1. 从 `data` 目录删除 `.lock` 文件：

    ```bash
    cd data
    rm -rf .lock
    ```

2. 重新启动 Logstash。

## 处理 JSON 或 HTTP 输入并输出到文件

要定义处理 JSON 请求的管道：

1. 在你喜欢的任何文本编辑器中打开 `config/pipeline.conf` 文件。你可以使用任何扩展名创建管道配置文件，`.conf` 扩展名是 Logstash 的惯例。添加 `json` 编解码器以接受 JSON 作为输入，添加 `file` 插件将处理后的事件输出到 `.txt` 文件：

    ```yml
    input {
      stdin {
        codec => json
      }
    }
    output {
      file {
        path => "output.txt"
      }
    }
    ```

    要从文件处理输入，将输入文件添加到 `events-data` 目录，然后将其路径传递给输入的 `file` 插件：

    ```yml
    input {
      file {
        path => "events-data/input_data.log"
      }
    }
    ```

2. 启动 Logstash：

    ```bash
    $ bin/logstash -f config/pipeline.conf
    ```

    `config/pipeline.conf` 是 `pipeline.conf` 文件的相对路径。你也可以使用绝对路径。

3. 在终端中添加一个 JSON 对象：

    ```json
    { "amount": 10, "quantity": 2}
    ```

    管道只处理单行输入。如果你粘贴跨越多行的 JSON，你会收到一个错误。

4. 检查 JSON 对象的字段是否已添加到 `output.txt` 文件：

    ```json
    $ cat output.txt

    {
      "@version": "1",
      "@timestamp": "2021-05-30T05:52:52.421Z",
      "host": "a483e711a548.ant.amazon.com",
      "amount": 10,
      "quantity": 2
    }
    ```

    如果你输入一些无效的 JSON 作为输入，你会看到一个 JSON 解析错误。Logstash 不会丢弃无效的 JSON，因为你可能仍然想对它做些什么。例如，你可以触发电子邮件或向 Slack 频道发送通知。

要定义处理 HTTP 请求的管道：

1. 使用 `http` 插件通过 HTTP 向 Logstash 发送事件：

    ```yml
    input {
      http {
        host => "127.0.0.1"
        port => 8080
      }
    }

    output {
      file {
        path => "output.txt"
      }
    }
    ```

    如果你不指定任何选项，`http` 插件绑定到 `localhost` 并监听端口 8080。

2. 启动 Logstash：

    ```bash
    $ bin/logstash -f config/pipeline.conf
    ```

3. 使用 Postman 发送 HTTP 请求。将 `Content-Type` 设置为值为 `application/json` 的 HTTP 头：

    ```json
    PUT 127.0.0.1:8080

    {
      "amount": 10,
      "quantity": 2
    }
    ```

    或者，你可以使用 `curl` 命令：

    ```bash
    curl -XPUT -H "Content-Type: application/json" -d ' {"amount": 7, "quantity": 3 }' http://localhost:8080 (http://localhost:8080/)
    ```

    尽管我们没有在输入中添加 `json` 插件，管道配置仍然有效，因为 HTTP 插件会根据 `Content-Type` 头自动应用适当的编解码器。
    如果你指定值为 `applications/json`，Logstash 将请求体解析为 JSON。

    `headers` 字段包含 Logstash 接收的 HTTP 头：

    ```json
    {
      "host": "127.0.0.1",
      "quantity": "3",
      "amount": 10,
      "@timestamp": "2021-05-30T06:05:48.135Z",
      "headers": {
        "http_version": "HTTP/1.1",
        "request_method": "PUT",
        "http_user_agent": "PostmanRuntime/7.26.8",
        "connection": "keep-alive",
        "postman_token": "c6cd29cf-1b37-4420-8db3-9faec66b9e7e",
        "http_host": "127.0.0.1:8080",
        "cache_control": "no-cache",
        "request_path": "/",
        "content_type": "application/json",
        "http_accept": "*/*",
        "content_length": "41",
        "accept_encoding": "gzip, deflate, br"
      },
    "@version": "1"
    }
    ```


## 自动重新加载管道配置

你可以配置 Logstash 检测管道配置文件或输入日志文件的任何更改，并自动重新加载配置。

`stdin` 插件不支持自动重新加载。
{: .note }

1. 在输入插件中添加名为 `start_position` 且值为 `beginning` 的选项：

    ```yml
    input {
      file {
        path => "/Users/<user>/Desktop/logstash7-12.1/events-data/input_file.log"
        start_position => "beginning"
      }
    }
    ```

    Logstash 只处理添加到输入文件的任何新事件，并忽略它已经处理过的事件，以避免在重新启动时多次处理同一事件。

    Logstash 将其进度记录在称为 `sinceDB` 文件的文件中。Logstash 为它监视更改的每个文件创建一个 `sinceDB` 文件。

2. 打开 `sinceDB` 文件检查输入文件处理了多少：

    ```bash
    cd data/plugins/inputs/file/
    ls -al

    -rw-r--r--  1 user  staff   0 Jun 13 10:50 .sincedb_9e484f2a9e6c0d1bdfe6f23ac107ffc5

    cat .sincedb_9e484f2a9e6c0d1bdfe6f23ac107ffc5

    51575938 1 4 7727
    ```

    `sinceDB` 文件中的最后一个数字（7727）是最后一个已知处理事件的字节偏移量。

5. 要从头开始处理输入文件，删除 `sinceDB` 文件：

    ```yml
    rm .sincedb_*
    ```

2. 使用 `—-config.reload.automatic` 参数启动 Logstash：

    ```bash
    bin/logstash -f config/pipeline.conf --config.reload.automatic
    ```

    `reload` 选项只有在管道配置文件末尾添加新行时才会重新加载。

    示例输出：

    ```yml
    {
       "message" => "216.243.171.38 - - [20/Sep/2017:19:11:52 +0200] \"GET /products/view/123 HTTP/1.1\" 200 12798 \"https://codingexplained.com/products\" \"Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)\"",
       "@version" => "1",
          "host" => "a483e711a548.ant.amazon.com",
          "path" => "/Users/kumarjao/Desktop/odfe1/logstash-7.12.1/events-data/input_file.log",
       "@timestamp" => 2021-06-13T18:03:30.423Z
    }
    {
       "message" => "91.59.108.75 - - [20/Sep/2017:20:11:43 +0200] \"GET /js/main.js HTTP/1.1\" 200 588 \"https://codingexplained.com/products/view/863\" \"Mozilla/5.0 (Windows NT 6.1; WOW64; rv:45.0) Gecko/20100101 Firefox/45.0\"",
      "@version" => "1",
          "host" => "a483e711a548.ant.amazon.com",
          "path" => "/Users/kumarjao/Desktop/odfe1/logstash-7.12.1/events-data/input_file.log",
    "@timestamp" => 2021-06-13T18:03:30.424Z
    }
    ```

7. 向输入文件添加新行。
    - Logstash 立即检测到更改并将新行作为事件处理。

8. 对 `pipeline.conf` 文件进行更改。
    - Logstash 立即检测到更改并重新加载修改后的管道。
