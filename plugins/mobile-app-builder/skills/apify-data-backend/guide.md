---
name: "apify-data-backend"
description: "Use the publisher's Apify Actors as the data backend of an app the user is building: leads, store data, reviews, social, creators, SEO, ads, jobs or any public web data. The app calls its own server; the server runs a capped Actor run and returns clean rows. Use when the user says 'my app needs scraped data', 'lead finder app', 'pull Google Maps data into my app', 'creator search feature', 'SEO tool app', 'apify backend', 'data from the internet in my app'."
---

# Apify Actors as an app's data backend

Use this when the app being built needs data from the web: business leads, contacts, store listings, reviews, social posts, creators, rankings, ads, jobs, prices or listings. The publisher's Apify Actors (`khadinakbar/*`) are the data source. Find them in the [Actor library index](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/skills/research-operations-manager/references/actor-library/index.json) and copy input and output fields from the category file it names. Multi-step recipes live in the [playbooks](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/skills/research-operations-manager/references/playbooks/index.json).

## Shape that works

```
Mobile or web app  ->  app's own server (API route or function)  ->  Apify Actor run  ->  dataset rows
        ^                                                                                    |
        +------------------ cleaned rows, cached, per-user limits ---------------------------+
```

- The app never talks to Apify directly and never holds an Apify key. The key lives in the server's secret store, owned by the app owner. Keep it out of the bundle, the repository, logs, URLs and chat.
- The app owner's Apify account pays for every run the app starts, including runs its users trigger. Design limits before launch.
- One feature maps to one Actor, or to one playbook when it needs several steps (find businesses, then enrich contacts, then check emails).

## Build steps

1. **Pick the Actor.** Search the library index by category and title, or ask the [Research Operations Manager](../research-operations-manager/guide.md) to pick one. Prefer an Actor a playbook already uses. Confirm the live input schema and price with the Apify CLI before writing code; the library is a dated snapshot.
2. **Write the contract.** From the category file copy `requiredInput`, `keyInput`, `exampleInput` and `keyOutput`. Define the app's own request type (only fields users may set) and response type (only the output fields the screen needs). Map user input to Actor input on the server; never pass raw user JSON to the Actor.
3. **Cap every run.** Pass a row cap and a spend cap on each run (`maxItems` and `maxTotalChargeUsd`) plus the Actor's own limit field (for example `maxResults`). Size them from the main price: rows × price per row, rounded up a little.
4. **Short or long job.** Small lookups (under about a minute) can wait for the run and return rows. Bigger jobs start the run, return a job id, finish through an Apify webhook or polling, then notify the user.
5. **Clean and store.** Keep only needed output fields, dedupe on a stable key (place id, profile URL, domain, email), stamp source Actor, run id and collected date, and cache results so repeat requests do not start new paid runs.
6. **Protect the wallet.** Require sign-in for any feature that starts a run, add per-user daily limits and a monthly budget, block runs when the budget is spent, and show a clear searching state and result count.
7. **Respect the data.** Show only public business data the feature needs. Skip personal data nobody asked for, honor opt-outs, and check the target site's terms for the app's use. Actor inputs that ask for cookies, sessions, passwords or third-party keys stay empty unless the app owner supplies their own and accepts that site's terms.

## Server example (TypeScript, official `apify-client`)

`loadServerSecret` is the app's own function for its server secret store (Supabase, Vercel, Cloud secrets and so on). This plugin never reads it.

```ts
import { ApifyClient } from 'apify-client';
import { loadServerSecret } from './secrets'; // app-owned

type LeadSearch = { niche: string; city: string; limit: number };

export async function findLocalLeads(req: LeadSearch) {
  const limit = Math.min(Math.max(Math.trunc(req.limit), 1), 100);
  const client = new ApifyClient({ token: await loadServerSecret('apify') });
  const run = await client.actor('khadinakbar/google-maps-leads-scraper').call(
    { searchQuery: req.niche, location: req.city, maxResults: limit, enrichEmails: false },
    { maxItems: limit, maxTotalChargeUsd: 1 },
  );
  if (run.status !== 'SUCCEEDED') throw new Error(`Lead search ${run.status.toLowerCase()}`);
  const { items } = await client.dataset(run.defaultDatasetId).listItems({ limit });
  return items.map((row: Record<string, unknown>) => ({
    name: row.business_name,
    phone: row.phone,
    website: row.website,
    rating: row.rating,
    mapsUrl: row.google_maps_url,
    source: { actor: 'google-maps-leads-scraper', runId: run.id },
  }));
}
```

Field names come from the library snapshot. Confirm them against the first row of a small test run before shipping.

## Feature ideas

| App feature | Start with |
| --- | --- |
| Local lead finder | `local-business-leads` playbook |
| B2B prospect list with checked emails | `b2b-company-list-with-verified-contacts` playbook |
| Email checker | email validator in the contact-enrichment library |
| Creator search for brands | `instagram-creator-discovery`, `youtube-creator-discovery` playbooks |
| SEO audit or backlink tool | `site-seo-audit`, `competitor-backlink-gap` playbooks |
| AI search visibility checker | `ai-visibility-baseline` playbook |
| Review and reputation monitor | reviews library |
| Price or listing tracker | ecommerce and real-estate-travel libraries |
| Job board or hiring signals | jobs library, `hiring-signal-leads` playbook |

## Done when

- The app calls only its own server; no Apify key is in the client bundle or repository.
- Every run has a row cap, a spend cap and the Actor's own limit, and per-user limits block abuse.
- A small test run returned rows whose fields match the response type, with run id and date recorded.
- Cost per request and per month is written down for the app owner, using the live price.

Related: [backend engineer workflows](../backend-engineer/SKILL.md).
