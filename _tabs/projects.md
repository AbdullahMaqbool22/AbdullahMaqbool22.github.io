---
# the default layout is 'page'
icon: fas fa-diagram-project
order: 4
---

A few things I've built outside of client engagements and CTFs — mostly security tooling. Full source for each is on [GitHub](https://github.com/AbdullahMaqbool22).

## [FalconScan](https://github.com/AbdullahMaqbool22/FalconScan)
*AI-powered APK vulnerability scanner — Next.js, Django, TypeScript*

A cybersecurity platform for analyzing Android APK files: static analysis, dynamic/fuzzing checks, and AI-assisted (SAST/DAST hybrid) threat intelligence layered on top, with a dashboard for triaging findings.

- Combines traditional static analysis with an LLM-backed intelligence layer for context on detected issues
- Django backend + Next.js/TypeScript frontend

## [NeuroWare](https://github.com/AbdullahMaqbool22/NeuroWare)
*AI-powered malware detection platform — Next.js, Django*

A real-time malware analysis and threat-detection system combining local heuristic classifiers, a PE-aware ML ensemble, Docker-based sandbox execution, optional VirusTotal multi-engine scanning, and an optional LLM report layer.

- 5-stage pipeline: heuristic → ML ensemble → sandbox → multi-engine → LLM summary
- Docker sandbox runs samples with `--network none`, memory/CPU caps, falling back to static forensic analysis (PE/ELF/PDF/OLE/ZIP/script) when Docker isn't available
- Real-time dashboard with per-file risk ranking and threat scoring

## [Subdomain Enumeration & Brute-Forcing Tool](https://github.com/AbdullahMaqbool22/Subdomain-Enumeration-and-Brute-Forcing-Tool)
*Recon automation — Python*

Wraps Sublist3r, Subfinder, Assetfinder, and crt.sh to enumerate subdomains for a target, then verifies which are live with `httprobe` and flags any containing sensitive keywords (admin, staging, internal, etc.) — collection, dedup, and verification in one pass instead of running each tool by hand.

## [Email Scraper](https://github.com/AbdullahMaqbool22/Email-Scraper)
*OSINT tooling — Go*

A Go program that queries multiple public APIs in parallel for email addresses tied to a target domain and compiles the results into a single file — built for the recon/OSINT phase of an engagement.

## [Simple Python RAT](https://github.com/AbdullahMaqbool22/Simple-Python-RAT)
*Educational remote access tool — Python*

A minimal Remote Access Tool built to understand how remote shell access, file transfer, and screen capture work at a protocol level between a Windows victim and a Kali Linux attacker box. Built strictly for learning network security internals — not for deployment against systems you don't own.
