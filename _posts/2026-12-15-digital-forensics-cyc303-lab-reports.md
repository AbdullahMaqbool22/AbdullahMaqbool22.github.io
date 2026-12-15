---
title: "Digital Forensics Lab Coursework — Windows, Network, Memory, Mobile, and Velociraptor Threat Hunting"
date: 2026-12-15 10:00:00 +0300
categories: [Articles]
tags: [forensics, dfir, memory-forensics, network-forensics, mobile-forensics, velociraptor, autopsy]
---

Two semester-end lab reports from my Digital Forensics (CYC303) coursework at COMSATS University: a midterm on attack simulation and endpoint forensics, and a final exam spanning 20 scenarios across disk, network, memory, mobile, and live-response threat hunting with Velociraptor.

## Midterm — attack simulation and endpoint forensics

- Built and snapshotted a clean Windows 10 VM, then executed Atomic Red Team (ART) attack-simulation scripts against it
- Acquired a VirtualBox memory dump and VHD disk image mid-attack, hashing each for evidence integrity before and after
- Reconstructed user activity and execution artifacts from the disk image in Autopsy: UserAssist, RecentDocs, Shellbags, Open/Save MRU, Last-Visited MRU
- NTFS-level analysis — pulled the MFT entry and MACB timestamps for the dropped `ART-attack.ps1`, and confirmed it had been **timestomped**
- Execution-artifact triage via BAM (`HKLM\SYSTEM\CurrentControlSet\Services\bam\UserSettings`) and the Shimcache/AppCompatCache registry key, plus Startup-folder persistence paths

## Final exam — full-spectrum DFIR across 20 scenarios

- **Disk & network forensics** — Autopsy case creation and flag-hunting on a forensic image; Wireshark analysis of FTP/HTTP/Telnet credential capture, TCP stream reassembly, TLS-wrapped C2 traffic over `socat`, port knocking, and exploitation traffic
- **Rhino Hunt** (the classic Autopsy + Wireshark DFIR challenge) — deleted-file recovery, file-type sorting, FTP-data image carving, ZIP password cracking, and email/hash correlation across both tools
- **Memory forensics** — a Volatility-via-Autopsy workflow (hashdump, lsadump, netscan, pslist, shellbags, userassist) against a live memory image, plus targeted process/HxD-level memory analysis of LastPass and Keeper to see what survives in RAM
- **Registry & disk image examination** — live registry capture and NTUSER.DAT analysis, plus a separate Windows disk image for program/document history and search-term artifacts
- **Email forensics** — Nitroba-style pcap analysis: hash verification, IP/MAC correlation, regex-based email extraction, and packet timing
- **Mobile forensics** — Android Studio emulator setup, ADB-based rooting with rootAVD and Magisk, full forensic acquisition (ncat-based) and Autopsy analysis of an Android image (SMS/MMS, installed-app, and browsing-history artifacts); a separate iPhone image analyzed for contacts, SMS, GPS, and Signal data
- **Velociraptor threat hunting** — stood up a Velociraptor server on Linux, enrolled a Windows client, then ran three live-response investigations: a **PUP** (Run-key persistence, MD5/YARA triage, remediation), a **beaconing bot** (`windows.network.netstat`, pcapng capture, Sysmon + `evtxhunter` for parent-command-line and scheduled-task persistence), and a **two-stage RAT** (autoruns audit, dropped-binary path and creation time, Prefetch, Sysmon correlation) — each closed out with a remediation step

Both reports, with full command output and screenshots, are in the [GitHub repo](https://github.com/AbdullahMaqbool22/Digital-Forensics-CYC303-Lab-Reports).
