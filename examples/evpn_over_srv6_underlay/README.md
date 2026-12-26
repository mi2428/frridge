# EVPN over SRv6 Underlay (2 VTEPs + SRv6 Transit)

This example builds two VTEPs and an SRv6/IS-IS transit router.
`lab.yaml` carries the IPv4 VTEP loopbacks across an SRv6-capable IS-IS IPv6 underlay with SRv6 encapsulation, so EVPN VXLAN and the SRv6 underlay can be inspected together.

## Topology

### Transit Router

- `core`
  - Loopback: `2001:db8:80::100/128`
  - Role: IS-IS IPv6 / SRv6 transit (no BGP; pe1 and pe2 peer iBGP directly)
  - Underlay links:
    - `eth1` to `pe1 eth1`: `2001:db8:80:1::1/127`
    - `eth2` to `pe2 eth1`: `2001:db8:80:2::1/127`

### VTEP 1

- `pe1`
  - Loopback / VTEP: `10.255.80.11/32`
  - Underlay loopback / SRv6 source: `2001:db8:80::11/128`
  - Underlay link:
    - `eth1` to `core eth1`: `2001:db8:80:1::0/127`
  - Overlay:
    - `br10`
    - `vxlan100` with VNI `100`
    - `host` netns: `10.10.80.11/24`, MAC `02:00:00:00:80:11`

### VTEP 2

- `pe2`
  - Loopback / VTEP: `10.255.80.12/32`
  - Underlay loopback / SRv6 source: `2001:db8:80::12/128`
  - Underlay link:
    - `eth1` to `core eth2`: `2001:db8:80:2::0/127`
  - Overlay:
    - `br10`
    - `vxlan100` with VNI `100`
    - `host` netns: `10.10.80.12/24`, MAC `02:00:00:00:80:12`

### Reachability

- EVPN over an SRv6-capable IS-IS underlay advertises the local MAC/IP bindings for the two host namespaces.
- `pings:` in `lab.yaml` checks `pe1` host namespace to `pe2` host namespace across the VXLAN segment.
