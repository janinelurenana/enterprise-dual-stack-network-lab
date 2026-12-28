# Troubleshooting log

Faults and surprises from the build, in the order they were logged. Where a cause was never proven, or a fix was checked without saving the output, the entry says so.

## Index

| ID | Phase | Issue | Status |
|---|---|---|---|
| TS-001 | 1 | ACC-01 shows itself as STP root | Resolved |
| TS-002 | 1 | Both cores root for VLAN 1 | Accepted |
| TS-003 | 3 | HSRP IPv6 global address does not answer | Accepted |
| TS-004 | 4 | Extra SLAAC address on the jump host | Resolved |
| TS-005 | 6 | SSH key exchange mismatch | Resolved |
| TS-006 | 6 | Access switch management unreachable | Resolved |
| TS-007 | 4/6 | Jump host has no IPv6 default route | Resolved |
| TS-008 | 6 | Jump host lost tools and settings | Resolved |
| TS-009 | 5 | DC01 ignores pings from the jump host | Resolved |
| TS-010 | 5 | DC01 DNS AAAA registration | Resolved |
| TS-011 | 5 | DC01 time source out of step | Resolved |
| TS-012 | 5 | DC01 NIC profile `Private` | Resolved |
| TS-013 | 5 | No paste in the DC01 console | Resolved |
| TS-014 | 5 | AD creation script fails | Resolved |
| TS-015 | 5 | Test users created disabled | Resolved |
| TS-016 | 7 | DC01 can still ping VLAN 80 | Accepted |
| TS-017 | 8 | `firewall policy6` rejected | Resolved |
| TS-018 | 8 | Cores not synchronising NTP | Resolved |
| TS-019 | 8 | Console flooded with ACL denies | Resolved |
| TS-020 | 9 | IPsec does not negotiate | Resolved |
| TS-021 | 9 | Tunnel up, pings fail | Resolved |
| TS-022 | 9 | IPv6 to DC01 fails from the branch | Resolved |
| TS-023 | 5 | Mapped drives fail for the Executive user | Resolved |
| TS-024 | 10 | `dcdiag` event-log noise | Accepted |
| TS-025 | 10 | Jump host cannot reach CORE-01 VLAN 80 address | Resolved |
| TS-026 | 10 | Branch does not check the HQ peer ID | Accepted |
| TS-027 | 10 | HTTPS still enabled on HQ-FGT-02 | Resolved |
| TS-028 | 10 | Default Domain Policy changed | Accepted |
| TS-029 | 10 | `iburst` missing on the cores | Accepted |
| TS-030 | 10 | `X:` drive mapped to too many groups | Resolved |
| TS-031 | 10 | `I:` drive targets the wrong group name | Resolved |
| TS-032 | 10 | DC01 back on its local clock | Resolved |

## TS-001: ACC-01 shows itself as STP root

- **Symptom:** `show spanning-tree vlan 10` and `vlan 20` on HQ-ACC-01 reported it as root, with both uplinks forwarding and no blocked ports.
- **Cause:** The output was taken before STP had converged on the uplinks.
- **Fix:** None. A second capture showed 8 blocked VLAN ports, split as designed.

## TS-002: Both cores root for VLAN 1

- **Cause:** VLAN 1 is not allowed on any trunk, so each switch is root for its own copy.
- **Impact:** None. VLAN 1 is not carried between switches.

## TS-003: HSRP IPv6 global address does not answer

- **Symptom:** `fd10:10:10:10::1` (VLAN 10, group 1010) did not answer ping, while `::2` and `::3` did. HSRP state was normal.
- **Evidence:** A Wireshark capture on a host link showed a Neighbor Solicitation for `::1` with no Neighbor Advertisement. No screenshot was saved.
- **Cause:** Treated as a limitation of this IOSvL2 15.2 image. Root cause not identified.
- **Workaround:** Hosts and the FortiGate use the HSRP virtual link-local address. Only VLAN 10 has a global virtual address configured.

## TS-004: Extra SLAAC address on the jump host

- **Cause:** `autoconf 0` in the GNS3 interface file was not honored.
- **Impact:** ACLs match the jump host by source address, and Linux could have used either one.
- **Fix:** Disabled autoconf with `sysctl` and removed the address. Later replaced by the static gateway setup in TS-007.

## TS-005: SSH key exchange mismatch

