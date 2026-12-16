# PHISH-002 — Phishing Email Analysis Report

> **Safety note:** This sample was parsed only as text (Python `email` module). It was never opened in an email client, no links were clicked or visited, and nothing was submitted to any scanning service. All indicators below are **defanged** (e.g. `hxxps://evil[.]com`).

## 1. Metadata

| Field | Value |
|---|---|
| Report ID | PHISH-002 |
| Date analyzed | 2026-12-16 |
| Analyst | juniorboyd (analysis performed with AI assistance, Claude) |
| Sample source | `email/sample-12793.eml` in [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-12793.eml) (repo commit `9bd4695f`) |
| Sample SHA256 (.eml file) | `5094bd7a3f45f19d20281eb9673076726e0fff984e2ee32a63e93de6de642a21` (16,824 bytes) |
| Verdict | **Malicious** |
| Category | Brand impersonation (fake Ledger hardware-wallet "urgent firmware update") |
| Impersonated brand (if any) | Ledger (crypto hardware wallet) |
| MITRE ATT&CK | T1566.002 Phishing: Spearphishing Link; T1656 Impersonation |

## 2. Executive Summary

The email pretends to come from Ledger and says the reader's hardware wallet "is not currently running the latest firmware release" and must be updated before **1 November 2026**. The "Update Now" button leads to `nanosplus[.]at`, a domain that urlscan.io reports as about 2 months old, not to any Ledger domain. The message was sent through **Alchemer** (a legitimate online survey/email SaaS), so SPF, DKIM and DMARC all pass for alchemer[.]com. Fake "wallet update" pages are commonly used to steal recovery phrases, but the landing page was not visited, so its exact behaviour is **not confirmed**. Verdict: **Malicious brand impersonation.**

## 3. Header Analysis

| Field | Value (defanged / redacted) | Assessment |
|---|---|---|
| Date | `Mon, 26 Oct 2026 03:29:50 +0000` | Matches the Alchemer hop (03:29:51 UTC). |
| Subject | `Your Device Needs An Urgent Update` (UTF-8 Base64-encoded) | Urgency wording ("Urgent"). |
| From (display name + address) | `Ledger <noreply[@]alchemer[.]com>` | Display name is the brand; the address belongs to the SaaS platform **alchemer[.]com**, not to Ledger. |
| Return-Path | `noreply[@]alchemer[.]com` | Same domain as From (alchemer), unrelated to Ledger. |
| Reply-To | `noreply <noreply[@]alchemer[.]com>` | Replies go to a no-reply mailbox at the SaaS platform. |
| Sender | Not present | — |
| To | `team[@]ledger[.]com` | The honeypot recipient is **not** in To; it received the mail as **Bcc**. Putting the real brand's address in To makes the email look internal/official. |
| Message-ID | `<4984e9f34958125.3cce08419212c75ffc20213a95c143e5[@]alchemer[.]com>` | Consistent with the Alchemer platform, not Ledger. |
| Originating IP (first external hop) | `164[.]177[.]132[.]171` (`rspmtalon-04[.]alchemer[.]com`) | AbuseIPDB (2026-12-16): ISP "RSPC-UK-SURVEYGIZMO IP Space", data center, London UK, **20 reports from 15 reporters** (Email Spam 16, Phishing 2, Port Scan 2, Hacking 2, Brute-Force 2), confidence 38%, last report 2026-11-22. |
| Sending server hostname | `rspmtalon-04[.]alchemer[.]com` | Alchemer's mail server. The attacker's own IP is not visible (the message was composed inside the SaaS). |
| X-Mailer / User-Agent (if any) | `X-Mailer: Alchemer` | Confirms the platform. `List-Unsubscribe` contains campaign identifiers `cid90038388_sid91277401` (Alchemer campaign/survey IDs — useful for an abuse report). |
| Other | `X-MS-Exchange-Organization-SCL: -1`, `OFR:TrustedSenderList`, `dest:I` | Delivered to the **Inbox** because of a trusted-sender/allow-list entry in the receiving mailbox (honeypot configuration), i.e. filtering was bypassed, not passed on merit. `BCL:4`. |

### Received chain (read from bottom to top)

