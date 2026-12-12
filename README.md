# Zenith Grid OS

**[Read the source](https://github.com/chavooosss/zenith) · [Türkçe](https://github.com/chavooosss/zenith/blob/main/README.tr.md) · [Run a local cluster](https://github.com/chavooosss/zenith/blob/main/QUICKSTART.md)**

Zenith is my distributed computing prototype in Rust. This repository is a short tour. Development, tests and issue tracking live in [chavooosss/zenith](https://github.com/chavooosss/zenith).

## What happens when a computer goes offline?

I split a file into six data shards and three parity shards using Reed–Solomon coding. Any six can reconstruct the file. The interesting part is how many shards disappear together when a single node stops.

| Shards on A / B / C | Stop A | Shards left | Can the file be reconstructed? |
| --- | --- | --- | --- |
| 3 / 3 / 3 | Lose 3 | 6 | Yes |
| 4 / 3 / 2 | Lose 4 | 5 | No |

The first row illustrates balanced placement. The second distribution occurred in a [three-node test](https://github.com/chavooosss/zenith/issues/13). The [local demo](https://github.com/chavooosss/zenith/blob/main/scripts/killer-demo.sh) selects a node holding at most three shards and checks the recovered file against its original SHA-256 hash.

[Try the interactive model](https://chavooosss.github.io/#zenith) · [Read the test notes in Turkish](https://github.com/chavooosss/zenith/blob/main/docs/denetim-2026-08.md)

## Explore the implementation

| Question | Code and evidence |
| --- | --- |
| How do nodes agree on a leader? | [Raft integration tests](https://github.com/chavooosss/zenith/blob/main/crates/zenith-consensus/tests/multi_node_integration.rs) |
| Where does a shard go? | [Placement](https://github.com/chavooosss/zenith/blob/main/crates/zenith-node/src/replicator.rs) and [encoding](https://github.com/chavooosss/zenith/blob/main/crates/zenith-storage/src/erasure.rs) |
| How does a client submit work? | [Python SDK](https://github.com/chavooosss/zenith/tree/main/sdk/python) |
| What runs automatically? | [CI history](https://github.com/chavooosss/zenith/actions/workflows/ci.yml) |

Zenith is experimental. Placement, repair and load distribution are [open engineering problems](https://github.com/chavooosss/zenith/issues). Keep independent copies of important files.
