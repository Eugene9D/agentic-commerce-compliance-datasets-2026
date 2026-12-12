# 2026 Top-100 Shopify & DTC Public Agent-Readiness Telemetry Benchmark

- **Live Interactive Leaderboard & Re-Scanner:** https://agentcartfix.com/leaderboard
- **Machine-Readable JSON Feed (CC BY 4.0):** https://agentcartfix.com/v1/leaderboard.json
- **Multi-Variant Google Merchant Center x Shopify CSV Reconciler:** https://agentcartfix.com/reconcile
- **Feed Agency Diagnostic ($149 Multi-Variant GMC Discrepancy Audit / $499 10-Store Portfolio):** https://agentcartfix.com/agency

## Scope & Methodology (Public HTTP GET Telemetry Only)
Records deterministic non-browser HTTP GET responses on public storefront URLs (`/robots.txt`, `/products.json` with automatic `www.` host resolution, `/llms.txt`, and sampled PDP `application/ld+json` `Product` / `ProductGroup` graphs) at `2026-12-12T19:09:55Z`. Does not inspect private Google Merchant Center feeds or region-personalized browser sessions.

## Key Empirical Findings Across 100 Reachable Storefronts
- **Median Public Readiness Score:** `81.0 / 100`
- **Missing 1:1 Per-Variant JSON-LD Offer Parity:** **`31.0%`** of indexed storefronts fail to expose per-variant `Offer` price and stock parity matching `/products.json` variants (a leading root cause of Google Merchant Center variant price/availability disapprovals).
- **Non-Browser Redirect / Zero-Schema Strip:** **`8.0%`** redirect non-browser HTTP GET requests onto regional or headless shells serving `0` `Product` JSON-LD blocks (`35/100`).

### Top 10 Public Storefront Scores
| Rank | Brand | Category | Score | Primary Public HTTP Telemetry Finding |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Outdoor Voices** (`outdoorvoices.com`) | Activewear & Apparel | **95/100** | All sampled checks pass: crawlers allowed, catalog public, PDP offers match each variant, llms.txt present. |
| 2 | **Vessi** (`vessi.com`) | Footwear | **95/100** | Variant offer parity: 6 of 7 variants on /products/womens-alta-high-top-dune-beige have no own JSON-LD Offer with matching price and stock (6 no offer). |
| 3 | **Ghost Lifestyle** (`ghostlifestyle.com`) | Health & Supplements | **92/100** | missing_description on 3 of 3 sampled PDPs: No description in structured data; agents lack text to match shopper intent. |
| 4 | **Alo Yoga** (`aloyoga.com`) | Activewear & Apparel | **91/100** | Variant offer parity: 7 of 7 variants on /products/u3056r-wool-cashmere-new-class-1-4-zip-pullover-oatmeal-heather-mens have no own JSON-LD Offer with matching price and stock (7 no offer). |
| 5 | **Backbone** (`playbackbone.com`) | Gear & Accessories | **91/100** | missing_shipping_details on 3 of 3 sampled PDPs: No OfferShippingDetails; agents cannot state delivery cost or time. |
| 6 | **Nomad Goods** (`www.nomadgoods.com`) | Gear & Accessories | **91/100** | Variant offer parity: 1 of 1 variants on /products/titanium-band46-49mm-blk-hw-v3-black have no own JSON-LD Offer with matching price and stock (1 no offer). |
| 7 | **Stanley** (`stanley1913.com`) | Home & Living | **91/100** | missing_shipping_details on 2 of 2 sampled PDPs: No OfferShippingDetails; agents cannot state delivery cost or time. |
| 8 | **Momentous** (`livemomentous.com`) | Health & Supplements | **90/100** | missing_product_identifier on 2 of 3 sampled PDPs: No GTIN and no MPN; the SKU cannot be matched to a known product and is down-ranked. |
| 9 | **Beardbrand** (`beardbrand.com`) | Beauty & Skincare | **88/100** | missing_product_identifier on 3 of 3 sampled PDPs: No GTIN and no MPN; the SKU cannot be matched to a known product and is down-ranked. |
| 10 | **Birdies** (`birdies.com`) | Footwear | **88/100** | missing_return_policy on 3 of 3 sampled PDPs: No MerchantReturnPolicy markup; agents cannot state return terms. |

### Bottom 10 Public Storefront Scores (Headless Redirect / Missing JSON-LD Cluster)
| Rank | Brand | Category | Score | Primary Public HTTP Telemetry Finding |
| :--- | :--- | :--- | :--- | :--- |
| 91 | **Transparent Labs** (`transparentlabs.com`) | Health & Supplements | **69/100** | 1 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET after a redirect. |
| 92 | **Boll & Branch** (`bollandbranch.com`) | Home & Living | **55/100** | Variant offer parity: 3 of 3 variants on /products/2-free-turkish-ultra-plush-bath-towels-slippers-set-white_ have no own JSON-LD Offer with matching price and stock (3 no offer). |
| 93 | **Branch Basics** (`branchbasics.com`) | Home & Living | **52/100** | 2 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET. |
| 94 | **Kosas** (`kosas.com`) | Beauty & Skincare | **45/100** | Variant offer parity: 1 of 1 variants on /products/lit-from-within-set have no own JSON-LD Offer with matching price and stock (1 no offer). |
| 95 | **Brooklinen** (`brooklinen.com`) | Home & Living | **35/100** | 3 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET after a redirect. |
| 96 | **Drop** (`drop.com`) | Gear & Accessories | **35/100** | 1 of 1 sampled PDPs serve no Product JSON-LD to a non-browser GET. |
| 97 | **Frida** (`frida.com`) | Home & Living | **35/100** | 3 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET. |
| 98 | **Gymshark** (`gymshark.com`) | Activewear & Apparel | **35/100** | 3 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET after a redirect. |
| 99 | **Huel** (`www.huel.com`) | Health & Supplements | **35/100** | 3 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET after a redirect. |
| 100 | **Vincero** (`vincerowatches.com`) | Gear & Accessories | **35/100** | 3 of 3 sampled PDPs serve no Product JSON-LD to a non-browser GET after a redirect. |
