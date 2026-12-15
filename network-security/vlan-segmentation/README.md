# VLAN Segmentation

> **Status:** 🚧 In progress <!-- change to ✅ Complete when finished -->
> **Category:** Network Security
> **Date completed:** <YYYY-MM>
> **Time spent:** <hours>

## Objective

Segment a flat lab network into separate VLANs on physical Cisco equipment so that staff, guest and management traffic are isolated at Layer 2, and only explicitly permitted traffic is routed between them. Flat networks let an attacker who compromises one host reach every other host; segmentation plus an ACL limits that lateral movement.

**Skills practiced:** VLAN design, 802.1Q trunking, inter-VLAN routing (router-on-a-stick), Cisco IOS CLI, console access, switch port hardening, extended ACLs, verification and testing

## Environment

| Component | Details |
|-----------|---------|
| Router (R1) | Cisco 2800-series (<exact model, e.g. 2811>) running IOS <version> |
| Core switch (SW-CORE) | Catalyst 2960X, 48-port (<exact model>) running IOS <version>, used as layer 2 only |
| Access switch (SW-ACCESS) | Catalyst 2960 WS-C2960-24PC-S running IOS 15.0(2)SE11 (LAN Lite, C2960-LANLITEK9-M), layer 2 only |
| Staff host | Dell laptop, Windows <version>, VLAN 10 |
| Guest host | Dell desktop, Windows <version>, VLAN 20 |
| Console access | USB-to-RJ45 console cable, PuTTY (serial, 9600 8N1, no flow control) |
| Tools | ping, tracert, PuTTY (Telnet/SSH) |

### VLAN and IP plan

Private lab-only ranges that exist only on the bench.

| VLAN ID | Name | Purpose | Subnet | Gateway (R1) | Ports |
|---------|------|---------|--------|--------------|-------|
| 10 | STAFF | Trusted users | 192.168.10.0/24 | 192.168.10.1 | SW-ACCESS Fa0/1 (laptop 192.168.10.10) |
| 20 | GUEST | Untrusted users | 192.168.20.0/24 | 192.168.20.1 | SW-CORE Gi1/0/1 (desktop 192.168.20.10) |
| 99 | MGMT | Switch/router management | 192.168.99.0/24 | 192.168.99.1 | SVIs only: SW-CORE .2, SW-ACCESS .3 |
| 999 | NATIVE-UNUSED | Native VLAN on trunks, carries no users | none | none | Trunks only |

### Cabling

| From | To | Mode |
|------|----|------|
| R1 Fa0/0 (Gi0/0 on a 2821/2851) | SW-CORE Gi1/0/48 | 802.1Q trunk, VLANs 10, 20, 99 |
| SW-CORE Gi1/0/47 | SW-ACCESS Gi0/1 | 802.1Q trunk, VLANs 10, 20, 99 |
| SW-ACCESS Fa0/1 | Dell laptop | Access, VLAN 10 |
| SW-CORE Gi1/0/1 | Dell desktop | Access, VLAN 20 |

## Network Diagram

![Network diagram](screenshots/network-diagram.png)

<!-- Draw: R1 ── trunk ── SW-CORE ── trunk ── SW-ACCESS ── laptop (VLAN 10); SW-CORE ── desktop (VLAN 20). Export to screenshots/network-diagram.png. -->

## Steps Performed

1. **Console access and inventory.** Connected to each device's console port with PuTTY and recorded model and IOS version with `show version`.
2. **Reset to blank configs.** `write erase` on all three devices, plus `delete flash:vlan.dat` on both switches, then reload.
3. **Base config on both switches.** Hostname, enable secret, console/vty passwords, `vtp mode transparent`.
4. **Created VLANs 10, 20, 99 and 999** on both switches.
   ```
   vlan 10
    name STAFF
   vlan 20
    name GUEST
   ```
5. **Access ports and unused ports.** Laptop port in VLAN 10, desktop port in VLAN 20, all unused ports shut down.
6. **Trunks and management SVIs.** Native VLAN moved to 999, allowed VLANs limited to 10, 20, 99, DTP disabled; VLAN 99 management address on each switch.
   ```
   switchport mode trunk
   switchport trunk native vlan 999
   switchport trunk allowed vlan 10,20,99
   switchport nonegotiate
   ```
7. **Router-on-a-stick on R1.** One subinterface per VLAN with `encapsulation dot1Q`, each acting as that VLAN's gateway.
8. **Baseline test before the ACL.** Static IPs on both PCs, ping and tracert between VLANs.
9. **ACL `GUEST-IN` inbound on R1's VLAN 20 subinterface**, plus a vty `access-class` on all three devices limiting management to STAFF and MGMT.
10. **Verification and evidence collection** (see the test plan below).

Full configurations: [`configs/r1.txt`](configs/r1.txt), [`configs/sw-core.txt`](configs/sw-core.txt), [`configs/sw-access.txt`](configs/sw-access.txt). These start as the planned commands; replace each with sanitized `show running-config` output once the lab is built.

### Test plan

<!-- Run each test and record what actually happened. Don't fill in the Result column until you've done it. -->

