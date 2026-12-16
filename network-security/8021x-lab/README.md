# 802.1X Port-Based Authentication with Dynamic VLAN Assignment

> **Status:** 🚧 In progress <!-- change to ✅ Complete when finished -->
> **Category:** Network Security
> **Date completed:** <YYYY-MM>
> **Time spent:** <hours>

## Objective

Build Network Access Control (NAC) on physical Cisco equipment so a switch port grants no network access until the user authenticates with 802.1X, and a FreeRADIUS server places each user in a VLAN based on identity: employees in STAFF, contractors in CONTRACTOR, guests in GUEST. Router ACLs then enforce what each role can reach. Without NAC, anyone who plugs into a wall port joins the internal network; with it, access follows identity, not location.

This lab extends [VLAN Segmentation](../vlan-segmentation/): same VLANs, trunks, router-on-a-stick and `GUEST-IN` ACL, plus a contractor VLAN, DHCP, a RADIUS server and an 802.1X port.

**Skills practiced:** 802.1X, AAA, RADIUS (FreeRADIUS on Ubuntu), EAP-PEAP with MSCHAPv2, dynamic VLAN assignment, RADIUS accounting, Windows wired supplicant configuration, extended ACLs, DHCP on Cisco IOS, failure-mode testing

## Environment

| Component | Details |
|-----------|---------|
| Router (R1) | Cisco 2801 running IOS <version>: inter-VLAN routing, DHCP, ACLs |
| Core switch (SW-CORE) | Catalyst 2960-X 48-port, LAN Base (<exact model>) running IOS <version>: 802.1X authenticator |
| Access switch (SW-ACCESS) | Catalyst 2960 WS-C2960-24PC-S, IOS 15.0(2)SE11 (LAN Lite): carries VLANs on its trunk only |
| RADIUS server | FreeRADIUS <version, from `freeradius -v`> on Ubuntu Server 24.04 LTS, VirtualBox VM on the Dell desktop (bridged adapter) |
| Supplicant | Dell laptop, Windows <version>, Wired AutoConfig, PEAP-MSCHAPv2 |
| Tools | PuTTY, radtest, `freeradius -X`, tcpdump, Wireshark (optional) |

### VLAN and IP plan

Private lab-only ranges that exist only on the bench.

