# Screenshot index

| File | Phase | Caption |
|---|---|---|
| `10.1-acc01-blockedports.png` | 1 | HQ-ACC-01: blocked uplink per VLAN (load split) |
| `10.1-acc01-trunks.png` | 1 | HQ-ACC-01: trunks and allowed VLANs |
| `10.1-br-core01-acl-vlan110.png` | 9 | BR-CORE-01: user VLAN ACL |
| `10.1-br-core01-routes.png` | 9 | BR-CORE-01: routing table |
| `10.1-br-fgt-status.png` | 9 | BR-FGT-01: system status (serial redacted) |
| `10.1-br-fgt-vpn.png` | 9 | BR-FGT-01: tunnel summary |
| `10.1-core01-etherchannel.png` | 1 | HQ-CORE-01: Po1 LACP bundle between the cores |
| `10.1-core01-routes.png` | 2 | HQ-CORE-01: connected routes and default to the FortiGate |
| `10.1-core01-standby.png` | 2 | HQ-CORE-01: HSRP roles |
| `10.1-core01-stp-root.png` | 1 | HQ-CORE-01: STP root for its VLANs |
| `10.1-core02-standby.png` | 2 | HQ-CORE-02: HSRP roles |
| `10.1-core02-stp-root.png` | 1 | HQ-CORE-02: STP root for its VLANs |
| `10.1-dc01-addomain.png` | 5 | HQ-DC01: AD domain |
| `10.1-dc01-dhcp-scopes.png` | 4 | HQ-DC01: DHCP scopes |
| `10.1-dc01-gpos.png` | 5 | HQ-DC01: Group Policy objects |
| `10.1-dc01-shares.png` | 5 | HQ-DC01: departmental shares |
| `10.1-gns3-topology-branch.png` | 0 | GNS3: branch nodes and links |
| `10.1-gns3-topology-full.png` | 0 | GNS3: full topology (HQ and branch) |
| `10.1-gns3-topology-hq.png` | 0 | GNS3: HQ nodes and links |
| `10.1-hq-fgt-ha-checksum.png` | 8 | HQ cluster: configuration in sync |
| `10.1-hq-fgt-ha-status.png` | 8 | HQ cluster: HA roles |
| `10.1-hq-fgt-routes.png` | 8 | HQ-FGT-01: routing table |
| `10.1-hq-fgt-vpn.png` | 9 | HQ-FGT-01: tunnel summary |
| `10.2-br-pc-adm.png` | 9 | BR-PC-ADM: branch management endpoint tests |
| `10.2-br-pc-user.png` | 9 | BR-PC-USER: access to HQ-DC01 over the VPN |
| `10.2-dc01-dns-ntp.png` | 7 | HQ-DC01: DNS and NTP through the ACLs |
| `10.2-hq-fgt-session-nat.png` | 8 | HQ-FGT-01: client session with source NAT |
| `10.2-jump-clients-mgmt.png` | 7 | HQ-PC-ADM: permitted admin access to clients and management |
| `10.2-jump-to-branch.png` | 9 | HQ-PC-ADM: access to the branch |
| `10.2-jump-traceroute.png` | 2 | HQ-PC-ADM: traceroute showing inter-VLAN traffic stays on the cores and branch traffic crosses the FortiGate |
| `10.2-pc-eng.png` | 3 | HQ-PC-ENG: IPv4 and IPv6 connectivity |
| `10.2-pc-exe.png` | 3 | HQ-PC-EXE: IPv4 and IPv6 connectivity |
| `10.2-pc-hr.png` | 3 | HQ-PC-HR: IPv4 and IPv6 connectivity |
| `10.2-win01-network.png` | 4 | HQ-PC-WIN01: DHCP address, DNS and IPv6 |
| `10.3-acc01-mgmt-denied.png` | 7 | HQ-ACC-01: management VLAN cannot initiate outward |
| `10.3-br-core01-counters.png` | 9 | BR-CORE-01: ACL counters |
| `10.3-br-pc-adm-denied.png` | 9 | BR-PC-ADM: denied traffic |
| `10.3-br-pc-user-denied.png` | 9 | BR-PC-USER: denied traffic |
| `10.3-core01-vlan10-after-tnc.png` | 7 | HQ-CORE-01: VLAN 10 counters after the port tests |
| `10.3-core01-vlan10-counters.png` | 7 | HQ-CORE-01: VLAN 10 ACL counters |
| `10.3-core01-vlan70-counters.png` | 7 | HQ-CORE-01: VLAN 70 ACL counters |
| `10.3-core02-vlan40-counters.png` | 7 | HQ-CORE-02: VLAN 40 ACL counters |
| `10.3-core02-vlan60-counters.png` | 7 | HQ-CORE-02: VLAN 60 ACL counters |
| `10.3-core02-vlan80-counters.png` | 7 | HQ-CORE-02: VLAN 80 ACL counters |
| `10.3-dc01-egress.png` | 7 | HQ-DC01: restricted server egress |
| `10.3-jump-denied.png` | 7 | HQ-PC-ADM: traffic denied even from the admin VLAN |
| `10.3-pc-eng-denied.png` | 7 | HQ-PC-ENG: denied traffic |
| `10.3-pc-hr-denied.png` | 7 | HQ-PC-HR: denied traffic |
| `10.3-win01-service-selectivity.png` | 7 | HQ-PC-WIN01: allowed and blocked service ports |
| `10.4-br-core01-ad-ports.png` | 9 | BR-CORE-01: AD port tests to HQ-DC01 |
| `10.4-br-core01-dhcp.png` | 9 | BR-CORE-01: DHCP bindings |
| `10.4-dc01-dcdiag.png` | 5 | HQ-DC01: `dcdiag /q /skip:SystemLog /skip:DFSREvent`. Both event-log tests skipped because they report records left by unplanned lab shutdowns (TS-025) |
| `10.4-dc01-dhcp-dns.png` | 4 | HQ-DC01: DHCP and DNS state |
| `10.4-win01-computer.png` | 5 | HQ-PC-WIN01: domain membership |
| `10.4-win01-u-executive.png` | 5 | HQ-PC-WIN01: drives and read-only access as u.executive |
| `10.4-win01-u-finance.png` | 5 | HQ-PC-WIN01: drives and access as u.finance |
| `10.4-win01-u-hr.png` | 5 | HQ-PC-WIN01: drives and access as u.hr |
| `10.5-acc01-dai-drops.png` | 7 | HQ-ACC-01: DAI dropping invalid ARP |
| `10.5-acc01-snooping-dai.png` | 7 | HQ-ACC-01: DHCP snooping bindings and DAI |
| `10.5-acc01-unused-ports.png` | 6 | HQ-ACC-01: unused ports shut down in VLAN 999 |
| `10.5-acc01-vty-acl.png` | 6 | HQ-ACC-01: VTY ACL denies DC01 SSH |
| `10.5-acc03-dai.png` | 7 | HQ-ACC-03: DAI with the static-host ARP ACL |
| `10.5-core01-deny-log.png` | 7 | HQ-CORE-01: ACL deny log |
| `10.5-core01-vlan80-acl.png` | 6 | HQ-CORE-01: SVI ACL stops DC01 SSH before the VTY ACL |
| `10.5-core01-vty-permit.png` | 6 | HQ-CORE-01: VTY permit counter for the jump host |
| `10.5-fgt-trusthost-config.png` | 8 | FortiGate: admin trusted hosts |
| `10.5-fgt-trusthost-denied.png` | 8 | FortiGate: login refused from a non-trusted host |
| `10.5-jump-snmp.png` | 6 | HQ-PC-ADM: SNMPv3 poll (credentials cropped) |
| `10.5-jump-ssh-core01.png` | 6 | HQ-PC-ADM: authorised SSH to HQ-CORE-01 |
| `10.5-ntp-branch.png` | 9 | Branch: NTP synchronised |
| `10.5-ntp-hq.png` | 6 | HQ: NTP synchronised |
| `10.6-1-core02-standby.png` | 2 | HQ-CORE-02: standby state during the failover test |
| `10.6-1-hsrp-v4-ping.png` | 2 | Ping during the IPv4 HSRP failover |
| `10.6-1-hsrp-v6-ping.png` | 3 | Ping during the IPv6 HSRP failover |
| `10.6-1-restored.png` | 2 | HSRP roles after restore |
| `10.6-2-vlan70-parity.png` | 7 | VLAN 70 ACL behaviour with the other core active |
| `10.6-3-vlan60-parity.png` | 7 | VLAN 60 ACL behaviour with the other core active |
| `10.6-4-po1-member.png` | 1 | Po1 with one member down |
| `10.6-4-restored.png` | 1 | Links after restore |
| `10.6-4-uplink-failure.png` | 1 | Ping during an access uplink failure (STP) |
| `10.6-5-vpn-outage-and-recovery.png` | 9 | Branch WAN outage and tunnel recovery |
| `10.6-6-ha-before.png` | 8 | HA state before the failover tests |
| `10.6-6-ha-monitor-failover.png` | 8 | Ping during monitored-port failover |
| `10.6-6-ha-restored.png` | 8 | HA state after restore |
| `10.6-6-ha-unit-failover.png` | 8 | Ping during unit failover |
| `10.6-restore-check.png` | 10 | Final state after all failover tests |
