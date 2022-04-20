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

![architecture.png](https://iili.io/Vw1XTB.png)

网络架构图：

![network-architecture](https://docs.influxdata.com/img/enterprise/1-8-network-diagram.png)

## 概念

## Docker 快速开始

### Start cluster by docker compose

Download [docker-compose.yml](https://github.com/chengshiwen/influxdb-cluster/tree/master/docker/quick/docker-compose.yml) in [docker/quick](https://github.com/chengshiwen/influxdb-cluster/tree/master/docker/quick)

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

### Create your first database

```
curl -XPOST "http://influxdb-data-01:8086/query" --data-urlencode "q=CREATE DATABASE mydb"
```

### Insert some data
```
curl -XPOST "http://influxdb-data-01:8086/write?db=mydb" \
-d 'cpu,host=server01,region=uswest load=42 1434055562000000000'

curl -XPOST "http://influxdb-data-02:8086/write?db=mydb" \
-d 'cpu,host=server02,region=uswest load=78 1434055562000000000'

curl -XPOST "http://influxdb-data-02:8086/write?db=mydb" \
-d 'cpu,host=server03,region=useast load=15.4 1434055562000000000'
```

### Query for the data
```
curl -G "http://influxdb-data-02:8086/query?pretty=true" --data-urlencode "db=mydb" \
--data-urlencode "q=SELECT * FROM cpu WHERE host='server01' AND time < now() - 1d"
```

### Analyze the data
```
curl -G "http://influxdb-data-02:8086/query?pretty=true" --data-urlencode "db=mydb" \
--data-urlencode "q=SELECT mean(load) FROM cpu WHERE region='uswest'"
```

## 安装

### Meta node setup

The Production Installation process sets up three meta nodes, with each meta node running on its own server.

InfluxDB Cluster requires at least three meta nodes and an odd number of meta nodes for high availability and redundancy.

> Suppose there are three servers: `influxdb-meta-01`, `influxdb-meta-02` and `influxdb-meta-03`.

> To start the cluster with a single meta node, pass the `-single-server` flag when starting the single meta node.

#### Edit the configuration file

In `/etc/influxdb/influxdb-meta.conf`:

* Uncomment `hostname` and set to the full hostname of the meta node.

```
hostname="<influxdb-meta-0x>"
```

#### Start the meta services

Start the meta service on server `influxdb-meta-01`, `influxdb-meta-02` and `influxdb-meta-03` respectively

```
/usr/bin/influxd-meta -config /etc/influxdb/influxdb-meta.conf
```

#### Join the meta nodes to the cluster

From one and only one meta node, join all meta nodes including itself. In our example, from `influxdb-meta-01`, run:

```
influxd-ctl add-meta influxdb-meta-01:8091
influxd-ctl add-meta influxdb-meta-02:8091
influxd-ctl add-meta influxdb-meta-03:8091
```

### Data node setup

The Production Installation process sets up two data nodes and each data node runs on its own server.

InfluxDB Cluster requires at least two data nodes for high availability and redundancy.

> Suppose there are two servers: `influxdb-data-01` and `influxdb-data-02`.

> Load balancer: InfluxDB Cluster does not function as a load balancer.
> You will need to configure your own load balancer to send client traffic to the data nodes on port 8086 (the default port for the [HTTP API](https://docs.influxdata.com/influxdb/v1.8/tools/api/)).

#### Edit the configuration file

In `/etc/influxdb/influxdb.conf`:

* Uncomment `hostname` at the top of the file and set it to the full hostname of the data node.

```
hostname="<influxdb-data-0x>"
```

#### Start the data service

Start the data service on server `influxdb-data-01` and `influxdb-data-02` respectively

```
/usr/bin/influxd -config /etc/influxdb/influxdb.conf
```

#### Join the data nodes to the cluster

Run the `add-data` command once and only once for each data node you are joining to the cluster:

```
influxd-ctl add-data influxdb-data-01:8088
influxd-ctl add-data influxdb-data-02:8088
```

## 配置

### 配置集群

请参考

- [Configure InfluxDB Enterprise clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/configuration/)
- [Configure InfluxDB Enterprise data nodes](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/config-data-nodes/)
- [Configure InfluxDB Enterprise meta modes](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/config-meta-nodes/)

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

## 相关项目

## 社区 & 交流

- Email: chengshiwen@apache.org
- [GitHub Issues](https://github.com/chengshiwen/influxdb-cluster/issues)
- [钉钉群](https://www.dingtalk.com): 待定
