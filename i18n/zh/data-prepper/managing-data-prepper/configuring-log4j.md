---
layout: default
title: 配置 Log4j
parent: 管理 Data Prepper
nav_order: 20
---

# 配置 Log4j

你可以在 Data Prepper 中使用 Log4j 配置日志记录。

## 日志记录

Data Prepper 使用带有 [Log4j 2 绑定](https://logging.apache.org/log4j/2.x/log4j-slf4j-impl.html)的 [SLF4J](https://www.slf4j.org/)。

对于 Data Prepper 2.0 及更高版本，Log4j 2 配置文件可以在应用程序主目录中的 `config/log4j2.properties` 中找到并编辑。Log4j 2 的默认属性可以在 *shared-config* 目录中的 `log4j2-rolling.properties` 中找到。

对于 2.0 之前的 Data Prepper 版本，可以通过在运行 Data Prepper 时设置 `log4j.configurationFile` 系统属性来覆盖 Log4j 2 配置文件。Log4j 2 的默认属性可以在 *shared-config* 目录中的 `log4j2.properties` 中找到。

### 示例

运行 Data Prepper 时，可以通过设置系统属性 `-Dlog4j.configurationFile={property_value}` 来覆盖以下命令，其中 `{property_value}` 是 Log4j 2 配置文件的路径：

```
java "-Dlog4j.configurationFile=config/custom-log4j2.properties" -jar data-prepper-core-$VERSION.jar pipelines.yaml data-prepper-config.yaml
```

有关 Log4j 2 配置的更多信息，请参阅 [Log4j 2 配置文档](https://logging.apache.org/log4j/2.x/manual/configuration.html)。
