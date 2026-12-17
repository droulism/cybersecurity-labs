# <Lab Title>

> **Status:** 🚧 In progress <!-- change to ✅ Complete when finished -->
> **Category:** <Network Security | SOC | Active Directory | ...>
> **Date completed:** <YYYY-MM>
> **Time spent:** <hours>

<!--
HOW TO USE THIS TEMPLATE
1. Copy this file into your lab folder as README.md:
   <category>/<lab-name>/README.md
2. Replace every <placeholder>. Delete any guidance comment once you've filled in its section.
3. Only write results you actually observed. Back each finding with a screenshot or config.
4. Before you commit, run through the sanitization checklist at the bottom.
-->

## Objective

<!-- 2–3 sentences: what you set out to do and why it matters to an organization. -->
<What problem does this lab address? What security outcome were you testing or building?>

**Skills practiced:** <e.g. VLAN design, Cisco IOS, ACLs, packet capture>

## Environment

| Component | Details |
|-----------|---------|
| Hardware | <e.g. switch / router model, lab PC> |
| Software / OS | <e.g. IOS version, Windows Server 20XX, Kali> |
| Tools | <e.g. Wireshark, Nmap, PuTTY> |
| Virtualization | <e.g. VirtualBox, VMware, physical only> |

<!-- Use lab-only names and addresses. Never real hostnames, IPs or anything from work. -->

## Network Diagram

![Network diagram](screenshots/network-diagram.png)

<!-- Export from draw.io / diagrams.net into screenshots/. Keep the source file in ../../diagrams/ if you want it editable. -->

## Steps Performed

1. **<Step name>**: <what you did and why>
   ```
   <command or config snippet>
   ```
2. **<Step name>**: <what you did and why>
3. **<Step name>**: <what you did and why>

Full configuration files are in [`configs/`](configs/).

## Screenshots

| Description | Screenshot |
|-------------|------------|
| <What this proves> | ![<alt text>](screenshots/<file>.png) |
| <What this proves> | ![<alt text>](screenshots/<file>.png) |

## Findings

<!-- What you observed, with evidence. If something failed or surprised you, say so: that reads well to employers. -->

| # | Finding | Evidence | Severity |
|---|---------|----------|----------|
| 1 | <observation> | <screenshot / output reference> | <Low / Medium / High> |

## Remediation

<!-- Map each fix to a framework control where one fits. Useful references:
     NIST SP 800-53 Rev. 5: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
     CIS Critical Security Controls v8: https://www.cisecurity.org/controls/v8 -->

| Finding # | Remediation | NIST SP 800-53 | CIS Controls v8 |
|-----------|-------------|----------------|-----------------|
| 1 | <fix applied or recommended> | <e.g. SC-7> | <e.g. 12.2> |

## Lessons Learned

- <What worked, what didn't, what you'd do differently>
- <What you'd test next>

## References

- <Docs, articles or courses you used>

---

<details>
<summary>Sanitization checklist (complete before every commit)</summary>

- [ ] No real IPs, hostnames, MAC addresses, usernames or domain names from any workplace
- [ ] Screenshots cropped or blurred: no taskbar names, browser bookmarks, email or other tabs
- [ ] Configs have passwords, secrets and SNMP communities removed or replaced with `<REDACTED>`
- [ ] No packet captures containing traffic from outside the lab
- [ ] Nothing work-related, or anything you couldn't discuss in an interview

</details>
