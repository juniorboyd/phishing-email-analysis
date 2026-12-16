# Phishing Email Analysis

🇹🇭 [ภาษาไทย](README.md)

Hands-on analysis of **3 real-world phishing emails** taken from the public research dataset [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot) (real phishing samples collected via honeypots). Each email is investigated the way a Tier 1 SOC analyst would triage a user-reported phish: headers, authentication, body, links, attachments, IOCs, verdict and response actions.

> Analysis performed with AI assistance (Claude), reviewed by the repository owner.

> All samples were handled **safely**: parsed only as text with Python's `email` module (never opened in an email client), no links were clicked or visited, attachments were never opened or rendered (only decoded to bytes, hashed and inspected statically), nothing was submitted to any scanning service, and every indicator in these reports is **defanged** (e.g. `hxxps://evil[.]com`). No `.eml` files or attachments are stored in this repository.

## Tools

| Tool | Used for |
|---|---|
| Python 3 `email` module | Parsing headers, walking MIME parts, decoding Base64 / Quoted-Printable / encoded-word headers |
| Python `hashlib` | SHA256 of each `.eml` file and each decoded attachment (no attachment was ever opened) |
| Python (`re`, `zlib`, `html.parser`) | Extracting links (displayed text vs real `href`), and statically reading PDF objects (link annotations, JavaScript/auto-action keywords, metadata) |
| [AbuseIPDB](https://www.abuseipdb.com/) | Reputation / ownership of originating and relay IPs (lookup only) |
| [urlscan.io](https://urlscan.io/) domain pages | Existing knowledge about link domains: age, hosting, WHOIS (lookup only — **no URL was submitted for scanning**) |

VirusTotal was **not** used: its web interface returned no readable content without JavaScript in this environment, so every VirusTotal field in the reports is marked "Not checked". DNS lookups of DMARC policies were also not available and are marked "Not checked".

## Methodology

1. **Collect safely** – Fetch candidate `.eml` files from the dataset, survey them (date, sender, subject, attachments) with a script, pick one per theme, compute its SHA256, and parse it only as text.
2. **Header analysis** – Compare From / Return-Path / Reply-To / Sender, trace the `Received` chain bottom-up to the originating IP, read `Authentication-Results` / `Received-SPF` / `DKIM-Signature` (SPF, DKIM, DMARC) and check the Message-ID domain.
3. **Content analysis** – Identify the social-engineering pretext, decode encoded body parts, compare link text with the real `href`, and inspect attachments statically (hash, true file type, internal structure) without opening them.
4. **IOC enrichment** – Look up IPs on AbuseIPDB and link domains on urlscan.io domain pages; record only what each lookup actually showed, otherwise mark "Not checked".
5. **Verdict & response** – Classify (Malicious / Suspicious / Benign), map to MITRE ATT&CK, and write SOC containment actions plus detection ideas.

## Case Summary

| ID | Theme | Verdict | Key indicator |
|---|---|---|---|
| [PHISH-001](PHISH-001.md) | Credential phishing – fake "easybank" 2FA security check (`email/sample-12840.eml`) | Malicious | Bank display name sent from an ISP mailbox at `melita[.]com` (SPF/DKIM/DMARC pass); button links to shortener `hxxps://eshort[.]net/KiWQa` |
| [PHISH-002](PHISH-002.md) | Brand impersonation – fake Ledger "urgent firmware update" via the Alchemer survey platform (`email/sample-12793.eml`) | Malicious | "Ledger" from `noreply[@]alchemer[.]com`; "Update Now" → ~2-month-old domain `nanosplus[.]at`; all footer links are `#` |
| [PHISH-003](PHISH-003.md) | Malicious PDF attachment – Banco do Brasil tax-refund lure (malware delivery suspected, payload not retrieved) (`email/sample-11851.eml`) | Malicious | Image-only IronPdf PDF (SHA256 `a105d045…6c14`) linking to `palspdsadpldpds[.]z13[.]web[.]core[.]windows[.]net`; 5 related samples found |

Report template: [TEMPLATE.md](TEMPLATE.md) · Step-by-step guide (Thai): [GUIDE-TH.md](GUIDE-TH.md)

## Skills Demonstrated

- Email header forensics (Received chain, originating IP, sender spoofing indicators)
- Email authentication: SPF, DKIM, DMARC interpretation
- Social-engineering and brand-impersonation recognition
- Safe handling of malicious samples (text-only viewing, hashing, defanging)
- Decoding Base64 / Quoted-Printable content and extracting links with Python
- Static PDF triage (link annotations, JavaScript / auto-action checks, metadata) without opening the file
- Threat-intelligence enrichment with AbuseIPDB and urlscan.io lookups, and campaign pivoting across related samples
- IOC extraction and documentation
- MITRE ATT&CK mapping (T1566.001 / T1566.002 / T1656 / T1204.001)
- Writing incident-style reports with containment and detection recommendations

## Disclaimer

Samples belong to the [phishing_pot](https://github.com/rf-peixoto/phishing_pot) project and are used for educational, defensive purposes only. Personal data (recipient addresses, names) is redacted in all reports.
