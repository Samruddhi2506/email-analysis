# Phishing Analysis: Deconstructing a Fake Microsoft Security Alert

**Author:** Samruddhi Raybhoge  
**Original Article:** [Read on Medium](https://medium.com/@samruddhi.raybhoge/phishing-analysis-deconstructing-a-fake-microsoft-security-alert-3967baac3178)

---

## Executive Summary

Email remains a primary vector for social engineering operations. This investigation analyzes a targeted phishing attempt impersonating a **"Microsoft account team"** unusual sign-in alert. Rather than deploying a malicious credential-harvesting landing page, the threat actor utilized sophisticated delivery mechanisms, anti-analysis obfuscation, and direct reply-traps aimed at target validation and reconnaissance.

---

## Key Findings

| Attribute | Details |
| :--- | :--- |
| **Threat Category** | Social Engineering / Reconnaissance |
| **Spoofed Display Name** | `Microsoft account team` |
| **Claimed From Domain** | `access-accsecurity.com` |
| **Actual Origin Domain** | `quihdimdfghdrflmnder.co.uk` |
| **Sending IP** | `89.144.44.42` |
| **Reply-To Address** | `solutionteamrecognizd03@gmail.com` |
| **Authentication Status** | **SPF:** Fail \| **DKIM:** None \| **DMARC:** Error |

---

## Technical Header & Origin Analysis

Analyzing the `Received:` header chain from bottom to top reveals the true delivery path of the email packet across hops:

```bash
smtp
```
Received: from quihdimdfghdrflmnder.co.uk (89.144.44.42) by
DM6NAM04FT056.mail.protection.outlook.com ...
Authentication-Results: spf=none (sender IP is 89.144.44.42)
smtp.mailfrom=quihdimdfghdrflmnder.co.uk; dkim=none (message not signed)
header.d=none; dmarc=permerror action=none
header.from=access-accsecurity.com;
From: Microsoft account team <no-reply@access-accsecurity.com>
Reply-To: solutionteamrecognizd03@gmail.com
Return-Path: bounce@quihdimdfghdrflmnder.co.uk
Identified Anomalies
Header Mismatch & Identity Triangulation:

* **Display vs. Envelope:**  The From: header masquerades as no-reply@access-accsecurity.com.

* **Return-Path Discrepancy:** Non-delivery reports bounce back to bounce@quihdimdfghdrflmnder.co.uk.

* **Multi-Identity Exploitation:** Three completely distinct entities exist within one message: the trusted brand (Microsoft), the visible display subdomain, and the hosting infrastructure domain.

### The Reply-To Trap (Target Validation):

* **Action buttons (e.g., "Report The User", "Unsubscribe") utilize mailto:** URI schemes targeting solutionteamrecognizd03@gmail.com.

* **Objective:** No credential harvester URL was embedded. The primary vector is prompting a direct victim response to confirm an active, monitored email address for secondary targeting.

### Authentication Breakdown
[Sending IP: 89.144.44.42] ───❌ SPF Fail────► [No Authorization in DNS]
[DKIM Signature]           ───❌ Missing─► [Message Integrity Unverified]
[DMARC Record]             ───❌ Error───► [No Enforcement Policy]
SPF (Sender Policy Framework): Failed. IP 89.144.44.42 is not listed in the SPF record for access-accsecurity.com.

* **DKIM (DomainKeys Identified Mail):** None. The message lacks a cryptographic signature, making origin verification impossible.

* **DMARC permerror:** Indicates an unparseable or missing DMARC policy for the claimed domain, allowing spoofed messages to bypass default rejection rules if receiving gateways aren't configured strictly.

### Attack Mechanisms & Evasion Techniques
* **Bayesian Filter Poisoning (Spam Evasion):** Contains hidden blocks of randomized text designed to pollute NLP/statistical spam scoring algorithms.

* **Invisible Beaconing (Tracking Pixel):** Incorporates a zero-pixel hidden image to silently confirm message opens, victim IP locations, and user-agent string telemetry.

* **Artificial Urgency Injection:** Forces visual client flags using custom MIME headers (Importance: high, X-Priority: 1).

* **Static Context Obfuscation:** Hardcodes geolocation data, IP addresses, and device signatures directly into HTML markup rather than using dynamic mail-merge fields.

### Severity & Risk Assessment
* **Danger Level:** MEDIUM

* **Primary Objective:** Active Reconnaissance & Victim Profiling

* **Impact:** Successful interaction exposes recipient availability and metadata, priming the account for high-value Spear Phishing or Business Email Compromise (BEC) follow-up campaigns.

### Mitigation Strategies
* **Enforce Strict DMARC Policies:** Configure p=reject with aligned SPF/DKIM to enforce transport drops on unauthenticated senders.

* **Disable Remote Content Rendering:** Restrict automatic loading of external images in email clients to neutralize beacon tracking.

* **Inspect Raw Headers Before Interacting:** Verify domain alignment across From, Return-Path, and Reply-To headers during SOC triage.

<img src="images/email.png" width="450" height="300">                               
