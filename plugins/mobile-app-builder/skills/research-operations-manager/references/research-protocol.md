# Research protocol

Every specialist on the research team follows this protocol. The [Research Operations Manager](../guide.md) owns sign-in, cost preview and the run itself.

## What each specialist can and cannot prove

| Specialist | Useful evidence | Caveat |
| --- | --- | --- |
| App Store Analyst | Listing fields, chart/search position with country and time, review ID, date, version, rating | Store listings are marketing; reviews are not a random sample of users |
| User Insights Researcher | Permalink, community, date, thread context, theme | Community choice and self-report bias; frequency is not prevalence |
| Market Trends Analyst | Relative interest index, search volume estimates, autocomplete suggestions, trending posts | Trends are relative; volumes are provider estimates with a date and market |
| SEO Specialist | SERP rank by query, market, device and date; crawl findings on real URLs; authority and traffic estimates | Estimates are vendor models; indexing needs owner Search Console evidence |
| AI Search Specialist | Prompt, engine, date, whether the brand was mentioned, cited URLs | AI answers vary by run, account and location; sample several prompts |
| Social Media Analyst | Post URL, date, format, views/likes/comments as shown, comment text | Public counts can be hidden or delayed; engagement formulas differ by platform |
| Influencer Marketing Manager | Profile URL, follower count, recent-post sample, sponsored cues, public contact route | Audience demographics need creator-supplied analytics |
| Ad Intelligence Analyst | Ad ID, library URL, advertiser, run dates, market, creative and landing URL | A running ad is not proof of profit; library coverage differs by country |
| Lead Generation Specialist | Company, website, public business contact, source URL, validation status | Only public business contacts; validation is a point-in-time check |

## Collection and quality contract


Before a run specify geography, language, source eligibility, collection window, maximum items, pagination policy, estimated cost, consent/rights, and expiry. Verify Actor reliability and output fields with a small authorized sample. A broad query can create unbounded spend or a dataset unrelated to the brief.

Deduplicate using source-native IDs when present. Otherwise use normalized canonical URL plus source/date and a content hash. Strip tracking parameters only when their removal preserves identity. Retain duplicate count and exclude crossposted/repeated text from independent evidence counts. Preserve the original local record and mapping to the normalized record.

Record fields as `observed`, `missing`, or `inferred`; do not synthesize absent dates, demographics, locations, device details, reach, or conversion. Do not treat review frequency as prevalence among all users. Label sample selection, market/time gaps, deleted sources, pagination truncation, language imbalance, and retrieval failures.

## Synthesis rubric

- Observation: describe exactly what the records support with count and denominator.
- Counterevidence: show a contrasting example or explain the search for one.
- Interpretation: propose an explanation and its confidence, keeping it separate from quotes.
- Decision: recommend a test or design constraint with an owner and measurable outcome.
- Provenance: link every major claim to a dated source record and run/dataset pointer in local evidence.

An ad swipe file records hook, problem, promise, format, visual device, offer, CTA, landing-page continuity, and claim risk. Do not collect or invent private campaign metrics. A design reference records task sequence, hierarchy, navigation, accessibility, and failure states; screenshots alone do not prove actual interaction behavior.

## Source pointers

Checked 2026-12-16: [Actor runs and builds](https://docs.apify.com/actors/running/runs-and-builds), [usage and resources](https://docs.apify.com/actors/running/usage-and-resources), [CLI reference](https://docs.apify.com/cli/docs/reference). Re-check prices, schemas and limits on each collection date. The [Actor map](actor-map.json) and each specialist's Actor reference (references/actors.md) are dated discovery snapshots, not run receipts.
