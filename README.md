# Technical Writeups

**Security write-ups, CTF walkthroughs, and incident investigation reports by Samarth Badola.**

[![Write-ups](https://img.shields.io/badge/write--ups-12-blue)](#write-up-index)
[![Last commit](https://img.shields.io/github/last-commit/SamarthBadola/Technical-Writeups)](https://github.com/SamarthBadola/Technical-Writeups/commits/main)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-samarthbadola-212c42?logo=tryhackme&logoColor=white)](https://tryhackme.com/p/samarthbadola)

[Other events](#other-events-and-investigations) · [TryHackMe rooms](#tryhackme-rooms) · [Repository layout](#repository-layout) · [Adding a write-up](#adding-a-write-up) · [Scope and redaction](#scope-and-redaction)

> [!NOTE]
> **Authorized labs only.** Every walkthrough in this repository documents work done inside sanctioned environments (TryHackMe rooms, hiring CTFs, or mentorship simulations). Flags, tokens, credentials, and sensitive answers are redacted per platform and event rules.

This repository collects practical security documentation across offensive web testing, privilege escalation, secure code review, SIEM log analysis, malware analysis, threat intelligence, and incident response. Each write-up focuses on the reasoning behind each step, the evidence supporting each finding, and takeaways that carry over to real engagements.

## Where to go next

| I want to... | Start here |
| --- | --- |
| Read an incident investigation report | [Operation Quiet Vendor](Other-Events/Hackrange-Operation-Quiet-Vendor/writeup.md) (Splunk, multi-source logs, MITRE ATT&CK) |
| Review a hiring CTF solution set | [FamPay Security Engineer Intern Hiring CTF](Other-Events/FamPay-Security-Engineer-CTF/writeup.md) (6/6 solved, 1,850 pts) |
| Browse blue-team and DFIR walkthroughs | [Log Analysis](#log-analysis), [Malware Analysis](#malware-analysis), and [Threat Intelligence](#threat-intelligence) |
| Browse offensive and AppSec walkthroughs | [Web Application Pentesting](#web-application-pentesting), [Privilege Escalation](#privilege-escalation), and [Secure Code Review](#secure-code-review) |
| Understand how files and screenshots are organized | [Repository layout](#repository-layout) |
| Follow the format when adding a new write-up | [Adding a write-up](#adding-a-write-up) |

## Write-up index

The repository currently holds **12 write-ups**: 2 external events and 10 TryHackMe rooms across 6 categories.

### Other events and investigations

| Event / Report | Type | Details | Key focus and tooling |
| --- | --- | --- | --- |
| [FamPay Security Engineer Intern Hiring CTF](Other-Events/FamPay-Security-Engineer-CTF/writeup.md) | Hiring CTF | 11–12 July 2026 · 6/6 solved (1,850 pts) | Android APK static & dynamic analysis (`apktool`, `Ghidra`), Firebase, JWT web app, cloud |
| [Operation Quiet Vendor](Other-Events/Hackrange-Operation-Quiet-Vendor/writeup.md) | Incident report | Hackrange Mentorship, Week 9 | Splunk investigation across Windows Security, Linux auth, proxy, VPN, mail gateway, and Sysmon; IOCs & MITRE ATT&CK mapping |

### TryHackMe rooms

#### Web Application Pentesting

| Room | Difficulty | Key tools | Source |
| --- | --- | --- | --- |
| [Recruit](TryhackMe/Web-Application-Pentesting/Recruit.md) | Medium | Gobuster, Burp Suite (Proxy, Repeater), SQLMap, Browser | [TryHackMe](https://tryhackme.com/room/recruit) |
| [Support](TryhackMe/Web-Application-Pentesting/Support.md) | Medium | ffuf, Browser DevTools, CyberChef, binsec.tools | [TryHackMe](https://tryhackme.com/room/support) |
| [Traverse](TryhackMe/Web-Application-Pentesting/Traverse.md) | Easy | Burp Suite (Proxy, Repeater), Chrome DevTools, CyberChef | [TryHackMe](https://tryhackme.com/room/traverse) |

#### Privilege Escalation

| Room | Difficulty | Key tools | Source |
| --- | --- | --- | --- |
| [Windows Jump](TryhackMe/Privilege-Escalation/Windows%20Jump.md) | Medium | Nmap, smbclient, xfreerdp, `reg query`, `sc`, `icacls`, msfvenom, winPEAS, Netcat | [TryHackMe](https://tryhackme.com/room/windowsjump) |

#### Secure Code Review

| Room | Difficulty | Key tools | Source |
| --- | --- | --- | --- |
| [Mother's Secret](TryhackMe/Secure-Code-Review/Mothers-Secret.md) | Easy | Burp Suite (Target, Repeater), Chrome DevTools | [TryHackMe](https://tryhackme.com/room/codeanalysis) |

#### Log Analysis

| Room | Difficulty | Key tools | Source |
| --- | --- | --- | --- |
| [Benign](TryhackMe/Log-Analysis/Benign.md) | Medium | Splunk Enterprise, Google Search | [TryHackMe](https://tryhackme.com/room/benign) |
| [Boogeyman 3](TryhackMe/Log-Analysis/Boogeyman-3.md) | Medium | Elastic Stack (Kibana / ELK), Google Search | [TryHackMe](https://tryhackme.com/room/boogeyman3) |

#### Malware Analysis

| Room | Difficulty | Key tools | Source |
| --- | --- | --- | --- |
| [Shadow Trace](TryhackMe/Malware-Analysis/Shadow-Trace.md) | Easy | Sigcheck, Strings (Sysinternals), CertUtil, CyberChef, Command Prompt | [TryHackMe](https://tryhackme.com/room/shadowtrace) |

#### Threat Intelligence

| Room | Difficulty | Key tools | Source |
| --- | --- | --- | --- |
| [Invite Only](TryhackMe/Threat-Intelligence/Invite-Only.md) | Easy | TryDetectThis2.0, Google Search | [TryHackMe](https://tryhackme.com/room/invite-only) |
| [Overheard at Breakfast](TryhackMe/Threat-Intelligence/Overheard-at-Breakfast.md) | Easy | Gemini, `sha256sum`, Gravatar, hashes.com (Hacker Holidays Day 6) | [TryHackMe](https://tryhackme.com/room/overheard-at-breakfast) |

## Repository layout

```text
Technical-Writeups/
├── Other-Events/           # Standalone CTFs and mentorship incident reports
│   └── <Event-Name>/
│       └── writeup.md
├── TryhackMe/              # Room walkthroughs grouped by security domain
│   ├── Log-Analysis/
│   ├── Malware-Analysis/
│   ├── Privilege-Escalation/
│   ├── Secure-Code-Review/
│   ├── Threat-Intelligence/
│   └── Web-Application-Pentesting/
└── Assets/                 # Supporting screenshots, one folder per write-up
    └── <Writeup-Name>/
```

| Directory | Purpose |
| --- | --- |
| [`Other-Events/`](Other-Events/) | Write-ups for hiring CTFs, mentorship investigations, and non-TryHackMe events (`writeup.md` per folder) |
| [`TryhackMe/`](TryhackMe/) | TryHackMe room walkthroughs organized by category (note the lowercase `h` in `TryhackMe/`) |
| [`Assets/`](Assets/) | Screenshots and evidence images grouped in a folder matching each write-up |

## Adding a write-up

1. **Choose the folder.** Put TryHackMe rooms under `TryhackMe/<Category>/<Room-Name>.md` and standalone events under `Other-Events/<Event-Name>/writeup.md`. Use hyphens instead of spaces in file and folder names so links stay clean without URL encoding.
2. **Store screenshots under `Assets/<Writeup-Name>/`.** Reference them with relative paths so images work both on GitHub and in local Markdown viewers:
   - From `TryhackMe/<Category>/<Room>.md`: `../../Assets/<Writeup-Name>/<image>.png`
   - From `Other-Events/<Event>/writeup.md`: `../../Assets/<Writeup-Name>/<image>.png`
3. **Include a metadata header** at the top of the file: platform or event, difficulty (where applicable), category, time to complete or date, and tools used.
4. **Redact sensitive values** (flags, tokens, credentials, and answers for active/premium rooms) before committing.
5. **Update this `README.md`** in the same commit: add a row to the matching table above and update the write-up count badge.

## Scope and redaction

- All techniques documented here were tested strictly inside isolated, authorized lab environments or competitions.
- Flags, tokens, credentials, per-player values, and restricted room answers are redacted in accordance with [TryHackMe write-up guidelines](https://tryhackme.com/) and event rules.
- This repository is maintained as a personal learning log and portfolio by Samarth Badola ([TryHackMe](https://tryhackme.com/p/samarthbadola) · [GitHub](https://github.com/SamarthBadola)).
