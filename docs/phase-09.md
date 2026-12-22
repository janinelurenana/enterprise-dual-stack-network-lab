# Phase 9: Branch and IPsec VPN

## Goal
Connect a branch to HQ services.

## Design
One FortiGate, one L3 core, one access switch. Route-based IKEv2 with PSK, HQ as dialup listener, two child SAs (IPv4 and IPv6), tunnel IPs `/32` plus `remote-ip`, blackhole backup routes, local branch DHCP. Branch users reach DC01 only; only the HQ jump host reaches the branch.

## Configuration
[BR-FGT-01](../configs/BR-FGT-01.txt), [BR-CORE-01](../configs/BR-CORE-01.txt), [BR-ACC-01](../configs/BR-ACC-01.txt), [HQ-FGT-01](../configs/HQ-FGT-01.txt)

## Verification
`get vpn ipsec tunnel summary`, `get router info routing-table all`, `show ip access-lists`

## Notes
**Lab limit:** the trial image offers DES only. Never use DES in production. VLAN 910 has no ACL. The branch depends on HQ for AD and DNS.

**Accepted:** the branch phase 1 uses `peertype any` because `peertype one` returned a parse error (TS-027). HQ still checks the branch ID.

## Evidence
**10.1-br-core01-routes.png**: BR-CORE-01: routing table.

![10.1-br-core01-routes.png](../screenshots/phase-10/10.1-br-core01-routes.png)

**10.1-br-core01-acl-vlan110.png**: BR-CORE-01: user VLAN ACL.

![10.1-br-core01-acl-vlan110.png](../screenshots/phase-10/10.1-br-core01-acl-vlan110.png)

**10.1-br-fgt-status.png**: BR-FGT-01: system status (serial redacted).

![10.1-br-fgt-status.png](../screenshots/phase-10/10.1-br-fgt-status.png)

**10.1-hq-fgt-vpn.png**: HQ-FGT-01: tunnel summary.

![10.1-hq-fgt-vpn.png](../screenshots/phase-10/10.1-hq-fgt-vpn.png)

**10.1-br-fgt-vpn.png**: BR-FGT-01: tunnel summary.

![10.1-br-fgt-vpn.png](../screenshots/phase-10/10.1-br-fgt-vpn.png)

**10.2-br-pc-user.png**: BR-PC-USER: access to HQ-DC01 over the VPN.

![10.2-br-pc-user.png](../screenshots/phase-10/10.2-br-pc-user.png)

**10.2-br-pc-adm.png**: BR-PC-ADM: branch management endpoint tests.

![10.2-br-pc-adm.png](../screenshots/phase-10/10.2-br-pc-adm.png)

**10.2-jump-to-branch.png**: HQ-PC-ADM: access to the branch.

![10.2-jump-to-branch.png](../screenshots/phase-10/10.2-jump-to-branch.png)

**10.3-br-pc-user-denied.png**: BR-PC-USER: denied traffic.

![10.3-br-pc-user-denied.png](../screenshots/phase-10/10.3-br-pc-user-denied.png)

**10.3-br-pc-adm-denied.png**: BR-PC-ADM: denied traffic.

![10.3-br-pc-adm-denied.png](../screenshots/phase-10/10.3-br-pc-adm-denied.png)

**10.3-br-core01-counters.png**: BR-CORE-01: ACL counters.

![10.3-br-core01-counters.png](../screenshots/phase-10/10.3-br-core01-counters.png)

**10.4-br-core01-dhcp.png**: BR-CORE-01: DHCP bindings.

![10.4-br-core01-dhcp.png](../screenshots/phase-10/10.4-br-core01-dhcp.png)

**10.4-br-core01-ad-ports.png**: BR-CORE-01: AD port tests to HQ-DC01.

![10.4-br-core01-ad-ports.png](../screenshots/phase-10/10.4-br-core01-ad-ports.png)

**10.5-ntp-branch.png**: Branch: NTP synchronised.

![10.5-ntp-branch.png](../screenshots/phase-10/10.5-ntp-branch.png)

**10.6-5-vpn-outage-and-recovery.png**: Branch WAN outage and tunnel recovery.

![10.6-5-vpn-outage-and-recovery.png](../screenshots/phase-10/10.6-5-vpn-outage-and-recovery.png)
