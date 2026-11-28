---
layout: default
title: 节点信息
parent: 节点 API
nav_order: 10
---

# 节点信息
**1.0 版本引入**
{: .label .label-purple }

节点信息 API 表示有关集群节点的大部分静态信息，包括但不限于：

- 主机系统信息
- JVM
- 处理器类型
- 节点设置
- 线程池设置
- 已安装插件

## 示例

要获取集群中所有节点的信息，请使用以下查询：

```json
GET /_nodes
```
{% include copy-curl.html %}

要仅获取集群管理器节点的线程池信息，请使用以下查询：

```json
GET /_nodes/master:true/thread_pool
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```bash
GET /_nodes
GET /_nodes/<nodeId>
GET /_nodes/<metrics>
GET /_nodes/<nodeId>/<metrics>
# 或完整路径等效形式
GET /_nodes/<nodeId>/info/<metrics>
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 类型 | 描述
:--- |:-------| :---
nodeId | 字符串 | 用于过滤结果的 nodeId 的逗号分隔列表。支持[节点过滤器]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/index/#节点过滤器)。默认为 `_all`。
metrics | 字符串 | 将包含在响应中的指标组的逗号分隔列表。例如，`jvm,thread_pool`。默认为所有指标。

下表列出了所有可用的指标组。

指标 | 描述
:--- |:----
settings | 节点的设置。这是默认设置、来自[配置文件]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/#configuration-file)的自定义设置以及动态[更新设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/#updating-cluster-settings-using-the-api)的组合。
os | 有关主机操作系统的静态信息，包括版本、处理器架构以及可用/分配的处理器。
process | 包含进程 ID。
jvm | 有关正在运行的 JVM 的详细静态信息，包括参数。
thread_pool | 所有单独线程池的配置选项。
transport | 有关传输层的大部分静态信息。
http | 有关 HTTP 层的大部分静态信息。
plugins | 有关已安装插件和模块的信息。
ingest | 有关摄取管道和可用摄取处理器的信息。
aggregations | 有关可用[聚合]({{site.url}}{{site.baseurl}}/opensearch/aggregations)的信息。
indices | 在节点级别配置的静态索引设置。

## 查询参数

你可以在请求中包含以下查询参数。所有查询参数都是可选的。

参数 | 类型 | 描述
:--- |:-------| :---
flat_settings| 布尔值 | 指定是否以平面格式返回响应的 `settings` 对象。默认为 `false`。
timeout | 时间 | 设置节点响应的时间限制。默认值为 `30s`。

#### 示例请求

以下查询从集群管理器节点请求 `process` 和 `transport` 指标：

```json
GET /_nodes/cluster_manager:true/process,transport
```
{% include copy-curl.html %}

#### 示例响应

响应包含 `<metrics>` 请求参数中指定的指标组（在本例中为 `process` 和 `transport`）：

```json
{
  "_nodes": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "cluster_name": "opensearch",
  "nodes": {
    "VC0d4RgbTM6kLDwuud2XZQ": {
      "name": "node-m1-23",
      "transport_address": "127.0.0.1:9300",
      "host": "127.0.0.1",
      "ip": "127.0.0.1",
      "version": "1.3.1",
      "build_type": "tar",
      "build_hash": "c4c0672877bf0f787ca857c7c37b775967f93d81",
      "roles": [
        "data",
        "ingest",
        "master",
        "remote_cluster_client"
      ],
      "attributes": {
        "shard_indexing_pressure_enabled": "true"
      },
      "process" : {
        "refresh_interval_in_millis": 1000,
        "id": 44584,
        "mlockall": false
      },
      "transport": {
        "bound_address": [
          "[::1]:9300",
          "127.0.0.1:9300"
        ],
        "publish_address": "127.0.0.1:9300",
        "profiles": { }
      }
    }
  }
}
```

## 响应字段

响应包含与 `<nodeId>` 请求参数匹配的每个节点的基本节点标识和构建信息。下表列出了响应字段。

字段 | 描述
:--- |:----
name | 节点的名称。
transport_address | 节点的传输地址。
host | 节点的主机地址。
ip | 节点的主机 IP 地址。
version | 节点的 OpenSearch 版本。
build_type | 节点的构建类型，如 `rpm`、`docker`、`tar` 等。
build_hash | 构建的 git 提交哈希。
total_indexing_buffer | 用于保存新索引文档的最大堆大小（以字节为单位）。一旦超过此堆大小，文档将写入磁盘。
roles | 节点角色列表。
attributes | 节点的属性。
os | 有关操作系统的信息，包括名称、版本、架构、刷新间隔以及可用和分配的处理器数量。
process | 有关当前运行进程的信息，包括 PID、刷新间隔和 `mlockall`，它指定进程地址空间是否已成功锁定在内存中。
jvm | 有关 JVM 的信息，包括 PID、版本、内存信息、垃圾收集器信息和参数。
thread_pool | 有关线程池的信息。
transport | 有关传输地址的信息，包括绑定地址、发布地址和配置文件。
http | 有关 HTTP 地址的信息，包括绑定地址、发布地址和最大内容长度（以字节为单位）。
plugins | 有关已安装插件的信息，包括名称、版本、OpenSearch 版本、Java 版本、描述、类名、自定义文件夹名、扩展插件列表和 `has_native_controller`，它指定插件是否有原生控制器进程。
modules | 有关模块的信息，包括名称、版本、OpenSearch 版本、Java 版本、描述、类名、自定义文件夹名、扩展插件列表和 `has_native_controller`，它指定插件是否有原生控制器进程。模块与插件不同，因为模块自动加载到 OpenSearch 中，而插件必须手动安装。
ingest | 有关摄取管道和处理器的信息。
aggregations | 有关可用聚合类型的信息。


## 所需权限

如果你使用安全插件，请确保你拥有适当的权限：`cluster:monitor/nodes/info`。
