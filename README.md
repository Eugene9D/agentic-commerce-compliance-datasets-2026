# Open Agentic Commerce, Trade Tariff & Contractor Compliance Datasets (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-20c997.svg)](https://creativecommons.org/licenses/by/4.0/)
[![MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-Verified-4875ff)](https://registry.modelcontextprotocol.io)

Three machine-readable, zero-synthetic reference datasets exported directly from official US government schedules and deterministic production validators operated by **Play Rockets LLC**:

1. **`us_hts_2026_chapter99_duty_matrix.csv`** (`2,960` rows: `296` USITC 2026 Rev. 7 10-digit HTS lines x `10` major origin countries with Column 1 MFN rates, Chapter 99 Section 301/232 surcharges, CBP CROSS ruling citations, Federal Register references, and live calculator URLs on [https://dutyoracle.com](https://dutyoracle.com)).
2. **`shopify_ai_shopping_schema_defects_2026.json`** (`42` structured e-commerce `schema.org/Product` JSON-LD, Google Merchant Center variant price-mismatch, and AI-shopping feed defect specifications with machine-checkable predicates and before/after Liquid/JSON-LD patterns from [https://agentcartfix.com/directory](https://agentcartfix.com/directory)).
3. **`florida_construction_dbpr_classification_guide_2026.json`** (Privacy-safe aggregate statistics across `264,985` official Florida DBPR construction licensee records spanning `29` occupation codes, active vs suspended/probation rates per 1,000, 90-day renewal exposure, and county building-permit CSV reconciliation schemas from [https://entitywitness.com/permits](https://entitywitness.com/permits)).

---

## Live APIs, Official MCP Servers & Google Sheets Formulas

| Dataset | Production Web Tool | Streamable HTTP MCP | Google Sheets `=IMPORTDATA()` Formula |
|---------|---------------------|---------------------|---------------------------------------|
| **Shopify AI-Shopping Schema Defects** | [agentcartfix.com](https://agentcartfix.com) | `https://agentcartfix.com/mcp` | `=IMPORTDATA("https://agentcartfix.com/v1/sheets/audit?domain=allbirds.com")` |
| **FL DBPR & US Vendor Compliance** | [entitywitness.com](https://entitywitness.com) | `https://entitywitness.com/mcp` | `=IMPORTDATA("https://entitywitness.com/v1/sheets/license?fl=CCC1337506")` |
| **2026 USITC HTS x Chapter 99 Matrix** | [dutyoracle.com](https://dutyoracle.com) | `https://dutyoracle.com/mcp` | `=IMPORTDATA("https://dutyoracle.com/v1/sheets/duty?hts=8507600010&origin=CN&value=10000")` |

## License & Citation (`CC BY 4.0`)

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Attribute **Play Rockets LLC** with a link to the corresponding source platform (`https://dutyoracle.com`, `https://agentcartfix.com`, or `https://entitywitness.com`).


## New (v1.1.0): 2026 Top-100 Shopify & DTC Public Agent-Readiness Telemetry Dataset
- **Files:** `shopify-top100-telemetry-2026/leaderboard_top100_2026.csv` & `.json`
- **Live Explorer:** https://agentcartfix.com/leaderboard
- **Agency GMC Variant Diagnostic:** https://agentcartfix.com/agency
- **Key Finding:** `31.0%` missing per-variant JSON-LD Offer parity; `8.0%` stripping Product JSON-LD on headless/regional redirect.
