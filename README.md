# HairLossCompare MCP Server

Hosted, read-only remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server and open JSON API for US hair-loss treatment cash prices, maintained by [HairLossCompare.com](https://hairlosscompare.com).

- **Remote MCP Endpoint:** `https://hairlosscompare.com/api/mcp` (Streamable HTTP, no API key or authentication required)
- **Official MCP Registry ID:** `com.hairlosscompare/hair-loss-prices`
- **OpenAPI 3.1 Spec:** `https://hairlosscompare.com/openapi.json`
- **AI Discovery Card:** `https://hairlosscompare.com/.well-known/mcp/server-card.json`
- **Documentation & Data:** `https://hairlosscompare.com/data`
- **CC BY 4.0 Open Dataset:** [GitHub (`founden-bot/hair-loss-prices`)](https://github.com/founden-bot/hair-loss-prices) | [Hugging Face](https://huggingface.co/datasets/hairlosscompare/hair-loss-prices)

## What It Covers

Every price is read directly from each clinic's, lab's, or device maker's own public page and returned with the original price wording, check date, plan length, membership or visit fees, and source URL:

- **Prescription hair-loss telehealth:** Finasteride (oral and topical), minoxidil (oral tablets and topical foam/solution), dutasteride, spironolactone, and combination sprays/chews across US online clinics (Hims, Hers, Keeps, Ro, Strut Health, Maximus, Happy Head, Locklab, Musely, RedBox Rx, Winona, Alloy, Rex MD, Cost Plus Drugs, and more).
- **Hair-loss blood tests:** Published cash prices, biomarkers (ferritin, iron, thyroid TSH/free T4/TPO, vitamin D, zinc, testosterone, DHEA-S), and HSA/FSA acceptance from US lab providers (Everlywell, QuestHealth, Labcorp OnDemand, Walk-In Lab, Ulta Lab Tests, Own Your Labs).
- **FDA-cleared laser caps & promo codes:** Current published deals and coupon codes for HairMax, iRESTORE, Capillus, Kiierr, and Theradome, plus clinic first-order discounts and verified HSA/FSA eligibility rules.
- **Hair transplant clinics:** Published per-graft and package cash pricing for US, UK, and Turkey FUE, FUT, and DHI clinics.

## MCP Tools (9 Read-Only Tools)

| Tool | Purpose |
|---|---|
| `find_hair_loss_prices` | Lowest current US cash prices for any hair-loss medicine, form, or brand, ranked per 30 days. |
| `find_provider_hair_loss_prices` | All current hair-loss prices and plan terms for one online clinic (e.g., Hims, Keeps, Ro, Strut Health, Winona). |
| `list_hair_loss_medications` | Full catalog of hair-loss medications tracked with current offer counts and page links. |
| `compare_hair_loss_providers` | Side-by-side price comparison between two US online hair-loss clinics (e.g., Hims vs Keeps, Hers vs Winona). |
| `find_hair_loss_plan_costs` | First charge, renewal/refill rates, and 12-month total cost across plan lengths. |
| `find_hair_transplant_prices` | Published FUE, FUT, and DHI hair transplant clinic prices across the US, UK, and Turkey. |
| `find_hair_loss_blood_tests` | Cash prices, biomarkers, and sample types for hair-loss lab panels. |
| `find_hair_loss_deals` | Current verified promo codes, seasonal sales, and first-order discounts for clinics and laser caps. |
| `find_hsa_fsa_hair_loss` | Published HSA and FSA acceptance rules for clinics, blood tests, and FDA-cleared laser devices. |

## Connect From Any MCP Client

### Claude Desktop / Cursor / Windsurf / VS Code

```json
{
  "mcpServers": {
    "hairlosscompare": {
      "url": "https://hairlosscompare.com/api/mcp"
    }
  }
}
```

### Quick Test With `curl`

```bash
curl -s -X POST https://hairlosscompare.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## License

Metadata and documentation in this repository are released under CC BY 4.0. Underlying price data is published for informational comparison only and is not medical advice.
