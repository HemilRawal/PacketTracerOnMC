# 03 · Quality requirements

| ID | Attribute | Verification criterion |
|---|---|---|
| N1 | Performance | Measure server tick p50/p95/p99, calendar backlog and virtual progress against an idle-world control. Reduce budget until the server remains responsive under sustained traffic. |
| N2 | Memory | Cap capture, events, per-link bytes and pending ARP. During repeated place/run/remove cycles live state returns to baseline after retention expires. |
| N3 | Scale | Sweep lab count, ports, fan-out and active flows independently. An idle graph schedules no per-device work. A saturated lab cannot starve another. |
| N4 | Reliability | Replay the same seed and ordered commands at varied render rates. Compare ordered event types, fields and final state. |
| N5 | Maintainability | Run engine fixtures with a plain JVM. Review module imports and prohibit client classes in common entry points. |
| N6 | Extensibility | Add a fixture protocol via registered type and handler. Existing forwarding scenarios retain their results. |
| N7 | Security | Reject oversized payloads, invalid IDs, out-of-range settings and unauthorized edits before state changes. Test simulated addresses without host socket access. |
| N8 | Multiplayer | On stale revision reject edit and return current view. On reconnect discard obsolete deltas and acquire a fresh snapshot. |
| N9 | Save/load | Round-trip durable graph and migrate a previous schema fixture. Unknown version preserves source and prevents writes. No dangling endpoint becomes active. |
| N10 | Server compatibility | Launch integrated and dedicated servers separately. Place a supported device without linkage to client rendering classes. |
| N11 | Mod compatibility | Use namespaced registry IDs and payloads. Test base Fabric and one documented coexistence fixture. Record exact versions and observed conflicts. |

Capacity and latency thresholds are open. Proposed characterization workloads start with 3, 30 and 300 devices. These are benchmark inputs requiring validation. Publish hardware, JVM, heap cap, render distance, topology, seed, active senders, tick budget and capture settings with results. Select release limits only after both simulation fidelity and game responsiveness are measured.
