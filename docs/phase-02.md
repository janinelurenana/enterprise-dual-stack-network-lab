# Phase 2: Layer 3 core and HSRP

## Goal
Gateway redundancy and per-VLAN load sharing.

## Design
HSRPv2, group = VLAN ID. CORE-01 is active for 10, 30, 50, 70, 900; CORE-02 for 20, 40, 60, 80. No interface tracking: the transit VLAN survives over Po1 and FortiGate HA monitors its own port.

## Configuration
[HQ-CORE-01](../configs/HQ-CORE-01.txt), [HQ-CORE-02](../configs/HQ-CORE-02.txt) (SVIs, static default to 10.255.0.10).

## Verification
`show standby brief`, `show ip route`

## Notes
Traffic routed between core SVIs never reaches the FortiGate, so segmentation is enforced on the cores.

## Evidence
**10.1-core01-standby.png**: HQ-CORE-01: HSRP roles.

![10.1-core01-standby.png](../screenshots/phase-10/10.1-core01-standby.png)

**10.1-core02-standby.png**: HQ-CORE-02: HSRP roles.

![10.1-core02-standby.png](../screenshots/phase-10/10.1-core02-standby.png)

**10.1-core01-routes.png**: HQ-CORE-01: connected routes and default to the FortiGate.

![10.1-core01-routes.png](../screenshots/phase-10/10.1-core01-routes.png)

**10.2-jump-traceroute.png**: HQ-PC-ADM: traceroute showing inter-VLAN traffic stays on the cores and branch traffic crosses the FortiGate.

![10.2-jump-traceroute.png](../screenshots/phase-10/10.2-jump-traceroute.png)

**10.6-1-hsrp-v4-ping.png**: Ping during the IPv4 HSRP failover.

![10.6-1-hsrp-v4-ping.png](../screenshots/phase-10/10.6-1-hsrp-v4-ping.png)

**10.6-1-core02-standby.png**: HQ-CORE-02: standby state during the failover test.

![10.6-1-core02-standby.png](../screenshots/phase-10/10.6-1-core02-standby.png)

**10.6-1-restored.png**: HSRP roles after restore.

![10.6-1-restored.png](../screenshots/phase-10/10.6-1-restored.png)
