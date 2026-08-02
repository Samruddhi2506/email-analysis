# Phishing Analysis: Deconstructing a Fake Microsoft Security Alert

**Author:** Samruddhi Raybhoge  
**Original Article:** [Read on Medium](https://medium.com) *(Insert your Medium article URL here)*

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