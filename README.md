# Windows IT Support Lab

## Overview

A Windows IT support lab simulating a small enterprise environment for a fictional company, Evergreen Energy Solutions. The project focuses on user administration, access management, technical troubleshooting, and system diagnostics.

## Technologies

- Windows 10
- PowerShell
- NTFS Permissions
- ICACLS
- Network diagnostic utilities

## 1. User and Access Management

Created three employee accounts and departmental security groups, implementing role-based access control and least-privilege permissions.

| Directory | HR | Finance | IT Support |
|---|---|---|---|
| HR | Modify | No Access | Modify |
| Finance | No Access | Modify | Modify |
| IT-Support | No Access | No Access | Modify |
| Public | Read Only | Read Only | Modify |

Successfully passed all 24 read and write access tests across three employee accounts and four directories.

## 2. Incident Troubleshooting

### INC-001 — Departmental Access Denied

Identified missing security group membership, restored authorized access, and verified the resolution.

![INC001 Resolution](./Screenshots/13-INC001-Resolution.png)

### INC-002 — Unauthorized File Access

Identified and removed excessive NTFS permissions. Performed regression testing to confirm legitimate access remained functional.

![INC002 Resolution](./Screenshots/16-INC002-Resolution.png)

### INC-003 — Incorrect Read-Only Permissions

Identified incorrect permission levels, restored Modify permissions, and verified successful file creation.

![INC003 Resolution](./Screenshots/20-INC003-Resolution.png)

### INC-004 — Network and DNS Troubleshooting

Investigated a simulated DNS failure using IPConfig, Ping, NSLookup, and Test-NetConnection. Verified normal DNS resolution and TCP connectivity.

![Network Diagnostics](./Screenshots/23-INC004-Connectivity-Verification.png)

### INC-005 — System Performance Diagnostics

Investigated CPU utilization, memory consumption, disk capacity, and resource-intensive processes.

| Metric | Before | After |
|---|---:|---:|
| CPU Utilization | 67% | 18% |
| Memory Utilization | 64.92% | 62.94% |
| Available RAM | 5.59 GB | 5.90 GB |

Resource utilization decreased during testing, although no persistent root cause was confirmed.

![Performance Diagnostics](./Screenshots/26-INC005-Performance-Verification.png)

## Skills Demonstrated

- Windows administration
- Identity and access management
- Incident troubleshooting and resolution
- Root-cause analysis
- PowerShell and command-line administration
- Network and system diagnostics
- Technical documentation

---

This project was completed in a local Windows lab using fictional employee accounts and simulated company data.
