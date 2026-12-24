# Exploring Wazuh — TryHackMe Write-Up

- **Platform:** TryHackMe
- **Room:** Exploring Wazuh (`https://tryhackme.com/room/exploringwazuh`)
- **Category:** Blue Team / SIEM & Endpoint Monitoring
- **Difficulty:** Easy
- **Key Skills:** Wazuh Architecture, Agent Inventory, Configuration Assessment, Vulnerability Detection, Log Queries, Dashboards

## 1. Objective
Explore [Wazuh](https://wazuh.com/) as an open-source security monitoring and compliance platform—navigating its manager/agent architecture, inspecting host telemetry, querying events, and reviewing dashboards.

## 2. Architecture & Agent Inspection
- **Manager & Agent Model:** A central Wazuh manager collects, parses, and stores telemetry sent by enrolled endpoint agents (such as Windows and Linux hosts).
- **Agent Status & Inventory:** Checked agent connectivity states and reviewed host metadata (CPU/hardware details, system specs, and IT Hygiene tabs covering installed software and packages).
- **Configuration Assessment:** Reviewed benchmark/compliance scoring (such as CIS-style posture checks) to spot configuration drift.

## 3. Vulnerability Detection, Log Queries & Dashboards
- **Vulnerability Detection:** Audited discovered software vulnerabilities and CVE records across endpoints to prioritize patching.
- **Discover & Event Filtering:** Practiced searching `wazuh-alerts-*` logs across time windows and field filters (such as SSH authentication events via `decoder.name: sshd` and Windows Defender detections).
- **Visualizations & Rules Context:** Built summary views/dashboards and reviewed how decoders extract fields and rule levels (`rule.level`) signal alert criticality.

## 4. Key Takeaways
- Effective SOC triage combines **asset context** (OS, packages, posture) with **event telemetry** so alerts aren't judged in isolation.
- Knowing how decoders parse fields and how rules map to frameworks (like MITRE ATT&CK and compliance baselines) speeds up both investigation and reporting.

## 5. Next Steps
- Practice writing custom detection rules and decoders (for example, in TryHackMe's Wazuh rule-building workflows).
- Correlate endpoint detections with authentication logs during mock SOC L1 investigations.
