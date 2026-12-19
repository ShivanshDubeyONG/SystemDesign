# 04 · Consistent Hashing

**Video:** [What is CONSISTENT HASHING and Where is it used?](https://youtu.be/zaRkONvyGr8)

**One line:** Put requests and servers on the same **hash ring**. Each request goes **clockwise to the nearest server**. Adding or removing a server only moves the keys next to it.

Builds on [03 · Load Balancing](03-load-balancing.md), where adding a server to `% N` reshuffled almost everyone.

## The ring (00:30)

- Hash values `0 … M-1` are bent into a **ring**: after M-1 comes 0 again.
- **Requests:** `hash(request_id) % M` gives a point on the ring.
- **Servers:** `hash(server_id) % M` gives a point on the **same** ring.
- **Rule (03:00):** from the request's point, walk **clockwise**. The first server you hit serves it.

Uniform hashes mean evenly spaced servers in theory, so each server gets about **1/N** of the load.

## Worked example (made-up numbers, ring 0–99)

Servers sit at **S1 = 10, S2 = 40, S3 = 70, S4 = 90**.

| Request at | Clockwise → | Server |
|---|---|---|
| 5 | 10 | S1 |
| 35 | 40 | S2 |
| 55, 62 | 70 | S3 |
| 80 | 90 | S4 |
| 95 | wraps → 10 | S1 |

**Add S5 at 60:** only the arc 41–60 changes owner, moving from S3 to S5. Request 55 moves to S5. Everything else stays where it was. ✅

**Remove S2 (crash):** its arc 11–40 goes to the next server clockwise, S5. Nobody else is affected.

```mermaid
flowchart LR
  R[Request at 55] -->|clockwise| S5[S5 at 60 ✅ new]
  S5 -.->|before S5 existed| S3[S3 at 70]
```

Compared with `% N`, only **one neighbour** is affected, not almost every key.

## The catch: skewed load (06:03)

- With only 4 servers, the random positions can be **uneven**. One server might own a huge arc, half the ring.
- When a server dies, **its whole arc goes to one neighbour**, which can overload it.

## Fix: virtual servers (07:05)

- Use **K hash functions** on each server ID, so each server lands on **K points** on the ring.
- 4 servers × K = 3 gives **12 points**, so the arcs are much more even.
- If a server is removed, its K points disappear and their load spreads across **several** servers, not dumped on one neighbour.
- Adding a server works the same way: it takes a little load from many servers.
- The video suggests **K ≈ log N or log M** to make skew very unlikely.

## Where it's used (09:41)

Distributed **web caches** and **databases**: anywhere data or requests are spread over servers that come and go.

## Extra context (not from the video)

- In practice, virtual nodes are usually made with **one hash function over different labels** (`hash("S3#1")`, `hash("S3#2")`, …) instead of K different hash functions. The effect is the same.
- Amazon's **Dynamo** paper is a well-known real use: consistent hashing with virtual nodes to partition data across storage nodes ([Dynamo, SOSP 2007](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)).
- Finding the next server clockwise means keeping server positions **sorted** and doing a **binary search**: `O(log(N·K))` per lookup.

## Quick recall

1. On the ring, how is a request assigned to a server?
2. You add one server. Which keys move?
3. Why can a ring with only 4 servers be unbalanced?
4. What are virtual servers, and how do they help when a server crashes?
5. If servers kept crashing often, why would a higher K matter even more?

<details>
<summary>Answers</summary>

1. Hash the request onto the ring and walk clockwise to the first server.
2. Only the keys on the arc between the new server and the server before it. They move from one neighbour to the new server.
3. Random positions can leave one server with a huge arc. With few points, there's not enough averaging.
4. Each server gets K points on the ring (from K hashes). The ring is more evenly split, and a crashed server's load spreads over many servers.
5. Each crash dumps the dead server's arcs on its neighbours. More points means that load spreads thinly across many servers, so no single neighbour gets overloaded.

</details>
