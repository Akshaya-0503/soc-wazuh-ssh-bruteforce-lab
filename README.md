# Home SOC Lab: SSH Brute-Force Detection with Wazuh 5.0

## Overview
Built a 3-VM SOC lab using VMware to practice log collection, attack simulation, and alert triage.

| VM | IP | Role |
|---|---|---|
| Kali Linux | 192.168.213.131 | Attacker |
| Ubuntu Server 26.04 | 192.168.213.129 | Victim |
| Wazuh 5.0.0 OVA | 192.168.213.130 | SIEM |

## What I Did
1. Deployed Wazuh 5.0 and enrolled Ubuntu agent using an enrollment token.
2. Ran `nmap` recon from Kali and found SSH (port 22) open.
3. Ran `hydra` SSH brute-force and manual failed SSH logins.
4. Detected `Failed authentication attempt - socuser` in Wazuh Threat Hunting.
5. Investigated source IP, user, and rule level; wrote a triage verdict.

## Triage Summary
- **Alert:** Failed authentication attempt - socuser
- **Source IP:** 192.168.213.131 (Kali)
- **Target:** 192.168.213.129 (Ubuntu)
- **Verdict:** True Positive (authorized lab test)
- **MITRE ATT&CK:** T1110 – Brute Force

## Security Note
All passwords, tokens, and secrets have been redacted. This lab was built in an isolated VMware NAT network for educational purposes only.
