# Jobicy Remote Jobs Scraper — Remote Job Listings to CSV/JSON (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-2E9BFF?logo=apify&logoColor=white)](https://apify.com/logiover/jobicy-remote-jobs-scraper)
[![No API key required](https://img.shields.io/badge/No%20API%20key-required-success)](https://apify.com/logiover/jobicy-remote-jobs-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-9C27B0)](https://apify.com/logiover/jobicy-remote-jobs-scraper)
[![Export JSON · CSV · Excel](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-informational)](https://apify.com/logiover/jobicy-remote-jobs-scraper)

> ### ▶️ [Run Jobicy Remote Jobs Scraper on Apify →](https://apify.com/logiover/jobicy-remote-jobs-scraper)
> Turn any keyword, industry or region into a clean, structured feed of **remote jobs from Jobicy** — with title, company, salary range, seniority, geography, apply URL and full description. **No API key, no login, no account required.**

---

## What is the Jobicy Remote Jobs Scraper?

**Jobicy Remote Jobs Scraper** extracts **remote job listings from Jobicy** — one of the most popular remote-work job boards — into clean JSON, CSV or Excel. Filter by keyword, industry, job type, seniority level and geography, and get structured records with **title, company, company logo, salary range, currency, seniority, region, apply URL and the full job description**.

This is a fast, zero-maintenance **Jobicy API alternative**: instead of building and maintaining your own integration, you get ready-to-use, structured remote-jobs data on demand. You need **no API key, no login, and no Jobicy account** — only a free Apify account. Every filter is optional, so an empty input returns the latest remote jobs across every industry.

A built-in `postedSince` filter makes it perfect for **scheduled daily monitoring**: set it to your previous run's date and the Actor returns only newly posted jobs — no duplicates.

---

## What you get

Every remote job is one clean record:

| Field | Type | Description |
|---|---|---|
| `jobId` | string | Unique Jobicy job ID (stable dedupe key) |
| `title` | string | Job title |
| `company` | string | Hiring company name |
| `companyLogo` | string | Company logo image URL |
| `industries` | array | Industry categories for the role |
| `jobTypes` | array | Employment type(s), e.g. `Full-Time`, `Contract` |
| `jobLevel` | string | Seniority level of the role |
| `geo` | string | Region the role is open to (e.g. `USA`, `Europe`, `Anywhere`) |
| `salaryMin` | number | Minimum salary; `null` when not disclosed |
| `salaryMax` | number | Maximum salary; `null` when not disclosed |
| `salaryCurrency` | string | Salary currency code (e.g. `USD`) |
| `salaryPeriod` | string | Salary period (e.g. `yearly`, `hourly`) |
| `excerpt` | string | Short job summary |
| `description` | string | Full job description |
| `url` | string | Original job posting URL (apply link) |
| `postedAt` | string | ISO 8601 timestamp of when the job was published |
| `scrapedAt` | string | ISO 8601 timestamp of collection |

- **Built for scheduled daily runs** with fresh-only mode.
- **No API key, no login, no proxy gymnastics** — only a free Apify account.
- **Export** to JSON, JSONL, CSV, Excel or XML.

---

## Use cases

- **🎯 Recruiters & talent sourcers** — maintain a daily feed of fresh remote roles in your niche with direct apply URLs.
- **🌐 Job boards & aggregators** — keep a remote-jobs section automatically up to date across development, design, marketing, sales and more.
- **📊 Labour-market research** — track remote hiring trends by industry, seniority and geography over time.
- **🧲 B2B lead generation** — find companies that are actively hiring remote talent as an inbound-sales signal.
- **💰 Salary benchmarking** — analyse `salaryMin` / `salaryMax` across industries and seniority levels.
- **📨 Job-alert products** — power a remote-jobs newsletter, Slack channel or Telegram bot with structured listings.

---

## Quick start

Run the Jobicy Remote Jobs Scraper from the Apify Console, the CLI, the REST API, or the JavaScript / Python clients. **Every input field is optional — an empty input returns the latest remote jobs across all industries.**

### 1. Apify Console (no code)

1. Open the [Jobicy Remote Jobs Scraper](https://apify.com/logiover/jobicy-remote-jobs-scraper) and click **Try for free**.
2. Optionally add a **Search Keyword** and filters (**Industry**, **Job Types**, **Job Level**, **Geography**), and set `maxJobs`.
3. Click **Start**, then open the **Output** tab and export to JSON, CSV, Excel or XML.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/jobicy-remote-jobs-scraper
```

With a custom input:

```bash
apify call logiover/jobicy-remote-jobs-scraper --input-file=./input.json
```

### 3. API (curl)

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

### 4. JavaScript (apify-client)

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/jobicy-remote-jobs-scraper').call({
  searchKeyword: 'designer',
  industry: 'design-multimedia',
  jobTypes: ['Full-Time'],
  maxJobs: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5. Python (apify-client)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/jobicy-remote-jobs-scraper").call(run_input={
    "industry": "marketing",
    "postedSince": "2026-07-05",
    "maxJobs": 0,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items)
```

More detailed, copy-pasteable snippets live in [`examples/`](./examples).

---

## Input

All inputs are **optional** — leave them empty to get the latest remote jobs across every industry. Industry, job level and geography are **dropdowns** in the Console.

| Field | Type | Description |
|---|---|---|
| `searchKeyword` | string | Free-text keyword matched against title, company and summary (e.g. `react`, `designer`, `customer support`). |
| `industry` | string | Single industry filter — `dev`, `design-multimedia`, `marketing`, `seller` (sales), `data-science`, `accounting-finance`, `hr`, `copywriting`, `technical-support`, `cybersecurity`, `qa-testing` and more. Empty = all industries. |
| `jobTypes` | array | Filter by job type: `Full-Time`, `Part-Time`, `Contract`, `Temporary`, `Internship`, `Freelance`. Empty = all. |
| `jobLevel` | string | Seniority: `Junior`, `Mid`, `Senior`, `Manager`, `Director`, `Executive`. Empty = all. |
| `geo` | string | Region the role is open to — `usa`, `canada`, `europe`, `uk`, `germany`, `apac`, `australia`, and many more. Empty = all locations. |
| `postedSince` | string | ISO date (e.g. `2026-07-05`). Return only jobs posted on or after it. Set to your previous run's date for duplicate-free daily monitoring. |
| `maxJobs` | integer | Max jobs to save (up to 100 most-recent per run). `0` = all matching. |

---

## Output

One structured record per remote job. Realistic sample:

```json
{
  "jobId": "1029384",
  "title": "Senior React Developer",
  "company": "Acme Remote",
  "companyLogo": "https://jobicy.com/.../logo.png",
  "industries": ["Software Development"],
  "jobTypes": ["Full-Time"],
  "jobLevel": "Senior",
  "geo": "Anywhere",
  "salaryMin": 90000,
  "salaryMax": 130000,
  "salaryCurrency": "USD",
  "salaryPeriod": "yearly",
  "excerpt": "We are hiring a Senior React Developer to join our fully-remote team...",
  "description": "<full HTML/text job description>",
  "url": "https://jobicy.com/jobs/acme-remote-senior-react-developer",
  "postedAt": "2026-07-01T09:00:00.000Z",
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

The dataset ships a ready-made **Remote Jobs** table in the Apify Console, so you can browse results before exporting.

---

## Integrations & automation

- **Schedule runs** daily from the Apify **Schedules** tab with a rolling `postedSince` date for a continuously updated remote-jobs dataset — zero manual work.
- **Webhooks** — `POST` your endpoint with the dataset URL when a run finishes.
- **Export & sync** — push results to **Google Sheets, Airtable, an ATS, a database or Slack** via Apify integrations.
- **No-code automation** — connect to **Zapier, Make, n8n or Pipedream**.
- **Call it from code** — start runs and fetch datasets via the [Apify API](https://docs.apify.com/api/v2) or the [JS / Python clients](https://docs.apify.com/api/client/js/).

---

## Export formats

Download every run as **JSON, JSONL, CSV, Excel (XLSX) or XML** from the Apify Console **Output** tab, or fetch the same data through the Apify API.

---

## FAQ

### Does Jobicy have a public API? Is this a Jobicy API alternative?
Yes — this Actor wraps Jobicy's public remote-jobs data into clean, structured records, so it works as a **Jobicy API alternative** that saves you building and maintaining your own integration or pagination.

### Do I need a Jobicy account or API key?
No. The Actor needs **no Jobicy login, no API key and no account** — only a free Apify account.

### Can I scrape Jobicy remote jobs without login?
Yes. It pulls publicly available remote-job listings — no Jobicy account, login or API key required.

### How do I export Jobicy remote jobs to CSV or JSON?
Run the Actor, open the **Output** tab in the Apify Console, and download as CSV, Excel (XLSX), JSON, JSONL or XML — or pull the same data via the Apify API.

### How many jobs can I get per run?
Jobicy serves up to **100 of the most-recent jobs per run**. Set `maxJobs` to `0` to retrieve all available matching jobs. For continuous coverage, schedule daily runs with a rolling `postedSince` date.

### How do I capture only new remote jobs each day?
Use the `postedSince` filter. Set it to the date of your previous run so the Actor returns only jobs posted on or after that date — ideal for scheduled daily monitoring with no duplicates.

### How do I get remote developer jobs from Jobicy?
Set `industry` to `dev` and add a keyword like `react` or `python`. The Actor returns matching remote developer roles with company, salary and apply URL, ready to export.

### Which industries and regions are supported?
Every Jobicy industry — software development, design, marketing, sales, data science, finance, HR, copywriting, cybersecurity, QA and more — combined with any supported region (USA, Canada, Europe, UK, APAC, Australia, and many more) or all locations.

### Does it include salary data?
Yes — `salaryMin`, `salaryMax`, `salaryCurrency` and `salaryPeriod` are populated whenever Jobicy publishes them, so you can benchmark compensation across roles.

### Is it free?
The Actor runs on a **pay-per-result** model with a free tier to try it — see the **Pricing** tab on the [Actor page](https://apify.com/logiover/jobicy-remote-jobs-scraper).

---

## Related actors

Building a multi-board remote-jobs dataset? Pair the Jobicy Remote Jobs Scraper with:

- **[Internshala Scraper](https://apify.com/logiover/internshala-scraper)** — internships & fresher jobs across India.
- **[Greenhouse Job Board Scraper](https://apify.com/logiover/greenhouse-job-board-scraper)** — company career pages hosted on Greenhouse.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains no source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/jobicy-remote-jobs-scraper

_Licensed under the [MIT License](./LICENSE) · © 2026 logiover. Not affiliated with or endorsed by Jobicy._
