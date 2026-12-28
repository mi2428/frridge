# EVPN/VXLAN over a 2x2 Route-Server Fabric with 3 VTEPs

This example mirrors a zonal EVPN/VXLAN design where the BGP route servers and
the VTEPs are separate roles: two leaves act as route servers, two spines act
as route reflectors, and three PEs are the VTEPs that hold the tenant VRF.
The name `2x2-3vtep` encodes the fabric size: 2 leaf route servers, 2 spine
reflectors, 3 VTEP PEs.

All three PEs share one tenant VRF (`vrf8388631`, L3VNI `8388631`).
`pe1` and `pe2` stretch one L2VNI (`268053`) with a shared anycast gateway,
while `pe3` owns a second subnet (`268063`) in the same VRF, so host-to-host
traffic between the two subnets is routed through EVPN type-5 routes.

## Topology

### Underlay

One L2 segment (`underlay`, `100.71.136.0/21`) carries every underlay address
and every loopback. Loopbacks are the VTEP / BGP router IDs and are exchanged
by the underlay BGP sessions, so the overlay sessions are eBGP multihop across
the same segment.

### Spines (route reflectors)

- `sp1`
  - Underlay: `100.71.136.51/21`
  - Loopback: `192.168.231.35/32`
  - AS `64905`
- `sp2`
  - Underlay: `100.71.136.52/21`
  - Loopback: `192.168.231.36/32`
  - AS `64905`

Both spines are in the same AS as the leaves and reflect IPv4 unicast and
L2VPN EVPN between them (`route-reflector-client`).

### Leaves (route servers)

- `lf1`
  - Underlay: `100.71.136.11/21`
  - Loopback: `192.168.231.33/32`
  - AS `64905`
- `lf2`
  - Underlay: `100.71.136.12/21`
  - Loopback: `192.168.231.34/32`
  - AS `64905`

Each leaf peers eBGP with all three PEs: one IPv4 session over the underlay
address and one L2VPN EVPN session over the PE loopback. The leaves carry no
tenant state; they only relay the EVPN routes between the PEs and the spines.

### PEs (VTEPs)

- `pe1`
  - Underlay: `100.71.136.67/21`, loopback / VTEP: `192.168.231.67/32`
  - AS `4200020322`
  - L2VNI `268053`: access subnet `192.168.3.0/24`, anycast gateway `192.168.3.1`
- `pe2`
  - Underlay: `100.71.136.68/21`, loopback / VTEP: `192.168.231.68/32`
  - AS `4200020323`
  - L2VNI `268053`, same subnet and anycast gateway as `pe1`
- `pe3`
  - Underlay: `100.71.136.71/21`, loopback / VTEP: `192.168.231.71/32`
  - AS `4200020326`
  - L2VNI `268063`: access subnet `192.168.4.0/24`, anycast gateway `192.168.4.1`

All PEs use the anycast MAC `9c:a3:ba:15:00:01` on the access bridge and build
`vrf8388631` with the L3VNI `8388631` on a separate bridge whose MAC is derived
from the PE ASN (`02:00:fa:57:39:xx`).

### Hosts

- `ce1`: `192.168.3.10/24` behind `pe1`
- `ce2`: `192.168.3.20/24` behind `pe2`
- `ce3`: `192.168.4.10/24` behind `pe3`

## Route targets and VNIs

| Scope | VNI | Route target | Exported by |
|---|---|---|---|
| Zone L2VNI | `268053` | `64905:268053` | `pe1`, `pe2` |
| Zone L2VNI | `268063` | `64905:268063` | `pe3` |
| Region L3VNI | `8388631` | `64908:8388631` | all PEs |

The zone ASN (`64905`) owns the L2VNI route targets and the region ASN
(`64908`) owns the L3VNI route target, so a PE accepts another PE's tenant
prefixes only through the L3VNI target.

## Route Types in This Lab

- Type-2: each PE advertises the access host MAC/IP and the anycast gateway
  MAC/IP into its L2VNI.
- Type-3: each PE advertises its VTEP for the L2VNI with `advertise-all-vni`.
- Type-5: each PE exports its connected subnet from `vrf8388631` with
  `advertise ipv4 unicast`.

## Reachability

- `ce1 -> ce2`: stays inside the stretched L2VNI `268053`; the destination is
  resolved from the type-2 MAC/IP route and the VXLAN frame goes `pe1 -> pe2`.
- `ce1 -> ce3`: leaves the access subnet through the anycast gateway on `pe1`,
  follows the type-5 route for `192.168.4.0/24` to `pe3`, and is decapsulated
  from the L3VNI there.

The L2VNIs are flood-free (`neighSuppress: true`, `learning: false`), so the
example seeds a static FDB entry and a permanent neighbor for each local host
after the FRR seed, the same way a PE learns its server interfaces before any
ARP has been exchanged. Without them the peer PE cannot advertise a type-2
MAC/IP route and ARP stays unanswered.

## Notes

- The two leaves and two spines share AS `64905`, matching a route-server
  cluster where the leaves relay and the spines reflect; the PEs use distinct
  4-byte ASNs.
- BFD is not enabled because the default frridge daemon set is
  `zebra, bgpd, ospfd, ospf6d, isisd, staticd, pathd`.
- QinQ access ports, EVPN multihoming, and the PE pair interconnect are out of
  scope; each host is bridged directly into the tenant bridge.

## Useful checks

- `show bgp summary`
- `show bgp l2vpn evpn summary`
- `show bgp l2vpn evpn route type prefix`
- `show bgp l2vpn evpn route type macip`
- `show evpn vni`
- `show evpn mac vni 268053`
- `show evpn arp-cache vni 268053`
- `show ip route vrf vrf8388631`
