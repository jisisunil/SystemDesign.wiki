<html>
<body>
<!--StartFragment--><h3 dir="ltr">Topic 5: CAP Theorem &amp; PACELC</h3>
<h4 dir="ltr">The problem, simply</h4>
<p dir="ltr">Your database has copies of data on multiple nodes, connected by a network. <strong>What happens when the network breaks</strong> (a "partition" — some nodes can't talk to others)? CAP theorem answers this exact question.</p>
<hr>
<h4 dir="ltr">CAP Theorem — the real statement</h4>
<p dir="ltr"><strong>C</strong>onsistency, <strong>A</strong>vailability, <strong>P</strong>artition tolerance — pick... well, let's be precise, because this is where most people get it wrong.</p>
<p dir="ltr"><strong>The actual theorem</strong>: When a network partition <strong>happens</strong> (P), you must choose between:</p>
<ul dir="ltr">
<li><strong>C (Consistency)</strong>: every read gets the latest write, OR</li>
<li><strong>A (Availability)</strong>: every request gets <em>some</em> response (not an error), even if it's not the latest data</li>
</ul>
<p dir="ltr"><strong>You cannot have both during a partition.</strong> That's it. That's the whole theorem.</p>
<p dir="ltr"><strong>Common wrong interpretation</strong>: "You must pick 2 out of 3 (C, A, P) at all times." <strong>This is wrong</strong>, and saying it in an interview is a red flag. Partition tolerance isn't optional — networks <em>will</em> partition eventually (that's just physical reality: cables get cut, switches fail, regions lose connectivity). So the real choice is only: <strong>when a partition occurs, do you sacrifice C or A?</strong> P is not a dial you turn off.</p>
<h4 dir="ltr">Simple example</h4>
<p dir="ltr">You have 2 data centers, East and West, each with a copy of a bank balance ($100). The network link between them goes down (partition).</p>
<ul dir="ltr">
<li>Someone in East tries to withdraw $50.</li>
<li>Someone in West tries to withdraw $50 at the same time.</li>
</ul>
<p dir="ltr"><strong>Choose Consistency (CP)</strong>: The system says "I can't guarantee correctness right now since I can't confirm with the other side — request denied," to at least one of them. Safe, but one user gets an error/timeout.</p>
<p dir="ltr"><strong>Choose Availability (AP)</strong>: Both withdrawals succeed independently. Both users are happy in the moment — but now you've let $100 leave a $100 account. You'll have to reconcile this conflict later (this is where vector clocks / conflict resolution from Topic 2 comes back in).</p>
<p dir="ltr"><strong>Real systems</strong>:</p>
<ul dir="ltr">
<li><strong>CP example</strong>: HBase, MongoDB (with certain configs), Zookeeper — banking/financial ledgers often lean this way.</li>
<li><strong>AP example</strong>: Cassandra, DynamoDB, Riak — social feeds, shopping carts, "like" counts, anything where showing <em>something</em> beats showing an error.</li>
</ul>
<hr>
<h4 dir="ltr">Why CAP alone is an incomplete picture (this is the "gotcha" principal-level interviewers use)</h4>
<p dir="ltr">CAP only describes behavior <strong>during a partition</strong>. But partitions are rare — most of the time, your network is fine! So what governs the trade-off <strong>when there's no partition at all</strong>? CAP says nothing about that. This is exactly the gap <strong>PACELC</strong> fills.</p>
<hr>
<h4 dir="ltr">PACELC — the more complete, more honest model</h4>
<p dir="ltr"><strong>PACELC</strong> (coined by Daniel Abadi) says:</p>
<blockquote>
<p dir="ltr"><strong>P</strong>artition happens → choose <strong>A</strong> or <strong>C</strong> (this part is just CAP)<br>
<strong>E</strong>lse (no partition, normal operation) → choose <strong>L</strong>atency or <strong>C</strong>onsistency</p>
</blockquote>
<p dir="ltr"><strong>In plain words</strong>: even when everything is healthy and there's no partition at all, you still face a trade-off: do you want the <strong>fastest possible response</strong> (Latency), or the <strong>most up-to-date, coordinated response</strong> (Consistency)?</p>
<h4 dir="ltr">Simple example (the "Else" part, normal operation)</h4>
<p dir="ltr">Your data has copies in the US and in Europe, no partition, network is fully healthy.</p>
<ul dir="ltr">
<li><strong>Choose L (Latency)</strong>: A European user reads from the nearby European replica instantly (5ms) — but that replica might be a few milliseconds behind the US replica's latest write. Fast, slightly stale.</li>
<li><strong>Choose C (Consistency)</strong>: The European user's read is forced to check with the US replica (or wait for sync) to guarantee it's the latest value — correct, but now the read takes 150ms+ (speed-of-light round trip cost) instead of 5ms.</li>
</ul>
<p dir="ltr"><strong>This trade-off exists every single second the system is running</strong>, not just during rare partition events — which is why PACELC is considered the more practically useful framework day-to-day. CAP gets you the interview headline; PACELC is what you actually tune in production (e.g., DynamoDB's "eventually consistent reads" vs "strongly consistent reads" toggle is literally this L-vs-C knob, exposed directly to the developer).</p>
<hr>
<h4 dir="ltr">Quick classification of real systems (a common interview ask)</h4>
<div dir="ltr">
System | Partition behavior | Normal-operation behavior
-- | -- | --
DynamoDB | AP (or tunable) | EL by default, EC optional
Cassandra | AP (tunable via quorum) | EL by default, tunable
MongoDB (default) | CP-leaning | EC (reads go to primary)
Zookeeper / etcd | CP | EC (always consistent, at latency cost)
Spanner (Google) | CP | EC — but uses atomic clocks (TrueTime) to make consistency cheap enough to still be fast — worth its own deep-dive later

</div>
<hr>
<p dir="ltr"><strong>The one-sentence answer if asked "what's CAP theorem" in an interview</strong>: <em>"During a network partition, you must choose consistency or availability — you can't have both — and PACELC extends this by pointing out that even without a partition, you're still constantly trading latency against consistency."</em></p><!--EndFragment-->
</body>
</html>