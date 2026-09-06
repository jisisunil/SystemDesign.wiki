Quorum consistency is a rule used in distributed databases (systems that keep copies of your data on multiple machines) to decide how many copies must agree before an operation counts as "successful."

The simple idea

Imagine you have a group chat with 5 friends deciding on a restaurant. Instead of requiring all 5 to agree (too slow if one person is asleep) or just 1 person deciding alone (unreliable), you say: "Let's go with whatever 3 out of 5 people agree on." That's a quorum — a minimum number needed to make a decision valid.

In a database

If your data is copied across, say, 5 servers (called "replicas"), quorum consistency means:

Writes: When you save data, it doesn't need to go to all 5 servers immediately — just enough of them (say, 3) to count as "written."
Reads: When you read data, you check enough servers (say, 3) to make sure you're getting the latest version, not stale data.

Why it works

There's a simple math trick: if writes need W servers to confirm, and reads need R servers to confirm, and you have N total copies, then as long as:

W + R > N

...at least one server in every read will overlap with a server from the last write — guaranteeing you never read completely outdated data.

Example: N=5, W=3, R=3 → 3+3=6 > 5 ✓ (guaranteed overlap)

The trade-off

Higher quorum (more servers required) = safer/more consistent, but slower.
Lower quorum = faster, but riskier (might read stale data).

It's a way to balance speed vs. reliability without needing every single copy to respond every time.