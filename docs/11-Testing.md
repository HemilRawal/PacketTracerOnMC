# 11 · Verification strategy

Use headless unit fixtures for address math, timer order, queue accounting, route selection and each protocol row in [07](07-Protocols.md). Compose real device models in seeded integration graphs. Run placement, lifecycle and renderer checks separately on integrated and dedicated servers. Keep golden traces limited to observable headers, ports, virtual times and reasons. Reinitialize caches unless the fixture explicitly needs warm state.

| Case | Exercise | Expected observation |
|---|---|---|
| T1 | Place/remove a typed device | Replace a PC at the same block. Its new ID differs and the old cables disappear. |
| T2 | Index links by stable endpoint | Unload and reload a chunk. Adjacency and device identities survive. |
| T3 | Connect two available same-dimension ports atomically | Select an occupied endpoint. Both original port assignments survive rejection. |
| T4 | Apply validated IPv4 address and contiguous mask together | Commit .10/24 then enter 255.0.255.0. The first configuration survives. |
| T5 | Learn source addresses and select egress | On a three-port switch, the first broadcast reaches both peers. The learned unicast reply reaches only the source. |
| T6 | Forward through connected and static prefixes | With overlapping /16 and /24 routes select /24, decrement TTL once and replace both link addresses. |
| T7 | Schedule, inspect and step deliveries | Pause before arrival. A single step processes one event and repeated runs produce identical traces. |
| T8 | Resolve an on-link peer and exchange ICMP echo | Empty caches produce ARP request/reply before echo request/reply. A second ping uses the cached address. |
| T9 | Parse scoped commands and print domain results | PC ping returns matching sequence and virtual round trip time. A switch-only command yields a mode error. |
| T10 | Edit and inspect selected devices | Keyboard-only user can submit a valid address, inspect a frame and return focus to the selected device. |
| T11 | Expose correlated forwarding and drop events | Select a failed ping and find its last device, port, virtual timestamp and reason. |
| T12 | Toggle port state and diagnose lost connectivity | Disable the PC port, observe link-down, enable it and repeat ping successfully. |
| T13 | Load isolated exercises and grade observable outcomes | Repair a wrong mask, achieve the target exchange and reset to the original fixture. |
| T14 | Serialize edits and authorize roles | Two editors submit the same base revision. One succeeds and the other refreshes. A viewer cannot commit. |
| T15 | Save durable configuration | Reopen a wired LAN. Addresses and links survive, caches start empty and a fresh ping succeeds. |
| T16 | Assign leases and resolve simulated names | Two clients receive distinct leases and resolve the same A record via the simulated DNS server. |
| T17 | Model VLAN boundaries and tagged links | Two access ports in distinct VLANs cannot exchange broadcast traffic across the trunk without routing. |
| T18 | Extend PC and switch with specialized behaviours | Use each device fixture in document 06 and observe the stated egress or local response. |

## Diagnostic topology fixtures

Start with A 192.0.2.10/24 and B 192.0.2.20/24 on S1. Attach a passive third host to observe broadcasts. For routed fixtures move B to 198.51.100.20/24 on S2 and install router interfaces .1 in each subnet as host gateways.

| Variation | Expected evidence |
|---|---|
| Different subnets without a gateway | Source reports no route before ARP for destination. |
| Add both gateways and router | Two separate ARP domains, new Ethernet header per routed link, echo reply via return gateway. |
| Wrong mask | Set A to 192.0.2.10/25 and peer to 192.0.2.200/24 with no gateways. A rejects destination as off-link. Correcting A to /24 restores ping. |
| Duplicate IPv4 | Give two peers the same address. Monitor flags distinct MAC claims. Do not assert reliable delivery to either host. |
| Missing remote prefix | Remove edge router route to a third non-connected subnet. Record no-route there. |
| Seeded loss | Drop first echo reply in fixture, observe request delivery and timeout, clear loss and observe success. |

Run GUI checks at multiple scales, reconnect during an edit, load an older schema and interrupt a checkpoint. Capture before/after snapshots and ordered deltas. For every N requirement use its criterion in [03](03-Quality.md) as a named quality test Q with the same number. Record fixture, seed, versions, observed output and pass/fail. None of these future tests has been run as part of documentation.
