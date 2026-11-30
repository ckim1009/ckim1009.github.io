---
title: Refactoring Week 13
description: Refactoring
author: Cheongu Kim
date: 2026-11-30 22:00:00 +0900
categories: [Refactoring]
tags: [Refactoring]
pin: true
math: true
mermaid: true

---

# Google Hacking 

## 1. Overview

- Definition: Using advanced Google search operators to discover publicly exposed information and potential security weaknesses.
- Purpose:
  - Identify sensitive information exposure.
  - Discover misconfigured web servers.
  - Find exposed administrative interfaces.
  - Analyze an organization's external attack surface.
  - Support OSINT and security reconnaissance.

## 2. Google Search Operators

| Operator | Description | Example |
|---|---|---|
| `site:` | Restrict results to a specific domain or website | `site:example.com` |
| `inurl:` | Search for a specific string in URLs | `inurl:login` |
| `filetype:` | Search for specific file types | `filetype:pdf` |
| `intitle:` | Search for specific words in page titles | `intitle:"index of"` |
| `intext:` | Search for specific text in page content | `intext:confidential` |
| `""` | Search for an exact phrase | `"internal report"` |
| `-` | Exclude specific terms from results | `site:example.com -blog` |
| `OR` | Search for either of multiple terms | `admin OR manager` |

### Key Points

- `site`: Restricts results to a specific website or domain.
- `inurl`: Finds URLs containing a specific string, such as login, admin, or mail.
- `intext`: Finds webpages containing specific text in their content.
- `intitle`: Finds webpages containing specific words in their titles.
- `filetype`: Finds specific file formats, such as PDF, XLSX, and SQL.


### Honeypots

- Honeypots are intentionally vulnerable or deceptive systems designed to attract attackers.
- Used to investigate and analyze attackers' activities.
- Search results related to known honeypots can be excluded using the - operator.

## 3. Security Issues Discoverable Through Google Hacking

### 3.1. Sensitive Information Exposure

- Targets:
  - Personal information.
  - Financial and credit-related information.
  - Confidential corporate documents.
  - Employee records.

- Countermeasures:
  - Remove sensitive files from public directories.
  - Implement authentication and access controls.
  - Encrypt sensitive information.
  - Request removal of outdated search indexes.

### 3.2. Directory Listing Exposure

- Cause: Directory indexing enabled on a web server.
- Potentially Exposed Resources:
  - Backup files.
  - Configuration files.
  - Source code.
  - Log files.
  - Database exports.

- Countermeasures:
  - Disable directory indexing.
  - Apache: `Options -Indexes`
  - Nginx: `autoindex off;`
  - IIS: Disable Directory Browsing.
  - Store backup files outside web root directories.

### 3.3. Administrative Login Page Exposure

- Potential Targets:
  - Administrator login pages.
  - Database management interfaces.
  - Web application management consoles.

- Countermeasures:
  - Restrict administrative access by IP or VPN.
  - Implement Multi-Factor Authentication (MFA).
  - Enforce strong password policies.
  - Apply login rate limiting.
  - Monitor suspicious authentication attempts.


## CERT Activities During Normal Operations

- Monitor publicly exposed information.

- Search for potential vulnerabilities using Google.

- Investigate external attack surfaces.

- Identify and report security risks before incidents occur.