| Hop | From (host / IP) | By (host) | Timestamp | Notes |
|---|---|---|---|---|
| 1 (oldest) | (internal) | rspmtalon-04[.]alchemer[.]com | 26 Oct 2026 03:29:51 UTC | Message created/queued on Alchemer; envelope-from `noreply[@]alchemer[.]com`. |
| 2 | rspmtalon-04[.]alchemer[.]com (164[.]177[.]132[.]171) | CH3PEPF0000000C[.]mail[.]protection[.]outlook[.]com | 15:49:56 UTC | Enters Microsoft 365 about 12 h 20 min after hop 1 (queueing on the sending side). |
| 3–7 | Microsoft internal hops | CH0PR03CA0313 → AMBPR03MB11845 → AS9P250CA0016 → LY0PR10MB056013 → MW4PR10MB5749 | 15:50:30–15:50:35 UTC | Internal delivery. |

## 4. Authentication Results

| Check | Result | Domain evaluated | Notes |
|---|---|---|---|
| SPF | **pass** | smtp.mailfrom = alchemer[.]com (164[.]177[.]132[.]171) | From `Received-SPF` / `Authentication-Results`. |
| DKIM | **pass** | d=alchemer[.]com, s=key1, i=noreply[@]alchemer[.]com | Signed headers include From and Reply-To. |
| DMARC | **pass** (action=none) | header.from = alchemer[.]com | `compauth=pass reason=100`. Published DMARC policy: **Not checked** (no DNS lookup tool available). |

Source of results: `Authentication-Results` / `Received-SPF` headers stamped by Microsoft (mx[.]microsoft[.]com).

All checks pass because the email genuinely came from Alchemer. This is the core trick of SaaS-abuse phishing: the attacker borrows a reputable platform's sending reputation, and the only thing that "lies" is the display name **Ledger**.

## 5. Body & Social Engineering Analysis

- **Pretext / story:** "Your device is not currently running the latest firmware release. This update includes security fixes that protect your wallet against known vulnerabilities, and completing it is required to keep your device fully supported."
- **Urgency or fear tactics:** Deadline — "complete the update before November 1, 2026"; fear of "known vulnerabilities" and losing "uninterrupted access".
- **Call to action:** Black rounded button **"Update Now"**.
- **Brand impersonation elements:** "Ledger Wallet Logo" image loaded from `cdn[.]prod[.]website-files[.]com` (a website-builder CDN); tagline "ADVANCING CRYPTO SELF-CUSTODY"; footer "© 2026 Ledger SAS", a Paris street address, and a long investment-risk disclaimer.
- **Language / grammar red flags:** English is clean. The strongest content red flag is that **all six footer links** (Support Center, Security Updates, Ledger Live App, Notification Settings, Terms of Use, Risk & Compliance Disclosure) are dead `href="#"` — only the phishing button has a real destination.
- **Encoding used:** `multipart/alternative`, text/plain + text/html, quoted-printable UTF-8; Subject Base64 UTF-8. Decoded with Python. HTML contains no scripts, forms or iframes.

### Link text vs real destination

