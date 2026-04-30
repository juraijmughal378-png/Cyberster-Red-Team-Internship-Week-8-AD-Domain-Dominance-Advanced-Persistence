<div align="center">

<img src="https://img.shields.io/badge/Cyberster-Red%20Team%20Internship-red?style=for-the-badge&logo=shield&logoColor=white"/>
<img src="https://img.shields.io/badge/Week-08-darkred?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Track-Offensive%20Security-black?style=for-the-badge"/>

# 🛡️ Week 08 — AD Domain Dominance & Advanced Persistence
### Cyberster Red Team Internship

**Juraij Sadaqat | Roll No: CSI-B1-617**

</div>

---

## 📋 Overview

This repository contains the **Week 08 Technical Lab Report** from my Red Team Internship at **Cyberster**. This week focused on moving from a standard domain user to full Domain Administrator and establishing advanced persistence across a Windows Active Directory Forest — all performed in an isolated, authorized VirtualBox lab environment.

---

## 📄 Full Report

| Document | Link |
|---|---|
| 📘 Week 08 Full Report (DOCX) | [📥 Click Here to View Report](https://github.com/juraijmughal378-png/Cyberster-Red-Team-Internship-Week-8-AD-Domain-Dominance-Advanced-Persistence/blob/main/Week08_Final_Report_Juraij.docx) |

---

## 🎯 Tasks Covered

### ✅ Task 01 — LLMNR/NBT-NS Poisoning — Initial Credential Theft

Intercepting network broadcast requests to steal NTLMv2 password hashes from victim machines:

| Step | Action | Tool |
|---|---|---|
| 1 | Identify network interface | `ip a` |
| 2 | Launch poisoner | Responder |
| 3 | Trigger LLMNR broadcast from victim | `\\fake-share` |
| 4 | Capture NTLMv2 hash | Responder |
| 5 | Save hash to file | nano / cat |
| 6 | Identify hash type | hashid |
| 7 | Crack offline | John / Hashcat Mode 5600 |

```bash
