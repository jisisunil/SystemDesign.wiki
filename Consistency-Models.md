The problem, simply### 
Data is copied across multiple nodes. When you read, which copy do you get — the newest one, or a stale one? Consistency models are promises about how "fresh" and "ordered" your reads are. Stronger promises = slower/more coordination. Weaker promises = faster/more available.

Think of it as a ladder, strongest to weakest.

<html>
<body>
<!--StartFragment--><h4 dir="ltr">1. Linearizability (strongest)</h4>
<p dir="ltr"><strong>Promise</strong>: Once a write completes, every subsequent read — from anyone, anywhere — sees that write or something newer. It behaves as if there's only <strong>one copy</strong> of the data, even though there are many.</p>
<p dir="ltr"><strong>Example</strong>: You post a price change on a product ($100 → $80). The instant that write returns "success," any customer, on any server, refreshing the page, sees $80. No one ever sees $100 again.</p>
<p dir="ltr"><strong>Cost</strong>: Every read/write needs coordination across replicas (quorum or single leader) — this is slow, especially across regions.</p>
<hr>
<h4 dir="ltr">2. Sequential Consistency</h4>
<p dir="ltr"><strong>Promise</strong>: All nodes see operations in the <strong>same order</strong>, but that order doesn't have to match real-world (wall clock) time.</p>
<p dir="ltr"><strong>Example</strong>: You and a friend both post comments on a shared doc. Everyone who looks at the doc sees the comments in the <em>same</em> order (e.g., yours first, then your friend's) — but that order might not exactly match who actually typed first in real time. Consistent, just not necessarily "true" real-time order.</p>
<p dir="ltr"><strong>Difference from linearizability</strong>: linearizability cares about <em>real-time</em> order; sequential consistency only cares that <em>everyone agrees on one order</em>, real-time or not.</p>
<hr>
<h4 dir="ltr">3. Causal Consistency</h4>
<p dir="ltr"><strong>Promise</strong>: Operations that are <strong>causally related</strong> (one happened because of/after another) are seen in the correct order by everyone. Unrelated (concurrent) operations can be seen in different orders by different people — that's fine.</p>
<p dir="ltr"><strong>Example</strong>: Alice posts "Is anyone free for lunch?" Bob replies "Yes, 12pm works." Everyone must see Alice's question <em>before</em> Bob's reply (they're causally linked — Bob's reply doesn't make sense without the question). But if Carol, unrelated, posts "Nice weather today" at the same time — some people might see Carol's post before Alice's, some after. That's OK, because Carol's post has no causal link to the lunch conversation.</p>
<p dir="ltr"><strong>This is where vector clocks (Topic 2) get used</strong> — they're literally the mechanism for tracking "which events are causally related" so the system knows what order <em>must</em> be preserved.</p>
<hr>
<h4 dir="ltr">4. Read-Your-Writes / Session Consistency</h4>
<p dir="ltr"><strong>Promise</strong>: A weaker, practical guarantee: <em>you</em> always see your own writes, even if others might briefly see stale data.</p>
<p dir="ltr"><strong>Example</strong>: You update your profile picture. You refresh your own screen — you see the new picture. But your friend, browsing your profile at that exact moment from a different server replica, might briefly still see the old one for a few seconds. That's acceptable — the promise is only "you see your own actions," not "everyone sees everything instantly."</p>
<p dir="ltr"><strong>Real-world use</strong>: Social media, e-commerce carts — very common, cheap to implement, matches what most users actually expect.</p>
<hr>
<h4 dir="ltr">5. Eventual Consistency (weakest, most common)</h4>
<p dir="ltr"><strong>Promise</strong>: If no new writes happen, <strong>eventually</strong> all replicas will converge to the same value. No promise about <em>when</em>, and no promise about what you see in the meantime.</p>
<p dir="ltr"><strong>Example</strong>: You update your Instagram bio. For the next few seconds, some friends viewing your profile from different data centers might see the old bio, others the new one. Eventually (usually within seconds), everyone converges to the new bio. No one guarantees exactly when.</p>
<p dir="ltr"><strong>Real-world use</strong>: DNS, Amazon Dynamo shopping cart, most CDNs — anywhere availability and speed matter more than instant correctness.</p>
<hr>
<h4 dir="ltr">The one-sentence summary of the whole ladder</h4>
<div dir="ltr">
Model | "What can go wrong" that's still acceptable
-- | --
Linearizable | Nothing — behaves like a single copy
Sequential | Order is consistent for everyone, but not real-time-accurate
Causal | Unrelated events can appear out of order across viewers
Read-your-writes | Others may see stale data, but never you, for your own writes
Eventual | Anyone may see stale data for a while, no ordering guarantee at all

</div>
<p dir="ltr"><strong>The interview-level insight</strong>: consistency isn't "on or off" — it's a <strong>spectrum you choose per use case</strong>, often even per operation within the same system (e.g., a bank might use linearizable consistency for balance transfers, but eventual consistency for "last login timestamp"). Picking the right level for the right data field is the actual skill, not just knowing the definitions.</p><!--EndFragment-->
</body>
</html>