---
layout: default
title: trace_peer_forwarder
parent: 处理器
grand_parent: 管道
nav_order: 115
---

# trace peer forwarder

`trace_peer_forwarder` 处理器与 [peer forwarder]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/peer-forwarder/) 一起使用，以将 [Trace Analytics]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/trace-analytics/) 管道中转发的事件数量减少一半。在 Trace Analytics 中，每个事件在从 `otel-trace-pipeline` 发送到 `raw-pipeline` 和 `service-map-pipeline` 时通常会被复制。当管道转发事件时，这会导致核心 peer forwarder 为同一事件发送多个 HTTP 请求。你可以使用 `trace peer forwarder` 通过 `otel-trace-pipeline` 而不是 `raw-pipeline` 和 `service-map-pipeline` 只转发一次事件，从而防止不必要的 HTTP 请求。

当你有多个节点时，应该在 Trace Analytics 管道中使用 `trace_peer_forwarder`。

## 用法

要开始使用 `trace_peer_forwarder`，首先配置 [peer forwarder]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/peer-forwarder/)。然后创建一个 `pipeline.yaml` 文件并指定 `trace peer forwarder` 作为处理器。你可以在 `data-prepper-config.yaml` 文件中配置 `peer forwarder`。有关更多详细信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

请参阅以下示例 `pipeline.yaml` 文件：

```yaml
otel-trace-pipeline:
  delay: "100"
  source:
    otel_trace_source:
  processor:
    - trace_peer_forwarder:
  sink:
    - pipeline:
        name: "raw-pipeline"
    - pipeline:
        name: "service-map-pipeline"
raw-pipeline:
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - otel_trace_raw:
  sink:
    - opensearch:
service-map-pipeline:
  delay: "100"
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - service_map_stateful:
  sink:
    - opensearch:
```

在前面的 `pipeline.yaml` 文件中，事件在 `otel-trace-pipeline` 中转发到目标对等节点，`raw-pipeline` 或 `service-map-pipeline` 中不执行任何转发。此过程通过只转发一次事件（作为 HTTP 请求）而不是两次来帮助提高网络性能。
