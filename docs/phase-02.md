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
HQ-CORE-01: HSRP roles:

![HQ-CORE-01: HSRP roles](../screenshots/phase-10/10.1-core01-standby.png)

HQ-CORE-02: HSRP roles:

![HQ-CORE-02: HSRP roles](../screenshots/phase-10/10.1-core02-standby.png)

HQ-CORE-01: connected routes and default to the FortiGate:

![HQ-CORE-01: connected routes and default to the FortiGate](../screenshots/phase-10/10.1-core01-routes.png)

HQ-PC-ADM: traceroute showing inter-VLAN traffic stays on the cores and branch traffic crosses the FortiGate:

![HQ-PC-ADM: traceroute showing inter-VLAN traffic stays on the cores and branch traffic crosses the FortiGate](../screenshots/phase-10/10.2-jump-traceroute.png)

Ping during the IPv4 HSRP failover:

![Ping during the IPv4 HSRP failover](../screenshots/phase-10/10.6-1-hsrp-v4-ping.png)

HQ-CORE-02: standby state during the failover test:

![HQ-CORE-02: standby state during the failover test](../screenshots/phase-10/10.6-1-core02-standby.png)

HSRP roles after restore:

![HSRP roles after restore](../screenshots/phase-10/10.6-1-restored.png)