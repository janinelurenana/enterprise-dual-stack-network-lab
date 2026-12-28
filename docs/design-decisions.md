# Design decisions

The main choices behind the lab and why they were made.

## Switching
- VTP transparent on every switch.
- Two-port LACP bundle (Po1) between the cores. No multi-chassis EtherChannel.
- Rapid PVST+ with root priority matching HSRP (4096 primary, 8192 secondary), root guard on core downlinks, BPDU guard on PortFast ports.
- Unused ports are shut down in VLAN 999. CDP is off on endpoint and FortiGate-facing ports.
- Access switches are Layer 2 only, managed on VLAN 80. `ipv6 unicast-routing` stays off so they never send RAs.

## Gateways and routing
- HSRPv2 with MD5 authentication, priorities 110/100, preempt delay 60 s. IPv4 group = VLAN ID, IPv6 group = 1000 + VLAN ID.
- CORE-01 is active for VLANs 10, 30, 50, 70 and 900; CORE-02 for 20, 40, 60 and 80.
- No HSRP interface tracking. VLAN 900 stays reachable over Po1, and FortiGate HA monitors `port2`.
- IPv6 hosts use the virtual link-local gateway (see TS-003).
- Cores default to the FortiGate cluster address `10.255.0.10`. The FortiGate routes the internal ranges back to the HSRP addresses on VLAN 900.

## Addressing and services
- SLAAC for IPv6. DHCPv6 is deferred; dual-stack clients get DNS over IPv4.
- Windows DHCP on DC01 for VLANs 10 to 60 (`.100` to `.200`), relayed by both cores. Servers and management are static.
- The FortiGate syncs to `pool.ntp.org` and serves the cores and DC01. Access switches sync from the core. NTP is not authenticated.
- DC01 forwards DNS to `1.1.1.1` and `8.8.8.8`, with root hints off.

## Active Directory and files
- Domain `corp.example.test`, one OU per department, default computers container redirected.
- AGDLP: users in `GG-*` groups, permissions on `DL-Share-*` groups.
- One share per department. Executive has read-only access to Finance, Sales and Engineering, not HR or IT-Admin.
- GPOs for a workstation baseline (15 minute lock, logon banner) and drive maps.
- File services run on the domain controller as a lab simplification.

## Management
- SSH v2 with a local account, HTTP server off, no AAA server. The console has no login, for recovery.
- VTY ACLs allow only the jump host and cores.
- SNMPv3 authPriv from the jump host only. Not enabled on the FortiGates.
- Logging is local only.
- DC01 is managed over SSH on a second NIC in VLAN 80 with no default gateway. Its firewall blocks other traffic on that address.

## Segmentation
- Stateless inbound ACLs on every user, server and management SVI, identical on both cores and mirrored for IPv6.
- Required permits: DHCP, HSRP, NTP, and IPv6 neighbor discovery and MLD.
- Client VLANs reach AD services on DC01 and the internet, not each other.
- IT-Admin can ping and RDP to client VLANs. Only the jump host gets SSH and SNMP to management.
- Server and management VLANs are default deny and only send replies, apart from DC01's DNS and NTP.
- DHCP snooping and DAI on access switches, with an ARP ACL for the static jump host. Option 82 is off because it breaks the relay. Snooping bindings are not persisted across reloads.

## Perimeter
- Active-passive FortiGate pair with two heartbeat links, `port2` monitored and `port1` reserved for per-unit management. FGT-01 has priority with override enabled.
- WAN on `port6`, static `192.168.122.126` so the branch has a fixed peer. There is no IPv6 upstream.
- Internet policies allow HTTP, HTTPS and ping for clients and DNS for DC01. No inbound WAN policy.
- Admin access is limited to the jump host, with a 10 minute timeout and lockout after 5 failures. No web GUI on `port1`.

## Branch and VPN
- One FortiGate, one L3 core and one access switch. No HA or HSRP, since HQ already covers them.
- Branch VLAN IDs (110, 180, 910) differ from HQ to keep logs and ACLs unambiguous.
- DHCP is local. DNS and authentication cross the tunnel, so the branch depends on HQ.
- Route-based IKEv2 with a pre-shared key, DH group 14, PFS, and separate IPv4 and IPv6 child SAs. HQ is the dialup side so the branch address can change.
- Blackhole routes stop VPN traffic leaking to the WAN when the tunnel is down.
- Branch users reach DC01 only. Only the HQ jump host can manage the branch.

## Accepted gaps
- DES encryption (trial image limit). Never use this in production.
- Single domain controller and single server uplink.
- No filtering within a VLAN, and no ACL on VLAN 900 or 910.
- RA Guard unsupported.
- Wide RPC port range, and `established` admits any TCP with ACK set.
- Password-based SSH to DC01.