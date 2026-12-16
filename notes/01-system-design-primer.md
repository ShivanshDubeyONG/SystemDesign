# 01 · System Design Primer

**Video:** [System Design Primer ⭐️: How to start with distributed systems?](https://www.youtube.com/watch?v=SqcXvc3ZmRU)

**One line:** Scale a pizza shop step by step, and each fix maps to a system design concept.

## The pizza shop story → tech terms

| Problem in the shop | Fix | Tech name |
|---|---|---|
| One chef can't keep up | Make the chef work harder or faster, pay more | **Vertical scaling**: a bigger machine |
| Chef wastes peak time on prep | Make pizza bases at 4 AM | **Preprocessing** in off-peak hours (e.g. cron jobs) |
| Chef calls in sick, so no business | Keep a backup chef | Avoid a **single point of failure** (master-slave / backup) |
| Still growing | Hire more chefs | **Horizontal scaling**: more similar machines |
| Chefs have specialties | Garlic bread team and pizza team, each scaled separately | **Microservices**: clear responsibilities, scale each one alone |
| Power cut or lost license closes the shop | Open a second shop somewhere else | **Distributed system**: fault tolerant and closer to users |
| Which shop gets the order? | A central router picks the fastest *total* time | **Load balancer** |
| Delivery doesn't care if it's pizza | Run delivery and the kitchen separately | **Decoupling** |
| Faulty oven, broken bike | Record events and find patterns | **Logging and metrics** |
| Tomorrow, deliver burgers too | Don't hard-code "pizza" anywhere | **Extensibility** |

## Load balancer example (05:46)

Route by **total time to the customer**, not by distance or at random:

- Shop 1: 60 min queue + 5 min make + 10 min deliver = **75 min**
- Shop 2: short queue, total = **65 min** ✅

The router needs **real-time updates** from both shops to make this call.

```mermaid
flowchart LR
  C[Customer] --> LB[Load balancer]
  LB -->|75 min| S1[Shop 1]
  LB -->|65 min ✅| S2[Shop 2]
  S1 & S2 --> D[Delivery agents]
  D --> C
```

## HLD vs LLD (08:22)

- **High-level design (HLD):** servers, components, and how the systems talk to each other. This is what the channel covers.
- **Low-level design (LLD):** the code itself: classes, objects, function signatures, clean code.

## Extra context (not from the video)

- Today "master-slave" is usually called **primary-replica** or **leader-follower**. The replica copies the primary's data, so it can take over when the primary fails.
- Vertical scaling hits a hardware ceiling and leaves you with one machine that can fail. Horizontal scaling has no hard ceiling, but you need a load balancer, network calls, and data that stays consistent across machines.

## Quick recall

1. Vertical or horizontal scaling: which one still leaves a single point of failure?
2. Why open a second shop when the first one is doing fine?
3. What should the load balancer optimize for, and what does it need to do that?
4. If the delivery app was built only for pizza, which principle did you break?
5. If you could only afford one machine and orders spiked at lunch, what would you do?

<details>
<summary>Answers</summary>

1. Vertical: it's still one machine.
2. Fault tolerance (power cut, lost license) and faster responses for nearby customers.
3. Total time to the customer. It needs real-time updates from each shop.
4. Decoupling and extensibility.
5. Scale vertically and preprocess in off-peak hours, so peak time only goes to real orders.

</details>