| # | Test | Run from | Command | Expected | Result |
|---|------|----------|---------|----------|--------|
| 1 | VLANs exist, ports assigned | Both switches | `show vlan brief` | Fa0/1 in VLAN 10, Gi1/0/1 in VLAN 20 | <observed> |
| 2 | Trunks up with the right VLANs | Both switches | `show interfaces trunk` | Trunking, native 999, allowed 10,20,99 | <observed> |
| 3 | Subinterfaces up, routes present | R1 | `show ip interface brief`, `show ip route` | 3 subinterfaces up/up, 3 connected routes | <observed> |
| 4 | Inter-VLAN routing before ACL | Laptop | `ping 192.168.20.10`, `tracert 192.168.20.10` | Replies; R1 is hop 1 | <observed> |
| 5 | Staff to Guest after ACL | Laptop | `ping 192.168.20.10` | Replies | <observed> |
| 6 | Guest to Staff after ACL | Desktop | `ping 192.168.10.10` | Blocked | <observed> |
| 7 | Guest to MGMT after ACL | Desktop | `ping 192.168.99.2`, Telnet to 192.168.99.2 | Blocked | <observed> |
| 8 | Guest login to its gateway | Desktop | Telnet to 192.168.20.1 | Refused | <observed> |
| 9 | Staff can manage switches | Laptop | Telnet to 192.168.99.2 | Login prompt | <observed> |
| 10 | ACL hit counters | R1 | `show access-lists` | Matches on the deny lines from tests 6 to 8 | <observed> |
| 11 | Unused ports disabled | Both switches | `show interfaces status` | Unused ports `disabled` | <observed> |

## Screenshots

| Description | Screenshot |
|-------------|------------|
| PuTTY serial settings | ![putty settings](screenshots/01-putty-serial-settings.png) |
| `show vlan brief` on SW-CORE | ![show vlan brief](screenshots/04-show-vlan-brief-sw-core.png) |
| `show interfaces trunk` on SW-CORE | ![show interfaces trunk](screenshots/06-show-interfaces-trunk-sw-core.png) |
| R1 subinterfaces up | ![r1 ip int brief](screenshots/07-r1-ip-int-brief.png) |
| Inter-VLAN ping before the ACL | ![ping before acl](screenshots/08-ping-before-acl-laptop.png) |
| Guest to Staff blocked by the ACL | ![guest to staff blocked](screenshots/09-ping-guest-to-staff-blocked.png) |
| Staff to Guest still allowed | ![staff to guest allowed](screenshots/09-ping-staff-to-guest-allowed.png) |
| ACL hit counters | ![show access-lists](screenshots/09-show-access-lists.png) |

## Findings

<!-- Record what you observed in testing, with evidence. Examples of things worth checking:
     - Was the default native VLAN 1 in use before hardening?
     - Was DTP negotiating trunks on access ports (VLAN-hopping risk)?
     - Were unused ports left enabled in VLAN 1?
     Only list a finding if you saw it. -->

| # | Finding | Evidence | Severity |
|---|---------|----------|----------|
| 1 | <observation> | <screenshot / output> | <Low / Medium / High> |

## Remediation

<!-- Controls that commonly apply to this lab. Keep the rows that match your findings. -->

| Finding # | Remediation | NIST SP 800-53 | CIS Controls v8 |
|-----------|-------------|----------------|-----------------|
| <#> | Segment hosts into VLANs by function; route between them only through a filtering point | SC-7 Boundary Protection; AC-4 Information Flow Enforcement | 12.2 Establish and Maintain a Secure Network Architecture; 3.12 Segment Data Processing and Storage Based on Sensitivity |
| <#> | Change native VLAN, disable DTP (`switchport nonegotiate`), shut unused ports | CM-7 Least Functionality | 4.1 Establish and Maintain a Secure Configuration Process; 4.8 Uninstall or Disable Unnecessary Services |
| <#> | Restrict device management to a dedicated VLAN with a vty `access-class`; replace Telnet with SSH where the IOS image supports it | AC-17 Remote Access; SC-7; SC-8 Transmission Confidentiality | 12.8 Establish and Maintain Dedicated Computing Resources for All Administrative Work |

## Lessons Learned

- <What worked, what didn't, what you'd do differently>
- <What you'd test next, e.g. VLAN-hopping attempt from Kali, or adding 802.1X (see ../8021x-lab)>

## References

- <Cisco configuration guides for the 2960, 2960X and 2800-series IOS versions you used>
- NIST SP 800-53 Rev. 5: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- CIS Critical Security Controls v8: https://www.cisecurity.org/controls/v8

---

<details>
<summary>Sanitization checklist (complete before every commit)</summary>

- [ ] No real IPs, hostnames, MAC addresses, usernames or domain names from any workplace
- [ ] `show run` output has passwords, `enable secret` hashes and SNMP communities replaced with `<REDACTED>`
- [ ] Device serial numbers removed from `show version` screenshots
- [ ] Screenshots cropped: no taskbar names, bookmarks or other tabs
- [ ] Nothing work-related

</details>
