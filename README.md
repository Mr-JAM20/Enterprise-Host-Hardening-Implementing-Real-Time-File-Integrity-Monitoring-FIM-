# Enterprise-Host-Hardening-Implementing-Real-Time-File-Integrity-Monitoring-FIM-
Engineered a cross-platform lab deployment using a Linux Wazuh SIEM manager to parse host telemetry, monitor SUID binaries, and execute real-time File Integrity Monitoring (FIM) over remote Windows agents
##  Executive Summary
Deployed an enterprise-grade open-source SIEM (Wazuh) within a virtualized host network architecture to achieve real-time endpoint monitoring, file integrity tracking, and compliance auditing across cross-platform systems (Linux and Windows).
---
## 1. Architecture & Deployment Flow
* **SIEM Manager Node:** Hosted on an internal Linux instance running OpenSearch and the master rule correlation engine.
* **EDR Client Node:** Deployed to a remote Windows 11 host utilizing automated administrative PowerShell onboarding routines.
* **Network Topology:** Interconnected via a host-only NAT infrastructure simulating an isolated corporate network segment.
---
## 2. Configuration & System Hardening
Implemented native environmental best practices within the `ossec.conf` XML structural scheme to audit high-risk administrative runtime paths:
`\`\`xml
<syscheck>
  <directories realtime="yes" check_all="yes" report_changes="yes">%PROGRAMDATA%\Microsoft\Windows\Start Menu\Programs\Startup</directories>
</syscheck>
\`\`\`
* **Engineering Justification:** Leveraging the native Windows `%PROGRAMDATA%` variable ensures universal path translation across distinct operating system build models while completely mitigating pathing read errors.
---
## 3. Proof of Concept: Threat Detection & File Integrity Auditing

### Phase 1: Real-Time Directory Tampering Detection
An administrative simulation targeting a monitored system directory instantly tripped the manager's behavioral ruleset.
### Phase 2: Endpoint Auditing & Metadata Traversal
The centralized SIEM successfully indexed the baseline structural system configuration data, extracting deep localized operating system descriptors like user security identifiers (SIDs).

