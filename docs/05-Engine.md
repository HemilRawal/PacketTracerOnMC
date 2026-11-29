# 05 · Virtual networking engine

A test harness supplies a graph, seed and ordered inputs. The engine produces an ordered trace without a world, graphics context, wall clock or sockets. A virtual timestamp measures modeled time. Rendering may interpolate between two timestamps without advancing either one.

1. A PC application creates an echo request with identifier and sequence. Select a source interface and on-link destination or gateway by prefix. Missing route terminates the attempt.
2. Resolve the next hop in the port-scoped ARP cache. On miss, park the datagram in a bounded pending queue and broadcast one request. Coalesce concurrent resolutions. A reply releases waiting packets in arrival order. Retry limits and expiry use virtual timers.
3. Encapsulate IPv4 in Ethernet with the next hop MAC. Record trace ID, parent envelope ID, ingress/egress port and header snapshot. ARP control traffic gets its own envelope and correlation to the waiting request.
4. In each link direction reserve the transmitter at max(now, nextFree). Service duration is ceil(modeled frame bits × 1,000,000 / bits per second) microseconds. Advance nextFree to service completion. Arrival follows completion plus configured propagation delay. Charge queued bytes until service completes. Full duplex directions reserve independently.
5. On arrival recheck link generation and port state. A switch learns the source and floods eligible ports for broadcast or unknown unicast, excluding ingress. Known unicast selects one port or filters on same-port lookup. Age dynamic entries in virtual time.
6. A router strips Ethernet, checks local delivery first, decrements transit TTL and selects a route. TTL exhaustion drops the datagram and may generate ICMP Time Exceeded. Resolve next hop and create a fresh frame. A switch preserves IP TTL.
7. At the destination, demultiplex by protocol and deliver to the echo handler. The reply is a new packet requiring a return route. Complete the ping only on a matching response. A missing response eventually times out.

Each copy ends as delivered, filtered, dropped or cancelled on reset. Retain reason codes for link down, stale link, unresolved neighbor, no route, expired TTL and queue overflow. A flooded copy reaching an unrelated host can be filtered while another copy succeeds. A frame has no Ethernet TTL. Reject cyclic bridged topologies in the initial lab, including cable edits that close a loop. Future loop handling requires an explicit design.

Use a seeded loss model per link for repeatable exercises. Idle devices schedule no polling. Cancel obsolete timers by generation, reclaim stale calendar entries under churn and report backlog. Stop advancing at the last processed event when work is exhausted. Never skip due work to catch up. See [scheduler](adr/0001.md) and [queues](adr/0003.md).
