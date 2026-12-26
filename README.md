# Server Operating System — Individual Quizzes

**Course:** 192-442 Server Operating System
**University:** International College, Siam University
**Name:** Thida Khaing
**Student ID:** 6705140024

## About This Repository

This repository contains my individual lab work and quiz submissions for the Server Operating System course. It is organized by lab topic, with one folder and one PDF per quiz, so each submission is easy to find.

The labs cover basic Ubuntu Server administration, DHCP, DNS, a web proxy, scheduled tasks, system services, firewall security and NFS.

Group quizzes are submitted in my group's repository: [server-os-quizzes-UnityCrew](https://github.com/AeintKyiPyarSoe/server-os-quizzes-UnityCrew)

---

## How to Read This Page

| Group | Meaning |
|---|---|
| **Already submitted** | Handed in earlier (on GitHub, by Google Form, or on paper in class). A PDF copy is added here because PDF is now required. |
| **First submission** | Not submitted before, because no submission place was given. Submitted here for the first time. |

---

## 1. Already Submitted

| Quiz | Submitted before via | File |
|---|---|---|
| Lab 1: Ubuntu Server Basics | GitHub (this repository) | [Lab01_UbuntuBasics_6705140024.pdf](lab1/Lab01_UbuntuBasics_6705140024.pdf) |
| DHCP Server Setup | GitHub (this repository) | [Lab02_DHCP_6705140024.pdf](dhcp/Lab02_DHCP_6705140024.pdf) |
| Lab 12: systemd Services | Google Form (link shared in the LINE group) | [Lab12_systemd_6705140024.pdf](lab12/Lab12_systemd_6705140024.pdf) |
| NFS File Sharing (handwritten) | On paper, in class | [NFS_Handwritten_6705140024.pdf](nfs/NFS_Handwritten_6705140024.pdf) |

The original grader files are in the same folders: `lab1_submission_6705140024.txt` and `dhcp_submission_6705140024.txt`.
The NFS PDF is a scanned copy of the handwritten paper I handed in.

## 2. First Submission

| Quiz | File |
|---|---|
| DNS Flags Challenge (BIND9) | [DNS_Flags_Challenge_6705140024.pdf](dns-challenge/DNS_Flags_Challenge_6705140024.pdf) |
| Lab 5: HTTP Web Proxy Server | [Lab05_Proxy_6705140024.pdf](lab5/Lab05_Proxy_6705140024.pdf) |
| Lab 11: Cron | [Lab11_Cron_6705140024.pdf](lab11/Lab11_Cron_6705140024.pdf) |
| Lab 13: Firewall and Server Security | [Lab13_Firewall_6705140024.pdf](lab13/Lab13_Firewall_6705140024.pdf) |

The DNS grading script's raw output is also in its folder: `dns_challenge_6705140024.txt`.

---

## Lab Contents

**Lab 1 — Ubuntu Server Basics** · `lab1/`

User and group setup, file permissions and SSH hardening. Original grader output from Killercoda.

**DHCP Server Setup** · `dhcp/`

ISC DHCP server with an assigned subnet, address pool and host reservation.

**Lab 5 — HTTP Web Proxy Server** · `lab5/`

Completed Python proxy with caching. Screenshots show a cache miss followed by cache hits for a text file and an image.

**Lab 11 — Cron** · `lab11/`

Reading cron schedules and diagnosing crontab lines that are accepted but do not work.

**Lab 12 — systemd Services** · `lab12/`

Custom service, automatic restart after failure, timers and journal logs.

**Lab 13 — Firewall & Server Security** · `lab13/`

UFW rules, fail2ban protection for SSH, SSH hardening and a security audit.

**DNS Flags Challenge (BIND9)** · `dns-challenge/`

Authoritative zone `harbor.lab` with SOA, NS and four A records. It includes troubleshooting a "permission denied" zone-loading error. The grading script's raw output is also in this folder.

**NFS File Sharing (handwritten)** · `nfs/`

Handwritten design of an NFS share for a university lab: directory organisation, access control, ro vs rw, persistent mounts, security risks, and benefits and limitations.

---
## Repository Structure

```
Ubuntu-Server-Basics-Lab_6705140024/
├── dhcp/
├── dns-challenge/
├── lab1/
├── lab5/
├── lab11/
├── lab12/
├── lab13/
├── nfs/
└── README.md
```