- **Symptom:** `no matching key exchange method found` from the jump host.
- **Cause:** IOSvL2 15.2 offers only SHA-1 key exchange and `ssh-rsa`, which OpenSSH 8.9 disables by default.
- **Fix:** Enabled `diffie-hellman-group14-sha1` and `ssh-rsa` for the lab ranges only in the SSH client config.

## TS-006: Access switch management unreachable

- **Symptom:** From VLAN 60, the cores answered on VLAN 80 but the access switches did not.
- **First suspect:** `ip routing` left on, which would make `ip default-gateway` ignored. This was wrong.
- **Cause:** Some GNS3 nodes were suspended.
- **Fix:** Started the nodes. Check node state before changing configuration.

## TS-007: Jump host has no IPv6 default route

- **Symptom:** `ping -6` to other VLANs returned `Network is unreachable`.
- **Cause:** The RA-learned default route was unreliable on this node. TS-008 may have contributed.
- **Fix:** Static default via `fe80::5:73ff:fea0:424` with `accept_ra 0`, saved in the node's interface file.

## TS-008: Jump host lost tools and settings

- **Cause (likely):** GNS3 Docker nodes keep only `/etc/network` and listed directories when the container is rebuilt. Not confirmed with output.
- **Fix:** Built a custom image with the tools and SSH settings included.

## TS-009: DC01 ignores pings from the jump host

- **Cause (unconfirmed):** Windows Firewall. The built-in echo rule for the active profile did not cover other subnets.
- **Fix:** Added ICMPv4 and ICMPv6 echo rules scoped to the lab ranges. Pings then passed.

## TS-010: DC01 DNS AAAA registration

- **Symptom:** Event 5774 for the apex AAAA record, and a link-local `fe80::` AAAA record for DC01.
- **Cause:** The 5774 event was probably a startup race. DNS was also listening on the link-local address.
- **Fix:** Limited DNS to the two static addresses, removed the record and re-registered. A query bypassing the client cache then returned only the static addresses.

## TS-011: DC01 time source out of step

- **Symptom:** DC01 used its CMOS clock and was about 19 minutes off CORE-01, whose clock had been set by hand.
- **Fix:** In Phase 8, DC01 and the cores were pointed at the FortiGate, which syncs to internet NTP. The clocks were not re-compared. See TS-032.

## TS-012: DC01 NIC profile `Private`

- **Cause (likely):** Network Location Awareness ran before DNS and AD were ready after promotion.
- **Fix:** Restarted the adapter. The profile changed to `DomainAuthenticated`.

## TS-013: No paste in the DC01 console

- **Cause:** The QEMU VNC console has no shared clipboard.
- **Fix:** Added a VLAN 80 management NIC and installed OpenSSH Server, so DC01 is administered from the jump host.

## TS-014: AD creation script fails

- **Symptom:** `The object name has bad syntax` on every `New-AD*` call.
- **Cause (likely):** The domain DN variable was empty in that session, which produced invalid paths.
- **Fix:** Rewrote the script to define its variables first, stop if they are empty and skip existing objects.

## TS-015: Test users created disabled

- **Cause:** The password did not meet the domain policy.
- **Fix:** Reset the passwords and enabled the accounts.

## TS-016: DC01 can still ping VLAN 80

- **Cause:** DC01 has a second NIC in VLAN 80, so that traffic never crosses the VLAN 70 ACL. The test was wrong, not the ACL.
- **Impact:** SVI ACLs do not filter same-VLAN traffic. Deny tests for VLAN 70 must use destinations reached through the first NIC.

## TS-017: `firewall policy6` rejected

- **Cause:** Since FortiOS 6.4, IPv4 and IPv6 share `config firewall policy`.
- **Fix:** Created the IPv6 policies (30 and 40) using `srcaddr6` and `dstaddr6`.

## TS-018: Cores not synchronising NTP

- **Symptom:** Stratum 16 after pointing the cores at `10.255.0.10`. The association was reachable with an offset of 68 seconds.
- **Cause (likely):** NTP waits several minutes before stepping a large offset.
- **Fix:** Added `iburst` and waited. The cores synchronised. No output saved.

## TS-019: Console flooded with ACL denies

- **Cause:** DC01 DNS was using root hints, and `VLAN70-IN` only allows DNS to the two public forwarders.
- **Fix:** Set forwarders `1.1.1.1` and `8.8.8.8` and turned root hints off.

## TS-020: IPsec does not negotiate

