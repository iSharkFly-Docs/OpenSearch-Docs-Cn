---
layout: default
title: 跨集群搜索
parent: 访问控制
nav_order: 105
redirect_from:
 - /security/access-control/cross-cluster-search/
 - /security-plugin/access-control/cross-cluster-search/
---

# 跨集群搜索

跨集群搜索正如其名：它允许集群中的任何节点对其他集群执行搜索请求。Security 插件开箱即用地支持跨集群搜索。

---

#### 目录
1. TOC
{:toc}


---

## 身份验证流程

当使用跨集群搜索从*协调集群*访问*远程集群*时：

1. Security 插件在协调集群上对用户进行身份验证。
1. Security 插件在协调集群上获取用户的后端角色。
1. 调用（包括经过身份验证的用户）被转发到远程集群。
1. 在远程集群上评估用户的权限。

你可以在远程和协调集群上具有不同的身份验证和授权配置，但我们建议在两者上使用相同的设置。


## 权限

要查询远程集群上的索引，用户需要具有 `READ` 或 `SEARCH` 权限。此外，当搜索请求包含查询参数 `ccs_minimize_roundtrips=false`（告诉 OpenSearch 不要最小化到远程集群的传出和传入请求）时，用户需要为索引具有以下额外权限：

```
indices:admin/shards/search_shards
```

