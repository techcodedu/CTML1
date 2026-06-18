<div align="center">

# 🛡️ Cyber Threat Monitoring Level I

### TESDA Institutional Qualification (Non-TR)

![Duration](https://img.shields.io/badge/Duration-15%20Days-blue?style=for-the-badge)
![Hours](https://img.shields.io/badge/Hours-8%2FDay-green?style=for-the-badge)
![Mode](https://img.shields.io/badge/Mode-Fully%20Online-purple?style=for-the-badge)
![Assessment](https://img.shields.io/badge/Assessment-Institutional-orange?style=for-the-badge)

*Institutional assessment only. No national assessment.*

</div>

---

## 📅 Daily Schedule

| 🕐 Block | 💻 Mode | 📋 What Happens |
|---|---|---|
| 🌅 **Morning** | 🎥 Live (Google Meet / Zoom) | Lecture + Demonstration |
| 🌇 **Afternoon** | 📚 Self-paced (Google Classroom) | Activity + Pre-recorded Video + Submission |

---

## 🎯 Core Competencies

### 1️⃣ Monitor and Report Cyber Threats
🔔 Check alerts • 🛠️ Check security tool status • 🔍 Manual verification • 📌 Case follow-up • 📝 Alert reporting

### 2️⃣ Conduct Vulnerability Scanning
📆 Plan scans • 🖥️ Scan assets • 📊 Report findings

---

## 🧰 Tools & Lab

| Tool | Purpose |
|---|---|
| 💿 **VMware Player** | Virtual lab host |
| 🪟 **Windows 10** | Client endpoint |
| 🖥️ **Windows Server 2022** | Domain Controller / AD |
| 🔥 **pfSense** | Firewall + IDS (Suricata) |
| 🐧 **Ubuntu Server** | Hosts Wazuh SIEM |
| 🛡️ **Wazuh** | SIEM / log monitoring |
| 🐉 **Kali Linux** | Safe test traffic |
| 📊 **Sysmon** | Detailed Windows logs |
| 🔎 **Nmap / OpenVAS / Nessus** | Vulnerability scanning |

> 🌐 **Lab Topology:** `pfSense → Windows Server (DC) ↔ Windows 10 (Client)` — all inside VMware.

### 💻 PC Minimum
🧠 8 GB RAM • 💾 100 GB free disk • ⚙️ Virtualization enabled • 📡 10 Mbps internet

---

## 📚 Week 1 — Lab Setup & Basics

| 📌 Day | 🌅 Morning (Live) | 🌇 Afternoon (Self-paced) |
|:---:|---|---|
| **1** | 🎓 Orientation • OSH • SOC analyst role | 💿 Install VMware → 📸 screenshot |
| **2** | 🖥️ Install Windows Server 2022 + AD | 👥 Create 5 AD users → 📸 screenshot |
| **3** | 🪟 Install Windows 10 • Join domain • Audit logs | 🔗 Join domain → 📸 Event Viewer |
| **4** | 🔥 Install pfSense • Configure WAN/LAN • Rules | 🚫 Create block rule + 📝 short note |
| **5** | 📖 Threats, Vulnerabilities, CIA Triad, MITRE ATT&CK | ✅ SANS quiz + 📰 news article post |

---

## 🔔 Week 2 — Alerts & Reporting

| 📌 Day | 🌅 Morning (Live) | 🌇 Afternoon (Self-paced) |
|:---:|---|---|
| **6** | 📊 Windows Event Viewer + Sysmon | ⚠️ Trigger failed logins → 📤 export logs |
| **7** | 🚨 Enable Suricata + trigger alerts via Nmap | 📋 Capture 5 alerts in log template |
| **8** | 💚 Check Defender, pfSense, log health | ✅ Build 10-item Health Checklist |
| **9** | 🔍 Triage: True vs. False Positive | 📝 Triage 3 simulated alerts |
| **10** | ✍️ Writing an alert report | 📄 Write Alert Report + peer review |

---

## 🎯 Week 3 — Hunting, SIEM, Scanning, Final

| 📌 Day | 🌅 Morning (Live) | 🌇 Afternoon (Self-paced) |
|:---:|---|---|
| **11** | 🕵️ Threat hunting demo (EICAR, tasks, PowerShell) | 🔍 Find 5 planted clues → Hunt Report |
| **12** | 🛡️ What is SIEM • Install Wazuh • Deploy agents | ⚙️ Install Wazuh + 5 queries + comparison |
| **13** | 📆 CVSS • Vulnerability vs. Exploit • Scan planning | 🗓️ Build 1-week scan calendar |
| **14** | 🔎 Nmap + OpenVAS/Nessus authenticated scan | 🖥️ Run scans + list top 5 vulns |
| **15** | 🏆 **Final Assessment** — Live demo + Oral defense | 📦 Submit Capstone Portfolio |

---

## 📤 Submissions

| 📌 Day | 📎 Output |
|:---:|---|
| 1 | 💿 VMware install screenshot |
| 2 | 👥 AD + 5 users screenshot |
| 3 | 🔗 Domain join + audit logs |
| 4 | 🔥 pfSense rule + note |
| 5 | ✅ Quiz + article post |
| 6 | 📊 Sysmon EVTX file |
| 7 | 🚨 5 Suricata alerts |
| 8 | 💚 Health Checklist |
| 9 | 🔍 Triage notes (3 alerts) |
| 10 | 📝 Alert Report + peer review |
| 11 | 🕵️ Threat Hunt Report |
| 12 | 🛡️ Wazuh + comparison note |
| 13 | 📆 Scan calendar |
| 14 | 🔎 Scan results + top 5 vulns |
| 15 | 🏆 Capstone Portfolio |

---

## 🧩 Basic Competencies (Embedded)

| 🎯 Competency | 📍 Where It Shows Up |
|---|---|
| 💬 Workplace communication | Daily stand-up, alert escalation drills |
| 🤝 Work with others | Peer review, group SOC simulation |
| 🧠 Solve routine problems | Alert triage, root-cause labs |
| 🪞 Self-management | Daily learning journal |
| 💡 Support innovation | "Improve this workflow" reflections |
| 📚 Access & maintain info | MITRE ATT&CK, CVE, NVD research |
| 🦺 OSH | Ergonomics, credential handling |
| 🌱 Environmental standards | VM power-saving, e-waste discussion |
| 🚀 Entrepreneurial mindset | "Pitch your MSSP" group activity |

---

## 📊 Assessment Breakdown

| 🧪 Component | 📈 Weight |
|---|:---:|
| 🧰 Lab submissions (Days 1–7) | **20%** |
| 🚨 Alert triage & report | **20%** |
| 🔎 Vulnerability assessment report | **20%** |
| 📦 Capstone portfolio | **15%** |
| 🎤 Practical demo (Day 15) | **20%** |
| 🙋 Participation | **5%** |
| **🏆 TOTAL** | **100%** |

> ✅ **Passing mark:** 75% — *Competent* / *Not Yet Competent* per TESDA standards.

---

<div align="center">

🛡️ *Prepared for Cyber Threat Monitoring Level I — Institutional Qualification*
📡 *15 Days • Fully Online • Blended Synchronous + Asynchronous*

</div>
