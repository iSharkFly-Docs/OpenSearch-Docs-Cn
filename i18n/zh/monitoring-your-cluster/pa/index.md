---
layout: default
title: 性能分析器
nav_order: 58
has_children: true
redirect_from:
  - /monitoring-plugins/pa/
  - /monitoring-plugins/pa/index/
---

# 性能分析器

性能分析器是一个插件，包含一个代理和 REST API，允许你查询众多集群性能指标，包括这些指标的聚合。

性能分析器插件在 OpenSearch 2.0 及更高版本中默认安装。如果你想使用禁用性能分析器的 OpenSearch 2.0 或更高版本，请参阅[禁用性能分析器](#禁用性能分析器)。
{: .note }

## 先决条件

在将性能分析器与 OpenSearch 一起使用之前，请查看以下先决条件。

### 存储

性能分析器使用 `/dev/shm` 进行临时存储。在集群工作负载较重时，性能分析器可能会使用高达 1 GB 的空间。

但是，Docker 的默认 `/dev/shm` 大小为 64 MB。要更改此值，可以使用 `docker run --shm-size 1gb` 标志或 [Docker Compose 中的类似设置](https://docs.docker.com/compose/compose-file#shm_size)。

如果你没有使用 Docker，可以使用 `df -h` 检查 `/dev/shm` 的大小。默认值应该足够，但如果需要更改其大小，请将以下行添加到 `/etc/fstab`：

```bash
tmpfs /dev/shm tmpfs defaults,noexec,nosuid,size=1G 0 0
```

然后重新挂载文件系统：

```bash
mount -o remount /dev/shm
```

### 安全性

性能分析器支持请求的传输加密。它目前*不*支持请求的客户端或服务器身份验证。要启用传输加密，请编辑 `$OPENSEARCH_HOME` 目录中的 `performance-analyzer.properties`：

```properties
vi $OPENSEARCH_HOME/config/opensearch-performance-analyzer/performance-analyzer.properties
```

更改以下行以配置传输加密。注意 `certificate-file-path` 必须是服务器的证书，而不是根证书颁发机构（CA）。

````properties
https-enabled = true

#Setup the correct path for certificates
certificate-file-path = specify_path

private-key-file-path = specify_path
````

## 安装性能分析器

性能分析器插件包含在 [Docker]({{site.url}}{{site.baseurl}}/opensearch/install/docker/) 和 [tarball]({{site.url}}{{site.baseurl}}/opensearch/install/tar/) 安装中，但你也可以手动安装该插件。

要手动安装性能分析器插件，请从 [Maven](https://search.maven.org/search?q=org.opensearch.plugin) 下载插件，并使用标准[插件安装]({{site.url}}{{site.baseurl}}/opensearch/install/plugins/)流程安装它。性能分析器在集群中的每个节点上运行。

要在 tarball 安装上启动性能分析器根因分析（RCA）代理，请运行以下命令：
      
````bash
OPENSEARCH_HOME=~/opensearch-2.2.1 OPENSEARCH_JAVA_HOME=~/opensearch-2.2.1/jdk OPENSEARCH_PATH_CONF=~/opensearch-2.2.1/bin ./performance-analyzer-agent-cli
````

以下命令启用性能分析器插件。

````bash
curl -XPOST localhost:9200/_plugins/_performanceanalyzer/cluster/config -H 'Content-Type: application/json' -d '{"enabled": true}'
````

## 禁用性能分析器

如果你更喜欢节省内存并在禁用性能分析器插件的情况下运行 OpenSearch 本地实例，请执行以下步骤：

1. 在禁用性能分析器之前，使用以下命令停止任何当前运行的 RCA 代理操作：

  ```bash
  curl -XPOST localhost:9200/_plugins/_performanceanalyzer/rca/cluster/config -H 'Content-Type: application/json' -d '{"enabled": false}'
  ```

2. 通过运行以下命令关闭性能分析器 RCA 代理：

  ```bash
  kill $(ps aux | grep -i 'PerformanceAnalyzerApp' | grep -v grep | awk '{print $2}')
  ```

3. 通过运行以下命令禁用性能分析器插件：

  ```bash
  curl -XPOST localhost:9200/_plugins/_performanceanalyzer/cluster/config -H 'Content-Type: application/json' -d '{"enabled": false}'
  ```

4. 通过运行以下命令卸载性能分析器插件：

  ```bash
  bin/opensearch-plugin remove opensearch-performance-analyzer
  ```

## 配置性能分析器

要配置性能分析器插件，请编辑 `config/opensearch-performance-analyzer/` 目录中的 `performance-analyzer.properties` 配置文件。确保取消注释 `#webservice-bind-host` 行并将其设置为 `0.0.0.0`。你可以参考以下示例配置。

````bash
# ======================== OpenSearch Performance Analyzer plugin config =========================

# 注意：这是 Linux 的示例。如果你在其他操作系统下使用，请相应修改配置。

# WebService 绑定主机；默认为所有接口
webservice-bind-host = 0.0.0.0

# 指标数据位置
metrics-location = /dev/shm/performanceanalyzer/

# 指标数据的指标删除间隔（分钟）。
# 间隔应在 1 到 60 之间。
metrics-deletion-interval = 1

# 如果设置为 true，系统会清理其后面的文件。因此在任何时候，我们应该只期望有 2 个
# metrics-db-file-prefix-path 文件。如果设置为 false，则不会清理任何文件。如果你正在归档
# 文件并且不希望它们被清理，这可能很有用。
cleanup-metrics-db-files = true

# App 公开的 WebService 端口
webservice-listener-port = 9600

# 指标 DB 文件前缀路径位置
metrics-db-file-prefix-path = /tmp/metricsdb_

https-enabled = false

#Setup the correct path for certificates
#certificate-file-path = specify_path

#private-key-file-path = specify_path

# 插件统计元数据文件名，预期与此位置相同
plugin-stats-metadata = plugin-stats-metadata

# 代理统计元数据文件名，预期与此位置相同
agent-stats-metadata = agent-stats-metadata
````
要启动性能分析器 RCA 代理，请运行以下命令：

````bash
OPENSEARCH_HOME=~/opensearch-2.2.1 OPENSEARCH_JAVA_HOME=~/opensearch-2.2.1/jdk OPENSEARCH_PATH_CONF=~/opensearch-2.2.1/bin ./performance-analyzer-agent-cli
````


## 为 RPM/YUM 安装启用性能分析器

如果你从 RPM 发行版安装 OpenSearch，可以使用 `systemctl` 启动和停止性能分析器：

```bash
# 启动 OpenSearch 性能分析器
sudo systemctl start opensearch-performance-analyzer.service
# 停止 OpenSearch 性能分析器
sudo systemctl stop opensearch-performance-analyzer.service
```

## 示例 API 查询和响应

以下是一个性能分析器 API 查询示例。该查询拉取与你的 OpenSearch 集群相关的性能指标：
  
````bash
GET localhost:9600/_plugins/_performanceanalyzer/metrics/units
````

以下是一个示例响应：

````json
{"Disk_Utilization":"%","Cache_Request_Hit":"count", 
"Refresh_Time":"ms","ThreadPool_QueueLatency":"count",
"Merge_Time":"ms","ClusterApplierService_Latency":"ms",
"PublishClusterState_Latency":"ms",
"Cache_Request_Size":"B","LeaderCheck_Failure":"count",
"ThreadPool_QueueSize":"count","Sched_Runtime":"s/ctxswitch","Disk_ServiceRate":"MB/s","Heap_AllocRate":"B/s","Indexing_Pressure_Current_Limits":"B",
"Sched_Waittime":"s/ctxswitch","ShardBulkDocs":"count",
"Thread_Blocked_Time":"s/event","VersionMap_Memory":"B",
"Master_Task_Queue_Time":"ms","IO_TotThroughput":"B/s",
"Indexing_Pressure_Current_Bytes":"B",
"Indexing_Pressure_Last_Successful_Timestamp":"ms",
"Net_PacketRate6":"packets/s","Cache_Query_Hit":"count",
"IO_ReadSyscallRate":"count/s","Net_PacketRate4":"packets/s","Cache_Request_Miss":"count",
"ThreadPool_RejectedReqs":"count","Net_TCP_TxQ":"segments/flow","Master_Task_Run_Time":"ms",
"IO_WriteSyscallRate":"count/s","IO_WriteThroughput":"B/s",
"Refresh_Event":"count","Flush_Time":"ms","Heap_Init":"B",
"Indexing_Pressure_Rejection_Count":"count",
"CPU_Utilization":"cores","Cache_Query_Size":"B",
"Merge_Event":"count","Cache_FieldData_Eviction":"count",
"IO_TotalSyscallRate":"count/s","Net_Throughput":"B/s",
"Paging_RSS":"pages",
"AdmissionControl_ThresholdValue":"count",
"Indexing_Pressure_Average_Window_Throughput":"count/s",
"Cache_MaxSize":"B","IndexWriter_Memory":"B",
"Net_TCP_SSThresh":"B/flow","IO_ReadThroughput":"B/s",
"LeaderCheck_Latency":"ms","FollowerCheck_Failure":"count",
"HTTP_RequestDocs":"count","Net_TCP_Lost":"segments/flow",
"GC_Collection_Event":"count","Sched_CtxRate":"count/s",
"AdmissionControl_RejectionCount":"count","Heap_Max":"B",
"ClusterApplierService_Failure":"count",
"PublishClusterState_Failure":"count",
"Merge_CurrentEvent":"count","Indexing_Buffer":"B",
"Bitset_Memory":"B","Net_PacketDropRate4":"packets/s",
"Heap_Committed":"B","Net_PacketDropRate6":"packets/s",
"Thread_Blocked_Event":"count","GC_Collection_Time":"ms",
"Cache_Query_Miss":"count","Latency":"ms",
"Shard_State":"count","Thread_Waited_Event":"count",
"CB_ConfiguredSize":"B","ThreadPool_QueueCapacity":"count",
"CB_TrippedEvents":"count","Disk_WaitTime":"ms",
"Data_RetryingPendingTasksCount":"count",
"AdmissionControl_CurrentValue":"count",
"Flush_Event":"count","Net_TCP_RxQ":"segments/flow",
"Shard_Size_In_Bytes":"B","Thread_Waited_Time":"s/event",
"HTTP_TotalRequests":"count",
"ThreadPool_ActiveThreads":"count",
"Paging_MinfltRate":"count/s","Net_TCP_SendCWND":"B/flow",
"Cache_Request_Eviction":"count","Segments_Total":"count",
"FollowerCheck_Latency":"ms","Heap_Used":"B",
"Master_ThrottledPendingTasksCount":"count",
"CB_EstimatedSize":"B","Indexing_ThrottleTime":"ms",
"Master_PendingQueueSize":"count",
"Cache_FieldData_Size":"B","Paging_MajfltRate":"count/s",
"ThreadPool_TotalThreads":"count","ShardEvents":"count",
"Net_TCP_NumFlows":"count","Election_Term":"count"}
````

## 根因分析

[根因分析]({{site.url}}{{site.baseurl}}/monitoring-plugins/pa/rca/index/)（RCA）框架使用来自性能分析器的信息，向管理员通知其集群可能遇到的性能和可用性问题的根本原因。

### 启用 RCA 框架

要启用 RCA 框架，请运行以下命令：

```bash
curl -XPOST http://localhost:9200/_plugins/_performanceanalyzer/rca/cluster/config -H 'Content-Type: application/json' -d '{"enabled": true}'
```

如果你遇到 `curl: (52) Empty reply from server` 响应，请运行以下命令来启用 RCA：

```bash
curl -XPOST https://localhost:9200/_plugins/_performanceanalyzer/rca/cluster/config -H 'Content-Type: application/json' -d '{"enabled": true}' -u 'admin:<custom-admin-password>' -k
```

### 示例 API 查询和响应

要请求所有可用的 RCA，请运行以下命令：

````bash
GET localhost:9600/_plugins/_performanceanalyzer/rca
````

要请求特定的 RCA，请运行以下命令：

````bash
GET localhost:9600/_plugins/_performanceanalyzer/rca?name=HighHeapUsageClusterRCA
````

以下是一个示例响应：

```json
{
  "HighHeapUsageClusterRCA": [{
    "RCA_name": "HighHeapUsageClusterRCA",
    "state": "unhealthy",
    "timestamp": 1587426650942,
    "HotClusterSummary": [{
      "number_of_nodes": 2,
      "number_of_unhealthy_nodes": 1,
      "HotNodeSummary": [{
        "host_address": "192.168.144.2",
        "node_id": "JtlEoRowSI6iNpzpjlbp_Q",
        "HotResourceSummary": [{
          "resource_type": "old gen",
          "threshold": 0.65,
          "value": 0.81827232588145373,
          "avg": NaN,
          "max": NaN,
          "min": NaN,
          "unit_type": "heap usage in percentage",
          "time_period_seconds": 600,
          "TopConsumerSummary": [{
              "name": "CACHE_FIELDDATA_SIZE",
              "value": 590702564
            },
            {
              "name": "CACHE_REQUEST_SIZE",
              "value": 28375
            },
            {
              "name": "CACHE_QUERY_SIZE",
              "value": 12687
            }
          ],
        }]
      }]
    }]
  }]
}
```


### 相关链接

有关使用性能分析器和 RCA 的更多文档可以在以下链接找到：

- [性能分析器 API]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/pa/api/)
- [根因分析]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/pa/rca/index/)
- [根因分析]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/pa/rca/api/)
- [RFC：根因分析](https://github.com/opensearch-project/performance-analyzer-rca/blob/main/docs/rfc-rca.pdf)
