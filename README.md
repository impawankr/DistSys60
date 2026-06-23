````markdown
# DistSys60: Build the Core of Distributed Systems in C++

A 60-day hands-on assignment series for understanding how real distributed systems work from first principles.

This project does not try to rebuild Kafka, Redis, Cassandra, ZooKeeper, etcd, DynamoDB, or Spanner completely. Instead, it rebuilds the **small core ideas** behind them using minimal C++.

The purpose is to understand the real engineering problems behind distributed systems:

- What happens when a node crashes?
- What happens when a message is delayed?
- What happens when a client retries?
- What happens when replicas disagree?
- What happens when the network is partitioned?
- What happens when two machines think they are both leaders?
- What happens when data must be copied, ordered, repaired, and recovered?

By the end of this project, you should be able to reason about and implement fundamental distributed-system mechanisms such as replication, consensus, sharding, gossip, quorum, logs, distributed locks, failure detection, recovery, and distributed transactions.

---

## Project Name

**DistSys60**

Full name:

> **DistSys60: Build the Core of Distributed Systems in C++**

---

## Goal

The goal of this project is to complete **60 small but deep distributed-systems assignments** in C++.

Each assignment focuses on one real problem that appears inside production systems such as:

- Kafka
- Redis
- Cassandra
- DynamoDB
- ZooKeeper
- etcd
- Consul
- CockroachDB
- Bigtable
- Spanner
- GFS
- HDFS
- Memcached
- RabbitMQ
- NATS

The implementation should remain minimal. The focus is not production-quality software. The focus is understanding.

---

## Philosophy

Distributed systems are not hard because of syntax or frameworks.

They are hard because independent machines must cooperate while facing:

- network delay
- message loss
- duplicate requests
- process crashes
- partial failures
- stale replicas
- clock drift
- inconsistent views of the cluster
- concurrent writes
- split brain
- recovery after crash

This project studies those problems one by one.

The rule is:

> Build the smallest possible C++ program that demonstrates the core problem clearly.

---

## Tech Stack

Recommended baseline:

```txt
C++17 or later
Linux/macOS terminal
g++ or clang++
Makefile or CMake
TCP sockets where needed
std::thread
std::mutex
std::unordered_map
std::vector
std::filesystem
file I/O
````

Avoid heavy frameworks unless the assignment explicitly needs one.

The point is to learn the algorithms, not to hide them behind libraries.

---

## Repository Structure

```txt
distsys60/
  README.md
  day01-tcp-kv-server/
  day02-client-server-protocol/
  day03-multi-client-server/
  day04-request-id-response-matching/
  day05-timeout-retry-client/
  ...
  day60-mini-distributed-database/
```

Each assignment directory should contain:

```txt
README.md
main.cpp
notes.md
test.sh
Makefile
```

Suggested file purpose:

```txt
README.md   -> problem statement, design, run instructions
main.cpp    -> minimal C++ implementation
notes.md    -> personal learning notes
test.sh     -> small reproducible demo
Makefile    -> build command
```

---

## Daily Assignment README Format

Each day should include this structure:

```markdown
# Day XX: Problem Name

## Problem

Explain the distributed-systems problem being solved.

## Real System Inspiration

Mention systems that use this idea.

Examples:

- Kafka
- Redis
- Cassandra
- ZooKeeper
- DynamoDB
- etcd
- PostgreSQL
- Spanner

## Core Idea

Explain the algorithm or design principle.

## What We Are Building

Describe the minimal implementation.

## What We Are Ignoring

List production details intentionally skipped.

## How to Run

Show commands.

## Expected Output

Show a sample run.

## Failure Case

Explain what can go wrong.

## Key Learning