有关 `ccs_minimize_roundtrips` 参数的更多信息，请参阅搜索 API 的 [URL 参数]({{site.url}}{{site.baseurl}}/api-reference/search/#url-parameters)列表。

#### 示例 roles.yml 配置

```yml
humanresources:
  cluster:
    - CLUSTER_COMPOSITE_OPS_RO
  indices:
    'humanresources':
      '*':
        - READ
        - indices:admin/shards/search_shards # 当搜索请求包含参数设置 'ccs_minimize_roundtrips=false' 时需要。
```


#### OpenSearch Dashboards 中的示例角色

![用于创建跨集群搜索角色的 OpenSearch Dashboards UI]({{site.url}}{{site.baseurl}}/images/security-ccs.png)


## 演练

将此文件保存为 `docker-compose.yml` 并运行 `docker-compose up` 以在同一网络上启动两个单节点集群：

```yml
version: '3'
services:
  opensearch-ccs-node1:
    image: opensearchproject/opensearch:{{site.opensearch_version}}
    container_name: opensearch-ccs-node1
    environment:
      - cluster.name=opensearch-ccs-cluster1
      - discovery.type=single-node
      - bootstrap.memory_lock=true # 与下面的 memlock 设置一起，禁用交换
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m" # Java 堆大小的最小和最大值，建议两者都设置为系统 RAM 的 50%
      - "OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>" # 演示配置使用的初始管理员密码
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch-data1:/usr/share/opensearch/data
    ports:
      - 9200:9200
      - 9600:9600 # Performance Analyzer 需要
    networks:
      - opensearch-net

  opensearch-ccs-node2:
    image: opensearchproject/opensearch:{{site.opensearch_version}}
    container_name: opensearch-ccs-node2
    environment:
      - cluster.name=opensearch-ccs-cluster2
      - discovery.type=single-node
      - bootstrap.memory_lock=true # 与下面的 memlock 设置一起，禁用交换
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m" # Java 堆大小的最小和最大值，建议两者都设置为系统 RAM 的 50%
      - "OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>" # 演示配置使用的初始管理员密码
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch-data2:/usr/share/opensearch/data
    ports:
      - 9250:9200
      - 9700:9600 # Performance Analyzer 需要
    networks:
      - opensearch-net

volumes:
  opensearch-data1:
  opensearch-data2:

networks:
  opensearch-net:
```

集群启动后，验证每个集群的名称：

```json
curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9200'
{
  "cluster_name" : "opensearch-ccs-cluster1",
  ...
}

curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9250'
{
  "cluster_name" : "opensearch-ccs-cluster2",
  ...
}
```

两个集群都在 `localhost` 上运行，因此重要的标识符是端口号。在这种情况下，使用端口 9200（`opensearch-ccs-node1`）作为远程集群，端口 9250（`opensearch-ccs-node2`）作为协调集群。

要获取远程集群的 IP 地址，首先确定其容器 ID：

```bash
docker ps
CONTAINER ID    IMAGE                                       PORTS                                                      NAMES
6fe89ebc5a8e    opensearchproject/opensearch:{{site.opensearch_version}}   0.0.0.0:9200->9200/tcp, 0.0.0.0:9600->9600/tcp, 9300/tcp   opensearch-ccs-node1
2da08b6c54d8    opensearchproject/opensearch:{{site.opensearch_version}}   9300/tcp, 0.0.0.0:9250->9200/tcp, 0.0.0.0:9700->9600/tcp   opensearch-ccs-node2
```

然后获取该容器的 IP 地址：

```bash
docker inspect --format='{% raw %}{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}{% endraw %}' 6fe89ebc5a8e
172.31.0.3
```

在协调集群上，添加远程集群名称和每个"种子节点"的 IP 地址（带端口 9300）。在这种情况下，你只有一个种子节点：

```json
curl -k -XPUT -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9250/_cluster/settings' -d '
{
  "persistent": {
    "cluster.remote": {
      "opensearch-ccs-cluster1": {
        "seeds": ["172.31.0.3:9300"]
      }
    }
  }
}'
```

在远程集群上，索引一个文档：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/books/_doc/1' -d '{"Dracula": "Bram Stoker"}'
```

此时，跨集群搜索可以工作了。你可以使用 `admin` 用户测试它：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9250/opensearch-ccs-cluster1:books/_search?pretty'
{
  ...
  "hits": [{
    "_index": "opensearch-ccs-cluster1:books",
    "_id": "1",
    "_score": 1.0,
    "_source": {
      "Dracula": "Bram Stoker"
    }
  }]
}
```

要继续测试，在两个集群上创建一个新用户：

```bash
curl -XPUT -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_security/api/internalusers/booksuser' -H 'Content-Type: application/json' -d '{"password":"password"}'
curl -XPUT -k -u 'admin:<custom-admin-password>' 'https://localhost:9250/_plugins/_security/api/internalusers/booksuser' -H 'Content-Type: application/json' -d '{"password":"password"}'
```

然后以 `booksuser` 身份运行与之前相同的搜索：

```json
curl -XGET -k -u booksuser:password 'https://localhost:9250/opensearch-ccs-cluster1:books/_search?pretty'
{
  "error" : {
    "root_cause" : [
      {
        "type" : "security_exception",
        "reason" : "no permissions for [indices:admin/shards/search_shards, indices:data/read/search] and User [name=booksuser, roles=[], requestedTenant=null]"
      }
    ],
    "type" : "security_exception",
    "reason" : "no permissions for [indices:admin/shards/search_shards, indices:data/read/search] and User [name=booksuser, roles=[], requestedTenant=null]"
  },
  "status" : 403
}
```

注意权限错误。在远程集群上，创建具有适当权限的角色，并将 `booksuser` 映射到该角色：

```bash
curl -XPUT -k -u 'admin:<custom-admin-password>' -H 'Content-Type: application/json' 'https://localhost:9200/_plugins/_security/api/roles/booksrole' -d '{"index_permissions":[{"index_patterns":["books"],"allowed_actions":["indices:admin/shards/search_shards","indices:data/read/search"]}]}'
curl -XPUT -k -u 'admin:<custom-admin-password>' -H 'Content-Type: application/json' 'https://localhost:9200/_plugins/_security/api/rolesmapping/booksrole' -d '{"users" : ["booksuser"]}'
```

两个集群都必须有该用户，但只有远程集群需要角色和映射；在这种情况下，协调集群处理身份验证（即"此请求是否包含有效的用户凭据？"），而远程集群处理授权（即"此用户是否可以访问此数据？"）。
{: .tip }

最后，重复搜索：

```bash
curl -XGET -k -u booksuser:password 'https://localhost:9250/opensearch-ccs-cluster1:books/_search?pretty'
{
  ...
  "hits": [{
    "_index": "opensearch-ccs-cluster1:books",
    "_id": "1",
    "_score": 1.0,
    "_source": {
      "Dracula": "Bram Stoker"
    }
  }]
}
```
