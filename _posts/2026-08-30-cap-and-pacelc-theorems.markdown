---
layout: post
title: "CAP Is Not a Menu"
description: "Everyone can recite pick two of three. Almost nobody can say what their system does the other 99% of the time. CAP, PACELC, and the tradeoff you make on every single request."
date: 2026-08-30 09:00:00 +0300
image: '/images/2026-08-30-cap-and-pacelc-theorems/cap-the-real-choice.svg'
tags: [System Design, Distributed Systems, Databases, Consistency, Fundamentals]
---

There is a triangle that gets drawn on a whiteboard in roughly every system design interview ever conducted. Consistency at one corner, Availability at another, Partition tolerance at the third. The candidate says "you can only pick two," the interviewer nods, and both parties move on having learned nothing.

<p align="center">
  <img src="/images/2026-08-30-cap-and-pacelc-theorems/nodding-along.gif" width="500"><br>
</p>


I have been on both sides of that whiteboard. The triangle is one of the most repeated and least understood ideas in distributed systems, and the reason is simple: **"pick two of three" is not what CAP says.** It is a slogan that survived because it fits on a slide.

Worse, CAP describes something that almost never happens. Your network is not partitioned right now. It probably will not be partitioned today. So what is the theorem telling you about the other 99.9% of your system's life?

Nothing. That is the part nobody mentions.

## What CAP actually says

Brewer proposed it as a conjecture in 2000. Gilbert and Lynch formalized and proved it in 2002, and their definitions are narrower than the folklore:

- **Consistency** here means *linearizability*. Every read returns the most recent completed write, as though there were one copy of the data and every operation happened at a single instant. This is not the C in ACID. More on that later, because the collision of those two Cs has caused more confused architecture reviews than any other naming accident in our field.
- **Availability** means every request to a non-failing node receives a non-error response. Note what is missing: any mention of *how fast*. A system that answers in four minutes is available by this definition. Your users would disagree.
- **Partition tolerance** means the system keeps operating when the network arbitrarily drops or delays messages between nodes.

The proof is almost embarrassingly simple once the definitions are pinned down. Split two nodes so they cannot talk. Write to one. Read from the other. That read either returns the new value — impossible, the message could not get through — or it returns the old value and breaks consistency, or it refuses to answer and breaks availability.

<p align="center">
  <img src="/images/2026-08-30-cap-and-pacelc-theorems/cap-the-real-choice.svg" width="700"><br>
</p>

Here is that scenario as code you can actually run:

```python
# Everyone agrees the balance is 100.
writer.put("balance", 100, w=3)

# The network splits. az-a on one side, az-b and az-c on the other.
network.partition(["az-a"], ["az-b", "az-c"])

# A withdrawal lands on az-a. Only az-a hears about it.
writer.put("balance", 50, w=1)

# az-b now has to answer a read. Two options, no third.
reader = client_in(nodes, network, "az-b")
available  = reader.get("balance", r=1)   # answer using whoever I can reach
consistent = reader.get("balance", r=3)   # refuse unless all three agree
```

**If you do not read Python,** three things carry every example in this post:

- `put("balance", 100, w=3)` means *save this value, and do not tell me it worked until 3 machines have confirmed it.* The `w` is how many confirmations you insist on before calling the write done.
- `get("balance", r=1)` means *fetch this value, asking 1 machine.* The `r` is how many machines must answer before you accept the result.
- `network.partition([...], [...])` cuts the cable between the two groups. Each group still works perfectly on its own — they simply cannot hear each other.

Those two numbers, `w` and `r`, **are** the tradeoff. Everything CAP and PACELC describe is a consequence of what you set them to.

Running it prints:

```
  Replica state for 'balance':
    az-a   50 (v2)
    az-b   100 (v1)
    az-c   100 (v1)

    choose A (r=1): ok=True,  returns 100      <- stale, the money is already gone
    choose C (r=3): ok=False, returns nothing  <- only 2 of 3 required replicas reachable
```

az-a knows the balance is 50. az-b and az-c still believe 100, and there is no way for them to find out otherwise. Asking one machine gets you a fast, confident, wrong answer. Insisting on all three gets you no answer at all. There is no setting of `r` that produces a fast, correct one.

