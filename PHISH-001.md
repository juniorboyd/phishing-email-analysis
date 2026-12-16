# PHISH-001 — Phishing Email Analysis Report

> **Safety note:** This sample was parsed only as text (Python `email` module). It was never opened in an email client, no links were clicked or visited, and nothing was submitted to any scanning service. All indicators below are **defanged** (e.g. `hxxps://evil[.]com`).

## 1. Metadata

| Field | Value |
|---|---|
| Report ID | PHISH-001 |
| Date analyzed | 2026-12-16 |
| Analyst | juniorboyd (analysis performed with AI assistance, Claude) |
| Sample source | `email/sample-12840.eml` in [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-12840.eml) (repo commit `9bd4695f`) |
| Sample SHA256 (.eml file) | `cb6fef0645382d6b122ed2b07ddccf8864030cd6656c7e82db081cf6c34a93be` (20,151 bytes) |
| Verdict | **Malicious** |
| Category | Credential phishing (fake "2FA security check" from a bank) |
| Impersonated brand (if any) | "easybank" (display name `easybank deutschland`, German-language bank notice) |
| MITRE ATT&CK | T1566.002 Phishing: Spearphishing Link |

## 2. Executive Summary

The email pretends to be a routine security notice from the bank "easybank", asking the reader to "check" their two-factor authentication by clicking a **"Sicherheitsprüfung starten"** ("start security check") button. The button leads to a URL shortener (`eshort[.]net`) rather than any bank domain, and the button's hidden tooltip names a third unrelated domain (`splendidowarsaw[.]pl`). The message was sent through a Maltese ISP's mail servers (melita[.]com), so SPF, DKIM and DMARC all **pass** — authentication only proves the mail came from melita[.]com, not from the bank. Verdict: **Malicious credential phishing.**

## 3. Header Analysis

| Field | Value (defanged / redacted) | Assessment |
|---|---|---|
| Date | `Wed, 21 Oct 2026 11:46:38 -0700` (= 18:46:38 UTC) | Consistent with the first Received hop (18:46:59 UTC). |
| Subject | `Überprüfung Ihrer Zwei-Faktor-Authentifizierung` ("Review of your two-factor authentication"), UTF-8 Q-encoded | Security-themed pretext typical of credential phishing. |
| From (display name + address) | `"easybank deutschland" <easy-banking-team-accountsEB24A1DA-E376-5532-B530FFEAD3A709CSKUQUT[@]melita[.]com>` | Display name is a bank; the address is a random-looking mailbox at **melita[.]com** (a Maltese ISP). SpamAssassin at the sending ISP flagged `FROM_LOCAL_HEX` (hex string in the local part). |
| Return-Path | `easy-banking-team-accountsEB24A1DA-E376-5532-B530FFEAD3A709CSKUQUT[@]melita[.]com` | Same as From, so no mismatch — but both are unrelated to the bank. |
| Reply-To | Not present | — |
| Sender | Not present | — |
| To | `"easy-banking[@]support-team[.]com" <same melita[.]com address as From>` | To = From; the honeypot recipient is **not** in To/Cc, so it was delivered as **Bcc** (bulk sending pattern). The To display name is a fake support address. |
| Message-ID | `<20261021184844.862381C238B[@]krypton2[.]melitacable[.]com>` | Added by the ISP's relay krypton2[.]melitacable[.]com (timestamp + queue ID 862381C238B, which matches that relay's Received line) — consistent with the sending infrastructure, not with any bank. |
| Originating IP (first external hop) | `88[.]203[.]11[.]142` (rDNS `c11-142[.]i05-3[.]onvol[.]net`); HELO given as the IP literal `[94[.]231[.]205[.]89]` | HELO literal does not match the connecting IP. AbuseIPDB (looked up 2026-12-16): 88[.]203[.]11[.]142 = Melita plc, "Fixed Line ISP", Malta, 1 report (Hacking, Bad Web Bot), confidence 1%. 94[.]231[.]205[.]89 = MVPS LTD, Germany, data center, not reported. |
| Sending server hostname | `krypton3[.]melitacable[.]com` (`212[.]56[.]128[.]153`) handed the mail to Microsoft | AbuseIPDB: Melita plc, Malta, 2 reports (Phishing, Email Spam), confidence 1%, last 2026-12-02. |
| X-Mailer / User-Agent (if any) | Not present | — |
| Other | `X-Spam-Status: No, score=-1.8` (melita SpamAssassin); Microsoft `X-MS-Exchange-Organization-SCL: 6`, `RF:JunkEmail` | The ISP did not flag it; the recipient's Microsoft tenant scored it SCL 6 and filed it in **Junk**. |

### Received chain (read from bottom to top)

