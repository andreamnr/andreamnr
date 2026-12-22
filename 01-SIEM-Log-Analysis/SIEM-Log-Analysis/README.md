# Incident Triage Report: [Alert Name / TryHackMe Room Title]

* **Context:** Simulated SOC Lab (TryHackMe – [Room Name])
* **Date:** YYYY-MM-DD
* **Analyst:** [Your Name]
* **Tools Used:** [e.g., Splunk, Wireshark, VirusTotal, CyberChef]
* **Verdict:** True Positive / False Positive | **Severity:** Low / Medium / High / Critical

---

## 1. Executive Summary
*2–3 sentences summarizing what triggered the alert, what actually happened, and the recommended action (e.g., isolate host, block IP, or close as benign).*

## 2. Alert Details & Initial Triage
* **Rule / Alert Triggered:** [e.g., Multiple Failed Logins Followed by Success]
* **Source IP / Host:** `192.168.x.x` (`WORKSTATION-01`)
* **Destination IP / Domain:** `10.10.x.x` / `malicious-example[.]com`
* **User Account:** `j.doe`

## 3. Investigation & Evidence
*Walk through how you validated the alert using logs, packet captures, or threat intel.*
* **Query / Filter Used:**
  ```spl
  index=security EventCode=4625 OR EventCode=4624 src_ip="192.168.x.x"
  ```
* **Key Findings:**
  * [Finding 1 — e.g., 142 failed logon attempts in 3 minutes followed by a successful login.]
  * [Finding 2 — e.g., Suspicious PowerShell encoded command executed immediately after login.]
* **Threat Intelligence Enrichment:**
  * Checked IP/hash against VirusTotal / AbuseIPDB: [Result].

    <img width="1004" height="487" alt="image" src="https://github.com/user-attachments/assets/009e6121-b595-4263-9d7b-fb175c406be1" />


## 4. Indicators of Compromise (IOCs)

| Type | Value (Defanged) | Context |
| :--- | :--- | :--- |
| IPv4 | `203.0.113[.]45` | External C2 / Brute-force source |
| Hash (SHA256) | `e3b0c442...` | Dropped payload (`update.exe`) |
| Domain | `evil-login[.]net` | Phishing redirect URL |

## 5. MITRE ATT&CK Mapping
* **Tactic:** [e.g., Credential Access (TA0006)]
* **Technique:** [e.g., Brute Force (T1110)]

## 6. Containment & Escalation Actions
* **Immediate Actions Taken / Recommended:** [e.g., Reset user password, revoke active sessions, block source IP at perimeter firewall.]
* **Escalation Decision:** [e.g., Escalated to Tier-2 Incident Response due to confirmed post-exploitation command execution.]

## 7. Lessons Learned
* **Immediate Actions Taken / Recommended:** [e.g., Reset user password, revoke active sessions, block source IP at perimeter firewall.]
* **Escalation Decision:** [e.g., Escalated to Tier-2 Incident Response due to confirmed post-exploitation command execution.]
