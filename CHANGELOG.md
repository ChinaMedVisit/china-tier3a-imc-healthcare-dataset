# Changelog — ChinaMedVisit Open Hospital Directory Dataset

All notable dataset releases are documented here. Concept DOI [`10.5281/zenodo.24488827`](https://doi.org/10.5281/zenodo.24488827) always resolves to the latest Zenodo release.

---

## [v2026.12] — 2026-12-18

### Added
- **Expanded Hospital Coverage (+36 Hospitals, +3 Cities)**: Grew from **76 hospitals across 10 cities** (v2026.11.0) to **112 verified hospitals across 13 cities**, adding full 2026 municipal international rosters across Beijing (21), Shanghai (24), Shenzhen (17), Guangzhou (17), plus Guangdong Greater Bay Area additions in Zhuhai (2), Foshan (1), and Shantou (1).
- **Six-Category Entity Taxonomy**: Explicitly distinguishes **96** public Tier-3A IMCs, **8** foreign-invested private international hospitals, **5** domestic private tertiary/specialty hospitals, **1** Lecheng licensed medical platform, **1** municipal particle-therapy center, and **1** university-affiliated non-profit tertiary hospital (zero silent public fallback).
- **Machine-Readable JSON Export (`hospitals.json`) & Live Static API**: Added structured root `hospitals.json` synchronized 1:1 with `https://chinamedvisit.com/data/hospitals.json`, including `schemaVersion`, `coverageSummary`, and `relationshipTiersDisclosure`.
- **Root-Level `hospitals.csv` & `data/china_tier3a_imc_hospitals_112.csv`**: Added 28-column RFC 4180 CSV with explicit `facility_track`, `relationship_tier`, `public_email`, `direct_billing_status`, `published_package_fee_status`, and `primary_sources_count`.
- **Empirical Coverage Transparency (`methodology.md`)**: Added deterministic field-level coverage denominators (`112/112` source-linked official websites & phones listed, `70/112` accreditations & official designations listed, `84/112` direct-billing insurer lists, `17/112` public international intake emails, and explicit `0/112` per-hospital binding package fees), plus explicit institutional contact `source_type` provenance disclosure.
- **Three-Tier Hospital Relationship Disclosure**: Added `relationshipTier` to all 112 records (currently 100% `Public information listing`).
- **Pre-Write & Post-Write Privacy Assertions**: Export pipeline enforces code-level zero-patient-case and zero-PII verification in memory before writing any file and again after write.

### Changed
- Standardized brand naming across dataset metadata and documentation to **`ChinaMedVisit`**.
- Tightened `englishSupportLevel` values to strictly verifiable language-listing disclosures (removed unverified dedicated-coordinator claims).
- Updated `CITATION.cff`, `LICENSE`, and `README.md` to v2026.12 while preserving Zenodo Concept DOI `10.5281/zenodo.24488827` and v1 version DOI `10.5281/zenodo.24488828` for full provenance continuity.
- Retained companion v1 cost and specialty benchmark CSV tables under `data/` (`china_vs_us_uk_medical_costs_2026.csv`, `china_medical_travel_ancillary_and_packages_2026.csv`, `china_specialty_frontier_therapies_24.csv`, `china_specialty_deepdive_comparisons_12.csv`) for longitudinal continuity.

---

## [v2026.11.0] — 2026-11-24

### Initial Archival Release
- Published initial **76 hospitals across 10 Chinese cities** (`data/china_tier3a_imc_hospitals_76.csv`) plus 4 companion cost and specialty tables.
- Minted Zenodo Version DOI [`10.5281/zenodo.24488828`](https://doi.org/10.5281/zenodo.24488828) (Concept DOI `10.5281/zenodo.24488827`) and Figshare DOI [`10.6084/m9.figshare.35099296.v1`](https://doi.org/10.6084/m9.figshare.35099296.v1).
- Mirrored dataset card to Hugging Face Datasets (`ChinaMedVisit/china-tier3a-imc-medical-costs-2026`) and Zotero Public Group `6775929`.