| Hop | From (host / IP) | By (host) | Timestamp | Notes |
|---|---|---|---|---|
| 1 (oldest) | HELO `[94[.]231[.]205[.]89]`, actual `c11-142[.]i05-3[.]onvol[.]net [88[.]203[.]11[.]142]` | krypton2[.]melitacable[.]com | 21 Oct 2026 20:46:59 +0200 | Originating hop: plain `ESMTP` (no authenticated-submission marker visible). Melita customer IP. |
| 2 | krypton2 (127.0.0.1) | krypton12 / amavis (port 10024) | 20:48:43 +0200 | Internal content filter (amavis). |
| 3 | localhost (127.0.0.1) | krypton2[.]melitacable[.]com | 20:48:44 +0200 | Re-injection after filtering; DKIM signed again (d=melita[.]com). |
| 4 | krypton2[.]melitacable[.]com [212[.]56[.]128[.]131] | krypton3[.]melitacable[.]com | 20:48:44 +0200 | ISP outbound relay. |
| 5 | krypton3[.]melitacable[.]com (212[.]56[.]128[.]153) | CH01EPF000BE94F[.]mail[.]protection[.]outlook[.]com | 19:58:04 UTC | Enters Microsoft 365 (~69 min after hop 4). |
| 6–8 | Microsoft internal hops | DS1PR03CA0023 → PH8PR10MB6598 → MW4PR10MB5749 | 19:58:07–19:58:09 UTC | Internal delivery to the honeypot mailbox. |

## 4. Authentication Results

| Check | Result | Domain evaluated | Notes |
|---|---|---|---|
| SPF | **pass** | smtp.mailfrom = melita[.]com (IP 212[.]56[.]128[.]153, helo krypton3[.]melitacable[.]com) | From `Received-SPF` and `Authentication-Results`. |
| DKIM | **pass** (two signatures) | d=melita[.]com, s=default | Both signatures added by krypton2[.]melitacable[.]com (OpenDKIM). |
| DMARC | **pass** (action=none) | header.from = melita[.]com | `compauth=pass reason=100`. Published DMARC policy of melita[.]com: **Not checked** (no DNS lookup tool was available). |

Source of results: `Authentication-Results` / `Received-SPF` headers stamped by Microsoft (mx[.]microsoft[.]com).

Everything passes because the message really was sent by melita[.]com's servers. Authentication proves *which domain sent it*, not that the sender is the bank shown in the display name — the domain has nothing to do with "easybank".

## 5. Body & Social Engineering Analysis

- **Pretext / story:** "As part of our regular security checks we ask you to review your two-factor authentication (2FA)… make sure your current security settings are stored correctly." A status box says "Zur Überprüfung bereit" ("ready for review").
- **Urgency or fear tactics:** Mild — framed as a mandatory routine security control rather than an explicit threat or deadline.
- **Call to action:** Green button **"Sicherheitsprüfung starten"** (start security check). A 2FA "check" is a classic lure for harvesting online-banking credentials and one-time codes.
- **Brand impersonation elements:** Text logo "easybank", green colour scheme (rgb 23,100,67), sign-off "Ihr Easy Bank Serviceteam". No images, no legal footer, no customer name (generic greeting-less body).
- **Language / grammar red flags:** German text is fluent; inconsistency between "easybank" and "Easy Bank". The HTML uses `x_cke_show_border` classes (an `x_` prefix as added by Outlook on the web), which may indicate the template was copied from another rendered email — observation only.
- **Encoding used:** `multipart/alternative`, text/plain + text/html, both quoted-printable UTF-8; decoded with Python. No scripts, forms or iframes in the HTML.

### Link text vs real destination