Summarize the main concept.
```

---

## Daily Git Workflow

For each day:

```bash
mkdir dayXX-problem-name
cd dayXX-problem-name
touch README.md main.cpp notes.md test.sh Makefile
```

Build:

```bash
make
```

Run:

```bash
./main
```

Commit:

```bash
git add .
git commit -m "day-XX: implement problem name"
git push
```

Example:

```bash
git commit -m "day-01: implement tcp key-value server"
```

---

# 60-Day Roadmap

## Phase 1: Networking and Distributed Process Basics

### Day 1 — TCP Key-Value Server

**Inspired by:** Redis, Memcached

Build a simple TCP server that accepts:

```txt
SET key value
GET key
```

Core problem:

> Remote communication between client and server.

---

### Day 2 — Custom Text Protocol

**Inspired by:** Redis protocol, HTTP, Kafka protocol

Design a small command protocol:

```txt
SET name pawan
GET name
DEL name
```

Core problem:

> Distributed machines need a shared protocol.

---

### Day 3 — Multi-Client Server

**Inspired by:** Redis, NGINX, database servers

Allow multiple clients to connect concurrently.

Core problem:

> One server must safely serve many clients.

---

### Day 4 — Request ID and Response Matching

**Inspired by:** Kafka, RPC systems, gRPC

Attach a request ID to every request:

```txt
REQ 42 GET x
RESP 42 VALUE 10
```

Core problem:

> Clients need to match responses with requests.

---

### Day 5 — Timeout and Retry Client

**Inspired by:** RPC clients, gRPC, DynamoDB SDKs

Implement client-side timeout and retry.

Core problem:

> A slow request and a failed request may look the same.

---

### Day 6 — Idempotent Operations

**Inspired by:** Kafka producers, payment systems, APIs

Use operation IDs so duplicate retries do not apply twice.

Core problem:

> Retrying can accidentally duplicate work.

---

### Day 7 — Heartbeat Between Nodes

**Inspired by:** ZooKeeper, Cassandra, Kubernetes

Nodes send heartbeat messages to each other.

Core problem:

> A node must estimate whether another node is alive.

---

## Phase 2: Failure Detection and Membership

### Day 8 — Failure Detector

**Inspired by:** Cassandra gossip, SWIM

Mark nodes as suspected dead after missed heartbeats.

Core problem:

> Failure detection is suspicion, not certainty.

---

### Day 9 — Cluster Membership Table

**Inspired by:** Cassandra, Consul, Akka Cluster

Maintain:

```txt
node_id | address | status | last_seen
```

Core problem:

> Every node needs a view of the cluster.

---

### Day 10 — Gossip Protocol

**Inspired by:** Cassandra, Dynamo, SWIM

Each node periodically shares membership information with another random node.

Core problem:

> Cluster state can spread without a central coordinator.

---

### Day 11 — Gossip Conflict Resolution

**Inspired by:** Cassandra gossip versioning

Use version numbers or timestamps to resolve membership conflicts.

Core problem:

> Different nodes may know different versions of the same fact.

---

### Day 12 — Node Join Protocol

**Inspired by:** Cassandra, Redis Cluster

A new node contacts a seed node to join the cluster.

Core problem:

> New nodes need a way to discover the system.

---

### Day 13 — Node Leave and Rejoin

**Inspired by:** Kubernetes, Cassandra

Support graceful leave and rejoin.

Core problem:

> Cluster membership changes over time.

---

### Day 14 — Split-Brain Demonstration

**Inspired by:** ZooKeeper, etcd, distributed databases

Simulate a network partition.

Core problem:

> Two parts of a system may both believe they are correct.

---

## Phase 3: Replication Fundamentals

### Day 15 — Primary-Replica Replication

**Inspired by:** MySQL, Redis replicas

One primary accepts writes and forwards them to replicas.

Core problem:

> Data must be copied to survive failure.

---

### Day 16 — Synchronous Replication

**Inspired by:** PostgreSQL synchronous replication

Primary waits for replica acknowledgment.

Core problem:

> Stronger durability increases latency.

---

### Day 17 — Asynchronous Replication

**Inspired by:** Redis replication, MySQL async replication

Primary confirms writes before replicas apply them.

Core problem:

> Lower latency can lose recent writes.

---

### Day 18 — Replication Lag

**Inspired by:** database read replicas

Measure how far a replica is behind.

Core problem:

> Replicas may be stale.

---

### Day 19 — Read From Replica Problem

**Inspired by:** database read replicas

Read from replicas and observe stale data.

Core problem:

> Scaling reads can weaken consistency.

---

### Day 20 — Write-Ahead Log

**Inspired by:** Kafka, PostgreSQL WAL, Redis AOF

Append operation to log before changing memory.

Core problem:

> Durable systems record intent before applying state changes.

---

### Day 21 — Crash Recovery From Log

**Inspired by:** databases, Kafka brokers

Rebuild memory state from the log after restart.

Core problem:

> Volatile memory can be reconstructed from durable history.

---

## Phase 4: Distributed Logs and Kafka-Like Systems

### Day 22 — Append-Only Distributed Log

**Inspired by:** Kafka

Producers append messages and consumers read by offset.

Core problem:

> Ordered immutable event history.

---

### Day 23 — Consumer Offset Tracking

**Inspired by:** Kafka consumer groups

Store the last consumed offset.

Core problem:

> Consumers need durable progress tracking.

---

### Day 24 — Topic and Partition Model

**Inspired by:** Kafka

Support topics and partitions.

Core problem:

> Partitioning gives parallelism.

---

### Day 25 — Key-Based Partitioning

**Inspired by:** Kafka partitioners

Hash the key to choose a partition.

Core problem:

> Related events should go to the same ordered stream.

---

### Day 26 — Replicated Partition

**Inspired by:** Kafka partition replication

Each partition has a leader and followers.

Core problem:

> Logs need replication for durability and availability.

---

### Day 27 — Leader Failure in Log Partition

**Inspired by:** Kafka leader election

Promote a follower when leader fails.

Core problem:

> Systems must continue after leader failure.

---

### Day 28 — At-Least-Once Delivery

**Inspired by:** Kafka, RabbitMQ

Demonstrate duplicate delivery.

Core problem:

> Reliable delivery can create duplicates.

---

### Day 29 — At-Most-Once Delivery

**Inspired by:** messaging systems

Mark message consumed before processing.

Core problem:

> Avoiding duplicates can lose messages.

---

### Day 30 — Exactly-Once Illusion

**Inspired by:** Kafka transactions, stream processors

Use idempotent consumers to simulate practical exactly-once behavior.

Core problem:

> Exactly-once requires coordination across producer, broker, and consumer state.

---

## Phase 5: Sharding, Partitioning, and Distributed Key-Value Stores

### Day 31 — Hash-Based Sharding

**Inspired by:** Redis Cluster, DynamoDB

Map keys to nodes:

```cpp
node = hash(key) % N;
```

Core problem:

> Data distribution across machines.

---

### Day 32 — Rebalancing Problem

**Inspired by:** Redis Cluster, Cassandra

Add a new node and observe key movement.

Core problem:

> Naive hashing causes massive reshuffling.

---

### Day 33 — Consistent Hashing Ring

**Inspired by:** Dynamo, Cassandra, Riak

Implement consistent hashing.

Core problem:

> Minimize movement when nodes join or leave.

---

### Day 34 — Virtual Nodes

**Inspired by:** Cassandra, Dynamo

Give each physical node many positions on the ring.

Core problem:

> Improve load balancing.

---

### Day 35 — Replication Factor

**Inspired by:** Cassandra, DynamoDB

Store each key on multiple nodes.

Core problem:

> Redundancy provides fault tolerance.

---

### Day 36 — Quorum Reads and Writes

**Inspired by:** Dynamo, Cassandra

Implement:

```txt
N = 3
W = 2
R = 2
```

Core problem:

> Tunable consistency through quorum.

---

### Day 37 — Sloppy Quorum

**Inspired by:** Dynamo

Write temporarily to a fallback node if the correct node is unavailable.

Core problem:

> Availability during partial failure.

---

### Day 38 — Hinted Handoff

**Inspired by:** Dynamo, Cassandra

Send missed writes to the original node when it returns.

Core problem:

> Repair temporary inconsistency.

---

### Day 39 — Read Repair

**Inspired by:** Cassandra, Dynamo

During reads, repair stale replicas.

Core problem:

> Reads can help heal the system.

---

### Day 40 — Anti-Entropy Sync

**Inspired by:** Cassandra Merkle tree repair

Compare replicas and synchronize missing keys.

Core problem:

> Background repair keeps replicas convergent.

---

## Phase 6: Time, Ordering, and Consistency

### Day 41 — Lamport Clock

**Inspired by:** distributed algorithms

Implement logical clocks.

Core problem:

> Order events without shared physical time.

---

### Day 42 — Vector Clock

**Inspired by:** Dynamo, Riak

Track causality.

Core problem:

> Detect concurrent updates.

---

### Day 43 — Last-Write-Wins Conflict Resolution

**Inspired by:** Cassandra

Resolve conflicts using timestamps.

Core problem:

> Simple conflict resolution can lose valid updates.

---

### Day 44 — Multi-Version Values

**Inspired by:** Dynamo, MVCC databases

Keep multiple concurrent versions.

Core problem:

> Some conflicts require application-level resolution.

---

### Day 45 — Causal Consistency Demo

**Inspired by:** distributed databases

Ensure dependent operations are observed in causal order.

Core problem:

> Effects should not appear before their causes.

---

### Day 46 — Linearizability Test

**Inspired by:** etcd, ZooKeeper, Jepsen-style reasoning

Test whether reads observe latest completed writes.

Core problem:

> A distributed object should appear as one correct object.

---

### Day 47 — Sequential Consistency Demo

**Inspired by:** memory models, distributed stores

Show difference between sequential consistency and linearizability.

Core problem:

> A valid global order may still violate real-time order.

---

## Phase 7: Consensus and Coordination

### Day 48 — Leader Election

**Inspired by:** ZooKeeper, etcd, Raft

Highest node ID wins.

Core problem:

> A cluster needs one coordinator.

---

### Day 49 — Bully Algorithm

**Inspired by:** classic distributed systems

Higher-ID nodes can take over leadership.

Core problem:

> Replace a failed leader through election.

---

### Day 50 — Raft Election

**Inspired by:** etcd, Consul, CockroachDB

Implement follower, candidate, and leader states.

Core problem:

> Majority-based safe leader election.

---

### Day 51 — Raft Log Replication

**Inspired by:** Raft, etcd

Leader replicates commands to followers.

Core problem:

> Replicated state machine.

---

### Day 52 — Raft Commit Index

**Inspired by:** Raft

Commit entries after majority replication.

Core problem:

> Agreement before execution.

---

### Day 53 — Raft Crash Recovery

**Inspired by:** etcd, Consul

Persist term, vote, and log.

Core problem:

> Consensus must survive restart.

---

### Day 54 — Distributed Lock Service

**Inspired by:** ZooKeeper, etcd, Chubby

Build:

```txt
LOCK resourceA
UNLOCK resourceA
```

Core problem:

> Mutual exclusion across machines.

---

### Day 55 — Lease-Based Lock

**Inspired by:** ZooKeeper sessions, Redis locks, Chubby

Locks expire unless renewed.

Core problem:

> Dead clients should not hold locks forever.

---

## Phase 8: Transactions, Snapshots, and Integration

### Day 56 — Two-Phase Commit

**Inspired by:** distributed databases

Implement coordinator and participants:

```txt
PREPARE
COMMIT
ABORT
```

Core problem:

> Atomic commit across machines.

---

### Day 57 — Two-Phase Commit Blocking Problem

**Inspired by:** database transaction coordinators

Crash coordinator after participants prepare.

Core problem:

> 2PC can block if the coordinator dies.

---

### Day 58 — Saga Pattern

**Inspired by:** microservices, distributed transactions

Use compensating actions instead of atomic global commit.

Core problem:

> Recover through business-level compensation.

---

### Day 59 — Distributed Snapshot

**Inspired by:** Chandy-Lamport algorithm

Capture global state without stopping all processes.

Core problem:

> Observe distributed state consistently.

---

### Day 60 — Mini Distributed Database

**Inspired by:** Dynamo, Cassandra, Kafka, Raft

Build a small integrated distributed key-value database.

Required features:

```txt
PUT key value
GET key
DELETE key
consistent hashing
replication factor = 3
quorum read/write
write-ahead log
gossip membership
read repair
failure simulation
```

Core problem:

> Combine storage, replication, membership, consistency, and recovery.

---

# Final Outcome

After completing this project, you should be able to explain and demonstrate:

```txt
TCP-based client/server systems
custom protocols
timeouts and retries
idempotency
heartbeats
failure detection
gossip membership
split brain
replication
write-ahead logging
crash recovery
append-only logs
consumer offsets
Kafka-style partitions
leader/follower replication
message delivery guarantees
hash sharding
consistent hashing
virtual nodes
quorum reads and writes
hinted handoff
read repair
anti-entropy
Lamport clocks
vector clocks
conflict resolution
causal consistency
linearizability
leader election
Raft basics
distributed locks
leases
two-phase commit
saga pattern
distributed snapshots
mini distributed database design
```

---

# How to Study Each Problem

For every day:

1. Understand the problem before coding.
2. Write the simplest possible model.
3. Simulate failure.
4. Observe incorrect behavior.
5. Add the distributed-systems technique.
6. Document the tradeoff.
7. Push to GitHub.

Do not only write code.

Write what broke.

Distributed systems expertise comes from understanding failure behavior.

---

# Build Guidelines

Prefer clarity over abstraction.

Good:

```cpp
struct Message {
    int from;
    int to;
    string type;
    string key;
    string value;
};
```

Avoid unnecessary framework-style design in early days.

Good:

```cpp
class Node {
public:
    int id;
    unordered_map<string, string> kv;

