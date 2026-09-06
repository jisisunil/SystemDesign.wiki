**The core problem: partial failure**

In a single-process program, failure is usually total — the process crashes, everything stops, you know it failed. In a distributed system, failure is partial: some nodes work, some don't, and — critically — you cannot always tell which is which from the outside.

This is the single hardest thing to internalize. If node A sends a request to node B and gets no response, A cannot distinguish between:

B never received the request (network dropped it)
B received it, crashed before processing
B received it, processed it, crashed before replying
B received it, processed it, replied, but the reply got lost
B is just slow (GC pause, CPU starvation, disk I/O stall) and will reply eventually

All five look identical from A's point of view: silence. This ambiguity is why idempotency, retries, and timeouts are not "nice to have" — they are structurally necessary for correctness, not performance.