| VLAN ID | Name | Who lands here | Subnet | Gateway (R1) | Addressing |
|---------|------|----------------|--------|--------------|------------|
| 10 | STAFF | `employee` | 192.168.10.0/24 | 192.168.10.1 | DHCP from R1 |
| 20 | GUEST | `guest` (also the port's fallback VLAN) | 192.168.20.0/24 | 192.168.20.1 | DHCP from R1 |
| 30 | CONTRACTOR | `contractor` | 192.168.30.0/24 | 192.168.30.1 | DHCP from R1 |
| 99 | MGMT | Switches, router, RADIUS server | 192.168.99.0/24 | 192.168.99.1 | Static: SW-CORE .2, SW-ACCESS .3, FreeRADIUS .10 |
| 999 | NATIVE-UNUSED | Nothing (trunk native VLAN) | none | none | none |

### Access policy

| Role | Can reach | Blocked from |
|------|-----------|--------------|
| Employee (VLAN 10) | Everything | Nothing |
| Contractor (VLAN 30) | Own VLAN; ping only into STAFF (stand-in for one shared service); outside the lab | All other traffic to STAFF; GUEST; MGMT |
| Guest (VLAN 20) | Own VLAN; outside the lab | STAFF; CONTRACTOR; MGMT |

### Cabling

| From | To | Mode |
|------|----|------|
| R1 Fa0/0 | SW-CORE Gi1/0/48 | 802.1Q trunk, VLANs 10, 20, 30, 99 |
| SW-CORE Gi1/0/47 | SW-ACCESS Gi0/1 | 802.1Q trunk, VLANs 10, 20, 30, 99 |
| SW-CORE Gi1/0/10 | Dell laptop | 802.1X port, VLAN assigned by RADIUS |
| SW-CORE Gi1/0/1 | Dell desktop (FreeRADIUS VM host) | Access, VLAN 99 |

## Network Diagram

![Network diagram](screenshots/network-diagram.png)

<!-- Draw: R1 ── trunk ── SW-CORE ── trunk ── SW-ACCESS; SW-CORE Gi1/0/10 ── laptop (802.1X); SW-CORE Gi1/0/1 ── desktop/FreeRADIUS VM (VLAN 99). Export to screenshots/network-diagram.png. -->

## Steps Performed

1. **Built the FreeRADIUS VM.** Ubuntu Server 24.04 in VirtualBox, `apt install freeradius freeradius-utils` while still on NAT.
2. **Configured FreeRADIUS.** Added SW-CORE as a client in `clients.conf`, created three users with VLAN reply attributes, enabled copying the inner-tunnel reply to the outer reply (`if (1)` in `sites-available/inner-tunnel`), turned on auth logging, and tested each user with `radtest`.
   ```
   employee    Cleartext-Password := "<REDACTED>"
               Tunnel-Type = VLAN,
               Tunnel-Medium-Type = IEEE-802,
               Tunnel-Private-Group-Id = "10"
   ```
3. **Moved the VM onto the lab.** Static 192.168.99.10 via netplan, VirtualBox adapter switched to Bridged, desktop cabled to SW-CORE Gi1/0/1 in VLAN 99.
4. **R1: contractor VLAN, DHCP and ACLs.** Subinterface Fa0/0.30, DHCP pools for VLANs 10, 20 and 30, new `CONTRACTOR-IN` ACL, and DHCP plus contractor-block lines added to `GUEST-IN`.
5. **Switches: VLAN 30.** Created on both switches and added to the trunks' allowed lists.
6. **AAA and RADIUS on SW-CORE.** Local admin user created before `aaa new-model` to avoid lock-out.
   ```
   aaa new-model
   aaa authentication login default local
   aaa authentication dot1x default group radius
   aaa authorization network default group radius
   aaa accounting dot1x default start-stop group radius
   ip radius source-interface Vlan99
   dot1x system-auth-control
   ```
7. **802.1X port Gi1/0/10.** `authentication port-control auto`, `dot1x pae authenticator`, fallback access VLAN 20.
8. **Windows supplicant.** Started Wired AutoConfig (`dot3svc`), enabled 802.1X with PEAP and EAP-MSCHAPv2, user authentication mode with saved lab credentials.
9. **Role tests.** Logged in as each user and verified the assigned VLAN, DHCP lease and reachability (test plan below).
10. **Failure tests and evidence.** Wrong password, RADIUS server down, packet view of the RADIUS exchange, RADIUS accounting records.

Configurations: [`configs/sw-core.txt`](configs/sw-core.txt), [`configs/r1.txt`](configs/r1.txt), [`configs/freeradius-excerpts.txt`](configs/freeradius-excerpts.txt). These start as the planned additions to the VLAN lab configs; replace them with sanitized output once the lab is built.

### Test plan

<!-- Run each test and record what actually happened. Don't fill in the Result column until you've done it. -->

| # | Test | Run from | Command | Expected | Result |
|---|------|----------|---------|----------|--------|
| 1 | RADIUS users and VLAN attributes | FreeRADIUS VM | `radtest <user> <password> 127.0.0.1 0 testing123` | Access-Accept with VLAN 10 / 30 / 20; wrong password Access-Reject | <observed> |
| 2 | Switch reaches RADIUS | SW-CORE | `test aaa group radius employee <password> legacy`, `show aaa servers` | Authenticated with VLAN attributes; server UP | <observed> |
| 3 | Port locked without a supplicant | Laptop, SW-CORE | `ipconfig`, `show authentication sessions int Gi1/0/10 details` | 169.254.x.x; not Authorized | <observed> |
| 4 | Employee lands in STAFF | SW-CORE, laptop | `show authentication sessions … details`, `ipconfig` | Authorized, Vlan Policy 10, 192.168.10.x | <observed> |
| 5 | Contractor lands in CONTRACTOR | SW-CORE, laptop | same | Authorized, Vlan Policy 30, 192.168.30.x | <observed> |
| 6 | Guest lands in GUEST | SW-CORE, laptop | same | Authorized, Vlan Policy 20, 192.168.20.x | <observed> |
| 7 | Contractor access | Laptop as contractor | ping .10.1, .20.1, .99.10; `Test-NetConnection 192.168.10.1 -Port 23` | Ping STAFF ok; GUEST and MGMT blocked; TCP to STAFF blocked | <observed> |
| 8 | Guest access | Laptop as guest | ping .10.1, .30.1, .99.10 | All blocked | <observed> |
| 9 | Wrong password | Laptop, VM | Bad credentials, `radius.log` | No access; Login incorrect | <observed> |
| 10 | RADIUS server down | Laptop, SW-CORE | Stop freeradius, replug laptop | New login fails (fail closed) | <observed> |
| 11 | Accounting trail | FreeRADIUS VM | `radacct/192.168.99.2/detail-*` | Start/Stop records per session | <observed> |
| 12 | ACL hit counters | R1 | `show access-lists` | Matches on deny lines from tests 7 and 8 | <observed> |

## Screenshots

| Description | Screenshot |
|-------------|------------|
| radtest Access-Accept with VLAN attributes (password line cropped) | ![radtest employee](screenshots/02-radtest-employee.png) |
| Switch-to-RADIUS test | ![test aaa](screenshots/06-test-aaa.png) |
| Port locked, laptop has no address | ![laptop no access](screenshots/07-laptop-no-access.png) |
| Employee session authorized in VLAN 10 | ![session employee](screenshots/09-session-employee.png) |
| Contractor session authorized in VLAN 30 | ![session contractor](screenshots/09-session-contractor.png) |
| Guest pings to internal VLANs blocked | ![guest pings](screenshots/09-pings-guest.png) |
| RADIUS accounting record (MAC blurred) | ![accounting](screenshots/09-radius-accounting.png) |
| RADIUS down: fail closed | ![fail closed](screenshots/10-radius-down-fail-closed.png) |

## Findings

<!-- Only list a finding if you saw it. Candidates this lab is designed to surface:
     - Lab users' passwords stored in clear text in the FreeRADIUS users file
     - Supplicant set not to validate the RADIUS server certificate
     - New logins fail when the RADIUS server is unreachable (fail closed, availability impact)
     - RADIUS key shown as reversible type 7 in the running config -->

| # | Finding | Evidence | Severity |
|---|---------|----------|----------|
| 1 | <observation> | <screenshot / output> | <Low / Medium / High> |

## Remediation

<!-- Controls that commonly apply to this lab. Keep the rows that match your findings. -->

| Finding # | Remediation | NIST SP 800-53 | CIS Controls v8 |
|-----------|-------------|----------------|-----------------|
| <#> | Require 802.1X on access ports; assign VLAN by identity | IA-3 Device Identification and Authentication; AC-3 Access Enforcement | 13.9 Deploy Port-Level Access Control; 12.5 Centralize Network Authentication, Authorization, and Auditing (AAA) |
| <#> | Enforce role-based segmentation between user VLANs with ACLs | AC-4 Information Flow Enforcement; SC-7 Boundary Protection | 12.2 Establish and Maintain a Secure Network Architecture |
| <#> | Validate the RADIUS server certificate on supplicants; move toward EAP-TLS | IA-5 Authenticator Management; SC-23 Session Authenticity | 12.6 Use of Secure Network Management and Communication Protocols |
| <#> | Back RADIUS with a directory or hashed credentials instead of clear-text users | IA-5 Authenticator Management | 5.2 Use Unique Passwords; 6.7 Centralize Access Control |
| <#> | Add a second RADIUS server or a critical VLAN for RADIUS outages | SC-24 Fail in Known State; CP-2 Contingency Plan | 12.2 Establish and Maintain a Secure Network Architecture |
| <#> | Keep RADIUS accounting and authentication logs | AU-2 Event Logging; AU-12 Audit Record Generation | 8.2 Collect Audit Logs |

## Lessons Learned

- <What worked, what didn't, what you'd do differently>
- <What you'd test next, e.g. MAB, guest/auth-fail VLAN, critical VLAN, EAP-TLS>

## References

- <Cisco 2960-X security configuration guide for your IOS version>
- FreeRADIUS 3.2 configuration (inner-tunnel, eap): https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/raddb
- NIST SP 800-53 Rev. 5: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- CIS Critical Security Controls v8: https://www.cisecurity.org/controls/v8

---

<details>
<summary>Sanitization checklist (complete before every commit)</summary>

- [ ] No real IPs, hostnames, MAC addresses, usernames or domain names from any workplace
- [ ] RADIUS shared secret replaced with `<REDACTED>` everywhere, including `key 7 …` lines in `show run`
- [ ] Lab user passwords replaced with `<REDACTED>` in configs, radtest and `test aaa` screenshots
- [ ] Laptop MAC address blurred in session and accounting screenshots
- [ ] No raw `freeradius -X` or `debug radius` logs committed
- [ ] Device serial numbers removed from `show version` screenshots
- [ ] Screenshots cropped: no taskbar names, bookmarks or other tabs
- [ ] Nothing work-related

</details>
