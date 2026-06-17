# Zenith Grid OS

[![Rust](https://img.shields.io/badge/rust-1.88%2B-orange.svg)](https://www.rust-lang.org)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-305%20passing-brightgreen.svg)]()
[![Lines](https://img.shields.io/badge/lines-~33K%20Rust-informational.svg)]()

**A distributed computing platform written from scratch in Rust.**  
*Turn multiple ordinary computers into one powerful grid.*

> ⚠️ This repository is a public showcase. The full source code is maintained in a private repository.

---

## The Problem

You have three computers. Each one alone is not powerful enough for demanding tasks. But together, their combined CPU, RAM, and storage could be.

Existing solutions are either expensive cloud services (you don't own the hardware) or complex research systems (not practical to deploy yourself).

**Zenith is a self-hosted platform you can run on your own machines.**

---

## What It Does

- Submit a task → the system automatically routes it to the most capable node
- A node crashes → the task is reassigned, no data is lost  
- Write a value to any node → every node in the cluster reflects it within seconds
- Disconnect a node → the cluster heals itself and continues

No manual intervention. No single point of failure.

---

## How It Works

### Leader Election — Raft Consensus
Every cluster needs one coordinator. Zenith uses the **Raft algorithm** to elect a leader automatically. If the leader crashes, the remaining nodes hold a new election within seconds.

### Fault-Tolerant Storage — Reed-Solomon Erasure Coding
Files are not simply copied. Instead:
- A file is split into **9 chunks**
- Even if **4 chunks are lost** (nodes crash, disks fail), the full file is recoverable from the remaining 5
- This uses **less disk space** than traditional replication

### Security — mTLS + JWT + RBAC
- Every connection between nodes is encrypted with **mutual TLS**
- The REST API requires **JWT tokens** with role-based access (admin / operator / viewer)
- Every action is recorded in a **persistent audit log**

---

## Verified Results

Tested on a 3-node Docker cluster:

```
# Node discovery — all 3 nodes connected via mTLS within 2 seconds

# Leader election
INFO zenith_consensus::node: became leader term=1

# KV replication — write to Node 1, read from Node 2 and Node 3
PUT /v1/kv/test-key  →  { "status": "ok", "replicated": true }
GET /v1/kv/test-key  →  { "value": "zenith-replication-works", "revision": 1 }
```

All three nodes returned the same value. Replication latency: **under 3 seconds**.

---

## By the Numbers

| | |
|---|---|
| Language | Rust |
| Modules (crates) | 11 |
| Lines of code | ~33,000 |
| Tests | 305 (all passing) |
| Platforms | Linux · Windows · ARM64 |
| Development | ~1.5 years, solo |

---

## Architecture Overview

```
┌─────────────────────────────────────────┐
│             Zenith Grid OS              │
│                                         │
│   Node 1  ◄────►  Node 2  ◄────►  Node 3  │
│  (Leader)       (Follower)    (Follower)│
│                                         │
│         Raft · Gossip · mTLS            │
│                                         │
│   ┌─────────────────────────────────┐   │
│   │   REST API · JWT · Audit Log    │   │
│   └─────────────────────────────────┘   │
│                                         │
│   WASM Plugin Sandbox · Dashboard       │
└─────────────────────────────────────────┘
```

---

## Roadmap

- [x] Raft consensus + KV replication  
- [x] Reed-Solomon erasure coding  
- [x] mTLS mutual authentication  
- [x] JWT auth + RBAC + audit logging  
- [x] WASM plugin sandbox  
- [x] 3-node Docker cluster (verified)  
- [x] Windows + ARM64 support  
- [ ] GPU resource sharing across nodes  
- [ ] Public source release (after security audit)  
- [ ] Academic paper on distributed resource aggregation  

---

## Contact

**Veli Ercan**  
High school student · Ankara, Turkey  
GitHub: [@chavooosss](https://github.com/chavooosss)  
HackerOne: active researcher

*Open to collaboration, mentorship, and community events in Ankara.*
