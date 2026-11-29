# 07 · Protocol profiles

Each profile is an educational subset. Headers are typed logical fields. Bit-exact encoding, electrical signalling, comprehensive interoperability and real cryptographic protection are outside the proposed profiles. In particular the first Ethernet serializer models frame service time without preamble or interframe gap. Transport timers use the engine clock.

## Ethernet

Phase 5. IEEE 802.3. [IEEE 802 standards](https://www.ieee802.org/)

- Structure: Destination, source, EtherType, payload.
- Processing, operations and state: Accept local/broadcast at host. Switch learns source per VLAN and ages its table.
- Acceptance and failure cases: Unknown destination floods eligible ports. Unsupported EtherType ends locally with diagnostic.

## ARP

Phase 6. [RFC 826](https://www.rfc-editor.org/rfc/rfc826.html)

- Structure: Hardware/protocol types, lengths, operation, sender/target MAC and IPv4.
- Processing, operations and state: Request on local LAN, reply only for own IP. Cache bindings per interface and expire pending requests.
- Acceptance and failure cases: Missing target times out. A second ping before expiry omits ARP.

## VLAN

Phase 11. IEEE 802.1Q. [IEEE 802 standards](https://www.ieee802.org/)

- Structure: Bridge membership metadata on ingress port.
- Processing, operations and state: Assign untagged access traffic to port VLAN. Key learned addresses by VLAN and MAC.
- Acceptance and failure cases: Same address in two VLANs learns independently. Broadcast stays in ingress VLAN.

## 802.1Q

Phase 11. IEEE 802.1Q. [IEEE 802 standards](https://www.ieee802.org/)

- Structure: TPID, priority, DEI, VID, inner EtherType.
- Processing, operations and state: Insert tag on trunk egress, check allowed list on ingress, strip on access egress. Initially require tagged trunk traffic.
- Acceptance and failure cases: Disallowed VID drops. Access endpoint receives an untagged frame.

## IPv4

Phase 6. [RFC 791](https://www.rfc-editor.org/rfc/rfc791.html)

- Structure: Version, IHL, length, TTL, protocol, checksum, source, destination, payload.
- Processing, operations and state: Fixed header, no options or fragmentation. Dispatch locally or route at a router. Enforce modeled MTU.
- Acceptance and failure cases: Oversize datagram produces an explicit unsupported-size drop. Forwarded packet has adjusted TTL and checksum.

## ICMP

Phase 6. [RFC 792](https://www.rfc-editor.org/rfc/rfc792.html)

- Structure: Type, code, checksum, echo ID/sequence or quoted IP header and payload prefix.
- Processing, operations and state: Match echo reply to pending request. Add expiry/unreachable diagnostics with routing in phase 7. Suppress errors in response to ICMP errors.
- Acceptance and failure cases: Echo preserves payload. Transit TTL one yields Time Exceeded if return path exists.

## Static routing

Phase 7. [RFC 1812](https://www.rfc-editor.org/rfc/rfc1812.html)

- Structure: Configuration record with prefix, next hop, port and preference. No protocol message..
- Processing, operations and state: Install validated routes, rebuild connected entries after port change and consult longest-prefix table.
- Acceptance and failure cases: Specific route wins over default. Reject off-link next hop.

## RIPv2

Phase 11. [RFC 2453](https://www.rfc-editor.org/rfc/rfc2453.html)

- Structure: UDP message, command, version, route entries with mask, next hop and metric.
- Processing, operations and state: Exchange periodic updates between configured neighbors. Track learned routes and expiry. Model metric 16 as unreachable.
- Acceptance and failure cases: Remove a neighbor and advance expiry timer. Its route is withdrawn.

## OSPFv2

Phase future. [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328.html)

- Structure: Hello and link-state messages, router ID, area, sequence and costs.
- Processing, operations and state: Candidate single-area point-to-point adjacency and synchronized link-state database. Compute shortest path after change.
- Acceptance and failure cases: Higher-cost alternate path becomes active after loss of primary. Area mismatch prevents adjacency.

## TCP

Phase 10. [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html)

- Structure: Ports, sequence, acknowledgement, flags, window and data.
- Processing, operations and state: Track per-flow handshake, ordered bytes, retry timer and close. Begin with one outstanding segment per direction.
- Acceptance and failure cases: Drop a segment once. Retransmission delivers application bytes once. Unopened service rejects connection.

## UDP

Phase 10. [RFC 768](https://www.rfc-editor.org/rfc/rfc768.html)

- Structure: Source/destination ports, length, checksum and payload.
- Processing, operations and state: Demultiplex complete datagrams by destination port. No connection state or retry.
- Acceptance and failure cases: Dropped datagram stays lost. Invalid length is rejected.

## DHCPv4

Phase 10. [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131.html)

- Structure: UDP 67/68, transaction ID, client identity, offered address, options.
- Processing, operations and state: Discover, offer, request and acknowledge on one broadcast domain. Server tracks reservations and leases on virtual time.
- Acceptance and failure cases: Two clients obtain distinct addresses. Exhausted pool issues no offer.

## DNS

Phase 10. [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html)

- Structure: UDP query ID, flags, question, A answer and TTL.
- Processing, operations and state: Authoritative local zone, one IPv4 question, positive cache until TTL. Match ID and question.
- Acceptance and failure cases: Known name returns configured IP. Unknown name returns NXDOMAIN.

## HTTP

Phase 10. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)

- Structure: Request method and path, response status, headers and body.
- Processing, operations and state: After TCP setup serve predefined educational resources. Model GET only.
- Acceptance and failure cases: Known path yields 200. Unknown path yields 404.

## HTTPS

Phase future. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html)

- Structure: Symbolic TLS handshake events followed by protected HTTP records.
- Processing, operations and state: Track simulated handshake and certificate-name result before allowing HTTP. UI marks protection as modeled.
- Acceptance and failure cases: Name mismatch halts exchange. Matching identity permits simulated GET.

Dependency gates: Ethernet supports ARP and IPv4. IPv4 supports ICMP, UDP, TCP and future OSPF. DHCP, initial DNS and RIP require UDP. HTTP requires TCP, HTTPS requires the HTTP and symbolic TLS profiles. VLAN membership and 802.1Q extend switching together. Static routes consume the forwarding table without a wire exchange. DHCP rebinding, recursive DNS, TCP congestion control, OSPF multi-area operation and wireless MAC timing remain outside these profiles.
