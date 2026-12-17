# 02 · Horizontal vs Vertical Scaling

**Video:** [System Design BASICS: Horizontal vs. Vertical Scaling](https://www.youtube.com/watch?v=xpDnVSmNFX0)

**One line:** To handle more requests, buy a **bigger machine** (vertical) or **more machines** (horizontal). Real systems use both.

## Setup (00:00–02:30)

- Your code becomes a service by exposing an **API**. A client sends a **request** and gets a **response** back.
- Running it on your own desktop is risky: power cuts, configuration and DB setup are all on you. So you host it on the **cloud**.
- The cloud is just someone else's computers that you rent, like AWS. They handle reliability and setup, so you can focus on business needs.

## Scalability (03:10)

Scalability is the ability to handle more requests by adding resources.

```mermaid
flowchart LR
  subgraph V[Vertical: bigger box]
    R1[Requests] --> BIG[(One big server)]
  end
  subgraph H[Horizontal: more boxes]
    R2[Requests] --> LB[Load balancer]
    LB --> S1[Server]
    LB --> S2[Server]
    LB --> S3[Server]
  end
```

## The 5 differences (04:03)

| | Vertical (bigger) | Horizontal (more) |
|---|---|---|
| Load balancing | Not needed | **Needed** |
| Failure | **Single point of failure** | Resilient: other servers take over |
| Communication | Inter-process (**fast**) | Network calls / RPC (**slow**) |
| Data consistency | **Consistent**: all data in one place | Hard: atomic transactions across servers would need locks everywhere, so systems use looser guarantees |
| Limit | **Hardware ceiling** | Scales about linearly as users grow |

**Memory trick:** vertical wins on **speed + consistency**, horizontal wins on **resilience + scale**.

## Real world = hybrid (06:24)

- Scale horizontally, but make each machine as big as you can afford.
- Start with vertical scaling. Move to horizontal once users and traffic grow.
- The design questions to ask: **Is it scalable? Resilient? Consistent?** There is always a trade-off.

## Extra context (not from the video)

- Horizontal scaling hurts consistency mostly when **data or state is split across machines**. Stateless app servers in front of one database are easy to scale out. The hard part is scaling the database.
- "Linear" scaling is the ideal case. Shared bottlenecks (one DB, cross-server coordination) can eat into the gains.

## Quick recall

1. Which approach has a single point of failure, and why?
2. Why are calls between horizontally scaled servers slower?
3. Why is data consistency harder with many machines?
4. You're a new startup with 100 users. Which do you pick, and when would you switch?
5. If the requirement became "the app must never go down, even if a server dies," what changes?

<details>
<summary>Answers</summary>

1. Vertical: it's one machine, so if it dies, everything is down.
2. They talk over the network (RPC, I/O), not through fast inter-process communication on one box.
3. An atomic transaction across servers would need locks on every server or database involved, which is impractical. So systems settle for looser guarantees.
4. Vertical first because it's simple and consistent. Switch to horizontal as traffic grows and you near the hardware limit.
5. You need horizontal scaling (at least 2 servers plus a load balancer), so one failure doesn't take down the service.

</details>