Full script: [`demo_02_partition_forces_choice.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_02_partition_forces_choice.py)

## You do not pick P

Here is where the triangle actively misleads people.

Consistency and availability are properties you *choose*. Partition tolerance is not. Partitions are an event that the physical world inflicts on you: a switch dies, a fibre gets cut by a backhoe, a security group changes at 3am, a GC pause makes a healthy node look dead, a cloud provider has a bad afternoon in one availability zone.

<p align="center">
  <img src="/images/2026-08-30-cap-and-pacelc-theorems/the-network-decided.gif" width="420"><br>
</p>


You do not get to decline. If your data lives on more than one machine connected by a network, partitions are in your future whether you designed for them or not. The only question is whether your system behaves deliberately or accidentally when one arrives.

So "CA" is not an option on a menu. **A CA system is a system that has decided not to be distributed** — a single node, or a cluster that halts entirely the moment it cannot see itself. Every time someone labels a replicated database "CA," what they usually mean is "we have not thought about partitions, and we would like to keep not thinking about them."

The real statement is narrower and much more useful:

> **When a partition occurs, you must choose between consistency and availability.**

That is it. That is the whole theorem. It is a statement about behaviour during a specific failure mode, not a taxonomy of databases.

You can watch that happen:

```python
client.put("balance", 100, w=3)
client.get("balance", r=3)          # ok=True  -- everything is fine

network.partition(["az-a"], ["az-b", "az-c"])   # a switch dies
client.get("balance", r=3)          # ok=False -- nothing you configured changed
```

Nothing between those two reads was a decision. No setting was toggled, no flag was flipped. A cable stopped working, and the same request that succeeded a moment ago now fails.

The one configuration that shrugs this off is the one with nothing to disconnect:

```python
lone_nodes = {"only": Node("only")}   # a single machine, no network at all
lone.put("balance", 100, w=1)
lone.get("balance", r=1)               # ok=True, partition or no partition
```

That is what "CA" means in practice: not a clever third path, just a system with no cable to cut. The moment you add a second machine, you are in the same boat as everyone else.

Full script: [`demo_01_you_never_pick_p.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_01_you_never_pick_p.py)

## The question CAP refuses to answer

Now the interesting part. Partitions are rare. If CAP only constrains you during partitions, it says nothing at all about the overwhelming majority of your system's operating life.

And yet you are still making a tradeoff during that time. Consider a write that must be acknowledged by a quorum across three availability zones. No partition, everything healthy — that write still costs a network round trip to the furthest replica before you can confirm it. Ten, twenty, sixty milliseconds, depending on geography.

You can skip the wait. Acknowledge locally, replicate in the background, get your write latency down to single digits. You have just traded consistency for latency, on a perfectly healthy network, with no partition anywhere in sight.

Watch what CAP has to say about a healthy cluster:

```python
# No partition anywhere. Everything is working.
client.put("balance", 100, w=3)

client.get("balance", r=1)   # ok=True, value 100, 0 ms
client.get("balance", r=3)   # ok=True, value 100, 76 ms
```

Both reads are correct. Both reads succeed. The cautious one and the reckless one are indistinguishable on every axis CAP measures — and yet one of them took 76 milliseconds and the other took none.

CAP cannot express that difference, because CAP only speaks during partitions and there is no partition here. Which is a problem, given this is what your system is doing essentially all of the time.

Full script: [`demo_03_cap_is_silent_when_healthy.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_03_cap_is_silent_when_healthy.py)

CAP has no vocabulary for this. **PACELC does.**

## PACELC

Daniel Abadi proposed it in 2012, and it reads as an extension of CAP with the missing half bolted on:

> **if (P) then A or C, Else L or C**

If there is a **P**artition, choose **A**vailability or **C**onsistency. **E**lse — the normal case, everything healthy — choose **L**atency or **C**onsistency.

<p align="center">
  <img src="/images/2026-08-30-cap-and-pacelc-theorems/pacelc-decision-tree.svg" width="700"><br>
</p>

The "else" branch is the one that actually shapes your architecture, because it applies continuously. It is the tradeoff you are making right now, on this request, and the one after that.

Put a number on it. Same healthy cluster, same write, three different demands for confirmation:

```python
for w in (1, 2, 3):
    result = client.put("balance", 100, w=w)
    print(w, result.elapsed_ms)
```

```
    w=1  (local ack)            0 ms
    w=2  (quorum)              24 ms
    w=3  (every replica)       76 ms
```

Each extra confirmation means waiting for a machine that is physically further away to reply. The second availability zone is 12 milliseconds away, so insisting it confirms costs a 24ms round trip. The third is 38 milliseconds away: 76ms.

Nothing is broken. No partition is happening. You are simply paying, in latency, for the number of machines you insisted on hearing from — on this request, and the next one, and every one after that. **That** is PACELC's `Else` branch, and it is a bill that arrives continuously.

Full script: [`demo_04_pacelc_else_latency.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_04_pacelc_else_latency.py)

