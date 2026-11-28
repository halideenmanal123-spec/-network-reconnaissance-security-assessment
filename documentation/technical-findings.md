# Technical Findings

## 1. Network Configuration

| Machine | Address | Interface |
|---|---|---|
| Kali Linux | 192.168.50.10/24 | eth0 |
| Ubuntu | 192.168.50.20/24 | enp0s3 |

Ubuntu's `enp0s3` interface was UP. An IPv6 link-local address was also present (`fe80::/64`). The full interface-specific IPv6 address is omitted from this public summary because it is not needed to explain the finding.

## 2. Host Discovery

Command:
```bash
nmap -sn -n -PR 192.168.50.20
```

Result: Ubuntu was reported up on the lab network. The MAC address is intentionally omitted from this public report.

## 3. TCP Port Assessment

Command:
```bash
nmap -n -Pn -p- --reason --max-retries 1 --host-timeout 5m 192.168.50.20
```

Results:
- TCP ports scanned: 65,535
- Open ports reported: 0
- Closed ports reported: 65,535

Interpretation: Nmap reported all scanned TCP ports closed at the time of the scan. This does not establish that the host is completely secure or that no vulnerabilities exist.

## 4. Service Enumeration

Local socket inspection used `ss -tuln` and `ss -ulpn`.

Observed examples:
| Port | Protocol | Identified service/process | Binding |
|---|---|---|---|
| 53 | TCP/UDP | systemd-resolved DNS | Loopback |
| 323 | UDP | chrony | Loopback |
| 631 | TCP | CUPS printing | Loopback |
| 5353 | UDP | Avahi mDNS | All IPv4 and IPv6 interfaces |

Nmap command:
```bash
nmap -sU -n -Pn -p 5353 --reason 192.168.50.20
```
Result: `5353/udp open|filtered zeroconf no-response`.

Interpretation: Nmap received no response and could not distinguish an open port from a filtered one. Local socket inspection independently showed Avahi listening on UDP/5353. A local listener does not by itself prove remote accessibility.

## 5. Firewall Assessment

- `sudo ufw status verbose`: UFW reported inactive.
- `sudo nft list ruleset`: no rules were displayed.
- `sudo iptables -L -n -v`: displayed IPv4 INPUT, FORWARD and OUTPUT policies were ACCEPT, with no filtering rules displayed.

Observation: The inspected host firewall configuration showed no active UFW policy and no filtering rules in the displayed nftables/iptables output. This is a potential hardening area; the commands do not establish the absence of every possible network control.

## 6. AppArmor Assessment

`sudo aa-status` reported:
- 239 profiles loaded
- 161 enforce
- 3 complain
- 75 unconfined

AppArmor was loaded. Enforce-mode profiles apply their configured restrictions. Complain-mode profiles log policy violations without enforcing those restrictions. Unconfined processes are not restricted by an enforcing AppArmor profile.

## 7. Package Update Assessment

`apt list --upgradable` listed 292 upgradable packages (293 output lines including the heading). Examples included OpenSSL, OpenSSH Client, sudo, systemd and Python cryptography packages.

Observation: A substantial number of package updates were pending at the time of review. Not every pending update should be assumed to be a security fix. The isolated lab had no external route, so updates were not installed during the assessment.

## 8. Running Services

`systemctl --type=service --state=running --no-pager` reported 31 running service units.

Examples included Avahi, chrony, CUPS, NetworkManager, systemd-resolved, unattended-upgrades and VirtualBox guest utilities.

Observation: Running services are not automatically vulnerabilities. Their necessity should be reviewed in the context of the machine's intended role.
