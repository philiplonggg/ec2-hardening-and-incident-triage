# Linux & AWS EC2 Hardening + Production Outage Post-Mortem

**Context:** Systems Administration Project (`CPSC 336`) — Christopher Newport University | Fall 2026  
**Team Size:** 4 | **My Role:** VM Provisioning, Application Developer, Production DB Setup & Incident Triage  
**Stack:** Ubuntu Linux, AWS EC2, VMware Workstation, Apache, PHP, MySQL, Bash, SSH, Git/GitHub  

> *Note: The original application source repository is private to preserve academic integrity and credential hygiene. This repository documents the infrastructure I built, security hardening controls, and root-cause incident post-mortem.*

---

## 1. Environment & Deployment Architecture

I provisioned and configured the team's two-VM Ubuntu development environment in VMware Workstation—separating the Apache/PHP web server and the MySQL database server across an isolated private network—before promoting reviewed changes through Git/GitHub to an AWS EC2 production host. Application code moved strictly through Git, while database schema updates were applied deliberately per environment to prevent drift.

```text
+--------------------------------------------+
|   Local Development (VMware Workstation)   |
|  +------------------+  +----------------+  |
|  | Ubuntu Web VM    |->| Ubuntu DB VM   |  |
|  | (Apache / PHP)   |  | (MySQL)        |  |
|  +------------------+  +----------------+  |
|   (Isolated Private Network — Built by Me) |
+---------------------+----------------------+
                      |  git push (reviewed changes only;
                      |  credentials excluded via .gitignore)
                      v
             +-----------------+
             |     GitHub      |
             +--------+--------+
                      |  git pull (via SSH key-based auth)
                      v
+--------------------------------------------+
|         Production (AWS EC2 - 1 GB)        |
|  +--------------------------------------+  |
|  | Ubuntu Server (Apache + PHP + MySQL) |  |
|  | - Local-only MySQL app user          |  |
|  | - Swap enabled + systemd auto-start  |  |
|  +--------------------------------------+  |
+--------------------------------------------+
```

**Adapting to Infrastructure Constraints:**  
When the course's dedicated AWS database lab environment ended, we received approval to consolidate MySQL onto the production EC2 web instance rather than running a separate database host. Adapting the deployment required tight memory management and strict local-only database access controls.

---

## 2. Production Incident Post-Mortem: HTTP 500 Outage

### Executive Summary
During live operation, the production web application began returning `HTTP 500 Internal Server Error` responses across all database-dependent views. Log analysis and Linux host triage revealed that MySQL had been terminated due to memory exhaustion on the 1 GB EC2 instance (with no swap configured). Service was restored and hardened against recurrence via swap allocation and `systemd` service persistence.

### Investigation & Root Cause Analysis

| Phase | Action Taken | Finding / Evidence |
| :--- | :--- | :--- |
| **1. Detection** | Observed live application failures | Site returned `HTTP 500` errors on pages requiring database queries. |
| **2. Log Inspection** | Reviewed Apache error logs on the EC2 host | Logs reported `No such file or directory` at the database connection call—indicating a missing local MySQL Unix socket rather than a PHP syntax bug. |
| **3. Host Triage** | Inspected live system memory and processes (`free -h`, `top`) | Confirmed `mysql` was no longer running; host showed ~150 MB free memory and **0 B swap** on a 1 GB instance, pointing to memory-pressure termination. |
| **4. Recovery** | Restarted the MySQL daemon and verified Apache-to-DB connectivity | Application immediately returned `HTTP 200` and resumed normal feed/search operations. |
| **5. Prevention** | Configured a host swap file and enabled boot persistence (`systemctl enable mysql`) | Added memory headroom to absorb usage spikes and ensured MySQL recovers automatically across reboots. |

### Key Takeaway
Misleading application errors (`No such file or directory`) often point to underlying infrastructure state rather than broken application code. Correlating web server logs with OS-level diagnostics (`free -h`, `top`, `systemctl status`) prevented wasted debugging time and surfaced the actual root cause.

---

## 3. Infrastructure Setup & Security Hardening

| Layer | Control / Build Implemented | Risk Mitigated |
| :--- | :--- | :--- |
| **Virtualization & Network** | Built and configured two Ubuntu VMs in VMware Workstation (dedicated web server and database server) segmented on a private network | Environment drift and direct exposure of database services during development |
| **SSH & Access** | Enforced key-based SSH authentication, jump hosts, and SSH login banners; provisioned a new admin account with least-privilege `sudo` access | Brute-force credential attacks and over-privileged root usage |
| **Web Server (Apache)** | Blocked public HTTP access to the `.git` directory | Exposure of repository metadata, commit history, and internal paths |
| **Secrets Hygiene** | Excluded `connect.php` and database credentials from Git via `.gitignore` | Credential leakage into version control |
| **Database (MySQL)** | Created a dedicated least-privilege application account restricted to local connections (`localhost`) | Unauthorized remote database access and excessive privilege scope |
| **Application (PHP)** | Implemented parameterized queries (prepared statements) and output escaping across post creation, feed, and search features | SQL Injection (SQLi) and Cross-Site Scripting (XSS) |

---

## 4. Operational Documentation & Runbooks

To coordinate work across a 4-person team (application, database, networking, and operations), I authored step-by-step internal runbooks covering:
* **Dev-to-Production Promotion:** Testing changes in the two-VM Ubuntu lab before committing to GitHub and pulling to EC2.
* **Database Change Control:** Applying schema updates manually across separate dev and production MySQL instances so data stays synchronized without committing live dumps.
* **First-Response Troubleshooting:** Quick-reference triage commands for Apache error logs, MySQL service health, and memory checks.
