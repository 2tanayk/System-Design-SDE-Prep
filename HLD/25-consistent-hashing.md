# Consistent Hashing

## 1. The problem with modulo hashing

A common way to assign a key to one of N servers is:

```
server = hash(key) % N
```

For example, with three servers (A, B, C):

| Key | Hash value | Calculation | Server |
|---|---:|---:|---|
| key-1 | 10 | 10 % 3 = 1 | B |
| key-2 | 20 | 20 % 3 = 2 | C |
| key-3 | 30 | 30 % 3 = 0 | A |
| key-4 | 40 | 40 % 3 = 1 | B |

Now add a fourth server. The calculation changes to `hash(key) % 4`:

| Key | Hash value | Old (mod 3) | New (mod 4) |
|---|---:|---|---|
| key-1 | 10 | B | C |
| key-2 | 20 | C | A |
| key-3 | 30 | A | C |
| key-4 | 40 | B | A |

In this illustrative example, every key moves. In real workloads, modulo hashing can remap a large fraction of keys whenever the number of servers changes.

This is **mass remapping**. In a distributed cache, for example, many keys may suddenly be looked up on different servers, causing cache misses and extra load on the database.

We want to add or remove a server without reshuffling most of the keys.

## 2. The hash ring

Consistent hashing maps both servers and keys onto a circular hash space called a **hash ring**.

For example, imagine a ring with positions from 0 to 99.

- Hash each server's identity to determine its position on the ring.
- Hash each key to determine its position on the same ring.

Suppose the physical servers land at these positions:

| Server | Ring position |
|---|---:|
| A | 20 |
| B | 50 |
| C | 80 |

And keys land here:

| Key | Ring position |
|---|---:|
| user-1 | 10 |
| user-2 | 25 |
| user-3 | 60 |
| user-4 | 90 |

### Assignment rule

Starting from a key's position, move **clockwise** around the ring until the first server is encountered. That server is responsible for the key.

| Key | Key position | First server clockwise | Assigned server |
|---|---:|---|---|
| user-1 | 10 | A at 20 | A |
| user-2 | 25 | B at 50 | B |
| user-3 | 60 | C at 80 | C |
| user-4 | 90 | A at 20 (wrap around) | A |

If no server exists at a higher position, traversal wraps around to the beginning of the ring.

## 3. What happens when a server is added?

Now add Server D at position 65.

The ring's server positions are now:

```
A: 20 -> B: 50 -> D: 65 -> C: 80 -> (wrap to A)
```

Re-evaluate the keys:

| Key | Position | Before | After |
|---|---:|---|---|
| user-1 | 10 | A | A |
| user-2 | 25 | B | B |
| user-3 | 60 | C | D |
| user-4 | 90 | A | A |

Only user-3 moves, from C to D. D is now the first server clockwise from position 60. The other keys still encounter the same first server as before.

**Core benefit:** adding a server remaps only the keys in the portion of the ring that the new server takes over, rather than remapping most keys.

When a server is removed, only the keys assigned to that server need to move to the next available server clockwise.

## 4. Virtual nodes (vnodes)

A basic ring can distribute servers unevenly. One physical server might own a large section of the ring, while another owns a small section. This can create uneven key distribution and hotspots.

**Virtual nodes** address this by assigning multiple positions on the ring to each physical server.

For example:

| Physical server | Virtual nodes |
|---|---|
| A | A1, A2, A3, A4 |
| B | B1, B2, B3, B4 |
| C | C1, C2, C3, C4 |

Each virtual node is independently hashed to a position on the ring. A physical server therefore owns several smaller ring segments instead of one large continuous segment.

Benefits:

- More even distribution of keys.
- Reduced chance that one physical server owns a disproportionately large section.
- Easier rebalancing when nodes are added or removed.
- Different-capacity servers can be assigned different numbers of virtual nodes; a more powerful server can receive more.

Virtual nodes improve distribution but do not guarantee perfectly equal load. Key popularity and request cost can still be uneven.

## 5. Where is consistent hashing useful?

| Use case | Why it helps |
|---|---|
| Distributed caching | Minimize cache remapping when cache nodes change |
| Distributed databases | Assign keys or partitions to nodes |
| Distributed storage | Distribute data across storage nodes |
| Request routing | Keep a key or client mapped to a relatively stable node |

For example, a distributed cache with multiple Redis nodes can use consistent hashing to determine which node should hold a particular key.

Consistent hashing is a **key-to-node placement strategy**. It is not a cache eviction policy and does not, by itself, provide replication or fault tolerance.

## 6. Consistent hashing vs. modulo hashing

| Feature | Modulo hashing | Consistent hashing |
|---|---|---|
| Mapping | `hash(key) % N` | Hash ring |
| Adding a server | Can remap many keys | Remaps a limited portion |
| Removing a server | Can remap many keys | Moves keys assigned to the removed server |
| Distribution | Depends on hash and server count | Virtual nodes improve distribution |
| Complexity | Simple | More involved |

## 7. SDE-2 interview priorities

You should be able to explain:

1. Why modulo hashing causes mass remapping when the number of servers changes.
2. How servers and keys are placed on a hash ring.
3. The clockwise traversal rule, including wrap-around.
4. Why adding or removing a server remaps only a subset of keys.
5. Why virtual nodes improve distribution.

You generally do not need to implement a production-grade consistent hashing algorithm from scratch for an SDE-2 interview. Focus on the intuition, dry run, and trade-offs.

## 8. Interview-ready summary

- **Problem:** modulo hashing can remap many keys when the server count changes.
- **Hash ring:** servers and keys are mapped to positions in a circular hash space.
- **Assignment:** a key belongs to the first server encountered clockwise from its position.
- **Adding a server:** only keys in the new server's portion of the ring move.
- **Removing a server:** its keys move to the next server clockwise.
- **Virtual nodes:** multiple ring positions per physical server improve distribution and rebalancing.
- **Use cases:** distributed caches, databases, storage systems and request routing.

**Remember:** consistent hashing minimizes remapping when the set of servers changes; virtual nodes help distribute ownership more evenly.
