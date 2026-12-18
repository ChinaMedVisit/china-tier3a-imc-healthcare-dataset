---
license: cc-by-4.0
language:
  - en
  - zh
task_categories:
  - tabular-classification
  - question-answering
tags:
  - healthcare
  - medical-tourism
  - china
  - tier-3a-hospitals
  - health-economics
  - medical-cost-benchmarks
pretty_name: China Tier-3A IMC Hospitals & Cross-Border Medical Cost Benchmarks (v2026.12)
size_categories:
  - n<1K
configs:
  - config_name: hospitals
    default: true
    data_files:
      - split: train
        path: hospitals.csv
  - config_name: medical_costs
    data_files:
      - split: train
        path: data/china_vs_us_uk_medical_costs_2026.csv
  - config_name: ancillary_and_packages
    data_files:
      - split: train
        path: data/china_medical_travel_ancillary_and_packages_2026.csv
  - config_name: specialty_frontier_therapies
    data_files:
      - split: train
        path: data/china_specialty_frontier_therapies_24.csv
  - config_name: specialty_deepdive_comparisons
    data_files:
      - split: train
        path: data/china_specialty_deepdive_comparisons_12.csv
---

# China Tier-3A International Medical Center (IMC) Directory & Cross-Border Medical Cost Benchmarks (v2026.12)

