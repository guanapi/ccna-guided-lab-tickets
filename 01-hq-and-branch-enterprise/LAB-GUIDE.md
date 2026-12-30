# Enterprise HQ & Branch Network Lab — Guided Challenge (Cisco Packet Tracer)

**Level:** Beginner to CCNA Associate  
**Tools Required:** Cisco Packet Tracer (version 8.x or newer recommended)  
**Format:** Progressive Ticket-Based Lab (no copy-paste configs provided — designed for active learning)

---

## Objective

Build a small enterprise network from scratch, starting with a basic two-subnet LAN and scaling step by step into a routed, segmented, and hardened **HQ + Branch** topology. You will configure VLANs, Router-on-a-Stick, DHCP, NAT/PAT, OSPFv2, a dedicated Management VLAN, SSHv2, Port Security, and ACLs.

---

## Equipment List

| Quantity | Device Type | Recommended Model | Names |
| :---: | :--- | :--- | :--- |
| 3 | Router | `2911` | `R1` (HQ), `R2` (Branch), `ISP` |
| 3 | Switch (Layer 2) | `2960` | `SW1`, `SW2` (HQ), `SW3` (Branch) |
| 6 | PC | `PC-PT` | `PC1`, `PC2`, `PC3`, `PC4`, `PC5`, `ADMIN-PC` |
| 1 | Laptop (Testing only) | `Laptop-PT` | `ROGUE` (do not connect until Level 5) |

---

## Final Addressing & VLAN Plan

Use this table as your reference while completing the tickets below.

| Device | Interface | Role / VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ISP** | `Gi0/0` | WAN Link (to `R1`) | `200.10.10.2` | `255.255.255.252` (`/30`) | N/A |
| **ISP** | `Loopback0` | Simulated Internet / DNS | `8.8.8.8` | `255.255.255.255` (`/32`) | N/A |
| **R1** | `Gi0/1` | WAN Link (`ip nat outside`) | `200.10.10.1` | `255.255.255.252` (`/30`) | Static default to `200.10.10.2` |
| **R1** | `Gi0/0.10` | VLAN 10 — Sales | `192.168.10.1` | `255.255.255.0` (`/24`) | N/A |
| **R1** | `Gi0/0.20` | VLAN 20 — Support | `192.168.20.1` | `255.255.255.0` (`/24`) | N/A |
| **R1** | `Gi0/0.40` | VLAN 40 — Management | `192.168.40.1` | `255.255.255.0` (`/24`) | N/A |
| **R1** | `Gi0/2` | HQ–Branch Link | `10.0.12.1` | `255.255.255.252` (`/30`) | N/A |
| **R2** | `Gi0/0` | HQ–Branch Link | `10.0.12.2` | `255.255.255.252` (`/30`) | Learned via OSPF |
| **R2** | `Gi0/1` | Branch LAN Gateway | `192.168.30.1` | `255.255.255.0` (`/24`) | N/A |
| **SW1** | `SVI Vlan40` | HQ Switch Management | `192.168.40.2` | `255.255.255.0` (`/24`) | `192.168.40.1` |
| **SW2** | `SVI Vlan40` | HQ Switch Management | `192.168.40.3` | `255.255.255.0` (`/24`) | `192.168.40.1` |
| **SW3** | `SVI Vlan1` (or `Vlan30`) | Branch Switch Management | `192.168.30.2` | `255.255.255.0` (`/24`) | `192.168.30.1` |
| **PC1 / PC4** | `Fa0` | VLAN 10 — Sales | DHCP (`.11+`) | `255.255.255.0` (`/24`) | `192.168.10.1` |
| **PC2 / PC3** | `Fa0` | VLAN 20 — Support | DHCP (`.11+`) | `255.255.255.0` (`/24`) | `192.168.20.1` |
| **ADMIN-PC** | `Fa0` | VLAN 40 — Admin Workstation | `192.168.40.10` | `255.255.255.0` (`/24`) | `192.168.40.1` |
| **PC5** | `Fa0` | Branch Office PC | `192.168.30.10` | `255.255.255.0` (`/24`) | `192.168.30.1` |

---

## Ticket 1 — Baseline Connectivity (Layer 1–3 Basics)

**Goal:** Build a minimal working LAN with two subnets connected through `R1`.

- [ ] Place `R1`, `SW1`, `SW2`, `PC1`, and `PC2` in the workspace and wire them with the appropriate cables.
- [ ] Configure basic device settings (hostname and disable DNS lookup for mistyped commands).
- [ ] Assign temporary static IP addresses to `PC1` (`192.168.10.10/24`) and `PC2` (`192.168.20.10/24`) with their respective gateways.
- [ ] Configure two physical interfaces on `R1` (one for `192.168.10.1/24` and one for `192.168.20.1/24`) and bring them up.
- [ ] **Verification:** Check that `R1` shows both subnets as directly connected (`C`) and confirm successful `ping` between `PC1` and `PC2`.