- **Symptom:** IKE debug on the branch: `ignoring request to establish IPsec SA, no policy configured`.
- **Cause:** FortiOS will not start a route-based tunnel until a firewall policy references the tunnel interface. The policies had been left for a later step.
- **Fix:** Added the tunnel policies on both units. IKE and IPsec SAs came up.

## TS-021: Tunnel up, pings fail

- **Symptom:** SAs established, but tunnel counters stayed at zero.
- **Cause:** `set ip ... 255.255.255.252` is rejected on a tunnel interface (`A tunnel IP must have a mask of 255.255.255.255`), so no tunnel address or connected route existed.
- **Fix:** `/32` local address plus `remote-ip` with a `/30` mask. Pings passed.
- **Also found:** The trial image offers only DES proposals. `aes256-sha256` was rejected.

## TS-022: IPv6 to DC01 fails from the branch

- **Cause:** `VLAN70-IN6` on HQ-CORE-02 was missing some of the new branch permits.
- **Fix:** Completed the ACL. Compare both cores after every ACL change.

## TS-023: Mapped drives fail for the Executive user

- **Cause:** A typo in the `S:` path (`hq-d01`), and item-level targeting that used AND between groups where it needed OR.
- **Fix:** Corrected both and signed in again as `u.executive`.

## TS-024: `dcdiag` event-log noise

- **Cause (likely):** Unclean power-offs when GNS3 nodes were stopped left event-log records.
- **Handling:** The screenshot uses `dcdiag /q /skip:SystemLog /skip:DFSREvent`. Shut DC01 down from inside the guest before stopping the node.

## TS-025: Jump host cannot reach CORE-01 VLAN 80 address

- **Symptom:** `10.10.80.2` failed for ping and SSH while `.1` and `.3` worked.
- **Cause:** With CORE-02 active for VLAN 60, traffic to CORE-01 entered through its `Vlan80` interface, where `VLAN80-IN` did not permit the jump host.
- **Fix:** Permitted the jump host to both cores' VLAN 80 addresses (ICMP, TCP 22, UDP 161, IPv4 and IPv6). Test management access with each core active.

## TS-026: Branch does not check the HQ peer ID

- **Symptom:** The export shows `peertype any` on BR-FGT-01.
- **Cause:** `peertype one` returned a parse error on the branch. The error text was not saved.
- **Remaining controls:** PSK, fixed remote gateway, and HQ still checks the branch ID.

## TS-027: HTTPS still enabled on HQ-FGT-02

- **Cause:** `port1` settings do not sync between HA members, and the change was only made on FGT-01.
- **Fix:** Set `allowaccess ping ssh` on FGT-02 (IPv4 and IPv6) and checked with `show system interface port1`.

## TS-028: Default Domain Policy changed

- **Finding:** The GPO report shows `Always wait for the network at computer startup and logon` enabled. Probably added while working on drive maps.

## TS-029: `iburst` missing on the cores

- **Cause:** Unknown. The running configs of both HQ cores and BR-CORE-01 lack it.
- **Impact:** Slower first synchronisation only.

## TS-030: `X:` drive mapped to too many groups

- **Cause (likely):** Extra OR conditions added while fixing TS-023. NTFS still blocked access to the data.
- **Fix:** Removed the Finance, Engineering and Sales targets. No new `net use` output or GPO report saved.

## TS-031: `I:` drive targets the wrong group name

- **Cause:** Targeting named `IT-ADMIN` instead of `GG-IT-ADMIN`.
- **Fix:** Selected the correct group. Not re-captured.

## TS-032: DC01 back on its local clock

- **Cause (likely):** The NTP peer had no client-mode flag.
- **Fix:** Set the peer to `10.255.0.10,0x8` and resynced. `w32tm /query /status` then showed that source at stratum 2.

## Platform notes

| Platform | Behavior |
|---|---|
| IOSvL2 15.2 | SHA-1 SSH only; HSRP IPv6 global address does not answer |
| GNS3 | A suspended node looks like a partial network fault |
| GNS3 Docker node | Only `/etc/network` and listed directories survive a rebuild |
| VPCS | IP settings are lost on reload unless saved |
| QEMU VNC console | No clipboard paste into the guest |
| Windows 10 | SLAAC uses a random interface ID and registers it in DNS |
| FortiOS 7.0.9 trial | DES only; tunnel needs a policy before it negotiates; no `policy6` |