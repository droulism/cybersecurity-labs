# VLAN Segmentation

> **Status:** 🚧 In progress <!-- change to ✅ Complete when finished -->
> **Category:** Network Security
> **Date completed:** <YYYY-MM>
> **Time spent:** <hours>

## Objective

Segment a flat lab network into separate VLANs on physical Cisco equipment so that user, server and management traffic are isolated at Layer 2, and only explicitly permitted traffic is routed between them. Flat networks let an attacker who compromises one host reach every other host; segmentation limits that lateral movement.

**Skills practiced:** VLAN design, 802.1Q trunking, inter-VLAN routing (router-on-a-stick), Cisco IOS CLI, switch port hardening, ACLs, verification and testing

## Environment

| Component | Details |
|-----------|---------|
| Switch | <Cisco switch model, e.g. Catalyst 2960> running IOS <version> |
| Router | <Cisco router model, e.g. ISR 1941> running IOS <version> |
| Console access | <Console cable / USB-serial adapter, PuTTY / Tera Term / SecureCRT> |
| End hosts | <e.g. 2 laptops or VMs, one per VLAN> |
| Tools | <ping, tracert, Wireshark, Nmap> |

### VLAN plan

<!-- Example lab-only plan. Change it to match what you build, and keep it on private lab ranges, never anything from work. -->

| VLAN ID | Name | Purpose | Subnet | Gateway | Switch ports |
|---------|------|---------|--------|---------|--------------|
| 10 | USERS | Workstations | 10.10.10.0/24 | 10.10.10.1 | <e.g. Fa0/1–8> |
| 20 | SERVERS | Lab servers | 10.10.20.0/24 | 10.10.20.1 | <e.g. Fa0/9–16> |
| 99 | MGMT | Switch/router management | 10.10.99.0/24 | 10.10.99.1 | <none: SVI only> |
| 999 | BLACKHOLE | Unused ports (shut down) | none | none | <remaining ports> |
| 666 | NATIVE | Unused native VLAN on trunk | none | none | <trunk only> |

## Network Diagram

![Network diagram](screenshots/network-diagram.png)

<!-- Draw: router ── trunk (Gi0/1) ── switch ── access ports per VLAN ── hosts. Export to screenshots/network-diagram.png. -->

## Steps Performed

1. **Baseline the flat network.** Before any VLANs, confirm every host can reach every other host. Save the output as evidence.
2. **Create VLANs and assign access ports** on the switch.
   ```
   vlan 10
    name USERS
   interface range <Fa0/1 - 8>
    switchport mode access
    switchport access vlan 10
   ```
3. **Configure the trunk to the router** with a non-default native VLAN and DTP disabled.
4. **Configure router subinterfaces** (router-on-a-stick) for inter-VLAN routing.
5. **Harden the switch:** shut unused ports into the black-hole VLAN, enable PortFast/BPDU Guard on access ports, restrict management to VLAN 99.
6. **Apply an ACL** so only permitted traffic crosses VLANs (e.g. USERS → SERVERS on specific ports only).
7. **Verify and test** (see the test plan below).

Full configurations: [`configs/switch-config.txt`](configs/switch-config.txt), [`configs/router-config.txt`](configs/router-config.txt)

### Test plan

<!-- Run each test and record what actually happened. Don't fill in the Result column until you've done it. -->

| # | Test | Command | Expected | Result |
|---|------|---------|----------|--------|
| 1 | VLANs exist and ports are assigned | `show vlan brief` | Ports in correct VLANs | <observed> |
| 2 | Trunk is up and carrying the right VLANs | `show interfaces trunk` | Native VLAN 666, allowed 10,20,99 | <observed> |
| 3 | Same-VLAN hosts can talk | `ping` host to host in VLAN 10 | Success | <observed> |
| 4 | Inter-VLAN traffic follows the ACL | `ping` / `Test-NetConnection` from VLAN 10 to VLAN 20 | Only permitted traffic passes | <observed> |
| 5 | Unused ports are disabled | `show interfaces status` | Unused ports `disabled` in VLAN 999 | <observed> |
| 6 | Management only reachable from MGMT | SSH to switch from VLAN 10 | Refused | <observed> |

## Screenshots

| Description | Screenshot |
|-------------|------------|
| Baseline: flat network, all hosts reachable | ![baseline](screenshots/baseline-ping.png) |
| `show vlan brief` | ![show vlan brief](screenshots/show-vlan-brief.png) |
| `show interfaces trunk` | ![show interfaces trunk](screenshots/show-interfaces-trunk.png) |
| Inter-VLAN test against the ACL | ![acl test](screenshots/acl-test.png) |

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
| <#> | Restrict device management to a dedicated VLAN over SSH | AC-17 Remote Access; SC-7 | 12.8 Establish and Maintain Dedicated Computing Resources for All Administrative Work |

## Lessons Learned

- <What worked, what didn't, what you'd do differently>
- <What you'd test next, e.g. VLAN-hopping attempt from Kali, or adding 802.1X (see ../8021x-lab)>

## References

- <Cisco configuration guide for your switch model>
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
