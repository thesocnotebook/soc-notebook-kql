# The SOC Notebook — Free KQL Hunts

**Weekly threat hunts for SOC analysts. Plain English, paste-ready KQL.**

Ten starter hunts for Microsoft Sentinel, free to use at work. Each one is a
single `.kql` file: a short explanation at the top, then a query you can paste
straight into Sentinel and run. No vendor spin, no news dump — just what a
working SOC analyst would check on shift.

These hunts come from **[The SOC Notebook](https://thesocnotebook.beehiiv.com)**,
a free weekly newsletter: the 3–5 threats that matter right now, what they mean
in plain English, what to hunt for in your own logs, and Microsoft Sentinel
queries you can paste and run. Written by a working SOC analyst, for working
SOC analysts.

**[Subscribe free](https://thesocnotebook.beehiiv.com)** — one email a week,
unsubscribe anytime.

## The 10 hunts

### Identity

| Hunt | What it finds |
|---|---|
| [01 — Impossible travel](hunts/01-identity-impossible-travel.kql) | Successful sign-ins from two countries too close together in time — a classic sign of a stolen session cookie or replayed token. |
| [02 — Device-code phishing](hunts/02-identity-device-code-phishing.kql) | Device-code sign-ins, the flow attackers abuse to plant rogue devices in Microsoft 365 tenants. Rare in most tenants, so hits stand out. |
| [03 — Password spray](hunts/03-identity-password-spray.kql) | One source IP failing sign-ins against many different users — spraying, not brute force — and whether any attempt succeeded. |

### Email

| Hunt | What it finds |
|---|---|
| [04 — BEC mailbox rules](hunts/04-email-bec-mailbox-rules.kql) | New or changed inbox rules that forward, redirect, delete or hide mail — the rule an attacker leaves behind after a mailbox compromise. |
| [05 — Malicious URL clicks](hunts/05-email-malicious-url-clicks.kql) | Phishing or malware mail that was delivered *and clicked* — the short list of people who need a call first. |

### Endpoint

| Hunt | What it finds |
|---|---|
| [06 — Shadow copy deletion](hunts/06-endpoint-shadow-copy-deletion.kql) | `vssadmin`, `wbadmin` and friends deleting backups and recovery options — ransomware staging, usually minutes before encryption. |
| [07 — LSASS credential dumping signs](hunts/07-endpoint-lsass-credential-dumping.kql) | Command lines associated with dumping credentials from LSASS memory (Mimikatz, comsvcs MiniDump, ProcDump against LSASS). |
| [08 — Suspicious PowerShell](hunts/08-endpoint-suspicious-powershell.kql) | PowerShell launches scoring two or more obfuscation/download indicators — encoded commands, hidden windows, download cradles. |

### Network and DNS

| Hunt | What it finds |
|---|---|
| [09 — Newly seen domains](hunts/09-network-newly-seen-domains.kql) | Domains queried in the last 24 hours that your estate has not asked for in the previous two weeks. |
| [10 — DNS tunnelling volume](hunts/10-network-dns-tunnelling-volume.kql) | One client asking one domain for huge numbers of long, unique subdomains — data leaving (or C2 arriving) over DNS. |

## How to use

1. Open **Microsoft Sentinel → Logs** (or the Defender advanced hunting blade —
   the endpoint and email tables are shared).
2. Paste the whole file in. The explanation at the top is comments, so it runs
   as-is.
3. Adjust the time range: every query defaults to `ago(7d)` unless the header
   says otherwise. Widen it for a retro-hunt, narrow it for a quick check.
4. Read the tuning notes in each file header before treating a hit as a
   verdict. These are hunts, not alerts — travel, VPNs, admins and legitimate
   software will explain some of what you find. The point is a short review
   list, not noise.

Tables used are standard Sentinel/Defender tables: `SigninLogs`,
`EmailEvents`, `UrlClickEvents`, `OfficeActivity`, `DeviceProcessEvents` and
`DnsEvents`. If a table returns nothing, check it is actually being ingested
before concluding you are clean — each header says what the hunt needs.

## A note on indicators

Indicators in The SOC Notebook are defanged — replace `[.]` with `.` and
`hxxp` with `http` before searching or running a query. The hunts in this repo
are behavioural and contain no live indicators; where a query has a list to
fill in, it is clearly marked as a placeholder to replace with your own values.

## Licence

MIT — see [LICENSE](LICENSE). Use these queries at work, adapt them, build
detections from them. That generosity is the point. Attribution appreciated
but not required.

## Feedback

If a query doesn't run in your tenant, or needs tuning to be useful, reply to
the newsletter and tell me — fixing those makes the hunts better for everyone.
And tell me what you run: Sentinel, Defender, something else? It shapes which
hunts get prioritised.

---

*The SOC Notebook is written independently by a working SOC analyst and covers
publicly reported threats only.*
