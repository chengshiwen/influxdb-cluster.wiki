# 发版说明

[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki)
[![EN doc](https://img.shields.io/badge/document-English-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki/Home-Eng)
[![LICENSE](https://img.shields.io/github/license/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/blob/master/LICENSE)
[![Releases](https://img.shields.io/github/v/release/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/releases)
![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=github%20stars&logo=github)
[![Docker pulls](https://img.shields.io/docker/pulls/chengshiwen/influxdb.svg)](https://hub.docker.com/r/chengshiwen/influxdb)

## v1.8.10-c1.1.2 [2022-12-11]
-------------------

### Features

- flux: 支持集群上的 [flux query language](https://docs.influxdata.com/influxdb/v1.8/flux/)
- influxd-ctl: 优化 `influxd-ctl show-shards` 中的 `shard not found` 提示
- monitor: 优化统计信息中的 `nodeID` 值为 tcp 地址

### Bugfixes

- influxql: 修复集群上的 `show queries` 和 `kill query` 语句
- influxql: 修复集群上的 `explain` 和 `explain analyze` 语句
- influxql: 修复集群上的 `show measurement cardinality` 和 `show series cardinality` 语句

**Note**: 所有 influxql ([influx query language](https://docs.influxdata.com/influxdb/v1.8/query_language/)) 语句在集群上都已经支持.

## v1.8.10-c1.1.1 [2022-10-16]

### Features

- 增加配置: `allow-out-of-order-writes` 和 `max-writes-pending`
- 升级 raft 库至 1.3.11

### Bugfixes

- meta handler: 修复 announcement map 并发写冲突的问题
- hinted-handoff: 优化启动时 hh segment 加载顺序
- hinted-handoff: 优化 hh segment 序列化，保持和 influxdb enterprise 格式一致
- hinted-handoff: 防止 partial write errors 缓存到 hinted handoff
- hinted-handoff: 当 field type errors 出现时，防止 hinted handoff 阻塞
- hinted-handoff: 修复 read bytes，blocked writes 和 dropped writes 未记录的问题
- hinted-handoff: 当 segment errors 出现时，确保 hh queue 正常往前运行
- hinted-handoff: 验证并截断 hh queue 中损坏的 segment 文件
- hinted-handoff: 优化 hinted handoff 统计指标
- hinted-handoff: 在 hh queue 增加 buffer 以避免 OOM

## v1.8.10-c1.1.0 [2022-09-19]

### Features

- influxd-ctl: 支持全局选项 `-auth-type`, `-pwd`, `-secret` 和 `-user`
- influxd-ctl: 支持子命令 `copy-shard`, `join`, `leave`, `remove-shard`, `show-shards`, `token` 和 `truncate-shards`
- influxd-ctl: remove-data: 在 data 节点移除后移除 data 目录
- influxd-ctl: remove-meta: 在 meta 节点移除后移除 meta 目录
- influxd-ctl: show: 显示 `version` 列用以健康检查
- config: 支持 meta 和 data 节点配置中共计 19 个设置项
- https: 支持 meta 和 data 节点的 https 和 authorization
- auth: 支持 meta 和 data 节点的 jwt 和 basic authentication
- gossip: 支持在 influxd-meta 和 influxd 之间的 gossip announcement
- query: 跳过持有查询所需分片的失败节点（如果另一个节点上有副本，它将在该节点上重试）
- hinted-handoff: 重构 hinted handoff 以确保清除在 node/shard/segment 目录结构下的数据
- hinted-handoff: 当数据节点被移除时，自动移除 hinted handoff 队列以避免手动清理
- chronograf: 适配 chronograf 访问 meta 服务的  `/user` 和 `/role` 接口
- pool: 优化 shard writer 和 meta executor 中的连接池

### Bugfixes

- influx_inspect: 在 influx_inspect export 中导出多个保留策略的问题 [#23197](https://github.com/influxdata/influxdb/pull/23197)
- iterator: float, integer, string and boolean iterator finalized by GC
- query: `show measurements`, `show tag keys`, `show tag values`, `show field keys` 和 `show series` 只查询本地数据
- query: `/query` 接口中 `node_id` 未生效
- hinted-handoff: segment is full

## v1.8.10-c1.0.0 [2022-04-20]

### Features

- 发布 InfluxDB Cluster，其基于 [InfluxDB Enterprise](https://docs.influxdata.com/enterprise_influxdb/v1.8/), [InfluxDB v1.8.10](https://github.com/influxdata/influxdb/tree/v1.8.10) 和 [InfluxDB v0.11.1](https://github.com/influxdata/influxdb/tree/v0.11.1)