<p align="center">
  <img src="/images/2026-08-30-cap-and-pacelc-theorems/still-waiting-for-quorum.gif" width="400"><br>
</p>


Systems get classified with two letters:

- **PA/EL** — Cassandra, DynamoDB in its default mode, Riak. Stay up during a partition, stay fast when healthy, reconcile divergence afterwards. You are accepting that a read may be stale, always.
- **PC/EC** — HBase, VoltDB. Refuse to serve wrong answers during a partition, and pay the coordination cost even when healthy. Predictable correctness, predictable latency floor.
- **PC/EL** — the rarer corner. Yahoo's PNUTS is the classic example: strict during partitions, relaxed for speed the rest of the time.

Spanner deserves a footnote, because it gets cited as proof that the tradeoff can be escaped. It cannot. Spanner buys EC behaviour with atomic clocks, GPS receivers, and a `commit-wait` that deliberately pauses transactions until timestamp uncertainty has passed. That is not escaping the latency-consistency tradeoff. That is paying it in hardware and accepting a latency floor as the price.

## The classification is a lie, and that is fine

Labelling a whole database "AP" or "CP" is a useful shorthand and a poor model of reality. Modern systems make the choice **per operation**, not per cluster.

DynamoDB will give you an eventually consistent read by default and a strongly consistent one if you ask — for roughly double the read capacity cost and higher latency. Cassandra lets you set consistency level per query: `ONE` for a fast, possibly stale read, `QUORUM` when it matters, `ALL` when you want to feel the pain. MongoDB exposes write concerns and read concerns that move it across the quadrants depending on how you configure them.

There is one piece of arithmetic worth carrying around. With `N` replicas, a read waiting for `R` responses and a write waiting for `W` acknowledgements are guaranteed to overlap — the reader cannot miss the newest write — exactly when `R + W > N`. Quorum reads and writes across three replicas (`R = W = 2`) satisfy it. `R = W = 1` does not, which is precisely why that configuration is the fast one.

You do not have to take the arithmetic on faith. Write a value with `w` confirmations, read it back from a different availability zone with `r`, and check whether the reader saw it:

```python
writer.put("balance", 50, w=w)            # w machines confirm the new value
observed = reader.get("balance", r=r)     # r machines get asked for it
stale = observed.value != 50              # did the reader miss it?
```

Sweeping every combination at `N = 3`:

```
    W  R  R+W   read saw   stale?   R+W>N predicts
    -  -  ---   --------   ------   -------------
    1  1   2      100        True     stale possible
    1  2   3      100        True     stale possible
    1  3   4      50         False    fresh
    2  1   3      100        True     stale possible
    2  2   4      50         False    fresh
    2  3   5      50         False    fresh
    3  1   4      50         False    fresh
    3  2   5      50         False    fresh
    3  3   6      50         False    fresh

  Rows where observation contradicts the rule: 0
```

The intuition underneath is simple counting. If you wrote to 2 machines out of 3 and you ask 2 machines out of 3, then whichever two you ask, **at least one of them must be a machine you wrote to** — there simply are not enough machines for the two groups to avoid each other. That guaranteed overlap is the entire mechanism. When the groups are small enough to miss each other (`1 + 1` out of 3), the reader can and does come back with the old value.

Full script: [`demo_06_quorum_math.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_06_quorum_math.py)

Which means the useful question in a design review is never "is our database AP or CP." It is:

**"For this specific operation, what does the user experience when a replica is behind?"**

Show a slightly stale follower count — nobody notices, nobody cares, take the fast path. Show a stale account balance and let someone withdraw against it twice — now you have a reconciliation problem with legal implications. Same database, same cluster, two completely different correct answers.

Both of these run against the same cluster, in the same moment:

```python
feed    = reader.get("feed_count", r=1)   #  0 ms, may be stale
balance = reader.get("balance",    r=3)   # 76 ms, guaranteed current
```

```
    feed_count  r=1  -> 1200 (truth is 1201)   0 ms
                       stale by one. Nobody will ever notice.

    balance     r=3  -> 20   (truth is 20)    76 ms
                       correct, and worth the wait.
```

One line asks a single machine and accepts whatever it says. The other insists all three agree. Same database, same cluster, same second — and both are the right call for their own question.

Deciding "our database is AP" or "our database is CP" would have forced one of those two answers onto both reads. Either the follower count costs 76ms for no reason anybody can perceive, or the account balance is served fast and wrong.

Full script: [`demo_05_per_operation_consistency.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_05_per_operation_consistency.py)

