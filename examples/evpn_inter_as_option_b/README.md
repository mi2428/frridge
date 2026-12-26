# EVPN Inter-AS Option B

This lab keeps the dataplane small and focuses on the control-plane handoff:
each PE runs iBGP with the ASBR of its own autonomous system, and only the
ASBR-to-ASBR session is eBGP, exchanging IPv4 unicast plus EVPN NLRI across
the AS boundary (inter-AS Option B). Each PE advertises its loopback as the VTEP
address and stretches VNI `100` between local host namespaces.

## Topology

- `pe1`
  - AS: `65001`
  - Loopback / VTEP: `10.255.93.11/32`
  - Host namespace: `10.10.93.11/24`
- `asbr1`
  - AS: `65001`
  - Loopback: `10.255.93.1/32`
  - Links: `eth1` to `pe1` (`10.0.93.1/31`), `eth2` to `asbr2` (`10.0.93.2/31`)
- `asbr2`
  - AS: `65002`
  - Loopback: `10.255.93.2/32`
  - Links: `eth1` to `asbr1` (`10.0.93.3/31`), `eth2` to `pe2` (`10.0.93.5/31`)
- `pe2`
  - AS: `65002`
  - Loopback / VTEP: `10.255.93.12/32`
  - Host namespace: `10.10.93.12/24`

`pings:` checks host-to-host reachability across the EVPN VXLAN segment.
