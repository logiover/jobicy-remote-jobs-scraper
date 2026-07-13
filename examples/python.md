# Jobicy Remote Jobs Scraper — Python (apify-client) examples

Drive the [Jobicy Remote Jobs Scraper](https://apify.com/logiover/jobicy-remote-jobs-scraper) from Python with the official [apify-client](https://docs.apify.com/api/client/python) package.

## Install

```bash
pip install apify-client
```

## Basic run

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/jobicy-remote-jobs-scraper").call(run_input={
    "searchKeyword": "react",
    "industry": "dev",
    "jobLevel": "Senior",
    "maxJobs": 100,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"Got {len(items)} remote jobs")
print(items[0])
```

## Remote marketing jobs to a pandas DataFrame

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/jobicy-remote-jobs-scraper").call(run_input={
    "industry": "marketing",
    "maxJobs": 100,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)
print(df[["title", "company", "jobLevel", "salaryMin", "salaryMax", "url"]].head(20))
df.to_csv("jobicy_marketing.csv", index=False)
```

## Daily new-jobs monitor

```python
run = client.actor("logiover/jobicy-remote-jobs-scraper").call(run_input={
    "industry": "design-multimedia",
    "postedSince": "2026-07-05",  # your previous run's date
    "maxJobs": 0,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["title"], "—", item["company"], "—", item.get("geo"))
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/jobicy-remote-jobs-scraper
