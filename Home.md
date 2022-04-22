# InfluxDB Cluster Wiki 文档

[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki)
[![EN doc](https://img.shields.io/badge/document-English-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki/Home-Eng)
[![LICENSE](https://img.shields.io/github/license/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/blob/master/LICENSE)
[![Releases](https://img.shields.io/github/v/release/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/releases)
![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=github%20stars&logo=github)
[![Docker pulls](https://img.shields.io/docker/pulls/chengshiwen/influxdb.svg)](https://hub.docker.com/r/chengshiwen/influxdb)

## 目录

- [目录](#目录)
  - [架构](#架构)
  - [概念](#概念)
  - [Docker 快速开始](#docker-快速开始)
  - [安装](#安装)
  - [配置](#配置)
  - [管理指南](#管理指南)
  - [相关项目](#相关项目)
  - [社区 & 交流](#社区--交流)

## 架构

InfluxDB Cluster 安装由两组独立的进程组成：data 节点和 meta 节点。集群内的通信如下所示：

![architecture.png](https://iili.io/Vw1XTB.png)

网络架构图：

![network-architecture](https://docs.influxdata.com/img/enterprise/1-8-network-diagram.png)

Meta 节点通过 TCP 协议和 Raft 共识协议相互通信，默认都使用端口 `8089`，此端口必须在 Meta 节点之间是可访问的。默认 Meta 节点还将公开绑定到端口 `8091` 的 HTTP API，`influxd-ctl` 命令使用该 API。

Data 节点通过绑定到端口 `8088` 的 TCP 协议相互通信。Data 节点通过绑定到 `8091` 的 HTTP API 与 Meta 节点通信。这些端口必须在 Meta 节点和 Data 节点之间是可访问的。

在集群内，所有 Meta 节点都必须与所有其它 Meta 节点通信。所有 Data 节点必须与所有其它 Data 节点和所有 Meta 节点通信。

## 概念

### 集群

请参考: [集群 / Clustering](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/). 特别地，注意

- [数据存储位置 / Where data lives](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#where-data-lives)
- [最佳服务器数量 / Optimal server counts](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#optimal-server-counts)
- [在集群中写入 / Writes in a cluster](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#writes-in-a-cluster): [Shard groups](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#shard-groups), [Write consistency](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#write-consistency), [Hinted handoff](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#hinted-handoff)
- [在集群中查询 / Queries in a cluster](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/clustering/#queries-in-a-cluster)

### 术语

请参考: [术语 / Glossary](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/glossary/). 特别地，注意

- [副本因子 / replication factor](https://docs.influxdata.com/enterprise_influxdb/v1.8/concepts/glossary/#replication-factor)

## Docker 快速开始

### 使用 docker compose 启动集群

下载 [docker-compose.yml](https://github.com/chengshiwen/influxdb-cluster/tree/master/docker/quick/docker-compose.yml)，其位于 [docker/quick](https://github.com/chengshiwen/influxdb-cluster/tree/master/docker/quick)

```
docker-compose up -d
docker exec -it influxdb-meta-01 bash
influxd-ctl add-meta influxdb-meta-01:8091
influxd-ctl add-meta influxdb-meta-02:8091
influxd-ctl add-meta influxdb-meta-03:8091
influxd-ctl add-data influxdb-data-01:8088
influxd-ctl add-data influxdb-data-02:8088
influxd-ctl show
```

### 创建 database

```
curl -XPOST "http://influxdb-data-01:8086/query" --data-urlencode "q=CREATE DATABASE mydb"
```

### 写入一些数据
```
curl -XPOST "http://influxdb-data-01:8086/write?db=mydb" \
-d 'cpu,host=server01,region=uswest load=42 1434055562000000000'

curl -XPOST "http://influxdb-data-02:8086/write?db=mydb" \
-d 'cpu,host=server02,region=uswest load=78 1434055562000000000'

curl -XPOST "http://influxdb-data-02:8086/write?db=mydb" \
-d 'cpu,host=server03,region=useast load=15.4 1434055562000000000'
```

### 查询数据
```
curl -G "http://influxdb-data-02:8086/query?pretty=true" --data-urlencode "db=mydb" \
--data-urlencode "q=SELECT * FROM cpu WHERE host='server01' AND time < now() - 1d"
```

### 分析数据
```
curl -G "http://influxdb-data-02:8086/query?pretty=true" --data-urlencode "db=mydb" \
--data-urlencode "q=SELECT mean(load) FROM cpu WHERE region='uswest'"
```

## 安装

我们建议使用 [预构建版本](https://github.com/chengshiwen/influxdb-cluster/releases) 的一个来安装 InfluxDB Cluster。

完成以下步骤以在您自己的环境中安装 InfluxDB 集群：

1. [安装 InfluxDB 集群 Meta 节点 / Install InfluxDB Cluster meta nodes](https://docs.influxdata.com/enterprise_influxdb/v1.8/install-and-deploy/production_installation/meta_node_installation/)
2. [安装 InfluxDB 集群 Data 节点 / Install InfluxDB Cluster data nodes](https://docs.influxdata.com/enterprise_influxdb/v1.8/install-and-deploy/production_installation/data_node_installation/)

> **注**: InfluxDB Cluster 的安装与 InfluxDB Enterprise 的安装完全相同。

### Meta node setup

#### 0. Requirements

The Production Installation process sets up three meta nodes, with each meta node running on its own server.

InfluxDB Cluster requires **at least three meta nodes** and **an odd number of meta nodes** for high availability and redundancy.

> **Note 1**: InfluxDB Cluster does not recommend having more than three meta nodes unless your servers or the communication between the servers have chronic reliability issues.
>
> **Note 2**: Deploying multiple meta nodes on the same server is strongly discouraged since it creates a larger point of potential failure if that particular server is unresponsive. InfluxDB Cluster recommends deploying meta nodes on relatively small footprint servers.
>
> **Note 3**: To start the cluster with a single meta node, pass the `-single-server` flag when starting the single meta node.
>
> Suppose there are three servers: `influxdb-meta-01`, `influxdb-meta-02` and `influxdb-meta-03`.

**Ports**: Meta nodes communicate over ports `8088`, `8089`, and `8091`.

#### 1. Add appropriate DNS entries for each of your servers

> **Note**: If you only want to use the IP address instead of the hostname, skip the current step and go to step 2.

Ensure that your servers' hostnames and IP addresses are added to your network’s DNS environment.

> **Verification steps**:
>
> Before proceeding with the installation, verify on each server that the other servers are resolvable. Here is an example set of shell commands using `ping`:
> ```
> ping -qc 1 influxdb-meta-01
> ping -qc 1 influxdb-meta-02
> ping -qc 1 influxdb-meta-03
> ```

#### 2. Edit the configuration file

In `/etc/influxdb/influxdb-meta.conf`:

* Uncomment `hostname` and set to the full hostname of the meta node.

```
hostname="<influxdb-meta-0x>"
```

> **Note**: Setting `hostname` to an IP address also works well.

#### 3. Start the meta services

Start the meta service on server `influxdb-meta-01`, `influxdb-meta-02` and `influxdb-meta-03` respectively

```
/usr/bin/influxd-meta -config /etc/influxdb/influxdb-meta.conf
```

#### 4. Join the meta nodes to the cluster

From one and only one meta node, join all meta nodes including itself. In our example, from `influxdb-meta-01`, run:

```
influxd-ctl add-meta influxdb-meta-01:8091
influxd-ctl add-meta influxdb-meta-02:8091
influxd-ctl add-meta influxdb-meta-03:8091
```

The expected output is:

```
Added meta node x at influxdb-meta-0x:8091
```

> **Verification steps**:
>
> Issue the following command on any meta node:
> ```
> influxd-ctl show
> ```
> The expected output is:
> ```
> Data Nodes
> ==========
> ID  TCP Address
>
> Meta Nodes
> ==========
> ID  TCP Address
> 1    influxdb-meta-01:8091
> 2    influxdb-meta-02:8091
> 3    influxdb-meta-03:8091
> ```

### Data node setup

#### 0. Requirements

The Production Installation process sets up two data nodes and each data node runs on its own server.

InfluxDB Cluster requires **at least two data nodes** for high availability and redundancy.

> **Note 1**: that there is no requirement for each data node to run on its own server. However, best practices are to deploy each data node on a dedicated server.
>
> **Note 2**: InfluxDB Cluster does not function as a load balancer. You will need to configure your own load balancer to send client traffic to the data nodes on port `8086` (the default port for the [HTTP API](https://docs.influxdata.com/influxdb/v1.8/tools/api/)).
>
> Suppose there are two servers: `influxdb-data-01` and `influxdb-data-02`.

**Ports**: Data nodes communicate over ports `8088`, `8089`, and `8091`.

#### 1. Add appropriate DNS entries for each of your servers

> **Note**: If you only want to use the IP address instead of the hostname, skip the current step and go to step 2.

Ensure that your servers' hostnames and IP addresses are added to your network’s DNS environment.

> **Verification steps**:
>
> Before proceeding with the installation, verify on each server that the other servers are resolvable. Here is an example set of shell commands using `ping`:
> ```
> ping -qc 1 influxdb-data-01
> ping -qc 1 influxdb-data-02
> ```

#### 2. Edit the configuration file

In `/etc/influxdb/influxdb.conf`:

* Uncomment `hostname` and set to the full hostname of the data node.

```
hostname="<influxdb-data-0x>"
```

> **Note**: Setting `hostname` to an IP address also works well.

#### 3. Start the data service

Start the data service on server `influxdb-data-01` and `influxdb-data-02` respectively

```
/usr/bin/influxd -config /etc/influxdb/influxdb.conf
```

#### 4. Join the data nodes to the cluster

> You should join your data nodes to the cluster only when you are adding a brand new node, either during the initial creation of your cluster or when growing the number of data nodes.
> If you are replacing an existing data node with `influxd-ctl update-data`, skip the rest of this guide.

Run the `add-data` command once and only once for each data node you are joining to the cluster:

```
influxd-ctl add-data influxdb-data-01:8088
influxd-ctl add-data influxdb-data-02:8088
```

The expected output is:

```
Added data node y at influxdb-data-0x:8088
```

> **Verification steps**:
>
> Issue the following command on any meta node:
> ```
> influxd-ctl show
> ```
> The expected output is:
> ```
> Data Nodes
> ==========
> ID  TCP Address
> 4    influxdb-data-01:8088
> 5    influxdb-data-02:8088
>
> Meta Nodes
> ==========
> ID  TCP Address
> 1    influxdb-meta-01:8091
> 2    influxdb-meta-02:8091
> 3    influxdb-meta-03:8091
> ```

## 配置

### 配置集群

请参考

- [配置 InfluxDB 集群 / Configure InfluxDB Cluster clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/configuration/)
- [配置 InfluxDB 集群 Data 节点 / Configure InfluxDB Cluster data nodes](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/config-data-nodes/)
- [配置 InfluxDB 集群 Meta 节点 / Configure InfluxDB Cluster meta modes](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/config-meta-nodes/)

> **Note**: InfluxDB Cluster 的配置项几乎和 InfluxDB Enterprise 完全一样,
> 唯一的差别是，InfluxDB Cluster 使用 `[coordinator]` 配置项, 而 InfluxDB Enterprise 使用 `[cluster]`.

### 尚未支持的配置项

相比于 InfluxDB Enterprise，下列配置项目前尚未支持，未来将逐渐得到支持.

Data 节点:
```
gossip-frequency
[meta]
  meta-insecure-tls
  meta-auth-enabled
  meta-internal-shared-secret
[coordinator]
  dial-timeout
  pool-max-idle-streams
  pool-max-idle-time
  allow-out-of-order-writes
  shard-reader-timeout
  https-enabled
  https-certificate
  https-private-key
  https-insecure-tls
[monitor]
  remote-collect-interval
[hinted-handoff]
  retry-concurrency
  retry-rate-limit
  batch-size
  max-writes-pending
[anti-entropy]
  enabled
  check-interval
  max-fetch
  max-sync
  auto-repair-missing
```

Meta 节点:
```
[meta]
  auth-enabled
  ldap-allowed
  https-insecure-tls
  data-insecure-tls
  gossip-frequency
  announcement-expiration
  consensus-timeout
  shared-secret
  internal-shared-secret
```

## 管理指南

### 迁移 InfluxDB OSS 到 InfluxDB Cluster

请参考: [迁移 InfluxDB OSS 到 InfluxDB Cluster / Migrate InfluxDB OSS instances to InfluxDB Cluster clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/guides/migration/)

### 更换集群节点

请参考: [更换集群节点 / Replace InfluxDB Cluster cluster meta nodes and data nodes](https://docs.influxdata.com/enterprise_influxdb/v1.8/guides/replacing-nodes/)

### 重新平衡集群

> **注意：尚不支持**

请参考: [重新平衡集群 / Rebalance InfluxDB Cluster clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/guides/rebalance/)

### 硬件数量评估指南

请参考: [硬件数量评估指南 / Hardware sizing guidelines](https://docs.influxdata.com/enterprise_influxdb/v1.8/guides/hardware_sizing/)

### 开启 HTTPS

> **注意：有限支持**，更多信息请参考 [尚未支持的配置项](#尚未支持的配置项)

请参考: [开启 HTTPS / Enable HTTPS for InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1.8/guides/https_setup/)

### 管理集群

> **注意：有限支持**，`influxd-ctl` 当前仅支持 `add-data`，`add-meta`，`remove-data`，`remove-meta`，`show`，`update-data`

请参考: [管理集群 / Manage InfluxDB Cluster clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/cluster-commands/)

### 升级集群

请参考: [升级集群 / Upgrade InfluxDB Cluster clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/upgrading/)

### 使用反熵（Anti-entropy）服务

> **注意：尚不支持**

请参考: [使用反熵（Anti-entropy）服务 / Use Anti-Entropy service in InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/anti-entropy/)

### 备份和还原

> **注意：尚不支持**

请参考: [备份和还原 / Back up and restore InfluxDB Cluster clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/backup-and-restore/)

### 日志和跟踪

请参考: [日志和跟踪 / Log and trace InfluxDB Cluster operations](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/logs/)

### 重命名主机

请参考: [重命名主机 / Rename hosts in InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/renaming/)

## 相关项目

| 项目                                                                             | Stars                                                                                        | 描述                                                      | 评价                                                                                                                  |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| [chengshiwen/influxdb-cluster](https://github.com/chengshiwen/influxdb-cluster) | ![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=) | InfluxDB Cluster for replacing InfluxDB Enterprise        | 几乎与 InfluxDB Enterprise 一模一样，高质量且精简的代码、没有 bugs，易于维护并保持与 InfluxDB 上游代码同步升级，**生产环境已就绪** |
| [freetsdb/freetsdb](https://github.com/freetsdb/freetsdb)                       | ![GitHub stars](https://img.shields.io/github/stars/freetsdb/freetsdb.svg?label=)            | Open-Source replacement for InfluxDB Enterprise           | 低质量且复杂的代码（见**注 1**），基于 Influxdb 1.7.4，难以维护，无法保持与 InfluxDB 上游代码同步升级，**生产环境尚未就绪**        |
| [influxdata/influxdb-relay](https://github.com/influxdata/influxdb-relay)       | ![GitHub stars](https://img.shields.io/github/stars/influxdata/influxdb-relay.svg?label=)    | Service to replicate InfluxDB data for high availability  | 官方出品，已长期不维护，缺少很多功能，例如不支持数据分片（见**注 2**）                                                         |
| [shell909090/influx-proxy](https://github.com/shell909090/influx-proxy)         | ![GitHub stars](https://img.shields.io/github/stars/shell909090/influx-proxy.svg?label=)     | High availability proxy layer to InfluxDB by InfluxData   | 饿了么出品，受 influxdb-relay 启发，已长期不维护，缺少一些功能（见**注 2**）                                                  |
| [chengshiwen/influx-proxy](https://github.com/chengshiwen/influx-proxy)         | ![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influx-proxy.svg?label=)     | InfluxDB Proxy with High Availability and Consistent Hash | Forked 于 shell909090/influx-proxy，支持更多功能，具有高可用性、一致性哈希（参见**注 2**），**生产环境已就绪**                  |
| [spring-avengers/influx-proxy](https://github.com/spring-avengers/influx-proxy) | ![GitHub stars](https://img.shields.io/github/stars/spring-avengers/influx-proxy.svg?label=) | A proxy for InfluxDB like codis                           | 已长期不维护，很多功能缺失，**生产环境尚未就绪**                                                                             |
| [derek0377/influxdb-cluster](https://github.com/derek0377/influxdb-cluster)     | ![GitHub stars](https://img.shields.io/github/stars/derek0377/influxdb-cluster.svg?label=)   | InfluxDB cluster proxy like codis                         | 已长期不维护，很多功能缺失，**生产环境尚未就绪**                                                                             |
| [jasonjoo2010/chronus](https://github.com/jasonjoo2010/chronus)                 | ![GitHub stars](https://img.shields.io/github/stars/jasonjoo2010/chronus.svg?label=)         | InfluxDB cluster based on version 1.8.3                   | 程序设计和行为不同于 InfluxDB Enterprise，很多功能缺失，**生产环境尚未就绪**                                                  |

> **注 1**: [freetsdb/freetsdb/issues/7](https://github.com/freetsdb/freetsdb/issues/7), [freetsdb/freetsdb/issues/8](https://github.com/freetsdb/freetsdb/issues/8), [freetsdb/freetsdb/issues/9](https://github.com/freetsdb/freetsdb/issues/9)
>
> **注 2**: [shell909090/influx-proxy/issues/111](https://github.com/shell909090/influx-proxy/issues/111)

## 社区 & 交流

- Email: chengshiwen@apache.org
- [GitHub Issues](https://github.com/chengshiwen/influxdb-cluster/issues)
- [钉钉群](https://www.dingtalk.com): `41579095`
- [微信群](https://weixin.qq.com): 助手（微信号 `shiwen-asst`）将添加您到微信群
