# Verification Methodology & Field Coverage — ChinaMedVisit Open Hospital Directory (v2026.12)

- **Dataset Version**: `v2026.12`
- **Release Date**: `2026-12-18`
- **License**: `CC-BY-4.0` ([Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/))
- **Zenodo Concept DOI**: `10.5281/zenodo.24488827` (resolves to latest version; v1 archival DOI: `10.5281/zenodo.24488828`)
- **Live Machine-Readable Endpoint**: `https://chinamedvisit.com/data/hospitals.json`
- **Maintainer**: ChinaMedVisit Research Desk (`admin@chinamedvisit.com`)

---

## 1. Inclusion Scope & Six-Category Entity Taxonomy

This dataset covers **112 source-linked hospitals across 13 Chinese cities** classified strictly into six mutually exclusive institutional categories (aligned 1:1 with the production entity taxonomy; contradictory or unmapped facilities fail export rather than defaulting to public):

1. **Public Tier-3A Hospital International Medical Centers (`public_tier3a_imc`)**: **96** facilities.
2. **Foreign-Invested / Licensed Private International Hospitals (`foreign_private_international`)**: **8** facilities (Beijing & Shanghai JCI / NHC-licensed private international hospitals).
3. **Domestic Private Tertiary / Specialty Hospitals (`domestic_private_tertiary`)**: **5** facilities (Guangzhou, Foshan, Beijing, Haikou).
4. **Lecheng Licensed International Medical Platform (`lecheng_licensed_platform`)**: **1** facility (Boao Super Hospital, Hainan Lecheng Pilot Zone).
5. **Municipal Specialized Particle-Therapy Center (`public_specialty_particle_center`)**: **1** facility (Shanghai Proton and Heavy Ion Center — specialized oncology evaluation only; not a general hospital).
6. **University-Affiliated Non-Profit Tertiary Hospital (`university_nonprofit_tertiary`)**: **1** facility (Peking University International Hospital — university & social-capital co-built non-profit tertiary hospital, not pure public).

### City Distribution (13 Cities · 112 Hospitals)

| City | Listed Hospitals |
| :--- | :---: |
| Shanghai | 24 |
| Beijing | 21 |
| Guangzhou | 17 |
| Shenzhen | 17 |
| Haikou | 5 |
| Hangzhou | 5 |
| Suzhou | 5 |
| Wuhan | 5 |
| Xi'an | 5 |
| Chengdu | 4 |
| Zhuhai | 2 |
| Foshan | 1 |
| Shantou | 1 |

---

## 2. Empirical Field Coverage & Explicit Unknowns (Computed Dynamically)

All coverage denominators below are computed deterministically from populated, source-linked non-empty directory fields (`published === true`) at export time with zero manual estimation. Counts indicate fields **Source-Linked & Listed** in the directory rather than live third-party certification:

| Field / Attribute | Source-Linked & Listed | Coverage | Explicit Unknown / Transparency Policy |
| :--- | :---: | :---: | :--- |
| Official Hospital Website URL | 112 / 112 | 100% | Populated official institutional or municipal portal URLs listed in directory. |
| Switchboard / International Desk Phone | 112 / 112 | 100% | Public hospital switchboard or IMC booking telephone sourced from official hospital websites or NHC / municipal health commission registries (traceable via `sources[].type` / `source_type`). |
| Check Date (`verifiedDate`) | 112 / 112 | 100% | Directory check timestamps span `2026-08-19` to `2026-12-16`. |
| Primary Reference Sources (`sources`) | 112 / 112 | 100% | Municipal health commissions, official hospital portals, and public registries (`source_type` recorded per citation). |
| Service Languages (`languages`) | 112 / 112 | 100% | Reflects publicly listed language profiles only; does not guarantee dedicated full-time English coordinators. Confirm specialist language or interpreter availability before arrival. |
| Accreditations & Official Designations Listed (`accreditations`) | 70 / 112 | 62.5% | Populated profile entries combining Tier-3A/JCI accreditations with official institutional designations; confirm specific certificates directly with the hospital. |
| Direct-Billing Insurer Lists (`directBillingInsurers`) | 84 / 112 | 75% | **28 hospitals** have no public direct-billing insurer roster listed (`directBillingStatus = "call_to_confirm"`); patients must confirm Guarantee of Payment (GOP) acceptance with both insurer and hospital before arrival. |
| Public International Intake Email (`email`) | 17 / 112 | 15.2% | **95 hospitals** do not list a public international intake email (`email = null`); phone or official hospital mobile portal registration is required. All listed emails originate from official hospital websites or NHC / municipal public directories (`source_type` traceable). |
| Structured Per-Hospital Binding Package Fee | 0 / 112 | 0% | **Explicitly omitted (`0 / 112`):** Public IMCs and private international hospitals adjust market-based consultation, imaging, and inpatient fees without standardized machine-readable hospital-level package schedules. Statutory municipal public-general radiology caps (e.g., Shanghai Medical Security Bureau notices) apply to public general wings, not automatically to IMC or private international wings. |

### Institutional Contact Provenance (`source_type`)

All listed telephone numbers (including any 11-digit institutional hotline/mobile desk lines published by hospital international departments) and public desk email addresses (including any public-domain institutional mailboxes) are compiled exclusively from **official hospital websites or National Health Commission (NHC) / municipal health commission public directories**. Every hospital record includes machine-readable `sources[].type` (`source_type`) provenance so downstream researchers can audit the exact institutional origin of each contact channel.

---

## 3. Evidence Verification Tiers (`V1 / V2 / V3 / U`)

ChinaMedVisit applies field-level provenance hygiene rather than blanket hospital-level claims:

- **V1 (Primary Official Source)**: Government health commissions (e.g., Beijing/Shanghai/Guangdong municipal registries), official hospital portals, or statutory accreditation registries.
- **V2 (Written Institutional Confirmation)**: Facts directly confirmed in writing by a hospital's international patient office.
- **V3 (Reputable Secondary Reference)**: Cross-checked secondary institutional publications where primary portals lack English mirrors.
- **U (Unconfirmed / Call-to-Confirm)**: Explicitly marked as `null` or `"call_to_confirm"` rather than inferred or padded.

---

## 4. Relationship Tiers Disclosure

To eliminate hidden referral bias, every hospital record declares a machine-readable `relationshipTier`:

1. **`Public information listing`** (Current count: **112 / 112**): Compiled independently from public official sources; no endorsement, agency fee, or commercial partnership implied.
2. **`Information confirmed by hospital`** (Current count: **0 / 112**): Institutional contact and workflow metadata verified in writing by the hospital; remains strictly non-commercial.
3. **`Formal institutional partnership`** (Current count: **0 / 112**): Written institutional coordination agreement on file; disclosed per facility when executed.

---

## 5. Privacy, Zero-PII & Non-Clinical Boundary

- **Zero Patient Data**: This open dataset strictly contains institutional hospital metadata. Clinical patient case records, triage narratives, and personal health information (PHI) are **completely excluded** by both pre-write and post-write code-level assertions.
- **Non-Clinical Disclaimer**: All fields are provided for research, journalism, expatriate planning, and health-economics benchmarking. They do not constitute clinical advice, legal guidance, visa approval guarantees, or binding hospital fee quotes.

---

## 6. Deterministic Reproducibility

To regenerate `public/data/hospitals.json` and this repository's v2026.12 artifacts from the read-only production hospital registry:

```bash
node E:/Soft/xoesim/MedVisit/scripts/export-open-dataset.mjs
```
