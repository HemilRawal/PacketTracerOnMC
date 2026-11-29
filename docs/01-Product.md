# 01 · Product requirements

A student can memorize subnetting rules yet struggle to explain why a switch broadcasts an ARP request before a successful ping. This platform makes that sequence observable inside a world the student builds.

**Confirmed objective.** Construct a topology, configure endpoints, predict the next hop, run an experiment and explain the observed result. An instructor needs repeatable starting conditions and evidence of learning. A multiplayer lab facilitator needs independent student workspaces and control over shared configuration.

**Proposed MVP.** In one dimension on an integrated server, place two PCs and a switch, cable available ports, assign static IPv4 addresses, ping, pause, step, inspect Ethernet/ARP/IPv4/ICMP, disable a port, diagnose the failure and reload the lab. A third PC demonstrates the difference between flooding and learned unicast. Phases 1–6, the PC/switch subset of 8, and 9 form the release gate. Phase 7 can proceed independently.

**Success evidence.** Record completion without instructor intervention, whether students correctly predict broadcast recipients, whether they identify a disabled port from the trace, and whether a saved lab reproduces its result. Establish thresholds after a pilot with novice learners. Every MVP acceptance fixture must pass before release.

**Later use cases.** An intermediate student connects subnets and traces TTL expiry. An instructor distributes a broken DHCP/DNS lab and grades the repaired topology. Peers observe the same experiment in a shared session.

**Boundaries.** Synthetic traffic only. Real network bridging, vendor configuration import, certification equivalence, physical signal fidelity and general-purpose operating systems are outside scope. Original assets, terminology and layouts require provenance review. Assume creative-mode placement for the first lab. Survival recipes and classroom assessment thresholds remain open.

See [functional contracts](02-Functional.md) and [release gates](12-Roadmap.md).
