# 08 · Device terminal

The terminal accepts a single line of ASCII command tokens separated by whitespace. Keywords are case-insensitive. Arguments consume complete tokens. Reject unknown keywords, extra tokens and wrong arity before mutation. Each player/device pair owns its own mode and history. Closing the terminal clears privileged mode. Configuration commands use server-side role and revision checks on every submission.

```text
PC
  ipconfig | arp -a | ping <IPv4> | tracert <IPv4>
device user
  enable → privileged
    show ip interface brief | show ip route      (router)
    show mac address-table | show vlan          (switch)
    configure terminal → global
      vlan <vid>                                (switch)
      ip route <network>/<prefix> <next-hop>     (router)
      interface <port> → interface mode
        ip address <IPv4> <mask>                (router)
        shutdown | no shutdown
        switchport mode access | switchport mode trunk
        switchport access vlan <vid>
```

In each nested mode, exit returns one level. End returns from configuration to privileged. Enable checks edit permission and configure terminal establishes a revisioned editing session. Cisco-inspired mode and show keywords describe an original limited grammar.

| Operation | Validation and visible result |
|---|---|
| ipconfig / arp -a | List each port, address/prefix, gateway and status, or scoped IP/MAC bindings with remaining lifetime. Empty cache prints “No learned neighbors”. |
| ping / tracert | Numeric IPv4 initially. Ping sends one echo and prints sequence and virtual RTT or timeout. Tracert sends increasing-TTL echoes and lists responding router addresses, stars for timeout, stopping on destination or configured hop limit. |
| show ip interface brief / route | Print port, address and admin/link state, or prefix, origin, next hop and outgoing port in selection order. |
| interface / ip address | Require existing port and valid unicast address with contiguous mask. Commit both fields atomically and report applied prefix. |
| shutdown / no shutdown | Set administrative state. Report carrier separately when cable is absent. |
| ip route | Require canonical network and reachable on-link next hop. Echo accepted route or identify the offending argument. |
| show mac address-table / show vlan | Print VLAN, learned MAC and port, or VID and member ports. Sort by VID then address or port. |
| vlan / switchport | Create VID 1–4094 idempotently. Access membership requires existing VID and access mode. Trunk mode uses configured allowed list from port form. |

Example: entering `ip address 192.0.2.1 255.0.255.0` on router port 1 highlights the mask token and prints “Mask must have contiguous one bits”. The port keeps its previous address. Denied, stale revision and unsupported-in-mode errors preserve session context. MVP PC diagnostic commands include ipconfig, arp and ping. Tracert needs phase 7. VLAN keywords need phase 11.
