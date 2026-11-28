# Assessment Methodology

## Approach
A structured, non-destructive assessment was performed against the Ubuntu VM from Kali Linux within the isolated VirtualBox Internal Network.

## Tools
| Tool | Purpose |
|---|---|
| Kali Linux | Assessment workstation |
| Ubuntu | Target system |
| Nmap | Host discovery and port assessment |
| `ip` | Network interface inspection |
| `ss` | Listening socket inspection |
| `systemctl` | Service state inspection |
| UFW, nftables, iptables | Firewall configuration inspection |
| AppArmor utilities | Mandatory access-control status |
| `apt` | Available package update review |
| VirtualBox | Isolated lab environment |

## Phases
1. Verify lab network and VM addressing.
2. Discover the Ubuntu target.
3. Assess TCP ports.
4. Assess selected UDP port 5353.
5. Inspect local listening sockets and service ownership.
6. Review running services and enabled service units.
7. Inspect firewall configuration and AppArmor status.
8. Review available package updates.
9. Analyse observations and prepare defensive recommendations.

## Limitations
- One Ubuntu VM was assessed.
- The UDP assessment was limited; it was not a comprehensive UDP scan.
- The scan results are a snapshot in time.
- No exploitation, credential testing or destructive testing was performed.
- The isolated network had no external route, so package installation/update could not be completed during this assessment.
