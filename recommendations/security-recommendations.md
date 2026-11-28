# Security Recommendations

## 1. Firewall
- Review the intended role of the Ubuntu VM.
- Configure a host firewall with a restrictive inbound policy appropriate to that role.
- Allow only necessary services and verify access after applying changes.
- Review firewall rules periodically.

## 2. Software Updates
- Review the pending package list.
- Prioritise vendor security updates.
- Apply updates through a controlled maintenance process when network access is available.
- Verify update completion and reboot if required by the update process.

## 3. Network Services
- Confirm whether Avahi/mDNS is required for the VM's purpose.
- If not required, plan a controlled configuration change after checking dependencies.
- Reassess listening sockets after changes.

## 4. AppArmor
- Keep appropriate profiles in enforce mode.
- Review complain-mode logs and investigate unconfined applications.
- Test profile changes before applying them to important services.

## 5. Service Management and Monitoring
- Review running services against the system's intended role.
- Disable only services confirmed unnecessary.
- Monitor system logs and repeat periodic assessments.

## Conclusion
These measures can reduce unnecessary exposure and improve the host's security maintenance posture. Changes should be tested and documented.
