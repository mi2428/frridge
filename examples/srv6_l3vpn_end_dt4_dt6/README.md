# SRv6 L3VPN End.DT4/End.DT6

This example carries two dual-stack VRFs across an IPv6 underlay with BGP
VPNv4/VPNv6 and SRv6 service SIDs.
Each VRF exports both IPv4 and IPv6 connected routes, so the remote PE installs
matching `End.DT4` and `End.DT6` service SIDs for the same tenant.

## Topology

### Routers

- `r1`
  - Transit PE / iBGP hub in AS `65001`
  - Locator: `2001:db8:1:1::/64`
  - VRFs:
    - `vrf10` on `eth3`
    - `vrf20` on `eth4`
- `r2`
  - Remote PE in AS `65002`
  - Locator: `2001:db8:2:2::/64`
  - VRFs:
    - `vrf10` on `eth2`
    - `vrf20` on `eth3`
- `r3`
  - Remote PE in AS `65001`
  - Locator: `2001:db8:3:3::/64`
  - VRFs:
    - `vrf10` on `eth2`
    - `vrf20` on `eth3`

### Customer edges

- `c11` and `c12` are dual-stack customer routers behind `r1`, on
  `192.168.1.0/24` and `2001:1::/64`.
- `c21` and `c22` are dual-stack customer routers behind `r2`, on
  `192.168.2.0/24` and `2001:2::/64`.
- `c31` and `c32` are dual-stack customer routers behind `r3`, on
  `192.168.3.0/24` and `2001:3::/64`.
- Each customer router reaches its attached PE over a static IPv4 and IPv6
  default route.

### Links

- Underlay: `r1 eth1` to `r2 eth1`, `r1 eth2` to `r3 eth1`.
- Customer attachments: `r1 eth3` to `c11 eth1` (`vrf10`), `r1 eth4` to
  `c12 eth1` (`vrf20`), `r2 eth2` to `c21 eth1` (`vrf10`), `r2 eth3` to
  `c22 eth1` (`vrf20`), `r3 eth2` to `c31 eth1` (`vrf10`), `r3 eth3` to
  `c32 eth1` (`vrf20`).

### Reachability

- `pings:` checks both tenant VRFs reaching remote IPv4 and IPv6 service
  prefixes, plus the underlay locator reachability that those service routes
  depend on.
- The interesting state is in the control-plane and VRF RIBs:
  - `show bgp ipv4 vpn`
  - `show bgp ipv6 vpn`
  - `show bgp vrf vrf10 ipv4 unicast`
  - `show bgp vrf vrf10 ipv6 unicast`
  - `show ip route vrf vrf10 192.168.3.0/24 json`
  - `show segment-routing srv6 sid`
