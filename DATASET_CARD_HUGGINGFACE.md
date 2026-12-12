---
pretty_name: US HTS 2026 x Chapter 99 Duty Matrix (DutyOracle)
license: cc-by-4.0
language:
  - en
size_categories:
  - n<1K
task_categories:
  - table-question-answering
  - tabular-classification
tags:
  - tariffs
  - customs
  - hts
  - harmonized-tariff-schedule
  - chapter-99
  - section-301
  - landed-cost
  - trade-compliance
  - ecommerce
  - usitc
configs:
  - config_name: default
    data_files:
      - split: train
        path: us_hts_2026_chapter99_duty_matrix.csv
---

# US HTS 2026 x Chapter 99 Duty Matrix

One row per 10-digit US Harmonized Tariff Schedule (HTSUS) statistical line: **296 lines** across 8 high-volume ecommerce import groups. Each row has the base MFN (column 1 general) rate, the special and column 2 rates, and the **Chapter 99 additional-duty heading that applies for each of 10 origins** (China, Mexico, Canada, Vietnam, India, Brazil, United Kingdom, Germany/EU, Japan, South Korea). Review flags mark the programs that need importer or broker judgement: Section 301 China, Section 232, AD/CVD, quotas and preferences.

Every row links to a live landed-duty calculator page: `calculator_url` -> `https://dutyoracle.com/hts/<dotted code>`.

- Publisher: Play Rockets LLC (DutyOracle), San Francisco, CA
- License: CC BY 4.0. Attribute "DutyOracle (dutyoracle.com), Play Rockets LLC".
- Assessed entry date: `2026-12-11` (column `assessed_entry_date`)
- HTS edition: Harmonized Tariff Schedule of the United States Revision 24 (2026)
- Source retrieval: USITC HTS REST export, 2026-12-11. Each row carries `source_url`, `source_retrieved_at` and the `source_sha256` of the exact payload.

## Why this exists

Landed-cost tools usually show a single "duty rate". For 2026 entries that rate is almost never the whole stack. The U.S. note 52 Section 301 action (91 FR 47717, effective 2026-07-24) adds a Chapter 99 heading on top of the MFN rate for most origins. For the EU, Japan and Korea it is not additive: it **tops the column 1 rate up to a floor**, so the extra duty differs line by line. This matrix spells out that per-origin difference for every line, computed by the same engine that serves `dutyoracle.com`. No rate is hand-typed.

## Coverage

| Product group | HTS lines |
|---------------|-----------|
| footwear | 129 |
| steel fasteners | 48 |
| LED lamps | 40 |
| cotton apparel | 35 |
| lithium batteries | 19 |
| ceramic tableware | 13 |
| PCB assemblies | 7 |
| plastic toys | 5 |
| **Total** | **296** |

Chapter 99 headings by origin (entry date 2026-12-11):

| Origin | Heading | Lines with an additional duty | Mechanism |
|--------|---------|-------------------------------|-----------|
| CN | 9903.05.31 | 283 | +12.5% of customs value (plus Section 301 China review) |
| MX | 9903.05.55 | 283 | +10% |
| CA | 9903.05.29 | 283 | +10% |
| VN | 9903.05.84 | 283 | +12.5% |
| IN | 9903.05.44 | 283 | +10% |
| BR | 9903.05.27 | 283 | +12.5% (plus U.S. note 50 review) |
| GB | 9903.05.81 | 283 | +10% |
| DE (EU) | 9903.05.39 | 172 | Top-up to a 10% floor. None where column 1 is already at or above 10% |
| JP | 9903.05.49 | 182 | Top-up to a 12.5% floor |
| KR | 9903.05.71 | 182 | Top-up to a 12.5% floor |

The remaining 13 lines carry specific or compound MFN rates (for example 90 cents per pair + 37.5%). Their duty stack needs quantities, so they are flagged `duty_stack_needs_quantities = Y`. Their per-origin cells read `needs_quantities` and their surcharge and review flags read `n/a` instead of guessing.

## Columns (44)

