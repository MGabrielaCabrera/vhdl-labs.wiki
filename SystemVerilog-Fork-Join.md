## SystemVerilog Fork/Join

## `fork...join_none`
- The parent thread does not block at all and continues immediately past the `join_none`.
- The spawned child threads do not start executing until the parent suspends or yields (e.g., hits a delay, event, or finishes its active execution).
- If the parent has a `#0` right after the `join_none`, that zero-delay suspension is enough to give the children their first chance to run.
- Child threads are independent — they survive the parent thread and keep running even after the parent's `initial` block ends.
- The only ways to kill child threads explicitly are `disable fork` or `$finish`.

## `fork...join_any`
- The parent thread blocks at the join until at least one child finishes.
- During that block, all children run in parallel.
- Once the fastest child finishes, the parent continues — but the remaining children stay alive and keep running independently.

## `fork...join`
- The parent thread blocks until all children finish.
- No children are left running when the parent continues.

## Key distinction vs other languages
In languages like C, child threads are typically killed when the parent ends. In SystemVerilog, child threads spawned with `fork...join_none` or `fork...join_any` survive the parent and only die when the simulation ends or `disable fork` is called.

## Comparison Table

| | `join` | `join_any` | `join_none` |
|---|---|---|---|
| Parent blocks | Until **all** finish | Until **one** finishes | **Never** |
| Children run in parallel with parent | No | Yes | Yes (once parent yields) |
| Remaining children when parent continues | None | Still alive | All still alive |
| Children start executing | Immediately | Immediately | Once parent suspends/yields |

> **Key takeaway:** The last row is the most critical difference for `join_none` — children are queued but **not immediately active**, unlike `join` and `join_any` where children start running right away since the parent is blocked.
