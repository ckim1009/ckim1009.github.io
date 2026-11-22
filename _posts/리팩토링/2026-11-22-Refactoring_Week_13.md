---
title: Refactoring Week 13
description: Refactoring
author: Cheongu Kim
date: 2026-11-22 22:00:00 +0900
categories: [Refactoring]
tags: [Refactoring]
pin: true
math: true
mermaid: true

---

# CERT (Computer Emergency Response Team)

## 1. Key Characteristics of CERT

A CERT focuses on active incident response and damage mitigation.

- Evidence Preservation: Preserve logs, system artifacts, and network traffic for forensic investigation.
- Continuous Readiness: Monitor threats, prevent incidents, and prepare for emerging attacks.
- Information Sharing: Exchange threat intelligence and incident findings with relevant organizations.
- Proactive Security: Identify vulnerabilities and reduce security risks before incidents occur.

## 2. Roles and Responsibilities

A CERT operates as an emergency response team for cybersecurity incidents.

### During Normal Operations

- Support security monitoring and incident detection.
- Identify vulnerabilities in systems and web applications.
- Conduct security assessments and preventive inspections.
- Provide internal security training.
- Prepare incident response procedures.

### During Security Incidents

- Investigate and contain active threats.
- Analyze attack methods and affected systems.
- Preserve digital evidence.
- Coordinate recovery activities.
- Prepare incident reports and recommend improvements.

For example, a CERT may assess a company's web application for vulnerabilities before attackers exploit them.

## 3. Incident Response Procedure

### Step 1. Incident Reporting

Report the incident to the relevant authorities as soon as possible.

- Reporting requirements depend on the type of incident and applicable laws.
- Personal data breaches generally require notification within 72 hours under applicable personal information protection rules, subject to specific conditions and exceptions.
- Certain financial-sector incidents and credit information breaches may trigger additional reporting obligations.

### Step 2. Immediate Containment

Take immediate action to prevent further damage.

- Isolate compromised systems.
- Block malicious IP addresses and domains.
- Disable compromised accounts.
- Prevent further data leakage.

For publicly listed companies, incident disclosure may also affect stock prices and investor confidence. Timely containment and appropriate disclosure procedures are therefore important.

### Step 3. Response Planning

Establish a response strategy based on the available evidence.

- Identify how the incident occurred.
- Determine the current scope of damage.
- Collect relevant logs and system artifacts.
- Review suspicious activities before the incident.
- Check for malware execution and communication with malicious infrastructure.
- Plan forensic investigations and recovery activities.

### Step 4. Evidence and Root Cause Analysis

Analyze collected data to identify the root cause.

- Examine network traffic and system logs.
- Analyze malicious files and processes.
- Trace the initial access vector.
- Identify lateral movement and data exfiltration.
- Determine the affected systems and accounts.

### Step 5. Follow-up Actions and Reporting

Document the entire incident and response process.

- Prepare a report based on the five Ws and one H.
- Record the incident timeline in detail.
- Document actions taken at each stage.
- Explain the root cause, impact, and recovery status.
- Recommend measures to prevent recurrence.

Incident reports are generally more detailed than routine security monitoring reports.

### Step 6. Information Sharing and Improvement

Use the investigation results to strengthen security.

- Share relevant threat intelligence with authorized organizations.
- Update detection rules and security policies.
- Improve incident response procedures.
- Conduct additional security assessments and training.

## 4. Security Monitoring vs. CERT

| Category | Security Monitoring (SOC) | CERT |
|---|---|---|
| Primary focus | Continuous monitoring | Incident response |
| Main activity | Analyze security events | Investigate and handle incidents |
| Workflow | Routine and operational | Incident-driven |
| Prevention | Detect suspicious activity | Assess vulnerabilities and reduce risks |
| Response | Alert and initial triage | Containment, investigation, and recovery |
| Output | Security alerts and monitoring reports | Incident reports and recovery plans |

A SOC continuously monitors security events through dashboards and monitoring systems. Analysts determine whether detected events are legitimate activity or potential attacks.

A CERT takes a more active role when incidents occur. It investigates the attack, coordinates containment and recovery, and works to prevent recurrence.

The two teams complement each other rather than operate independently.

## 5. Major CERT-Related Organizations in South Korea

### 5.1 KISA (Korea Internet & Security Agency)

Primary scope: Private-sector cybersecurity and internet services.

- Receives and supports responses to cybersecurity incident reports.
- Provides technical assistance to affected organizations.
- Investigates attack vectors, malware, and system vulnerabilities.
- Distributes security advisories and threat intelligence.
- Conducts vulnerability assessments and preventive activities.

KISA supports a wide range of private-sector organizations. Its incident response activities include technical investigations and on-site support.

Official website: https://www.kisa.or.kr/

### 5.2 NCSC (National Cyber Security Center)

Primary scope: National cybersecurity and national security.

- Operates under the National Intelligence Service.
- Monitors and analyzes cyber threats affecting national security.
- Coordinates responses to major cyber incidents.
- Distributes security alerts and threat intelligence.
- Supports cybersecurity readiness and response exercises.
- Cooperates with relevant public-sector organizations and critical infrastructure operators.

Its primary focus is national-level cyber threats rather than individual corporate incidents.

Official website: https://www.ncsc.go.kr/

### 5.3 FSI (Financial Security Institute)

Primary scope: Financial institutions and financial infrastructure.

- Operates security monitoring services for the financial sector.
- Investigates and analyzes financial-sector security incidents.
- Analyzes malware and digital forensic evidence.
- Shares threat intelligence with financial institutions.
- Conducts annual security assessments and simulated cyberattack exercises.
- Supports coordinated responses to incidents affecting financial services.

Its main objective is to protect financial systems, customer information, and the availability of financial services.

Official website: https://www.fsec.or.kr/
