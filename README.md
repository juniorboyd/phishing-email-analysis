# Phishing Email Analysis

Hands-on analysis of **3 real-world phishing emails** taken from the public research dataset [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot) (real phishing samples collected via honeypots). Each email is investigated the way a Tier 1 SOC analyst would triage a user-reported phish: headers, authentication, body, links, attachments, IOCs, verdict and response actions.

> All samples were handled **safely**: opened only as plain text in a text editor (never in an email client), no links were clicked, no attachments were opened, and every indicator in these reports is **defanged** (e.g. `hxxps://evil[.]com`).

## Tools (all free, browser-based)

| Tool | Used for |
|---|---|
| VS Code / Notepad++ | Reading the raw `.eml` file as plain text |
| [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx) | Parsing headers, relay hops, SPF/DKIM/DMARC |
| [VirusTotal](https://www.virustotal.com/) | Reputation of URLs, domains, IPs and file hashes |
| [urlscan.io](https://urlscan.io/) | Safe remote scan of URLs (submitted as **Unlisted/Private**) |
| [CyberChef](https://gchq.github.io/CyberChef/) | Decoding Base64 / Quoted-Printable, extracting and defanging URLs, hashing |
| PowerShell `Get-FileHash` | SHA256 of samples and attachments without opening them |

## Methodology

1. **Collect safely** – Download one `.eml` at a time ("Download raw file"), compute its SHA256, open it only in a text editor.
2. **Header analysis** – Compare From / Return-Path / Reply-To, trace the `Received` chain to the originating IP, read `Authentication-Results` (SPF, DKIM, DMARC) and check Message-ID.
3. **Content analysis** – Identify the social-engineering pretext, decode encoded body parts with CyberChef, compare link text with the real `href`, and inspect attachments by hash only.
4. **IOC enrichment** – Check URLs, domains, IPs and hashes on VirusTotal and urlscan.io; record results with defanged values.
5. **Verdict & response** – Classify (Malicious / Suspicious / Benign), map to MITRE ATT&CK, and write SOC containment actions plus detection ideas.

## Case Summary

| ID | Theme | Verdict | Key indicator |
|---|---|---|---|
| [PHISH-001](PHISH-001.md) | Credential phishing | `<fill in>` | `<fill in>` |
| [PHISH-002](PHISH-002.md) | Brand impersonation | `<fill in>` | `<fill in>` |
| [PHISH-003](PHISH-003.md) | Malware delivery | `<fill in>` | `<fill in>` |

Report template: [TEMPLATE.md](TEMPLATE.md) · Step-by-step guide (Thai): [GUIDE-TH.md](GUIDE-TH.md)

## Skills Demonstrated

- Email header forensics (Received chain, originating IP, sender spoofing indicators)
- Email authentication: SPF, DKIM, DMARC interpretation
- Social-engineering and brand-impersonation recognition
- Safe handling of malicious samples (text-only viewing, hashing, defanging)
- Decoding Base64 / Quoted-Printable content with CyberChef
- Threat-intelligence enrichment with VirusTotal and urlscan.io
- IOC extraction and documentation
- MITRE ATT&CK mapping (T1566.001 / T1566.002)
- Writing incident-style reports with containment and detection recommendations

## Disclaimer

Samples belong to the [phishing_pot](https://github.com/rf-peixoto/phishing_pot) project and are used for educational, defensive purposes only. Personal data (recipient addresses, names) is redacted in all reports.