## Three misreadings worth killing

**"CAP's C is ACID's C."** It is not, and the overlap in naming is pure coincidence. ACID's Consistency means a transaction moves the database from one valid state to another, respecting your declared constraints — foreign keys, uniqueness, check constraints. CAP's Consistency is linearizability: an ordering guarantee about what concurrent readers observe across replicas. A system can satisfy one and violate the other.

<p align="center">
  <img src="/images/2026-08-30-cap-and-pacelc-theorems/two-different-cs.gif" width="500"><br>
</p>


This one is worth running, because the two Cs are easiest to tell apart when you watch them come apart:

```python
def non_negative(value):
    return value >= 0        # every machine enforces this rule on its own

network.partition(["az-a"], ["az-b", "az-c"])

# Withdraw 80 on one side of the split, 30 on the other.
client_in(nodes, network, "az-a", clock=clock).put("balance", 20, w=1)
client_in(nodes, network, "az-b", clock=clock).put("balance", 70, w=2)
```

```
  Constraint 'balance >= 0' rejected an overdraft: True

  Replica state for 'balance':
    az-a   20 (v3)
    az-b   70 (v4)
    az-c   70 (v4)

  Every replica satisfies balance >= 0: True
  Account started with 100, 110 was withdrawn.
```

Read that last pair of lines slowly. **Every machine passed its own integrity check** — no balance anywhere went negative, and an attempted overdraft was rejected outright. That is ACID's Consistency, working exactly as designed, on every replica, at every instant.

And yet 110 came out of an account that held 100, and the cluster is now sitting on two different answers about how much is left. That is CAP's Consistency, thoroughly violated.

Neither property failed at its job. They are simply different jobs that happen to share a letter. ACID's C asks "is this one machine's data valid?" CAP's C asks "do all the machines agree on what happened, and in what order?" You can have either without the other.

Full script: [`demo_07_cap_c_is_not_acid_c.py`](https://github.com/thiagocruzrj/demos-blog/blob/main/cap-and-pacelc-theorems/demos/demo_07_cap_c_is_not_acid_c.py)

**"Available means up."** Availability in CAP means a non-failing node answers *something*. It says nothing about latency, and a response that arrives after your client's timeout is, from the user's perspective, indistinguishable from an outage. This is precisely why PACELC's L matters more day to day than CAP's A.

**"NoSQL is AP, SQL is CP."** The categories are orthogonal. Plenty of NoSQL stores are strongly consistent, and plenty of relational systems with asynchronous read replicas will happily serve you a stale row. The data model and the consistency model are separate decisions that happened to correlate in marketing material around 2010.

## What to take into your next design review

Ask these, in order, and you will get further than any triangle will take you:

1. **When a partition happens — and it will — what should this operation do?** Serve possibly-stale data, or fail loudly? Answer per operation, not per system.
2. **What is the cost of the "else" branch?** How much latency are you paying for consistency when everything is healthy, and is that the right trade for this specific call path?
3. **What is the blast radius of a stale read here?** A wrong number on a dashboard is an annoyance. A wrong number in an inventory check is oversold stock and an angry customer.
4. **Can you push the choice to the caller?** Tunable consistency exists precisely so one storage layer can serve both the feed and the ledger.

## Run it yourself

None of the above is a thought experiment. Every claim in this post is a script you can run and argue with, in [thiagocruzrj/demos-blog](https://github.com/thiagocruzrj/demos-blog/tree/main/cap-and-pacelc-theorems).

```bash
git clone https://github.com/thiagocruzrj/demos-blog.git
cd demos-blog/cap-and-pacelc-theorems
python run_all.py
```

No dependencies, no virtualenv, Python 3.9 and up. It simulates three replicas across three availability zones with realistic inter-AZ latency, a network you can partition on command, and per-operation `R`/`W` tuning. Latency is simulated rather than slept, so the whole thing finishes instantly and produces the same numbers every time.

There is deliberately no consensus algorithm in it. Raft would bury the tradeoff under election and log-replication machinery, and the tradeoff is the entire point.

The test suite asserts each demo's conclusion rather than its output, so if a change ever breaks a demonstration it fails loudly instead of printing something that merely looks convincing:

```bash
python -m unittest discover -s tests -t .
```

CAP was never a menu of three things to choose two from. It is a proof that one specific failure forces one specific decision. PACELC is the more honest version, because it admits you are making that decision constantly — every request, every day, partition or not.

The triangle fits on a slide. The tradeoff does not.
