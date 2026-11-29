# 12 · Development roadmap

Complexity compares engineering uncertainty and integration effort. M = moderate, H = high. Gates are evidence required before promoting a feature. No calendar estimates are assumed.

| Phase | Objective | Deliverables | Dependencies | Acceptance | Complexity | Risk |
|---|---|---|---|---|---|---|
| 0 Documentation | Review scope and decisions | Indexed contracts and test plan | None | All requirement IDs map to a gate | M | Unreviewed assumptions |
| 1 Foundation | Establish boundaries | Common/client adapters and headless harness | 0 | Dedicated startup and empty engine run | M | Client class leakage |
| 2 Devices | Represent placeable endpoints | PC, switch, stable ports and address form | 1 | Replacement gets a fresh identity | M | Duplicated bindings |
| 3 Topology | Wire and restore labs | Cable tool, graph transactions, schema | 2 | Occupied port rejected and reload preserves edges | H | Partial links |
| 4 Engine | Advance virtual time | Calendar, queues, capture and stepping | 0, 3 | Replay the same trace under two budgets | H | Runaway events |
| 5 Switching | Deliver Ethernet | Learning bridge, aging, loop rejection | 4 | Three-port flood and learned reply fixtures pass | M | Flood amplification |
| 6 IPv4 lab | Resolve and ping | ARP, IPv4, ICMP and link faults | 5 | Same-subnet ping and disabled-port recovery pass | H | False positives from warm cache |
| 7 Routing | Join subnets | Router, TTL errors, static routes | 6 | Routed round trip and overlapping routes pass | H | Asymmetric return path |
| 8 Terminal | Configure through commands | Scoped parser, history and diagnostic output | 6 (router subset needs 7) | Invalid commands preserve state and mode | M | Grammar drift |
| 9 Visualization | Explain a hop | Inspector, timeline, topology and overlays | 6, 8 | Learner finds failed hop with animations disabled | H | Client overload |
| 10 Services | Run application labs | Server, UDP then DHCP/DNS, TCP then HTTP | 6, 8 | Two leases, DNS answer and GET complete | H | Timer interactions |
| 11 Advanced | Extend device and protocol models | VLAN/trunks, RIP, AP, laptop and hub | 5, 7, 10 | Isolation, expiry and device fixtures pass | H | Scope growth |
| 12 Classroom | Coordinate shared exercises | Role checks, subscriptions, reset and grader | 9 and relevant lab features | Concurrent edit and lab reset fixtures pass | H | Cross-lab leakage |

Ship the switched-LAN MVP when its phase 9 gate passes. Routing can run alongside terminal and visualization work. OSPF and symbolic HTTPS require separate approval after the advanced and services gates respectively.