| Column | Description |
|--------|-------------|
| `hts_code` | 10-digit HTSUS statistical line, digits only (keep as text; leading zeros matter) |
| `hts` | Dotted form, e.g. `6109.10.00.04` |
| `description` | Full USITC hierarchy, levels joined with ` > ` |
| `product_group` | DutyOracle import group |
| `units` | Statistical units of quantity |
| `general_rate_mfn` | Column 1 general (MFN) rate as published |
| `special_rate` | Column 1 special rate with program codes |
| `column2_rate` | Column 2 rate |
| `rate_inherited_from` | Heading or subheading the rate is published on, when the 10-digit line inherits it |
| `ch99_<origin>_heading` | Chapter 99 heading assessed for that origin (`cn`, `mx`, `ca`, `vn`, `in`, `br`, `gb`, `de`, `jp`, `kr`). Empty when none applies |
| `ch99_<origin>_additional_duty` | Additional duty and its basis, e.g. `12.5% of customs value`, or `6.5% of customs value: raises the 3.5% column 1 rate to the 10% floor`. `none` = no additional duty; `needs_quantities` = specific or compound rate, not computed |
| `chapter99_surcharge_flag` | `Y` when any origin has an assessed Chapter 99 heading. The five flag columns below read `n/a` on `needs_quantities` lines |
| `section_301_china_review` | `Y` when the line needs a Section 301 China list heading (9903.88.xx) asserted |
| `section_301_brazil_note50_review` | `Y` when heading 9903.05.01 (U.S. note 50, 91 FR 45619) may apply to Brazil |
| `section_232_review` | `Y` when Section 232 (steel, aluminum, copper, vehicles and others) must be reviewed |
| `ad_cvd_quotas_preferences_review` | `Y` when antidumping/countervailing duty, quota or preference eligibility must be reviewed |
| `duty_stack_needs_quantities` | `Y` for specific or compound rates |
| `chapter99_cited_in_cbp_rulings` | Chapter 99 headings cited by CBP CROSS rulings indexed for this line |
| `chapter99_edition_check` | Result of DutyOracle's live check of the bundled Chapter 99 schedule against the USITC export (`verified_live`, or the headings that drifted) |
| `federal_register_refs` | Federal Register documents whose HTS triggers match this line |
| `assessed_entry_date` | Entry date the Chapter 99 assessment was computed for |
| `hts_edition` | HTSUS edition |
| `source_url`, `source_retrieved_at`, `source_sha256` | Provenance of the USITC payload this row was parsed from |
| `calculator_url` | Live landed-duty and Chapter 99 page on dutyoracle.com |

## Quick start

```python
import pandas as pd

df = pd.read_csv("us_hts_2026_chapter99_duty_matrix.csv", dtype={"hts_code": str})
# EU vs China extra duty for LED lamps
led = df[df.product_group == "LED lamps"][["hts", "general_rate_mfn", "ch99_cn_additional_duty", "ch99_de_additional_duty"]]
print(led.head())
```

```python
from datasets import load_dataset
ds = load_dataset("<hf-org>/us-hts-2026-chapter99-duty-matrix")   # after upload
```

## How it was built

`distribution/_tools/build_datasets.py` copies `bet_c_dutyoracle/data/dutyoracle.db` (296 HTS lines, 652 Chapter 99 headings, CBP rulings and Federal Register notices from official sources) and runs DutyOracle's production function `wedges.edition_diff_rows` once per origin. That function calls the same `studio.quote` duty engine that serves the site and the MCP tool `compute_landed_duty_stack`. Rows are joined on `hts_code`. Nothing is sampled, imputed or synthesized.

## Limitations

- **Research support, not customs brokerage.** Classification, origin, Section 301 China list headings, Section 232, AD/CVD, quotas, preference programs and exclusions require importer or licensed customs broker review. The review flags exist for exactly that.
- Coverage is 296 lines in 8 product groups, not the full HTSUS.
- Chapter 99 assessments are valid for the stated `assessed_entry_date`. Tariff actions change often: use `calculator_url` for a fresh, dated computation, or rebuild the dataset.
- Section 301 China list headings (9903.88.xx) are product-specific and are not auto-assessed. They are flagged.
- Germany represents the EU floor mechanism. Every EU member state uses the same heading and floor.

## Citation

```bibtex
@dataset{dutyoracle_hts_ch99_2026,
  title     = {US HTS 2026 x Chapter 99 Duty Matrix},
  author    = {{Play Rockets LLC}},
  publisher = {DutyOracle},
  year      = {2026},
  url       = {https://dutyoracle.com},
  note      = {Assessed entry date 2026-12-11; USITC HTSUS Revision 24 (2026)}
}
```

## Upload

```bash
pip install -U huggingface_hub
huggingface-cli login                       # token from a Play Rockets HF account, kept in your secret store
huggingface-cli repo create us-hts-2026-chapter99-duty-matrix --type dataset
cp DATASET_CARD_HUGGINGFACE.md /tmp/hf/README.md && cp us_hts_2026_chapter99_duty_matrix.csv /tmp/hf/
huggingface-cli upload <hf-org>/us-hts-2026-chapter99-duty-matrix /tmp/hf . --repo-type dataset
```

The Hugging Face repo needs this card saved as `README.md` at its root.
