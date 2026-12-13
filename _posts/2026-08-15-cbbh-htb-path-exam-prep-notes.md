---
title: "CBBH Exam Prep — A Command-Centric Note Vault for the HTB Bug Bounty Hunter Path"
date: 2026-08-15 10:00:00 +0300
categories: [Articles]
tags: [notes, bug-bounty, htb, reference, methodology]
---

I built an [Obsidian note vault](https://github.com/AbdullahMaqbool22/cbbh-htb-path-notes) while prepping for HTB's **CBBH (Certified Bug Bounty Hunter)** exam, covering the full [Bug Bounty Hunter](https://academy.hackthebox.com/path/preview/bug-bounty-hunter) path. The goal was minimal theory and maximum copy-pasteable commands with step-by-step methodology — something to actually use during the exam, not just read once.

## Structure

- **Modules 1–16** mirror the official HTB path order: recon → SQLi → XSS → file inclusion/upload → command injection → IDOR/SSRF/XXE → API attacks → session security → methodology.
- **Modules 17–38** fill gaps the path itself doesn't give a dedicated module to but that show up on the exam — SSTI, NoSQL/LDAP/XPath injection, HTTP request smuggling, cache poisoning/deception, deserialization, OAuth/SAML, WAF and 403 bypass, blind (OOB) testing, and source-code review patterns.
- **Modules 39–44** are medium-depth CWEE/OSCP-adjacent background for when a web bug hands you a foothold and the scope extends past the browser: post-exploitation, pivoting, privilege escalation, Active Directory, buffer overflows, Metasploit.
- `00-Index.md` is the master table of contents with cross-cutting tag links; `20-Exam-Prep-Checklist.md` doubles as a symptom → module lookup table for fast navigation mid-exam.

## Conventions

Every note opens with `#htb #bugbounty #cbbh` plus topic tags, every attack vector gets a numbered methodology instead of a bare payload list, and every command block explains any non-obvious flags. `Prev:`/`Next:` links at the bottom of each file form a linear read-through if you don't want to jump by topic.

It's Obsidian-flavored Markdown throughout, so `[[wikilinks]]` render as clickable cross-references in Obsidian but show up as literal bracketed text on GitHub's web UI — clone it and open it as a vault for the intended navigation.

Full vault: [github.com/AbdullahMaqbool22/cbbh-htb-path-notes](https://github.com/AbdullahMaqbool22/cbbh-htb-path-notes)
