---
title: "FlagYard Training Labs — Writeups"
date: 2024-10-10 10:00:00 +0300
categories: [Walkthroughs]
tags: [ctf, web, forensics, xxe, sqli, flagyard]
---

A set of writeups for FlagYard Training Labs challenges, spanning web exploitation, forensics/stego, and API abuse. Full detail for each is in the [GitHub repo](https://github.com/AbdullahMaqbool22/FlagYard-Training-Labs-Writeups) — some are automated with a runnable script, not just steps.

## Feedback (Web, 120 pts) — Boolean-based blind SQLi

The feedback submission form passed user input straight into a SQL query. Confirmed the injection, then extracted the flag one character at a time with a boolean oracle:

```sql
ana'||(select CASE WHEN substr((select flag from flag),{position},1)='{character}' THEN 1 ELSE 1/0 END)||'s
```

Iterating `position` 1→64 and `character` across the printable ASCII range (32–126) and watching for the `1/0` divide-by-zero error vs. a normal response recovers the flag without ever seeing it directly.

## OhMyPatch (Web, 120 pts) — Privilege escalation via JSON Patch

A classic authz chain: register a user, enumerate `/users` to find another account's ID, then send a `PATCH` request against that user's record to flip `role` to `admin` — no validation that the caller was allowed to patch someone else's role field. With the escalated token, `/flag` returns the flag.

## Meters Flag (Web/XXE, 80 pts) — UTF-7 encoded XXE

A BMI calculator accepted XML input, vulnerable to XXE. The straightforward payload was filtered server-side, so the fix was encoding the malicious external-entity payload in **UTF-7** to slip past the filter, then pointing the entity at `/app/flag.txt`. Automated end-to-end in a Python script that takes just the target base URL.

## Matryoksha Doll (Forensics, stego) — Flag hidden in a video frame

13 MKV files, played back in VLC. Nothing in the content stood out until `Matryoksha(9).mkv` at the **24-second mark**, where the flag appears on-screen for a fraction of a second — a reminder that "nothing in the metadata" doesn't mean "nothing in the frames."

## QRRR! (Misc, 50 pts) — QR codes hidden across animated GIF frames

A GIF with multiple frames, each containing a QR code. Wrote a `PIL` + `pyzbar` script to walk every frame, decode any QR code present, and deduplicate the results — turning a manual frame-by-frame scan into a few seconds of scripted decoding.
