# Jobicy Remote Jobs Scraper — JavaScript (apify-client) examples

Drive the [Jobicy Remote Jobs Scraper](https://apify.com/logiover/jobicy-remote-jobs-scraper) from Node.js with the official [apify-client](https://docs.apify.com/api/client/js/) package.

## Install

```bash
npm install apify-client
```

## Basic run

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/jobicy-remote-jobs-scraper').call({
  searchKeyword: 'react',
  industry: 'dev',
  jobLevel: 'Senior',
  maxJobs: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} remote jobs`);
console.log(items[0]);
```

## Salary benchmarking

```js
const withSalary = items.filter((j) => j.salaryMin != null);
const avgMin =
  withSalary.reduce((sum, j) => sum + j.salaryMin, 0) / (withSalary.length || 1);
console.log(`Avg minimum salary: ${Math.round(avgMin)} across ${withSalary.length} jobs`);
```

## Daily new-jobs monitor

```js
const run = await client.actor('logiover/jobicy-remote-jobs-scraper').call({
  industry: 'design-multimedia',
  postedSince: '2026-07-05', // your previous run's date
  maxJobs: 0,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const rows = items.map((j) => ({
  title: j.title,
  company: j.company,
  level: j.jobLevel,
  geo: j.geo,
  apply: j.url,
}));
console.table(rows);
```

## Fetch only specific fields

```js
const { items } = await client.dataset(run.defaultDatasetId).listItems({
  fields: ['title', 'company', 'salaryMin', 'salaryMax', 'url'],
  limit: 100,
});
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/jobicy-remote-jobs-scraper
