# [Your Name]
### Systems Administrator | Transitioning to Security & Cloud Engineering

I am an active systems administrator leveraging an infrastructure background to transition into security engineering and cloud security operations. I use this profile to host individual, production-grade security tools and document my hands-on technical validation.

---

## Active Labs and Roadmap

I organize my technical progression into functional engineering pillars. As these labs move from concept to verified code, they are broken out into separate, dedicated repositories.

### 1. Host Forensics and Secure Automation (PowerShell)
* **Windows Live-Response Triage Engine (Active):** Developing an autonomous module to harvest volatile endpoint artifacts (active network sockets, process lineage, persistence keys) into an integrity-hashed forensic bundle.
* **Local Identity Drift Monitor (In Progress):** Constructing a script to establish a local administrators baseline across endpoints and alert on unauthorized group modifications.

### 2. Threat Hunting and Telemetry Parsing (KQL)
* **MITRE ATT&CK Query Suite (Active):** Engineering a centralized library of Kusto Query Language detections mapped directly to enterprise threat vectors.
* **Target Milestones:** Validation queries for Event Log Clearing (Defense Evasion) and Administrative Share Abuse (Lateral Movement).

### 3. Cloud Infrastructure and Automation (Python & IaC)
* **Threat Intel Enrichment Tool (Planned):** Designing a Python CLI utility to ingest indicators of compromise (IoCs), query public threat intelligence APIs, and output structured JSON mitigation payloads.

---

## Lab Environment Architecture

To ensure all scripts and queries handle real enterprise conditions, code is built and tested against a dedicated hybrid infrastructure:

* **Directory Services:** Windows Server 2022 Domain Controller simulating an enterprise Active Directory forest.
* **Telemetry Control:** Advanced PowerShell Script Block Logging (Event ID 4104) and Windows Command Line Auditing (Event ID 4688) enabled to analyze execution footprints.

---

## Technical Core

* **Automation & Scripting:** PowerShell, Python, Bash
* **Data & Telemetry:** KQL (Kusto Query Language), JSON, CSV parsing
* **Core Domains:** Least Privilege Enforcement, Log Aggregation, Configuration Drift Detection, Git Version Control

## Contact
* LinkedIn: [link]
* Email: [email]
