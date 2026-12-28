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
HQ-DC01: DNS and NTP through the ACLs:

![HQ-DC01: DNS and NTP through the ACLs](../screenshots/phase-10/10.2-dc01-dns-ntp.png)

HQ-PC-ADM: permitted admin access to clients and management:

![HQ-PC-ADM: permitted admin access to clients and management](../screenshots/phase-10/10.2-jump-clients-mgmt.png)

HQ-PC-HR: denied traffic:

![HQ-PC-HR: denied traffic](../screenshots/phase-10/10.3-pc-hr-denied.png)

HQ-PC-ENG: denied traffic:

![HQ-PC-ENG: denied traffic](../screenshots/phase-10/10.3-pc-eng-denied.png)

HQ-CORE-01: VLAN 10 ACL counters:

![HQ-CORE-01: VLAN 10 ACL counters](../screenshots/phase-10/10.3-core01-vlan10-counters.png)

HQ-CORE-02: VLAN 40 ACL counters:

![HQ-CORE-02: VLAN 40 ACL counters](../screenshots/phase-10/10.3-core02-vlan40-counters.png)

HQ-PC-WIN01: allowed and blocked service ports:

![HQ-PC-WIN01: allowed and blocked service ports](../screenshots/phase-10/10.3-win01-service-selectivity.png)

HQ-CORE-01: VLAN 10 counters after the port tests:

![HQ-CORE-01: VLAN 10 counters after the port tests](../screenshots/phase-10/10.3-core01-vlan10-after-tnc.png)

HQ-PC-ADM: traffic denied even from the admin VLAN:

![HQ-PC-ADM: traffic denied even from the admin VLAN](../screenshots/phase-10/10.3-jump-denied.png)

HQ-CORE-02: VLAN 60 ACL counters:

![HQ-CORE-02: VLAN 60 ACL counters](../screenshots/phase-10/10.3-core02-vlan60-counters.png)

HQ-ACC-01: management VLAN cannot initiate outward:

![HQ-ACC-01: management VLAN cannot initiate outward](../screenshots/phase-10/10.3-acc01-mgmt-denied.png)

HQ-CORE-02: VLAN 80 ACL counters:

![HQ-CORE-02: VLAN 80 ACL counters](../screenshots/phase-10/10.3-core02-vlan80-counters.png)

HQ-DC01: restricted server egress:

![HQ-DC01: restricted server egress](../screenshots/phase-10/10.3-dc01-egress.png)

HQ-CORE-01: VLAN 70 ACL counters:

![HQ-CORE-01: VLAN 70 ACL counters](../screenshots/phase-10/10.3-core01-vlan70-counters.png)

HQ-CORE-01: ACL deny log:

![HQ-CORE-01: ACL deny log](../screenshots/phase-10/10.5-core01-deny-log.png)

HQ-ACC-01: DHCP snooping bindings and DAI:

![HQ-ACC-01: DHCP snooping bindings and DAI](../screenshots/phase-10/10.5-acc01-snooping-dai.png)

HQ-ACC-01: DAI dropping invalid ARP:

![HQ-ACC-01: DAI dropping invalid ARP](../screenshots/phase-10/10.5-acc01-dai-drops.png)

HQ-ACC-03: DAI with the static-host ARP ACL:

![HQ-ACC-03: DAI with the static-host ARP ACL](../screenshots/phase-10/10.5-acc03-dai.png)

VLAN 70 ACL behaviour with the other core active:

![VLAN 70 ACL behaviour with the other core active](../screenshots/phase-10/10.6-2-vlan70-parity.png)

VLAN 60 ACL behaviour with the other core active:

![VLAN 60 ACL behaviour with the other core active](../screenshots/phase-10/10.6-3-vlan60-parity.png)