# Network Security Monitoring & Intrusion Detection Lab

**Oluwatobi “Tobi” Bright-Awonuga**  
Independent project · June–August 2026

**Evidence:** Independent lab case study with a conceptual workflow. Original topology, configurations, rules, and alert records are not included.

## Overview

I designed and configured a network security lab using Cisco routers, pfSense firewalls, SIEM technology and IDS/IPS solutions to monitor traffic across multiple subnets. The project explored defense-in-depth through simulated security events, detection and remediation.

## Areas explored

- Configured networking and firewall components in a lab environment.
- Investigated simulated malicious traffic and refined intrusion detection rules.
- Performed vulnerability assessments and validated remediation efforts.
- Documented a defense-in-depth approach to improve incident response readiness.

**Technologies and skills:** Cisco networking, pfSense, TCP/IP, SIEM, IDS/IPS, network security, vulnerability management, incident response and security operations.

## Conceptual workflow

The diagram summarizes the defensive workflow rather than depicting a verified network topology.

```mermaid
flowchart LR
    A[Lab subnets] --> B[Firewall and traffic monitoring]
    B --> C[IDS / IPS and SIEM]
    C --> D[Investigate alerts]
    D --> E[Remediate and validate]
```

## Reference

- [pfSense firewall documentation](https://docs.netgate.com/pfsense/en/latest/firewall/index.html)

## Implementation focus

- Monitored TCP/IP traffic across multiple lab subnets and investigated alerts using SIEM log analysis.
- Tested and refined IDS/IPS detection rules for simulated common attack patterns, including port scanning and brute-force attempts.
- Reviewed lab vulnerabilities and configurations, verified remediation, and documented a defense-in-depth playbook.

## Repository scope

This repository contains a project case study. Original lab configuration, topology, detection rules, packet captures and alert records are not included.

---

[View my professional portfolio](https://tobibright.pages.dev/#work) · [GitHub profile](https://github.com/1tobibright)
