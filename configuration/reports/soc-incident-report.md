# SOC L1 Incident Investigation Report

## 1. Project Overview
**Project:** SSH Brute-Force Detection and Investigation  
**SIEM:** Wazuh 5.0.0  
**Operating System:** Ubuntu Server 24.04.5 LTS  
**Agent:** ubuntu-soc-lab (ID: 001)

## 2. Objective
To simulate repeated SSH authentication failures, collect authentication logs and investigate the activity using Wazuh.

## 3. Lab Environment
- Windows 11 host machine
- VMware Workstation
- Ubuntu Server VM
- Wazuh Manager and Dashboard
- Fail2ban SSH jail

## 4. Investigation Evidence
Controlled SSH login failures were generated using two test usernames.

| Test username | Source IP | Failed attempts observed |
|---|---|---:|
| lab_invalid_user | 192.168.5.128 | 3 |
| lab_test_user | 192.168.5.1 | 3 |

The Ubuntu `/var/log/auth.log` file confirmed the failed authentication records.

## 5. Findings
- SSH service process: sshd.
- Repeated failed authentication attempts were observed.
- No successful login was observed for the two test usernames in the reviewed records.
- Root SSH login was configured as disabled.
- Fail2ban SSH jail was active.
- Fail2ban currently reported zero failures and zero banned IPs in its jail counters.

## 6. Incident Classification
Controlled SSH brute-force-like activity simulation in an isolated lab environment.

This was a planned test, not a confirmed external attack.

## 7. Recommendations
- Prefer SSH key-based authentication.
- Keep root SSH login disabled.
- Configure and validate Fail2ban monitoring.
- Restrict SSH access using firewall rules where appropriate.
- Monitor authentication logs regularly.

## 8. Conclusion
This project provided practical experience in SSH authentication monitoring, Linux log investigation, Wazuh SIEM event analysis and Fail2ban configuration.

**Note:** A specific Wazuh alert rule ID and severity were not verified for the reviewed events.
