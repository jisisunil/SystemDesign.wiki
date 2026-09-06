### **The core problem: partial failure**

In a single-process program, failure is usually total — the process crashes, everything stops, you know it failed. In a distributed system, failure is partial: some nodes work, some don't, and — critically — you cannot always tell which is which from the outside.

This is the single hardest thing to internalize. If node A sends a request to node B and gets no response, A cannot distinguish between:

* 1. B never received the request (network dropped it)
* 1. B received it, crashed before processing
* 1. B received it, processed it, crashed before replying
* 1. B received it, processed it, replied, but the reply got lost
* 1. B is just slow (GC pause, CPU starvation, disk I/O stall) and will reply eventually

All five look identical from A's point of view: silence. This ambiguity is why idempotency, retries, and timeouts are not "nice to have" — they are structurally necessary for correctness, not performance.


### **The network is not your friend: 8 Fallacies of Distributed Computing (Peter Deutsch / Sun Microsystems)**

Every one of these is an assumption junior engineers make that principal engineers are paid to not make:

1. The network is reliable. — False. Packets get dropped, links fail, switches misbehave.
1. Latency is zero. — False. Speed of light is a hard constraint (~5ms per 1000km one-way minimum in fiber).
1. Bandwidth is infinite. — False. Throughput ceilings exist and get hit under load.
1. The network is secure. — False. Assume MITM, replay, spoofing are possible.
1. Topology doesn't change. — False. Nodes join/leave, routes change, autoscaling shifts things constantly.
1. There is one administrator. — False. Multi-cloud, multi-team, multi-vendor — nobody has full control.
1. Transport cost is zero. — False. Serialization, connection setup, TLS handshakes all cost real time.
1. The network is homogeneous. — False. Different protocols, MTUs, hardware — heterogeneity is universal.

Each fallacy maps directly to a design decision later (e.g., #2 and #7 are why batching and connection pooling exist; #1 is why every RPC needs a retry policy).