---

## Ticket 2 — VLANs, 802.1Q Trunks & Router-on-a-Stick

**Goal:** Segment users into logical VLANs across both HQ switches and route between them using a single physical uplink to `R1`.

- [ ] Add `PC3` and `PC4` to the HQ topology so each switch has one Sales PC (`VLAN 10`) and one Support PC (`VLAN 20`).
- [ ] Connect `SW1` and `SW2` with a trunk link (use the correct cable type for switch-to-switch connections).
- [ ] Remove the old physical interface IP addresses on `R1` and migrate the gateways to **subinterfaces** (`Gi0/0.10` and `Gi0/0.20`) using IEEE 802.1Q encapsulation.
- [ ] Create `VLAN 10 (Sales)` and `VLAN 20 (Support)` on both `SW1` and `SW2`.
- [ ] Configure all PC-facing ports as **Access** ports in their corresponding VLANs (`PC1`/`PC4` in `VLAN 10`, `PC2`/`PC3` in `VLAN 20`).
- [ ] Configure all switch-to-switch and switch-to-router uplinks as **802.1Q Trunk** ports, explicitly allowing the required VLANs.
- [ ] **Verification:** Confirm active VLANs and trunk forwarding status on both switches, and verify full ping connectivity across all four HQ PCs.

---

## Ticket 3 — DHCP Server & Internet Access (NAT/PAT)

**Goal:** Automate IP assignment for HQ PCs and simulate internet access through an `ISP` router using NAT Overload (PAT).

- [ ] Add the `ISP` router and connect `ISP (Gi0/0)` to `R1 (Gi0/1)`.
- [ ] Configure the `/30` WAN link on both routers and create a `Loopback0` interface (`8.8.8.8/32`) on `ISP` to simulate the internet.
  - *Rule:* Do **not** add any return routes on `ISP` toward internal RFC 1918 networks (`192.168.0.0/16`).
- [ ] Configure a default static route on `R1` pointing to `ISP` (`200.10.10.2`).
- [ ] On `R1`, exclude `.0` through `.10` on both `192.168.10.0/24` and `192.168.20.0/24`.
- [ ] Create two DHCP pools (`VLAN10_POOL` and `VLAN20_POOL`) with network, default router, and DNS server (`8.8.8.8`).
- [ ] Switch `PC1`–`PC4` from static addressing to **DHCP** and verify they receive `.11+`.
- [ ] Configure **NAT Overload (PAT)** on `R1`:
  - Mark internal (`nat inside`) and external (`nat outside`) interfaces.
  - Create a standard ACL (`NAT_POOL`) permitting internal subnets.
  - Bind the ACL to the WAN interface using `overload`.
- [ ] **Verification:** Ping `8.8.8.8` from both VLAN 10 and VLAN 20, then inspect DHCP bindings and live NAT translation tables on `R1`.

---

## Ticket 4 — Branch Office, OSPFv2, Management VLAN & SSHv2

**Goal:** Expand the network with a remote branch office, enable dynamic routing, isolate switch management, and secure remote CLI access.

### Part A: Branch Office & OSPF
- [ ] Add `R2`, `SW3`, and `PC5`. Connect `R1 (Gi0/2)` ↔ `R2 (Gi0/0)` (`10.0.12.0/30`), `R2 (Gi0/1)` ↔ `SW3 (Gi0/1)`, and `SW3 (Fa0/1)` ↔ `PC5`.
- [ ] Configure basic settings on `R2` and `SW3`, assign IP addresses, and set a static IP on `PC5` (`192.168.30.10/24`).
- [ ] Enable **OSPFv2 (Process 1, Area 0)** on `R1` and `R2`:
  - Set manual Router-IDs (`R1: 1.1.1.1`, `R2: 2.2.2.2`).
  - Advertise all internal LANs and the `10.0.12.0/30` transit link (do **not** advertise the ISP link).
  - Mark all LAN interfaces/subinterfaces as **passive**.
  - Propagate the default route from `R1` to `R2`.
- [ ] Extend NAT/PAT on `R1` so `192.168.30.0/24` can also reach `8.8.8.8` (remember both the ACL and `ip nat inside` on the branch uplink!).

