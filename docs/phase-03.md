# Phase 3: IPv6 dual-stack

## Goal
Equal IPv6 service and policy.

## Design
SLAAC from the HSRP active core, HSRP group = 1000 + VLAN. Hosts use the virtual link-local gateway `FE80::5:73FF:FEA0:<group in hex>`.

## Configuration
[HQ-CORE-01](../configs/HQ-CORE-01.txt), [HQ-CORE-02](../configs/HQ-CORE-02.txt), [VPCS](../configs/VPCS.txt)

## Verification
`show standby brief`, `show ipv6`, cross-VLAN ping

## Notes
The global HSRP virtual address on VLAN 10 does not answer neighbor solicitation on this image (TS-003). Accepted as an image or HSRP limitation. No screenshot exists for this (step 10.7 was not captured).

## Evidence
**10.2-pc-hr.png**: HQ-PC-HR: IPv4 and IPv6 connectivity.

![10.2-pc-hr.png](../screenshots/phase-10/10.2-pc-hr.png)

**10.2-pc-eng.png**: HQ-PC-ENG: IPv4 and IPv6 connectivity.

![10.2-pc-eng.png](../screenshots/phase-10/10.2-pc-eng.png)

**10.2-pc-exe.png**: HQ-PC-EXE: IPv4 and IPv6 connectivity.

![10.2-pc-exe.png](../screenshots/phase-10/10.2-pc-exe.png)

**10.6-1-hsrp-v6-ping.png**: Ping during the IPv6 HSRP failover.

![10.6-1-hsrp-v6-ping.png](../screenshots/phase-10/10.6-1-hsrp-v6-ping.png)
