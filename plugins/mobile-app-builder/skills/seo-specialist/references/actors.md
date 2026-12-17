# Seo Specialist: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [google-serp-all-in-one-scraper](#google-serp-all-in-one-scraper) | Default SERP snapshot. | queries, countryCode | $6.00 / 1,000 serp-page-managed |
| [keyword-rank-tracker](#keyword-rank-tracker) | Use after a page goes live. | targetDomain, keywords | $12.00 / 1,000 keyword-rank |
| [complete-seo-audit](#complete-seo-audit) | Default for a whole-site health check. | siteUrl | $90.00 / 1,000 seo-audit-completed |
| [website-seo-spider](#website-seo-spider) | Use for migrations or page-by-page fixes. | none | $0.90 / 1,000 page-crawled |
| [semrush-domain-authority-scraper](#semrush-domain-authority-scraper) | Use to judge how hard a keyword fight is. | domains | $0.12 / 1,000 domain-authority-record |
| [backlink-opportunity-finder](#backlink-opportunity-finder) | Use for link building plans. | keywords | $6.00 / 1,000 apify-default-dataset-item |
| [similarweb-traffic-rank-scraper](#similarweb-traffic-rank-scraper) | Use for competitor website size checks. | domains | $25.00 / 1,000 domain-overview |

## google-serp-all-in-one-scraper

**Google SERP Scraper — Full Page + AI Overviews** · `khadinakbar/google-serp-all-in-one-scraper` · [Store page](https://apify.com/khadinakbar/google-serp-all-in-one-scraper) · build 0.2.17

Get every Google SERP block in one structured record per query: organic results, ads, AI Overviews with cited sources, People Also Ask, Featured…

**Pick when:** Default SERP snapshot.

**Use cases:** Who ranks for a keyword, plus ads, AI Overviews and People Also Ask.

**Input** (`queries`, `countryCode` required; 7 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array | yes | ["best ai search tools 2026", "apify google scraper", "remote software engineer jobs"] | Search phrases to look up on Google, one per line (for example 'best running shoes 2026'). Each phrase gives one dataset record with every result… |
| `countryCode` | string enum: us, gb, ca, au, de, fr, es, it… | yes | "us" | Two-letter country code (lowercase) that sets which Google you search, for example 'us' or 'gb'. It changes the results, local businesses and… |
| `languageCode` | string enum: en, es, fr, de, it, pt, nl, ru… |  | "en" | Two-letter language code (lowercase) for the results, for example 'en' or 'de'. You can search in English from Germany by mixing the two. Default… |
| `device` | string enum: desktop, mobile |  | "desktop" | 'desktop' or 'mobile' result layout. Mobile ranks some pages differently and shows more People Also Ask. Default 'desktop'. |
| `extractFeatures` | array |  | ["organic", "aiOverview", "peopleAlsoAsk"] | Which result blocks to put in each record. Fewer blocks make smaller rows for AI agents; the price does not change. 'ads' is listed for… |
| `maxOrganicResults` | integer |  | 10 | How many normal (organic) results to return per query, 1 to 100. Default 10. The first 10 are covered by the main price; every extra 10 results is… |
| `maxConcurrency` | integer |  | 8 | How many queries run side by side. More is faster for big lists. Default 8, up to 12. Lower it only if you see rate-limit warnings. |

**Output** (dataset rows; 22 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `query` | string | Original user search query. |
| `countryCode` | string | ISO 3166-1 alpha-2 country code used (gl). |
| `languageCode` | string | ISO 639-1 language code used (hl). |
| `device` | string | Desktop or mobile SERP layout. |
| `source` | string | Always 'managed-api' (the search sources used by this Actor). |
| `serpUrl` | string | Direct Google search URL that produced this result. |
| `totalResultsEstimate` | integer | Google's 'About X results' estimate (often inflated; useful only as a magnitude signal). |
| `searchTimeSeconds` | number | Google-reported search latency. |
| `organic` | array | Standard blue-link organic results in display order. |
| `ads` | array | Always empty: sponsored ads are not returned by the search sources. The field is kept so existing integrations do not break. |
| `aiOverview` | object | Google AI Overview (AIO) answer block with cited sources. |
| `peopleAlsoAsk` | array | PAA accordion questions with snippets and source links. |
| `featuredSnippet` | object | Top featured snippet box (paragraph / list / table / video). |
| `knowledgePanel` | object | Right-rail Knowledge Graph entity card. |
| `localPack` | array | Local 3-pack businesses with rating, reviews, address. |
| `relatedSearches` | array | Suggested related search queries. |
| `videos` | array |  |
| `images` | array |  |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `serp-page-managed` (main) | $0.006 | $6.00 | Charged per search query that returns a result page. Covers the first 10 organic results plus AI Overview, People Also Ask, Knowledge Panel, Local… |
| `extra-results-page` | $0.004 | $4.00 | Charged for each additional block of 10 organic results returned for a query beyond the first 10 (for example 100 results = 9 extra pages). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/google-serp-all-in-one-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~google-serp-all-in-one-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## keyword-rank-tracker

**Keyword Rank Tracker — Google SERP Positions** · `khadinakbar/keyword-rank-tracker` · [Store page](https://apify.com/khadinakbar/keyword-rank-tracker) · build 1.3.8

Track a domain's Google organic keyword positions by location and device. Returns one timestamped row per keyword with observed rank, ranking URL,…

**Pick when:** Use after a page goes live.

**Use cases:** Track where a site ranks for a keyword list over time.

**Input** (`targetDomain`, `keywords` required; 12 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `targetDomain` | string | yes | "apify.com" | The domain to find in Google results, such as example.com. A full web address is accepted and cut down to its domain. Subdomains count as matches. |
| `keywords` | array | yes | ["web scraping platform"] | One keyword or search phrase per line, up to 500. Every unique keyword gets one row, even when your domain is not found. |
| `country` | string |  |  | Two-letter country code such as US, GB, DE or AE. Leave empty for the United States. Ignored when a location code is set. |
| `locationName` | string |  |  | A city or region name such as Austin or London. Used together with Country, for example Country US and City Austin. Ignored when a location code is… |
| `locationCode` | integer |  |  | Advanced: an exact Google location number. When set, it wins over Country and City. |
| `languageCode` | string |  | "en" | Two-letter Google language code such as en, de or fr. |
| `device` | string enum: desktop, mobile |  | "desktop" | Desktop or mobile. Mobile rankings can differ from desktop rankings. |
| `os` | string enum: windows, macos, android, ios |  | "windows" | Windows or macOS for desktop, Android or iOS for mobile. If it does not fit the device, a matching one is used. |
| `depth` | integer |  | 10 | How many Google results to check per keyword, from 10 (first page) to 50. Each 10 results counts as one charge, so 20 is two charges and 50 is five. |
| `speed` | string enum: fast, economy |  | "fast" | Fast returns results in well under a minute. Economy waits a little longer for the same data and is meant for large lists. |
| `trackChanges` | boolean |  | true | Adds the previous rank and whether the keyword moved up, down or stayed the same. Uses a small history store in your own account. |
| `maxKeywords` | integer |  | 25 | Safety limit applied after duplicates are removed. Free Apify plans check up to 10 keywords per run. |

**Output** (dataset rows; 36 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `runId` | string | Apify run that produced the rank row. |
| `keyword` | string | Exact normalized keyword sent to the Google SERP provider. |
| `targetDomain` | string | Normalized domain being tracked. |
| `found` | boolean | Whether the target domain appeared in the returned organic results within the selected depth. |
| `targetRank` | integer | Organic group rank when found; null when the target was not present in the returned results. |
| `targetRankAbsolute` | integer | Absolute SERP position when found; null when the target was not present. |
| `rankingUrl` | string | Your page link when found. When Google hid links (rankingUrlExact is false) this is only the site's home address. |
| `rankingTitle` | string | Target result title when found. |
| `rankingSnippet` | string | Bounded target-result description when available. |
| `resultsChecked` | integer | Number of SERP items inspected for the target match. |
| `topResults` | array | The top 10 results with rank, domain, title, link and snippet, for competitor context. |
| `searchEngine` | string | Google search domain used for the request. |
| `locationCode` | integer | Google location number used for the check. |
| `languageCode` | string | Google language code used for the check. |
| `device` | string enum: desktop, mobile | desktop or mobile SERP profile. |
| `os` | string | OS paired with the device profile. |
| `depth` | integer | How many Google results were checked per keyword (10 to 50). |
| `checkUrl` | string | Provider-returned URL that can be opened to review the observed SERP. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `keyword-rank` (main) | $0.012 | $12.00 | Charged once per 10 Google results checked per keyword. Depth 10 is one charge, depth 20 is two, up to depth 50 which is five. A keyword where your… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/keyword-rank-tracker --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~keyword-rank-tracker/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## complete-seo-audit

**Complete SEO Audit Tool - Technical Website Audit** · `khadinakbar/complete-seo-audit` · [Store page](https://apify.com/khadinakbar/complete-seo-audit) · build 1.0.9

Audit one public website for crawlability, indexation, metadata, headings, links, images, structured data, hreflang, security, response-time and…

**Pick when:** Default for a whole-site health check.

**Use cases:** Prioritized technical and on-page audit of an app landing site.

**Input** (`siteUrl` required; 11 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `siteUrl` | string | yes | "https://www.iana.org" | The public website origin or homepage to audit, for example https://example.com. The Actor follows same-origin links and sitemap URLs from this… |
| `maxPages` | integer |  | 10 | Maximum same-origin HTML pages to sample, including the homepage. Use 1 for a fast spot check and up to 50 for a broader bounded audit. Defaults to… |
| `checkLinks` | boolean |  | true | Fetches a bounded sample of discovered links and classifies them as ok, redirect, broken, blocked, timeout, or error. Defaults to true. Use false… |
| `maxLinksPerPage` | integer |  | 10 | Maximum unique links sampled from each analyzed page when link checks are enabled. Defaults to 10 and accepts 1 through 50. Lower values reduce… |
| `maxInternalLinksPerPage` | integer |  | 25 | Maximum extracted internal-link details retained for each analyzed page. Defaults to 25 and accepts 1 through 100. It limits report size, not… |
| `includeExternalLinks` | boolean |  | false | Includes off-domain links in the bounded link-health sample. Defaults to false so the audit stays focused on the site you supplied. Enable when… |
| `checkAiReadiness` | boolean |  | true | Checks named AI crawler directives, llms.txt, and structured-data availability alongside conventional SEO signals. Defaults to true. Disable for a… |
| `respectRobotsTxt` | boolean |  | true | Skips discovered same-origin pages disallowed for the default user-agent group. Defaults to true. robots.txt is still fetched and reported as an… |
| `requestTimeoutMs` | integer |  | 15000 | Maximum time allowed for each public HTTP request. Defaults to 15000 milliseconds and accepts 3000 through 30000. Increase only for slow but… |
| `previousSnapshot` | object |  |  | Optional prior report summary used to calculate overall score change. Supply fields such as overallScore from an earlier run. Defaults to no… |
| `demoMode` | boolean |  | false | Validates the run contract without fetching a site or charging the audit event. Defaults to false. Use for integration smoke tests only. It is not a… |

**Output** (dataset rows; 21 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `siteUrl` | string | Normalized public origin audited by the Actor. |
| `auditedAt` | string | UTC timestamp when the report was created. |
| `pagesRequested` | integer | Maximum HTML page sample requested by the input. |
| `pagesAudited` | integer | Number of usable same-origin HTML pages inspected. |
| `crawlStatus` | string | Whether discovery completed fully or retained useful partial results. |
| `overallScore` | integer | Bounded triage score derived from observed checks; it is not a search-engine ranking score. |
| `categoryScores` | object | Scores for crawlability, indexation, on-page, links, structured data, performance, security, and optional AI readiness. |
| `robotsStatus` | string | Whether robots.txt was present and reachable. |
| `sitemapStatus` | string | Whether a reachable sitemap with same-origin URLs was found. |
| `sitemapUrlCount` | integer | Number of same-origin URLs extracted from the sitemap used for bounded discovery. |
| `llmsStatus` | string | AI-readiness check result for the optional llms.txt file. |
| `https` | boolean | Whether the normalized audited origin uses HTTPS. |
| `issueCounts` | object | Counts of critical, warning, and informational findings in the bounded report. |
| `pages` | array | Page-level metadata, canonical/indexability, headings, images, internal-link coverage, structured-data, and response observations. |
| `internalLinkSummary` | object | Bounded graph metrics for sampled pages: destinations, anchors, nofollow links, health checks, pages with no outbound links, and orphan candidates. |
| `internalLinks` | array | Bounded source-to-destination internal links with anchor text, rel directives, and whether the destination was audited. |
| `linkChecks` | array | Bounded target responses with source URL, anchor text, rel directives, link type, and an ok, redirect, broken, blocked, timeout, or error… |
| `issues` | array | Actionable findings with severity, category, evidence URL, and recommendation. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `seo-audit-completed` (main) | $0.09 | $90.00 | One persisted, source-linked technical SEO audit report for one public website. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/complete-seo-audit --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~complete-seo-audit/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## website-seo-spider

**Website SEO Crawler — Screaming Frog Alternative** · `khadinakbar/website-seo-spider` · [Store page](https://apify.com/khadinakbar/website-seo-spider) · build 0.3.3

Crawl public website pages and export structured SEO data. Review page URLs, titles, descriptions, headings, canonicals, links, and response details…

**Pick when:** Use for migrations or page-by-page fixes.

**Use cases:** Page-level crawl export: titles, headings, canonicals, links.

**Input** (no field required; 18 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `startUrls` | array |  | [{"url": "https://crawlee.dev"}] | Public website URLs where the crawl starts, for example https://example.com. Links on the same site are followed up to Max pages. Leave empty only… |
| `maxPages` | integer |  | 100 | Most pages to read in this run (each saved page row is one charged result). Default 100, maximum 5,000. Free Apify plans are limited to 10. |
| `crawlScope` | string enum: same-hostname, same-domain, page-only |  | "same-hostname" | Which links to follow. Same hostname stays on the exact host; Same domain also follows subdomains; Start URLs only reads just the URLs you list. |
| `maxDepth` | integer |  | 10 | How many clicks away from the start URL to go. 0 = no limit (Max pages still applies). Default 10. |
| `includeUrlPatterns` | array |  |  | Optional. Only follow URLs that match one of these patterns. Use * as a wildcard (https://example.com/blog/*) or plain text to match anywhere in the… |
| `excludeUrlPatterns` | array |  |  | Optional. Never follow URLs that match one of these patterns, for example */tag/* or ?sort=. |
| `seedFromSitemap` | boolean |  | false | Add URLs from the site's XML sitemap to the crawl. Turn on to find orphan pages (in the sitemap but not linked from any crawled page). |
| `checkSitemap` | boolean |  | true | Read the XML sitemap (no extra charge) to mark which pages are in it, flag non-indexable sitemap URLs, and list sitemap URLs that were not crawled. |
| `respectRobotsTxt` | boolean |  | true | Skip pages that robots.txt blocks for this crawler. Turn off only for sites you own or may audit. |
| `ignoreUrlParameters` | boolean |  | false | Treat /page and /page?ref=nav as the same URL. Useful for tracking parameters. |
| `targetKeywords` | array |  |  | Optional, up to 20. Each row shows which of these keywords appear in the title, H1 and meta description. |
| `customExtractors` | array |  |  | Optional, up to 20. Pull extra values from each page. Each item: {"name": "price", "selector": ".price"} for text, or add "attribute": "content" to… |
| `redirectMap` | array |  |  | Optional. One line per old and new URL, for example: https://old.example.com/a https://example.com/a. Each line becomes a pass/fail row showing… |
| `compareWithPreviousRun` | boolean |  | false | Mark each page new, changed or unchanged compared with the last run that used the same monitor name, and list which fields changed. Good for… |

**Output** (dataset rows; 89 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `rowType` | string | "page" for a crawled page, "redirect_check" for an old-to-new redirect check. |
| `url` | string | Final public URL of the page (or the old URL for a redirect check). |
| `requestedUrl` | string | URL requested before any redirect. |
| `statusCode` | integer | HTTP status code returned for this URL. |
| `contentType` | string | Response Content-Type header. |
| `indexability` | string | Indexable or Non-Indexable. |
| `indexabilityStatus` | string | OK, noindex, Canonicalised, Redirected, Client Error or Server Error. |
| `pageScore` | integer | 0-100 health score for this page (100 = no issues found). |
| `issueCount` | integer | Number of issues found on this page. |
| `issueFlags` | array | Short issue codes such as missing_h1, duplicate_title, orphan_page. |
| `fixHints` | array | One plain-language fix per issue. |
| `title` | string | Text of the <title> tag. |
| `titleLength` | integer | Title length in characters. |
| `titlePixelWidth` | integer | Approximate title width in a search result (cut off above about 580 px). |
| `metaDescription` | string | Meta description text. |
| `metaDescriptionLength` | integer | Meta description length in characters. |
| `metaDescriptionPixelWidth` | integer | Approximate width in a search result (cut off above about 990 px). |
| `metaKeywords` | string | Meta keywords tag, if present. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.0005 | $0.50 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `page-crawled` (main) | $0.0009 | $0.90 | Charged once per crawled URL whose on-page SEO row is saved to the dataset. |
| `page-unchanged` | $0.0003 | $0.30 | Charged for each page that has not changed since the last run, when monitor mode reports only changed pages. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/website-seo-spider --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~website-seo-spider/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## semrush-domain-authority-scraper

**SEMrush Authority Score Scraper** · `khadinakbar/semrush-domain-authority-scraper` · [Store page](https://apify.com/khadinakbar/semrush-domain-authority-scraper) · build 1.1.2

Screen up to 2,000 domains by Semrush Authority Score, referring domains and visits. Free link-variety, no-traffic warnings, gap to your site and…

**Pick when:** Use to judge how hard a keyword fight is.

**Use cases:** Compare domain authority with competitor sites.

**Input** (`domains` required; 11 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `domains` | array | yes | ["google.com"] | Domains to screen, such as "google.com" or "amazon.com". Accepts bare domains and normalizes an optional https:// or www. prefix. Supply 1 to 2,000… |
| `minAuthorityScore` | integer |  |  | Only deliver domains whose Semrush Authority Score (0-100) is at least this. Example: 40 keeps medium-or-better domains. Domains below the bar are… |
| `minReferringDomains` | integer |  |  | Only deliver domains with at least this many referring domains (unique sites linking to them). Domains below the bar are not charged. |
| `minVisits` | integer |  |  | Only deliver domains with at least this many estimated monthly visits. Domains below the bar are not charged. |
| `includeScreenedOut` | boolean |  | true | On (default): domains with data that miss one of your minimum bars are listed as rows with status SCREENED_OUT and the bar they missed, after the… |
| `sortBy` | string enum: authorityScore, referringDomains, visits, backlinks, input |  | "authorityScore" | How delivered domains are ranked. Default: highest Authority Score first. 'input' keeps the order you supplied. |
| `mySite` | string |  |  | Your own domain, for example "mysite.com". It is checked once (not a row, not charged) and every row shows the gap to it: authority, referring… |
| `compareWithRun` | string |  |  | Pick the dataset of an earlier run of this Actor (or paste its ID). Each row then shows NEW, CHANGED or UNCHANGED and how authority, referring… |
| `maxResults` | integer |  | 50 | Maximum number of kept domains delivered and charged after filtering and ranking (the top N by your sort). Use 1 to 2,000; default 50. Lowering it… |
| `maxConcurrency` | integer |  |  | Leave empty to let the Actor pick by batch size: 3 for up to 10 domains, 5 up to 100, 8 above. Set 1 to 10 to override. Lower it if you see rate… |
| `includeTrafficDetails` | boolean |  | false | Adds organic and paid visits, pages per visit, time on site, bounce rate and Google penalty risk to kept rows. Off by default. Only works once its… |

**Output** (dataset rows; 27 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `domain` | string | Normalized domain submitted for the Semrush lookup. |
| `status` | string enum: KEPT, SCREENED_OUT | KEPT = passed your bars (charged as a kept domain). SCREENED_OUT = has data but missed a bar. |
| `authorityScore` | number | Semrush's 0–100 proprietary authority metric for the domain. |
| `authorityTier` | string enum: elite, strong, medium, low, weak | elite (80+), strong (60-79), medium (40-59), low (20-39) or weak (under 20). |
| `rankInBatch` | integer | Position among kept domains under your chosen sort (1 = best). Empty for screened-out rows. |
| `missedBars` | array | For screened-out rows, each minimum the domain missed and its value. Empty for kept rows. |
| `backlinks` | number | Public Semrush total backlinks reported for the domain. |
| `referringDomains` | number | Public Semrush count of unique domains linking to this domain. |
| `visits` | number | Public Semrush estimate of monthly visits displayed on the overview page. |
| `sourceUrl` | string | Public Semrush overview page used for this record. |
| `source` | string | Named public source used for this record. |
| `fetchedAt` | string | UTC time when this record was collected. |
| `referringDomainsPerBacklink` | number | Referring domains per backlink (0-1). Low = many links from few sites (site-wide or bought links). |
| `visitsPerReferringDomain` | number | Estimated monthly visits divided by referring domains. |
| `highAuthorityNoTraffic` | boolean | True when Authority Score is 40+ but estimated visits are under 1,000 a month: often a link farm or expired site. |
| `mySiteDomain` | string | Your own site used for the gap fields, if given. |
| `authorityScoreGapToMySite` | number | This domain minus your site. Positive = ahead of you. |
| `referringDomainsGapToMySite` | number | This domain minus your site. Positive = ahead of you. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.001 | $1.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `domain-authority-record` (main) | $0.00012 | $0.12 | Charged once per domain delivered after your filters and ranking. Domains with no data, failed reads or below your bar are not charged. |
| `domain-screened-out` | $2e-05 | $0.02 | Charged once per domain listed as screened out (has data, missed one of your bars). Turn off 'List screened-out domains' to skip these rows. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/semrush-domain-authority-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~semrush-domain-authority-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## backlink-opportunity-finder

**Backlink Opportunity Finder** · `khadinakbar/backlink-opportunity-finder` · [Store page](https://apify.com/khadinakbar/backlink-opportunity-finder) · build 1.0.17

Find relevant public pages for resource links, guest posts, list mentions, directories, podcasts and expert roundups. Returns scored prospect URLs…

**Pick when:** Use for link building plans.

**Use cases:** Find sites that link to competitors but not you.

**Input** (`keywords` required; 10 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `keywords` | array | yes | ["project management software"] | Use this when you need relevant link prospects for one or more topics. Add up to 10 phrases, for example "project management software" or "remote… |
| `targetDomain` | string |  |  | Use this when you want to avoid returning pages from your own website. Enter a hostname or URL such as example.com. Leave blank if you do not have a… |
| `opportunityTypes` | array |  | ["resource_page", "guest_post", "listicle"] | Use this when you want specific public-page footprints. Choose resource pages, guest-post guidelines, listicles, directories, podcasts, or expert… |
| `excludeDomains` | array |  |  | Use this when known competitors, marketplaces, or irrelevant publishers should be excluded. Enter hostnames such as competitor.com; subdomains are… |
| `countryCode` | string |  | "US" | Use this when you need Google results localized to a two-letter country code. Enter values such as US, GB, or AU. The default is US; it affects… |
| `languageCode` | string |  | "en" | Use this when you need results in a specific language. Enter a language code such as en, de, or es. The default is en; it does not translate page… |
| `maxResultsPerKeyword` | integer |  | 25 | Use this when you need a strict per-keyword cap on saved, billable prospects. Enter 1 to 100; the default is 25. Duplicate, excluded, and… |
| `maxPagesPerQuery` | integer |  | 1 | Use this advanced limit to control SERP coverage and provider requests. Enter 1 to 5; the default is 1. This is a query-page cap, not a guaranteed… |
| `minimumRelevanceScore` | integer |  | 35 | Use this when you want to discard weaker text matches before they are saved or charged. Enter 0 to 100; the default is 35. The score is a… |
| `findContactPage` | boolean |  | true | Use this when you want a contact or write-for-us link for each prospect. The Actor opens each prospect page once (4 seconds at most) and returns the… |

**Output** (dataset rows; 14 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `keyword` | string | Input keyword that produced this prospect. |
| `opportunityType` | string enum: resource_page, guest_post, listicle, directory, podcast, expert_roundup | Footprint classification for this prospect page. |
| `title` | string | Organic-result title returned by Google organic search. |
| `url` | string | Public prospect page URL from a Google organic result. |
| `prospectDomain` | string | Normalized hostname of the prospect URL. |
| `snippet` | string | Organic-result snippet used for relevance review; it is not page content extraction. |
| `sourceQuery` | string | Exact Google query used to discover the prospect. |
| `resultPosition` | integer | Position of the result within the returned Google organic-result page. |
| `relevanceScore` | integer | Transparent 0–100 heuristic from keyword overlap, footprint cues, and SERP position; not an authority or placement score. |
| `discoveryMethod` | string | Provenance method for the result. |
| `countryCode` | string | Country localization used for this Google query. |
| `languageCode` | string | Language localization used for this Google query. |
| `discoveredAt` | string | ISO-8601 UTC timestamp when the prospect was saved. |
| `contactPageUrl` | string | Best contact or write-for-us link found on the prospect's own site; null when none was found or the lookup was turned off. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `apify-default-dataset-item` (main) | $0.006 | $6.00 | One validated public prospect URL saved to the default dataset. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/backlink-opportunity-finder --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~backlink-opportunity-finder/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## similarweb-traffic-rank-scraper

**Domain Traffic Estimator (Google Search Data)** · `khadinakbar/similarweb-traffic-rank-scraper` · [Store page](https://apify.com/khadinakbar/similarweb-traffic-rank-scraper) · build 0.2.2

Estimate any website's Google organic and paid search traffic from its domain: traffic value, keyword counts, one row per domain. Google search…

**Pick when:** Use for competitor website size checks.

**Use cases:** Estimate competitor web traffic and rank.

**Input** (`domains` required; 5 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `domains` | array | yes | ["apify.com"] | Websites to estimate. Accepts hostnames or URLs such as apify.com or https://www.nytimes.com. Up to 100 unique domains per run (see Max domains).… |
| `maxItems` | integer |  | 25 | Largest number of unique domains to process in this run, from 1 to 100. Extra domains are skipped and noted in the run summary. Default 25. Larger… |
| `countryName` | string |  | "United States" | Country whose Google results are estimated. Use full names such as United States or United Kingdom. Defaults to United States. |
| `languageCode` | string |  | "en" | Language code for the estimate, such as en, de, or es. Defaults to en. Keep it aligned with the selected country. |
| `onPartialFailure` | string enum: return_partial, fail_if_any_batch_fails |  | "return_partial" | return_partial writes every successful domain and marks the run PARTIAL if others fail. fail_if_any_batch_fails stops on the first domain error.… |

**Output** (dataset rows; 12 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `domain` | string | Normalized hostname without www. |
| `inputValue` | string | Original caller-supplied domain or URL. |
| `countryName` | string |  |
| `languageCode` | string |  |
| `organicEtv` | number | Estimated monthly value of Google organic search traffic (traffic value, not visits). |
| `organicKeywordCount` | number |  |
| `paidEtv` | number | Estimated monthly value of Google paid search traffic. |
| `paidKeywordCount` | number |  |
| `sources` | array |  |
| `fetchedAt` | string | ISO-8601 timestamp when this row was written. |
| `status` | string enum: OK, NO_DATA |  |
| `source` | string | Fixed label: these are Google search estimates, not measured site visits. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `domain-overview` (main) | $0.025 | $25.00 | Charged once for each domain with Google search-traffic data that is saved. Domains with no data are not charged. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/similarweb-traffic-rank-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~similarweb-traffic-rank-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
