# Final Report: Network Reconnaissance & Security Assessment

## Executive Summary
A basic, non-destructive assessment of an Ubuntu 26.04.1 LTS virtual machine was conducted from Kali Linux in an isolated VirtualBox Internal Network. The work covered host discovery, a full TCP port assessment, a limited UDP check, local socket/service inspection, firewall review, AppArmor status and available package updates.

The target was reachable. Nmap reported all 65,535 scanned TCP ports closed. A limited UDP check of port 5353 returned `open|filtered`; local inspection identified Avahi listening on that port. UFW was inactive, and no filtering rules were displayed by the inspected nftables/iptables commands. AppArmor was loaded with 161 profiles in enforce mode. A total of 292 packages were listed as upgradable.

## 1. Scope and Environment
- Analyst: Kali Linux, `192.168.50.10/24`
- Target: Ubuntu 26.04.1 LTS, `192.168.50.20/24`
- Network: VirtualBox Internal Network, `CyberLab`
- Nmap: 7.991
- Scope: The project author's own Ubuntu VM only

## 2. Method
The assessment used Nmap for host discovery and port checks, and native Ubuntu commands (`ip`, `ss`, `systemctl`, UFW, nftables, iptables, AppArmor utilities and apt) for local configuration review. No exploitation or destructive testing was performed.

## 3. Key Results
1. Host discovery confirmed the Ubuntu VM was reachable on the lab network.
2. The full TCP scan reported 65,535 closed ports and no open TCP ports.
3. UDP/5353 returned `open|filtered` with no response. Local socket inspection showed Avahi listening on UDP/5353.
4. UFW was inactive. No nftables rules were displayed; the inspected IPv4 iptables chains had ACCEPT policies and no filtering rules displayed.
5. AppArmor was loaded: 239 profiles total, 161 enforce, 3 complain and 75 unconfined.
6. The package list showed 292 upgradable packages.
7. The system reported 31 running service units.

## 4. Recommendations
- Review and configure an appropriate host firewall policy, allowing only required inbound traffic.
- Review pending package updates and apply vendor security updates through a controlled maintenance process.
- Confirm whether Avahi/mDNS is required; restrict or disable it only if it is unnecessary and after checking dependencies.
- Review AppArmor complain and unconfined profiles; do not blindly switch profiles to enforce without testing.
- Review running services and disable only those confirmed unnecessary.
- Repeat the assessment after changes and compare the results.

## 5. Limitations
This was a single-host baseline assessment. UDP testing was limited to one selected port. Results reflect the configuration at the time of testing. The isolated lab had no external route, preventing package installation during the assessment. No vulnerability scanner, exploitation, authentication testing or application-level testing was performed.

## 6. Conclusion
The project demonstrates foundational network reconnaissance and defensive configuration review in a controlled lab. It identified practical hardening opportunities while documenting existing protections. The assessment does not prove that the host is free of vulnerabilities or completely secure.
