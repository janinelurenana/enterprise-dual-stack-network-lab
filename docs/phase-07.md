# Phase 7: Segmentation and security

## Goal
Least privilege between VLANs in IPv4 and IPv6.

## Design
Stateless inbound ACLs on every core SVI, identical on both cores. Clients reach only AD services on DC01 and the internet; VLAN 60 administers; VLANs 70 and 80 are default deny. DHCP snooping and DAI on access switches. These are not stateful firewall policies.

## Configuration
[HQ-CORE-01](../configs/HQ-CORE-01.txt), [HQ-CORE-02](../configs/HQ-CORE-02.txt), [HQ-ACC-01](../configs/HQ-ACC-01.txt), [HQ-ACC-03](../configs/HQ-ACC-03.txt)

## Verification
`show ip access-lists`, `show ipv6 access-list`, `show ip dhcp snooping binding`, `show ip arp inspection`

## Notes
**Gaps:** RA Guard unsupported; same-VLAN traffic unfiltered; VLAN 900 has no ACL; stateless `established` admits any ACK-flagged TCP; the RPC range is wide.

## Evidence
**10.2-dc01-dns-ntp.png**: HQ-DC01: DNS and NTP through the ACLs.

![10.2-dc01-dns-ntp.png](../screenshots/phase-10/10.2-dc01-dns-ntp.png)

**10.2-jump-clients-mgmt.png**: HQ-PC-ADM: permitted admin access to clients and management.

![10.2-jump-clients-mgmt.png](../screenshots/phase-10/10.2-jump-clients-mgmt.png)

**10.3-pc-hr-denied.png**: HQ-PC-HR: denied traffic.

![10.3-pc-hr-denied.png](../screenshots/phase-10/10.3-pc-hr-denied.png)

**10.3-pc-eng-denied.png**: HQ-PC-ENG: denied traffic.

![10.3-pc-eng-denied.png](../screenshots/phase-10/10.3-pc-eng-denied.png)

**10.3-core01-vlan10-counters.png**: HQ-CORE-01: VLAN 10 ACL counters.

![10.3-core01-vlan10-counters.png](../screenshots/phase-10/10.3-core01-vlan10-counters.png)

**10.3-core02-vlan40-counters.png**: HQ-CORE-02: VLAN 40 ACL counters.

![10.3-core02-vlan40-counters.png](../screenshots/phase-10/10.3-core02-vlan40-counters.png)

**10.3-win01-service-selectivity.png**: HQ-PC-WIN01: allowed and blocked service ports.

![10.3-win01-service-selectivity.png](../screenshots/phase-10/10.3-win01-service-selectivity.png)

**10.3-core01-vlan10-after-tnc.png**: HQ-CORE-01: VLAN 10 counters after the port tests.

![10.3-core01-vlan10-after-tnc.png](../screenshots/phase-10/10.3-core01-vlan10-after-tnc.png)

**10.3-jump-denied.png**: HQ-PC-ADM: traffic denied even from the admin VLAN.

![10.3-jump-denied.png](../screenshots/phase-10/10.3-jump-denied.png)

**10.3-core02-vlan60-counters.png**: HQ-CORE-02: VLAN 60 ACL counters.

![10.3-core02-vlan60-counters.png](../screenshots/phase-10/10.3-core02-vlan60-counters.png)

**10.3-acc01-mgmt-denied.png**: HQ-ACC-01: management VLAN cannot initiate outward.

![10.3-acc01-mgmt-denied.png](../screenshots/phase-10/10.3-acc01-mgmt-denied.png)

**10.3-core02-vlan80-counters.png**: HQ-CORE-02: VLAN 80 ACL counters.

![10.3-core02-vlan80-counters.png](../screenshots/phase-10/10.3-core02-vlan80-counters.png)

**10.3-dc01-egress.png**: HQ-DC01: restricted server egress.

![10.3-dc01-egress.png](../screenshots/phase-10/10.3-dc01-egress.png)

**10.3-core01-vlan70-counters.png**: HQ-CORE-01: VLAN 70 ACL counters.

![10.3-core01-vlan70-counters.png](../screenshots/phase-10/10.3-core01-vlan70-counters.png)

**10.5-core01-deny-log.png**: HQ-CORE-01: ACL deny log.

![10.5-core01-deny-log.png](../screenshots/phase-10/10.5-core01-deny-log.png)

**10.5-acc01-snooping-dai.png**: HQ-ACC-01: DHCP snooping bindings and DAI.

![10.5-acc01-snooping-dai.png](../screenshots/phase-10/10.5-acc01-snooping-dai.png)

**10.5-acc01-dai-drops.png**: HQ-ACC-01: DAI dropping invalid ARP.

![10.5-acc01-dai-drops.png](../screenshots/phase-10/10.5-acc01-dai-drops.png)

**10.5-acc03-dai.png**: HQ-ACC-03: DAI with the static-host ARP ACL.

![10.5-acc03-dai.png](../screenshots/phase-10/10.5-acc03-dai.png)

**10.6-2-vlan70-parity.png**: VLAN 70 ACL behaviour with the other core active.

![10.6-2-vlan70-parity.png](../screenshots/phase-10/10.6-2-vlan70-parity.png)

**10.6-3-vlan60-parity.png**: VLAN 60 ACL behaviour with the other core active.

![10.6-3-vlan60-parity.png](../screenshots/phase-10/10.6-3-vlan60-parity.png)
