# PHISH-003 — Phishing Email Analysis Report

> **Safety note:** This sample was parsed only as text (Python `email` module). The PDF attachment was **never opened or rendered by a PDF reader**: it was decoded to bytes, hashed, and its internal objects were read as text; the single embedded page image was decompressed from the raw stream to look at the lure. No links were clicked or visited, and nothing was submitted to any scanning service. All indicators below are **defanged** (e.g. `hxxps://evil[.]com`).

## 1. Metadata

| Field | Value |
|---|---|
| Report ID | PHISH-003 |
| Date analyzed | 2026-12-16 |
| Analyst | juniorboyd (analysis performed with AI assistance, Claude) |
| Sample source | `email/sample-11851.eml` in [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-11851.eml) (repo commit `9bd4695f`) |
| Sample SHA256 (.eml file) | `ea9699ab6f73fcd0019c4f5909ae2ca048e37cd92a5678809ffd3c9e573e2a4d` (144,144 bytes) |
| Verdict | **Malicious** |
| Category | Malicious attachment (PDF lure linking to an external payload/landing page). Malware delivery is **suspected but not confirmed** — the final page was not retrieved. |
| Impersonated brand (if any) | Banco do Brasil ("BB"), Brazilian income-tax (IRPF) refund theme |
| MITRE ATT&CK | T1566.001 Phishing: Spearphishing Attachment; T1204.001 User Execution: Malicious Link (the click happens inside the PDF) |

## 2. Executive Summary

The email, written in Portuguese, tells the reader they have **R$ 4.593,21** of income-tax refund waiting and must "follow the instructions in the attached file". The attached PDF is a single page showing a Banco do Brasil-styled notice with a big **"CLIQUE AQUI"** ("click here") button; about two-thirds of the page is one clickable link to an Azure Storage static website (`palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net`). It was sent from a free Gmail account, not from the bank. The same PDF generator, layout and Azure-static-site pattern appear in **five other samples** in the dataset (July 2023), so this is part of a campaign. Verdict: **Malicious**; what the Azure page delivers (malware download or data-theft form) was **not checked**.

> Note on recency: this sample is from July 2023. Among the ~1,765 recent samples surveyed for this project (sample-11100 to sample-12864), the 2026 emails with attachments mostly carried 0-byte decoy "attachments" or plain images, so this older sample was chosen because its attachment has real, analysable content.

## 3. Header Analysis

