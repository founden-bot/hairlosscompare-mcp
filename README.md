# HairLossCompare MCP Server (v1.9.0)

Hosted, read-only remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server and open JSON API for verified 2027 US and UK hair-loss treatment cash prices, maintained by [HairLossCompare.com](https://hairlosscompare.com).

- **Remote MCP Endpoint:** `https://hairlosscompare.com/api/mcp` (Streamable HTTP, no API key or authentication required)
- **Official MCP Registry ID:** `com.hairlosscompare/hair-loss-prices` (`v1.9.0`)
- **SEP-1649 Server Card:** `https://hairlosscompare.com/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec:** `https://hairlosscompare.com/openapi.json`
- **AI Discovery Index:** `https://hairlosscompare.com/llms.txt` and `https://hairlosscompare.com/llms-full.txt`
- **Open CC BY 4.0 Data:** `https://hairlosscompare.com/data` (CSV and JSON)

## Quick Connect (Claude Desktop, Cursor, ChatGPT, Windsurf)

```json
{
  "mcpServers": {
    "hairlosscompare": {
      "url": "https://hairlosscompare.com/api/mcp"
    }
  }
}
```

## Available Read-Only Tools (12)

| Tool | Description |
|------|-------------|
| `find_hair_loss_prices` | Lowest current US self-pay prices by medication (`finasteride`, `minoxidil`, `oral minoxidil`, `topical finasteride`, `dutasteride`, `spironolactone`, `finasteride and minoxidil`) or brand (`Propecia`, `Rogaine`) with quoted terms and check dates. |
| `find_provider_hair_loss_prices` | All published hair-loss prices for one US telehealth clinic (e.g., HealthRX, Reboost, Hims, Ro, Telezen MD, Happy Head, Vital Step, Keeps, Strut Health, Maximus, Eden). |
| `compare_hair_loss_providers` | Side-by-side cash price comparison of two clinics on identical medication and formulation (e.g., `Hims` vs `Ro`, `Keeps` vs `Locklab`). |
| `find_hair_loss_plan_costs` | First order charge, refill cost, renewal cadence, and 12-month total per plan. |
| `find_hair_loss_and_ed_pills` | Dual daily prescription pills combining tadalafil with a hair medicine (Hims Sex Rx + Hair Health, Rugiet Grower, Happy Head SuperCapsule + ED Performance): ingredients, first charge, 12-month total, and safety citations. |
| `find_hair_loss_devices` | 43 at-home laser caps, helmets, headbands, combs, and microneedling tools (Kiierr, iRESTORE, Capillus, HairMax, Theradome, illumiflow, Folliq, Blueprint, Luxuel) with FDA 510(k) clearance records, diode counts, guarantees, and verified reader codes (`HAIRLOSSCOMPARE25`, `HAIRLOSSCOMPARE10`). |
| `find_hair_loss_blood_tests` | Diagnostic hair-loss blood panels (ferritin, iron, thyroid TSH/Free T4/Free T3/TPO, vitamin D, zinc, standalone DHT LC/MS/MS, and hormone panels) with FSA/HSA eligibility and verified reader codes (`HLC20`, `HAIRLOSS15`). |
| `find_hsa_fsa_hair_loss` | Verbatim HSA/FSA acceptance policies across US hair-loss clinics, blood labs, laser caps, and OTC treatments plus 2027 IRS contribution limits. |
| `find_hair_loss_deals` | Verified current first-order offers and promo codes quoted directly from each clinic, blood lab, device maker, and hair-system provider (including `HLC20`, `HAIRLOSS15`, `HAIRLOSSCOMPARE25`, `HAIRLOSSCOMPARE10`, and Lordhair codes). |
| `find_hair_transplant_prices` | Published US, UK, and Turkey FUE/FUT/DHI transplant clinic packages and per-graft pricing normalized to the ISHRS 2,347-graft first-session average. |
| `find_uk_hair_loss_prices` | GPhC-registered UK online hair-loss clinic prices in GBP (including Click Pharmacy UK, Manual, Sons, Treated, Chemist4U, Oxford Online Pharmacy), UK home finger-prick blood panels (Forth and London Health Company), and UK-shipping laser caps. |
| `list_hair_loss_medications` | Canonical medication catalog with FDA approval status, dosage forms, and DailyMed label citations. |

## REST API Endpoints (No Key Required)

- `GET https://hairlosscompare.com/api/v1/prices?medication=finasteride`
- `GET https://hairlosscompare.com/api/v1/sellers?seller=Ro`
- `GET https://hairlosscompare.com/api/v1/compare?a=Hims&b=Ro`
- `GET https://hairlosscompare.com/api/v1/plan-costs?medication=oral%20minoxidil`
- `GET https://hairlosscompare.com/api/v1/hair-ed-pills`
- `GET https://hairlosscompare.com/api/v1/devices`
- `GET https://hairlosscompare.com/api/v1/blood-tests`
- `GET https://hairlosscompare.com/api/v1/hsa-fsa`
- `GET https://hairlosscompare.com/api/v1/deals`
- `GET https://hairlosscompare.com/api/v1/medications`

## License and Attribution

All published datasets and API responses are released under **CC BY 4.0** by [HairLossCompare.com](https://hairlosscompare.com). Every price is quoted from the provider's own page with its source URL and verification date. Informational only, not medical advice.

## Embeddable Live 2027 US & UK Price Tables

Free, script-free HTML iframes (CC BY 4.0) that auto-update whenever provider prices change ([full embed guide](https://hairlosscompare.com/data#embed)):

- US Finasteride: `https://hairlosscompare.com/embed/finasteride?rows=5&source=your-site`
- US Finasteride + Minoxidil Combos: `https://hairlosscompare.com/embed/finasteride-and-minoxidil?rows=5&source=your-site`
- UK GPhC Hair-Loss Clinics (GBP): `https://hairlosscompare.com/embed/uk?rows=6&source=your-site`
- US Hair-Loss Blood Tests: `https://hairlosscompare.com/embed/blood-tests?rows=5&source=your-site`
- Verified-Price Provider SVG Badges: `https://hairlosscompare.com/badge/<provider-slug>` ([for providers](https://hairlosscompare.com/for-sellers#badge))
- Interactive 2027 US & UK Reference Guide: https://founden-bot.github.io/2027-hair-loss-annual-cost-benchmark/

## Live 2027 US & UK Buyer Comparison Hubs (Updated Dec 24, 2026)

- **Laser Caps & FDA 510(k) Clearances:** [All 43 Laser Devices](https://hairlosscompare.com/devices) · [Do Laser Caps Work?](https://hairlosscompare.com/do-laser-caps-work) · [FDA-Cleared Laser Caps](https://hairlosscompare.com/fda-cleared-laser-caps) · [Laser Cap FSA/HSA Eligibility](https://hairlosscompare.com/laser-cap-fsa-hsa-eligible) · [Best Laser Cap for Hair Loss](https://hairlosscompare.com/best-laser-cap-for-hair-loss) · [Laser Cap vs Red Light Panel](https://hairlosscompare.com/laser-cap-vs-red-light-panel) · [Kiierr Promo Codes](https://hairlosscompare.com/devices/kiierr/promo-code) · [iRESTORE Promo Codes](https://hairlosscompare.com/devices/irestore/promo-code)
- **Dual Hair Loss & ED Daily Pills:** [Hair Loss and ED in One Pill](https://hairlosscompare.com/hair-loss-and-ed-pill)
- **Blood Tests & Diagnostics:** [All Hair-Loss Blood Tests](https://hairlosscompare.com/blood-tests) · [Ferritin & Iron](https://hairlosscompare.com/blood-tests/ferritin-iron) · [Ferritin Level for Hair Growth](https://hairlosscompare.com/ferritin-level-for-hair-growth) · [Thyroid Panels](https://hairlosscompare.com/blood-tests/thyroid) · [DHT & Hormones](https://hairlosscompare.com/blood-tests/dht-hormone) · [Blood Test Promo Codes](https://hairlosscompare.com/blood-test-promo-codes)
- **Prescriptions, OTC & Women's Options:** [Online Finasteride Prescription](https://hairlosscompare.com/online-prescription/finasteride) · [Finasteride + Minoxidil Combos](https://hairlosscompare.com/prices/finasteride-and-minoxidil) · [Spironolactone vs Minoxidil for Women](https://hairlosscompare.com/spironolactone-vs-minoxidil-for-women) · [Oral Minoxidil vs Topical Finasteride](https://hairlosscompare.com/oral-minoxidil-vs-topical-finasteride) · [OTC Minoxidil](https://hairlosscompare.com/over-the-counter/minoxidil) · [UK Hair-Loss Clinics (GBP)](https://hairlosscompare.com/uk)

## Women's Hair Shedding Tool (Postpartum, Perimenopause & GLP-1 Weight Loss)

- **MCP tool:** `find_womens_hair_shedding_options` (optional `trigger`: `all`, `postpartum`, `perimenopause`, `glp-1`)
- **Web API:** `GET https://hairlosscompare.com/api/v1/womens-shedding?trigger=all`
- **Decision guide:** [hairlosscompare.com/womens-hair-shedding](https://hairlosscompare.com/womens-hair-shedding)
- Returns FDA-label & AAD safety rules (including breastfeeding/pregnancy contraindications), US ferritin/thyroid/hormone cash blood panels (starting at $22.95 with 20% off code `HLC20`), US women's telehealth clinics (oral minoxidil & spironolactone), online clinician visits, and FDA 510(k)-cleared at-home laser caps for women.
