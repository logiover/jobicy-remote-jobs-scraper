# Jobicy Remote Jobs Scraper — REST API (curl) examples

Call the [Jobicy Remote Jobs Scraper](https://apify.com/logiover/jobicy-remote-jobs-scraper) over the Apify REST API. Replace `YOUR_TOKEN` with your Apify API token (Console → **Settings → Integrations**).

## Run synchronously and get dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~jobicy-remote-jobs-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchKeyword": "react",
    "industry": "dev",
    "jobLevel": "Senior",
    "maxJobs": 100
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~jobicy-remote-jobs-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "industry": "marketing", "maxJobs": 100 }' \
  -o remote_jobs.csv
```

## Daily new-jobs monitor (async)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~jobicy-remote-jobs-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "postedSince": "2026-07-05", "maxJobs": 0 }'
```

The response contains `data.id` (run ID) and `data.defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"
```

## Fetch dataset items later

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=json"
```

Supported `format` values: `json`, `jsonl`, `csv`, `xlsx`, `xml`, `html`.

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/jobicy-remote-jobs-scraper
