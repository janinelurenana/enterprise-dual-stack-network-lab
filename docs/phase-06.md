# Phase 6: Management and hardening

## Goal
Only authorised hosts manage infrastructure.

## Design
SSH v2 with a local account, VTY ACLs (jump host and cores), SNMPv3 authPriv restricted to the jump host, NTP, buffered logging, unused ports parked in VLAN 999.

## Configuration
[HQ-CORE-01](../configs/HQ-CORE-01.txt), [HQ-ACC-01](../configs/HQ-ACC-01.txt), [HQ-PC-ADM](../configs/HQ-PC-ADM.txt)

## Verification
`show ip access-lists`, `show ntp status`, `show snmp user`

## Notes
IOSvL2 15.2 offers only SHA-1 SSH key exchange (TS-005). No remote syslog target and no AAA server.

## Evidence
HQ-PC-ADM: authorised SSH to HQ-CORE-01:

![HQ-PC-ADM: authorised SSH to HQ-CORE-01](../screenshots/phase-10/10.5-jump-ssh-core01.png)

HQ-PC-ADM: SNMPv3 poll (credentials cropped):

![HQ-PC-ADM: SNMPv3 poll (credentials cropped)](../screenshots/phase-10/10.5-jump-snmp.png)

HQ: NTP synchronised:

![HQ: NTP synchronised](../screenshots/phase-10/10.5-ntp-hq.png)

HQ-CORE-01: VTY permit counter for the jump host:

![HQ-CORE-01: VTY permit counter for the jump host](../screenshots/phase-10/10.5-core01-vty-acl.png)

HQ-ACC-01: unused ports shut down in VLAN 999:

![HQ-ACC-01: unused ports shut down in VLAN 999](../screenshots/phase-10/10.5-acc01-unused-ports.png)

HQ-DC01: SSH to HQ-CORE-01 times out:

![HQ-DC01: SSH to HQ-CORE-01 times out](../screenshots/phase-10/10.5-dc01-ssh-denied.png)