[![Data License: CC BY 4.0](https://img.shields.io/badge/Data%20License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-blue.svg)](LICENSE)
[![Dataset Version](https://img.shields.io/badge/Version-v2026.12-emerald.svg)](CITATION.cff)
[![Concept DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24488827.svg)](https://doi.org/10.5281/zenodo.24488827)
[![Figshare DOI](https://img.shields.io/badge/Figshare%20DOI-10.6084%2Fm9.figshare.35099296.v1-blue.svg)](https://doi.org/10.6084/m9.figshare.35099296.v1)
[![Hugging Face Dataset](https://img.shields.io/badge/Hugging%20Face-Dataset-FFD21E.svg?logo=huggingface&logoColor=000)](https://huggingface.co/datasets/ChinaMedVisit/china-tier3a-imc-medical-costs-2026)

An open, structured cross-border healthcare dataset compiled and maintained by **[ChinaMedVisit](https://chinamedvisit.com)** (`admin@chinamedvisit.com`). Designed for health economists, medical journalists, expatriate benefits researchers, and AI/RAG evaluation benchmarks.

> **v2026.12 Release Highlight (2026-12-18)**: Expanded from 76 hospitals / 10 cities (v2026.11.0) to **112 verified hospitals across 13 Chinese cities** (96 public Tier-3A IMCs, 8 foreign-invested private international hospitals, 5 domestic private tertiary/specialty hospitals, 1 Lecheng licensed platform, 1 municipal particle-therapy center, and 1 university-affiliated non-profit tertiary hospital), adding a live machine-readable JSON endpoint (`https://chinamedvisit.com/data/hospitals.json`), deterministic field-level coverage denominators, and explicit three-tier hospital relationship disclosures. Strictly institutional metadata — **zero patient records, zero clinical case logs, and zero PHI**.

---

## 1. Empirical Dataset Inventory (v2026.12 Verified Counts)

| File Path | Rows | Columns / Format | Coverage & Source Scope |
| :--- | :---: | :---: | :--- |
| `hospitals.csv` *(mirrored at `data/china_tier3a_imc_hospitals_112.csv`)* | **112** | **28 CSV cols** | **112 verified hospitals across 13 Chinese cities** (96 public Grade-3A IMCs + 8 foreign private international + 5 domestic private tertiary + 1 Lecheng platform + 1 particle center + 1 university non-profit): Shanghai (24), Beijing (21), Guangzhou (17), Shenzhen (17), Haikou (5), Hangzhou (5), Suzhou (5), Wuhan (5), Xi'an (5), Chengdu (4), Zhuhai (2), Foshan (1), Shantou (1). |
| `hospitals.json` *(mirrored at `https://chinamedvisit.com/data/hospitals.json`)* | **112** | **JSON v2.0.0** | Structured machine-readable snapshot with `coverageSummary`, `relationshipTiersDisclosure`, primary source URLs, and normalized hospital metadata. |
| `methodology.md` | — | **Markdown** | Six-category entity taxonomy, verification protocol (`V1/V2/V3/U`), city breakdown, explicit unknown-field disclosures, and privacy boundary. |
| `CHANGELOG.md` | — | **Markdown** | Version history from v2026.11.0 (76 hospitals / 10 cities) to v2026.12 (112 hospitals / 13 cities). |
| `data/china_vs_us_uk_medical_costs_2026.csv` | **12** | **20 CSV cols** | **12 core clinical procedures** comparing China Tier-3A IMC out-of-pocket intervals (RMB & USD), Chinese private clinics, US self-pay averages, UK private GBP rates, and turnaround SLAs. |
| `data/china_medical_travel_ancillary_and_packages_2026.csv` | **8** | **12 CSV cols** | **4 ancillary coordination services** + **4 bundled multi-day care presets** with deterministic min/max totals. |
| `data/china_specialty_frontier_therapies_24.csv` | **24** | **10 CSV cols** | **24 frontier specialty clinical therapies** across **8 specialties** with pre-travel dossier checklists and post-discharge customs rules. |
| `data/china_specialty_deepdive_comparisons_12.csv` | **12** | **13 CSV cols** | **12 structured rows** extracted from specialty deep-dive comparison tables. |

---

## 2. Deterministic Field Coverage & Explicit Unknowns (112 Hospitals)

Every denominator is dynamically computed from populated, source-linked non-empty directory fields (see [`methodology.md`](methodology.md)). All phone numbers and public desk emails originate from official hospital websites or NHC / municipal health commission public directories (`source_type` traceable):

| Directory Field | Source-Linked & Listed | Transparency Note |
| :--- | :---: | :--- |
| **Official Hospital Portal URL** | **112 / 112** (100%) | Listed official institutional or municipal portal URL |
| **Switchboard / IMC Telephone** | **112 / 112** (100%) | Listed from hospital websites or NHC / municipal public directories (`source_type` traceable) |
| **Check Timestamp (`verifiedDate`)** | **112 / 112** (100%) | Range: `2026-08-19` – `2026-12-16` |
| **Accreditations & Official Designations Listed** | **70 / 112** (62.5%) | Combines formal accreditations (Tier-3A/JCI) with official hospital designations; confirm certificates directly |
| **Direct-Billing Insurer Roster** | **84 / 112** (75%) | 28 hospitals explicitly flagged `call_to_confirm` |
| **Public International Intake Email** | **17 / 112** (15.2%) | 95 hospitals list no public intake email (`null`); listed emails sourced from official hospital/NHC registries |
| **Per-Hospital Binding Package Prices** | **0 / 112** (0%) | Explicitly omitted; confirm live quotes directly with the hospital |
| **Relationship Tier Disclosure** | **112 / 112** | Currently 100% `Public information listing` (independent, unpaid listing) |

---

## 3. Privacy Boundary & Non-Clinical Disclaimer

1. **Zero Patient Records / Zero PHI**: Export scripts enforce hard pre-write and post-write code-level assertions guaranteeing **0 clinical patient case records** and **0 PII fields** across all published JSON, CSV, and Markdown files.
2. **Non-Clinical Information Only**: This dataset is published for health-economics research, journalism, and informational navigation. It does not constitute medical advice, visa guarantees, or binding hospital quotes.
3. **Reproducibility**: Regenerated deterministically via `node E:/Soft/xoesim/MedVisit/scripts/export-open-dataset.mjs` (read-only over production `hospitals.json`).

---

## 4. Citation & Licensing

- **Data & Documentation**: Licensed under **[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)**.
- **Scripts & Notebooks**: Licensed under **[MIT](LICENSE)**.

```text
ChinaMedVisit Research Desk (2026). China Tier-3A International Medical Center (IMC) Directory & Cross-Border Medical Cost Benchmarks (v2026.12) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24488827 | Live JSON: https://chinamedvisit.com/data/hospitals.json
```

---

## 5. Multi-Repository Distribution & Live Companion Tools

- **GitHub Repository**: [`ChinaMedVisit/china-tier3a-imc-healthcare-dataset`](https://github.com/ChinaMedVisit/china-tier3a-imc-healthcare-dataset)
- **Zenodo Concept DOI (Always Latest)**: [`10.5281/zenodo.24488827`](https://doi.org/10.5281/zenodo.24488827) *(v2026.11.0 archival DOI: [`10.5281/zenodo.24488828`](https://doi.org/10.5281/zenodo.24488828))*
- **Live Machine-Readable JSON Endpoint**: [https://chinamedvisit.com/data/hospitals.json](https://chinamedvisit.com/data/hospitals.json)
- **Live 112-Hospital Searchable Directory**: [https://chinamedvisit.com/hospitals](https://chinamedvisit.com/hospitals)
- **Interactive Medical Cost Calculator**: [https://chinamedvisit.com/cost-calculator](https://chinamedvisit.com/cost-calculator)
- **Figshare Archive**: [`10.6084/m9.figshare.35099296.v1`](https://doi.org/10.6084/m9.figshare.35099296.v1)
- **Hugging Face Dataset**: [`ChinaMedVisit/china-tier3a-imc-medical-costs-2026`](https://huggingface.co/datasets/ChinaMedVisit/china-tier3a-imc-medical-costs-2026)
- **Zotero Public Group**: [`zotero.org/groups/6775929/chinamedvisit/items`](https://www.zotero.org/groups/6775929/chinamedvisit/items)
- **Editorial & Data Inquiries**: `admin@chinamedvisit.com`
