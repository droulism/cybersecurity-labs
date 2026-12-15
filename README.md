# Cybersecurity Labs

Hands-on cybersecurity, networking and blue-team labs built in my home lab, documenting how I design, attack, defend and analyze systems. Each lab follows the same structure (objective, environment, steps, evidence, findings, and remediation mapped to NIST SP 800-53 and CIS Controls) so you can see the full process, not just the end result.

**About me:** CompTIA Security+ certified, currently pursuing a Bachelor's degree in Cybersecurity, transitioning from a security background into cybersecurity operations.
<!-- Optional: add a LinkedIn link or contact line here. -->

---

## Featured Labs

| Lab | What it demonstrates | Status |
|-----|----------------------|--------|
| [VLAN Segmentation](network-security/vlan-segmentation/) | Network segmentation on physical Cisco gear, trunking, inter-VLAN ACLs, switch hardening | 🚧 In progress |
| [Active Directory Domain Build](active-directory/ad-domain-build/) | Building and administering a Windows domain from scratch | 🚧 In progress |
| [SYN Flood Detection](wireshark-analysis/syn-flood-detection/) | Identifying a DoS pattern in packet captures | 🚧 In progress |
| [Nmap Service Enumeration](nmap-scanning/service-enumeration/) | Discovering and fingerprinting exposed services | 🚧 In progress |
| [Group Policy Hardening](active-directory/gpo-hardening/) | Enforcing security baselines through GPO | 🚧 In progress |
| [802.1X Port-Based Authentication](network-security/8021x-lab/) | Network access control at the switch port | 🚧 In progress |

<!-- Update a row's Status to ✅ Complete as you finish each lab. Keep 4–6 of your strongest labs here. -->

## All Labs

| Area | Labs |
|------|------|
| [Network Security](network-security/) | [VLAN Segmentation](network-security/vlan-segmentation/) · [ACL Implementation](network-security/acl-implementation/) · [802.1X](network-security/8021x-lab/) |
| [Active Directory](active-directory/) | [Domain Build](active-directory/ad-domain-build/) · [GPO Hardening](active-directory/gpo-hardening/) · [BloodHound Enumeration](active-directory/bloodhound-enumeration/) |
| [SOC Analyst](soc-analyst/) | [Log Analysis](soc-analyst/log-analysis/) · [Brute-Force Detection](soc-analyst/brute-force-detection/) · [Incident Response Simulation](soc-analyst/incident-response-simulation/) |
| [Wireshark Analysis](wireshark-analysis/) | [SYN Flood Detection](wireshark-analysis/syn-flood-detection/) · [DNS Analysis](wireshark-analysis/dns-analysis/) · [TLS Analysis](wireshark-analysis/tls-analysis/) |
| [Nmap Scanning](nmap-scanning/) | [Service Enumeration](nmap-scanning/service-enumeration/) · [OS Fingerprinting](nmap-scanning/os-fingerprinting/) · [Vulnerability Assessment](nmap-scanning/vulnerability-assessment/) |
| [Windows Security](windows-security/) | <coming soon> |
| [Linux Labs](linux-labs/) | <coming soon> |
| [Firewall Configs](firewall-configs/) | <coming soon> |
| [Scripts](scripts/) | <coming soon> |
| [Writeups](writeups/) | <coming soon> |

## Skills Demonstrated

| Domain | Skills | Tools |
|--------|--------|-------|
| Network Security | VLAN segmentation, ACLs, 802.1X, switch hardening | Cisco IOS (physical switch and router) |
| Security Operations | Log analysis, brute-force detection, incident response | <SIEM / log tools you use> |
| Packet Analysis | Traffic baselining, DoS detection, DNS and TLS inspection | Wireshark, tcpdump |
| Vulnerability Assessment | Host discovery, service enumeration, OS fingerprinting | Nmap, <scanner> |
| Identity & Access | AD administration, GPO hardening, attack-path analysis | Active Directory, BloodHound |
| Systems | Windows and Linux hardening and administration | PowerShell, Bash |
| Frameworks | Mapping findings to controls | NIST SP 800-53, CIS Controls v8, MITRE ATT&CK |

## Home Lab

<!-- Briefly describe your lab: hardware (e.g. Cisco switch/router), hypervisor, VMs. Add a diagram from diagrams/. -->
<Describe your home lab hardware and virtualization setup here.>

## Certifications & Education

- CompTIA Security+
- Bachelor of Cybersecurity (in progress)

## Repository Structure

Every lab lives in its own folder:

```
<category>/<lab-name>/
├── README.md       # write-up built from templates/LAB_README_TEMPLATE.md
├── screenshots/    # evidence images
└── configs/        # sanitized configs, scripts, queries
```

To start a new lab, copy [`templates/LAB_README_TEMPLATE.md`](templates/LAB_README_TEMPLATE.md) into a new folder as `README.md`.

> All IP addresses, hostnames and credentials in this repository belong to an isolated home lab. No production, employer or client data is included.
