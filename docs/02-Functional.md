# 02 · Functional requirements

Confirmed capability areas from the brief. Proposed priorities use Must for the first lab and Later for subsequent releases. Protocol-specific operations and command grammar extend these module contracts in [07](07-Protocols.md) and [08](08-CLI.md).

| ID | Module | Required behaviour | Priority | Acceptance fixture |
|---|---|---|---|---|
| F1 | Device management | Place/remove a typed device | Must | Replace a PC at the same block. Its new ID differs and the old cables disappear. |
| F2 | Network topology | Index links by stable endpoint | Must | Unload and reload a chunk. Adjacency and device identities survive. |
| F3 | Cable connections | Connect two available same-dimension ports atomically | Must | Select an occupied endpoint. Both original port assignments survive rejection. |
| F4 | IP addressing | Apply validated IPv4 address and contiguous mask together | Must | Commit .10/24 then enter 255.0.255.0. The first configuration survives. |
| F5 | Switching | Learn source addresses and select egress | Must | On a three-port switch, the first broadcast reaches both peers. The learned unicast reply reaches only the source. |
| F6 | Routing | Forward through connected and static prefixes | Later | With overlapping /16 and /24 routes select /24, decrement TTL once and replace both link addresses. |
| F7 | Packet simulation | Schedule, inspect and step deliveries | Must | Pause before arrival. A single step processes one event and repeated runs produce identical traces. |
| F8 | Protocol simulation | Resolve an on-link peer and exchange ICMP echo | Must | Empty caches produce ARP request/reply before echo request/reply. A second ping uses the cached address. |
| F9 | Command-line interface | Parse scoped commands and print domain results | Must | PC ping returns matching sequence and virtual round trip time. A switch-only command yields a mode error. |
| F10 | Graphical interfaces | Edit and inspect selected devices | Must | Keyboard-only user can submit a valid address, inspect a frame and return focus to the selected device. |
| F11 | Network monitoring | Expose correlated forwarding and drop events | Must | Select a failed ping and find its last device, port, virtual timestamp and reason. |
| F12 | Troubleshooting | Toggle port state and diagnose lost connectivity | Must | Disable the PC port, observe link-down, enable it and repeat ping successfully. |
| F13 | Educational challenges | Load isolated exercises and grade observable outcomes | Later | Repair a wrong mask, achieve the target exchange and reset to the original fixture. |
| F14 | Multiplayer support | Serialize edits and authorize roles | Later | Two editors submit the same base revision. One succeeds and the other refreshes. A viewer cannot commit. |
| F15 | Persistence | Save durable configuration | Must | Reopen a wired LAN. Addresses and links survive, caches start empty and a fresh ping succeeds. |
| F16 | Application services | Assign leases and resolve simulated names | Later | Two clients receive distinct leases and resolve the same A record via the simulated DNS server. |
| F17 | Advanced protocols | Model VLAN boundaries and tagged links | Later | Two access ports in distinct VLANs cannot exchange broadcast traffic across the trunk without routing. |
| F18 | Device families | Extend PC and switch with specialized behaviours | Later | Use each device fixture in document 06 and observe the stated egress or local response. |
