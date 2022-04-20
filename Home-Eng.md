# InfluxDB Cluster Wiki Document

[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki)
[![EN doc](https://img.shields.io/badge/document-English-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki/Home-Eng)
[![LICENSE](https://img.shields.io/github/license/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/blob/master/LICENSE)
[![Releases](https://img.shields.io/github/v/release/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/releases)
![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=github%20stars&logo=github)
[![Docker pulls](https://img.shields.io/docker/pulls/chengshiwen/influxdb.svg)](https://hub.docker.com/r/chengshiwen/influxdb)

## TOC

- [TOC](#TOC)
  - [Architecture](#Architecture)

## Architecture

![architecture.png](https://iili.io/Vw1XTB.png)

Network Architecture:

![network-architecture](https://docs.influxdata.com/img/enterprise/1-8-network-diagram.png)

## Deployment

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

## Configuration

### Configure Cluster

Please refer to

- [Configure InfluxDB Enterprise clusters](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/configuration/)
- [Configure InfluxDB Enterprise data nodes](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/config-data-nodes/)
- [Configure InfluxDB Enterprise meta modes](https://docs.influxdata.com/enterprise_influxdb/v1.8/administration/config-meta-nodes/)

> **Note**: The configuration of InfluxDB Cluster is almost the same as that of InfluxDB Enterprise,
> The only difference is that InfluxDB Cluster uses `[coordinator]` setting, while InfluxDB Enterprise uses `[cluster]`.

### Unsupported settings

Compared with InfluxDB Enterprise, the following configuration settings are not currently supported, and will be gradually supported in the future.

Data node:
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

Meta node:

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

## Community & Communication

- Email: chengshiwen@apache.org
- [GitHub Issues](https://github.com/chengshiwen/influxdb-cluster/issues)
- [DingTalk Group](https://page.dingtalk.com/wow/dingtalk/act/en-home): TBD (Chinese)
