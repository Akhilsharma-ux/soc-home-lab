# soc-home-lab
SOC lab projects: SSH brute force detection, Linux logging, SIEM notes
# SOC Home Lab

## Project 1: SSH Brute Force Detection (Lab Simulation)

This repository documents my SOC home lab where I simulated and detected SSH brute-force activity on a Linux server.

---

## Environment
- **OS:** Ubuntu Server 24.04 (ARM)
- **Hostname:** soc-lab
- **User:** soc
- **Service:** OpenSSH
- **Logging:** systemd journal (`journalctl`)
- **SIEM Agent:** Splunk Universal Forwarder

---

## Objective
- Understand where SSH authentication logs exist on modern Ubuntu
- Generate controlled SSH authentication failures
- Detect brute-force indicators using Linux logs
- Document findings like a SOC analyst

---

## Attack Simulation (Lab-Only)
A controlled SSH login attempt was performed against the local server using a non-existent user.

```bash
ssh fakeuser@localhost
