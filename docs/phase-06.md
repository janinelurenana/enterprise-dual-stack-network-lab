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
**10.5-jump-ssh-core01.png**: HQ-PC-ADM: authorised SSH to HQ-CORE-01.

![10.5-jump-ssh-core01.png](../screenshots/phase-10/10.5-jump-ssh-core01.png)

**10.5-jump-snmp.png**: HQ-PC-ADM: SNMPv3 poll (credentials cropped).

![10.5-jump-snmp.png](../screenshots/phase-10/10.5-jump-snmp.png)

**10.5-ntp-hq.png**: HQ: NTP synchronised.

![10.5-ntp-hq.png](../screenshots/phase-10/10.5-ntp-hq.png)

**10.5-core01-vlan80-acl.png**: HQ-CORE-01: SVI ACL stops DC01 SSH before the VTY ACL.

![10.5-core01-vlan80-acl.png](../screenshots/phase-10/10.5-core01-vlan80-acl.png)

**10.5-acc01-vty-acl.png**: HQ-ACC-01: VTY ACL denies DC01 SSH.

![10.5-acc01-vty-acl.png](../screenshots/phase-10/10.5-acc01-vty-acl.png)

**10.5-core01-vty-permit.png**: HQ-CORE-01: VTY permit counter for the jump host.

![10.5-core01-vty-permit.png](../screenshots/phase-10/10.5-core01-vty-permit.png)

**10.5-acc01-unused-ports.png**: HQ-ACC-01: unused ports shut down in VLAN 999.

![10.5-acc01-unused-ports.png](../screenshots/phase-10/10.5-acc01-unused-ports.png)
