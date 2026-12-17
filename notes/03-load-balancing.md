# 03 · Load Balancing

**Video:** [What is LOAD BALANCING? ⚖️](https://youtu.be/K0Ta65OqQkY)

**One line:** Spread requests evenly over N servers. `hash(id) % N` does that well, until N changes and almost every request moves to a different server.

## The problem (02:40)

- You add a second server. Now every request needs an answer to "which server?"
- **Load balancing** means spreading the load evenly across all N servers.

## Simple approach: hash mod N (04:04)

```
server = hash(request_id) % N
```

With N = 4 servers (examples from the video):

| Request | hash | % 4 | Server |
|---|---|---|---|
| R1 (id 10) | 3 | 3 | S3 |
| R2 (id 20) | 15 | 3 | S3 |
| R3 (id 35) | 12 | 0 | S0 |

If the hash is uniform, each server gets about **1/N** of the load (the **load factor**).

## Where it breaks: adding a server (06:42)

Go viral, add **S4**, so N = 5:

| Request | hash | % 4 → | % 5 → | Moved? |
|---|---|---|---|---|
| R1 | 3 | S3 | S3 | no |
| R2 | 15 | S3 | **S0** | yes |
| R3 | 12 | S0 | **S2** | yes |

One server added, and most requests land on a different server.

## Why that hurts: stickiness and cache (10:37)

- Real request IDs usually carry the **user ID**, so the same user always hashes to the **same server**.
- That lets each server **cache** its users' data (profiles and so on) instead of hitting the DB every time.
- When N changes, users get reshuffled to other servers, so the **cache is mostly useless** and the DB gets hammered.

```mermaid
flowchart LR
  U[User 42] -->|hash % 4| S3[S3: has user 42 cached ✅]
  U -.->|after adding S4: hash % 5| S0[S0: cold cache ❌ → DB]
```

## What we want instead (12:21)

When going from 4 to 5 servers, each old server gives up a **small slice**, so the new one gets 20% in total. The change should be as small as possible. That is what **consistent hashing** does (next lesson).

## Extra context (not from the video)

- **The video's "100 changed" count (08:08–10:26):** the pie example adds up what servers *lost* plus what they *gained*, so each moved number is counted twice. With the range split from 0–100 (4 × 25 → 5 × 20), **50 of 100 numbers** actually change servers.
- **With true `% N`, it's even worse.** Going from 4 to 5 servers, a key stays put only if `h % 4 == h % 5`. That holds for 4 of every 20 hash values, so about **80% of keys move**. In general, N → N+1 moves about N/(N+1) of keys. Consistent hashing moves only about 1/(N+1), around 20% here.
- **Mod N is fine** when the server count rarely changes, or when servers keep no per-user state (stateless, no local cache). Then a reshuffle costs nothing.

## Quick recall

1. What does `hash(id) % N` give you, and what is the load factor?
2. Why is it a problem if users move to different servers?
3. Why do real systems hash on user ID, not a random ID?
4. If your servers were fully stateless with no local cache, would mod N still be a problem?
5. What property should a better scheme have when a server is added?

<details>
<summary>Answers</summary>

1. An even spread of requests over N servers. Each server gets about 1/N of the load.
2. Their cached data sits on the old server, so the new server's cache is cold and requests fall through to the DB.
3. So the same user hits the same server every time (stickiness), and that server's cache can be reused.
4. Mostly no. Moving requests would be cheap because there's no state to lose.
5. Only a small fraction of keys (about 1/N) should move, taken a little from each old server.

</details>
