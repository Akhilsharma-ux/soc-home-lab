# Incident Report: SSH Brute Force (Lab Simulation)

## Summary
Multiple failed SSH authentication attempts were detected for an invalid user on the Ubuntu server `soc-lab`. The activity matches brute-force credential guessing behavior.

---

## System Details
- **Hostname:** soc-lab
- **Operating System:** Ubuntu Server 24.04
- **Service:** OpenSSH (sshd)
- **Log Source:** systemd journal

---

## Detection
The following command was used to identify authentication failures:

```bash
sudo journalctl -u ssh | grep "Failed"