    void receive(const Message& msg);
    void send(int target, const Message& msg);
};
```

In many assignments, it is acceptable to simulate a cluster in one process:

```cpp
vector<Node> cluster;
```

Only use real sockets where network behavior itself is the lesson.

---

# Failure Simulation Ideas

Use simple switches:

```cpp
bool drop_messages = false;
bool delay_messages = false;
bool crash_node = false;
bool duplicate_messages = false;
```

Example:

```cpp
if (drop_messages) {
    return;
}
```

The goal is to see how algorithms behave under bad conditions.

---

# Recommended Learning Order

Do not skip ahead too fast.

The sequence is intentional:

```txt
networking
failure detection
membership
replication
logs
partitioning
quorum
time
consistency
consensus
transactions
integration
```

Later problems depend on earlier ones.

For example:

* Kafka-like logs require offsets and replication.
* Cassandra-like storage requires gossip and consistent hashing.
* Raft requires leader election, logs, and majority agreement.
* Distributed transactions require failure handling and recovery.

---

# Non-Goals

This project does not aim to build:

```txt
production Kafka
production Redis
production Cassandra
production ZooKeeper
production etcd
full SQL database
secure networking
high-performance storage engine
real cloud deployment
```

Those systems are much larger.

This project focuses on the core algorithms and design principles.

---

# Final Project Vision

At the end, the repository should show a clear evolution:

```txt
single TCP server
multi-client protocol server
heartbeat-based cluster
gossip membership
replicated key-value store
Kafka-style append-only log
Dynamo-style sharded store
Raft-style coordination
distributed lock service
mini distributed database
```

The final database does not need to be large.

It should be explainable.

A good final demo:

```bash
./node --id 1 --port 5001
./node --id 2 --port 5002
./node --id 3 --port 5003
./client put user:1 pawan
./client get user:1
./kill-node 2
./client get user:1
./restart-node 2
./repair
```

Expected learning:

> Distributed systems are not about making machines communicate when everything works.
> They are about making machines behave correctly when things fail.

---

# License

MIT License

---

# Author

Pawan Kumar

```
```

