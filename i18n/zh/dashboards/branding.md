---
layout: default
title: 自定义品牌
nav_order: 130
---

# 自定义品牌
引入于 1.2 版本
{: .label .label-purple }

默认情况下，OpenSearch Dashboards 使用 OpenSearch 徽标，但如果你想使用自定义品牌元素（如网站图标或主 Dashboards 徽标），可以通过编辑 `opensearch_dashboards.yml` 或在启动 OpenSearch 集群时包含自定义的 `opensearch_dashboards.yml` 文件来实现。

例如，如果你使用 Docker 启动 OpenSearch 集群，请在 `docker-compose.yml` 文件的 `opensearch-dashboards` 部分包含以下行：

```
volumes:
  - ./opensearch_dashboards.yml:/usr/share/opensearch-dashboards/config/opensearch_dashboards.yml
```

这样做会将 Docker 镜像的默认 `opensearch_dashboards.yml` 替换为你自定义的 `opensearch_dashboards.yml` 文件，因此请确保同时包含你所需的设置。例如，如果你想为 OpenSearch Dashboards 配置 TLS，请参阅[为 OpenSearch Dashboards 配置 TLS]({{site.url}}{{site.baseurl}}/dashboards/install/tls)。

重新启动 OpenSearch Dashboards，OpenSearch Dashboards 现在将使用你的自定义元素。

## 品牌元素

OpenSearch Dashboards 中可自定义以下元素：

![OpenSearch 可自定义品牌元素]({{site.url}}{{site.baseurl}}/images/dashboards-branding-labels.png)

设置 | 对应的品牌元素
:--- | :---
logo | 页眉徽标。见图中的 #1。
mark | OpenSearch Dashboards 标志。见图中的 #2。
loadingLogo | OpenSearch Dashboards 启动时使用的加载徽标。见图中的 #3。
faviconUrl | 网站图标。加载在应用程序标题旁边。见图中的 #4。
applicationTitle | 应用程序标题。见图中的 #5。