| Field | Value (defanged / redacted) | Assessment |
|---|---|---|
| Date | `Tue, 18 Jul 2023 13:48:40 +0000` | Matches the first hop (06:48:40 PDT = 13:48:40 UTC). |
| Subject | `Saldo Liberado-SvQTr6zVfm1D0` ("Balance released-…") | Money bait plus a random suffix (likely to defeat subject-based filtering). |
| From (display name + address) | `"[ BB ] - Restituição de IRPF - Cod. 707382225672" <gardnerlina330[@]gmail[.]com>` (display name Base64-encoded) | Display name claims Banco do Brasil / tax refund; the address is a random-looking free Gmail account. |
| Return-Path | `gardnerlina330[@]gmail[.]com` | Same as From. |
| Reply-To | Not present | — |
| Sender | Not present | — |
| To | `phishing[@]pot` (dataset placeholder for the honeypot address) | Body greets the recipient by e-mail address ("Prezado …") — no real name. |
| Message-ID | `<16b53bbfb62dfe1a70498da02dbbdfc6[@]gmail[.]com>` | 32 hex characters @gmail[.]com — supplied by the sending script/client; the same format appears in the related samples below. |
| Originating IP (first external hop) | `104[.]46[.]106[.]230`, HELO `az3.domain` | Submitted to smtp[.]gmail[.]com via **ESMTPSA** (authenticated SMTP with the Gmail account's credentials). AbuseIPDB (2026-12-16): Microsoft Corporation, data center, Boydton, Virginia, US — **not reported**. A cloud VM sending through Gmail with a generic HELO is typical of scripted bulk sending. |
| Sending server hostname | `mail-qv1-f43[.]google[.]com` (`209[.]85[.]219[.]43`) | Google outbound server. |
| X-Mailer / User-Agent (if any) | Not present | — |
| Other | `X-MS-Exchange-Organization-SCL: 1`, `dest:I` | Microsoft delivered it to the **Inbox** (not filtered). |

### Received chain (read from bottom to top)

| Hop | From (host / IP) | By (host) | Timestamp | Notes |
|---|---|---|---|---|
| 1 (oldest) | `az3.domain` ([104[.]46[.]106[.]230]) | smtp[.]gmail[.]com (ESMTPSA, TLS1.2) | 18 Jul 2023 06:48:40 -0700 | Originating client: Azure-hosted IP, authenticated Gmail submission. |
| 2 | — | mail-qv1-f43[.]google[.]com | 06:48:42 -0700 | Gmail internal (`with SMTP id …`). |
| 3 | mail-qv1-f43[.]google[.]com (209[.]85[.]219[.]43) | VE1EUR01FT077[.]mail[.]protection[.]outlook[.]com | 13:48:42 UTC | Enters Microsoft 365. |
| 4–6 | Microsoft internal hops | FR3P281CA0086 → IA1PR19MB6226 → MN0PR19MB6312 | 13:48:43–13:48:45 UTC | Internal delivery. |

## 4. Authentication Results

| Check | Result | Domain evaluated | Notes |
|---|---|---|---|
| SPF | **pass** | smtp.mailfrom = gmail[.]com (209[.]85[.]219[.]43) | Google's server is authorised for gmail[.]com. |
| DKIM | **pass** | d=gmail[.]com, s=20221208 | (Plus Google's internal `X-Google-DKIM-Signature` d=1e100[.]net.) |
| DMARC | **pass** (action=none) | header.from = gmail[.]com | `compauth=pass reason=100`. gmail[.]com's published policy: **Not checked** (no DNS tool available). |

Source of results: `Authentication-Results` / `Received-SPF` headers stamped by Microsoft.

All pass because the attacker used a real Gmail account. A bank would never send from `@gmail[.]com`; authentication cannot catch a free-mail account using a bank's name in the display name.

## 5. Body & Social Engineering Analysis

- **Pretext / story:** "Você tem R$4.593,21 à restituir. Siga as orientações do arquivo em anexo para concluir a restituição." (You have R$4,593.21 to be refunded; follow the instructions in the attached file.) A fake "Protocolo de Entrega do E-mail" (delivery protocol) number adds an official feel.
- **Urgency or fear tactics:** Greed rather than fear — free money waiting. The PDF adds "the amount will be credited automatically within 24 hours" after the request.
- **Call to action:** Open the PDF attachment, then click **"CLIQUE AQUI"** inside it.
- **Brand impersonation elements:** Display name "[ BB ] - Restituição de IRPF"; inside the PDF: a yellow/blue "BB" logo, the heading "Notificação - BANCO DO BRASIL S.A" with a CNPJ (company tax ID) line, and the same R$ 4.593,21 amount.
- **Language / grammar red flags:** The text/plain part contains raw HTML entities (`Voc&ecirc;`, `&agrave;`) — sloppy template generation; "à restituir" is grammatically wrong; recipient addressed by e-mail address only.
- **Encoding used:** `multipart/mixed` → `multipart/alternative` (text/plain + text/html, quoted-printable) + Base64 PDF attachment. Decoded with Python. The email body itself contains **no links** — the link is only inside the PDF, which helps it slip past URL scanners that only read the email body.

### Link text vs real destination

| Displayed text | Real href (defanged) | Match? |
|---|---|---|
| "CLIQUE AQUI" button / whole PDF page (link annotation covering about two-thirds of the A4 page: Rect 5,185 → 525,837) | `hxxps://palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net/` | **No** — a random Azure Storage static-website hostname, not a Banco do Brasil domain |

## 6. URL / Attachment Analysis

### URLs

| # | Defanged URL | Domain age / registrar (if checked) | VirusTotal | urlscan.io (lookup only, nothing submitted) | Notes |
|---|---|---|---|---|---|
| 1 | `hxxps://palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net/` (found inside the PDF) | N/A — subdomain of Microsoft's shared `web[.]core[.]windows[.]net` (urlscan WHOIS: no match for the registered part) | Not checked (VirusTotal's web UI returned no readable content without JavaScript when tried in PHISH-002, so it was not used) | Hostname page: "Not observed on urlscan.io"; no IPs or verdicts shown | Azure Blob Storage static website with a keyboard-mash name. Content **not checked** (not visited); the sample is from 2023 and the site may no longer exist. |

### Attachments

| File name | Declared type (Content-Type) | Size | SHA256 | VirusTotal (hash search) | Notes |
|---|---|---|---|---|---|
| `PjGtQwv5upMwU4.pdf` | `application/pdf` (Base64) | 97,635 bytes | `a105d045c9bce351e09456f13230163acbde1a97d425db13adf4fdf817ce6c14` | Not checked | See static analysis below. |

**Static inspection of the PDF (bytes read as text, never rendered by a PDF reader):**

- Header `%PDF-1.4`, 20 objects, **1 page** (A4, 595 × 842 pt). Real file type matches the extension.
- Metadata: `Creator: IronPdf`, `Producer: IronPdf v2022.11.10299` (an HTML-to-PDF library), `CreationDate: 2023-07-18 13:00:05 UTC` — **48 minutes before the email was sent**, i.e. generated on the fly for this campaign.
- Page content = one 520 × 735 RGB image (the whole lure is a picture, so there is little real text for content filters to read) + a **Link annotation** whose action is `/S /URI` → the Azure URL above.
- **No** `/JavaScript`, `/JS`, `/OpenAction`, `/AA` (automatic actions), `/Launch` or `/EmbeddedFile` objects. An empty `/AcroForm` (no fields) is present. (A naive keyword count shows "/AA" 3 times, but these are only inside the font name `AAAAAA+TimesNewRomanPSMT`.)
- Conclusion: the PDF does not exploit the reader or run code by itself; it is a **"click-through" lure** whose job is to move the victim from the mailbox to an attacker-controlled web page. That page is where any malware download or data theft would happen, and it was not analysed.

### Related samples in the same dataset (campaign pivot)

Found by searching samples sample-11100 to sample-12864 for PDFs with the same structure (IronPdf, single image page, one URI to `*.z13[.]web[.]core[.]windows[.]net`). All were submitted to Gmail via ESMTPSA from clients with generic `*.domain` HELO names (`usa4.domain`, `u3.domain`, `u2.domain`, `az3.domain`, `a2.domain`, `a3.domain`) and carry 32-hex Message-IDs. (Ownership of the other originating IPs was not checked.)

| Sample | Date (UTC) | Display name / lure | Sender (defanged) | PDF SHA256 | URI in PDF (defanged) |
|---|---|---|---|---|---|
| sample-11396 | 2023-07-10 23:28 | "PONTOS DESATIVADOS" / subject "PONTOS lTAUCARD" | dougbegeman3n[@]gmail[.]com | `3715e5b50685f49e21db0a12a0f709489247ac3c657e837d62dfece63d885c0c` | hxxps://srgthdser[.]z13[.]web[.]core[.]windows[.]net/ |
| sample-11440 | 2023-07-14 21:09 | "BB - Restitua seu IRPF" | kamstraswadling95hu[@]gmail[.]com | `d374bce3dc2dd011ded47b54b9dbdcc5cdf7c9df666ba420238fa5b452de8da0` | hxxps://poakosppdasd[.]z13[.]web[.]core[.]windows[.]net/ |
| sample-11451 | 2023-07-14 23:33 | "BB - Restitua seu IRPF" | granvillewarren9j4[@]gmail[.]com | `7d4878c58ead286f563070d6c19c524f81e0b862e6aca9622393b8911e57c222` | hxxps://poakosppdasd[.]z13[.]web[.]core[.]windows[.]net/ |
| **sample-11851** | 2023-07-18 13:48 | "[ BB ] - Restituição de IRPF" | gardnerlina330[@]gmail[.]com | `a105d045c9bce351e09456f13230163acbde1a97d425db13adf4fdf817ce6c14` | hxxps://palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net/ |
| sample-11962 | 2023-07-22 17:06 | "[BB] - IRPF22-…" | sumerbraum251[@]gmail[.]com | `04e4acb835844cab968936e4eb1c75e456cb092bdf6c110cb4384b223432ead9` | hxxps://dubusads[.]z13[.]web[.]core[.]windows[.]net/ |
| sample-11951 | 2023-07-22 19:15 | "[BB] - IRPF22-…" | gangster1986io[@]gmail[.]com | `992e04ab6f8130a6340f34f8ed5125a739807ff25090e403d45dc0759b2465ec` | hxxps://dubusads[.]z13[.]web[.]core[.]windows[.]net/ |

Every PDF has a unique hash, so **hash blocking alone would miss this campaign**; structural traits (IronPdf producer + single URI to `web[.]core[.]windows[.]net`) are the better detection.

## 7. Indicators of Compromise (IOCs)

| Type | Defanged Value | VirusTotal result | urlscan / other result |
|---|---|---|---|
| Sender email | `gardnerlina330[@]gmail[.]com` | N/A | N/A |
| Sender domain | `gmail[.]com` (free-mail, do not block) | N/A | N/A |
| Originating IP | `104[.]46[.]106[.]230` | Not checked | AbuseIPDB: Microsoft (Azure) data center, not reported |
| URL (inside PDF) | `hxxps://palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net/` | Not checked | urlscan: not observed |
| File name | `PjGtQwv5upMwU4.pdf` | N/A | N/A |
| File hash (SHA256) | `a105d045c9bce351e09456f13230163acbde1a97d425db13adf4fdf817ce6c14` | Not checked | N/A |
| Campaign URLs | `srgthdser`, `poakosppdasd`, `dubusads` `[.]z13[.]web[.]core[.]windows[.]net` | Not checked | Not checked |

## 8. Verdict Reasoning

**Verdict:** Malicious

Key evidence:
1. **Impersonation from free-mail:** a "Banco do Brasil tax refund" sent from a random Gmail account, submitted by script from an Azure cloud IP (HELO `az3.domain`).
2. **Weaponised attachment design:** a freshly generated (48 min old) one-page image PDF whose entire clickable area points to a random Azure static-website host — the email body itself contains no URL, which is a deliberate filter-evasion technique.
3. **Campaign evidence:** six samples over 12 days share the same generator, page structure, sending method and hosting pattern, with rotating Gmail senders, Azure hostnames and unique file hashes.

Uncertainty: the final payload behind the Azure URL was not retrieved, so "malware delivery" is inferred from the attachment-based lure pattern, not proven.

## 9. Recommended Actions (SOC response)

| Priority | Action | Details |
|---|---|---|
| Containment | Block sender address / domain | Block the specific Gmail sender(s) listed above (not gmail[.]com). Report the accounts to Google. |
| Containment | Block URL / domain / IP | Block the four `*.z13[.]web[.]core[.]windows[.]net` hostnames listed in this report at proxy/DNS (block the exact hostnames — the parent domain is shared by legitimate Azure customers). Report them to Microsoft for takedown. |
| Containment | Block attachment hash in EDR / email gateway | Add the six PDF SHA256 values; additionally create a gateway rule for PDFs with `Producer` = IronPdf containing a single URI to `web[.]core[.]windows[.]net`, since every lure has a new hash. |
| Eradication | Search and purge | Search for subjects starting `Saldo Liberado-` / `Saldo Disponivel-` / `Saldo Disponível-`, display names containing `IRPF` or `[BB]` from gmail[.]com, and attachments matching the hashes above. |
| Recovery | If any user clicked | Review proxy logs for the Azure hostnames; if a file was downloaded or executed, isolate the host and escalate to IR; if bank data was entered, contact the bank and reset credentials. |
| Recovery | If attachment was opened | Opening the PDF alone did not run code (no JavaScript/auto-actions found), but treat any subsequent click as a potential compromise as above. |
| Awareness | Notify users | Share the "CLIQUE AQUI" PDF image; banks and the tax authority do not send refunds as PDF attachments from Gmail. |

## 10. Lessons Learned & Detection Ideas

- Links hidden **inside attachments** bypass body-URL scanning; gateways should extract and evaluate URIs from PDF link annotations.
- Image-only PDFs with one full-page link are a strong heuristic (little text, one URI, generated by an HTML-to-PDF library minutes before sending).
- Do not trust naive keyword counts in PDF triage: "/AA" matched inside a font name here — always confirm by reading the actual objects.
- Free-mail sender + bank/government display name = high-risk combination worth a dedicated rule.
- Personal takeaway: pivoting on a few static traits (producer string, hosting pattern, HELO style) turned one email into a six-sample campaign view.

## 11. References

- Sample: <https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-11851.eml>
- Related samples: `email/sample-11396.eml`, `email/sample-11440.eml`, `email/sample-11451.eml`, `email/sample-11951.eml`, `email/sample-11962.eml` (same repository)
- AbuseIPDB IP check page (abuseipdb.com/check/<ip>), looked up 2026-12-16 for 104[.]46[.]106[.]230
- urlscan.io domain page (urlscan.io/domain/<host>, lookup only, nothing submitted), 2026-12-16, for palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net
- Not checked: VirusTotal / MalwareBazaar for the hashes, the content of the Azure-hosted pages (intentionally not visited), IP ownership of the related samples' originating IPs, DMARC policy records.
