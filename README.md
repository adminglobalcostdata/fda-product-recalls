# FDA Recalls: 88,112 drug, food and device recalls

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/fda-product-recalls) ![Licence](https://img.shields.io/badge/licence-CC0_1.0_Universal-blue) ![Records](https://img.shields.io/badge/records-88%2C189-green)

Search 88,112 FDA enforcement reports (product recalls) across drugs, food and medical devices from openFDA: recall number, class, status, recalling company, reason, product description, distribution pattern and key dates. Embedded data, no scraping, pay per record.

## What you get
- **88,189 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [FDA Recalls: 88,112 drug, food and device recalls on Apify](https://apify.com/phonic_lily/fda-product-recalls).

## One record
```json
{
  "recall_id": "drug-D-1160-2014",
  "recall_number": "D-1160-2014",
  "category": "drug",
  "event_id": "67107",
  "status": "Terminated",
  "classification": "Class I",
  "recalling_firm": "Baxter Healthcare Corp.",
  "city": "Deerfield",
  "state": "IL",
  "country": "United States",
  "voluntary_mandated": "Voluntary: Firm initiated",
  "product_description": "Clinimix 5/15 sulfite-free (5% Amino Acid in 15% Dextrose) Injection, 2000 mL CLARITY Dual Chamber Container bag, Rx only. Dist: Baxter Healthcare Corporation, One Baxter Parkway, Deerfield, IL 60015. NDC: 0338-1099-04."
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/fda-product-recalls').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~fda-product-recalls/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `recall_id` | Stable identifier: category plus recall number. |
| `recall_number` | FDA recall number. |
| `category` | drug, food or device. |
| `event_id` | FDA recall event id (one event may cover several products). |
| `status` | Ongoing, Completed or Terminated. |
| `classification` | Class I (most serious), II or III. |
| `recalling_firm` | Recalling company. |
| `city` | City of the recalling firm. |
| `state` | State or province, null if absent. |
| `country` | Country of the recalling firm. |
| `voluntary_mandated` | Voluntary (firm initiated) or FDA mandated. |
| `product_description` | Product description, truncated to 1000 characters. |
| `product_quantity` | Quantity as stated by the source, truncated to 300 characters. |
| `reason_for_recall` | Reason for the recall, truncated to 1000 characters. |
| `distribution_pattern` | Distribution pattern, truncated to 500 characters. |
| `recall_initiation_date` | Date the recall was initiated, YYYY-MM-DD. |
| `center_classification_date` | Date FDA classified the recall, YYYY-MM-DD. |
| `report_date` | Date reported by FDA, YYYY-MM-DD. |
| `termination_date` | Date the recall was terminated, YYYY-MM-DD, null if not terminated. |

## Data, licence and attribution
openFDA drug/enforcement, food/enforcement and device/enforcement bulk exports (https://api.fda.gov/download.json, last updated 2026-11-03 for all three), merged; `category` says which. openFDA content is public domain under a Creative Commons CC0 1.0 Universal dedication (https://open.fda.gov/terms/): reuse, including commercial, needs no permission. Records describe products and recalling companies only; street addresses, postal codes and lot/serial code text are not included. Long text fields are truncated to 300-1000 characters (marked with an ellipsis). Dates are ISO YYYY-MM-DD. Null means the source gives no value; it is never 0 or empty. Do not rely on this data to make decisions regarding medical care or product safety.

**Licence:** CC0 1.0 Universal (public domain), U.S. Food and Drug Administration via openFDA

**Attribution:** Source: U.S. Food and Drug Administration, Enforcement Reports (drug, food, device) via openFDA (https://open.fda.gov/), data dated 2026-11-03. CC0 1.0 Universal per https://open.fda.gov/terms/. FDA does not endorse this product.

Snapshot date: 2026-11-14. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/fda-product-recalls.html](https://adminglobalcostdata.github.io/datasets/fda-product-recalls.html).

Same theme:
- [FDA Drug NDC Directory: 138,262 US drug products](https://github.com/adminglobalcostdata/fda-drug-ndc-directory)
- [FDA Device 510(k) & PMA: 233,950 clearances](https://github.com/adminglobalcostdata/fda-device-510k-and-pma)
- [France Medicines BDPM: 15,845 drugs, prices, generics](https://github.com/adminglobalcostdata/france-medicines-bdpm)
- [France Product Recalls RappelConso: 19,216 notices](https://github.com/adminglobalcostdata/france-product-recalls-rappelconso)
- [Canada Pesticide Products: 84,741 records, ARLA PPID](https://github.com/adminglobalcostdata/canada-pesticide-products)
- [Canada Vehicle Recalls 1975-2026: 147,328 rows](https://github.com/adminglobalcostdata/canada-vehicle-recalls)
