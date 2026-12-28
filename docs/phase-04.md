# Phase 4: Endpoints and DHCP

## Goal
Central addressing for client VLANs.

## Design
Windows DHCP on DC01 serves VLANs 10 to 60 (`.100` to `.200`) through `ip helper-address` on both cores. Servers and management are static. DHCPv6 is deferred.

## Configuration
[HQ-DC01](../configs/HQ-DC01.txt), [VPCS](../configs/VPCS.txt), [HQ-PC-ADM](../configs/HQ-PC-ADM.txt)

## Verification
`show ip` (VPCS), `ipconfig /all`, `Get-DhcpServerv4Scope`

## Notes
VPCS cannot test DHCPv6 or join a domain.

## Evidence
HQ-PC-WIN01: DHCP address, DNS and IPv6:

![HQ-PC-WIN01: DHCP address, DNS and IPv6](../screenshots/phase-10/10.2-win01-network.png)

HQ-DC01: DHCP and DNS state:

![HQ-DC01: DHCP and DNS state](../screenshots/phase-10/10.4-dc01-dhcp-dns.png)

HQ-DC01: DHCP scopes:

![HQ-DC01: DHCP scopes](../screenshots/phase-10/10.1-dc01-dhcp-scopes.png)