# 管理集群

[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki)
[![EN doc](https://img.shields.io/badge/document-English-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki/Home-Eng)
[![LICENSE](https://img.shields.io/github/license/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/blob/master/LICENSE)
[![Releases](https://img.shields.io/github/v/release/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/releases)
![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=github%20stars&logo=github)
[![Docker pulls](https://img.shields.io/docker/pulls/chengshiwen/influxdb.svg)](https://hub.docker.com/r/chengshiwen/influxdb)

InfluxDB Cluster 包括两个用于与集群交互和管理的实用工具

- `influxd-ctl` 工具提供用于管理 InfluxDB Cluster 集群的命令，`influxd-ctl` 可用于所有 Meta 节点。
- `influx` 工具用于与数据交互和管理数据，`influx` 可用于所有 Data 节点，更多信息请参考官方文档 [Using influx](https://docs.influxdata.com/influxdb/v1.8/tools/shell/)

以下仅介绍 `influxd-ctl` 集群管理实用工具：

目录：

- [语法](#语法)
- [全局选项](#全局选项)
  - [`-bind`](#--bind-hostnameport-)
  - [`-bind-tls`](#--bind-tls-)
  - [`-k`](#--k-)
- [命令](#命令)
  - [`add-data`](#add-data)
  - [`add-meta`](#add-meta)
  - [`remove-data`](#remove-data)
  - [`remove-meta`](#remove-meta)
  - [`show`](#show)
  - [`update-data`](#update-data)

## 语法

```
influxd-ctl [ global-options ] <command> [ arguments ]
```

## 全局选项

可选参数在括号中

#### [ `-bind <hostname>:<port>` ]

指定要连接的 Meta 节点的绑定 HTTP 地址，默认值为 `localhost:8091`。

#### [ `-bind-tls` ]

使用 TLS。如果您启用了 HTTPS，则必须使用此参数才能连接到 Meta 节点。

#### [ `-k` ]

跳过证书验证；将此参数与自签名证书一起使用。如果未指定 `-bind-tls`，则忽略 `-k`。

### 示例

以下示例使用 `influxd-ctl` 工具的 `show` 命令：

#### 绑定到远程 Meta 节点

```
influxd-ctl -bind meta-node-02:8091 show
```

## 命令

### `add-data`

将 Data 节点添加到集群。默认情况下，`influxd-ctl` 将指定的 Data 节点添加到本地 Meta 节点的集群中。在执行 InfluxDB Cluster 集群的生产环境安装时，使用 `add-data` 命令。

#### 语法

```
influxd-ctl add-data <data-node-TCP-bind-address>
```

#### 示例

##### 使用本地 Meta 节点将 Data 节点添加到集群

在以下示例中，`add-data` 命令连接在 `localhost:8091` 上运行的本地 Meta 节点，并将 Data 节点添加到该 Meta 节点的集群。Data 节点具有主机名 `cluster-data-node` 并在端口 `8088` 上运行。

```
$ influxd-ctl add-data cluster-data-node:8088

Added data node 3 at cluster-data-node:8088
```

##### 使用远程 Meta 节点将 Data节点添加到集群

在以下示例中，该命令连接在 `cluster-meta-node-01:8091` 上运行的 Meta 节点，并将 Data 节点添加到该 Meta 节点的集群。Data 节点具有主机名 `cluster-data-node` 并在端口 `8088` 上运行。

```
$ influxd-ctl -bind cluster-meta-node-01:8091 add-data cluster-data-node:8088

Added data node 3 at cluster-data-node:8088
```

### `add-meta`

将 Meta 节点添加到集群。默认情况下，`influxd-ctl` 将指定的 Meta 节点添加到本地 Meta 节点的集群中。执行 InfluxDB Cluster 集群的生产环境安装时，使用 `add-meta` 命令。

#### 语法

```
influxd-ctl add-meta <meta-node-HTTP-bind-address>
```

#### 示例

##### 使用本地 Meta 节点将 Meta 节点添加到集群

在以下示例中，`add-meta` 命令连接在 `localhost:8091` 上运行的本地 Meta 节点，并将 Meta 节点添加到该本地 Meta 节点的集群中。添加的 Meta 节点具有主机名 `cluster-meta-node-03` 并在端口 `8091` 上运行。

```
$ influxd-ctl add-meta cluster-meta-node-03:8091

Added meta node 3 at cluster-meta-node:8091
```

##### 使用远程 Meta 节点将 Meta 节点添加到集群

在以下示例中，`add-meta` 命令连接在 `cluster-meta-node-01:8091` 处运行的 Meta 节点，并将 Meta 节点添加到该 Meta 节点的集群。添加的 Meta 节点具有主机名 `cluster-meta-node-03` 并在端口 `8091` 上运行。

```
$ influxd-ctl -bind cluster-meta-node-01:8091 add-meta cluster-meta-node-03:8091

Added meta node 3 at cluster-meta-node-03:8091
```

### `remove-data`

从集群中删除 Data 节点。如果您在生产环境安装过程设置 InfluxDB Cluster 集群，请使用 `remove-data` 命令。

> `remove-data` 参数是破坏性的；它擦除指定 Data 节点中的所有数据。仅当您想从集群中永久删除 Data 节点时才使用 `remove-data`。

#### 语法

```
influxd-ctl remove-data [ -force ] <data-node-TCP-bind-address>
```

#### 参数

可选参数在括号中

##### [ `-force` ]

强制删除 Data 节点。如果 Data 节点进程未运行，请使用 `-force`。

#### 示例

##### 从集群中删除 Data 节点

在此示例中，`remove-data` 命令从现有集群中删除在 `cluster-data-node-03:8088` 运行的 Data 节点。

```
$ influxd-ctl remove-data cluster-data-node-03:8088
Removed data node at cluster-data-node-03:8088
```

### `remove-meta`

从集群中删除 Meta 节点。如果您在生产安装过程设置 InfluxDB Cluster 集群，请使用 `remove-meta` 命令。

> `remove-meta` 参数是破坏性的；它从指定的 Meta 节点中删除所有元存储信息。仅当您想从集群中永久删除 Meta 节点时才使用 `remove-meta`。

#### 语法

```
influxd-ctl remove-meta [ -force | -tcpAddr <meta-node-TCP-bind_address> | -y ] <meta-node-HTTP-bind-address>
```

#### 参数

可选参数在括号中

##### [ `-force` ]

强制删除 Meta 节点。如果 Meta 节点进程未运行，且节点不可访问且不可恢复，则使用 `-force`。如果 Meta 节点在被 `-force` 删除后重新启动，它可能会干扰集群。此参数需要 `-tcpAddr` 参数。

##### [ `-tcpAddr <meta-node-TCP-bind_address>` ]

要从集群中删除的 Meta 节点的 TCP 地址。将此参数与 `-force` 参数一起使用。

##### [ `-y` ]

对所有提示假定 `Yes`。

#### 示例

##### 从集群中删除 Meta 节点

在此示例中，`remove-meta` 命令从现有集群中删除 `cluster-meta-node-02:8091` 处的 Meta 节点。在示例中，我们对询问是否要从集群中删除 Meta 节点的提示响应是 (`y`)。

```
$ influxd-ctl remove-meta cluster-meta-node-02:8091

Remove cluster-meta-node-02:8091 from the cluster [y/N]: y

Removed meta node at cluster-meta-node-02:8091
```

##### 从集群中强制删除无响应的 Meta 节点

在此示例中，`remove-data` 命令从集群中强制删除运行在 TCP 地址 `cluster-meta-node-02:8089` 和 HTTP 地址 `cluster-meta-node-02:8091` 的 Meta 节点。在示例中，我们对询问是否要从集群中强制删除 Meta 节点的提示响应是 (`y`)。请注意，如果 `cluster-meta-node-02:8091` 处的 Meta 节点重新启动，它可能会干扰集群。仅当节点不可访问且不可恢复时才强制删除 Meta 节点。

```
$ influxd-ctl remove-meta -force -tcpAddr cluster-meta-node-02:8089 cluster-meta-node-02:8091

Force remove cluster-meta-node-02:8091 from the cluster [y/N]: y

Removed meta node at cluster-meta-node-02:8091
```

### `show`

显示属于集群的所有 Meta 节点和 Data 节点。

#### 语法

```
influxd-ctl show
```

#### 示例

##### 显示集群中的所有元和 Data 节点

在此示例中，`show` 命令输出显示集群包括三个 Meta 节点和两个 Data 节点。

```
$ influxd-ctl show

Data Nodes
==========
ID  TCP Address
4    influxdb-data-01:8088
5    influxdb-data-02:8088

Meta Nodes
==========
ID  TCP Address
1    influxdb-meta-01:8091
2    influxdb-meta-02:8091
3    influxdb-meta-03:8091
```

### `update-data`

更新元存储中 Data 节点的地址。

#### 语法

```
influxd-ctl update-data <data-node-old-TCP-bind-address> <data-node-new-TCP-bind-address>
```

#### 示例

##### 更新 Data 节点主机名

在此示例中，`update-data` 命令将 Data 节点 `26` 的地址从 `cluster-node-01:8088` 更新为 `cluster-data-node-01:8088`。

```
$ influxd-ctl update-data cluster-node-01:8088 cluster-data-node-01:8088

updated data node 26 to cluster-data-node-01:8088
```
