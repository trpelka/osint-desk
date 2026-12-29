# Sample output — Siemens AG

Run: `Siemens AG` (company name target), 400-day media/procurement window.

- Collectors: **26 ok, 2 empty, 0 errors, 7 skipped**
- Raw payloads archived: **57**
- Candidate leads: **51**
- Deterministic quote verification: **51 passed, 0 failed**
- Every lead carries: claim, source URL, source date, language, verbatim quote, and a statement of what would falsify it.

## Identity

| Field | Value | Source |
|---|---|---|
| Legal name | Siemens Aktiengesellschaft | GLEIF |
| LEI | W38RGI023J3WT1HWRP32 | GLEIF |
| Jurisdiction / status | DE / ACTIVE | GLEIF |
| Official website | https://www.siemens.com/ | Wikidata Q81230 |
| Ticker / CIK | SMMNY / 0001738519 | Wikidata / SEC EDGAR |
| ISINs | DE0007236101, DE0007236168, DE0007236150, US8261975010 | GLEIF |
| UK company number | 00727817 | Wikidata |

National registries returned candidate records, including:

- **France (Annuaire des entreprises):** SIREN 535192132
- **Norway (Enhetsregisteret):** org.nr 986932518
- **Czechia (ARES):** `Siemens, s.r.o.` — IČO 00268577
- **Switzerland (Zefix):** 28 name candidates (no exact legal-name match)
- **Finland (PRH/YTJ):** 29 name candidates (no exact legal-name match)

## Screening

Official sanctions lists checked by name:

| List | Entries |
|---|---:|
| US OFAC SDN (+ alternate names) | 19,635 |
| EU consolidated | 8,009 |
| UN consolidated | 1,008 |
| UK OFSI | 6,467 |
| Canada autonomous sanctions | 5,830 |
| Switzerland SECO | 8,489 |
| **Total** | **49,438** |

**Possible matches for the target name: 0** (name-based lead only; not a clearance).

## Legal

- **Poland (SAOS):** 51 judgment keyword hits; 5 shown. Example excerpt: a judgment mentioning work as a project manager at Siemens AG.
- **UK Find Case Law:** 5 candidate judgments fetched and phrase-checked; 0 verified mentions.
- **ECHR HUDOC:** 5 search results, including `CASE OF BAKOYANNI v. GREECE` (application 31012/19) and `HERACLES S.A. GENERAL CEMENT COMPANY c. GRÈCE` (application 55949/13). These are low-confidence search hits — verify context in the judgment before citing.

## Public money

Example rows (verbatim from the archived source payloads):

- **UK Contracts Finder** — notice `C4N48325238` (contract, published 2020-03-23), title `2334 M 500 Interior Ceiling`, buyer listed: Siemens Mobility Limited.
- **UK Contracts Finder** — notice `CF-3675300D0O000000rwimUAA` (contract, published 2026-09-04), title `Siemens Somatom X.ceed CT Scanner`, buyer: Northumbria Healthcare NHS Foundation Trust.
- **UK Contracts Finder** — notice `3446` (contract, published 2026-02-02), title `Framework for the Provision of Siemens Equipment, Software and Other Services`, buyer: Centre for Process Innovation.
- **World Bank** — notice `OP00486473` (Contract Award, Pakistan, 2026-12-09): direct contracting with M/s Siemens Pakistan for ten licences of PSS/E v36 for three years.
- **World Bank** — notice `OP00481045` (Contract Award, Turkiye, 2026-11-12): procurement of angiography device.
- **EU TED** — notice `779470-2025` (Austria, 2025-11-25): fire-alarm system maintenance of existing Siemens systems.
- **USASpending** — award `SPE2D122F0233` to `SIEMENS MEDICAL SOLUTIONS USA, INC.`, USD 7,682,460.21, Department of Defense (Defense Logistics Agency).

## Digital footprint

- **DNS:** A records 75.2.13.220, 166.117.224.112 (plus IPv6)
- **Domain (RDAP):** SIEMENS.COM — registrar CSC Corporate Domains, Inc.; created 1986-09-29; expires 2027-09-28
- **Certificate Transparency:** 75 unique subdomains across 100 issuance records
- **URLScan:** 754 passive scan results
- **Wayback CDX sample:** 100 archived URLs, earliest in sample 2021-01-01, latest 2026-12-24
- **Homepage profile:** title "Siemens home | Siemens", language en-GB, public `security.txt` contacts
- **ATS job boards:** no public board found for guessed slugs (not proof of no hiring)
- **GitHub / Hacker News:** name-match mentions only, context not affiliation

## Media

- **Google News RSS:** 65 unique headlines across 14 locales
- **GDELT:** 30 articles across 1 language
- **Hacker News:** 10 mentions

## What a lead row looks like

Each row in `leads.jsonl` contains a claim, a verbatim quote found in the archived payload, the source URL and date, language, confidence, a falsification note and the collector id, e.g.:

```json
{
  "id": "L009",
  "collector": "cz_ares",
  "claim": "The Czech ARES registry lists 'Siemens, s.r.o.' (IČO 00268577).",
  "verbatim_quote": "Siemens, s.r.o.",
  "source_url": "https://ares.gov.cz/ekonomicke-subjekty-v-be/rest/ekonomicke-subjekty/vyhledat",
  "original_language": "cs"
}
```

Quotes are checked offline against the archived raw payload: tags and HTML entities are normalised, the raw file's SHA-256 must match, and the source date must be valid and non-future. Rows that fail are reported, not hidden.