| Displayed text | Real href (defanged) | Match? |
|---|---|---|
| "Update Now" | `hxxps://nanosplus[.]at/updatermscrr4x` (wrapped by the recipient tenant's Safe Links: `hxxps://na01[.]safelinks[.]protection[.]outlook[.]com/?url=hxxps%3A%2F%2Fnanosplus[.]at%2Fupdatermscrr4x&...`) | **No** — not a Ledger domain |
| Support Center / Security Updates / Ledger Live App / Notification Settings / Terms of Use / Risk & Compliance Disclosure | `#` | **No** — placeholders only |

## 6. URL / Attachment Analysis

### URLs

| # | Defanged URL | Domain age / registrar (if checked) | VirusTotal | urlscan.io (lookup only, nothing submitted) | Notes |
|---|---|---|---|---|---|
| 1 | `hxxps://nanosplus[.]at/updatermscrr4x` | urlscan: "2 months old"; WHOIS section empty (registrar not shown) | Not checked (VirusTotal domain page returned no readable content without JavaScript) | Domain page: "Not observed on urlscan.io"; resolves to 188[.]114[.]96[.]3 / 188[.]114[.]97[.]3, AS13335 Cloudflare | Young domain behind Cloudflare. Landing page **not visited**, so whether it asks for a recovery phrase or serves a download is **not checked**. |
| 2 | `hxxps://cdn[.]prod[.]website-files[.]com/614c99cf4f23700c8aa3752a/65850b757cec5829d022f093_Ledger Wallet Logo.png` | Not checked | Not checked | Not checked | Logo image only (website-builder CDN); not a phishing destination. |

### Attachments

| File name | Declared type | Size | SHA256 | VirusTotal | Notes |
|---|---|---|---|---|---|
| None | — | — | — | — | No attachments. |

## 7. Indicators of Compromise (IOCs)

| Type | Defanged Value | VirusTotal result | urlscan / other result |
|---|---|---|---|
| Sender email | `noreply[@]alchemer[.]com` (legitimate SaaS address, abused) | N/A | N/A |
| Sender domain | `alchemer[.]com` | Not checked | Not checked |
| Originating IP | `164[.]177[.]132[.]171` | Not checked | AbuseIPDB: 20 reports, 38% confidence |
| Platform campaign IDs | `cid90038388`, `sid91277401` (from List-Unsubscribe) | N/A | N/A |
| URL | `hxxps://nanosplus[.]at/updatermscrr4x` | Not checked | urlscan: not observed, domain ~2 months old, Cloudflare |
| Domain | `nanosplus[.]at` | Not checked | see above |
| Subject | `Your Device Needs An Urgent Update` | N/A | N/A |
| File hash (SHA256) | N/A (no attachment) | N/A | N/A |

## 8. Verdict Reasoning

**Verdict:** Malicious

Key evidence:
1. **Brand impersonation via SaaS abuse:** From shows "Ledger" but every technical identifier (address, Return-Path, Reply-To, Message-ID, DKIM d=, X-Mailer) belongs to alchemer[.]com, a survey platform.
2. **Off-brand, young link target:** the only working link goes to `nanosplus[.]at`, which urlscan reports as ~2 months old and is not a Ledger domain; all other links are dead `#` placeholders.
3. **Classic wallet-phishing pretext:** "urgent firmware update" with a hard deadline, sent Bcc while showing `team[@]ledger[.]com` in To to look official. The sending IP has 20 abuse reports including Phishing on AbuseIPDB.

## 9. Recommended Actions (SOC response)

| Priority | Action | Details |
|---|---|---|
| Containment | Block sender address / domain | Do not block alchemer[.]com wholesale if the business uses it; instead create a rule for display name "Ledger" (or any brand) + sender domain alchemer[.]com, and report campaign `cid90038388` / `sid91277401` to the platform's abuse address (`abuse[@]alchemer[.]com`, from `X-Complaints-To`). |
| Containment | Block URL / domain / IP | Block `nanosplus[.]at` at proxy/DNS. Blocking the Cloudflare IPs is not useful (shared). |
| Containment | Block attachment hash | N/A. |
| Eradication | Search and purge | Search by Subject `Your Device Needs An Urgent Update`, sender `noreply[@]alchemer[.]com` with display name "Ledger", URL `nanosplus[.]at`, Message-ID above. |
| Recovery | If any user clicked / entered data | If a recovery phrase was entered, treat the wallet as compromised: move funds to a new wallet with a new seed immediately. If any file was downloaded, isolate the host and escalate. Check proxy logs for `nanosplus[.]at`. |
| Recovery | If attachment was opened | N/A. |
| Awareness | Notify users | Remind users that a hardware-wallet vendor never asks for the 24-word recovery phrase and firmware updates are done only through the vendor's own app. |

## 10. Lessons Learned & Detection Ideas

- Legitimate marketing/survey platforms (here Alchemer) give attackers perfect SPF/DKIM/DMARC. Detection should key on **display-name brand vs. sending domain** (e.g. "Ledger" from a non-ledger domain).
- An email where every footer link is `#` and only one button has a real URL is a strong, cheap HTML heuristic.
- A recipient address absent from To/Cc (Bcc delivery) plus a brand's real address in To is a deliberate trust trick.
- Allow-lists can defeat filtering entirely: this mail had SCL -1 and landed in the Inbox only because of a trusted-sender entry — review allow-lists that include bulk-mail SaaS domains.
- Personal takeaway: "authentication passed" only answers *who sent it technically*, never *who it claims to be*.

## 11. References

- Sample: <https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-12793.eml>
- AbuseIPDB IP check page (abuseipdb.com/check/<ip>), looked up 2026-12-16 for 164[.]177[.]132[.]171
- urlscan.io domain page (urlscan.io/domain/<domain>, lookup only, nothing submitted), 2026-12-16, for nanosplus[.]at
- Not checked: VirusTotal (web UI not readable without JavaScript), DNS/DMARC policy records, WHOIS registrar of nanosplus[.]at, and the landing page content (intentionally not visited).
