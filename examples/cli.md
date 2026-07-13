# Jobicy Remote Jobs Scraper — Apify CLI examples

Run the [Jobicy Remote Jobs Scraper](https://apify.com/logiover/jobicy-remote-jobs-scraper) from your terminal with the Apify CLI. No Jobicy account or API key is required — only a free Apify account.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token when prompted
```

## Run with defaults

An empty input returns the latest remote jobs across every industry:

```bash
apify call logiover/jobicy-remote-jobs-scraper
```

## Senior remote developer jobs (from a file)

Create `input.json`:

```json
{
  "searchKeyword": "react",
  "industry": "dev",
  "jobTypes": ["Full-Time"],
  "jobLevel": "Senior",
  "geo": "usa",
  "maxJobs": 100
}
```

Then run:

```bash
apify call logiover/jobicy-remote-jobs-scraper --input-file=./input.json
```

## Daily "new jobs only" monitor

Set `postedSince` to your previous run's date to avoid duplicates:

```json
{
  "industry": "design-multimedia",
  "postedSince": "2026-07-05",
  "maxJobs": 0
}
```

## Latest remote jobs, any category

```json
{
  "maxJobs": 100
}
```

## Export to CSV

```bash
apify datasets get-items <DATASET_ID> --format csv > remote_jobs.csv
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/jobicy-remote-jobs-scraper