| Displayed text | Real href (defanged) | Match? |
|---|---|---|
| "Sicherheitsprüfung starten" (button) | `hxxps://eshort[.]net/KiWQa` (wrapped by the recipient tenant's Safe Links: `hxxps://na01[.]safelinks[.]protection[.]outlook[.]com/?url=hxxps%3A%2F%2Feshort[.]net%2FKiWQa&...`) | **No** — a URL shortener, not a bank domain |
| Tooltip (`title` attribute) of the same button | `hxxps://splendidowarsaw[.]pl/-easodinlarut/` | **No** — a third, unrelated Polish domain; it is never the actual link target |

The Safe Links wrapper was added by the receiving Microsoft 365 tenant; the attacker's original target is the `url=` parameter (`eshort[.]net`).

## 6. URL / Attachment Analysis

### URLs

| # | Defanged URL | Domain age / registrar (if checked) | VirusTotal | urlscan.io (lookup only, nothing submitted) | Notes |
|---|---|---|---|---|---|
| 1 | `hxxps://eshort[.]net/KiWQa` | urlscan WHOIS: registrar "mat bao corporation", created 2023-11-05 (urlscan also displayed "8yr old", which conflicts with that date) | Not checked (VirusTotal's web UI returned no readable content without JavaScript when tried in PHISH-002, so it was not used) | Domain page: "Not observed on urlscan.io"; resolves to 191[.]96[.]54[.]225, AS47583 Hostinger, PTR `mta-225[.]merchantbio[.]nl` | Shortener hides the final landing page. Final destination **not checked** (URL was not visited). |
| 2 | `hxxps://splendidowarsaw[.]pl/-easodinlarut/` | urlscan: "5mo old"; WHOIS not available ("request limit exceeded") | Not checked | Domain page: "Not observed on urlscan.io"; 185[.]253[.]215[.]15, AS48707 OPS PL, PTR `web5[.]47[.]pl` | Only present as tooltip text; possibly a leftover/alternative landing page. Not visited. |

### Attachments

| File name | Declared type | Size | SHA256 | VirusTotal | Notes |
|---|---|---|---|---|---|
| None | — | — | — | — | No attachments; only text/plain and text/html parts. |

## 7. Indicators of Compromise (IOCs)

| Type | Defanged Value | VirusTotal result | urlscan / other result |
|---|---|---|---|
| Sender email | `easy-banking-team-accountsEB24A1DA-E376-5532-B530FFEAD3A709CSKUQUT[@]melita[.]com` | N/A | N/A |
| Sender domain | `melita[.]com` (legitimate ISP domain, abused) | Not checked | Not checked |
| Originating IP | `88[.]203[.]11[.]142` | Not checked | AbuseIPDB: Melita plc, Malta, 1 report, 1% |
| HELO literal | `94[.]231[.]205[.]89` | Not checked | AbuseIPDB: MVPS LTD, Germany, not reported |
| Relay IP | `212[.]56[.]128[.]153` (krypton3[.]melitacable[.]com) | Not checked | AbuseIPDB: 2 reports (Phishing, Email Spam), 1% |
| URL | `hxxps://eshort[.]net/KiWQa` | Not checked | urlscan: not observed; Hostinger IP 191[.]96[.]54[.]225 |
| URL | `hxxps://splendidowarsaw[.]pl/-easodinlarut/` | Not checked | urlscan: not observed; 185[.]253[.]215[.]15 |
| Subject | `Überprüfung Ihrer Zwei-Faktor-Authentifizierung` | N/A | N/A |
| File hash (SHA256) | N/A (no attachment) | N/A | N/A |

## 8. Verdict Reasoning

**Verdict:** Malicious

Key evidence:
1. **Brand/sender mismatch:** display name "easybank deutschland" but the address is a random hex-like mailbox at an unrelated Maltese ISP (melita[.]com); the email was Bcc'd to the recipient with To = From.
2. **Deceptive link:** the "start security check" button points to a URL shortener (`eshort[.]net`) and carries a tooltip naming another unrelated domain (`splendidowarsaw[.]pl`) — no bank domain anywhere in the message.
3. **Credential-harvesting pretext:** a "2FA review" request with a single button and no personalisation is a standard lure for capturing online-banking logins and one-time codes. Microsoft's filter independently scored it SCL 6 (Junk).

Note: SPF/DKIM/DMARC passing is *not* evidence of legitimacy here — it only confirms melita[.]com infrastructure was used.

## 9. Recommended Actions (SOC response)

| Priority | Action | Details |
|---|---|---|
| Containment | Block sender address / domain | Block the exact sender address. Do **not** block all of melita[.]com (legitimate ISP); instead report the abuse to the ISP's abuse contact. |
| Containment | Block URL / domain / IP at web proxy, DNS filter, firewall | Block `eshort[.]net/KiWQa` (or the whole shortener domain if not business-relevant) and `splendidowarsaw[.]pl`. |
| Containment | Block attachment hash | N/A (no attachment). |
| Eradication | Search and purge the same email from all mailboxes | Search by Subject `Überprüfung Ihrer Zwei-Faktor-Authentifizierung`, sender address above, Message-ID `20261021184844.862381C238B[@]krypton2[.]melitacable[.]com`, and URL `eshort[.]net/KiWQa`. |
| Recovery | If any user clicked / entered credentials | Treat the bank/online account as compromised: contact the bank, reset password, re-enrol 2FA, review recent transactions; check proxy logs for hits on the two domains. |
| Recovery | If attachment was opened | N/A. |
| Awareness | Notify users / share an example | Share the screenshot of the "2FA check" lure; remind users that banks do not ask to "verify 2FA" via email links. |

## 10. Lessons Learned & Detection Ideas

- SPF/DKIM/DMARC **pass** does not mean safe: attackers who send through a real ISP or webmail provider get fully aligned authentication. Detection must compare the **display name** (a bank/brand) with the **sending domain**.
- Alert when a link's `title`/tooltip domain differs from the `href` domain, and when a "security/verification" email links to a URL shortener.
- Bcc-only delivery with To = From is a cheap bulk-phishing heuristic worth scoring.
- Mismatched HELO (IP literal) vs connecting IP on the first hop is a useful sign of a non-standard sending client.
- Personal takeaway: always read the Received chain bottom-up — the "trusted" ISP relays at the top hide a residential customer IP at the bottom.

## 11. References

- Sample: <https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-12840.eml>
- AbuseIPDB IP check pages (abuseipdb.com/check/<ip>), looked up 2026-12-16 for 88[.]203[.]11[.]142, 94[.]231[.]205[.]89, 212[.]56[.]128[.]153
- urlscan.io domain pages (urlscan.io/domain/<domain>, lookup only, nothing submitted), 2026-12-16, for eshort[.]net and splendidowarsaw[.]pl
- Not checked: VirusTotal (its web UI returned no readable content without JavaScript when tried in PHISH-002), DNS/DMARC policy records, final landing pages of the URLs (intentionally not visited).
