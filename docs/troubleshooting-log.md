# GNS3 Enterprise Lab: Troubleshooting Log

Companion to `the lab records`. Every fault, surprise or misprediction goes here with symptom, evidence, cause, fix and verification. Update this file whenever something breaks or a prior statement turns out wrong.

Next free ID: **TS-034** (next correction: C-19). Step 10.8 reconciliation run 2026-12-22. 10.9 generated the same day. TS-027 to TS-033 all closed 2026-12-22. Phase 8 closed 2026-12-14; Phase 9 started 2026-12-16 (no new faults yet). Resumed in a new chat after TS-013.

## Index

| ID | Phase | Issue | Status |
|---|---|---|---|
| TS-001 | 1 | ACC-01 shows itself as STP root, 0 blocked ports | Resolved (stale capture) |
| TS-002 | 1 | Both cores report root for VLAN 1 | Accepted (harmless) |
| TS-003 | 3 | HSRP IPv6 global VIP `::1` does not answer ping | Accepted (image or HSRP limitation, user decision 2026-12-18) |
| TS-004 | 4 | Jump host has an extra SLAAC address | Resolved |
| TS-005 | 6 | SSH from jump host: no matching key exchange method | Resolved (client override) |
| TS-006 | 6 | Access-switch mgmt IPs unreachable from other VLANs | Resolved (cause: suspended nodes) |
| TS-007 | 4/6 | Jump host has no IPv6 default route | Resolved (static default) |
| TS-008 | 6 | Jump host lost installed tools, SSH config and runtime changes | Resolved (custom image, user-confirmed) |
| TS-009 | 5 | Jump host cannot ping HQ-DC01 (DC01 can ping out) | Resolved (custom ICMP rules, user-confirmed) |
| TS-010 | 5 | Windows reports `Notification` (unlicensed, retail channel) | Closed by user (2026-12-10, no outputs reported) |
| TS-011 | 5 | DC01 DNS: apex AAAA registration failed (event 5774) and a link-local AAAA record exists | Resolved (user-confirmed) |
| TS-012 | 5 | DC01 time source is local clock, CORE-01 is late | Closed in Phase 8 (decision 68, 2026-12-14) |
| TS-013 | 5 | DC01 NIC profile is `Private`, not `DomainAuthenticated` | Resolved (user-confirmed) |
| TS-014 | 5 | Cannot paste scripts into the DC01 VNC console | Resolved (SSH to DC01's VLAN 80 mgmt NIC, decision 48, user-confirmed) |
| TS-015 | 5 | Step 5a loop: `The object name has bad syntax` on every New-AD* call | Resolved (user-confirmed) |
| TS-016 | 5 | Step 5a test users are created disabled | Resolved (user-confirmed) |
| TS-017 | 7 | DC01 can ping `10.10.80.2` after the VLAN 70/80 ACLs | Accepted (expected, my test was wrong) |
| TS-018 | 8 | FortiOS 7.0.9 rejects `config firewall policy6` | Resolved (user-confirmed) |
| TS-019 | 8 | Cores stay unsynchronized after `ntp server 10.255.0.10` | Resolved (user-confirmed with the 8.5 pass, 2026-12-14) |
| TS-020 | 8 | Console flooded by `VLAN70-IN` denies for DC01 to root servers | Resolved (user-confirmed with the 8.5 pass, 2026-12-14) |
| TS-021 | 9 | IPsec tunnel does not negotiate: `no policy configured` | Resolved (user-confirmed 2026-12-16: IKE and IPsec SAs established on both units) |
| TS-022 | 9 | Tunnel established but tunnel-address pings fail, counters 0, proposal shows `des-sha256` | Resolved (user-confirmed 2026-12-16; cause: /30 tunnel IP rejected, C-13; proposal is DES by image limit, C-12) |
| TS-023 | 9 | IPv6 ping from the branch to DC01 (`fd10:10:10:70::10`) fails while every IPv4 test passes | Resolved (user-confirmed 2026-12-16: `VLAN70-IN6` incomplete on HQ-CORE-02) |
| TS-024 | 5 | Mapped drives E:, F:, S:, X: fail for u.executive (S: path typo, item-level targeting AND instead of OR) | Resolved (user-confirmed, during Phase 5d) |
| TS-025 | 10 | `dcdiag /q` on DC01 prints event-log records after unplanned shutdowns | Accepted (lab artifact), follow-up checks requested |
| TS-026 | 10 | Jump host cannot ping or SSH `10.10.80.2` (CORE-01 VLAN 80 SVI) while `.1` and `.3` work | Resolved (user-confirmed 2026-12-18: ACL gap in `VLAN80-IN`) |
| TS-027 | 10 | BR-FGT-01 phase 1 has `peertype any`, not the recorded peer ID check | Accepted (`peertype one` rejected) |
| TS-028 | 10 | HQ-FGT-02 `port1` still allows HTTPS | Resolved (export) |
| TS-029 | 10 | Default Domain Policy modified 2026-12-19, not recorded | Accepted (setting identified) |
| TS-030 | 10 | NTP server lines on the cores lack `iburst` | Accepted (minor) |
| TS-031 | 10 | `X:` drive map also targets Finance, Engineering and Sales | Resolved (user-confirmed) |
| TS-032 | 10 | `I:` drive map targets `IT-ADMIN`, not `GG-IT-ADMIN` | Resolved (user-confirmed) |
| TS-033 | 10 | DC01 time source is the local CMOS clock again | Resolved (output) |

| Correction | Subject |
|---|---|
| C-01 | Predicted virtual link-local format was wrong |
| C-02 | `the lab records` briefly misstated jump host `accept_ra` |
| C-03 | Did not warn that Docker node runtime changes are not persistent |
| C-04 | Delivered multi-line PowerShell without checking that the DC01 console accepts paste |
| C-05 | Misread "manage via VLAN 80" and dismissed a VLAN 80 NIC on DC01 too quickly |
| C-06 | Step 5a script depended on variables from an earlier paste chunk and was not re-runnable |
| C-07 | VLAN 70 deny test ignored that DC01 is dual-homed (decision 48) |
| C-08 | Used the pre-6.4 `firewall policy6` syntax on FortiOS 7.0.9 |
| C-09 | Phase 9 kick-off gave the wrong date (12-15 instead of 12-16; superseded by C-14) |
| C-10 | Branch port map reserved BR-CORE-01 at `.2` while the gateway is `.1` |
| C-11 | Deferred the IPsec tunnel policies, but FortiOS needs one to negotiate |
| C-12 | Gave an AES proposal this trial image does not offer |
| C-13 | Changed the tunnel IP to a /30, which FortiOS rejects |
| C-14 | Used the wrong current date twice (12-15, then a 12-16 "correction") |
| C-15 | VLAN 80 default-deny ACL left the cores' own SVI addresses unreachable for the jump host via the other core |
| C-14 | Used 2026-12-16 as today's date; it is 2026-12-18 |
| C-16 | Gave a FortiOS `grep -e` command that this build rejects |
| C-17 | Recorded the branch trial expiry as about 12-31 |
| C-18 | Recorded items as verified from a general pass, without output |

---

## TS-001: ACC-01 shows itself as STP root with 0 blocked ports

- **Phase:** 1 (STP verification)
- **Symptom:** On HQ-ACC-01, `show spanning-tree vlan 10` and `vlan 20` reported "This bridge is the root" (priority 32778 / 32788) with both uplinks `Desg FWD`, and `show spanning-tree blockedports` listed 0 blocked ports.
- **Evidence:** A second `blockedports` run showed 8 blocked: VLANs 10, 30, 50, 70 block `Gi0/1`; VLANs 20, 40, 60, 80 block `Gi0/0`. Both cores already showed correct roots (CORE-01 for 10/30/50/70/900, CORE-02 for 20/40/60/80).
- **Cause:** The first captures were taken before STP converged on the access uplinks.
- **Fix:** None. Re-capture after convergence.
- **Verify:** `show spanning-tree blockedports` matches the split above.
- **If it recurs:** the access switch is not hearing the cores' BPDUs. Check trunk status and allowed VLAN lists, then `show spanning-tree inconsistentports` for root guard.
- **Status:** Resolved.

## TS-002: Both cores report root for VLAN 1

- **Phase:** 1
- **Symptom:** `show spanning-tree summary` lists VLAN0001 under "Root bridge for" on both cores.
- **Cause:** VLAN 1 is not in any trunk's allowed list, so it never leaves a switch. Each switch is its own VLAN 1 root.
- **Impact:** None. No loop is possible because VLAN 1 is not carried between switches. Unused ports are now shut down and parked in VLAN 999 (Phase 6).
- **Status:** Accepted.

## TS-003: HSRP IPv6 global VIP does not answer ping

- **Phase:** 3
- **Symptom:** `fd10:10:10:10::1` (global virtual address on VLAN 10, group 1010) does not answer ping from CORE-02 or from HQ-PC-HR. The real addresses `::2` and `::3` do.
- **Evidence:**
  - `show standby Vlan10 1010`: CORE-01 Active (110), CORE-02 Standby (100), virtual MAC `0005.73a0.03f2`, virtual link-local `FE80::5:73FF:FEA0:3F2`, global VIP listed as `FD10:10:10:10::1/64`.
  - Hosts are unaffected. VPCS reports its router link-layer as the virtual MAC, and cross-VLAN IPv6 pings pass through the RA-learned virtual link-local gateway.
- **Cause:** Not identified. The user reports this VIP behaves intermittently in other labs (works one session, broken the next), which suggests state (ND cache, MAC table, HSRP virtual MAC) or an image quirk rather than configuration.
- **Workaround in use:** Hosts and the FortiGate use the virtual link-local as their gateway. VLANs 20-80 and 900 are built **without** a global VIP. Only VLAN 10 keeps it, for diagnosis.
- **Expected behavior elsewhere:** pinging `::1` on VLANs 20-80 returns `address unreachable` by design, because those VLANs have no global virtual address (the router tries ND for an address nobody owns). Seen from the jump host on VLAN 70. Not a new fault.
- **Not yet run:** `show ipv6 neighbors` after pinging `::1`, and a ping of the virtual link-local from CORE-02.
- **Capture checklist (run while broken):**
  1. On both cores: `show standby Vlan10 1010`, `show ipv6 interface Vlan10`, `show ipv6 neighbors | include FD10:10:10:10::1`.
  2. On both cores and ACC-01: `show mac address-table address 0005.73a0.03f2`.
  3. From CORE-02: `ping ipv6 fd10:10:10:10::1`, then `ping ipv6 FE80::5:73FF:FEA0:3F2` (enter `Vlan10` when asked for the interface).
  4. From HQ-PC-HR: `ping fd10:10:10:10::1`.
  5. Note what restores it, if anything: `shutdown`/`no shutdown` on `Vlan10`, re-entering `standby 1010 ipv6 ...`, or a reload. Note IOS uptime.
- **Reading the neighbor entry:** `INCMP` means the active core is not answering ND for the global VIP. `REACH` with the virtual MAC but no echo reply means ND works and ICMP does not. If the link-local VIP pings and the global one does not, the image likely does not service the global virtual address.
- **Phase 10 plan (step 10.7):** capture the broken state now (checklist above), a Wireshark capture of the neighbor solicitation/advertisement exchange on the HR access link, a re-check after the HSRP failover test 6.1 restores VLAN 10, and a temporary global VIP on VLAN 20 to tell a VLAN 10 state problem from an image-wide limitation. If the active core never answers ND for the VIP, close as an image limitation.
- **Decision (user, 2026-12-18):** closed as an image or HSRP limitation: the global HSRP IPv6 virtual address (`fd10:10:10:10::1`) is not serviced on this IOSvL2 15.2 build. **Evidence (user-reported 2026-12-18):** the Wireshark capture on the host link shows a Neighbor Solicitation for `fd10:10:10:10::1` and no Neighbor Advertisement, so the active core does not answer ND for the global virtual address. No screenshot is recorded for this (user decision); the VLAN 20 control experiment was not reported. No workaround is needed: hosts and the FortiGate use the HSRP virtual link-local gateway, and VLANs 20 to 80 never had a global virtual address. The unused VIP stays configured on VLAN 10 until the documentation captures are done; removing it (`no standby 1010 ipv6 fd10:10:10:10::1` on both cores) is optional and needs approval.
- **Status:** Accepted (image or HSRP limitation).

## TS-004: Jump host has an extra SLAAC address

- **Phase:** 4 (jump host baseline)
- **Symptom:** HQ-PC-ADM had `fd10:10:10:60::10` (static) and `fd10:10:10:60:42:62ff:fee4:900` (dynamic).
- **Cause:** The `autoconf 0` line in the GNS3 interface stanza was not honored, so the kernel kept auto-configuring from the RA.
- **Impact:** Phase 7 permits the jump host by source address, and Linux could pick either address for outgoing traffic.
- **Fix:** `sysctl -w net.ipv6.conf.eth0.autoconf=0` and `ip -6 addr del fd10:10:10:60:42:62ff:fee4:900/64 dev eth0`. Later superseded by the static-gateway configuration (TS-007), which also sets `accept_ra 0`. These were runtime-only commands, which do not survive a container rebuild (see TS-008).
- **Verify:** `ip -6 addr show eth0` shows only `::10` and the link-local address (confirmed).
- **Status:** Resolved.

## TS-005: SSH from jump host: no matching key exchange method

- **Phase:** 6
- **Symptom:** `ssh netadmin@10.10.80.2` failed with `no matching key exchange method found`. The switch offered `diffie-hellman-group-exchange-sha1`, `diffie-hellman-group14-sha1` and `diffie-hellman-group1-sha1`.
- **Cause:** The IOSvL2 15.2 image offers only SHA-1 key exchange and `ssh-rsa` host keys. The Ubuntu 22.04 client (OpenSSH 8.9) disables those by default. This is an image limitation, not a switch misconfiguration.
- **Fix:** On HQ-PC-ADM, `~/.ssh/config`:
  ```
  Host 10.10.* fd10:10:10:*
      KexAlgorithms +diffie-hellman-group14-sha1
      HostKeyAlgorithms +ssh-rsa
  ```
  `group14` is 2048-bit and was chosen over `group1`.
- **Production note:** Modern IOS-XE supports stronger algorithms. Here the exposure is limited by the VTY ACL (Phase 6 Batch 2).
- **Status:** Resolved (user-confirmed).

## TS-006: Access-switch management IPs unreachable from other VLANs

- **Phase:** 6 (Batch 1 verification)
- **Symptom:** From HQ-PC-ADM (VLAN 60), pings to cores `10.10.80.2` and `.3` worked, but `.11`-`.14` (access switches) did not. On ACC-01, `ping 10.10.80.1` worked and `ping 10.10.60.10 source Vlan80` failed.
- **Evidence:** Inside VLAN 80 everything worked: NTP to `10.10.80.2` synchronized and the RA from `FE80::5:73FF:FEA0:438` was learned. `show ip default-gateway` showed the gateway configured. Same subnet worked and off-subnet did not.
- **Hypothesis:** `ip default-gateway` is only honored when IP routing is **off**. If `ip routing` was on, the gateway was ignored and the switch had no way off VLAN 80.
- **Diagnosis path given:** `show running-config | include ip routing|default-gateway|^ip route` on ACC-01, plus `ping 10.10.60.3` and `traceroute 10.10.60.10 source Vlan80`, plus `ping 10.10.80.11` from CORE-02.
- **Fix (primary):** `no ip routing` and `ip default-gateway 10.10.80.1` on all four access switches (they are L2 by design).
- **Fix (fallback, if the gateway were ignored with routing off):** `ip routing` plus `ip route 0.0.0.0 0.0.0.0 10.10.80.1`.
- **Hard rule:** never enable `ipv6 unicast-routing` on an access switch. It would send RAs on VLAN 80 and compete with the HSRP gateway.
- **Actual cause (user, 2026-12-16):** some nodes were in a suspended state. It was fixed as soon as the nodes were started. My `ip routing` hypothesis and both fixes above were not what resolved it; `no ip routing` stays as the design (access switches are L2).
- **Lesson:** when only some off-subnet paths fail, check that every node in the path is actually running before changing configuration.
- **Status:** Resolved.

## TS-007: Jump host has no IPv6 default route

- **Phase:** 4/6
- **Symptom:** `ping -6 fd10:10:10:80::11` returned `connect: Network is unreachable`. `ip -6 route` showed only `fd10:10:10:60::/64` and `fe80::/64`, with `accept_ra = 1`.
- **Cause:** The RA-learned default route did not appear after the node's address and interface changes. The node's behavior with RA learning was unreliable, and a local `Network is unreachable` error means no route at all, not a network fault.
- **Fix:** Static default via the VLAN 60 virtual link-local and RA processing off:
  ```
  ip -6 route add default via fe80::5:73ff:fea0:424 dev eth0
  sysctl -w net.ipv6.conf.eth0.accept_ra=0
  ```
  Persistent stanza in GNS3 *Edit config*:
  ```
  iface eth0 inet6 static
      address fd10:10:10:60::10
      netmask 64
      accept_ra 0
      autoconf 0
      up ip -6 route add default via fe80::5:73ff:fea0:424 dev eth0
  ```
  Static is also better for an admin host: a rogue RA can no longer change its gateway.
- **Possible contributing cause:** runtime-only changes (sysctl, `ip` commands) vanish when the container is recreated, so the RA-learning behavior may not have been the whole story (see TS-008).
- **Verify:** `ip -6 route` shows `default via fe80::5:73ff:fea0:424 dev eth0`. Pings to `fd10:10:10:10::2` and the access switches pass (user-confirmed).
- **Status:** Resolved.

## TS-008: Jump host lost installed tools, SSH config and runtime changes

- **Phase:** 6
- **Symptom:** After a gap in the session, HQ-PC-ADM no longer had the packages the user installed (`ip`, `ssh`), the `~/.ssh/config` overrides from TS-005, or the runtime route and sysctl changes from TS-004 and TS-007.
- **Evidence:** User report. Not yet confirmed with command output.
- **Cause (most likely, to confirm):** GNS3 Docker nodes keep only a few directories across a container rebuild: `/etc/network` (written by *Edit config*) plus anything listed under the template's *Additional directories to make persistent*. Everything else comes back from the image whenever GNS3 recreates the container (project closed and reopened, GNS3 server restart, node deleted and re-added). This matches what survived (the static addressing) and what did not (packages, `~/.ssh`, runtime state).
- **How to confirm (on HQ-PC-ADM):**
  ```
  cat /etc/network/interfaces
  ls -la ~/.ssh
  which ip ssh
  ip -6 route
  ```
  If `/etc/network/interfaces` still holds the stanza while packages and `~/.ssh` are gone, the persistence boundary is confirmed.
- **Impact:** Phase 6 Batch 2 cannot be tested from the jump host until SSH is back. TS-004 and TS-007 may have recurred for the same reason.
- **Fix:** Build a custom image with the tools and the SSH override baked in (`/etc/ssh/ssh_config.d/99-lab-ios.conf`), then replace the node. Keep addressing in *Edit config*. Never rely on runtime-only changes on a Docker node.
- **Verify:** Stop and start the node, then close and reopen the project. `which ip ssh snmpwalk`, `cat /etc/ssh/ssh_config.d/99-lab-ios.conf` and `ip -6 route` must still be correct.
- **Resolution:** User built the custom image and replaced the node, and reports it solved. The confirmation outputs (`cat /etc/network/interfaces`, `ls -la ~/.ssh`) were not sent, so the persistence explanation is still the most likely cause, not a proven one.
- **Status:** Resolved (user-confirmed).

## TS-009: Jump host cannot ping HQ-DC01, but DC01 can ping out

- **Phase:** 5 (DC01 baseline)
- **Symptom:** From HQ-PC-ADM, `ping 10.10.70.10` and `ping -6 fd10:10:10:70::10` fail, while `10.10.70.1`, `.2`, `.3` and `fd10:10:10:70::2`, `::3` answer. DC01 pings everything, including the jump host.
- **Evidence:**
  - DC01 `ipconfig /all`: static IPv4 and IPv6 correct, default gateways `10.10.70.1` and `fe80::5:73ff:fea0:42e`.
  - ACC-04 `Gi0/2` connected in VLAN 70 with one MAC (`0c63.5164.0000`). CORE-01 ARP and ND show that MAC (`REACH`).
  - DC01's outbound pings to VLAN 60 succeed, so the network path works in both directions.
- **Likely cause:** the Windows Firewall. Before AD, the NIC sits in the Public profile (unidentified network). The predefined echo rule for that profile is limited to the local subnet, so VLAN 70 hosts and gateways can ping DC01 but the jump host in VLAN 60 cannot. Hypothesis, not yet confirmed.
- **Diagnose (on DC01):**
  ```
  Get-NetConnectionProfile
  Get-NetFirewallRule -DisplayName "*Echo Request - ICMPv4-In" | Format-Table DisplayName, Enabled, Profile
  Get-NetFirewallRule -DisplayName "*Echo Request - ICMPv4-In" | Get-NetFirewallAddressFilter
  ```
- **Fix:** profile-independent custom rules scoped to the lab ranges:
  ```
  New-NetFirewallRule -DisplayName "LAB Allow ICMPv4 Echo In" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -Profile Any -RemoteAddress 10.10.0.0/16,10.255.0.0/24
  New-NetFirewallRule -DisplayName "LAB Allow ICMPv6 Echo In" -Direction Inbound -Protocol ICMPv6 -IcmpType 128 -Action Allow -Profile Any -RemoteAddress fd10:10:10::/48
  ```
  Add `10.20.0.0/16` and `fd10:20:10::/48` in Phase 9 for the branch. After AD promotion the NIC moves to the Domain profile and the predefined rules apply, but the custom rules keep working.
- **Verify:** from the jump host, `ping -c 2 10.10.70.10` and `ping -6 -c 2 fd10:10:10:70::10`.
- **Result:** The user confirmed the custom rules fixed it. The three diagnosis outputs were not sent, and after promotion `Get-NetConnectionProfile` reports `Private` (I had assumed `Public`), so the profile-scope explanation is **unconfirmed**. The profile-independent rules work either way.
- **Status:** Resolved (user-confirmed).

## TS-010: Windows reports `Notification` (unlicensed, retail channel)

- **Phase:** 5
- **Symptom:** `slmgr /dli` on HQ-DC01 returns `ServerStandard edition`, `RETAIL channel`, `License Status: Notification`, `Notification Reason: 0xC004F034`.
- **Evidence:** An Evaluation Center install normally reports an edition ending in `Eval`, the `TIMEBASED_EVAL` channel, and time remaining. This one reports none of those.
- **Cause:** The installed media is not the evaluation edition, and no valid license is applied. Source of the ISO not yet stated.
- **Impact:** The 180-day trial and the 2026-12-17 activation deadline I recorded do not apply to this install. I have not verified how long an unlicensed copy keeps running.
- **Options (legitimate only):** (A) rebuild DC01 from the official Evaluation Center ISO. DC01 has only the forest and no other data, so the cost is small now and grows with every later step. (B) If the user holds a valid license, apply the issued key (`slmgr /ipk`, then `/ato`, which needs internet).
- **User response:** Deferred. The user holds no key and expects this to be the 180-day trial. The `/dli` output points the other way (`RETAIL`, `Notification`). A cheap check: `slmgr /xpr` (shows an expiry date only for time-based licenses) and `dism /online /Get-CurrentEdition` (`ServerStandardEval` for eval media). The 2026-12-17 deadline is withdrawn. Rebuild cost grows with each step, so revisit at the end of Phase 5 at the latest.
- **Status:** Closed by the user on 2026-12-10. No outputs were reported, so the DC01 license state is unverified in these records.

## TS-011: DC01 DNS: apex AAAA registration failed, link-local AAAA record present

- **Phase:** 5 (post-promotion verification)
- **Symptom:** `dcdiag /q` fails `DFSREvent` and `SystemLog`. The event is 0x168E (5774, Netlogon): dynamic registration of `corp.example.test. 600 IN AAAA fd10:10:10:70::10` failed (time 05:08:32, soon after the reboot). `Resolve-DnsName HQ-DC01.corp.example.test` also returns an AAAA record for the link-local address `fe80::9ccd:45d1:b053:9df3`.
- **Evidence:** Zones `corp.example.test` and `_msdcs.corp.example.test` exist and are AD-integrated. The LDAP SRV record resolves. Event 5774 text: DNS server IP address `::`, RCODE 0, status 0, error value `Bad DNS packet`. RCODE 0 means no refusal came from a server. The update was aimed at the unspecified address `::`, which fits a startup race. `(Get-DnsServerSetting).ListeningIPAddress` lists `fe80::` (link-local), `fd10:10:10:70::10` and `10.10.70.10`, which confirms the second cause.
- **Likely cause (two parts):**
  1. The event is probably a startup race (Netlogon registering before the DNS service had loaded). dcdiag keeps listing events for 24 hours even after the cause is gone.
  2. The DNS server registers all its addresses, including the link-local one. A client resolving to `fe80::` has no zone ID and fails.
- **Diagnose:** see the commands in the Phase 5 message (event 5774 text, apex A and AAAA resolution, `DynamicUpdate`, listening addresses).
- **Fix:** restrict DNS to its two static addresses, restart DNS, delete the `fe80::` record, then `nltest /dsregdns` and `ipconfig /registerdns`.
- **Verify:** HQ-DC01 resolves to only `10.10.70.10` and `fd10:10:10:70::10`. No new 5774 events after the fix.
- **Result (2026-12-09):** The 5774 event query returns nothing (that half is fixed). `Resolve-DnsName HQ-DC01.corp.example.test` still returns `10.10.70.10`, `fd10:10:10:70::10` **and** an `fe80::` address, so the fix did not hold. The listening-address output and the exact `fe80::` value were not included.
- **Possible explanations (unconfirmed):** (1) client resolver cache, since `Resolve-DnsName` can answer from cache; (2) the delete did not match (the file hardcodes one `fe80::` value) or errored unnoticed; (3) the record was re-created by `nltest /dsregdns` / `ipconfig /registerdns` or by the DNS server's own registration, so the listening restriction did not take effect.
- **Next:** `01-PENDING-VERIFICATIONS.txt` section A. The record timestamp separates (1)/(2) from (3).
- **Resolution (2026-12-10):** `Resolve-DnsName HQ-DC01.corp.example.test -Server 10.10.70.10 -DnsOnly` (bypasses the client cache) returns only the IPv4 address and the static IPv6 address, no `fe80::`. The earlier `fe80::` answer was most likely client-side cache, but the record timestamp and listening-address output were never sent, so that is not proven. The user typed the IPv6 as `70::20`; the later `ipconfig /all` shows `fd10:10:10:70::10`, so that was a typo.
- **Status:** Resolved (user-confirmed).

## TS-012: DC01 time source is the local clock, about 1128 s from CORE-01

- **Phase:** 5
- **Symptom:** `w32tm /query /status` shows `Source: Local CMOS Clock`, stratum 1. `w32tm /stripchart /computer:10.10.80.2` shows an offset of about -1128 s (about 19 minutes).
- **Evidence:** The stripchart answers, so UDP 123 from DC01 to CORE-01 works. The time configuration from Step 3 does not appear to be applied.
- **Cause:** Not yet known which clock is right. CORE-01's clock was set by hand on 2026-12-06 and stops or drifts whenever GNS3 pauses the node. DC01 takes its time from the host through QEMU.
- **Check:** the jump host container shares the GNS3 host's clock, so `date -u` there is the authority. Compare it with `show clock` on CORE-01 and `Get-Date` on DC01.
- **Fix:** correct CORE-01 with `clock set` if it is the one that is wrong, then apply the DC01 `w32tm` configuration. The real fix comes in Phase 8, when the cores and DC01 all follow the FortiGate's internet NTP.
- **User response:** CORE-01 is about 3 minutes late (compared with the real clock). Deferred to Phase 8. DC01 is left on its local clock, so the domain does not inherit CORE-01's lag, and the `w32tm` peer configuration from Step 3 is **not** applied. Impact: log correlation between the switches and the domain is off by about 3 minutes until Phase 8. Kerberos is unaffected because domain members follow DC01, not CORE-01.
- **Result:** Closed in Phase 8: DC01 and the cores now follow the FortiGate NTP (decision 68). The user reported it passed on 2026-12-14; the clock comparison was not reported.
- **Status:** Closed.

## TS-013: DC01 NIC profile is `Private`, not `DomainAuthenticated`

- **Phase:** 5
- **Symptom:** `Get-NetConnectionProfile` reports `NetworkCategory: Private`, `IPv4Connectivity: LocalNetwork` on a domain controller.
- **Likely cause:** Network Location Awareness ran before DNS and AD were ready after promotion, a common behavior. AD itself answers (DNS, SRV, `Get-ADDomain`), so this is the firewall profile rather than a directory fault.
- **Fix:** `Restart-NetAdapter -Name "Vlan70"`, wait, recheck. If needed `Restart-Service NlaSvc -Force`.
- **Verify:** `Get-NetConnectionProfile` shows `DomainAuthenticated`.
- **Result:** After the adapter restart, the profile reports `DomainAuthenticated` (user-confirmed).
- **Status:** Resolved.

---

## TS-014: Cannot paste scripts into the DC01 VNC console

- **Phase:** 5
- **Symptom:** The user cannot paste PowerShell into HQ-DC01. Step 5a (about 20 lines, with a password prompt) and the earlier blocks are impractical to type.
- **Cause:** QEMU's VNC console does not share the clipboard with the guest (no guest agent). Not a Windows fault.
- **Fix (proposed, decision 48, revised):** OpenSSH Server on DC01, managed through a dedicated VLAN 80 NIC (`10.10.80.30`) like the switches. `OpenSSH.Server` is a Feature on Demand fetched from Windows Update and DC01 has no internet, so NIC2 is first cabled temporarily to ISP-SW `Gi0/3` (NAT node), then moved to ACC-04 `Gi1/0`. Fallback if SSH is rejected: WinRM (on by default in Server 2022) from a PowerShell-capable jump host image, which needs an image rebuild.
- **Watch:** (1) a second NIC on a DC can register its address in AD DNS (TS-011 pattern), so registration is disabled on NIC2 before it is cabled; (2) NIC2 has no default gateway, so a `/32` route to the jump host is needed for return traffic, otherwise replies leave via NIC1 and are dropped; (3) the leftover DHCP default route on NIC2 must be released before the move.
- **Verify:** `ssh` from the jump host to `10.10.80.30` reaches a PowerShell prompt. `HQ-DC01` A record shows only `10.10.70.10`. Default route only via `10.10.70.1`.
- **Result:** SSH from the jump host to `10.10.80.30` works, `MGMT80` address and the single default route via `10.10.70.1` passed (user-confirmed 2026-12-10). The A-record and firewall-filter outputs were not reported separately.
- **Status:** Resolved (user-confirmed).

## TS-015: Step 5a loop fails with `The object name has bad syntax`

- **Phase:** 5 (Step 5a, over SSH on DC01)
- **Symptom:** In the `foreach ($d in $depts)` loop every `New-ADOrganizationalUnit`, `New-ADGroup` and `New-ADUser` fails with `The object name has bad syntax`. `Add-ADGroupMember` then fails with `Cannot find an object with identity: 'u.hr'` (and `u.finance`, `u.it-admin`). The usernames print correctly, so `$d` and `$depts` were set.
- **Likely cause (unconfirmed):** `$corp` was empty in that session. Every path in the loop ends in `,$corp`, so an empty value gives `OU=Users,` and `OU=HR,OU=Users,`, which are not valid DNs. That fits a variable defined in an earlier paste chunk that was not run in the same session (reconnect, or chunk 1 skipped). The follow-on `Add-ADGroupMember` errors are consequences, since the users were never created.
- **Why it was fragile:** my script relied on variables from an earlier chunk, had no existence checks, and so could not be re-run safely (C-06).
- **Fix:** reissued script defines its variables in chunk 1, aborts if they are empty, and skips anything that already exists, so it is safe to run on a half-built state.
- **Verify:** `$corp` prints a DN. Then OUs, six `GG-*` groups, six `u.*` users, `GG-HR` has `u.hr`, `(Get-ADDomain).ComputersContainer` is the Workstations OU.
- **Result:** The corrected script worked. Groups (six `GG-*`, Global), users in their department OUs, `GG-HR` membership and `ComputersContainer` (`OU=Workstations,...`) were confirmed. The OU listing output was garbled in the paste, but the user and container DNs show `Corp`, `Users`, the department OUs and `Workstations` exist. The `Groups` and `Admin` OUs are not directly shown.
- **Status:** Resolved (user-confirmed).

## TS-016: Step 5a test users are created disabled

- **Phase:** 5
- **Symptom:** `Get-ADUser` shows all six `u.*` accounts with `Enabled = False`, although `New-ADUser` was called with `-Enabled $true`.
- **Likely cause (unconfirmed):** the password was rejected by the domain policy (length or complexity). In that case the account is created but cannot be enabled. The `New-ADUser` error text was not reported. Complexity also rejects passwords containing parts of the account or display name (for example `User` or `HR`).
- **Fix:** reset the password with a compliant value and enable the accounts (block in `HQ-DC01-powershell.txt`). If the reset is rejected, the error text is the confirmation and `Get-ADDefaultDomainPasswordPolicy` shows the rule.
- **Verify:** `Get-ADUser` shows `Enabled = True` and `PasswordNeverExpires = True` for all six.
- **Result:** After the reset all six accounts are enabled. The user reports it was only a password problem, which matches the likely cause.
- **Status:** Resolved (user-confirmed).

## TS-017: DC01 can ping `10.10.80.2` after the VLAN 70/80 ACLs

- **Phase:** 7
- **Symptom:** From DC01 over SSH, `ping 10.10.80.2` succeeds, although the VLAN 70 ACL permits only DC01's replies.
- **Likely cause (not yet confirmed by output):** DC01 has a NIC in VLAN 80 (`MGMT80`, `10.10.80.30/24`). `10.10.80.2` is on-link there, so the packet leaves through NIC2 and arrives on `Vlan80`, where `VLAN80-IN` permits ICMP to the VLAN's own addresses. The VLAN 70 ACL never sees it.
- **Check:** `Find-NetRoute -RemoteIPAddress 10.10.80.2` on DC01 should show interface `MGMT80`.
- **Impact:** None for this ping. Side effect of decision 48: same-VLAN traffic is never filtered by SVI ACLs, and the switches' VTY ACLs permit all of VLAN 80, including DC01. Logged as open item 16.
- **Fix:** none. The deny tests were corrected (C-07).
- **Status:** Accepted (expected behavior). The corrected deny checks passed (user-confirmed 2026-12-12).

## TS-018: FortiOS 7.0.9 rejects `config firewall policy6`

- **Phase:** 8 (step 8.4)
- **Symptom:** `config firewall policy6` fails when pasted. The `address6` and `addrgrp6` objects are separate and are still used.
- **Cause:** from FortiOS 6.4 the IPv4 and IPv6 policy tables are merged. IPv6 sources and destinations go in `srcaddr6` and `dstaddr6` of `config firewall policy`.
- **Side effect of the paste:** after the rejected line the following `edit`/`set`/`next` lines ran at top level and fail harmlessly. The policies 10 and 20 and the log settings should be intact, but this is not confirmed from output.
- **Fix:** IPv6 policies re-delivered as IDs 30 and 40 in `config firewall policy`. Verify with `show firewall policy`, `show firewall address6`, `show log setting`, `show log memory setting` and `diagnose sys ha checksum cluster`. If `PING6` is rejected as a service name, use `ALL_ICMP6`.
- **Result:** The IPv6 policies as IDs 30 and 40 were applied and the 8.4 tests passed (user-confirmed 2026-12-13).
- **Status:** Resolved (user-confirmed).

## TS-019: Cores stay unsynchronized after `ntp server 10.255.0.10`

- **Phase:** 8 (step 8.5)
- **Symptom:** After a few minutes `show ntp status` on HQ-CORE-01 says unsynchronized, stratum 16, never updated.
- **Evidence:** The FortiGate is fine (`diagnose sys ntp status`: synchronized, stratum 3 through `pool.ntp.org`). On CORE-01 the association to `10.255.0.10` shows reference clock `58.71.12.13`, stratum 3, `reach 1`, delay 5.063 ms, offset 68580.6 ms (68.6 s), dispersion 453. The path and the server work: the server answered with a sensible reference.
- **Likely cause (unconfirmed):** the clock offset is above the 128 ms step threshold, so NTP keeps the clock unsynchronized through a step-out wait of about 5 minutes of consistent samples before stepping it. `reach 1` means only the first sample had arrived.
- **Fix:** `ntp server 10.255.0.10 iburst` (collects samples faster), then wait about 10 minutes. `ntp master 4` stays on CORE-01 until it synchronizes. If `reach` climbs to 377 and it stays unsynchronized, capture `show ntp associations detail`.
- **Side effect to watch:** access switches follow CORE-01; if one shows unsynchronized meanwhile, it recovers when CORE-01 syncs.
- **Result:** The user reported 8.5 to 8.9 passed on 2026-12-14, which includes the cores synchronizing with `10.255.0.10`. No outputs were reported.
- **Status:** Resolved (user-confirmed).

## TS-020: Console flooded by `VLAN70-IN` denies for DC01 to root servers

- **Phase:** 8
- **Symptom:** `%SEC-6-IPACCESSLOGP: list VLAN70-IN denied udp 10.10.70.10(...) -> 192.112.36.4(53)` repeats on the core console.
- **Cause:** DC01's DNS service resolves through root hints because no forwarders are set yet. The ACL only allows DNS to `1.1.1.1` and `8.8.8.8`, so root-server queries hit `deny ip any any log`. The deny works as designed.
- **Fix:** set the forwarders with `-UseRootHint $false` (step D of 8.5). Quiet the console meanwhile with `logging console warnings` (the buffer still logs informational messages).
- **Verify:** no new `VLAN70-IN` deny lines for port 53 to anything but the forwarders; `show logging | include VLAN70-IN`.
- **Result:** The user reported 8.5 passed (DC01 forwarders with root hints off). The `show logging` output was not reported.
- **Status:** Resolved (user-confirmed).

## TS-021: IPsec tunnel does not negotiate: `no policy configured`

- **Phase:** 9 (step 9.3b)
- **Symptom:** After applying the IKEv2 phase 1/2, tunnel interfaces and routes, HQ-FGT-01 shows nothing in `get vpn ipsec tunnel summary` or `diagnose vpn ike gateway list`. BR-FGT-01 shows `'VPN-HQ' 192.168.122.126:0 selectors(total,up): 1/0 rx 0/0 tx 0/1` and an empty IKE gateway list.
- **Evidence:** BR-FGT-01 `diagnose debug application ike -1`: `ike 0:VPN-HQ:VPN-HQ-v4: IPsec SA connect 8 192.168.122.62->192.168.122.126:0` followed by `ike 0:VPN-HQ: ignoring request to establish IPsec SA, no policy configured`. HQ's IKE debug stayed silent, so no IKE packet ever reached it. The branch WAN address is `192.168.122.62`.
- **Cause:** FortiOS does not initiate a route-based tunnel (auto-negotiate or traffic-triggered) until a firewall policy references the tunnel interface. I had deferred the tunnel policies to 9.3d (C-11).
- **Fix:** objects and policies delivered on both units (HQ 50 and 51, branch 20 and 21), ICMP and admin services only for now. See `HQ-FGT-01.txt` and `BR-FGT-01.txt`, 9.3b FIX.
- **Verify:** `get vpn ipsec tunnel summary` shows selectors 1/1 on both units, `diagnose vpn ike gateway list` shows an established IKE SA, and the tunnel-address pings pass. Run `diagnose debug reset` afterwards.
- **If it recurs:** read the first `ike` debug lines on both units for the real rejection (proposal mismatch, ID/PSK failure, or `peerid` syntax).
- **Result:** after the policies, both units showed `selectors(total,up): 1/1`, an established IKE SA (HQ: `VPN-BRANCH_0`, `192.168.122.126:500 -> 192.168.122.62:500`, `peer-id: BR-FGT-01`, `peer-id-auth: yes`) and an established IPsec SA, with DPD flowing.
- **Status:** Resolved (user-confirmed).

## TS-022: Tunnel established but pings fail; proposal reads `des-sha256`

- **Phase:** 9 (step 9.3b)
- **Symptom:** the user reports the tunnel-address pings do not work. The ping command output was not included.
- **Evidence:** both units: IKE SA and IPsec SA established. HQ `get vpn ipsec tunnel summary`: `'VPN-BRANCH_0' 192.168.122.62:0 selectors 1/1 rx 0/0 tx 0/0`. Branch: `'VPN-HQ' 192.168.122.126:0 selectors 1/1 rx 0/0 tx 0/1`. `diagnose vpn ike gateway list` on both: `proposal: des-sha256`, `peer-id-auth: no` on the branch, `yes` on HQ. DPD and IKE informational messages flow in the debug.
- **Reading:** zero ESP packets means the ping does not enter the tunnel (routing or ping handling), not an IKE problem. The configured proposal was `aes256-sha256`, so `des-sha256` is either a display quirk or a proposal line that did not apply (DES would not be acceptable). Neither is confirmed.
- **Hypotheses (unconfirmed):** the `169.254.255.0/30` connected route is missing or not used for the source-pinned ping; the tunnel interface address did not apply; the proposal line was rejected.
- **Update 2026-12-16 (user outputs):** (1) DES: the proposal options on both units are `des-*` only, so `aes256-sha256` was rejected and `des-sha256` was set by the user (C-12). Live phase 1: `des-sha256`, `dhgrp 14`, IKEv2, `localid`/`peerid` accepted, `net-device disable`. (2) Neither unit has a connected route for `169.254.255.0/30` (`get router info routing-table connected` shows only `10.255.0.0/24` and `192.168.122.0/24` on HQ, `10.20.255.0/30` and `192.168.122.0/24` on the branch). The tunnel interface addresses therefore did not take effect. The ping had no route, used the default route out `port6` and never entered the tunnel, which fits tunnel counters 0/0. (3) The SAs are healthy (`esp=des key=8`, `ah=sha256`, selectors `0.0.0.0/0`). Cause found 2026-12-16: `set ip 169.254.255.2 255.255.255.252` fails on a tunnel interface with `A tunnel IP must have a mask of 255.255.255.255` (C-13). `show system interface VPN-HQ` and `VPN-BRANCH` show no `ip`. Fix: `/32` local address plus `remote-ip` with a `/30` mask; verification pending.
- **Requested:** `show system interface VPN-HQ`, `diagnose netlink interface list VPN-HQ` (branch), `show system interface VPN-BRANCH` (HQ), and re-enter the branch interface block copying any error exactly. Fallback (needs approval): a different tunnel `/30`.
- **Result:** after the `/32` + `remote-ip` fix both units show a connected route over the tunnel, tunnel counters 5/5 and the tunnel-address pings pass (user-confirmed).
- **Status:** Resolved (user-confirmed).

## TS-023: IPv6 ping from the branch to DC01 fails, IPv4 passes

- **Phase:** 9 (step 9.3d-1 verification)
- **Symptom:** from BR-PC-USER, all pings pass except `fd10:10:10:70::10`. BR-PC-ADM (IPv4) passed, the jump host pings to the branch (IPv4 and IPv6) passed, and every deny test passed.
- **Evidence:** the jump host's `ping -6` to the branch passes, so the IPv6 tunnel, the static6 routes, the FortiGate IPv6 policies in that direction and the return path through the HQ cores work. The ping type per host, error text and ACL counters were not reported yet.
- **Likely cause (unconfirmed):** the DC01 end: `VLAN70-IN6` on the active core (CORE-01) missing the `FD10:20:10::/48` permits, or DC01's `LAB Allow ICMPv6 Echo In` rule not including `fd10:20:10::/48`. Other candidates: HQ policy 52 or branch policy 22 (IPv6 AD-SERVICES/PING6) not applied.
- **Checks requested:** `show ipv6 access-list VLAN70-IN6` on both cores (new lines and counters), `show logging | include VLAN70-IN6` on CORE-01 after a retry, the DC01 firewall address filter for `LAB Allow ICMPv6*`, and the same ping from BR-PC-ADM.
- **Cause (user, 2026-12-16):** the IPv6 access list `VLAN70-IN6` was incomplete on HQ-CORE-02: the new branch permits had not all landed there. The IPv4 list and the other paths were fine.
- **Fix:** complete `VLAN70-IN6` on HQ-CORE-02 (re-paste the C1 block). Retest: the IPv6 ping from the branch to DC01 passes.
- **Lesson:** an ACL edit can land on only one core and stay invisible until the other core becomes active. Verify identical ACL line counts on both cores after every edit (Phase 10 check).
- **Status:** Resolved (user-confirmed).

## TS-024: Mapped drives E:, F:, S:, X: fail for u.executive

- **Phase:** 5 (step 5d, department drive maps, decision 52)
- **Symptom:** the mapped network drives E:, F:, S: and X: failed for `u.executive`. (The user's description; command outputs were not recorded.)
- **Cause (two defects):**
  1. A server path typo on the S: drive map: `\\hq-d01\SALES` instead of `\\hq-dc01\SALES`.
  2. The item-level targeting rules (GPP drive maps for F:, S:, E:) were combined with **AND** instead of **OR** across the department security groups. With AND a user must be in both `GG-<DEPT>` and `GG-EXECUTIVE`, which is never true for `u.executive`; the intended logic is `GG-<DEPT>` OR `GG-EXECUTIVE` (read-only by NTFS).
- **Fix:** corrected the S: path to `\\hq-dc01\SALES` and changed the item-level targeting operator from AND to OR across the department security groups.
- **Verify:** `gpupdate /force`, sign in again as `u.executive`: the drives are accessible (user-confirmed).
- **Lesson:** after building a drive-map GPO, check each map's UNC path and each item-level targeting operator in GPMC, then confirm with `gpresult` and a real sign-in as every role. Single-group users (HR, Finance) are unaffected by the operator, which is probably why only the multi-group Executive maps showed it (inference).
- **Status:** Resolved (user-confirmed).

## TS-025: `dcdiag /q` on DC01 prints event-log records after unplanned shutdowns

- **Phase:** 10 (step 10.4 evidence, `10.4-dc01-dcdiag.png`)
- **Symptom:** `dcdiag /q` shows messy records. The user reports they relate to unplanned shutdowns; everything else in 10.4 was good. The output was not pasted.
- **Likely cause (unconfirmed):** the event-log tests (`SystemLog`, `DFSREvent`) report recent errors and warnings (about the last 24 hours, as already seen in TS-011). Stopping or suspending the node in GNS3 powers the guest off uncleanly, which produces unexpected-shutdown records and follow-on service events. This is a lab artifact, not an AD functional fault (the other 10.4 checks passed).
- **Checks requested (non-blocking):** on DC01, `Get-WinEvent -FilterHashtable @{LogName='System';Level=1,2,3;StartTime=(Get-Date).AddHours(-24)} | Group-Object ProviderName,Id | Sort-Object Count -Descending | Select-Object -First 10 Count,Name` to see which providers and IDs they are; `dcdiag /q /skip:SystemLog /skip:DFSREvent` to confirm the functional tests are clean; and a re-run of plain `dcdiag /q` after 24 hours without an unplanned shutdown for a clean screenshot.
- **Lesson:** stop DC01 gracefully (`Stop-Computer` inside the guest) before stopping or suspending the GNS3 node. Keep both screenshots in the docs, with the explanation, rather than hiding the noisy one.
- **Documentation decision (user, 2026-12-18):** `10.4-dc01-dcdiag.png` uses only the `dcdiag /q /skip:SystemLog /skip:DFSREvent` run. The caption must say which tests were skipped and why (event-log tests report records from unplanned lab shutdowns).
- **Status:** Accepted (lab artifact).

## TS-026: Jump host cannot ping or SSH `10.10.80.2` while `.1` and `.3` work

- **Phase:** 10 (step 10.5 A, found by the user)
- **Symptom:** from the HQ jump host, `ssh netadmin@10.10.80.2` fails and `ping 10.10.80.2` fails, but `10.10.80.1` (HSRP VIP) and `10.10.80.3` (CORE-02) answer.
- **Hypothesis (unconfirmed):** CORE-02 is the HSRP-active core for VLAN 60 and routes the jump host's traffic. `.1` and `.3` belong to CORE-02 and are delivered locally (only `VLAN60-IN` applies). `.2` belongs to CORE-01: CORE-02 forwards onto VLAN 80 and the packet enters CORE-01 through `Vlan80`, where the default-deny `VLAN80-IN` (decision 58) has no permit for the jump host to the core's own SVI address. The access switches work because they are L2 hosts with no SVI ACL in the path. If confirmed, this is a design flaw in decision 58 (management reachability of a core SVI depends on which core is active for VLAN 60) and 10.2 passing would mean the roles were flipped at that time.
- **Checks:** `show standby brief | include Vl60|Vl80` and `ping 10.10.80.2` on CORE-02; `show ip interface brief | include Vlan80` on CORE-01; the `deny` counter and log of `VLAN80-IN` on CORE-01 after the jump-host ping (`denied icmp 10.10.60.10 -> 10.10.80.2` confirms it). Also rule out a suspended CORE-01 node (TS-006).
- **Conditional fix:** add jump-host permits to the two cores' VLAN 80 addresses (ICMP echo, TCP 22, UDP 161; IPv4 and IPv6) to `VLAN80-IN`/`VLAN80-IN6` on both cores, before the final deny.
- **Phase 10 rule:** run each management-reachability test with each core active for VLAN 60 (6.3).
- **Result (user, 2026-12-18):** confirmed as an ACL gap in `VLAN80-IN` on CORE-01. The conditional fix (jump-host permits to `10.10.80.2`/`.3`, IPv4 and IPv6, both cores) resolved it (C-15).
- **Status:** Resolved (user-confirmed).

## TS-027: Branch phase 1 does not check the HQ peer ID

- **Phase:** 10 (10.8 reconciliation)
- **Symptom:** `BR-FGT-01` `VPN-HQ` shows `set peertype any` and no `peerid`. The record and decision 74 say `peertype one`, `peerid "HQ-CLUSTER"`.
- **Evidence:** `show vpn ipsec phase1-interface` export. The TS-022 debug already showed `peer-id-auth: no` on the branch and `yes` on HQ.
- **Cause (likely, not confirmed):** the documented fallback was applied during 9.3b and never recorded.
- **Impact:** the branch accepts any IKE ID from the peer. It still needs the PSK and only dials `192.168.122.126`.
- **Fix (needs approval, from the BR console):** set `peertype one` and `peerid "HQ-CLUSTER"`. Rollback: `set peertype any`.
- **Verify:** tunnel renegotiates, selectors 2/2, IPv4 and IPv6 pings pass.
- **Status:** Accepted. The user reports `peertype one` returns a parse error on the branch, so `peertype any` stays (error text not captured). Remaining controls: PSK, fixed remote gateway, and HQ still checks the branch ID.

## TS-028: HQ-FGT-02 `port1` still allows HTTPS

- **Phase:** 10 (10.8)
- **Symptom:** export shows `allowaccess ping https ssh` (IPv4 and IPv6). Decision 69 removed `https`. FGT-01 is correct.
- **Cause:** the per-unit 8.9 block was not applied on FGT-02 (`port1` does not sync). It was recorded as verified on a general pass, without this unit's output.
- **Impact:** limited. Admin trusted hosts restrict logins to the jump host, but the service is still enabled.
- **Fix:** on FGT-02, set `allowaccess ping ssh` on `port1`, IPv4 and IPv6.
- **Verify:** `show system interface port1` on FGT-02.
- **Lesson:** verify unsynced settings on each HA member separately.
- **Status:** Resolved (2026-12-22, `show system interface port1` on FGT-02 shows `ping ssh` for IPv4 and IPv6).

## TS-029: Default Domain Policy changed without a record

- **Phase:** 10 (10.8)
- **Evidence:** `Get-GPO -All`: Default Domain Policy `ModificationTime 12/19/2026 3:55:20 PM`; User-DriveMaps `12/19/2026 4:19:08 PM`.
- **Cause:** unknown. The export lists GPOs, not their settings.
- **Next:** `Get-GPOReport` for both.
- **Status:** Accepted. GPO report: account and Kerberos settings look like defaults; the one added setting is `Always wait for the network at computer startup and logon = Enabled`. Likely added on 12-19 while working on drive maps (unconfirmed).

## TS-030: `iburst` missing from the core NTP lines

- **Phase:** 10 (10.8)
- **Evidence:** HQ-CORE-01, HQ-CORE-02 and BR-CORE-01 show `ntp server <address>` without `iburst`; the records include it.
- **Cause:** unknown (not saved before a reload, or not shown by this image).
- **Impact:** only slower first synchronisation.
- **Status:** Accepted (minor). The sanitized configs show the export.

## TS-031: `X:` drive map targets too many departments

- **Phase:** 10 (10.8)
- **Evidence:** `Get-GPOReport User-DriveMaps`: `X:` targets `GG-EXECUTIVE` OR `GG-FINANCE` OR `GG-ENGINEERING` OR `GG-SALES`. Decision 52 gives `X:` to Executive only. Item last changed 2026-12-19.
- **Cause (likely):** the OR items were added to `X:` while fixing TS-024.
- **Impact:** those users get an `X:` drive they cannot open. No data exposure: NTFS on `EXECUTIVE` grants only `DL-Share-EXECUTIVE-RW` (`GG-EXECUTIVE`); the RO group is empty.
- **Fix:** remove the three extra targeting items.
- **Verify:** `u.finance` sees `F:` only; `u.executive` still sees `X:`, `F:`, `S:`, `E:`.
- **Status:** Resolved (2026-12-22, user reports the drive maps corrected; no `net use` output or new GPO report).

## TS-032: `I:` drive map targets a group name that does not match

- **Phase:** 10 (10.8)
- **Evidence:** `I:` targets `IT-ADMIN`. The role group is `GG-IT-ADMIN`. The item was last changed 2026-12-10, and no `u.it-admin` capture is in the 10.4 evidence.
- **Impact:** `u.it-admin` is expected not to get `I:` (not tested).
- **Fix:** select `GG-IT-ADMIN` with the browse button.
- **Verify:** sign in as `u.it-admin`; `net use` shows `I:`.
- **Status:** Resolved (2026-12-22, user reports the drive maps corrected; no `net use` output or new GPO report).

## TS-033: DC01 time source is the local clock

- **Phase:** 10 (10.8)
- **Evidence:** `w32tm /query /status`: `Source: Local CMOS Clock`, `ReferenceId LOCL`. The configuration does name `10.255.0.10`. Decision 68 and the closure of TS-012 expect the FortiGate.
- **Cause (hypotheses):** the peer has no `0x8` client-mode flag; or the FortiGate did not answer when the service last tried.
- **Next:** stripchart to `10.255.0.10`, then set the peer with `,0x8` and resync.
- **Verify:** `Source: 10.255.0.10`.
- **Status:** Resolved (2026-12-22). After setting the peer to `10.255.0.10,0x8` and resyncing: `Source: 10.255.0.10,0x8`, stratum 2, last sync 10:15:37. The missing client-mode flag is the likely cause, not proven.

## Corrections to earlier guidance

- **C-01:** I predicted the VLAN 10 virtual link-local would be `FE80::205:73FF:FEA0:3F2`. The image produced `FE80::5:73FF:FEA0:3F2` (no U/L bit flip). The pattern `FE80::5:73FF:FEA0:<group in hex>` was used from then on and confirmed on VLANs 900, 80 and 60.
- **C-02:** `the lab records` briefly said the jump host ended up with `accept_ra = 0`. The actual output was `accept_ra = 1` with no default route. The note was corrected.
- **C-03:** I had you make runtime-only changes on the jump host (`sysctl`, `ip` commands, `~/.ssh/config`) without warning that GNS3 Docker nodes do not keep them across a container rebuild. I should have said so, and it may have contributed to TS-004 and TS-007.
- **C-04:** I handed you multi-line PowerShell for DC01 without asking whether its console accepts paste. It does not (TS-014). I should have asked at the start of Phase 5.
- **C-05:** You asked to manage DC01 through the management VLAN like the switches. I read it as "jump host in VLAN 80" and said a second DC01 NIC would "only add multi-homing problems". That was overstated: a dedicated management NIC is a normal server design, and the costs (DNS registration, return routing) are manageable. Decision 48 was revised.
- **C-06:** The Step 5a script depended on `$corp` and `$pw` surviving from an earlier paste chunk and created objects without checking whether they existed. A split or partial run therefore failed and could not simply be repeated (TS-015). The reissued script is self-contained per chunk and idempotent.
- **C-07:** My VLAN 70 smoke test told you that `ping 10.10.80.2` from DC01 must fail. I forgot that decision 48 put DC01 in VLAN 80, so that destination is on-link via the `MGMT80` NIC and never touches the VLAN 70 ACL. The test was invalid (TS-017). The deny tests now use destinations routed out of NIC1.
- **C-08:** I gave you `config firewall policy6`, which FortiOS 7.0.9 does not have (IPv4 and IPv6 policies share one table since 6.4). I marked the log settings as unverified but called the rest "standard". It was not, and the platform was known to be 7.0.9. The IPv6 policies are now entries 30 and 40 of `config firewall policy`.

- **C-09:** In the Phase 9 kick-off I wrote that today was 2026-12-15 with 13 days left on the HQ FortiGate trial. The date is 2026-12-16, so 12 days remain (trial ends 2026-12-28). The targets stay: Phase 9 by about 12-21, Phase 10 by about 12-26, which leaves a 2-day buffer.
- **C-10:** In port map v2.0 I reserved BR-CORE-01's VLAN 180 address as `10.20.80.2` / `fd10:20:10:80::2` while pointing BR-ACC-01's default gateway at `.1`. With no HSRP at the branch the SVI is the gateway, so BR-CORE-01's management address is `10.20.80.1` / `fd10:20:10:80::1`. Caught before any configuration was delivered; the table is corrected.
- **C-11:** In 9.3b I told you the tunnel policies could wait for 9.3d because they were not testable without the HQ core ACL changes. That was wrong: FortiOS refuses to initiate a route-based tunnel until a policy references the tunnel interface, so the branch logged `no policy configured` and nothing negotiated (TS-021). The policies are now delivered in their final form with ICMP/admin services, and the AD service list follows in 9.3d.
- **C-12:** I gave `aes256-sha256` for both IKE phases without checking which proposals the image offers. This FortiGate trial build lists only `des-*` proposals, so the lines were rejected and you set `des-sha256`. Likely cause: the evaluation license restricts IPsec crypto (unconfirmed). DES is broken, so it is recorded as an accepted lab limitation.
- **C-13:** I first planned a `/32` tunnel IP with a `remote-ip`, then changed it to a `/30` without `remote-ip` without checking. FortiOS rejects it (`A tunnel IP must have a mask of 255.255.255.255`). The error scrolled past in the paste, so neither tunnel interface had an address and the pings had no route (TS-022). Corrected to `/32` + `remote-ip`.
- **C-14:** I stamped the Phase 9 work 2026-12-16 and counted the HQ FortiGate trial from that date. The current date is 2026-12-18, so the HQ trial (ends 2026-12-28) has 10 days left, not 12. Earlier stamps may be a day or two stale if the work spanned days; the dates on the device configs are informational. New entries use the real date.
- **C-14:** At the start of Phase 9 I said today was 2026-12-15, and C-09 "corrected" it to 2026-12-16. Both were wrong: the system clock (container and session date) says 2026-12-18 on the day Phase 9 closed. C-09 is superseded. The HQ FortiGate trial (ends 2026-12-28) has 10 days left on 2026-12-18, not 12 or 13. Dates stamped 2026-12-16 on earlier Phase 9 entries come from that assumption and may be off; the results are unaffected. From now on dates come from the system clock. **Update 2026-12-21:** the session spans several days (the clock read 2026-12-18 at the end of Phase 9 and 2026-12-21 at the Phase 10 handoff), so Phase 10 entries stamped 2026-12-18 may have happened on 12-19 to 12-21; the HQ trial has 7 days left on 2026-12-21.
- **C-15:** In decision 58 I made `VLAN80-IN` a default-deny list with replies only to the jump host, and never added a permit for the jump host to the cores' own VLAN 80 addresses. The jump host's traffic is routed by the VLAN 60 active core (CORE-02), so reaching CORE-01's SVI means entering CORE-01 through `Vlan80`, where it hit the final deny (TS-026). Management reachability of one core depended on which core was active, and I did not test it with the other role. Fixed with jump-host permits to `10.10.80.2` and `.3` (ICMP, SSH 22, SNMP 161, IPv4 and IPv6) on both cores.
- **C-16:** For 10.8 I gave `show firewall address | grep -f -e ...`. FortiOS 7.0.9 `grep` has no `-e`, so no address objects were captured from either unit. I had flagged it unverified, but should have had you test `grep -?` or use the plain `show`.
- **C-17:** I recorded the branch trial as ending about 12-31. `get system status` shows `Fri Jan 1 02:26:18 2027` (branch local time).
- **C-18:** I marked DC01 time sync, the department drive maps and the HQ-FGT-02 hardening as verified on general pass reports without asking for output. The exports contradict all three (TS-033, TS-032, TS-028).

## Platform notes (GNS3 / image behavior worth remembering)

| Platform | Behavior | Where it bit us |
|---|---|---|
| IOSvL2 15.2 | SSH offers SHA-1 key exchange and `ssh-rsa` only | TS-005 |
| GNS3 nodes | A suspended node looks like a partial network fault (some paths work, some do not). Check node state first | TS-006 |
| IOSvL2 15.2 | HSRP IPv6 works. The global virtual address does not answer (accepted as an image or HSRP limitation) | TS-003 |
| IOSvL2 15.2 | Virtual link-local is `FE80::5:73FF:FEA0:<group hex>` (no U/L flip) | C-01 |
| Ubuntu Docker node | `autoconf 0` in the GNS3 interface stanza was not honored. RA-based default route unreliable | TS-004, TS-007 |
| GNS3 Docker node | Only `/etc/network` and template-listed directories survive a container rebuild. Everything else is rebuilt from the image | TS-008 |
| VPCS | IP settings are lost on reload unless saved with `save` | precaution |
| QEMU VM, VNC console | No clipboard paste into the guest | TS-014 |
| Windows 10 client | SLAAC address uses a random interface ID (not EUI-64) and is registered in DNS. Not a fault | decision 50 |
| FortiOS 7.0.9 | Tunnel interface IP must be a /32; the peer goes in `remote-ip` | C-13, TS-022 |
| FortiGate 7.0.9 trial image | IPsec proposals offered: `des-*` only (no AES). Route-based tunnel needs a firewall policy referencing the tunnel interface before it will negotiate | C-12, TS-021 |
| FortiOS 7.0.9 | IPv6 policies live in `config firewall policy` (`srcaddr6`/`dstaddr6`); there is no `firewall policy6`. `address6` and `addrgrp6` still exist | TS-018 |
| FortiGate 7.0.9 eval | In-band mgmt with a `/16` route via `port2` would return replies asymmetrically, so `port1` is configured with HA mgmt in Phase 8 | design decision, not a fault |

## Entry template

```
## TS-0NN: <short title>
- **Phase:**
- **Symptom:**
- **Evidence:** (commands and key output)
- **Cause:**
- **Fix:**
- **Verify:**
- **Status:** Open / Resolved / Accepted
```
