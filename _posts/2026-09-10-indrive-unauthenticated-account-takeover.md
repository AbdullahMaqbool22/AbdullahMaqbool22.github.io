---
title: "Unauthenticated Account Takeover on cargo.indrive.com"
date: 2026-09-10 10:00:00 +0300
categories: [Writeups]
tags: [account-takeover, api-security, hackerone, otp, bug-bounty]
---

## TL;DR

Three separate bugs on `cargo.indrive.com`, chained together, let an attacker take over **any account** using nothing but the victim's phone number — no interaction required, full chain under 5 minutes.

1. A **hardcoded RSA-512 private key** shipped in the public JS bundle, used to sign the `X-Signature` header on every API request.
2. The OTP-request endpoint's `captcha` field is **never validated server-side** against Google's reCAPTCHA API.
3. The OTP-verification endpoint has **no rate limiting**, so the 4-digit code (10,000 combinations) can be brute-forced well within its validity window.

Full writeup, CVSS scoring, and the three PoC scripts (`extract_key.py`, `request_otp.py`, `bruteforce_otp.py`) are in the [GitHub repo](https://github.com/AbdullahMaqbool22/indrive-full-account-takeover-chain).

## The chain

```
1. Extract hardcoded RSA-512 key from public JS bundle
            │
            ▼
2. Forge a valid X-Signature → bypass CAPTCHA → trigger OTP SMS to any phone number
            │
            ▼
3. Brute-force the 4-digit OTP (no lockout, ~7.8 req/s, OTP valid 69s+)
            │
            ▼
        Full account takeover (access_token + refresh_token)
```

### 1. The signing key was never supposed to leave the server

The frontend bundle shipped a complete RSA private key JWK (`n`, `e`, `d`, `p`, `q`, `dp`, `dq`, `qi`), used client-side with `crypto.subtle.sign` to compute `X-Signature` on outgoing requests. Pulling it out of the bundle and reusing it lets anyone sign arbitrary requests exactly like a legitimate client would — on top of that, 512-bit RSA is trivially factorable via GNFS anyway, so even without the leaked private exponent this key pair bought nothing.

### 2. CAPTCHA that doesn't check anything

`POST /proxy/auth/request-code` accepts a `captcha` field as a free-form string. There's no server-side call to Google's verification API — submitting a static placeholder string is enough to pass and trigger a real SMS OTP to the target number.

### 3. No lockout on the OTP check

`POST /proxy/auth/check-code` never returned a `429`, never throttled, and never locked out after repeated failures. At a sustained ~7.8 requests/second, and with the OTP still valid 69+ seconds after issuance, exhausting all 10,000 four-digit combinations was realistic — the PoC uses 50 worker threads to comfortably land inside that window.

## Impact

Once an attacker has a valid `access_token`/`refresh_token` pair for a target phone number, they get the victim's order history, PII, saved payment details, and the ability to cancel or modify active orders — with zero interaction from the victim.

## CVSS 3.1

`AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` → **9.4 (Critical)**

## Disclosure

Reported through indrive's [HackerOne](https://hackerone.com/) program and triaged. No real user accounts were touched — all testing used a dedicated test phone number, in line with the program's rules of engagement.

> All proof-of-concept code is published for educational and responsible-disclosure purposes only, after coordination with the vendor. Don't point it at anything you don't have explicit authorization to test.
{: .prompt-danger }
