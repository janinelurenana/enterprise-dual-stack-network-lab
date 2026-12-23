# Addressing and port maps

## 3. VLANs and Addressing

| VLAN | Name | IPv4 | Gateway (HSRP VIP) | IPv6 | HSRP active |
|----|--------|------|--------------------|------|-------------|
| 10 | HR | 10.10.10.0/24 | .1 | fd10:10:10:10::/64 (::1) | CORE-01 |
| 20 | FINANCE | 10.10.20.0/24 | .1 | fd10:10:10:20::/64 (::1) | CORE-02 |
| 30 | SALES | 10.10.30.0/24 | .1 | fd10:10:10:30::/64 (::1) | CORE-01 |
| 40 | ENGINEERING | 10.10.40.0/24 | .1 | fd10:10:10:40::/64 (::1) | CORE-02 |
| 50 | EXECUTIVE | 10.10.50.0/24 | .1 | fd10:10:10:50::/64 (::1) | CORE-01 |
| 60 | IT-ADMIN | 10.10.60.0/24 | .1 | fd10:10:10:60::/64 (::1) | CORE-02 |
| 70 | SERVER | 10.10.70.0/24 | .1 | fd10:10:10:70::/64 (::1) | CORE-01 |
| 80 | MGMT | 10.10.80.0/24 | .1 | fd10:10:10:80::/64 (::1) | CORE-02 |
| 900 | TRANSIT | 10.255.0.0/24 | .1 | fd10:10:10:ff::/64 (::1) | CORE-01 |

Convention: CORE-01 SVI = `.2` / `::2`, CORE-02 SVI = `.3` / `::3`, VIP = `.1` / `::1`.

**VLAN 999 BLACKHOLE** (added in Phase 6): parking VLAN for shut-down unused ports. No SVI, never on a trunk.

**Branch addressing (decision 70; configured and verified in Phase 9):**

| VLAN | Name | IPv4 | Gateway | IPv6 |
|------|------|------|---------|------|
| 110 | BR-USERS | 10.20.10.0/24 | .1 (BR-CORE-01 SVI) | fd10:20:10:10::/64 (::1, SLAAC) |
| 180 | BR-MGMT | 10.20.80.0/24 | .1 (BR-CORE-01 SVI) | fd10:20:10:80::/64 (::1) |
| 910 | BR-TRANSIT | 10.20.255.0/30 | BR-CORE-01 `.1`, BR-FGT-01 `port2` `.2` | fd10:20:10:ff::/64 |

**Reserved, not yet in use:**
- Branch: `10.20.0.0/16`, `fd10:20:10::/48` (allocated in the table above)
- VPN tunnel interfaces: `169.254.255.0/30`, `fd10:ff::/64`
- WAN: NAT node subnet `192.168.122.0/24` (verified 2026-12-13). The HQ cluster `port6` holds `192.168.122.126/24` from DHCP (may change after a lease change; Phase 9 decides whether to pin it). The Phase 9 branch FortiGate also gets a WAN address from the same NAT node.



## 4. Management and Host Reservations

| Device | IPv4 | IPv6 | Notes |
|------|------|------|---------|
| HQ-CORE-01 | 10.10.80.2 | fd10:10:10:80::2 | VLAN 80 SVI |
| HQ-CORE-02 | 10.10.80.3 | fd10:10:10:80::3 | VLAN 80 SVI |
| HQ-ACC-01 | 10.10.80.11 | fd10:10:10:80::11 | |
| HQ-ACC-02 | 10.10.80.12 | fd10:10:10:80::12 | |
| HQ-ACC-03 | 10.10.80.13 | fd10:10:10:80::13 | |
| HQ-ACC-04 | 10.10.80.14 | fd10:10:10:80::14 | |
| HQ-FGT-01 (`port1`) | 10.10.80.21 | fd10:10:10:80::21 | Member mgmt IP, not cluster IP. Applied and verified in Phase 8 (SSH only, admin trusted host = jump host) |
| HQ-FGT-02 (`port1`) | 10.10.80.22 | fd10:10:10:80::22 | Member mgmt IP, not cluster IP. Applied and verified in Phase 8 |
| HQ-PC-ADM (jump host) | 10.10.60.10 | fd10:10:10:60::10 | Ubuntu Docker, VLAN 60 |
| HQ-DC01 | 10.10.70.10 | fd10:10:10:70::10 | VLAN 70 |
| HQ-PC-WIN01 | DHCP (VLAN 10, `.100`-`.200`) | SLAAC | Domain-join client, never static |
| HQ-DC01 (NIC2 `MGMT80`) | 10.10.80.30 | fd10:10:10:80::30 | VLAN 80, verified (decision 48). No gateway, `/32` route to the jump host |
| FGT cluster transit IP (`port2`) | 10.255.0.10 | fd10:10:10:ff::10 | Cores default-route to this. Also the NTP server for the cores and DC01 |
| FGT cluster WAN (`port6`) | 192.168.122.126/24 (DHCP) | none | NAT node subnet, no IPv6 upstream |



## 5. Port Map v1.4 (LOCKED)

v1.3 (2026-12-10): ACC-04 `Gi0/3` assigned to HQ-PC-WIN01 (VLAN 10).
v1.4 (2026-12-10): ACC-04 `Gi1/0` assigned to HQ-DC01 NIC2 `MGMT80` (VLAN 80, decision 48). No other change from v1.2.

Never change an assignment without updating this table.

**Core to core**

