# Foundations — why distributed systems are hard at all (partial failure, no global clock, async networks, FLP)
* Time & Ordering — physical clocks, Lamport clocks, vector clocks, HLC
* Failure Models & Detection — crash/omission/Byzantine, failure detectors, heartbeats
* Consistency Models — linearizability → sequential → causal → eventual, session guarantees
* CAP / PACELC — what it actually proves, what people get wrong
* Replication Strategies — single-leader, multi-leader, leaderless/quorum (Dynamo)
* Consensus Algorithms — Paxos, Raft, ZAB — mechanics, not just names
* Partitioning/Sharding — hash vs range, rebalancing, hot spots
* Distributed Transactions — 2PC, 3PC, Sagas, isolation levels across nodes
* Membership & Gossip — SWIM, epidemic protocols
* Messaging Semantics — at-least/most/exactly-once, idempotency, ordering guarantees
* Practical System Design — caching, load balancing, service discovery, tracing
* Case Studies — Dynamo, Spanner, Cassandra, Kafka, etcd — how they combine all of the above