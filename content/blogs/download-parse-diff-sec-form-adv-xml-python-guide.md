+++
title = "How to Download, Parse, and Diff SEC Form ADV XML Data in Python (Complete IAPD Compilation Guide)"
date = 2026-12-07T10:00:00+06:00
draft = false
description = "Complete engineering guide to downloading, streaming, parsing, and diffing SEC Form ADV Part 1A XML compilation feeds (IA_FIRM_SEC_Feed) in Python with SQLite, including the 60-day registration guard and 500%+ typo filter."
slug = "download-parse-diff-sec-form-adv-xml-python-guide"
tags = ["SEC Form ADV XML", "IAPD compilation report", "IA_FIRM_SEC_Feed", "Python", "SEC bulk data", "FinTech engineering", "RegTech", "Form ADV parser", "ADVDelta"]
categories = ["Programming", "Finance", "Data Engineering"]
keywords = ["download SEC Form ADV XML", "parse SEC Form ADV Python", "IA_FIRM_SEC_Feed_MM_DD_YYYY.xml.gz", "SEC IAPD bulk data download", "SEC Form ADV XML schema", "FirmCrdNb Q5F2C XML", "diff SEC Form ADV filings Python", "track SEC Form ADV changes Python", "IAPD compilation report parser", "SEC Form ADV API alternative", "iterparse SEC XML Python"]
author = "@anidsiam"
series = ["SEC Form ADV Intelligence"]
aliases = ["/sec-form-adv-xml-python", "/parse-iapd-xml-python", "/sec-form-adv-bulk-data-guide"]
ShowToc = true
TocOpen = false
ShowReadingTime = true
ShowShareButtons = true

# SEO and Social Media
[params]
  images = ["/images/site-cover.png"]

# Open Graph / Facebook
[params.social]
  og_title = "How to Download, Parse, and Diff SEC Form ADV XML Data in Python"
  og_description = "Step-by-step Python guide to streaming IA_FIRM_SEC_Feed XML.GZ compilation files from SEC IAPD, storing snapshots in SQLite, and computing clean daily regulatory diffs."
  og_type = "article"
  og_image = "/images/site-cover.png"

# Twitter Card
  twitter_card = "summary_large_image"
  twitter_title = "Download, Parse, and Diff SEC Form ADV XML in Python"
  twitter_description = "Streaming parser + SQLite diff engine for SEC Form ADV Part 1A XML feeds, plus the 5 production edge cases that break naive scripts."
  twitter_image = "/images/site-cover.png"

# Article Specific
[params.article]
  section = "Data Engineering"
  reading_time = true
  word_count = true
  toc = true
  related = true

# Schema.org
[params.schema]
  type = "Article"
  headline = "How to Download, Parse, and Diff SEC Form ADV XML Data in Python (Complete IAPD Compilation Guide)"
  datePublished = "2026-12-07"
  dateModified = "2026-12-07"
  articleSection = "SEC Form ADV Intelligence"
  wordCount = "2420"
+++

If you are building a RegTech tool, running quant or M&A research on US investment advisers, or trying to avoid paying $10,000+ per year for an enterprise RIA database, you eventually end up looking at the raw **SEC Form ADV bulk XML feeds**.

The good news is that the U.S. Securities and Exchange Commission (SEC) and FINRA publish a clean, official daily bulk XML file covering every federally Registered Investment Adviser (RIA) and Exempt Reporting Adviser (ERA) in the United States. As of December 2026, that single daily compilation file covers **24,171 active SEC-filing firms** (17,288 RIAs and 6,883 ERAs).

The bad news is that most tutorials online either show broken tag names, try to load hundreds of megabytes of XML into RAM with a DOM parser, or completely ignore the real-world data edge cases that turn naive diff scripts into noisy garbage.

