<!-- Suggested theme: Brand impersonation (e.g. bank, delivery company, streaming or tech brand)
     Pick a sample from rf-peixoto/phishing_pot that matches this theme.
     Expected MITRE mapping (verify against your sample): T1566.002 Phishing: Spearphishing Link (or T1566.001 if it carries a file)
     Replace every <fill in> placeholder with YOUR OWN findings. Do not invent results. -->

# PHISH-002 — Phishing Email Analysis Report

> **Safety note:** This sample was opened only as plain text in a text editor. No links were clicked and no attachments were opened. All indicators below are **defanged** (e.g. `hxxps://evil[.]com`).

## 1. Metadata

| Field | Value |
|---|---|
| Report ID | PHISH-002 |
| Date analyzed | `<YYYY-MM-DD>` |
| Analyst | `<your name / GitHub handle>` |
| Sample source | `<link to the exact .eml file in https://github.com/rf-peixoto/phishing_pot>` |
| Sample SHA256 (.eml file) | `<fill in — from Get-FileHash>` |
| Verdict | `<Malicious / Suspicious / Benign>` |
| Category | `<Brand impersonation (confirm)>` |
| Impersonated brand (if any) | `<fill in or N/A>` |
| MITRE ATT&CK | `<e.g. T1566.002 Phishing: Spearphishing Link / T1566.001 Phishing: Spearphishing Attachment>` |

## 2. Executive Summary

`<2–3 sentences for a non-technical manager: what the email pretends to be, what it wants the user to do (enter a password / open a file / pay), and your verdict.>`

## 3. Header Analysis

| Field | Value (defanged / redacted) | Assessment |
|---|---|---|
| Date | `<fill in>` | `<fill in>` |
| Subject | `<fill in>` | `<e.g. urgency wording?>` |
| From (display name + address) | `<fill in>` | `<does the display name match the domain?>` |
| Return-Path | `<fill in>` | `<same domain as From?>` |
| Reply-To | `<fill in or "not present">` | `<replies redirected elsewhere?>` |
| To | `<redacted>` | `<fill in>` |
| Message-ID | `<fill in>` | `<domain in Message-ID consistent with sender?>` |
| Originating IP (first external hop) | `<fill in>` | `<owner / country / reputation>` |
| Sending server hostname | `<fill in>` | `<fill in>` |
| X-Mailer / User-Agent (if any) | `<fill in or N/A>` | `<fill in>` |

### Received chain (read from bottom to top)

| Hop | From (host / IP) | By (host) | Timestamp | Notes |
|---|---|---|---|---|
| 1 (oldest) | `<fill in>` | `<fill in>` | `<fill in>` | `<fill in>` |
| 2 | `<fill in>` | `<fill in>` | `<fill in>` | `<fill in>` |
| … | | | | |

## 4. Authentication Results

| Check | Result (pass / fail / softfail / neutral / none) | Domain evaluated | Notes |
|---|---|---|---|
| SPF | `<fill in>` | `<fill in>` | `<fill in>` |
| DKIM | `<fill in>` | `<d= value>` | `<fill in>` |
| DMARC | `<fill in>` | `<fill in>` | `<policy p=none/quarantine/reject?>` |

Source of results: `<Authentication-Results header / MXToolbox Email Header Analyzer>`

`<1–2 sentences: what do these results mean? e.g. "SPF passed but for an unrelated domain, so it does not prove the email came from the brand shown in From.">`

## 5. Body & Social Engineering Analysis

- **Pretext / story:** `<fill in>`
- **Urgency or fear tactics:** `<fill in — quote short phrases>`
- **Call to action:** `<fill in>`
- **Brand impersonation elements (logos, footer, colors):** `<fill in>`
- **Language / grammar red flags:** `<fill in>`
- **Encoding used (base64 / quoted-printable / HTML):** `<fill in — decoded with CyberChef?>`

### Link text vs real destination

| Displayed text | Real href (defanged) | Match? |
|---|---|---|
| `<fill in>` | `<fill in>` | `<Yes / No>` |

## 6. URL / Attachment Analysis

### URLs

| # | Defanged URL | Domain age / registrar (if checked) | VirusTotal | urlscan.io (Unlisted/Private) | Notes |
|---|---|---|---|---|---|
| 1 | `<fill in>` | `<fill in>` | `<x / y vendors flagged>` | `<verdict + what the page shows>` | `<fill in>` |

### Attachments

| File name | Declared type (Content-Type) | Size | SHA256 | VirusTotal (hash search) | Notes |
|---|---|---|---|---|---|
| `<fill in or "None">` | `<fill in>` | `<fill in>` | `<fill in>` | `<x / y vendors / not found>` | `<e.g. double extension, Defender quarantined it>` |

## 7. Indicators of Compromise (IOCs)

| Type | Defanged Value | VirusTotal result | urlscan result |
|---|---|---|---|
| Sender email | `<fill in>` | `N/A` | `N/A` |
| Sender domain | `<fill in>` | `<fill in>` | `<fill in>` |
| Originating IP | `<fill in>` | `<fill in>` | `N/A` |
| URL | `<fill in>` | `<fill in>` | `<fill in>` |
| File hash (SHA256) | `<fill in>` | `<fill in>` | `N/A` |

## 8. Verdict Reasoning

**Verdict:** `<Malicious / Suspicious / Benign>`

Key evidence:
1. `<fill in>`
2. `<fill in>`
3. `<fill in>`

## 9. Recommended Actions (SOC response)

| Priority | Action | Details |
|---|---|---|
| Containment | Block sender address / domain | `<fill in>` |
| Containment | Block URL / domain / IP at web proxy, DNS filter, firewall | `<fill in>` |
| Containment | Block attachment hash in EDR / email gateway | `<fill in or N/A>` |
| Eradication | Search and purge the same email from all mailboxes | `<e.g. search by subject, sender, Message-ID>` |
| Recovery | If any user clicked / entered credentials: reset password, revoke sessions, check MFA and mailbox rules | `<fill in>` |
| Recovery | If attachment was opened: isolate host and escalate to IR | `<fill in or N/A>` |
| Awareness | Notify users / share an example of this lure | `<fill in>` |

## 10. Lessons Learned & Detection Ideas

- `<e.g. Alert when display name contains a brand but the sending domain does not belong to it>`
- `<e.g. Flag emails failing DMARC from domains that publish p=reject>`
- `<e.g. Quarantine attachments with double extensions like .pdf.html>`
- `<What did you learn personally from this sample?>`

## 11. References

- Sample: `<link>`
- VirusTotal: `<link to report, if it contains no personal data>`
- urlscan.io: `<link only if scan is Unlisted/Private and safe to share — otherwise "screenshot in /images">`
