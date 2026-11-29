# 04 · System architecture

```mermaid
flowchart LR
 UI[User interface] --> I[Minecraft integration]
 I --> C[Command interpreter]
 C --> D[Device management]
 I --> T[Topology manager]
 D --> T
 I --> S[Simulation engine]
 S --> P[Packet processing]
 P --> R[Protocol processing]
 R --> D
 P --> T
 S --> V[Visualization projections]
 V --> UI
 T --> DB[Persistence]
 D --> DB
```

Arrows show information flow or service access. The headless core exposes intent, query, clock and snapshot contracts. Integration implements adapters. UI, storage and rendering consume values across this boundary. An architecture test should reject Minecraft, Fabric and graphics dependencies in core packages.

| Module | Contract and ownership |
|---|---|
| Integration | Translate placement, interaction, disconnect and tick callbacks into ordered intents with actor and world context. |
| Devices | Create typed device aggregates, validate settings and expose immutable port snapshots. |
| Topology | Own endpoint occupancy, link generations and adjacency. Apply connect/remove transactions atomically. |
| Simulation | Own clock, bounded calendar, timers and deterministic scheduling. |
| Protocols | Dispatch by EtherType, IP protocol and service port. Each handler returns local state updates, emissions and timer requests. |
| Packets | Construct typed immutable headers, encapsulate and decapsulate, clone envelope lineage on fan-out and record disposition. |
| Commands | Resolve grammar and session mode into the same validated operations used by forms. |
| UI | Own local focus, history, drafts and selected object. Refresh from accepted server revisions. |
| Visualization | Project retained events into spatial overlays and inspection rows. Sampling affects display only. |
| Persistence | Encode a consistent graph snapshot, migrate known schemas, validate references and restore in two passes. |

A configuration transaction checks permission and revision before modifying state, increments the revision once, then publishes a delta. Protocol state changes execute between transactions. See [decisions](DECISIONS.md) for alternatives.
