+++
title = "How to Track Newly Registered RIAs and SEC Form ADV Changes: APPROVED-120, Form ADV-W, and Item 5.F RAUM Signals"
date = 2026-12-07T11:00:00+06:00
draft = false
description = "Practical 2026 playbook for tracking newly registered RIAs, APPROVED-120 filings (Rule 203A-2(c)), Form ADV-W withdrawals, $100M/$1B Item 5.F RAUM crossings, HQ relocations, and Item 11 disclosures."
slug = "track-sec-form-adv-changes-new-rias-approved-120-adv-w-raum"
tags = ["APPROVED-120", "Form ADV-W", "Item 5.F RAUM", "new RIAs", "SEC Form ADV", "RIA compliance", "RIA M&A", "Rule 203A-2(c)", "ADVDelta"]
categories = ["Finance", "Compliance", "Data Intelligence"]
keywords = ["how to track newly registered RIAs", "SEC APPROVED-120 registration", "Rule 203A-2(c) 120 day rule Form ADV", "Form ADV-W withdrawal list", "SEC Form ADV Item 5.F RAUM explained", "track RIAs crossing 100 million AUM", "track RIAs crossing 1 billion AUM", "RIA M&A deal sourcing Form ADV", "SEC Form ADV Item 11 disciplinary disclosure", "Exempt Reporting Adviser ERA Form ADV", "monitor SEC Form ADV changes weekly"]
author = "@anidsiam"
series = ["SEC Form ADV Intelligence"]
aliases = ["/track-new-rias-form-adv", "/sec-approved-120-form-adv-w-guide", "/item-5f-raum-signals"]
ShowToc = true
TocOpen = false
ShowReadingTime = true
ShowShareButtons = true

# SEO and Social Media
[params]
  images = ["/images/site-cover.png"]

# Open Graph / Facebook
[params.social]
  og_title = "How to Track Newly Registered RIAs and SEC Form ADV Changes: APPROVED-120, Form ADV-W, and Item 5.F RAUM Signals"
  og_description = "Learn how compliance teams, M&A analysts, attorneys, and WealthTech builders monitor APPROVED-120 registrations, Form ADV-W exits, $100M/$1B RAUM milestones, and Item 11 flags."
  og_type = "article"
  og_image = "/images/site-cover.png"

# Twitter Card
  twitter_card = "summary_large_image"
  twitter_title = "Track Newly Registered RIAs & SEC Form ADV Signals"
  twitter_description = "A practitioner guide to APPROVED-120 launches, Form ADV-W withdrawals, $100M/$1B Item 5.F RAUM shifts, and Item 11 disclosures across 24,000+ SEC firms."
  twitter_image = "/images/site-cover.png"

# Article Specific
[params.article]
  section = "Compliance"
  reading_time = true
  word_count = true
  toc = true
  related = true

# Schema.org
[params.schema]
  type = "Article"
  headline = "How to Track Newly Registered RIAs and SEC Form ADV Changes: APPROVED-120, Form ADV-W, and Item 5.F RAUM Signals"
  datePublished = "2026-12-07"
  dateModified = "2026-12-07"
  articleSection = "SEC Form ADV Intelligence"
  wordCount = "2010"
+++

Every week across the United States, dozens of significant structural events happen inside the investment advisory industry, and almost all of them leave a public footprint in **SEC Form ADV Part 1A** long before a press release ever hits industry news.

As of December 2026, the federal SEC/FINRA Investment Adviser Public Disclosure (IAPD) universe tracks **24,171 active SEC-filing firms**: **17,288 federally Registered Investment Advisers (RIAs)** and **6,883 Exempt Reporting Advisers (ERAs)**.

Whether you are a compliance consultant, a securities attorney, an RIA M&A analyst, a wealth management recruiter, or a WealthTech vendor, the challenge is rarely finding a static list of 24,000 firms. The real edge is knowing **which specific firms changed this week** and understanding what each SEC regulatory trigger actually means (and just as importantly, what it does **not** prove).

