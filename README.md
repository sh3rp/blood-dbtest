# blood-dbtest

A native **MongoDB performance test & verification harness** written in pure [Blood](https://blood-lang.org) — implementing BSON encoding/decoding, MongoDB Wire Protocol (`OP_MSG` opcode `2013`), `SCRAM-SHA-256` authentication, concurrent multi-connection worker pools, percentile latency histograms, and CI SLA verification gates with zero external dependencies.

## Build

```sh
cd blood-dbtest
blood build --release -o bin/blood-dbtest
```

## Usage

```sh
./bin/blood-dbtest <MONGODB_URL> [OPTIONS]
```

### Examples

```sh
# Run the full 10-benchmark suite against local MongoDB
./bin/blood-dbtest mongodb://localhost:27017/perf_test

# Authenticated MongoDB with custom load & SLA verification gates (CI mode)
./bin/blood-dbtest "mongodb://bench:secret@127.0.0.1:27017/perf?authSource=admin" \
  --ops 2000 --batch 200 --workers 8 --payload-bytes 512 \
  --min-ops 500 --max-p99-ms 25 --json

# Run only read & aggregation benchmarks
./bin/blood-dbtest mongodb://localhost:27017/perf_test --suite read,agg
```

## Standard Performance Tests (10)

| # | Benchmark | Group | What It Measures |
| --- | --- | --- | --- |
| 1 | `ping_rtt` | `ping` | Baseline `{ ping: 1 }` command round-trip latency |
| 2 | `insert_single` | `write` | Sequential single-document insert latency & throughput |
| 3 | `insert_bulk` | `write` | High-throughput batched ingestion (`4 * ops` docs) |
| 4 | `index_build` | `index` | Composite (`{ category: 1, score: -1 }`) & single-field (`{ tenant: 1 }`) index creation |
| 5 | `find_point` | `read` | Indexed primary-key (`_id`) point lookup latency & QPS |
| 6 | `find_range` | `read` | Secondary composite index range filter + sort + `limit(20)` |
| 7 | `update_single` | `update` | Indexed in-place `$inc` + `$set` updates |
| 8 | `aggregate_group` | `agg` | Server-side aggregation pipeline (`$match` -> `$group` -> `$sort`) |
| 9 | `mixed_concurrent` | `concurrent` | Multi-connection YCSB-A mix (`--workers` TCP connections: 50% read / 30% update / 20% insert) |
| 10 | `delete_single` | `delete` | Indexed single-document deletes by `_id` |

## CLI Options

| Flag | Default | Description |
| --- | --- | --- |
| `--ops N` | `500` | Operations per benchmark |
| `--batch N` | `100` | Documents per bulk insert batch |
| `--workers N` | `4` | Concurrent TCP connections for `mixed_concurrent` |
| `--payload-bytes N` | `256` | Document payload padding size in bytes |
| `--suite LIST` | `all` | Subset of groups (`ping,write,index,read,update,agg,concurrent,delete`) or benchmark names |
| `--db NAME` | from URL | Override database name |
| `--collection NAME` | `blood_dbtest_bench` | Temporary collection used (dropped on exit unless `--keep-data`) |
| `--keep-data` | off | Keep the benchmark collection after finishing |
| `--min-ops F` | none | SLA gate: exit non-zero if any multi-op benchmark falls below `F` ops/sec |
| `--max-p99-ms F` | none | SLA gate: exit non-zero if any multi-op benchmark exceeds `F` ms p99 latency |
| `--json` | off | Emit machine-readable JSON summary report |

## Testing

```sh
blood test
```

The test suite verifies BSON serialization, MongoDB URL parsing, `SCRAM-SHA-256` authentication cryptography, latency percentiles/SLA logic, and runs the **full 10-benchmark suite over real loopback TCP sockets** against an in-process mock MongoDB `OP_MSG` wire-protocol server.
