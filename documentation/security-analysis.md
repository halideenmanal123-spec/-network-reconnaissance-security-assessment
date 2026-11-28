# Security Analysis and Risk Assessment

## Overview
The assessment identified areas for improvement and existing protections. The ratings below are preliminary lab-priority indicators, not formal CVSS scores or results of a full vulnerability assessment.

| ID | Observation | Preliminary priority |
|---|---|---|
| F01 | UFW inactive; no filtering rules displayed in inspected firewall output | Medium |
| F02 | 292 package updates pending, including security-sensitive packages | High — review promptly |
| F03 | Avahi listening on UDP/5353 on all interfaces | Low / review necessity |
| F04 | Some AppArmor profiles in complain or unconfined mode | Review |
| F05 | 31 service units running | Informational; review necessity |

## Positive observations
- The target was assessed within an isolated VirtualBox Internal Network.
- All 65,535 TCP ports were reported closed by the scan.
- AppArmor was loaded, with 161 profiles in enforce mode.
- DNS and CUPS sockets observed in the local socket listing were bound to loopback.

## Interpretation and limitations
Closed TCP ports do not prove the absence of vulnerabilities. The UDP result for port 5353 was inconclusive from the remote scan. The firewall commands inspected do not rule out every possible security control. Package updates were identified but not installed during this assessment.

## Overall assessment
The host had useful protections, particularly AppArmor, but firewall policy and pending updates warrant attention. The results provide a baseline snapshot, not a certification that the system is secure.
