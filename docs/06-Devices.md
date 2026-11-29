# 06 · Device profiles

Proposed hardware defaults are lab presets. Each device has a stable identity, display name and typed ports. Configuration survives reload. Learned entries and pending exchanges are transient. Commands below use the [terminal grammar](08-CLI.md) where defined. Later service and radio settings initially use forms.

| Device / layer | Interfaces and properties | Configuration and internal state | Input → output and acceptance fixture | Controls |
|---|---|---|---|---|
| PC · L3 host | 1 Ethernet NIC, locally administered unique MAC | Address/prefix, optional gateway, ARP and echo sessions | ARP for a peer then deliver echo locally. Foreign unicast is filtered. | ipconfig, arp -a, ping, tracert |
| Laptop · L3 host | Wired NIC, later one radio. One active uplink initially. | PC profile plus SSID and association | Associate with matching AP and reach a wired peer. Losing association marks uplink down. | PC commands, uplink form |
| Switch · L2 | 8 full-duplex Ethernet ports | Per-port state, timed forwarding database, future VLAN membership | Source learned on ingress. Unknown unicast floods within broadcast domain. Learned reply uses one port. | show mac address-table, VLAN commands |
| Router · L3 | 2 routed Ethernet ports, distinct MACs | Addresses, connected/static routes and per-port ARP | Forward between two subnets with new Ethernet header. Expired TTL terminates traversal. | show ip route, interface, ip address |
| Server · L3 host/application | 1 wired NIC, independent service listeners | Host settings, lease pool, zone records, resource map, transient sessions | Respond to enabled service on matching port. Disabled service produces no successful transaction. | Host commands and service editor |
| Wireless access point · L2 | 1 Ethernet uplink plus logical radio | SSID, associated stations, bridge learning state | Bridge broadcast to associated peers. Unassociated station cannot deliver traffic. | Association and bridge status form |
| Hub · L1 | 4 shared-segment ports | Port enable state only | Repeat arriving transmission to every other active port regardless of address. No learning or TTL change. Initial model omits collisions. | Port indicators and enable form |

PC and switch ship first. Router follows the routing milestone, server follows transport, and the remaining profiles depend on the advanced-device milestone. Radio association is a logical link abstraction. RF propagation and channel contention require separate design.
