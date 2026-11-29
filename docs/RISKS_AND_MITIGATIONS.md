# Feasibility and risk register

A switched LAN needs a small set of typed headers, bounded event operations and a world binding. It can be tested end to end without rendering. Classroom concurrency, dynamic routing and reliable transport each introduce independent state machines and need separate release gates.

| Risk / trigger | Design response | Evidence / responsible area |
|---|---|---|
| Broadcast multiplication after topology edit | Reject bridge loops in MVP, cap enqueue work and count drops. | Triangle rejected without changing graph. Topology. |
| Tick stalls under high fan-out | Measure scheduler and projections separately, divide budget among ready labs. | Saturated lab alongside idle and lightly loaded controls. Engine. |
| Split save across chunks | World-level versioned graph and generation-aware bindings. | Interrupt save, reload, inspect endpoint uniqueness. Persistence. |
| Divergent student views | Revision checks, scoped authorization and resnapshot. | Concurrent stale edit and reconnect. Integration. |
| Protocol simplification teaches incorrect inference | Show profile limitations and actual drop location in inspector. | Instructor reviews golden traces against references. Protocols. |
| Snapshot dependency changes under same selector | Capture resolution and evaluate reproducible pin in phase 1. | Independent build report compared to baseline. Build owner. |
| Third-party asset or branding confusion | Original screens, original models, asset inventory and project-name review before release. | Review distribution metadata and notices. Product. |
| Scope expansion delays first exercise | Gate features on a learner scenario and the phase 9 MVP evidence. | Product reviews traceability before adding dependencies. |
