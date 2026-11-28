# Network Reconnaissance & Security Assessment Using Kali Linux and Nmap

A beginner-level defensive security assessment of an Ubuntu virtual machine inside an isolated Oracle VirtualBox lab.

## Lab scope
- Analyst: Kali Linux (`192.168.50.10/24`)
- Target: Ubuntu 26.04.1 LTS (`192.168.50.20/24`)
- Virtual network: Internal Network named `CyberLab`
- Tool: Nmap 7.991, plus native Ubuntu inspection utilities
- Scope: The project author's own Ubuntu VM only

All testing was limited to the isolated lab. No external systems were scanned.

## Main observations
- The Ubuntu target was reachable in the lab.
- Nmap reported all 65,535 scanned TCP ports closed at the time of testing.
- UDP/5353 returned `open|filtered` to Nmap; local socket inspection showed Avahi listening on that port.
- UFW was inactive. No rules were displayed by the inspected nftables command; the displayed IPv4 iptables chains had ACCEPT policies and no filtering rules.
- AppArmor was loaded, with 161 profiles in enforce mode.
- 292 packages were listed as upgradable.
- 31 service units were reported running.

These observations describe the system at the time of assessment and do not prove that the system is vulnerability-free.

## Repository structure
- `documentation/` — overview, methodology, findings, analysis and final report
- `scans/` — space for actual scan output files
- `evidence/` — space for sanitized screenshots
- `recommendations/` — defensive recommendations

## Important publication note
This repository intentionally excludes machine IDs, boot IDs, credentials, personal account details and the target VM's MAC address. Add only sanitized screenshots and genuine command output. Do not add passwords, tokens, private keys or unrelated personal information.