| Device A | Int A | Device B | Int B | Purpose |
|------|------|------|---------|---|
| HQ-CORE-01 | Gi0/0 | HQ-CORE-02 | Gi0/0 | Po1 member |
| HQ-CORE-01 | Gi0/1 | HQ-CORE-02 | Gi0/1 | Po1 member |

**Core to access** (access `Gi0/0` to CORE-01, `Gi0/1` to CORE-02)

| Device A | Int A | Device B | Int B |
|------|------|------|---------|
| HQ-CORE-01 | Gi0/2 | HQ-ACC-01 | Gi0/0 |
| HQ-CORE-01 | Gi0/3 | HQ-ACC-02 | Gi0/0 |
| HQ-CORE-01 | Gi1/0 | HQ-ACC-03 | Gi0/0 |
| HQ-CORE-01 | Gi1/1 | HQ-ACC-04 | Gi0/0 |
| HQ-CORE-02 | Gi0/2 | HQ-ACC-01 | Gi0/1 |
| HQ-CORE-02 | Gi0/3 | HQ-ACC-02 | Gi0/1 |
| HQ-CORE-02 | Gi1/0 | HQ-ACC-03 | Gi0/1 |
| HQ-CORE-02 | Gi1/1 | HQ-ACC-04 | Gi0/1 |

**Core to FortiGate**

| Device A | Int A | Device B | Int B | Purpose |
|------|------|------|---------|-----|
| HQ-CORE-01 | Gi1/2 | HQ-FGT-01 | port2 | Transit (access VLAN 900) |
| HQ-CORE-02 | Gi1/2 | HQ-FGT-02 | port2 | Transit (access VLAN 900) |
| HQ-CORE-01 | Gi1/3 | HQ-FGT-01 | port1 | HA mgmt (access VLAN 80) |
| HQ-CORE-02 | Gi1/3 | HQ-FGT-02 | port1 | HA mgmt (access VLAN 80) |

**FortiGate HA and WAN**

| Device A | Int A | Device B | Int B | Purpose |
|----------|------|------|------|---------|
| HQ-FGT-01 | port4 | HQ-FGT-02 | port4 | HA heartbeat 1 |
| HQ-FGT-01 | port5 | HQ-FGT-02 | port5 | HA heartbeat 2 |
| HQ-FGT-01 | port6 | ISP-SW | Gi0/0 | WAN |
| HQ-FGT-02 | port6 | ISP-SW | Gi0/1 | WAN |
| ISP-SW | Gi0/2 | NAT node | nat0 | Internet |

**Endpoints**

| Device A | Int A | Device B | Int B | VLAN |
|----------|------|------|------|---------|
| HQ-ACC-01 | Gi0/2 | HQ-PC-HR (VPCS) | e0 | 10 |
| HQ-ACC-01 | Gi0/3 | HQ-PC-FIN (VPCS) | e0 | 20 |
| HQ-ACC-02 | Gi0/2 | HQ-PC-SAL (VPCS) | e0 | 30 |
| HQ-ACC-02 | Gi0/3 | HQ-PC-ENG (VPCS) | e0 | 40 |
| HQ-ACC-03 | Gi0/2 | HQ-PC-EXE (VPCS) | e0 | 50 |
| HQ-ACC-03 | Gi0/3 | HQ-PC-ADM (Ubuntu) | eth0 | 60 |
| HQ-ACC-04 | Gi0/2 | HQ-DC01 | NIC1 | 70 |
| HQ-ACC-04 | Gi0/3 | HQ-PC-WIN01 (Windows 10 Ent. eval VM) | NIC1 | 10 |
| HQ-ACC-04 | Gi1/0 | HQ-DC01 | NIC2 (`MGMT80`) | 80 |

**Unused / reserved:** cores `Gi2/0`-`Gi3/3`; access `Gi1/0`+ (except ACC-04 `Gi1/0`); FortiGate `port3`, `port7`-`port10`; ISP-SW needs no config (all ports VLAN 1).

**Notes:** DC01 NIC1 is on HQ-ACC-04 `Gi0/2` and NIC2 on `Gi1/0`. DC01 NIC2 was on ISP-SW `Gi0/3` only for the OpenSSH install, so ISP-SW `Gi0/3` is free and is the planned attachment for the Phase 9 branch FortiGate. The FortiGate nodes were replaced on 2026-12-13 with fresh template nodes cabled identically (the old nodes, renamed `-OLD`, should be deleted). Branch cabling does not exist yet: port map v2.0 (kept separate from the locked v1.4) is issued after the branch switches exist and their `show interfaces status` has been reviewed.



## Branch port map v2.0

| Device A | Int A | Device B | Int B | Purpose |
|---|---|---|---|---|
| BR-CORE-01 | Gi0/0 | BR-ACC-01 | Gi0/0 | Trunk, VLANs 110 and 180 |
| BR-CORE-01 | Gi0/1 | BR-FGT-01 | port2 | Transit, VLAN 910 |
| BR-ACC-01 | Gi0/1 | BR-PC-USER | e0 | VLAN 110 |
| BR-ACC-01 | Gi0/2 | BR-PC-ADM | e0 | VLAN 180 |
| BR-FGT-01 | port6 | ISP-SW | Gi0/3 | WAN (DHCP) |

## Branch management addresses

| Device | IPv4 | IPv6 |
|---|---|---|
| BR-CORE-01 (VLAN 180) | 10.20.80.1 | fd10:20:10:80::1 |
| BR-ACC-01 | 10.20.80.11 | fd10:20:10:80::11 |
| BR-PC-ADM | 10.20.80.10 | fd10:20:10:80::10 |
| BR-FGT-01 (port2) | 10.20.255.2 | fd10:20:10:ff::2 |
