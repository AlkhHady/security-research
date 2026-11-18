# Security Research & CTF Writeups

> A collection of hands on CTF/lab writeups, vulnerability analysis, and offensive-security research.

![License](https://img.shields.io/badge/license-MIT-blue)
![Writeups](https://img.shields.io/badge/writeups-TryHackMe%20%7C%20HackTheBox-9cf)
![Focus](https://img.shields.io/badge/focus-web%20%7C%20linux%20%7C%20privesc-red)
![Status](https://img.shields.io/badge/status-active-success)

---

## ⚠️ Disclaimer

All content here documents work performed against **intentionally vulnerable, legally authorized lab environments** (TryHackMe, HackTheBox, and similar CTF platforms). Techniques are shared for **educational purposes** only. Do not apply them to systems you do not own or lack explicit permission to test. Flags and host-specific secrets are intentionally redacted.

---

## 📑 Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Writeups](#writeups)
  - [TryHackMe](#tryhackme)
- [Research](#research)
- [Skills & Techniques Covered](#skills--techniques-covered)
- [License](#license)

---

## Overview

This repository tracks my progress in offensive security through two complementary tracks:

- **writeups/** — step-by-step technical breakdowns of boxes and challenges, from initial recon to full compromise, with the reasoning behind each decision.
- **research/** — deeper experiments and notes on specific vulnerability classes and techniques.

Each writeup is written to be reproducible and to explain *why* an attack works, not just the commands used.

---

## Repository Structure

```
security-research/
├── writeups/
│   ├── tryhackme/
│   │   ├── hammer/          
│   │   └── publisher/    
│   ├── hackthebox/
│   └── ctf/
├── research/
│   ├── cve/
│   ├── exploit-development/
│   └── reverse-engineering/
├── LICENSE
└── README.md
```

---

## Writeups

### TryHackMe

| Room | Difficulty | Attack Path | Key Topics |
| --- | --- | --- | --- |
| [**Hammer**](writeups/tryhackme/hammer) | Medium | Web enum → OTP bypass → JWT forgery → reverse shell | User enumeration, rate-limit bypass via `X-Forwarded-For`, JWT manipulation |
| [**Publisher**](writeups/tryhackme/publisher) | Easy | SPIP RCE → SUID abuse → AppArmor bypass → root | CVE-2023-27372, SUID privilege escalation, AppArmor evasion |

#### Hammer — *Web Application Authentication*
A web app on port `1337` leaks a valid user via differing error messages, enforces an OTP reset that can be defeated by rotating the `X-Forwarded-For` header (bypassing per-session rate limiting with `ffuf` pitchfork), then exposes an authenticated command page whose **JWT** can be forged to escalate access and land a reverse shell.

#### Publisher — *Linux / Web Application*
A vulnerable **SPIP** CMS version is exploited via `CVE-2023-27372` (unauthenticated PHP code RCE through the forgot-password `oubli` parameter). A `www-data` shell leads to a **SUID** script for privilege escalation, which requires **bypassing AppArmor** before the vector fires — ending in a root shell via the recovered `id_rsa`.

> Supporting tooling for Publisher lives under [`publisher/code/`](writeups/tryhackme/publisher/code) (SPIP PoC and a Perl SUID helper).

---

## Research

In progress research notes and experiments. Topics include:

- Web-application security
- Linux security & privilege escalation
- Vulnerability analysis
- Exploit development
- Reverse engineering

> Directories under `research/` (`cve/`, `exploit-development/`, `reverse-engineering/`) are placeholders being populated over time.

---

## Skills & Techniques Covered

`recon` · `nmap` · `ffuf` / directory fuzzing · `Burp Suite` · user enumeration · rate-limit bypass · JWT forgery · CVE-based RCE · SUID abuse · AppArmor bypass · SSH key recovery · reverse shells

---

## License

Distributed under the [MIT License](LICENSE). © 2026 AlkhHady.