要整合导航控件并减少页眉占用的页面空间，请参阅[精简页眉](#精简页眉)。
{: .note}

要开始在 OpenSearch Dashboards 中使用你自己的品牌元素，首先取消注释 `opensearch_dashboards.yml` 中的以下部分：

```yml
# opensearchDashboards.branding:
  # logo:
    # defaultUrl: ""
    # darkModeUrl: ""
  # mark:
    # defaultUrl: ""
    # darkModeUrl: ""
  # loadingLogo:
    # defaultUrl: ""
    # darkModeUrl: ""
  # faviconUrl: ""
  # applicationTitle: ""
```

将你想用作品牌元素的 URL 添加到相应的设置中。有效的图像类型是 `SVG`、`PNG` 和 `GIF`。

深色模式 Dashboards 的自定义也可用，但你必须首先为 `defaultUrl` 提供有效链接，然后使用 `darkModeUrl` 链接到你首选的图像。如果你不提供 `darkModeUrl` 链接，则 Dashboards 将在深色模式下使用提供的 `defaultUrl` 元素。你不必自定义所有品牌元素，因此如果你愿意，只更改徽标或任何其他元素是完全有效的。保留未更改的元素为注释状态。

以下示例演示了如何使用 `SVG` 文件作为徽标，但将其他元素保留为默认值。

```yml
logo:
  defaultUrl: "https://example.com/validUrl.svg"
  darkModeUrl: "https://example.com/validDarkModeUrl.svg"
# mark:
#   defaultUrl: ""
#   darkModeUrl: ""
# loadingLogo:
#   defaultUrl: ""
#   darkModeUrl: ""
# faviconUrl: ""
applicationTitle: "My custom application"
```

我们建议链接到托管在 Web 服务器上的图像，但如果你确实想使用本地托管的图像，请将图像保存在 `assets` 中，然后配置 `opensearch_dashboards.yml` 以使用正确的路径。你可以通过 `ui/assets` 文件夹访问本地存储的图像。

以下示例假设 Dashboards 使用的默认端口 5601，并演示如何链接到本地存储的图像。

```yml
logo:
  defaultUrl: "https://localhost:5601/ui/assets/my-own-image.svg"
  darkModeUrl: "https://localhost:5601/ui/assets/dark-mode-my-own-image.svg"
mark:
  defaultUrl: "https://localhost:5601/ui/assets/my-own-image2.svg"
  darkModeUrl: "https://localhost:5601/ui/assets/dark-mode-my-own-image2.svg"
# loadingLogo:
#   defaultUrl: ""
#   darkModeUrl: ""
# faviconUrl: ""
applicationTitle: "My custom application"
```

### 精简页眉

精简页眉视图通过将导航元素组合到单个页眉栏中来减少页眉的占用空间并释放页面空间。

当前的默认视图在外观上与先前版本 Dashboards 中提供的双栏页眉保持接近，只有细微差别。要指定精简页眉，请将配置属性 `useExpandedHeader` 添加到 `opensearch_dashboards.yml` 文件中，并将值设置为 `false`，如以下示例所示。

 ```yml
# opensearchDashboards.branding:
  # logo:
    defaultUrl: "https://example.com/sample.svg"
    darkModeUrl: "https://example.com/dark-mode-sample.svg"
  # mark:
    # defaultUrl: ""
    # darkModeUrl: ""
  # loadingLogo:
    # defaultUrl: ""
    # darkModeUrl: ""
  # faviconUrl: ""
  applicationTitle: "my custom application"
  useExpandedHeader: false
```

在未来的版本中，默认行为将变为 `useExpandedHeader: false`。如果你想在后续版本中保留默认视图，可以提前将属性明确设置为 `true`。或者，你也可以在升级时这样做。
{: .note }

精简视图页眉如下例所示。

![精简页眉]({{site.url}}{{site.baseurl}}/images/DBs-Condensed.jpeg)

页眉元素 | 描述
:--- | :---
OpenSearch 徽标 | 见 #1。用作主页按钮。
页眉栏 | 见 #2。用于所有导航控件的单个页眉栏。

默认视图与传统视图保持接近，只有细微变化。

![默认页眉]({{site.url}}{{site.baseurl}}/images/DBs-Traditional.jpeg)

页眉元素 | 描述
:--- | :---
主页按钮 | 见 #1。返回主页并在页面加载时提供指示。
页眉标签 | 见 #2。标签也用作主页按钮。
导航控件 | 见 #3。右侧插入点上的其他导航控件。

#### 在默认视图中保留导航元素

你可以继续使用默认视图中的顶部页眉栏来放置自定义导航链接（如菜单项和插件）。按照以下步骤在默认视图中将这些元素保留在顶部页眉中。
1. 将属性 `coreStart.chrome.navControls.registerRight(...)` 替换为 `coreStart.chrome.navControls.registerExpandedRight(...)`，然后将属性 `coreStart.chrome.navControls.registerCenter(...)` 替换为 `coreStart.chrome.navControls.registerExpandedCenter(...)`

2. 确保配置属性 `useExpandedHeader` 明确设置为 `true`。


## 示例配置

以下配置在 OpenSearch Dashboards 中启用安全插件和 SSL，并使用自定义品牌元素替换 OpenSearch 徽标和应用程序标题。

```yml
server.host: "0"
opensearch.hosts: ["https://localhost:9200"]
opensearch.ssl.verificationMode: none
opensearch.username: "kibanaserver"
opensearch.password: "kibanaserver"
opensearch.requestHeadersAllowlist: [ authorization,securitytenant ]
#server.ssl.enabled: true
#server.ssl.certificate: /path/to/your/server/certificate
#server.ssl.key: /path/to/your/server/key

opensearch_security.multitenancy.enabled: true
opensearch_security.multitenancy.tenants.preferred: ["Private", "Global"]
opensearch_security.readonly_mode.roles: ["kibana_read_only"]
# Use this setting if you are running opensearch-dashboards without https
opensearch_security.cookie.secure: false

opensearchDashboards.branding:
  logo:
    defaultUrl: "https://example.com/sample.svg"
    darkModeUrl: "https://example.com/dark-mode-sample.svg"
  # mark:
  #   defaultUrl: ""
  #   darkModeUrl: ""
  # loadingLogo:
  #   defaultUrl: ""
  #   darkModeUrl: ""
  # faviconUrl: ""
  applicationTitle: "Just some testing"
```
