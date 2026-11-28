---
layout: default
title: 采样
parent: 常见用例
nav_order: 45
---

# 采样

Data Prepper 提供以下采样功能：

- 时间采样
- 百分比采样
- 尾部采样

## 时间采样

你可以在 [`aggregate` processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/aggregate/) 中使用 `rate_limiter` 操作来限制每秒可处理的事件数量。你可以选择丢弃多余的事件或将它们延续到下一个时间段。

在以下示例中，每秒只有 100 个来自给定 IP 地址且状态码为 `200` 的事件被发送到 sink。`when_exceeds` 选项设置为 `drop`，这意味着配置的时间窗口中的所有多余事件都将被丢弃。

```json
...
  processor:
   - aggregate:                                                                                                                                          
        identification_keys: ["clientip"]                                                                                                      
        action:                                                                                                                                           
          rate_limiter:                                                                                                                                   
            events_per_second: 100                                                                                                                        
            when_exceeds: drop
        when: "/status == 200"  
...
```

如果你将 `when_exceeds` 选项设置为 `block`，processor 将阻塞管道直到时间窗口结束。然后它将处理被阻塞的事件。

## 百分比采样

使用 `aggregate` processor 中的 `percent_sampler` 操作来限制发送到 sink 的事件数量。所有多余的事件都将被丢弃。

在以下示例中，来自给定 IP 地址且状态码为 `200` 的事件中只有 20% 被发送到 sink：

```json
...
  processor:
  - aggregate:                                                                                                                                          
        identification_keys: ["clientip"]  
        duration :                                                                                                    
        action:                                                                                                                                           
          percent_sampler:                                                                                                                                   
            percent: 20                                                                                                                        
        when: "/status == 200" 
...
```

## 尾部采样

使用 `aggregate` processor 中的 `tail_sampler` 操作根据一组定义的策略对事件进行采样。此操作根据配置的等待时间等待聚合在不同聚合期间完成。当聚合完成时，如果它匹配特定的错误条件，则将其发送到 sink。否则，只有配置的百分比的事件被发送到 sink。

以下管道将所有错误条件状态为 `2` 的 OpenTelemetry 追踪发送到 sink。它只将不匹配此错误条件的追踪的 20% 发送到 sink。

```json
...
  processor:
   - aggregate:                                                                                                                                          
        identification_keys: ["traceId"]                                                                                                                   
        action:                                                                                                                                           
          tail_sampler:                                                                                                                                   
            percent: 20                                                                                                                                   
            wait_period: "10s"                                                                                                                            
            condition: "/status == 2"                                                                                                              
          
...
```

如果你将错误条件设置为 `false` 或不包含它，则只允许配置的百分比的事件通过，这由概率结果决定。

由于很难确定尾部采样应该何时发生，你可以使用 `wait_period` 选项来测量自收到最后一个事件以来的空闲时间。
