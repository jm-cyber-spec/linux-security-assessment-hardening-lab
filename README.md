# Linux Security Assessment and Hardening Lab

## Project Overview

This project documents a hands-on Linux security assessment using Kali Linux and Metasploitable2 in a controlled virtual lab environment.

The objective is to develop practical cybersecurity skills in network service discovery, Linux security configuration review, identification of potential security weaknesses, and defensive hardening recommendations.

## Objectives
* Identify exposed network services using Nmap
* Understand Linux users, groups, file permissions, and privilege separation.
* Identify potential security risks associated with insecure configurations.
* Develop practical Linux hardening recommendations.
* Document findings through evidence-based security reporting.

## Lab Environment
 * **Virtualization:** Oracle VirtualBox
 * **Analyst system:** Kali Linux (`192.168.56.101`)
   - Adapter 1: NAT
   - Adapter 2: Host-Only
 * **Target system:** Metasploitable2 (`192.168.56.104`)
   - Host-Only network
 * **Target Operating System:** Ubuntu 8.04 LTS (Hardy Heron)

The Metasploitable2 target was isolated from external networks. Kali Linux was used for network scanning and security assessment activities.

See [Lab Setup](lab-setup.md) for setup instructions and network configuration.

## Tools
* Nmap — Network and service discovery.
* Linux command-line utilities — System inspection and permission checks.
* Oracle VirtualBox — Virtual lab environment.

Additional tools will be documented when their use in this project is confirmed.

## Project Structure
* [Lab Setup](lab-setup.md) — Virtual Lab setup and network configuration.
* [Security Findings](findings.md) — Security observations, supporting evidence, impact, and verification limitations.
* [Hardening Recommendations](hardening-recommendations.md) — Recommended defensive improvements and remediation priorities.
* [Commands Used](commands-used.md) — Commands executed during the assessment and their purposes.
* [Scan results](scans) — Saved Nmap scan outputs
* [Screenshots](screenshots) — Supporting visual evidence.

## Methodology
* Establish the lab environment and define the assessment scope.
* Identify the target and enumerate exposed network services.
* Review relevant Linux security settings and permissions where access permits.
* Document observations with supporting evidence.
* Evaluate potential impact and recommend defensive controls.
* Plan future remediation validation and documentation.

## Scope and Safety

All assessment activities are intended for an authorized local virtual lab.

Metasploitable2 is intentionally vulnerable and must be isolated from untrusted networks. Assessment activities must remain within the defined lab scope.

## Findings and Results

The assessment documented security observations relating to:
- Telnet service exposure.
- Authentication and password policy configuration.
- Excessive network service exposure.
- Potentially outdated software components.
- User privileges and privilege separation.
- Linux security hardening baseline.

Network scanning, local configuration inspection, package-version verification, and security-advisory comparisons were performed within the controlled lab.

Findings include supporting evidence, security implications, recommended defensive improvements, and verification limitations.

See [Security Findings](findings.md) and [Hardening Recommendations](hardening-recommendations.md).

No exploitation or remediation was performed as part of the documented assessment.

## Current Status

**Status:** Security assessment and supporting documentation completed within the defined assessment scope (F-01—F-06).

### Completed

- Network discovery and service-version enumeration.
- Legacy service exposure and authentication configuration assessment.
- File permissions, privileged group membership and service runtime privilege assessment.
- Installed software version verification and selected vendor security advisory comparisons.
- Operating system, kernel, firewall , network forwarding, logging and log rotation baseline assessment.
- Supporting evidence collection and review, including file integrity verification for selected exported evidence.
- Documentation of findings, severity classifications, evidence confidence and assessment limitations.
- Review of command documentation and defensive hardening recommendations.

### Assessment Limitations and Future Work

- Further verification of effective authentication behavior and SSH key security.
- Additional investigation of unconfirmed software vulnerability applicability.
- Further assessment of privilege-related exploitability where appropriate.
- Verification of security control persistence and effectiveness.
- Controlled implementation and post-hardening validation of recommend security measures, if undertaken. 

The repository represents a completed defensive security assessment within the defined scope. No exploitation or remediation was performed as part of the documented assessment.

## Learning Outcomes

This project aims to demonstrate a structured approach to security assessment, risk communication, Linux security fundamentals, defensive hardening, and evidence-based technical documentation.
