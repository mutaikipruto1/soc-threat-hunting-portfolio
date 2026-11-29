# Automated Threat Intelligence & SOC Detection Engineering Lab

# Name: Full Circle Zero

# Linkedln

**Author:** [Your Name] | [LinkedIn URL] | [Location, e.g., Perth, WA]  
**Focus Areas:** SOC Tier 1/2 Triage • Threat Hunting • Detection Engineering • SOAR / Threat Intel Automation

---

## Overview
This repository documents my end-to-end **Security Operations Center (SOC) Home Lab** and ongoing threat hunting investigations. Rather than treating vulnerability news passively, I built an automated **n8n + LLM Threat Intelligence Pipeline** that ingests live security advisories, enriches them with MITRE ATT&CK mappings, and delivers actionable briefs to Discord. I then emulate those exact adversary TTPs inside an isolated **Hyper-V SOC Lab** and engineer custom detection rules in **Security Onion / Elastic Security**.

---

## End-to-End Architecture

```text
[ Security RSS Feeds ] 
         │ (Poll & Deduplicate)
         ▼
[ n8n Automation Pipeline ] ──► [ Gemini LLM (Tier 2 SOC Triage) ] ──► [ Discord Alert Channel ]
                                                                                │
                                                                                ▼ (Purple Team Drill)
[ Kali Linux (10.10.10.10) ] ────(Attack Simulation)────► [ Windows 11 Endpoint (10.10.10.20) ]
         │                                                           │ (Sysmon + Elastic Defend)
         └──────────────(Hyper-V Port Mirroring)──────────────► [ Security Onion 2.4 SIEM ]
                                                                     │
                                                                     ▼
                                                       [ Custom KQL/Sigma Alerts & Cases ]
```

### Core Lab Components & Telemetry Stack

| Component | Role | Technical Implementation |
| :--- | :--- | :--- |
| **Threat Intel Automation** | Ingestion & AI Triage | **n8n** workflow with scheduled polling, cross-feed deduplication, and **Gemini LLM** structured SOC prompt engineering. |
| **SIEM & Network IDS** | Log Analysis & Packet Capture | **Security Onion 2.4** (Elastic Stack, Kibana, Zeek, Suricata) with dedicated Management and Promiscuous Sniffing NICs. |
| **Victim Endpoint** | Host Telemetry & Emulation | **Windows 11** instrumented with **Sysmon** (Event IDs 1, 3, 11, 22), PowerShell Script Block Logging (4104), **Elastic Defend**, and **Atomic Red Team**. |
| **Attacker Machine** | Network & Exploit Simulation | **Kali Linux** isolated on a Hyper-V Internal Switch with Port Mirroring (`Source` -> `Destination`) into Security Onion. |

---

## Threat Hunting & Detection Case Studies

| # | Campaign / Threat | MITRE ATT&CK | Detection Engineered | Report |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **GitDoor & GraphDoor Backdoors** (Operation ShadowCloud) | `T1102.002` (Web Service C2) | Non-browser PowerShell outbound API calls to `://github.com` | [View Report](./investigations/01-gitdoor-c2-t1102/README.md) |
| **02** | **Microsoft Store App Delivering Vinci RAT** | `T1204.002`, `T1053.005`, `T1071.001` | Trojanized `Snipping-Tool.exe` execution, C2 DNS queries (`monkeysholder.info`), & 10-min Scheduled Task | [View Report](./investigations/02-vinci-rat-ms-store/README.md) |

---

## Key Engineering Lessons Learned
* **Telemetry Correlation & Schema Tuning:** Discovered during live rule testing that Windows DNS caching causes repeat lookups to bypass Sysmon Event ID 22 while still logging in **Elastic Defend** (`dns.question.name`), requiring multi-source KQL rules.
* **Network Segmentation & Port Mirroring:** Configured dual-NIC isolation in Hyper-V (`Management-Switch` vs. `Lab-Sniff-Switch`) with source/destination port mirroring to capture east-west attack traffic without exposing lab simulations to the host network.
* **Noise Reduction in Threat Feeds:** Implemented stateful deduplication in n8n to eliminate cross-feed CVE repeats before LLM summarization.