While building [ADVDelta](https://advdelta.com), a deterministic daily SEC Form ADV change-intelligence engine, I ran directly into every one of these edge cases. In this guide, I will walk you through the exact official SEC IAPD compilation feed structure, a memory-safe streaming Python parser, a SQLite snapshot diffing pattern, and the **five production accuracy guards** you need if you want reliable daily triggers.

## Where Official SEC Form ADV Bulk Data Lives

The SEC and FINRA publish daily compilation reports through the **Investment Adviser Public Disclosure (IAPD)** reporting host at `reports.adviserinfo.sec.gov`.

There are three primary compilation feed families:

| Feed Prefix | What It Contains | Typical Use Case |
| :--- | :--- | :--- |
| **`IA_FIRM_SEC_Feed_MM_DD_YYYY.xml.gz`** | All SEC-registered RIAs ($100M+ / federal) and Exempt Reporting Advisers (ERAs) | Institutional research, compliance monitoring, M&A deal sourcing, WealthTech |
| **`IA_FIRM_STATE_Feed_MM_DD_YYYY.xml.gz`** | State-registered investment advisers (includes Part 1B state questions) | Local retail/state compliance tracking |
| **`IAR_Feed_MM_DD_YYYY.xml.gz`** | Individual Investment Adviser Representatives (IARs) | Individual advisor movement and recruiting |

For federal firm monitoring, the exact URL pattern for the SEC firm feed is:

```text
https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_FIRM_SEC_Feed_MM_DD_YYYY.xml.gz
```

Important practical details before you write your downloader:

1. **Always include a descriptive `User-Agent` header** (with your app name and contact email) when making automated requests to SEC hosts. Default `python-urllib` or `requests` user agents frequently get throttled or blocked.
2. **Expect ~70 MB to 90 MB compressed**, expanding to several hundred megabytes of raw XML. Never parse it with `xml.dom.minidom` or load the full uncompressed XML string into memory.
3. **Never call SEC servers live inside user-facing page requests.** Download once daily on a scheduled job (for example, `07:15 UTC`), validate the snapshot, store it in your own database, and serve reads locally.

## Understanding the Real SEC IAPD XML Schema

A huge trap in older StackOverflow answers is guessing tag names like `<CRDNum>` or `<AUMTotal>`. In the real `IA_FIRM_SEC_Feed` schema, almost all core fields live as **XML attributes** on compact element names derived directly from Form ADV Part 1A question codes.

Here is the core structure inside each `<Firm>` node:

```xml
<Firm>
  <Info SECRgnCD="NYRO" FirmCrdNb="123456" SECNb="801-99999"
        BusNm="Example Capital Advisors LLC"
        LegalNm="Example Capital Advisors LLC" />
  <MainAddr Strt1="100 Park Ave" City="NEW YORK" State="NY" Cntry="United States" PostlCd="10017" />
  <MailingAddr Strt1="PO Box 100" City="NEW YORK" State="NY" Cntry="United States" PostlCd="10017" />
  <Rgstn FirmType="Registered" St="APPROVED" Dt="2026-11-18" />
  <FormInfo>
    <Part1A>
      <Item1 WebAddrs="..." />
      <Item5A TtlEmp="24" />
      <Item5F Q5F1="Y" Q5F2A="185000000" Q5F2B="15000000" Q5F2C="200000000" Q5F2D="140" />
      <Item7B Q7B="Y" />
      <Item11 Q11="N" />
    </Part1A>
  </FormInfo>
</Firm>
```

The key fields you should map first:

* **`Info/@FirmCrdNb` (CRD Number):** The permanent primary key. Firm names change after rebrands and mergers, so **always key your database by CRD number**, never by firm name. Every CRD maps cleanly to the public SEC record at `https://adviserinfo.sec.gov/firm/summary/{CRD}`.
* **`Rgstn/@FirmType` and `Rgstn/@St`:** Tells you whether the firm is a Registered Investment Adviser (`Registered`) or Exempt Reporting Adviser (`ERA`), plus exact status codes like `APPROVED` or `APPROVED-120` (SEC Rule 203A-2(c) 120-day transitional registration).
* **`Rgstn/@Dt`:** The official registration effective date. This attribute is critical for separating genuinely new launches from returning historical firms.
* **`MainAddr` and `MailingAddr`:** Principal office city, state, and country. Always fall back to `MailingAddr` if `MainAddr` is missing or empty.
* **`Item5F/@Q5F2C`:** Total **Regulatory Assets Under Management (RAUM)** in US dollars (combining discretionary `Q5F2A` and non-discretionary `Q5F2B` assets).
* **`Item5A/@TtlEmp`:** Total employee headcount reported in Item 5.A.
* **`Item7B/@Q7B`:** Whether the firm advises private funds.
* **`Item11/@Q11`:** Top-level disciplinary disclosure indicator (Item 11).

Note that the SEC also publishes the official `.xsd` schema file alongside the compilation reports on `adviserinfo.sec.gov`. Always inspect the latest XSD if you expand into Schedule D private fund sub-nodes.

## Step 1: Stream-Parse `IA_FIRM_SEC_Feed` Directly From `.xml.gz` in Python

Using Python's built-in `gzip` and `xml.etree.ElementTree.iterparse`, you can stream directly through the compressed `.xml.gz` file without ever writing a giant uncompressed XML file to disk, keeping RAM usage flat under ~50 MB:

```python
import gzip
import sqlite3
import urllib.request
import xml.etree.ElementTree as ET
from datetime import datetime, timezone
from pathlib import Path


def download_sec_feed(date_mm_dd_yyyy: str, dest_path: Path) -> Path:
    """Download an official daily SEC IAPD compilation feed."""
    url = (
        "https://reports.adviserinfo.sec.gov/reports/CompilationReports/"
        f"IA_FIRM_SEC_Feed_{date_mm_dd_yyyy}.xml.gz"
    )
    req = urllib.request.Request(
        url,
        headers={
            "User-Agent": "YourResearchApp/1.0 (contact@yourdomain.com)",
            "Accept-Encoding": "gzip",
        },
    )
    with urllib.request.urlopen(req, timeout=60) as resp, open(dest_path, "wb") as f:
        while chunk := resp.read(1024 * 256):
            f.write(chunk)
    return dest_path


def parse_int(val: str | None) -> int | None:
    if not val:
        return None
    try:
        return int(float(val.strip()))
    except ValueError:
        return None


def iter_sec_firms(gz_path: Path):
    """Yield normalized firm dictionaries using constant memory."""
    with gzip.open(gz_path, "rb") as stream:
        context = ET.iterparse(stream, events=("end",))
        for _, elem in context:
            # Handle optional XML namespaces safely by checking tag suffix
            if not elem.tag.endswith("Firm"):
                continue

            info = elem.find(".//Info")
            if info is None:
                elem.clear()
                continue

            crd = info.attrib.get("FirmCrdNb")
            if not crd:
                elem.clear()
                continue

            rgstn = elem.find(".//Rgstn")
            main_addr = elem.find(".//MainAddr")
            mail_addr = elem.find(".//MailingAddr")
            addr = main_addr if (main_addr is not None and main_addr.attrib.get("City")) else mail_addr

            item5a = elem.find(".//Item5A")
            item5f = elem.find(".//Item5F")
            item7b = elem.find(".//Item7B")
            item11 = elem.find(".//Item11")

            yield {
                "crd": crd.strip(),
                "bus_name": (info.attrib.get("BusNm") or info.attrib.get("LegalNm") or "").strip(),
                "legal_name": (info.attrib.get("LegalNm") or "").strip(),
                "firm_type": rgstn.attrib.get("FirmType", "") if rgstn is not None else "",
                "status": rgstn.attrib.get("St", "") if rgstn is not None else "",
                "reg_date": rgstn.attrib.get("Dt", "") if rgstn is not None else "",
                "city": addr.attrib.get("City", "").strip() if addr is not None else "",
                "state": addr.attrib.get("State", "").strip() if addr is not None else "",
                "country": addr.attrib.get("Cntry", "").strip() if addr is not None else "",
                "employees": parse_int(item5a.attrib.get("TtlEmp")) if item5a is not None else None,
                "raum": parse_int(item5f.attrib.get("Q5F2C")) if item5f is not None else None,
                "private_funds": (item7b.attrib.get("Q7B") == "Y") if item7b is not None else False,
                "has_item11": (item11.attrib.get("Q11") == "Y") if item11 is not None else False,
            }

            # Free parsed XML node immediately to keep RAM low
            elem.clear()
```

Notice the `elem.clear()` call at the end of every `<Firm>` iteration. Without it, `ElementTree` retains every parsed node in memory and RAM climbs rapidly.

## Step 2: Store Daily Snapshots in SQLite and Compute Deterministic Diffs

A static CSV of today's 24,000 firms is rarely actionable by itself. The real signal lives in the **delta between Snapshot `T-1` and Snapshot `T`**.

SQLite is ideal for this workload: 24,171 rows per snapshot take only a few megabytes, queries run in milliseconds, and you have zero external database server overhead.

Here is a clean, deterministic diff routine comparing `prev_firms` (a dict keyed by `crd`) against `curr_firms`:

```python
from datetime import date


def days_since(iso_date_str: str, sync_date: date) -> int | None:
    if not iso_date_str:
        return None
    try:
        dt = date.fromisoformat(iso_date_str[:10])
        return (sync_date - dt).days
    except ValueError:
        return None


def compute_adv_diffs(prev_firms: dict, curr_firms: dict, sync_date: date) -> list[dict]:
    """Compute clean, guarded Form ADV filing diffs between two daily snapshots."""
    # Guard 1: Abort if current feed looks truncated or corrupted
    if len(curr_firms) < 18000:
        raise RuntimeError(f"Aborted diff: unexpected firm count ({len(curr_firms)})")

    events = []

    # 1. New appearances (New Registrations vs Reinstated Historical Firms)
    for crd, firm in curr_firms.items():
        if crd not in prev_firms:
            age_days = days_since(firm["reg_date"], sync_date)
            # Guard 2: 60-Day Registration Date Guard
            if age_days is not None and 0 <= age_days <= 60:
                label = "APPROVED-120" if firm["status"] == "APPROVED-120" else "NEW_FIRM"
            else:
                label = "REINSTATED"
            events.append({"crd": crd, "type": label, "firm": firm["bus_name"], "detail": firm["status"]})

    # 2. Disappearances (Form ADV-W Withdrawals / Mergers / Revocations)
    for crd, old_firm in prev_firms.items():
        if crd not in curr_firms:
            events.append({"crd": crd, "type": "TERMINATED", "firm": old_firm["bus_name"], "detail": "Exited active SEC feed"})

    # 3. Changes on Existing Firms
    for crd, curr in curr_firms.items():
        prev = prev_firms.get(crd)
        if not prev:
            continue

        old_raum, new_raum = prev["raum"], curr["raum"]
        if old_raum and new_raum and old_raum > 0 and new_raum > old_raum:
            pct_jump = ((new_raum - old_raum) / old_raum) * 100.0

            # Guard 3: 500%+ Filing-Typo Guard
            if pct_jump >= 500.0:
                events.append({
                    "crd": crd,
                    "type": "POSSIBLE_TYPO",
                    "firm": curr["bus_name"],
                    "detail": f"RAUM jumped {pct_jump:.1f}% ({old_raum:,} -> {new_raum:,})",
                })
            else:
                if old_raum < 1_000_000_000 <= new_raum:
                    events.append({"crd": crd, "type": "1B_MILESTONE", "firm": curr["bus_name"], "detail": f"{old_raum:,} -> {new_raum:,}"})
                elif old_raum < 100_000_000 <= new_raum:
                    events.append({"crd": crd, "type": "100M_THRESHOLD", "firm": curr["bus_name"], "detail": f"{old_raum:,} -> {new_raum:,}"})

        # HQ City/State Relocation
        if prev["city"] and curr["city"] and (prev["city"], prev["state"]) != (curr["city"], curr["state"]):
            events.append({
                "crd": crd,
                "type": "HQ_MOVE",
                "firm": curr["bus_name"],
                "detail": f"{prev['city']}, {prev['state']} -> {curr['city']}, {curr['state']}",
            })

        # New Item 11 Disciplinary Flag
        if not prev["has_item11"] and curr["has_item11"]:
            events.append({"crd": crd, "type": "ITEM_11_DISCLOSURE", "firm": curr["bus_name"], "detail": "Item 11 changed N -> Y"})

    return events
```

## The 5 Production Edge Cases That Break Naive Form ADV Pipelines

Writing the first version of the parser takes an afternoon. Keeping it clean over months of real SEC filings is where hidden traps show up. Here are the five biggest ones we built explicit guards for on [ADVDelta's methodology page](https://advdelta.com/methodology):

### 1. The "Ghost New RIA" Trap (60-Day Registration Guard)

If you define a "new RIA" purely as `crd in today and crd not in yesterday`, your feed will constantly mislabel 15-year-old firms as brand-new launches. Firms occasionally drop out of an SEC compilation feed briefly during administrative transitions or filing holds and reappear days later.

**The fix:** Always check `Rgstn/@Dt`. Only label a newly appearing CRD as `NEW_FIRM` or `APPROVED-120` when its registration date is within **60 days** of the sync date. Everything older belongs in a separate `REINSTATED` bucket.

### 2. The 500%+ Filing-Typo Trap

Form ADV Part 1A asks for Item 5.F RAUM in full dollars (not thousands). Every month, real compliance filers accidentally type three extra zeros, turning a $40 million RIA into a $40 billion giant overnight until they file an amendment a week later.

**The fix:** Flag any single-filing RAUM increase of **500% or more** (`is_possible_typo = 1`) and suppress it from your `$100M` and `$1B` milestone tables by default until reviewed.

### 3. Initial RAUM Disclosure vs Real Threshold Crossing

A newly registered `APPROVED-120` firm often starts with `$0` or unreported Item 5.F RAUM on day one, then reports `$150M` three months later once client accounts transition. That is an **initial RAUM disclosure**, not an existing $80M firm scaling past $100M.

**The fix:** Require a prior **non-zero** Item 5.F RAUM below `$100M` or `$1B` before triggering a `$100M` or `$1B` milestone crossing, and track `0/NULL -> $100M+` separately.

### 4. Delayed or Partial SEC Compilation Files

Occasionally, the daily `IA_FIRM_SEC_Feed` file is delayed past the usual morning publish window or returns a 404 for the current calendar date (such as federal holidays or processing delays). If your cron script overwrites your active table with an empty download, your diff engine will falsely fire 24,000 `TERMINATED` alerts.

**The fix:** Validate the HTTP response, XML structure, and minimum expected firm count before committing any new snapshot. If validation fails, serve the last verified snapshot cleanly and log the exact last verified sync date.

### 5. Misinterpreting Item 5.F RAUM as Organic Growth

Never build dashboards or client reports claiming a firm "grew 80% organically" just because `Q5F2C` jumped. Under SEC instructions, **Regulatory Assets Under Management (RAUM)** is calculated on a gross basis without deducting indebtedness or leverage. A big jump can come from an acquisition, an onboarded advisor team, a single institutional mandate, market appreciation, or a reclassification between discretionary and non-discretionary accounts.

## Build vs Buy: When to Write Your Own Pipeline vs Use ADVDelta

Building your own SEC Form ADV XML parser is a great project if you are embedding Form ADV attributes directly inside a custom internal data warehouse, combining them with proprietary private datasets, or training machine learning pipelines.

However, if your real goal is simply to **monitor SEC Form ADV changes reliably every morning** without spending 20 to 40 hours writing XML parsers, managing cron servers, debugging holiday file delays, filtering filing typos, and building CSV export tools, doing the math is simple.

Even at a modest $50/hour engineering rate, building and maintaining your own pipeline costs **$1,500+ in developer time** in year one.

That is why [ADVDelta](https://advdelta.com) runs this exact deterministic pipeline every morning at **07:15 UTC** across all **24,171 SEC firms** (17,288 RIAs + 6,883 ERAs), with:

* All 12 deterministic filing triggers plus the 60-day registration guard and 500%+ typo filter
* Free public tools to inspect [Form ADV Changes This Week](https://advdelta.com/moves) and run any [CRD Number Lookup](https://advdelta.com/lookup) with direct `adviserinfo.sec.gov` links
* Full multi-snapshot filing history, up to 10 custom city/state radar rules, and unlimited 1-click research CSV exports (up to 5,000 rows) for **$199 one-time for a full year** (or **$39/month**) on the [ADVDelta Pricing page](https://advdelta.com/pricing), backed by a 14-day unconditional refund guarantee.

## Frequently Asked Questions

### How often does the SEC update `IA_FIRM_SEC_Feed`?

The SEC publishes updated IAPD compilation XML feeds daily (typically excluding federal holidays and occasional processing delays). Syncing once per morning around 07:15 UTC captures the latest published compilation reliably.

### Does the SEC offer an official REST API for Form ADV filings?

No. Unlike SEC EDGAR JSON company facts for public equities (10-K/10-Q), investment adviser Form ADV data lives on FINRA's IAPD infrastructure (`adviserinfo.sec.gov`). While the IAPD frontend uses an undocumented internal search endpoint, the official supported bulk access method is the daily XML compilation feed at `reports.adviserinfo.sec.gov`.

### How do I link a parsed XML row back to the official SEC filing page?

Take the `FirmCrdNb` attribute from the `<Info>` element and construct `https://adviserinfo.sec.gov/firm/summary/{CRD}`. That URL is permanent and stays attached to the legal entity even if the firm changes its trade name.

---

## Related Reading

* [RIA Database Pricing and Alternatives in 2026: Free SEC IAPD vs Enterprise Platforms vs Daily Form ADV Diffs](/blogs/ria-database-pricing-alternatives-sec-form-adv-2026/)
* [How to Track Newly Registered RIAs and SEC Form ADV Changes: APPROVED-120, Form ADV-W, and Item 5.F RAUM Signals](/blogs/track-sec-form-adv-changes-new-rias-approved-120-adv-w-raum/)
* [How to Secure Your VPS or Cloud VM in 2026: Why Tailscale + Cloudflare Tunnel Is the New Standard](/blogs/secure-vps-tailscale-cloudflare-tunnel-2026/)
