---
layout: default
title: 指标参考
parent: 性能分析器
nav_order: 3
redirect_from:
  - /monitoring-plugins/pa/reference/
---

# 指标参考

性能分析器提供了许多指标来帮助你评估性能。下表描述了可用的指标，按与该指标最相关的维度分组。所有指标都支持 `avg`、`sum`、`min` 和 `max` 聚合，尽管对于某些指标，无论聚合类型如何，测量值都是相同的。

有关每个维度的信息，请参阅本主题后面的[维度参考](#维度参考)。

此列表很长。我们建议使用 Ctrl/Cmd + F 来查找你需要的内容。
{: .tip }

## 相关维度：`ShardID`、`IndexName`、`Operation`、`ShardRole`

<table>
 <thead style="text-align: left">
    <tr>
      <th>指标</th>
      <th>描述</th>
    </tr>
 </thead>
  <tbody>
    <tr>
      <td>CPU_Utilization
      </td>
      <td>CPU 使用率。过去五秒内关联线程使用的 CPU 时间（以毫秒为单位），除以 5000 毫秒。
      </td>
    </tr>
    <tr>
      <td>Paging_MajfltRate
      </td>
      <td>过去五秒内每秒的主要故障数。主要故障需要进程从磁盘加载内存页面。
      </td>
    </tr>
    <tr>
      <td>Paging_MinfltRate
      </td>
      <td>过去五秒内每秒的次要故障数。次要故障不需要进程从磁盘加载内存页面。
      </td>
    </tr>
    <tr>
      <td>Paging_RSS
      </td>
      <td>进程在实际内存中的页面数——计入文本、数据或堆栈空间的页面。此数字不包括尚未按需加载或已换出的页面。
      </td>
    </tr>
    <tr>
      <td>Sched_Runtime
      </td>
      <td>每次上下文切换在 CPU 上执行所花费的时间（秒）。
      </td>
    </tr>
    <tr>
      <td>Sched_Waittime
      </td>
      <td>每次上下文切换在运行队列上等待所花费的时间（秒）。
      </td>
    </tr>
    <tr>
      <td>Sched_CtxRate
      </td>
      <td>过去五秒内每秒在 CPU 上运行的次数。
      </td>
    </tr>
    <tr>
      <td>Heap_AllocRate
      </td>
      <td>过去 5 秒内每秒分配的堆内存的近似值（以字节为单位）。
      </td>
    </tr>
    <tr>
      <td>IO_ReadThroughput
      </td>
      <td>过去五秒内每秒读取的字节数。
      </td>
    </tr>
    <tr>
      <td>IO_WriteThroughput
      </td>
      <td>过去五秒内每秒写入的字节数。
      </td>
    </tr>
    <tr>
      <td>IO_TotThroughput
      </td>
      <td>过去五秒内每秒读取或写入的字节数。
      </td>
    </tr>
    <tr>
      <td>IO_ReadSyscallRate
      </td>
      <td>过去五秒内每秒的读取系统调用次数。
      </td>
    </tr>
    <tr>
      <td>IO_WriteSyscallRate
      </td>
      <td>过去五秒内每秒的写入系统调用次数。
      </td>
    </tr>
    <tr>
      <td>IO_TotalSyscallRate
      </td>
      <td>过去五秒内每秒的读取和写入系统调用次数。
      </td>
    </tr>
    <tr>
      <td>Thread_Blocked_Time
      </td>
      <td>关联线程被阻止进入或重新进入监视器的平均时间（以秒为单位）。
      </td>
    </tr>
    <tr>
      <td>Thread_Blocked_Event
      </td>
      <td>关联线程被阻止进入或重新进入监视器的总次数（即线程处于 `blocked` 状态的次数）。
      </td>
    </tr>
    <tr>
      <td>Thread_Waited_Time
      </td>
      <td>关联线程等待进入或重新进入监视器的平均时间（以秒为单位）（即线程处于 `WAITING` 或 `TIMED_WAITING` 状态的时间量）。
      </td>
    </tr>
    <tr>
      <td>Thread_Waited_Event
      </td>
      <td>关联线程等待进入或重新进入监视器的总次数（即线程处于 <code>WAITING</code> 或 <code>TIMED_WAITING</code> 状态的次数）。
      </td>
    </tr>
    <tr>
      <td>ShardEvents
      </td>
      <td>过去五秒内在分片上执行的事件总数。
      </td>
    </tr>
    <tr>
      <td>ShardBulkDocs
      </td>
      <td>过去五秒内索引的文档总数。
      </td>
    </tr> 
  </tbody>
</table>

## 相关维度：`ShardID`、`IndexName`

<table>
  <thead style="text-align: left">
    <tr>
      <th>指标</th>
      <th>描述</th>
    </tr>
  </thead>
  <tbody>
  <tr>
      <td>Indexing_ThrottleTime
      </td>
      <td>过去五秒内索引处于合并节流控制下的时间（毫秒）。
      </td>
    </tr>
    <tr>
      <td>Cache_Query_Hit
      </td>
      <td>过去五秒内在查询缓存中成功查找的次数。
      </td>
    </tr>
    <tr>
      <td>Cache_Query_Miss
      </td>
      <td>过去五秒内在查询缓存中未能检索 `DocIdSet` 的查找次数。`DocIdSet` 是 Lucene 中的一组文档 ID。
      </td>
    </tr>
    <tr>
      <td>Cache_Query_Size
      </td>
      <td>查询缓存内存大小（以字节为单位）。
      </td>
    </tr>
    <tr>
      <td>Cache_FieldData_Eviction
      </td>
      <td>过去五秒内 OpenSearch 从 fielddata 堆空间中逐出数据的次数（当堆空间已满时发生）。
      </td>
    </tr>
    <tr>
      <td>Cache_FieldData_Size
      </td>
      <td>Fielddata 内存大小（以字节为单位）。
      </td>
    </tr>
    <tr>
      <td>Cache_Request_Hit
      </td>
      <td>过去五秒内在分片请求缓存中成功查找的次数。
      </td>
    </tr>
    <tr>
      <td>Cache_Request_Miss
      </td>
      <td>过去五秒内在请求缓存中未能检索搜索请求结果的查找次数。
      </td>
    </tr>
    <tr>
      <td>Cache_Request_Eviction
      </td>
      <td>过去五秒内 OpenSearch 从分片请求缓存中逐出数据的次数（当请求缓存已满时发生）。
      </td>
    </tr>
    <tr>
      <td>Cache_Request_Size
      </td>
      <td>分片请求缓存内存大小（以字节为单位）。
      </td>
    </tr>
  </tbody>
</table>

## 相关维度：`ShardID`、`IndexName`、`IndexingStage`

<table>
  <thead style="text-align: left">
   <tr>
    <th>指标</th>
    <th>描述</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Indexing_Pressure_Current_Limits
      </td>
      <td>在特定索引阶段（协调、主分片或副本）可供索引分片使用的总堆大小（以字节为单位）。
      </td>
    </tr>
    <tr>
      <td>Indexing_Pressure_Current_Bytes
      </td>
      <td>在特定索引阶段（协调、主分片或副本）索引分片占用的总堆大小（以字节为单位）。
      </td>
    </tr>
    <tr>
      <td>Indexing_Pressure_Last_Successful_Timestamp
      </td>
      <td>在特定索引阶段（协调、主分片或副本）索引分片成功请求的时间戳。
      </td>
    </tr>
    <tr>
      <td>Indexing_Pressure_Rejection_Count
      </td>
      <td>OpenSearch 在特定索引阶段（协调、主分片或副本）为索引分片执行的拒绝总数。
      </td>
    </tr>
    <tr>
      <td>Indexing_Pressure_Average_Window_Throughput
      </td>
      <td>在特定索引阶段（协调、主分片或副本）最近 n 个请求的平均吞吐量（n 的值由 `shard_indexing_pressure.secondary_parameter.throughput.request_size_window` 设置确定）。
      </td>
    </tr>
   </tbody>
 </table>

## 相关维度：`Operation`、`Exception`、`Indices`、`HTTPRespCode`、`ShardID`、`IndexName`、`ShardRole`

 <table>
  <thead style="text-align: left">
    <tr>
     <th>指标</th>
     <th>描述</th>
    </tr>
   </thead>
   <tbody>
    <tr>
     <td>Latency
      </td>
      <td>请求的延迟（毫秒）。
      </td>
    </tr>
   </tbody>
 </table>

## 相关维度：`MemType`

 <table>
   <thead style="text-align: left">
    <tr>
      <th>指标</th>
      <th>描述</th>
    </tr>
   </thead>
   <tbody>  
    <tr>
      <td>GC_Collection_Event
      </td>
      <td>过去五秒内发生的垃圾回收次数。
      </td>
    </tr>
    <tr>
      <td>GC_Collection_Time
      </td>
      <td>过去五秒内发生的所有垃圾回收的近似累计时间（毫秒）。
      </td>
    </tr>
    <tr>
      <td>Heap_Committed
      </td>
      <td>提交给 JVM 使用的内存量（字节）。
      </td>
    </tr>
    <tr>
      <td>Heap_Init
      </td>
      <td>JVM 最初从操作系统请求用于内存管理的内存量（字节）。
      </td>
    </tr>
    <tr>
      <td>Heap_Max
      </td>
      <td>可用于内存管理的最大内存量（字节）。
      </td>
    </tr>
    <tr>
      <td>Heap_Used
      </td>
      <td>已使用的内存量（以字节为单位）。
      </td>
    </tr>
   </tbody>
  </table>

## 相关维度：`DiskName`

 <table>
   <thead style="text-align: left">
    <tr>
      <th>指标</th>
      <th>描述</th>
    </tr>
   </thead>
   <tbody>  
    <tr>
      <td>Disk_Utilization
      </td>
      <td>磁盘利用率：过去五秒内 OpenSearch 进程读写所花费的磁盘时间百分比。
      </td>
    </tr>
    <tr>
      <td>Disk_WaitTime
      </td>
      <td>过去五秒内读写操作的平均持续时间（毫秒）。
      </td>
    </tr>
    <tr>
      <td>Disk_ServiceRate
      </td>
      <td>服务速率：过去五秒内每秒读取或写入的 MB 数。此指标假设每个磁盘扇区存储 512 字节。
      </td>
    </tr>
  </tbody>
</table>

## 相关维度：`DestAddr`

 <table>
  <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
     <td>Net_TCP_NumFlows
     </td>
     <td>收集的样本数。性能分析器每 5 秒收集 1 个样本。
     </td>
   </tr>
   <tr>
     <td>Net_TCP_TxQ
     </td>
     <td>发送缓冲区中 TCP 数据包的平均数量。
     </td>
   </tr>
   <tr>
     <td>Net_TCP_RxQ
     </td>
     <td>接收缓冲区中 TCP 数据包的平均数量。
     </td>
   </tr>
   <tr>
     <td>Net_TCP_Lost
     </td>
     <td>未恢复的重复超时的平均数量。当恢复完成或 `SND.UNA` 前进时，此数字会重置。`SND.UNA` 是已发送但尚未确认的数据的第一个字节的序列号。
     </td>
  </tr>
  <tr>
     <td>Net_TCP_SendCWND
     </td>
     <td>发送拥塞窗口的平均大小（以字节为单位）。
     </td>
   </tr>
   <tr>
     <td>Net_TCP_SSThresh
     </td>
     <td>慢启动大小阈值的平均大小（以字节为单位）。
     </td>
   </tr>
 </tbody>
</table>

## 相关维度：`Direction`

 <table>
   <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
   </thead>
   <tbody>  
    <tr>
     <td>Net_PacketRate4
     </td>
     <td>每秒通过接口传输/接收的 IPv4 数据报总数，包括传输或接收中出错的数据报。
     </td>
    </tr>
    <tr>
      <td>Net_PacketDropRate4
      </td>
      <td>每秒传输或接收中出错的 IPv4 数据报总数。
      </td>
    </tr>
    <tr>
      <td>Net_PacketRate6
      </td>
      <td>每秒通过接口传输或接收的 IPv6 数据报总数，包括传输或接收中出错的数据报。
      </td>
    </tr>
    <tr>
      <td>Net_PacketDropRate6
      </td>
      <td>每秒传输或接收中出错的 IPv6 数据报总数。
      </td>
    </tr>
    <tr>
      <td>Net_Throughput
      </td>
      <td>每秒通过所有网络接口传输或接收的位数。
      </td>
    </tr>
   </tbody>
  </table>


## 相关维度：`ThreadPoolType`

 <table>
   <thead style="text-align: left">
    <tr>
     <th>指标</th>
     <th>描述</th>
    </tr>
  </thead>
  <tbody>  
   <tr>
     <td>ThreadPool_QueueSize
     </td>
     <td>任务队列的大小。
     </td>
   </tr>
   <tr>
     <td>ThreadPool_RejectedReqs
     </td>
     <td>被拒绝的执行次数。
     </td>
   </tr>
   <tr>
     <td>ThreadPool_TotalThreads
     </td>
     <td>池中的当前线程数。
     </td>
   </tr>
   <tr>
     <td>ThreadPool_ActiveThreads
     </td>
     <td>正在积极执行任务的线程的近似数量。
     </td>
   </tr>
   <tr>
     <td>ThreadPool_QueueLatency
     </td>
     <td>任务队列的延迟。
     </td>
   </tr>
   <tr>
     <td>ThreadPool_QueueCapacity
     </td>
     <td>任务队列的当前容量。
     </td>
    </tr>
  </tbody>
</table>

## 相关维度：`ClusterManager_PendingTaskType`

 <table>
  <thead style="text-align: left">
   <tr>
    <th>指标</th>
    <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
     <td>ClusterManager_PendingQueueSize
     </td>
     <td>集群状态更新线程中当前挂起任务的数量。每个节点都有一个集群状态更新线程，用于提交集群状态更新任务，例如创建索引、更新映射、分配分片和失败分片。
     </td>
   </tr>
  </tbody>
 </table>

## 相关维度：`Operation`、`Exception`、`Indices`、`HTTPRespCode`

<table>
  <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
    <td>HTTP_RequestDocs
    </td>
    <td>请求中的项目数（仅适用于 `_bulk` 请求类型）。
    </td>
  </tr>
  <tr>
    <td>HTTP_TotalRequests
    </td>
    <td>过去 5 秒内完成的请求数。
    </td>
  </tr>
  </tbody>
</table>

## 相关维度：`CBType`

<table>
  <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
     <td>CB_EstimatedSize
     </td>
     <td>当前估计的字节数。
     </td>
    </tr>
    <tr>
     <td>CB_TrippedEvents
     </td>
     <td>断路器跳闸的次数。
     </td>
    </tr>
    <tr>
      <td>CB_ConfiguredSize
      </td>
      <td>操作可以使用的内存量限制（以字节为单位）。
      </td>
    </tr>
   </tbody>
  </table>

## 相关维度：`ClusterManagerTaskInsertOrder`、`ClusterManagerTaskPriority`、`ClusterManagerTaskType`、`ClusterManagerTaskMetadata`

<table>
 <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
 </thead>
 <tbody>  
   <tr>
     <td>ClusterManager_Task_Queue_Time
     </td>
     <td>集群管理器任务在队列中花费的时间（以毫秒为单位）。
     </td>
   </tr>
   <tr>
      <td>ClusterManager_Task_Run_Time
      </td>
      <td>集群管理器任务运行的时间（以毫秒为单位）。
      </td>
    </tr>
 </tbody>
</table>

## 相关维度：`CacheType`

<table>
  <thead style="text-align: left">
    <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
     <td>Cache_MaxSize
     </td>
     <td>缓存的最大大小（以字节为单位）。
     </td>
   </tr>
 </tbody>
</table>

## 相关维度：`ControllerName`
<table>
 <thead style="text-align: left">
  <tr>
    <th>指标</th>
    <th>描述</th>
  </tr>
 </thead>
 <tbody>  
  <tr>
    <td>AdmissionControl_RejectionCount 
    </td>
    <td>准入控制的控制器执行的拒绝总数。
    </td>
  </tr>
  <tr>
    <td>AdmissionControl_CurrentValue 
    </td>
    <td>准入控制的控制器的当前值。
    </td>
  </tr>
  <tr>
    <td>AdmissionControl_ThresholdValue
    </td>
    <td>准入控制的控制器的阈值。
    </td>
  </tr>
 </tbody>
</table>

## 相关维度：`NodeID`

<table>
  <thead style="text-align: left">
   <tr>
   <th>指标</th>
   <th>描述</th>
    </tr>
  </thead>
  <tbody>  
    <tr>
      <td>Data_RetryingPendingTasksCount 
      </td>
      <td>数据节点正在积极执行重试的节流挂起任务数。这是该时间点的绝对指标。
      </td>
    </tr>
    <tr>
      <td>ClusterManager_ThrottledPendingTasksCount 
      </td>
      <td>被集群管理器节点节流的挂起任务总数的总和。这是一个累积指标，因此请确保检查最大聚合。
      </td>
    </tr>
  </tbody>
 </table>

## 相关维度：不适用
以下指标与整个集群相关，不需要特定的维度。

<table>
  <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
     <td>Election_Term 
     </td>
     <td>一个随着每次集群管理器选举而单调增加的数字。
     </td>
   </tr>
   <tr>
     <td>PublishClusterState_Latency 
     </td>
     <td>节点仲裁发布新集群状态所花费的时间。此指标可用于当前的集群管理器。
     </td>
   </tr>
   <tr>
     <td>PublishClusterState_Failure 
     </td>
     <td>新集群状态在集群管理器节点上发布失败的次数。
     </td>
   </tr>
   <tr>
     <td>ClusterApplierService_Latency 
     </td>
     <td>每个节点应用集群管理器发送的集群状态所花费的时间。
     </td>
   </tr>
   <tr>
     <td>ClusterApplierService_Failure 
     </td>
     <td>每个节点上应用集群状态操作失败的次数。
     </td>
   </tr>
  </tbody>
 </table>

## 相关维度：`IndexName`、`NodeName`、`ShardType`、`ShardID`

<table>
   <thead style="text-align: left">
   <tr>
     <th>指标</th>
     <th>描述</th>
   </tr>
  </thead>
  <tbody>  
   <tr>
     <td>Shard_State 
     </td>
     <td>每个分片的状态，例如 `STARTED`、`UNASSIGNED` 或 `RELOCATING`。
     </td>
   </tr>
   </tbody>
</table>

## 相关维度：`NodeID`、`searchbp_mode`

<table>
  <thead style="text-align: left">
  <tr>
    <th>指标</th>
    <th>描述</th>
  </tr>
 </thead>
 <tbody> 
    <tr>
    <td>SearchBP_Shard_Stats_CancellationCount
    </td>
    <td>在分片任务级别标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_LimitReachedCount
    </td>
    <td>在分片任务级别可取消任务总数超过设定取消阈值的次数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_Heap_Usage_CancellationCount
    </td>
    <td>自节点上次重启以来，由于在分片任务级别堆使用过多而标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_Heap_Usage_CurrentMax
    </td>
    <td>在分片任务级别当前运行的任务的最大堆使用量。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_Heap_Usage_RollingAvg
    </td>
    <td>在分片任务级别最近 _n_ 个任务的滚动平均堆使用量。_n_ 的默认值为 `100`。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_CPU_Usage_CancellationCount
    </td>
    <td>自节点上次重启以来，由于在分片任务级别 CPU 使用过多而标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_CPU_Usage_CurrentMax
    </td>
    <td>在分片任务级别节点上当前运行的所有任务的最大 CPU 时间。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_CPU_Usage_CurrentAvg
    </td>
    <td>在分片任务级别节点上当前运行的所有任务的平均 CPU 时间。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_ElaspedTime_Usage_CancellationCount
    </td>
    <td>自节点上次重启以来，由于在分片任务级别经过的时间过长而标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_ElaspedTime_Usage_CurrentMax
    </td>
    <td>在分片任务级别节点上当前运行的所有任务的最大经过时间。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Shard_Stats_Resource_ElaspedTime_Usage_CurrentAvg
    </td>
    <td>在分片任务级别节点上当前运行的所有任务的平均经过时间。
    </td>
  </tr>
  <tr>
    <td>Searchbp_Task_Stats_CancellationCount
    </td>
    <td>在搜索任务级别标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_LimitReachedCount
    </td>
    <td>在搜索任务级别可取消任务总数超过设定取消阈值的次数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_Heap_Usage_CancellationCount
    </td>
    <td>自节点上次重启以来，由于在搜索任务级别堆使用过多而标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_Heap_Usage_CurrentMax
    </td>
    <td>在搜索任务级别当前运行的任务的最大堆使用量。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_Heap_Usage_RollingAvg
    </td>
    <td>在搜索任务级别最近 _n_ 个任务的滚动平均堆使用量。_n_ 的默认值为 `10`。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_CPU_Usage_CancellationCount
    </td>
    <td>自节点上次重启以来，由于在搜索任务级别 CPU 使用过多而标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_CPU_Usage_CurrentMax
    </td>
    <td>在搜索任务级别节点上当前运行的所有任务的最大 CPU 时间。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_CPU_Usage_CurrentAvg
    </td>
    <td>在搜索任务级别节点上当前运行的所有任务的平均 CPU 时间。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_ElaspedTime_Usage_CancellationCount
    </td>
    <td>自节点上次重启以来，由于在搜索任务级别经过的时间过长而标记为取消的任务数。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_ElaspedTime_Usage_CurrentMax
    </td>
    <td>在搜索任务级别节点上当前运行的所有任务的最大经过时间。
    </td>
  </tr>
  <tr>
    <td>SearchBP_Task_Stats_Resource_ElaspedTime_Usage_CurrentAvg
    </td>
    <td>在搜索任务级别节点上当前运行的所有任务的平均经过时间。
    </td>
  </tr>
 </tbody>
</table> 


## 维度参考

| 维度            | 返回值                                   |
|----------------------|-------------------------------------------------|
| `ShardID`              | 分片的 ID，例如 `1`。           |
| `IndexName`            | 索引的名称，例如 `my-index`。   |
| `Operation`            | 操作的类型，例如 `shardbulk`。  |
| `ShardRole`            | 分片角色，例如 `primary` 或 `replica`。                            |
| `Exception`            | OpenSearch 异常，例如 `org.opensearch.index_not_found_exception`。 |
| `Indices`              | 请求 URL 中的索引列表。        |
| `HTTPRespCode`         | OpenSearch 响应代码，例如 `200`。 |
| `MemType`              | 内存类型，例如 `totYoungGC`、`totFullGC`、`Survivor`、`PermGen`、`OldGen`、`Eden`、`NonHeap` 或 `Heap`。 |
| `DiskName`             | 磁盘名称，例如 `sda1`。        |
| `DestAddr`             | 目标地址，例如 `010015AC`。 |
| `Direction`            | 方向，例如 `in` 或 `out`。                                    |
| `ThreadPoolType`       | OpenSearch 线程池，例如 `index`、`search` 或 `snapshot`。 |
| `CBType`               | 断路器类型，例如 `accounting`、`fielddata`、`in_flight_requests`、`parent` 或 `request`。 |
| `ClusterManagerTaskInsertOrder`| 任务插入的顺序，例如 `3691`。 |
| `ClusterManagerTaskPriority`   | 任务的优先级，例如 `URGENT`。OpenSearch 在低优先级任务之前执行高优先级任务，无论 `insert_order` 如何。 |
| `ClusterManagerTaskType`       | 任务类型，例如 `shard-started`、`create-index`、`delete-index`、`refresh-mapping`、`put-mapping`、`CleanupSnapshotRestoreState` 或 `Update snapshot state`。 |
| `ClusterManagerTaskMetadata`   | 任务的元数据（如果有）。                 |
| `CacheType`            | 缓存类型，例如 `Field_Data_Cache`、`Shard_Request_Cache` 或 `Node_Query_Cache`。 |
| `NodeID`               | 节点的 ID。                                |
| `Searchbp_mode`        | 搜索背压模式，例如 `monitor_only`（默认）、`enforced` 或 `disabled`。 |
