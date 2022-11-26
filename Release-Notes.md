# 发版说明

[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki)
[![EN doc](https://img.shields.io/badge/document-English-blue.svg)](https://github.com/chengshiwen/influxdb-cluster/wiki/Home-Eng)
[![LICENSE](https://img.shields.io/github/license/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/blob/master/LICENSE)
[![Releases](https://img.shields.io/github/v/release/chengshiwen/influxdb-cluster.svg)](https://github.com/chengshiwen/influxdb-cluster/releases)
![GitHub stars](https://img.shields.io/github/stars/chengshiwen/influxdb-cluster.svg?label=github%20stars&logo=github)
[![Docker pulls](https://img.shields.io/docker/pulls/chengshiwen/influxdb.svg)](https://hub.docker.com/r/chengshiwen/influxdb)

## v1.8.10-c1.1.1 [2022-10-16]

### Features

- 增加配置: `allow-out-of-order-writes` 和 `max-writes-pending`
- 升级 raft 库到 1.3.11

### Bugfixes

- meta handler: 修复 announcement map 并发写冲突的问题
- hinted-handoff: 优化启动时 hh segment 加载顺序
- hinted-handoff: 优化 hh segment 序列化，保持和 influxdb enterprise 格式一致
- hinted-handoff: 防止 partial write errors 缓存到 hinted handoff
- hinted-handoff: 防止 hinted handoff 阻塞，当 field type errors 出现时
- hinted-handoff: 修复 read bytes，blocked writes 和 dropped writes 未记录的问题
- hinted-handoff: 确保 hh queue 正常往前运行，当 segment errors 出现时
- hinted-handoff: 验证并截断 hh queue 中损坏的 segment 文件
- hinted-handoff: 优化 hinted handoff 统计指标
- hinted-handoff: 在 hh queue 增加 buffer 以避免 OOM

## v1.8.10-c1.1.0 [2022-09-19]

### Features

- feat(influxd-ctl): support `-auth-type`, `-pwd`, `-secret` and `-user` global options
- feat(influxd-ctl): support `copy-shard`, `join`, `leave`, `remove-shard`, `show-shards`, `token` and `truncate-shards` commands
- feat(influxd-ctl): remove-data: remove data directory after data node removed
- feat(influxd-ctl): remove-meta: remove meta directory after meta node removed
- feat(influxd-ctl): show: display `version` column with health check
- feat(config): support 19 settings in meta and data node configuration
- feat(https): support https and authorization in meta and data node
- feat(auth): support jwt and basic authentication in meta and data node
- feat(gossip): support gossip announcement in influxd-meta and influxd
- feat(query): skip failed nodes that hold a shard needed for queries (if there is a replica on another node, it will retry on that node)
- feat(hinted-handoff): refactor hinted handoff to ensure purge data under node/shard/segment directory structure
- feat(hinted-handoff): remove hinted handoff queues when data nodes are removed to eliminate manual cleanup tasks
- feat(chronograf): compat chronograf access via `/user` and `/role` interface in meta service
- feat(pool): improve connection pool in shard writer and meta executor

### Bugfixes

- fix(influx_inspect): multiple retention policies problem in influx_inspect export [#23197](https://github.com/influxdata/influxdb/pull/23197)
- fix(iterator): float, integer, string and boolean iterator finalized by GC
- fix(query): `show measurements`, `show tag keys`, `show tag values`, `show field keys` and `show series` only query local data
- fix(query): `node_id` not workding in `/query`
- fix(hinted-handoff): segment is full

## v1.8.10-c1.0.0 [2022-04-20]

### Features

- Release InfluxDB Cluster based on [InfluxDB Enterprise](https://docs.influxdata.com/enterprise_influxdb/v1.8/), [InfluxDB v1.8.10](https://github.com/influxdata/influxdb/tree/v1.8.10) and [InfluxDB v0.11.1](https://github.com/influxdata/influxdb/tree/v0.11.1)
