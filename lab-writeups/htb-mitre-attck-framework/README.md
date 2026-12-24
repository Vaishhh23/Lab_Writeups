# MITRE ATT&CK Framework — HTB Academy Write-Up

- **Platform:** Hack The Box Academy
- **Module:** MITRE ATT&CK Framework (Mini-Module)
- **Badge Earned:** Matrix Operative
- **Category:** Defensive / SOC Fundamentals
- **Difficulty:** Easy

## 1. Overview
Completed the **MITRE ATT&CK Framework** mini-module on Hack The Box Academy, earning the **Matrix Operative** badge. The module focuses on understanding how real-world adversary behavior is structured into a shared reference model for detection, triage, threat intelligence, and incident response.

## 2. Core Concepts Covered
- **Matrix Structure:** Organizing adversary behavior into a standardized knowledge base so blue teams, red teams, and threat intel analysts share the same vocabulary.
- **Tactics (The "Why"):** High-level adversary goals across the intrusion lifecycle (e.g., Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Defense Evasion, Impact).
- **Techniques & Sub-techniques (The "How"):** Specific methods used to achieve a tactic, along with context on procedures, groups, and software.
- **Defensive Alignment:** Connecting observed behaviors to log sources, detection rules, and mitigations rather than relying only on static indicators.

## 3. Practical SOC & Detection Applications
- **Alert Triage & Context:** Mapping suspicious alerts to tactics/techniques to judge severity and likely next steps during an investigation.
- **Coverage & Gap Analysis:** Comparing existing SIEM/EDR rules against the ATT&CK matrix to spot blind spots before an incident escalates.
- **Threat Hunting & CTI:** Pivoting from threat reports or campaigns into targeted log searches across endpoints, authentication events, and network telemetry.
- **Purple Team / Validation:** Checking whether preventive controls and detections actually trigger when a technique is simulated.

## 4. Key Takeaways
- Indicators of Compromise (IoCs) change quickly; mapping to **TTPs (Tactics, Techniques, and Procedures)** builds more durable detection habits.
- A framework is only as useful as the telemetry behind it—knowing *which* logs support a technique matters just as much as memorizing IDs.

## 5. Next Steps
- Apply ATT&CK mappings while writing SIEM queries (e.g., Splunk SPL or Elastic/KQL) and reviewing Windows/Active Directory authentication logs.
- Cross-reference lab findings directly against [MITRE ATT&CK](https://attack.mitre.org/) during future incident response practice.
