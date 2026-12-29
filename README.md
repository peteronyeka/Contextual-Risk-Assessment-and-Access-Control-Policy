# Contextual Risk Assessment and Access Control Policy: Manchester Airports Group

An asset-based information security risk assessment of Manchester Airports Group (MAG), using **ISO/IEC 27005:2022**, and an access control policy built from its findings using **ISO/IEC 27002:2022**.

> \*\*Disclaimer:\*\* This is an academic project based only on publicly available information. It is not affiliated with, commissioned by or endorsed by MAG. Details of MAG's internal systems are assumptions, and the policy is a proposal, not a real MAG document.

## Overview

In August 2026, MAG disclosed that an unauthorised party had obtained customer data, affecting about 8.7 million people. This project uses that incident as its starting point and asks two questions: which information assets carry the most risk, and which access controls would reduce it?

The work has three linked stages:

1. **Context establishment:** scope, risk criteria, interested parties, external threats and a register of seven assumptions.
2. **Risk assessment:** ten information assets, each with vulnerabilities, threats, risk scores, treatments and residual risk.
3. **Access control policy:** 19 policy statements, each with a responsible role, a monitoring method, and links to ISO/IEC 27002 controls and assessed assets.

**Scope:** Manchester, London Stansted and East Midlands airports. Safety-critical operational technology, aircraft and air-traffic systems are excluded.

## Results

Risk = consequence × likelihood, each scored from 1 to 5. The bands are Low (1-4), Moderate (5-9) and High (10-25).

|ID|Asset|Inherent risk|Projected residual risk|
|-|-|-|-|
|IA1|Customer data|12 High|6 Moderate|
|IA2|Parking information|6 Moderate|4 Low|
|IA3|Identity management|12 High|8 Moderate|
|IA4|Privileged accounts|12 High|8 Moderate|
|IA5|Operational information systems|8 Moderate|4 Low|
|IA6|Employee records|9 Moderate|6 Moderate|
|IA7|Network infrastructure|12 High|8 Moderate|
|IA8|Cloud services|9 Moderate|6 Moderate|
|IA9|Security logs|9 Moderate|6 Moderate|
|IA10|Supplier connections|12 High|8 Moderate|

Five assets were rated High before treatment and none after. Residual scores assume the proposed controls are implemented and working.

## Example: from risk to policy

|Step|Identity management (IA3)|
|-|-|
|**Weakness**|Weak identity checks when the service desk resets passwords or MFA|
|**Threat**|An attacker impersonates an employee to gain access|
|**Inherent risk**|4 × 3 = 12 (High)|
|**Main controls**|ISO/IEC 27002: 5.16, 5.17, 8.5, 8.16|
|**Policy statement 4.3**|Identity must be verified out-of-band or by line-manager approval before any reset|
|**Residual risk**|4 × 2 = 8 (Moderate)|

## Policy coverage

* Access approval, joiner-mover-leaver process and quarterly recertification
* Phishing-resistant MFA and just-in-time privileged access
* Role-based, least-privilege access to personal data
* Supplier access, network segregation and cloud administration
* Central, tamper-protected logging and alert triage

## Frameworks and sources

* **Standards:** ISO/IEC 27005:2022, ISO/IEC 27002:2022
* **Law and regulation:** UK GDPR, NIS Regulations 2018, CAA CAP 1753
* **Technical references:** MITRE CWE, NIST National Vulnerability Database, NCSC guidance

Full references are in the report.

## Files

|File|Contents|
|-|-|
|`Peter Nnenyelike-report.docx`|Context establishment, access control policy and references|
|`Asset-based risk assessment report.xlsx`|Full risk assessment for the ten assets|

## Limitations

* MAG's architecture, permissions and supplier arrangements are not public, so many findings rest on stated assumptions.
* The attack method had not been published at the time of writing, so attack paths are treated as scenarios, not causes.
* The risk bands are working criteria for this project, not MAG's approved risk appetite.

## Skills demonstrated

Risk assessment, ISO/IEC 27005 and 27002, control mapping, policy writing, identity and access management, third-party risk, and UK data protection compliance.

## Author

**Peter Nnenyelike**, MSc Cybersecurity student, University of Hertfordshire
[peterstech.net](https://peterstech.net)
