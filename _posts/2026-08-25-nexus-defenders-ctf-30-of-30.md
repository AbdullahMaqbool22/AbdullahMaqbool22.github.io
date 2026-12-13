---
title: "Nexus Defenders Cyber Operations CTF — 30/30, Rank #3"
date: 2026-08-25 10:00:00 +0300
categories: [Walkthroughs]
tags: [ctf, web, forensics, osint, pwn, crypto]
---

Played *Cyber Operations CTF* by Nexus Defenders — a 48-hour online CTF spanning Web Exploitation, Cryptography, Digital Forensics, OSINT, Misc, and Pwn. Solved all **30/30** challenges, finished **#3** overall.

Every challenge has a full writeup and a real, runnable PoC (`curl`/Python) in the [GitHub repo](https://github.com/AbdullahMaqbool22/Nexus-Defenders-Cyber-Operations-CTF-Writeups) — no "trust me, click here" steps, except where a challenge is inherently manual OSINT (social media lookups, video review).

## A few favorites

**[Polyglot Upload](https://github.com/AbdullahMaqbool22/Nexus-Defenders-Cyber-Operations-CTF-Writeups/tree/main/hard/396-polyglot-upload) (Hard, Web)** — full RCE chain: a real, valid JPEG with a PHP payload tucked into a comment marker, uploaded as `photo.php.jpg`, then executed via the classic Apache/PHP-CGI `PATH_INFO` trick (`uploads/photo.php.jpg/x.php`) — bypassing both the platform's image-optimization CDN and a live malware-signature filter on the way.

**[Operation Phantom](https://github.com/AbdullahMaqbool22/Nexus-Defenders-Cyber-Operations-CTF-Writeups/tree/main/hard/403-operation-phantom) (Hard, OSINT)** — a five-hop real-world OSINT chain: GitHub → Instagram → an AES-keyed vault (keyed on a dog's name pulled from a photo caption) → a YouTube timestamp → GPS coordinates → a reverse-geocoded physical landmark.

**[Blind SQLi](https://github.com/AbdullahMaqbool22/Nexus-Defenders-Cyber-Operations-CTF-Writeups/tree/main/hard/392-blind-sqli) (Hard, Web)** — the full 28-character flag extracted with nothing but a "found" / "not found" boolean oracle, via binary search.

**[The Rogue Developer](https://github.com/AbdullahMaqbool22/Nexus-Defenders-Cyber-Operations-CTF-Writeups/tree/main/medium/386-the-rogue-developer) / [Forgotten Backup](https://github.com/AbdullahMaqbool22/Nexus-Defenders-Cyber-Operations-CTF-Writeups/tree/main/medium/389-forgotten-backup) (Medium)** — two angles on the same real-world lesson: secrets deleted from a repo aren't actually gone once they've touched git history.

## Breakdown

| Difficulty | Challenges | Points each |
|---|---|---|
| Easy | 10 | 50 |
| Medium | 10 | 70 |
| Hard | 10 | 100 |

Categories covered: Web Exploitation, Cryptography, Digital Forensics, OSINT, Misc, Pwn.

All testing was done against the CTF's own training platform, with a registered player account and event registration code, for educational purposes, during the event's live window.
