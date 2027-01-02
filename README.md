# HairLossCompare MCP Server (v1.13.0)

Hosted, read-only remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server and open JSON API for verified 2027 US and UK hair-loss treatment cash prices, maintained by [HairLossCompare.com](https://hairlosscompare.com).

- **Remote MCP Endpoint:** `https://hairlosscompare.com/api/mcp` (Streamable HTTP, no API key or authentication required)
- **Official MCP Registry ID:** `com.hairlosscompare/hair-loss-prices` (`v1.13.0`)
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

## Compare two devices or two subscriptions

[Use the price comparison skill](skills/compare-hair-loss-costs/SKILL.md) with an assistant that supports Agent Skills. It lists exact device IDs and quarterly product names. It can also use the public API when MCP is unavailable.

```sh
gemini skills install https://github.com/founden-bot/hairlosscompare-mcp.git --path skills/compare-hair-loss-costs --scope workspace
```

For a smaller set of eight tools, connect to `https://hairlosscompare.com/api/mcp/` followed by `claude`, `perplexity`, `gemini`, `grok` or `cursor`. These connectors use the short names below.

- **“HairMax Ultima 12 or Actonis 18? What do I pay for the extra lasers, and is the weekly time different?”** Pass `{"models":"hairmax-ultima-12,hairmax-actonis-18"}` to `find_hair_loss_devices` (short name `find_laser_devices`). Use the returned model IDs to label each price. Cite `comparison.guide_page` for payment policies when present, and `comparison.page` for stores.
- **“Ro or Happy Head for oral minoxidil? Which costs less after the first refill?”** Pass `{"provider_a":"Ro","provider_b":"Happy Head"}` to `compare_hair_loss_providers` (short name `compare_providers`). Look under `quarterly_comparisons` for the medicine and billing term. If absent, compare `find_plan_costs` for each seller on the short connector. An estimate stays an estimate, and a missing charge stays unknown.

### Live examples

- [HairMax Ultima 12 vs Actonis 18](https://hairlosscompare.com/api/v1/devices?models=hairmax-ultima-12,hairmax-actonis-18&source=github-mcp)
- [HairMax Ultima 12 vs LaserBand 41](https://hairlosscompare.com/api/v1/devices?models=hairmax-ultima-12,hairmax-laserband-41&source=github-mcp)
- [HairMax LaserBand 82 vs Theradome PRO LH80](https://hairlosscompare.com/api/v1/devices?models=hairmax-laserband-82,theradome-pro-lh80&source=github-mcp)
- [HairMax Lumina 272 vs iRESTORE Elite](https://hairlosscompare.com/api/v1/devices?models=hairmax-lumina-272,irestore-elite&source=github-mcp)
- [Kiierr 272 Premier vs illumiflow 272 Pro](https://hairlosscompare.com/api/v1/devices?models=kiierr-272-premier,illumiflow-272&source=github-mcp)
- [Kiierr 312 DualWave vs illumiflow 312 DualWave](https://hairlosscompare.com/api/v1/devices?models=kiierr-312-dualwave,illumiflow-312-dualwave&source=github-mcp)
- [Kiierr 272 Premier vs iRESTORE Professional](https://hairlosscompare.com/api/v1/devices?models=kiierr-272-premier,irestore-professional&source=github-mcp)
- [iRESTORE Professional vs CurrentBody Helmet](https://hairlosscompare.com/api/v1/devices?models=irestore-professional,currentbody-led-hair-growth-helmet&source=github-mcp)
- [iRESTORE Professional vs Theradome EVO LH40](https://hairlosscompare.com/api/v1/devices?models=irestore-professional,theradome-evo-lh40&source=github-mcp)
- [Capillus PRO vs iRESTORE Professional](https://hairlosscompare.com/api/v1/devices?models=capillus-pro,irestore-professional&source=github-mcp)
- [illumiflow 272 Pro vs iRESTORE Elite](https://hairlosscompare.com/api/v1/devices?models=illumiflow-272,irestore-elite&source=github-mcp)
- [Blueprint 302 Laser Cap vs iRESTORE Elite](https://hairlosscompare.com/api/v1/devices?models=blueprint-302-laser-cap,irestore-elite&source=github-mcp)
- [iRESTORE Elite vs HigherDOSE Red Light Hat](https://hairlosscompare.com/api/v1/devices?models=irestore-elite,higherdose-red-light-hat&source=github-mcp)

Look up quarterly subscriptions by clinic and check the first charge, refill price and excluded fees.

[Hims](https://hairlosscompare.com/api/v1/plan-costs?seller=Hims&limit=25&source=github-mcp) · [Ro](https://hairlosscompare.com/api/v1/plan-costs?seller=Ro&limit=25&source=github-mcp) · [Keeps](https://hairlosscompare.com/api/v1/plan-costs?seller=Keeps&limit=25&source=github-mcp) · [Happy Head](https://hairlosscompare.com/api/v1/plan-costs?seller=Happy%20Head&limit=25&source=github-mcp) · [Wisp](https://hairlosscompare.com/api/v1/plan-costs?seller=Wisp&limit=25&source=github-mcp)

## Available Read-Only Tools (17)

| Tool | Description |
|------|-------------|
| `compare_clinic_switch_and_stepup_2027` | Compare 127 verified US clinic plans across 21 active clinics by ongoing monthly renewal cost, non-lock-in flexibility, and step-up paths (single finasteride to oral/topical combo or dutasteride). |
| `compare_oral_vs_topical_2027` | Compare first-year and renewal costs by treatment form, including published shipping and visit charges. |
| `calculate_hair_loss_treatment_cost` | First-day payment, refill price, 3-month total, 12-month total (360 days for 25-day bottles), and payment count across every US clinic for men's (`finasteride`, `oral-minoxidil`, `scalp`, `one-pill`, `dutasteride`) and women's (`women-oral-minoxidil`, `women-spironolactone`, `women-both`, `women-scalp`) treatments. |
| `find_hair_loss_prices` | Lowest current US self-pay prices by medication (`finasteride`, `minoxidil`, `oral minoxidil`, `topical finasteride`, `dutasteride`, `spironolactone`, `finasteride and minoxidil`) or brand (`Propecia`, `Rogaine`) with quoted terms and check dates. |
| `find_provider_hair_loss_prices` | All published hair-loss prices for one US telehealth clinic (e.g., HealthRX, Reboost, Hims, Ro, Telezen MD, Happy Head, Vital Step, Keeps, Strut Health, Maximus, Eden). |
| `compare_hair_loss_providers` | Side-by-side cash price comparison of two clinics on identical medication and formulation (e.g., `Hims` vs `Ro`, `Keeps` vs `Locklab`). |
| `find_hair_loss_plan_costs` | First order charge, refill cost, renewal cadence, and 12-month total per plan. |
| `compare_mens_2027_annual_costs` | Year 1 intro vs Year 2+ ongoing 12-month renewal switching math for US men across oral minoxidil, topical finasteride + minoxidil, dutasteride, and generic finasteride vs local pharmacy + doctor visits. |
| `find_womens_hair_shedding_options` | Dermatologist-backed options and FDA/AAD safety rules for US women with postpartum, perimenopause, or GLP-1 weight-loss shedding (ferritin/thyroid blood panels, women's telehealth clinics, clinician visits, and FDA-cleared laser caps). |
| `find_hair_loss_and_ed_pills` | Dual daily prescription pills combining tadalafil with a hair medicine (Hims Sex Rx + Hair Health, Rugiet Grower, Happy Head SuperCapsule + ED Performance): ingredients, first charge, 12-month total, and safety citations. |
| `find_hair_loss_devices` | At-home laser caps, helmets, headbands, combs, and microneedling tools (Kiierr, iRESTORE, Capillus, HairMax, Theradome, illumiflow, Folliq, Blueprint, Luxuel) with FDA 510(k) clearance records, diode counts, guarantees, and verified reader codes (`HAIRLOSSCOMPARE25`, `HAIRLOSSCOMPARE10`). |
| `find_hair_loss_blood_tests` | Diagnostic hair-loss blood panels (ferritin, iron, thyroid TSH/Free T4/Free T3/TPO, vitamin D, zinc, standalone DHT LC/MS/MS, and hormone panels) with FSA/HSA eligibility and verified reader codes (`HLC20`, `HAIRLOSS15`). |
| `find_hsa_fsa_hair_loss` | Verbatim HSA/FSA acceptance policies across US hair-loss clinics, blood labs, laser caps, and OTC treatments plus 2027 IRS contribution limits. |
| `find_hair_loss_deals` | Verified current first-order offers and promo codes quoted directly from each clinic, blood lab, device maker, and hair-system provider (including `HLC20`, `HAIRLOSS15`, `HAIRLOSSCOMPARE25`, `HAIRLOSSCOMPARE10`, and Lordhair codes). |
| `find_hair_transplant_prices` | Published US, UK, and Turkey FUE/FUT/DHI transplant clinic packages and per-graft pricing normalized to the ISHRS 2,347-graft first-session average. |
| `find_uk_hair_loss_prices` | GPhC-registered UK online hair-loss clinic prices in GBP (including Click Pharmacy UK, Manual, Sons, Treated, Chemist4U, Oxford Online Pharmacy), UK home finger-prick blood panels (Forth and London Health Company), and UK-shipping laser caps. |
| `list_hair_loss_medications` | Canonical medication catalog with FDA approval status, dosage forms, and DailyMed label citations. |

## REST API Endpoints (No Key Required)

- `GET https://hairlosscompare.com/api/v1/oral-vs-topical-2027`
- `GET https://hairlosscompare.com/api/v1/treatment-cost?treatment=finasteride` (or `?who=women&sort_by=12_months`)
- `GET https://hairlosscompare.com/api/v1/prices?medication=finasteride`
- `GET https://hairlosscompare.com/api/v1/sellers?seller=Ro`
- `GET https://hairlosscompare.com/api/v1/compare?a=Hims&b=Ro`
- `GET https://hairlosscompare.com/api/v1/plan-costs?medication=oral%20minoxidil`
- `GET https://hairlosscompare.com/api/v1/mens-2027-annual-costs?regimen=all`
- `GET https://hairlosscompare.com/api/v1/womens-shedding?trigger=all`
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

## Live 2027 US & UK Buyer Comparison Hubs

- **Interactive 12-Month Cost Calculator & Switch Guides:** [Hair Loss Treatment Cost Calculator (Men & Women)](https://hairlosscompare.com/hair-loss-treatment-cost-calculator) · [2027 Men's 12-Month Renewal Costs](https://hairlosscompare.com/mens-2027-hair-loss-cost) · [Switching From Finasteride to Dutasteride](https://hairlosscompare.com/switching-from-finasteride-to-dutasteride) · [Ro Finasteride Review](https://hairlosscompare.com/ro-finasteride-review) · [Ro Oral Minoxidil Review](https://hairlosscompare.com/ro-oral-minoxidil-review) · [Ro Hair Loss Products](https://hairlosscompare.com/ro-hair-loss-products)
- **Women's Hair Shedding & Thinning:** [Women's Hair Shedding Guide (Postpartum, Perimenopause & GLP-1)](https://hairlosscompare.com/womens-hair-shedding) · [Every Women's Hair-Loss Price](https://hairlosscompare.com/prices/for-women) · [Spironolactone vs Minoxidil for Women](https://hairlosscompare.com/spironolactone-vs-minoxidil-for-women) · [Women's Blood Tests](https://hairlosscompare.com/blood-tests/women)
- **Laser Caps & FDA 510(k) Clearances:** [Compare devices](https://hairlosscompare.com/devices) · [Do Laser Caps Work?](https://hairlosscompare.com/do-laser-caps-work) · [FDA-Cleared Laser Caps](https://hairlosscompare.com/fda-cleared-laser-caps) · [Laser Cap FSA/HSA Eligibility](https://hairlosscompare.com/laser-cap-fsa-hsa-eligible) · [Best Laser Cap for Hair Loss](https://hairlosscompare.com/best-laser-cap-for-hair-loss) · [Laser Cap vs Red Light Panel](https://hairlosscompare.com/laser-cap-vs-red-light-panel) · [Kiierr Promo Codes](https://hairlosscompare.com/devices/kiierr/promo-code) · [iRESTORE Promo Codes](https://hairlosscompare.com/devices/irestore/promo-code)
- **Dual Hair Loss & ED Daily Pills:** [Hair Loss and ED in One Pill](https://hairlosscompare.com/hair-loss-and-ed-pill)
- **Blood Tests & Diagnostics:** [All Hair-Loss Blood Tests](https://hairlosscompare.com/blood-tests) · [Ferritin & Iron](https://hairlosscompare.com/blood-tests/ferritin-iron) · [Ferritin Level for Hair Growth](https://hairlosscompare.com/ferritin-level-for-hair-growth) · [Thyroid Panels](https://hairlosscompare.com/blood-tests/thyroid) · [DHT & Hormones](https://hairlosscompare.com/blood-tests/dht-hormone) · [Blood Test Promo Codes](https://hairlosscompare.com/blood-test-promo-codes)
- **Prescriptions, OTC & UK Clinics:** [Online Finasteride Prescription](https://hairlosscompare.com/online-prescription/finasteride) · [Finasteride + Minoxidil Combos](https://hairlosscompare.com/prices/finasteride-and-minoxidil) · [Oral Minoxidil vs Topical Finasteride](https://hairlosscompare.com/oral-minoxidil-vs-topical-finasteride) · [OTC Minoxidil](https://hairlosscompare.com/over-the-counter/minoxidil) · [UK Hair-Loss Clinics (GBP)](https://hairlosscompare.com/uk)
## Latest 2027 US Benchmarks & Open Visual Assets (26 Dec 2026)

- **2027 US Cash-Pay Benchmark Report (HTML, CC BY 4.0):** [founden-bot.github.io/hair-loss-prices/2027-us-hair-loss-benchmark.html](https://founden-bot.github.io/hair-loss-prices/2027-us-hair-loss-benchmark.html) covering Hims/Keeps Year 2 renewal traps vs no-membership-fee switchers (including Gimme Care across all 50 states), oral minoxidil vs topical finasteride annual cost math, and women's postpartum/perimenopause/GLP-1 shedding labs & spironolactone clinic prices.
- **No-Membership-Fee US Telehealth Hub:** [hairlosscompare.com/prices/no-membership-fee](https://hairlosscompare.com/prices/no-membership-fee) (90+ plans stating `$0` separate membership fee, including Gimme Care, HealthRX, Reboost, Join Luma, Vital Step) and [Gimme Care prices](https://hairlosscompare.com/providers/gimme-care).
- **Underserved High-Intent Comparison Hubs:** [Women's hair shedding (postpartum, perimenopause & GLP-1)](https://hairlosscompare.com/womens-hair-shedding), [Spironolactone for women](https://hairlosscompare.com/prices/spironolactone), [Oral minoxidil vs topical finasteride](https://hairlosscompare.com/oral-minoxidil-vs-topical-finasteride), [2027 men's 12-month renewal costs](https://hairlosscompare.com/mens-2027-hair-loss-cost), [12-month treatment cost calculator](https://hairlosscompare.com/hair-loss-treatment-cost-calculator), and [US Spanish hub (/es)](https://hairlosscompare.com/es).
- **17 Live Visual Price-Gap PNG Charts & RSS Feed:** [hairlosscompare.com/data#visual-charts](https://hairlosscompare.com/data#visual-charts) · RSS: `https://hairlosscompare.com/pin/feed.xml` · Zenodo latest DOI: [10.5281/zenodo.25645203](https://doi.org/10.5281/zenodo.25645203) (concept DOI `10.5281/zenodo.24548073`).

## Standalone 2027 Open-Web Price Benchmarks (Updated 26 Dec 2026)
- [2027 US Cash-Pay Finasteride & Oral Minoxidil Clinic Prices (49 Clinics, 257 Quotes)](https://founden-bot.github.io/2027-hair-loss-annual-cost-benchmark/benchmarks/2027-us-finasteride-oral-minoxidil-cash-prices.html) · Live: https://hairlosscompare.com/mens-2027-hair-loss-cost
- [2027 Women's Hair Shedding, Oral Minoxidil, Spironolactone & Blood-Test Benchmark](https://founden-bot.github.io/2027-hair-loss-annual-cost-benchmark/benchmarks/2027-womens-hair-shedding-oral-minoxidil-spironolactone.html) · Live: https://hairlosscompare.com/womens-hair-shedding
- [2027 FDA-Cleared Hair-Loss Laser Caps & 510(k) Price Benchmark (46 Devices)](https://founden-bot.github.io/2027-hair-loss-annual-cost-benchmark/benchmarks/2027-fda-cleared-laser-caps-510k-benchmark.html) · Live: https://hairlosscompare.com/fda-cleared-laser-caps
- Interactive 12-Month Cost Calculator: https://hairlosscompare.com/hair-loss-treatment-cost-calculator

## 2027 Interactive Calculators, 8-Slide PDF Deck & Open-Web Benchmarks (26 Dec 2026)

- **8-Slide 2027 US Hair-Loss & FDA Laser Cap Benchmark Deck:** [SpeakerDeck (DR 89)](https://speakerdeck.com/hairlosscompare/2027-us-hair-loss-price-benchmark-hairlosscompare) · [GitHub Pages PDF](https://founden-bot.github.io/hair-loss-prices/2027-us-hair-loss-price-benchmark.pdf)
- **Free Interactive 2027 12-Month Cost Calculators:** [HairLossCompare Calculator](https://hairlosscompare.com/hair-loss-treatment-cost-calculator) · [itch.io HTML5 Tool](https://hairlosscompare.itch.io/2027-hair-loss-cost-calculator) · [CodePen Live Calculator](https://codepen.io/hairlosscompare/pen/jEmgjBZ) · [Hugging Face Space](https://huggingface.co/spaces/hairlosscompare/us-hair-loss-prices)
- **Standalone 2027 Cash-Price Benchmarks (CC BY 4.0):** [GoodRx Finasteride vs. Online Clinics](https://founden-bot.github.io/hair-loss-prices/2027-goodrx-finasteride-vs-online-clinics.html) · [FDA Laser Caps vs. Nutrafol Cost Math](https://founden-bot.github.io/hair-loss-prices/2027-laser-cap-vs-nutrafol-cost-benchmark.html) · [Figshare DOI 10.6084/m9.figshare.35495191](https://doi.org/10.6084/m9.figshare.35495191)
- **New 2027 Comparison Pages:** [Hims vs. Rugiet](https://hairlosscompare.com/hims-vs-rugiet) · [HairMax vs. Nutrafol](https://hairlosscompare.com/compare/hairmax-vs-nutrafol) · [Kiierr vs. Nutrafol](https://hairlosscompare.com/compare/kiierr-vs-nutrafol) · [iRESTORE vs. Nutrafol](https://hairlosscompare.com/compare/irestore-vs-nutrafol) · [Best Women's Hair-Loss Clinics](https://hairlosscompare.com/best/hair-loss-treatment-for-women)
- **January 2027 Research Report & Printable Price Sheet:** [January 2027 US Hair-Loss Price Report](https://hairlosscompare.com/blog/hair-loss-treatment-prices-january-2027) · [2027 Printable 1-Page Cash Price Sheet](https://hairlosscompare.com/cost/hair-loss-price-sheet) · [GoodRx Care vs. Cost Plus Drugs](https://hairlosscompare.com/providers/compare/goodrx-care-vs-cost-plus-drugs)

## Jan 2, 2027 US Refill-Switcher & Total-Cost Update (127 Verified Plans, 21 Active Clinics)

Use tool #17 `compare_clinic_switch_and_stepup_2027` or the keyless REST endpoints below to compare first-order charges, ongoing refill charges, renewal jumps, and non-lock-in plans for US buyers switching hair-loss clinics or stepping up from single-drug regimens in January 2027:

- **Clinic Switch & Step-Up Tool:** [Switch or Upgrade Hair-Loss Plan](https://hairlosscompare.com/switch-or-upgrade-hair-loss-plan?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) · JSON API: `GET https://hairlosscompare.com/api/v1/clinic-switch-stepup-2027` · CSV: `https://hairlosscompare.com/data/clinic-switch-refill-2027.csv`
- **2027 Total-Cost & Treatment-Fit Matcher:** [Hair Loss Treatment Cost Calculator](https://hairlosscompare.com/hair-loss-treatment-cost-calculator?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) · JSON API: `GET https://hairlosscompare.com/api/v1/treatment-fit-cost`
- **Side-by-Side Refill Billing Pages:** [All Clinic Billing Terms](https://hairlosscompare.com/providers/billing?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) · [Hims vs Keeps Finasteride](https://hairlosscompare.com/providers/billing/hims-vs-keeps-finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) · [Hims vs Ro Finasteride](https://hairlosscompare.com/providers/billing/hims-vs-ro-finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) · [Ro vs Happy Head Oral Minoxidil](https://hairlosscompare.com/providers/billing/ro-vs-happy-head-oral-minoxidil?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) · [One-Time Orders (No Subscription)](https://hairlosscompare.com/one-time-hair-loss-order?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite)

### Verified Jan 2, 2027 US Refill Benchmarks (First Order vs. Refill & 12-Month Ongoing Total)

| Medication / Track | Clinic | Supply Plan | First Charge | Ongoing Refill | Ongoing / Mo | 12-Mo Ongoing | Renews Higher? | Live Comparison |
|---|---|---|---:|---:|---:|---:|:---:|---|
| Oral Finasteride 1 mg | Ro | 12-month | $192 | $192 / 12 mo | $16.00 | $192 | No | [Finasteride Prices](https://hairlosscompare.com/prices/finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Finasteride 1 mg | Strut Health | 90-day (non-lock-in) | $49 | $49 / 90 d | $16.33 | $196 | No | [Finasteride Prices](https://hairlosscompare.com/prices/finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Finasteride 1 mg | Happy Head | 12-month | $202 | $202 / 12 mo | $16.83 | $202 | No | [Finasteride Prices](https://hairlosscompare.com/prices/finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Finasteride 1 mg | HealthRX | 12-month | $216 | $216 / 12 mo | $18.00 | $216 | No | [Finasteride Prices](https://hairlosscompare.com/prices/finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Finasteride 1 mg | Ro | 3-month (non-lock-in) | $21 | $60 / 3 mo | $20.00 | $240 | Yes | [Hims vs Ro Billing](https://hairlosscompare.com/providers/billing/hims-vs-ro-finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Finasteride 1 mg | Happy Head | 1-month (non-lock-in) | $20 | $20 / mo | $20.00 | $240 | No | [Happy Head vs Hims](https://hairlosscompare.com/providers/billing/happy-head-vs-hims-finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Finasteride 1 mg | Hims | 12-month / 3-month | $264 / $78 | $264 / $78 | $22.00 / $26.00 | $264 / $312 | No | [Hims vs Keeps Billing](https://hairlosscompare.com/providers/billing/hims-vs-keeps-finasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Minoxidil (Men) | Happy Head | 12-mo / 3-mo / 1-mo | $202 / $58 / $20 | $202 / $58 / $20 | $16.83–$20.00 | $202–$240 | No | [Minoxidil Prices](https://hairlosscompare.com/prices/minoxidil?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Minoxidil (Men) | Strut Health | 90-day (non-lock-in) | $55 | $55 / 90 d | $18.33 | $220 | No | [Minoxidil Prices](https://hairlosscompare.com/prices/minoxidil?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Minoxidil (Men) | Ro | 12-mo / 3-mo | $144 / $45 | $288 / $90 | $24.00 / $30.00 | $288 / $360 | Yes (2×) | [Ro vs Happy Head](https://hairlosscompare.com/providers/billing/ro-vs-happy-head-oral-minoxidil?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Minoxidil (Women) | Wisp | 3-month (non-lock-in) | $36 | $36 / 3 mo | $12.00 | $144 | No | [Women's Rx Prices](https://hairlosscompare.com/prices/for-women?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Dutasteride + Minoxidil | DoctorAdam | 3-month (non-lock-in) | $135 | $135 / 3 mo | $45.00 | $540 | No | [Dutasteride Prices](https://hairlosscompare.com/prices/dutasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Dutasteride 0.5 mg | RxSpan MD | 1-month (non-lock-in) | $59 | $59 / mo | $59.00 | $708 | No | [Dutasteride Prices](https://hairlosscompare.com/prices/dutasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Dutasteride SuperCapsule | Happy Head | 3-month (non-lock-in) | $49 | $201 / 3 mo | $67.00 | $804 | Yes (4.1×) | [Dutasteride Prices](https://hairlosscompare.com/prices/dutasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Dutasteride Formula | Strut Health | 1-month (non-lock-in) | $69 | $69 / mo | $69.00 | $828 | No | [Dutasteride Prices](https://hairlosscompare.com/prices/dutasteride?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Topical Fin + Min Combo | HealthRX | 3-month (non-lock-in) | $94 | $94 / 3 mo | $31.33 | $376 | No | [Fin + Min Combos](https://hairlosscompare.com/prices/finasteride-and-minoxidil?utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Fin + Min Combo | HealthRX | 3-month (non-lock-in) | $105 | $105 / 3 mo | $35.00 | $420 | No | [Switch or Upgrade](https://hairlosscompare.com/switch-or-upgrade-hair-loss-plan?mode=step-up&stepup=fin-to-oral-combo&utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Fin + Min Chewable | System Labs | 6-mo / 3-mo | $329 / $179 | $329 / $179 | $54.83 / $59.67 | $658 / $716 | No | [Switch or Upgrade](https://hairlosscompare.com/switch-or-upgrade-hair-loss-plan?mode=step-up&stepup=fin-to-oral-combo&utm_source=github_mcp&utm_medium=ai_skill&utm_campaign=jan2027_rx_refill_offsite) |

*Some of the links are from our partners. We might earn a commission if you click one. As an Amazon Associate, HairLossCompare earns from qualifying purchases.*

## January 2, 2027 US Cash-Pay Benchmarks (Live in `/api/mcp`)

- **Cash-pay hair-loss blood tests (no insurance):** Ferritin from **$22.95** (Ulta Lab Tests) and **$24** (CalaDX Quest); TSH from **$22.95** (Ulta); DHT from **$46** (CalaDX Labcorp); full shedding panels from **$98** (Ulta Thyroid & Ferritin 6-marker) and **$143** (CalaDX Women's Hair & Skin 13-marker). Live table: [HairLossCompare Blood Tests](https://hairlosscompare.com/blood-tests?utm_source=github_mcp&utm_medium=readme&utm_campaign=jan2027_buyer_pull_w5).
- **FDA 510(k) laser caps (cost per laser diode & returns):** Luxuel 272 **$699** ($2.57/diode, K261253), Folliq 352 **$999** ($2.84/diode, K253231, 90-day opened/used return with **$0 restocking fee** + free label), Blueprint 302 **$999** ($3.31/diode), Kiierr 272 Premier **$999** ($3.67/diode, 25% fee unless 7 monthly photos), Capillus PRO **$1,299**, HairMax 272 **$1,799**, Theradome PRO **$995**. Live table: [FDA-Cleared Laser Caps](https://hairlosscompare.com/fda-cleared-laser-caps?utm_source=github_mcp&utm_medium=readme&utm_campaign=jan2027_buyer_pull_w5).
- **US Rx cash-pay plans:** Low-dose oral minoxidil from **$25/mo** quarterly ($75/3 mo, $0 consult, 50 US states) at AgelessRx, plus Ro, Hims, Happy Head, and Strut Health. Live table: [Oral Minoxidil Comparison](https://hairlosscompare.com/online-prescription/oral-minoxidil?utm_source=github_mcp&utm_medium=readme&utm_campaign=jan2027_buyer_pull_w5).
