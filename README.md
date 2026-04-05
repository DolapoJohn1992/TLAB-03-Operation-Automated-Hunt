# 🛡️ Operation Automated Hunt
**Portfolio Artifact:** `incident_response.py` | **Topic:** Security Automation & Log Analysis

## 🎯 Mission Objective
Automate the detection of brute-force attacks by interrogating system security logs. This project involves a Python-based incident response script that identifies malicious actors and exports them into a machine-readable format for threat intelligence sharing.

## 🛠️ Technical Stack
* **Environment:** Ubuntu 22.04 LTS
* **Language:** Python 3.10+
* **Libraries:** `subprocess` (System calls), `json` (Data structuring)
* **Linux Tools:** `grep` (Pattern matching)

## 🔍 How it Works
1. **Log Interrogation:** The script executes a `subprocess` call to `grep` for "Failed password" attempts within `/var/log/titan_sim/auth_sim.log`.
2. **Data Parsing:** Raw output is parsed to isolate the attacker's IP address (located at index 10 of the log string).
3. **Structured Alerting:** Extracted IPs are deduplicated and exported into `threat_report.json` as a structured security alert.

## 📊 Artifacts
* `incident_response.py`: The core automation logic.
* `threat_report.json`: The generated JSON alert containing identified threat actors.

## ✅ Accomplishments
* Successfully automated manual log review processes.
* Demonstrated proficiency in Python-to-Linux system integration.
* Built a repeatable workflow for generating standardized threat intelligence reports.
