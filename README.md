# OSINT desk

**Receipt-backed company dossiers from public sources.**

One command turns a **company name, domain, IP address or email address** into an archived dossier where every lead is backed by a stored source payload and a verifiable quote.

No local models. No paid API required. Nothing is sent, enrolled or scanned actively.

> **Source code is private.** This repository is the public description and sample output. For access, collaboration or a walkthrough, open an issue or contact [Bartosz Pełka on LinkedIn](https://www.linkedin.com/in/bartosz-pelka-087212135).

## What it does

| Area | What gets checked |
|---|---|
| **Identity** | Wikidata, Wikipedia, GLEIF LEI (global), SEC EDGAR (US), company registries in France, Norway, Czechia, Switzerland, Finland, Poland (KRS), UK Companies House and OpenCorporates (free key) |
| **Screening** | Official sanctions lists: US OFAC, EU consolidated, UN, UK OFSI, Canada, Switzerland — name-based leads, never proof |
| **Legal** | Polish common courts (SAOS), UK Find Case Law, European Court of Human Rights (HUDOC), US CourtListener (free token) |
| **Public money** | EU TED procurement notices, US federal awards (USASpending), UK Contracts Finder, World Bank procurement notices (global) |
| **Digital footprint** | DNS, domain RDAP, Certificate Transparency subdomains, URLScan, Wayback Machine sample, homepage profile and `security.txt`, public ATS job boards, GitHub, Hacker News |
| **Media** | Google News RSS across 14 language locales, GDELT |

## How the evidence works

1. **Resolve** the entity (Wikidata / GLEIF) so registries and the official website are matched to the right legal name.
2. **Collect** from public, passive sources — each result reports `ok`, `empty`, `error` or `skipped`; failures are never shown as "nothing found".
3. **Archive** every raw response with a SHA-256 hash.
4. **Verify** each quote deterministically against the archived bytes, plus source URL and date.
5. **Review** (optional) with an independent reviewer before anything is marked confirmed.

A lead is a candidate, not a conclusion. **CONFIRMED** requires both the deterministic quote check and an independent reviewer returning `yes`.

## Sample run: Siemens AG

Full sample: [SAMPLE.md](SAMPLE.md)

- **26** collectors returned data, **2** empty, **0** errors, **7** optional/keyed sources skipped
- **57** raw payloads archived
- **51** candidate leads
- **51/51** deterministic quote checks passed
- Sanctions name screening: 0 matches across **49,438** entries (US 19,635; EU 8,009; UN 1,008; UK 6,467; Canada 5,830; Switzerland 8,489)

Example verified leads:

- **GLEIF:** `Siemens Aktiengesellschaft` — LEI `W38RGI023J3WT1HWRP32`, Germany, ACTIVE
- **Czech ARES:** `Siemens, s.r.o.` — IČO `00268577`
- **UK Contracts Finder:** `Siemens Somatom X.ceed CT Scanner` — buyer Northumbria Healthcare NHS Foundation Trust, supplier SIEMENS HEALTHCARE LTD (2026-09-04)
- **World Bank:** notice `OP00486473` — Pakistan, 2026-12-09 — direct contracting with Siemens Pakistan for PSS/E licences
- **EU TED:** Austria fire-alarm maintenance — `Siemens Brandmeldeanlagen` (notice `779470-2025`)
- **USASpending:** award to `SIEMENS MEDICAL SOLUTIONS USA, INC.` — USD 7,682,460.21, Department of Defense (Defense Logistics Agency)
- **Polish courts (SAOS):** 51 keyword hits (5 shown)
- **ECHR HUDOC:** 5 search hits, marked low-confidence leads

## Honest limits

- Free public sources only: no paid credit bureaus, commercial screening, PEP databases (unless OpenSanctions key is set), breach data, paywalled courts or non-public registries.
- **Russia and China** remain blind spots in procurement and most free registries.
- Some national sources are blocked or unreliable from automated requests (e.g. Dutch Rechtspraak search, several procurement portals).
- Sanctions hits are **name-based leads**, not findings of wrongdoing. Zero matches is not a clearance.
- Registry name matches can include subsidiaries, branches or namesakes; identifiers must be checked.
- ATS job-board hits can be slug collisions; media/GDELT headlines are context, not proof.

## Intended use

First-pass due diligence, compliance and KYC research, procurement and market intelligence, investigative research, and OSINT training — where speed matters but the source trail must be auditable.

**Not** a background-check oracle, not legal advice, and not a substitute for primary-source verification.

## Contact

Bartosz Pełka — Łódź, Poland (remote). Multilingual OSINT / automation / research.
Open an issue here or reach out on LinkedIn.
