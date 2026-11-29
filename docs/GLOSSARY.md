# Glossary

| Term | Meaning in this design |
|---|---|
| Device | Logical PC, switch or other node with stable identity independent of block coordinates. |
| Port / virtual interface | Addressable device attachment point. Some ports bridge frames, others terminate IP. |
| Link | Versioned connection between two endpoints. Carrier indicates usable physical attachment. |
| Admin state | Operator-enabled or disabled port setting. |
| Frame | Link-layer unit addressed to a MAC on one LAN. |
| Datagram | Network-layer IPv4 unit or a UDP transport unit when qualified as UDP. |
| Prefix | Network bits shared by a group of IPv4 addresses, expressed as address/length. |
| Next hop | Immediate IP neighbor selected to reach a destination. |
| ARP cache | Interface-scoped mapping from a neighbor IPv4 address to MAC. |
| Forwarding database | Switch mapping from VLAN and MAC to learned port. |
| VLAN | Logical broadcast domain sharing physical switching equipment. |
| TTL | IPv4 hop limit. DNS TTL instead measures cache lifetime. |
| Virtual time | Engine clock used for scheduled delivery, timers and simulated RTT. |
| Trace | Correlated observations for an exchange, including branches and drops. |
| Revision | Monotonic configuration version used to validate edits and synchronize views. |