This guide breaks down the six highest-value SEC Form ADV filing signals, the exact regulatory rules behind them, common misinterpretations to avoid, and a clean 15-minute weekly workflow you can run immediately using [ADVDelta](https://advdelta.com).

## Signal 1: New SEC Registrations and `APPROVED-120` (Rule 203A-2(c))

Under Section 203A of the Investment Advisers Act of 1940 (15 U.S.C. § 80b-3), most investment advisers cannot register with the SEC until their Regulatory Assets Under Management (RAUM) reach **$100 million** (and SEC registration becomes mandatory at **$110 million**).

That creates an obvious chicken-and-egg problem for a newly formed advisory firm that expects to manage over $100 million quickly, but legally has $0 on day one while client accounts are still being transitioned.

The SEC solves this through **Rule 203A-2(c)**, commonly called the **120-Day Rule**, which shows up in the SEC IAPD XML compilation feed with the registration status code **`APPROVED-120`**.

### How `APPROVED-120` Actually Works

* A newly formed adviser certifies on Form ADV Part 1A (Item 2) that it has a **reasonable expectation of reaching $100 million in RAUM within 120 calendar days** of its SEC registration effective date.
* **There are no extensions.** The SEC Division of Investment Management strictly enforces the 120-day clock.
* If the firm fails to cross $100 million in RAUM (or establish another independent federal exemption) by day 120, it must file an amendment and submit **Form ADV-W** to withdraw its SEC registration and transition to state registration if eligible.

### Critical Interpretation Rule for `APPROVED-120`

Do **not** assume that every `APPROVED-120` filing automatically proves a wirehouse breakaway advisor team. An `APPROVED-120` status strictly indicates a 120-day SEC transitional registration filing. It can represent a breakaway wealth team, a newly formed institutional or private fund manager, an affiliate spin-out, or a corporate entity restructuring.

Always click through to the firm's official CRD record (`https://adviserinfo.sec.gov/firm/summary/{CRD}`) and check Schedule A/B control persons and the Form ADV Part 2A brochure before drawing conclusions.

### Why Teams Monitor New RIAs Weekly

* **Compliance consultants and attorneys:** Newly approved firms face immediate first-year SEC examination readiness, policies and procedures setup, Books and Records archiving, and Form CRS/Part 2A maintenance.
* **WealthTech vendors and custodians:** The first 60 to 120 days of a new firm's lifecycle are when core infrastructure decisions (CRM, portfolio accounting, billing, cybersecurity, marketing compliance) are still open.
* **How to track cleanly:** Remember that naive scripts mislabel old returning firms as "new launches." Make sure any feed you use applies a **60-day registration date guard** (`Rgstn/@Dt`), just like [ADVDelta's New RIAs feed](https://advdelta.com/moves/new), which separates genuinely newly registered firms from older `REINSTATED` entities.

## Signal 2: Form ADV-W Withdrawals and Terminated Firms (`TERMINATED`)

When an SEC-registered investment adviser stops operating under its federal registration, it files **Form ADV-W** (17 CFR § 279.2) through IARD, either as a full withdrawal or a partial jurisdictional withdrawal. Once finalized, the firm's CRD disappears from the active daily SEC IAPD compilation feed.

### What a Disappearance / Form ADV-W Commonly Signals

1. **M&A Acquisition or Consolidation:** An independent RIA was acquired by a larger aggregator, roll-up, or bank and folded into the buyer's existing ADV registration.
2. **Entity Restructuring or Succession:** Principals merged two sister advisory entities into one surviving CRD.
3. **Transition Below Federal Thresholds:** A firm's RAUM dropped below the SEC's **$90 million** deregistration buffer (or missed its 120-day `APPROVED-120` window) and switched back to state registration.
4. **Firm Wind-Down or Registration Revocation:** Retiring principals closed the practice, or the SEC revoked registration for non-filing or enforcement reasons.

### Why Teams Monitor Terminations

* **M&A analysts and research teams** use [ADVDelta's Terminated / Form ADV-W feed](https://advdelta.com/moves/terminated) to catch completed consolidations and retiring practices that never issued a public press release.
* **Compliance and due-diligence teams** verify immediately whether an external sub-adviser, vendor, or counterparty has withdrawn its SEC registration.

## Signal 3: Crossing $100 Million and $1 Billion in Item 5.F RAUM

Form ADV Part 1A, **Item 5.F** (field `Q5F2C` in the IAPD XML) reports a firm's total **Regulatory Assets Under Management (RAUM)**, combining discretionary (`Q5F2A`) and non-discretionary (`Q5F2B`) securities portfolios.

Two dollar milestones matter disproportionately across the US advisory landscape:

* **Crossing $100 Million RAUM:** Marks the statutory gateway from state-regulated boutique status into federal SEC oversight (eligible at $100M, mandatory at $110M). Firms crossing this line typically outgrow spreadsheets and basic retail tools and begin investing in institutional compliance, formal cybersecurity, and scaled operations. You can inspect live crossings on [ADVDelta's $100M+ Crossings page](https://advdelta.com/moves/100m-aum).
* **Crossing $1 Billion RAUM:** Marks transition into enterprise-scale wealth management or institutional asset management. Crossing $1B frequently changes a firm's buyer profile in M&A, expands institutional vendor requirements, and puts the firm on national league tables. You can inspect live crossings on [ADVDelta's $1B+ Crossings page](https://advdelta.com/moves/1b-aum).

### Two Crucial Caveats About Item 5.F RAUM

If you want to sound credible in front of compliance officers, CCOs, or M&A partners, never misread Item 5.F RAUM:

1. **RAUM is a gross regulatory number, not proof of organic growth or performance.** Under SEC Form ADV instructions, RAUM is calculated on a **gross basis** without deducting margin debt, leverage, or short positions. A sudden +40% jump between filings can result from an acquisition, an onboarded advisor team, a single large institutional mandate, a broad market rally, or a change in how discretionary vs non-discretionary accounts are counted.
2. **Watch out for extra-zero filing typos.** Filers regularly enter Item 5.F in thousands instead of exact dollars or mistype trailing zeros. Any single-filing RAUM increase of **500% or more** should automatically be treated as a possible filing typo until verified directly on the firm's official SEC IAPD filing. ([ADVDelta's methodology](https://advdelta.com/methodology) automatically flags 500%+ jumps with a Filing-Typo Guard and excludes them from `$100M` and `$1B` milestone lists by default.)

## Signal 4: Headcount Shifts (Item 5.A) and HQ Relocations (`MainAddr`)

While almost everyone stares exclusively at AUM, two quieter Form ADV Part 1A fields often reveal operational change just as clearly:

* **Item 5.A Employee Headcount Shifts:** A sudden jump in total employees or investment advisory personnel often signals an acquired team lift-out, a new branch expansion, or rapid hiring that creates immediate needs for onboarding, compliance training, and software seats. Conversely, a steep drop in headcount can signal advisor departures or succession restructuring.
* **Principal Office Relocations (`MainAddr`):** Tracking city and state relocations reveals migration patterns (for example, firms moving headquarters from New York, California, or Illinois to Florida, Texas, or Nevada) and triggers new state **Notice Filings** and local legal/tax counsel needs.

## Signal 5: Private Fund Flags (Item 7.B) and Exempt Reporting Advisers (ERAs)

Many retail-oriented advisor tools completely ignore **Exempt Reporting Advisers (ERAs)**, leaving nearly **28% of the SEC IAPD universe** (6,883 out of 24,171 firms) invisible.

Under SEC Rules **203(l)-1** (venture capital fund advisers) and **203(m)-1** (private fund advisers managing under $150 million in US private fund assets), ERAs are exempt from full SEC registration, **but they still file core Form ADV Part 1A items publicly on IAPD**, including identity, control persons, Item 7.B private funds, and Item 11 disciplinary history.

Tracking both **newly filed ERAs** and existing RIAs toggling **Item 7.B (`Q7B`)** to advise private funds is a huge edge for fund administrators, auditors, prime brokers, and securities attorneys specializing in Regulation D and private fund formation.

## Signal 6: Item 11 Disciplinary Disclosures

**Item 11** of Form ADV Part 1A requires advisers to disclose criminal, regulatory, and civil judicial disciplinary events involving the firm or its advisory affiliates (accompanied by Disclosure Reporting Pages, or DRPs).

When a firm's Item 11 indicator flips from `N` to `Y` between snapshots, it is an immediate priority alert for:

* **Allocators and sub-adviser due-diligence teams** monitoring counterparty compliance health
* **Compliance officers and legal counsel** tracking enforcement trends across peer firms
* **Recruiters and M&A buyers** screening acquisition targets early before committing diligence hours

## A Practical 15-Minute Weekly Form ADV Monitoring Routine

You do not need a complex enterprise workflow or $15,000 software contract to monitor all six signals systematically. Here is a repeatable 15-minute Monday morning routine:

| Role | What to Check First (5 min) | Deep-Dive Verification (10 min) |
| :--- | :--- | :--- |
| **Compliance / Legal** | Review [New RIAs & APPROVED-120](https://advdelta.com/moves/new) and Item 11 / [Terminated ADV-W](https://advdelta.com/moves/terminated) lists | Open matching CRDs via [CRD Lookup](https://advdelta.com/lookup), click straight through to `adviserinfo.sec.gov`, verify `Rgstn Dt` and Part 2A brochure |
| **M&A / PE / Recruiting** | Check [$100M+ Crossings](https://advdelta.com/moves/100m-aum), [$1B+ Crossings](https://advdelta.com/moves/1b-aum), HQ moves, and [ADV-W Exits](https://advdelta.com/moves/terminated) | Filter by target states/cities, inspect multi-snapshot RAUM and headcount trend, export clean CSV for your deal tracker |
| **WealthTech / Vendors** | Pull weekly [New RIAs](https://advdelta.com/moves/new) and [$100M+ Crossings](https://advdelta.com/moves/100m-aum) | Visit firm websites, verify active team size and client model on Form ADV, prioritize firms in their active launch or scaling window |

If you want to run that routine right now without signing up for anything, start with the live [Form ADV Changes This Week](https://advdelta.com/moves) feed or check any firm's history on [ADVDelta CRD Lookup](https://advdelta.com/lookup). You can also bookmark the [SEC Form ADV & IAPD Glossary](https://advdelta.com/glossary) whenever your team needs concise regulatory definitions.

When you are ready for full multi-snapshot history, all 12 deterministic triggers, up to 10 custom city/state radar alert rules, and unlimited 1-click CSV exports across all 24,171 SEC firms, [ADVDelta](https://advdelta.com/pricing) is **$199 one-time for a full year** (or **$39/month** cancel anytime), backed by a 14-day 100% refund guarantee.

## Frequently Asked Questions

### What is the difference between a state-registered RIA and an SEC-registered RIA?

In general, advisers managing under $100 million in RAUM register with their home state securities regulator, while advisers reaching $100 million (mandatory at $110 million) register federally with the SEC. Certain exemptions, including the 120-day rule (`APPROVED-120`), internet advisers, and multi-state advisers (15+ states), also permit SEC registration.

### How can I verify a firm's CRD number quickly?

A CRD (Central Registration Depository) number is the permanent numeric ID tied to a firm's legal entity in FINRA/SEC IARD. You can search by legal name, DBA/business name, or CRD directly on [ADVDelta CRD Lookup](https://advdelta.com/lookup), which shows prior filing deltas and links straight to the firm's official page on `adviserinfo.sec.gov`.

### Does an `APPROVED-120` firm always reach $100 million?

No. If an `APPROVED-120` firm does not accumulate $100 million in RAUM (or qualify for another federal exemption) within 120 calendar days, the SEC does not grant extensions and the firm must file Form ADV-W to withdraw federal registration and move to state oversight.

### Why not just search `adviserinfo.sec.gov` manually?

The official SEC IAPD site is great for inspecting **one firm at a time**, but it does not publish a dated changelog of every firm that registered, withdrew via Form ADV-W, relocated, or crossed $100M or $1B in RAUM since yesterday. If you want to compare free IAPD vs enterprise tools vs daily Form ADV diff feeds, read my [2026 RIA Database Pricing and Alternatives comparison](/blogs/ria-database-pricing-alternatives-sec-form-adv-2026/).

---

## Related Reading

* [RIA Database Pricing and Alternatives in 2026: Free SEC IAPD vs Enterprise Platforms vs Daily Form ADV Diffs](/blogs/ria-database-pricing-alternatives-sec-form-adv-2026/)
* [How to Download, Parse, and Diff SEC Form ADV XML Data in Python (Complete IAPD Compilation Guide)](/blogs/download-parse-diff-sec-form-adv-xml-python-guide/)
* [Why You Should Become an Indie Hacker in 2026: Build Your Own SaaS and Escape the 9-to-5](/blogs/why-become-indie-hacker-2026/)