### Part B: Management VLAN & SSHv2
- [ ] Create dedicated Management **`VLAN 40`** on `SW1` and `SW2` and allow it across all HQ trunks.
- [ ] Add subinterface `Gi0/0.40` (`192.168.40.1/24`) on `R1`, advertise it in OSPF Area 0, and mark it as passive.
- [ ] Configure a single management SVI and Default Gateway on each switch (`SW1`: `192.168.40.2`, `SW2`: `192.168.40.3`, `SW3`: `192.168.30.2`).
- [ ] On all 5 internal devices (`R1`, `R2`, `SW1`, `SW2`, `SW3`):
  - Set a local domain name (e.g., `techcorp.com`), an encrypted `enable secret`, and a local admin user (`username admin secret ...`).
  - Generate RSA keys (minimum 1024 bits) and force **SSH version 2**.
  - Configure VTY lines (`0–4` on routers; `0–4` and `5–15` on switches) to use local login and accept **SSH only** (block Telnet).
- [ ] **Verification:**
  - Verify OSPF adjacency is `FULL` and `R2` learns `O` routes (including `192.168.40.0/24`) plus `O*E2 0.0.0.0/0`.
  - Ping `PC1`, `PC2`, `SW1`, `SW2`, and `8.8.8.8` from `PC5`.
  - Open an SSHv2 session from `PC5` to `SW2` and confirm Telnet is rejected.

---

## Ticket 5 — Security Hardening, Port Security & ACLs

**Goal:** Harden all internal devices, protect switch access ports at Layer 2, restrict management access, and filter inter-VLAN traffic at Layer 3.

> **Golden Rules:**
> 1. Test SSH from `ADMIN-PC` **before** applying any VTY ACL (otherwise you may lock yourself out).
> 2. **Never** enable Port Security on trunk links.
> 3. Always remember the **implicit deny** at the end of every ACL.

### Part A: Admin Workstation & Basic Hardening
- [ ] Connect `ADMIN-PC` (`192.168.40.10/24`) to `SW1 (Fa0/24)` as an access port in `VLAN 40`. Confirm `ADMIN-PC` can SSH into all 5 internal devices.
- [ ] On all 5 internal devices:
  - Enable plain-text password encryption (`service password-encryption`).
  - Configure a legal warning MOTD banner (avoid words like *"Welcome"*).
  - Protect the console line with local authentication and set a 5-minute idle timeout on both console and VTY lines.

### Part B: Layer 2 Security (Switches)
- [ ] Create a blackhole **`VLAN 999 (UNUSED)`** on `SW1`, `SW2`, and `SW3`. Move every unused port into `VLAN 999` as an access port and shut them down administratively.
- [ ] Enable **Port Security** on all active access ports (`SW1`: `Fa0/1`, `Fa0/2`, `Fa0/24`; `SW2`: `Fa0/1`, `Fa0/2`; `SW3`: `Fa0/1`):
  - Maximum `1` MAC address.
  - Sticky dynamic MAC learning.
  - Violation mode: `shutdown` (`err-disabled`).
- [ ] Generate traffic from each PC (e.g., ping its gateway) so switches learn the sticky MAC addresses, then verify with `show port-security`.

### Part C: Layer 3 Security (Standard & Extended ACLs)
- [ ] On all 5 internal devices, create a standard ACL (`ADMIN_PC`) that permits **only** `192.168.40.10` and apply it inbound to all VTY lines using **`access-class`**.
- [ ] On `R1`, create an extended ACL (`BLOCK_TRAFFIC`) and apply it **inbound** on `Gi0/0.10` (closest to the source):
  - Deny all IP traffic from Sales (`192.168.10.0/24`) to Management (`192.168.40.0/24`).
  - Deny ICMP (ping) from Sales (`192.168.10.0/24`) to Support (`192.168.20.0/24`).
  - Permit all remaining IP traffic (so Branch, Internet, and DHCP continue working).

### Part D: Intrusion & Access Control Tests
- [ ] **VTY ACL Test:** Confirm SSH works from `ADMIN-PC` and is rejected from `PC1` and `PC5`.
- [ ] **Extended ACL Test:** From `PC1`, confirm pings fail to `192.168.40.2` and `PC2` (`192.168.20.x`), while pings succeed to `PC5` (`192.168.30.10`) and `8.8.8.8`. Check match counters in `show access-lists`.
- [ ] **Port Security Intrusion Test:** Unplug `PC1` from `SW1 (Fa0/1)`, plug in the `ROGUE` laptop, and generate traffic. Confirm the port enters **`err-disabled`** state and increments the violation counter. Then reconnect `PC1` and cleanly recover the port.
- [ ] Save running configurations on all 5 internal devices.

---

## Key Verification Commands

```ios
! Routing, DHCP & NAT
show ip route
show ip ospf neighbor
show ip dhcp binding
show ip nat translations
show ip nat statistics

! Switching, VLANs & Port Security
show vlan brief
show interfaces trunk
show ip interface brief
show port-security
show port-security interface FastEthernet0/1

! Remote Access & ACLs
show ip ssh
show ip interface GigabitEthernet0/0.10
show access-lists
```