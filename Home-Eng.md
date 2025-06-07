# InfluxDB Cluster Wiki Document

[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki)
[![EN doc](https://img.shields.io/badge/document-English-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki/Home-Eng)
[![LICENSE](https://img.shields.io/github/license/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/blob/master/LICENSE)
[![Releases](https://img.shields.io/github/v/release/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/releases)
![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=github%20stars&logo=github)
[![Docker pulls](https://img.shields.io/docker/pulls/chengshiwen/influxdb.svg)](https://hub.docker.com/r/chengshiwen/influxdb)

InfluxDB Cluster - An Open-Source Distributed Time Series Database, Open Source Alternative to InfluxDB Enterprise

🎉🎉 InfluxDB Cluster has now become an officially recommended solution by Huawei Cloud, please refer to [Huawei Cloud Highly Available InfluxDB-Cluster Solution](https://www.huaweicloud.com/solution/implementations/ha-influxdb-cluster.html) and [Huawei Cloud HAIC Solution Documentation](https://support.huaweicloud.com/haic-ctf/ctf-haic.pdf)

## TOC

- [TOC](#TOC)
  - [Introduction](#introduction)
  - [Features](#features)
  - [Architecture](#architecture)
  - [Concepts](#concepts)
  - [Docker Quickstart](#docker-quickstart)
  - [Kubernetes & Helm Chart](#kubernetes--helm-chart)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Query](#query)
  - [Write](#write)
  - [HTTP Endpoint](#http-endpoint)
  - [Web UI & GUI](#web-ui--gui)
  - [Basic Guides](#basic-guides)
  - [Administration Guides](#administration-guides)
  - [Troubleshoot](#troubleshoot)
  - [Release Notes](#release-notes)
  - [Development Plans](#development-plans)
  - [Related Projects](#related-projects)
  - [Community & Communication](#community--communication)

## Introduction

InfluxDB Cluster is an open source **time series database** with **no external dependencies**. It's useful for recording metrics, events, and performing analytics.

InfluxDB Cluster is inspired by [InfluxDB Enterprise](https://docs.influxdata.com/enterprise_influxdb/v1/), [InfluxDB v1.8.10](https://github.com/influxdata/influxdb/tree/v1.8.10) and [InfluxDB v0.11.1](https://github.com/influxdata/influxdb/tree/v0.11.1), aiming to replace InfluxDB Enterprise.

InfluxDB Cluster is easy to maintain, and can be updated in real time with upstream [InfluxDB 1.x](https://github.com/influxdata/influxdb/tree/master-1.x).

## Features

- Built-in [HTTP API](https://docs.influxdata.com/enterprise_influxdb/v1/guides/write_data/) so you don't have to write any server side code to get up and running.
- Data can be tagged, allowing very flexible querying.
- SQL-like query language.
- Clustering is supported out of the box, so that you can scale horizontally to handle your data. **Clustering is currently in production state.**
- Simple to install and manage, and fast to get data in and out.
- It aims to answer queries in real-time. That means every data point is indexed as it comes in and is immediately available in queries that should return in < 100ms.

## Architecture

An InfluxDB Cluster installation consists of two separate groups of processes: data nodes and meta nodes. Communication within a cluster looks like this:

![architecture.png](https://github.com/chengshiwen/influxdb-cluster/wiki/image/architecture.png)

Network Architecture:

![network-architecture](https://docs.influxdata.com/img/enterprise/1-8-network-diagram.png)

The meta nodes communicate with each other via a TCP protocol and the Raft consensus protocol that all use port `8089` by default. This port must be reachable between the meta nodes. The meta nodes also expose an HTTP API bound to port `8091` by default that the `influxd-ctl` command uses.

Data nodes communicate with each other through a TCP protocol that is bound to port `8088`. Data nodes communicate with the meta nodes through their HTTP API bound to `8091`. These ports must be reachable between the meta and data nodes.

Within a cluster, all meta nodes must communicate with all other meta nodes. All data nodes must communicate with all other data nodes and all meta nodes.

## Concepts

### Clustering

Please refer to: [Clustering](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/). Especially, look out for

- [Where data lives](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#where-data-lives)
- [Optimal server counts](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#optimal-server-counts)
- [Writes in a cluster](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#writes-in-a-cluster): [Shard groups](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#shard-groups), [Write consistency](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#write-consistency), [Hinted handoff](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#hinted-handoff)
- [Queries in a cluster](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#queries-in-a-cluster)

### Glossary

Please refer to: [Glossary](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/glossary/). Especially, look out for

- [replication factor](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/glossary/#replication-factor-rf)

### Design & Layout

Please refer to:

- [InfluxDB design insights and tradeoffs](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/insights_tradeoffs/)
- [InfluxDB file system layout](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/file-system-layout/)

## Docker Quickstart

### Start cluster by docker compose

Download [docker-compose.yml](https://github.com/chengshiwen/influxdb-cluster/tree/master/docker/quick/docker-compose.yml), then start 3 meta nodes and 2 data nodes by `docker-compose`:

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

Stop and remove them when they are no longer in use:

```
docker-compose down -v
```

**Note**: To persist data in containers, be sure to mount the directories `/etc/influxdb` and `/var/lib/influxdb` for all meta and data nodes.

### Create your first database

```
curl -XPOST "http://influxdb-data-01:8086/query" --data-urlencode "q=CREATE DATABASE mydb WITH REPLICATION 2"
```

### Insert some data

```
curl -XPOST "http://influxdb-data-01:8086/write?db=mydb" \
-d 'cpu,host=server01,region=uswest load=42 1434055562000000000'

curl -XPOST "http://influxdb-data-02:8086/write?db=mydb&consistency=all" \
-d 'cpu,host=server02,region=uswest load=78 1434055562000000000'

curl -XPOST "http://influxdb-data-02:8086/write?db=mydb&consistency=quorum" \
-d 'cpu,host=server03,region=useast load=15.4 1434055562000000000'
```

> **Note**: `consistency=[any,one,quorum,all]` sets the write consistency for the point. `consistency` is `one` if you do not specify consistency. See the [Write consistency](https://docs.influxdata.com/enterprise_influxdb/v1/concepts/clustering/#write-consistency) for detailed descriptions of each consistency option.
>
> `any`: return success to the client as soon as any node has responded with a write success, or the receiving node has written the data to its hinted handoff queue.
>
> `one`: return success to the client as soon as any node has responded with a write success, but not if the write is only in hinted handoff.
>
> `quorum`: return success when a majority of nodes (more than half of replication factor) return success. This option is only useful if the replication factor is greater than 2, otherwise it is equivalent to `all`.
>
> `all`: return success only when all nodes return success.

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

## Kubernetes & Helm Chart

Visit: https://github.com/influxtsdb/helm-charts/tree/master/charts/influxdb-cluster

Download InfluxDB Cluster Helm chart, then run:

```
helm install influxdb-cluster ./influxdb-cluster
```

A release named influxdb-cluster will be started.

**Note**: To persist data in containers, be sure to mount the directory `/var/lib/influxdb` to PVCs for all meta and data nodes.

## Installation

We recommend installing InfluxDB Cluster using one of the [pre-built releases](https://github.com/chengshiwen/influxdb-cluster/releases).

Complete the following steps to install an InfluxDB Cluster in your own environment:

> **Note**: The installation of InfluxDB Cluster is exactly the same as that of InfluxDB Enterprise, please refer to [Install an InfluxDB Enterprise cluster](https://docs.influxdata.com/enterprise_influxdb/v1/introduction/installation/).

### Meta node setup

#### 0. Setup description and requirements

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
> Before proceeding with the installation, verify on each meta and data server that the other servers are resolvable. Here is an example set of shell commands using `ping`:
> ```
> ping -qc 1 influxdb-meta-01
> ping -qc 1 influxdb-meta-02
> ping -qc 1 influxdb-meta-03
> ```

#### 2. Edit the configuration file

In `/etc/influxdb/influxdb-meta.conf`:

* Uncomment `hostname` and set to the full hostname of the meta node.

```
hostname="influxdb-meta-0x"
```

> **Note**: If you only want to use the IP address instead of the hostname, you must set `hostname` to an IP address.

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

> **Note**: If you only want to use the IP address instead of the hostname, then you should add the [`-bind`](https://github.com/chengshiwen/influxdb-cluster/wiki/Manage-Clusters#--bind-hostnameport-) option to specify the binding HTTP address of the meta node to be connected (the default value is `localhost:8091`), execute:
> ```
> influxd-ctl -bind meta-01-ip:8091 add-meta meta-01-ip:8091
> influxd-ctl -bind meta-01-ip:8091 add-meta meta-02-ip:8091
> influxd-ctl -bind meta-01-ip:8091 add-meta meta-03-ip:8091
> influxd-ctl -bind meta-01-ip:8091 show
> ```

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
> ID  TCP Address  Version
>
> Meta Nodes
> ==========
> ID  TCP Address            Version
> 1   influxdb-meta-01:8091  1.8.11-c1.2.0
> 2   influxdb-meta-02:8091  1.8.11-c1.2.0
> 3   influxdb-meta-03:8091  1.8.11-c1.2.0
> ```

### Data node setup

#### 0. Setup description and requirements

The Production Installation process sets up two data nodes and each data node runs on its own server.

InfluxDB Cluster requires **at least two data nodes** for high availability and redundancy.

> **Note 1**: that there is no requirement for each data node to run on its own server. However, best practices are to deploy each data node on a dedicated server.
>
> **Note 2**: InfluxDB Cluster does not function as a load balancer. You will need to configure your own load balancer to send client traffic to the data nodes on port `8086` (the default port for the [HTTP API](https://docs.influxdata.com/enterprise_influxdb/v1/tools/api/)).
>
> Suppose there are two servers: `influxdb-data-01` and `influxdb-data-02`.

**Ports**: Data nodes communicate over ports `8088`, `8089`, and `8091`.

#### 1. Add appropriate DNS entries for each of your servers

> **Note**: If you only want to use the IP address instead of the hostname, skip the current step and go to step 2.

Ensure that your servers' hostnames and IP addresses are added to your network’s DNS environment.

> **Verification steps**:
>
> Before proceeding with the installation, verify on each meta and data server that the other servers are resolvable. Here is an example set of shell commands using `ping`:
> ```
> ping -qc 1 influxdb-data-01
> ping -qc 1 influxdb-data-02
> ```

#### 2. Edit the configuration file

In `/etc/influxdb/influxdb.conf`:

* Uncomment `hostname` and set to the full hostname of the data node.

```
hostname="influxdb-data-0x"
```

> **Note**: If you only want to use the IP address instead of the hostname, you must set `hostname` to an IP address.

#### 3. Start the data service

Start the data service on server `influxdb-data-01` and `influxdb-data-02` respectively

```
/usr/bin/influxd -config /etc/influxdb/influxdb.conf
```

> **Note**: It is normal for `Failed to create storage`, `failed to store statistics` or `meta service unavailable` logs to appear before the data node is not joined to the cluster.

#### 4. Join the data nodes to the cluster

> You should join your data nodes to the cluster only when you are adding a brand new node, either during the initial creation of your cluster or when growing the number of data nodes.
> If you are replacing an existing data node with `influxd-ctl update-data`, skip the rest of this step.

Run the `add-data` command once and only once for each data node you are joining to the cluster:

```
influxd-ctl add-data influxdb-data-01:8088
influxd-ctl add-data influxdb-data-02:8088
```

> **Note**: If you are on a data node, then you should add the [`-bind`](https://github.com/chengshiwen/influxdb-cluster/wiki/Manage-Clusters#--bind-hostnameport-) option to specify the binding address of the meta node to be connected (the default value is `localhost:8091`), execute:
> ```
> influxd-ctl -bind influxdb-meta-01:8091 add-data influxdb-data-01:8088
> influxd-ctl -bind influxdb-meta-01:8091 add-data influxdb-data-02:8088
> influxd-ctl -bind influxdb-meta-01:8091 show
> ```
> **Note**: If you only want to use the IP address instead of the hostname, then you should add the [`-bind`](https://github.com/chengshiwen/influxdb-cluster/wiki/Manage-Clusters#--bind-hostnameport-) option to specify the binding HTTP address of the meta node to be connected (the default value is `localhost:8091`), execute:
> ```
> influxd-ctl -bind meta-01-ip:8091 add-data data-01-ip:8088
> influxd-ctl -bind meta-01-ip:8091 add-data data-02-ip:8088
> influxd-ctl -bind meta-01-ip:8091 show
> ```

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
> ID  TCP Address            Version
> 4   influxdb-data-01:8088  1.8.11-c1.2.0
> 5   influxdb-data-02:8088  1.8.11-c1.2.0
>
> Meta Nodes
> ==========
> ID  TCP Address            Version
> 1   influxdb-meta-01:8091  1.8.11-c1.2.0
> 2   influxdb-meta-02:8091  1.8.11-c1.2.0
> 3   influxdb-meta-03:8091  1.8.11-c1.2.0
> ```

## Configuration

### Configure Cluster

Please refer to

- [Configure InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/configuration/)
- [Configure InfluxDB Cluster data nodes](https://docs.influxdata.com/enterprise_influxdb/v1/administration/config-data-nodes/)
- [Configure InfluxDB Cluster meta modes](https://docs.influxdata.com/enterprise_influxdb/v1/administration/config-meta-nodes/)

> **Note**: The configuration of InfluxDB Cluster is almost the same as that of InfluxDB Enterprise,
> The only difference is that InfluxDB Cluster uses `[coordinator]` setting, while InfluxDB Enterprise uses `[cluster]`

### Key Settings

Please refer to [Configure Key Settings](https://github.com/chengshiwen/influxdb-cluster/wiki/Configure-Key-Settings)

### Unsupported Settings

Compared with InfluxDB Enterprise, the following configuration settings are not currently supported, and will be gradually supported in the future

Data node:
```
[monitor]
  remote-collect-interval
[hinted-handoff]
  retry-concurrency
  batch-size
[anti-entropy]
  max-fetch
  max-sync
  auto-repair-missing
```

Meta node:
```
[meta]
  ldap-allowed
  consensus-timeout
```

## Query

### InfluxQL

Please refer to: [Influx Query Language (InfluxQL)](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/)

### Flux

Please refer to: [Flux data scripting language](https://docs.influxdata.com/enterprise_influxdb/v1/flux/)

## Write

Please refer to: [Write line protocols in InfluxDB](https://docs.influxdata.com/enterprise_influxdb/v1/write_protocols/)

## HTTP Endpoint

### Data Node HTTP Endpoint

#### /query HTTP endpoint

Please refer to: [/query HTTP endpoint](https://docs.influxdata.com/enterprise_influxdb/v1/tools/api/#query-http-endpoint)

#### /write HTTP endpoint

Please refer to: [/write HTTP endpoint](https://docs.influxdata.com/enterprise_influxdb/v1/tools/api/#write-http-endpoint)

#### /api/v2/query HTTP endpoint

Please refer to: [/api/v2/query HTTP endpoint](https://docs.influxdata.com/enterprise_influxdb/v1/tools/api/#apiv2query-http-endpoint)

#### /api/v2/write HTTP endpoint

Please refer to: [/api/v2/write HTTP endpoint](https://docs.influxdata.com/enterprise_influxdb/v1/tools/api/#apiv2write-http-endpoint)

## Web UI & GUI

### Web UI

- [Chronograf](https://docs.influxdata.com/chronograf/): Chronograf is InfluxData’s open source web application
- [InfluxDB Admin](https://github.com/influxtsdb/influxdb-admin): The earlier InfluxDB's [Web Admin Interface](https://archive.docs.influxdata.com/influxdb/v1.2/tools/web_admin/), which was removed from InfluxDB v1.3
- [Time Series Admin](https://github.com/timeseriesadmin/timeseriesadmin): Administration panel and querying interface for InfluxDB databases (Electron app / Docker container)
- [influxdb-ui](https://github.com/danesparza/influxdb-ui): A simple UI for InfluxDB

### GUI

- [InfluxDB Studio](https://github.com/CymaticLabs/InfluxDBStudio): InfluxDB Studio is a desktop UI management tool for the InfluxDB time series database
- [Time Series Admin](https://github.com/timeseriesadmin/timeseriesadmin): Administration panel and querying interface for InfluxDB databases (Electron app / Docker container)
- [InfluxDB WorkBench](https://github.com/JorgeMaker/InfluxDBWorkBench): InfluxDB WorkBench is a GUI tool for the InfluxDB database written in Java that runs on Windows , Mac OS X and Unix/Linux
- [InfluxDB-GUI](https://github.com/peterchenhdu/influxdb-gui): The free InfluxDB GUI provides users with an intuitive and easy-to-use database management and operation experience
- [InfluxGUI](https://github.com/Atihinen/influxgui): Standalone GUI for InfluxDB for debugging and verify Influx Query
- [InfluxDB GUI](https://github.com/rosemaryzj/influxdb_gui): InfluxDB GUI tool developed based on Tauri

## Basic Guides

### Migrate InfluxDB OSS to InfluxDB Cluster

Please refer to: [Migrate InfluxDB OSS instances to InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/guides/migration/)

### Write data with the InfluxDB API

Please refer to: [Write data with the InfluxDB API](https://docs.influxdata.com/enterprise_influxdb/v1/guides/write_data/)

### Query data with the InfluxDB API

Please refer to: [Query data with the InfluxDB API](https://docs.influxdata.com/enterprise_influxdb/v1/guides/query_data/)

### Authenticate requests to InfluxDB Cluster

Please refer to: [Authenticate requests to InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/guides/authenticate/)

### Downsample and retain data

Please refer to: [Downsample and retain data](https://docs.influxdata.com/enterprise_influxdb/v1/guides/downsample_and_retain/)

### Hardware sizing guidelines

Please refer to: [Hardware sizing guidelines](https://docs.influxdata.com/enterprise_influxdb/v1/guides/hardware_sizing/)

### Calculate percentages in a query

Please refer to: [Calculate percentages in a query](https://docs.influxdata.com/enterprise_influxdb/v1/guides/calculate_percentages/)

## Administration Guides

### Configure authentication

Please refer to: [Configure authentication](https://docs.influxdata.com/enterprise_influxdb/v1/administration/configure/security/authentication/)

### Configure HTTPS over TLS

Please refer to: [Configure HTTPS over TLS](https://docs.influxdata.com/enterprise_influxdb/v1/administration/configure/security/enable_tls/)

### Configure TCP and UDP ports

Please refer to: [Configure TCP and UDP ports used in InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/configure/ports/)

### Manage clusters

> **Note: Limited support**, `influxd-ctl` already supports 13 commands, the remaining 7 commands `backup`, `restore`, `copy-shard-status`, `kill-copy-shard`, `node-labels`, `entropy`, `ldap` are not yet supported

Please refer to: [Manage InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/manage/clusters/)

### Replace nodes

Please refer to: [Replace InfluxDB Cluster meta nodes and data nodes](https://docs.influxdata.com/enterprise_influxdb/v1/administration/manage/clusters/replacing-nodes/)

### Rebalance clusters

Please refer to: [Rebalance InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/manage/clusters/rebalance/)

### Manage users and permissions

> **Note: Not yet supported**

Please refer to: [Manage users and permissions](https://docs.influxdata.com/enterprise_influxdb/v1/administration/manage/users-and-permissions/)

### Manage subscriptions

Please refer to: [Manage subscriptions in InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/manage/subscription-management/)

### Rename hosts

Please refer to: [Rename hosts in InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/manage/renaming/)

### Use Anti-entropy service

> **Note: Not yet supported**

Please refer to: [Use Anti-Entropy service in InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/configure/anti-entropy/)

### Backup and restore

> **Note: Limited support**, backup and restore (`influxd-ctl backup`, `influxd-ctl restore`) not yet supported

Please refer to: [Back up and restore InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/backup-and-restore/)

> **Note: Export and import supported** (`influx_inspect export`, `influx -import`)

Please refer to: [Exporting and importing data](https://docs.influxdata.com/enterprise_influxdb/v1/administration/backup-and-restore/#exporting-and-importing-data)

### Upgrade

Please refer to: [Upgrade InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/administration/upgrading/)

### Log and trace

Please refer to: [Log and trace InfluxDB Cluster operations](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/logs/)

### Tools

Please refer to: [InfluxDB Cluster tools](https://docs.influxdata.com/enterprise_influxdb/v1/tools/) ([influx](https://docs.influxdata.com/enterprise_influxdb/v1/tools/influx-cli/), [influxd](https://docs.influxdata.com/enterprise_influxdb/v1/tools/influxd/), [influxd-ctl](https://docs.influxdata.com/enterprise_influxdb/v1/tools/influxd-ctl/), [influx_inspect](https://docs.influxdata.com/enterprise_influxdb/v1/tools/influx_inspect/))

### Diagnostics

Please refer to: [Use InfluxQL for diagnostics](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/diagnostics/)

## Troubleshoot

Please refer to: [Troubleshoot InfluxDB Cluster](https://docs.influxdata.com/enterprise_influxdb/v1/troubleshooting/)

## Release Notes

Please refer to: [InfluxDB Cluster Releases](https://github.com/chengshiwen/influxdb-cluster/releases)

### v1.8.11-c1.2.0

- Apply important bug fixes from release [1.9](https://github.com/influxdata/influxdb/tree/1.9) to [1.11](https://github.com/influxdata/influxdb/tree/1.11)
- Fix known and security issues to improve security and stability

**Note**: Why does [v1.8.11](https://github.com/chengshiwen/influxdb/tree/1.8.11) exist?

> Because [v1.8.10](https://github.com/influxdata/influxdb/tree/v1.8.10) is the last version of 1.8 and has been out of maintenance for a long time.
> [v1.8.11](https://github.com/chengshiwen/influxdb/tree/1.8.11) is based on [v1.8.10](https://github.com/influxdata/influxdb/tree/v1.8.10), and applied important bug fixes from [1.9](https://github.com/influxdata/influxdb/tree/1.9) to [1.11](https://github.com/influxdata/influxdb/tree/1.11). For details of the commits, see https://github.com/chengshiwen/influxdb/compare/v1.8.10...1.8.11

## Development Plans

### v1.8.11-c1.2.1

- Backup and restore: `influxd-ctl backup` and `influxd-ctl restore` support
- Copy shard: `influxd-ctl copy-shard-status` and `influxd-ctl kill-copy-shard` support
- Hinted handoff: `retry-concurrency` and `batch-size` support to improve hinted handoff rewrite performance

### v1.8.11-c1.3.0

- Node labels: `influxd-ctl node-labels` support
- Anti-Entropy: Anti-Entropy service and `influxd-ctl entropy` support
- LDAP: `influxd-ctl ldap` support
- User and permission

### v1.11.8-c1.4.0

- Upgrade upstream to [v1.11.8](https://github.com/influxdata/influxdb/tree/v1.11.8), synchronized with [InfluxDB Enterprise 1.11](https://docs.influxdata.com/enterprise_influxdb/v1/about-the-project/release-notes/)

## Related Projects

| Project                                                                         | Stars                                                                                        | Description                                               | Comments                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [chengshiwen/influxdb-cluster](https://github.com/chengshiwen/influxdb-cluster) | ![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=) | Open Source Alternative to InfluxDB Enterprise            | Almost identical to InfluxDB Enterprise based on the latest InfluxDB 1.8.10, high quality and lean code with significantly fewer bugs, easy to maintain and keep up with the InfluxDB upstream, **ready for production**                         |
| [influxdata/influxdb-relay](https://github.com/influxdata/influxdb-relay)       | ![GitHub stars](https://img.shields.io/github/stars/influxdata/influxdb-relay.svg?label=)    | Service to replicate InfluxDB data for high availability  | Officially produced, but not maintained for a long time, many features are missing, like data sharding is not supported (See **Note 1**)                                                                                                         |
| [shell909090/influx-proxy](https://github.com/shell909090/influx-proxy)         | ![GitHub stars](https://img.shields.io/github/stars/shell909090/influx-proxy.svg?label=)     | High availability proxy layer to InfluxDB by InfluxData   | Ele.me produced, inspired by influxdb-relay, but not maintained for a long time, some features are missing (See **Note 1**)                                                                                                                      |
| [chengshiwen/influx-proxy](https://github.com/chengshiwen/influx-proxy)         | ![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influx-proxy.svg?label=)     | InfluxDB Proxy with High Availability and Consistent Hash | Forked from shell909090/influx-proxy, more features supported with high availability and consistent hash (See **Note 1**), **ready for production**                                                                                              |
| [freetsdb/freetsdb](https://github.com/freetsdb/freetsdb)                       | ![GitHub stars](https://img.shields.io/github/stars/freetsdb/freetsdb.svg?label=)            | Open-Source replacement for InfluxDB Enterprise           | Low quality and complex code with many bugs (See **Note 2**) based on InfluxDB 1.7.4, only **10%** of InfluxDB Cluster features are implemented, hard to maintain and unable to keep up with the InfluxDB upstream, **not ready for production** |
| [spring-avengers/influx-proxy](https://github.com/spring-avengers/influx-proxy) | ![GitHub stars](https://img.shields.io/github/stars/spring-avengers/influx-proxy.svg?label=) | A proxy for InfluxDB like codis                           | Not maintained for a long time, many features are missing, **not ready for production**                                                                                                                                                          |
| [derek0377/influxdb-cluster](https://github.com/derek0377/influxdb-cluster)     | ![GitHub stars](https://img.shields.io/github/stars/derek0377/influxdb-cluster.svg?label=)   | InfluxDB cluster proxy like codis                         | Not maintained for a long time, many features are missing, **not ready for production**                                                                                                                                                          |
| [jasonjoo2010/chronus](https://github.com/jasonjoo2010/chronus)                 | ![GitHub stars](https://img.shields.io/github/stars/jasonjoo2010/chronus.svg?label=)         | InfluxDB cluster based on version 1.8.3                   | Program design and behavior differ from InfluxDB Enterprise, many features are missing, **not ready for production**                                                                                                                             |

> **Note 1**: [shell909090/influx-proxy/issues/111](https://github.com/shell909090/influx-proxy/issues/111)
>
> **Note 2**: [freetsdb/freetsdb/issues/7](https://github.com/freetsdb/freetsdb/issues/7), [freetsdb/freetsdb/issues/8](https://github.com/freetsdb/freetsdb/issues/8), [freetsdb/freetsdb/issues/9](https://github.com/freetsdb/freetsdb/issues/9)

## Community & Communication

- Email: chengshiwen@apache.org
- [GitHub Issues](https://github.com/chengshiwen/influxdb-cluster/issues)
- [Slack](https://influxdbcluster.slack.com): Join the [Slack](https://influxdbcluster.slack.com) and communicate in channel `#general`
- [DingTalk Group](https://page.dingtalk.com/wow/dingtalk/act/en-home): `41579095` (Chinese)
- [WeChat Group](https://www.wechat.com/en): Scan the code directly to join the WeChat group, or add the broker (WeChat ID `qixiaozaizaizai`) who will add you into the group (Chinese)

<img src="https://github.com/chengshiwen/influxdb-cluster/wiki/image/wechat-group-eng.jpg" alt="wechat-group-eng" width="350">
