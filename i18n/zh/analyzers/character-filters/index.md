---
layout: default
title: 字符过滤器
nav_order: 90
has_children: true
has_toc: false
redirect_from:
  - /analyzers/character-filters/
---

# 字符过滤器

字符过滤器在分词之前处理文本，以准备进一步分析。

与对词元（单词或术语）进行操作的词元过滤器不同，字符过滤器在分词之前处理原始输入文本。它们对于清理或转换包含不需要的字符（例如 HTML 标签或特殊符号）的结构化文本特别有用。字符过滤器有助于去除或替换这些元素，以便正确格式化文本以进行分析。

字符过滤器的用例包括：

- **HTML 剥离**：[`html_strip`]({{site.url}}{{site.baseurl}}/analyzers/character-filters/html-character-filter/) 字符过滤器从内容中删除 HTML 标签，以便仅索引纯文本。
- **模式替换**：[`pattern_replace`]({{site.url}}{{site.baseurl}}/analyzers/character-filters/pattern-replace-character-filter/) 字符过滤器替换或删除文本中不需要的字符或模式，例如，将连字符转换为空格。
- **自定义映射**：[`mapping`]({{site.url}}{{site.baseurl}}/analyzers/character-filters/mapping-character-filter/) 字符过滤器将特定字符或序列替换为其他值，例如，将货币符号转换为其文本等价物。
- **ICU 规范化**：[`icu_normalizer`]({{site.url}}{{site.baseurl}}/analyzers/character-filters/icu-normalization/) 字符过滤器在分词之前将文本转换为规范的 Unicode 形式，确保等效字符被一致地处理。需要 `analysis-icu` 插件。
- **日文迭代标记**：[`kuromoji_iteration_mark`]({{site.url}}{{site.baseurl}}/analyzers/character-filters/kuromoji-iteration-mark/) 字符过滤器将日文迭代标记扩展为它们所代表的字符，在分词之前规范化文本。需要 `analysis-kuromoji` 插件。
