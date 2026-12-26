# purple-team-linux-auditd-t1059
A 60-minute Purple Team detection engineering lab for Linux host telemetry (MITRE ATT&amp;CK T1059.004) using custom auditd rules, safe adversary emulation, ausearch/aureport hunting, and false-positive tuning.
# Purple Team Linux Host Telemetry Lab (MITRE ATT&CK T1059.004)

![Platform](https://img.shields.io/badge/Platform-Ubuntu%20%2F%20Debian%20Linux-blue)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-T1059.004-red)
![Tool](https://img.shields.io/badge/Detection-auditd%20%7C%20ausearch%20%7C%20aureport-green)

A reproducible, 60-minute Purple Team detection engineering lab moving beyond authentication logs into **Linux syscall-level telemetry**. This project demonstrates deploying custom `auditd` rules, simulating safe Unix shell execution and staging behaviors, validating detections via `ausearch`/`aureport`, and documenting production noise-tuning trade-offs.

---

## 🎯 Lab Objectives

- **Blue Team (Detection Engineering):** Write and load custom `auditd` rules monitoring `execve` syscalls and sensitive staging/persistence paths (`/tmp`, `/etc/cron.d`, `/root/.ssh`).
- **Red Team (Adversary Emulation):** Execute a benign, isolated shell script simulating staging and basic system reconnaissance (`MITRE ATT&CK T1059.004`).
- **Threat Hunting & Validation:** Correlate process execution (`UID`, `PPID`, `syscall`, path) using `ausearch` and `aureport`.
- **Tuning & Cleanup:** Analyze alert volume/noise from broad `execve` logging and restore the host to a clean state.

---

## 🛠️ Prerequisites

- Ubuntu/Debian-based Linux **Virtual Machine** (with `sudo` privileges).
  > *Note: Minimal containers often restrict kernel audit netlink rules; a full VM is recommended for live rule loading.*

---

## ⏱️ 60-Minute Lab Breakdown

| Time | Phase | Objective |
| :--- | :--- | :--- |
| **0–10 min** | Setup & Baseline | Install and enable `auditd`, verify active kernel auditing. |
| **10–25 min** | Detection Engineering | Deploy custom `auditd` rules for `execve` and file-watch paths. |
| **25–40 min** | Red Simulation | Run benign-safe T1059.004 staging and recon emulation. |
| **40–50 min** | Blue Hunt & Verify | Query keyed events with `ausearch` / `aureport` to prove detection. |
| **50–60 min** | Tuning & Cleanup | Evaluate false-positive noise, remove lab artifacts, restore baseline. |

---

## 🚀 Step-by-Step Execution

### Phase 1: Install & Baseline

```bash
sudo apt-get update && sudo apt-get install -y auditd audispd-plugins
sudo systemctl enable --now auditd
sudo systemctl status auditd --no-pager
sudo auditctl -s
```
> Verify `enabled 1` appears in the `auditctl -s` output.

### Phase 2: Deploy Custom `auditd` Rules

Create `/etc/audit/rules.d/99-purple-t1059.rules` to capture 64-bit process execution and watch staging/persistence directories:

```bash
cat <<'EOF' | sudo tee /etc/audit/rules.d/99-purple-t1059.rules
-D
-b 8192
-f 1

# Track 64-bit process execution (correlate with TTY/UID during triage)
-a always,exit -F arch=b64 -S execve -k purple_execve

# Watch staging/dropper paths & cron/SSH persistence surfaces
-w /tmp -p wa -k purple_staging
-w /etc/cron.d -p wa -k purple_persist
-w /root/.ssh -p wa -k purple_ssh_persist
EOF

sudo augenrules --load
sudo auditctl -l | tail -n 20
```

### Phase 3: Safe Adversary Emulation (T1059.004)

Simulate a staged dropper and basic reconnaissance in `/tmp` without altering real system configurations or credentials:

```bash
mkdir -p /tmp/purple_sim
cat <<'EOF' > /tmp/purple_sim/recon_sim.sh
#!/usr/bin/env bash
id
uname -a
ls -la /tmp/purple_sim
EOF
chmod +x /tmp/purple_sim/recon_sim.sh
/bin/bash /tmp/purple_sim/recon_sim.sh
```

### Phase 4: Hunt, Correlate & Prove Detection

Query the audit logs for keyed hits generated during the simulation:

```bash
# View raw recent execve hits
sudo ausearch -k purple_execve -ts recent --raw | tail -n 25

# Summary report of all rule keys triggered
sudo aureport -k --summary -ts recent

# Interpreted staging hits showing UID, PPID, and file paths
sudo ausearch -k purple_staging -i | tail -n 30
```

### Phase 5: Tuning & Cleanup

Verify persistence watches, remove the simulation script and custom rule file, and reload clean baseline rules:

```bash
sudo ausearch -k purple_persist -i | tail -n 20
rm -rf /tmp/purple_sim
sudo rm -f /etc/audit/rules.d/99-purple-t1059.rules
sudo augenrules --load
sudo auditctl -s
```

---

## 📊 Key Findings & Tuning Takeaways

1. **Broad `execve` is noisy in production:** Logging every 64-bit `execve` syscall generates high log volume from routine cron jobs and system daemons.
2. **Context makes triage practical:** Pairing syscall keys (`-k purple_execve`) with `uid`/`auid`, `ppid`, and targeted file watches (`/tmp`, `/etc/cron.d`, `/root/.ssh`) dramatically speeds up alert investigation.
3. **Production hardening path:** Scope `execve` rules down by excluding known noisy service accounts (`-F auid!=unset -F auid>=1000`) and forwarding logs to a SIEM (e.g., Wazuh, Splunk, Elastic).

---

## 📸 Evidence & Screenshots
- `<img width="4096" height="3072" alt="systemctl" src="https://github.com/user-attachments/assets/01a73c99-e238-477e-9bf5-91c0639793df" />'
 — `systemctl status auditd` and `auditctl -s` showing `enabled 1`.
- `<img width="4096" height="3072" alt="auditctl" src="https://github.com/user-attachments/assets/6a4fc1b4-14cd-4999-95ef-355d41311356" />'
 — Custom rule file and loaded `auditctl -l` output.
- `<img width="4096" height="3072" alt="etc" src="https://github.com/user-attachments/assets/e6e75879-587c-4891-abf5-4fc0d9492501" />'
 — Execution of `/tmp/purple_sim/recon_sim.sh`.
- `<img width="1280" height="960" alt="table" src="https://github.com/user-attachments/assets/c39867ba-f88f-425d-bb50-9d0e9fa256f4" />'
 — `aureport -k --summary` and interpreted `ausearch -i` record.
- `<img width="1280" height="960" alt="ausearch1" src="https://github.com/user-attachments/assets/d1d2379b-18ff-425b-b81d-2b88526c8d2d" />' '<img width="1280" height="960" alt="ausearch2" src="https://github.com/user-attachments/assets/bf02b84e-b50b-4fac-9a1c-d4be7cbe8e6f" />'

 — Before/after triage comparison and verified rule cleanup.

---

## 📄 Disclaimer
All commands and scripts in this repository are strictly benign and intended for educational detection engineering inside isolated, authorized lab environments.
