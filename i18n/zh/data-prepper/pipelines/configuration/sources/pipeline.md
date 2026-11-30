---
layout: default
title: Pipeline
parent: 源
grand_parent: 管道
nav_order: 90
---

# Pipeline source

Use the `pipeline` sink to read from another pipeline.

## Configuration

The `pipeline` source supports the following configuration options.

| Option | Required | Type   | Description                            |
|:-------|:---------|:-------|:---------------------------------------|
| `name` | Yes      | String | The name of the pipeline to read from. |

## Usage

The following example configures a `pipeline` sink named `sample-pipeline` that reads from a pipeline named `movies`:

```yaml
sample-pipeline:
  source:
    - pipeline:
        name: "movies"
```
{% include copy.html %}
