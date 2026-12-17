# Market Trends Analyst: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [google-trends-scraper](#google-trends-scraper) | Default demand-over-time check. | none | $3.00 / 1,000 result-item |
| [google-autocomplete-api](#google-autocomplete-api) | Cheap first pass for search intent. | queries | $0.90 / 1,000 autocomplete-lookup |
| [keyword-search-volume-api](#keyword-search-volume-api) | Use to size demand with numbers. | keywords | $1.30 / 1,000 keyword-metric |
| [keyword-fanout-longtail](#keyword-fanout-longtail) | Use to build a keyword list from a seed. | seedKeywords | $1.20 / 1,000 keyword-discovered |
| [tiktok-trending-videos-scraper](#tiktok-trending-videos-scraper) | Use for cultural and content demand signals. | none | $2.00 / 1,000 trending-video |

## google-trends-scraper

**Google Trends Scraper — Interest, Regions & Queries** · `khadinakbar/google-trends-scraper` · [Store page](https://apify.com/khadinakbar/google-trends-scraper) · build 1.7.23

Extract all 5 Google Trends data types: keyword interest over time, by region, related queries, related topics & daily trending searches. No API…

**Pick when:** Default demand-over-time check.

**Use cases:** Is interest in this idea rising, flat or seasonal?; Compare demand across countries.

**Input** (no field required; 29 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `keywords` | array |  | ["ChatGPT"] | Search terms to look up on Google Trends, e.g. ["ChatGPT", "Gemini"]. Any number up to 200 per run; Google compares 5 at a time, so longer lists run… |
| `outputFormat` | string enum: flat, summary |  | "flat" | Rows: one row per data point. A per-keyword Report output is coming on 11 January 2027. |
| `dataTypes` | array |  | ["interest_over_time", "related_queries"] | Which Google Trends data to collect. Report output with no choice here includes interest over time, regions, related queries and related topics.… |
| `geo` | string |  | "US" | Two-letter country code such as US, GB, IN or DE, or a region such as US-CA. Empty = worldwide. Default US. |
| `timeframe` | string enum: now 1-H, now 4-H, now 1-d, now 7-d, today 1-m, today 3-m, today 12-m, today 5-y… |  | "today 12-m" | Date range for trend data. Past month / 3 months / 12 months are the most reliable; 'all' (since 2004) is the slowest. Overridden by customTimeRange… |
| `maxResults` | integer |  | 1 | Limit 1 to 50000. Rows output: the most rows saved and charged. Report output: the most keyword reports charged. Empty = 500. Free Apify plan runs… |
| `startUrls` | array |  |  | Optional. Paste Google Trends explore links (https://trends.google.com/trends/explore?q=...). Their keywords are added to the list; the first link… |
| `spreadsheetUrl` | string |  |  | Optional. Link to a Google Sheet shared as "Anyone with the link can view". Keywords are read from the first column (a header row named keyword is… |
| `geos` | array |  |  | Optional. Up to 10 country or region codes, e.g. ["US", "GB", "DE"]. Each keyword is looked up in each one. When set, this replaces Country or region. |
| `customTimeRange` | string |  |  | Override 'timeframe' with a specific date range. Format: 'YYYY-MM-DD YYYY-MM-DD' (e.g. '2023-01-01 2024-01-01'). Leave empty to use the timeframe… |
| `comparison` | string enum: together, separate, all |  | "together" | How keywords share Google's 0-100 scale. together = keywords are compared in groups of 5. separate = each keyword alone. all = more than 5 keywords… |
| `regionResolution` | string enum: auto, COUNTRY, REGION, CITY, DMA |  | "auto" | Level of the interest-by-region breakdown. DMA works for the US only. |
| `includeCities` | boolean |  | false | Also return city-level interest with latitude and longitude when a country is set. |
| `includeLowVolumeRegions` | boolean |  | false | Also return regions where search volume is low. |

**Output** (dataset rows; 68 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | Type of row: interest_over_time, interest_by_region, related_query, related_topic, summary_stats, topic_suggestion, trending_search or… |
| `keyword` | string | The search keyword this data point belongs to. Populated for all types except 'trending_search'. |
| `geo` | string | Country or region code for this data. 'worldwide' if no geo filter was applied. |
| `timeframe` | string | The time range used for the query. E.g. 'today 12-m' for past 12 months. |
| `date` | string | Human-readable date label for interest_over_time records. Also the trending date for trending_search records. |
| `period` | string | Formatted time period shown on the Google Trends chart axis. Only present in interest_over_time records. |
| `value` | number | Relative interest score from 0 to 100. 100 = peak popularity. 0 = less than 1% of peak. Not an absolute search volume — it's relative to the… |
| `is_partial` | boolean | True if this data point covers an incomplete time period (e.g. the current week hasn't ended yet). Only present in interest_over_time records. |
| `geo_code` | string | ISO country or subdivision code for interest_by_region records. E.g. 'US-CA' for California. |
| `geo_name` | string | Human-readable name of the country or region. Only present in interest_by_region records. |
| `parent_geo` | string | The country or region that was used as the geo filter for this request. 'worldwide' if none. |
| `related_query` | string | A search query related to your keyword. Only present in related_query records. |
| `formatted_value` | string | Display-friendly version of the value field. For rising queries, this shows the percentage increase (e.g. '+950%' or 'Breakout'). |
| `is_rising` | boolean | True if this is a 'rising' query/topic (rapidly growing interest), false if it's a 'top' query/topic (consistently high interest). Only in… |
| `topic_title` | string | Display name of the related topic entity. Only present in related_topic records. |
| `topic_type` | string | Category of the topic entity (e.g. 'Topic', 'Software', 'Person'). Only in related_topic records. |
| `topic_mid` | string | Google Knowledge Graph entity ID (MID) for the topic. Useful for entity linking. Only in related_topic records. |
| `title` | string | The search query that is trending. Only present in trending_search records. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `result-item` (main) | $0.003 | $3.00 | One data record — an interest data point, regional value, related query, topic, or trending search. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/google-trends-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~google-trends-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## google-autocomplete-api

**Google Autocomplete Suggestions API** · `khadinakbar/google-autocomplete-api` · [Store page](https://apify.com/khadinakbar/google-autocomplete-api) · build 0.2.4

Get Google autocomplete suggestions with relevance scores and types for keyword batches: A-Z, question, number and custom expansion, many countries…

**Pick when:** Cheap first pass for search intent.

**Use cases:** What people type when searching a problem; Question and modifier ideas.

**Input** (`queries` required; 15 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array | yes | ["project management software", "best running shoes"] | One to 50 starting phrases sent to Google autocomplete, such as `project management software` or `best running shoes`. The Actor trims and… |
| `language` | string |  | "en" | Language hint sent to Google, for example `en`, `es`, or `pt-BR`. Defaults to `en`. Use `languages` instead to query several languages in one run. |
| `country` | string |  | "US" | Two-letter country hint sent to Google, for example `US`, `GB`, or `PK`. Defaults to `US`. Use `countries` instead to query several countries in one… |
| `languages` | array |  |  | Optional list of up to 5 language codes, for example `en`, `de`, `fr`. Overrides `language`. Every language is combined with every country, and each… |
| `countries` | array |  |  | Optional list of up to 5 two-letter country codes, for example `US`, `GB`, `DE`. Overrides `country`. Every country is combined with every language,… |
| `expansionMode` | string enum: none, suffix, prefix, both |  | "none" | Choose `none` for only the seed phrase, `suffix` for `seed a` through `seed z`, `prefix` for `a seed` through `z seed`, or `both`. Expansion… |
| `alphabet` | string |  | "abcdefghijklmnopqrstuvwxyz" | Unique single characters used only when prefix/suffix expansion is on, for example `abcdefghijklmnopqrstuvwxyz` or `abc123`. At most 36 unique… |
| `expansionPatterns` | array |  |  | Optional extra query variants for each seed: `questions` adds who/what/when/where/why/how/can/is/are/does/should/which in front, `prepositions` adds… |
| `customPatterns` | array |  |  | Optional own patterns, up to 30. Use `{seed}` where the seed goes, for example `best {seed}` or `{seed} for kids`. A pattern without `{seed}` is… |
| `maxDepth` | integer |  | 1 | `1` looks up only the seeds and their expansions. `2` also looks up each suggestion Google returned for a seed (highest relevance first) until… |
| `maxSuggestionsPerLookup` | integer |  | 15 | Keeps only the first N suggestions of each lookup, in Google order. Google returns up to 15. Does not change the price: a lookup is one event. |
| `minRelevance` | integer |  | 0 | Drops suggestions whose Google relevance score is below this value (scores are about 500 to 1300, higher is stronger). `0` keeps everything. A… |
| `dedupeSuggestions` | boolean |  | false | Keeps each suggestion only once per language and country across the whole run. A lookup left with no new suggestion is not saved and not charged. |
| `onlyWithSeedWords` | boolean |  | false | Drops suggestions that do not contain every word of the seed. Google sometimes fills the list with loosely related phrases. |

**Output** (dataset rows; 14 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `runId` | string | Apify run that produced this lookup record. |
| `seedQuery` | string | Original input query from which this lookup was generated. |
| `query` | string | Exact phrase sent to Google's autocomplete endpoint. |
| `expansion` | string enum: seed, prefix, suffix, questions, prepositions, numbers, custom, depth2 | Whether the lookup is the seed, an A-Z variant, a pattern variant, or a depth-2 follow-up. |
| `language` | string | Language hint sent in the autocomplete request. |
| `country` | string | Country hint sent in the autocomplete request. |
| `suggestions` | array | Ordered predictions returned for this lookup at collection time; an empty array is a valid response. |
| `suggestionCount` | integer | Number of distinct suggestions in this record. |
| `sourceUrl` | string | Exact public Google autocomplete endpoint URL used for this lookup. |
| `collectedAt` | string | ISO 8601 timestamp when Google responded. |
| `provider` | string | Source service that returned the suggestions. |
| `depth` | integer | 1 for seeds and their expansions, 2 for follow-up lookups on a returned suggestion. |
| `parentQuery` | string | For depth 2 only: the seed lookup whose suggestion became this query. |
| `suggestionDetails` | array | Same suggestions with Google relevance score, suggestion type and zero-based position in Google response. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `autocomplete-lookup` (main) | $0.0009 | $0.90 | One completed and saved Google autocomplete lookup (up to 15 suggestions with relevance scores), including a valid empty list. Not charged when your… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/google-autocomplete-api --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~google-autocomplete-api/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## keyword-search-volume-api

**Keyword Search Volume API — Bulk Google Volume + CPC** · `khadinakbar/keyword-search-volume-api` · [Store page](https://apify.com/khadinakbar/keyword-search-volume-api) · build 0.1.27

Get Google keyword search volume, CPC, competition and bid estimates in bulk for a keyword list you already have. Sample mode covers 25 keywords and…

**Pick when:** Use to size demand with numbers.

**Use cases:** Monthly search volume, CPC and competition for keywords.

**Input** (`keywords` required; 10 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `keywords` | array | yes | ["crm software for small business", "project management tool", "email marketing platform"] | List of keywords to look up. Each keyword gets one row per country with searchVolume, CPC, competition and bid estimates. Duplicates are removed.… |
| `mode` | string enum: sample, bulk, free_tier, bulk_paid |  | "sample" | Sample processes up to 25 keywords so you can check the output shape. Bulk processes up to 1,000 keywords per run. Both are billed the same way: see… |
| `countryName` | string |  | "United States" | Country for the search volume. Defaults to United States. Use the country name, such as United Kingdom, Germany or India. Ignored when Countries is… |
| `countries` | array |  |  | Optional. Compare several countries in one run, up to 5, such as United States, United Kingdom, Canada. Each country adds one request fee and one… |
| `languageName` | string |  |  | Language name matching the country, such as English, German or Spanish. Leave empty to use the main language of each country (English for United… |
| `includeCompetition` | boolean |  | true | Return competition (0-1 score) and competitionLevel (LOW/MEDIUM/HIGH). Included by default. |
| `includeLowTopOfPageBid` | boolean |  | true | Return lowTopOfPageBidUsd, the low estimate of what advertisers bid to appear at the top of the page. Included by default. |
| `includeHighTopOfPageBid` | boolean |  | true | Return highTopOfPageBidUsd, the high estimate of what advertisers bid to appear at the top of the page. Included by default. |
| `maxKeywordsPerBatch` | integer |  | 1000 | Keywords sent in each request for lists above 500. Default and maximum 1,000. Lists up to 500 are always one request per country. |
| `onPartialFailure` | string enum: return_partial, fail_if_any_batch_fails |  | "return_partial" | return_partial saves all successful batches and marks the run PARTIAL. fail_if_any_batch_fails stops immediately on the first batch error. |

**Output** (dataset rows; 16 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `keyword` | string | Input keyword with original spacing and casing. |
| `normalizedKeyword` | string | Lowercased keyword used for matching. |
| `countryName` | string |  |
| `languageName` | string |  |
| `searchVolume` | integer |  |
| `cpcUsd` | number |  |
| `competition` | number |  |
| `competitionLevel` | string |  |
| `lowTopOfPageBidUsd` | number |  |
| `highTopOfPageBidUsd` | number |  |
| `monthlySearches` | array |  |
| `source` | string | Which route produced the row. |
| `fetchedAt` | string | ISO timestamp when this row was written. |
| `status` | string enum: OK, NO_DATA | OK when search volume data exists. NO_DATA rows are saved free of charge. |
| `keywordDifficulty` | number | 0-100 ranking difficulty. Filled for lists up to 500 keywords per country; null otherwise. |
| `searchIntent` | string | Main search intent (informational, commercial, transactional, navigational). Filled for lists up to 500 keywords per country. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `dataforseo-volume-request` | $0.13 | $130.00 | Charged once for each successful Google Ads search-volume batch (up to 1,000 keywords per batch). |
| `keyword-metric` (main) | $0.0013 | $1.30 | Charged once for each keyword row persisted (OK or NO_DATA). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/keyword-search-volume-api --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~keyword-search-volume-api/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## keyword-fanout-longtail

**Keyword Fanout: Long-Tail Keyword Generator** · `khadinakbar/keyword-fanout-longtail` · [Store page](https://apify.com/khadinakbar/keyword-fanout-longtail) · build 0.1.8

Expand seed keywords into long-tail Google and YouTube autocomplete ideas. Unique rows with parent paths, relevance score, question flag and intent.…

**Pick when:** Use to build a keyword list from a seed.

**Use cases:** Expand one seed into long-tail keywords and questions.

**Input** (`seedKeywords` required; 18 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `seedKeywords` | array | yes | ["standing desk"] | Enter 1–20 seed phrases to research. For example, use standing desk or accounting software. Equivalent Unicode, case and whitespace variants are… |
| `maxResults` | integer |  | 200 | Save at most this many unique keyword rows across all seeds. Defaults to 200. Each delivered row is one keyword-discovered event. Reaching this cap… |
| `maxRequests` | integer |  | 50 | Bound the total autocomplete attempts, including failures and interrupted attempts. Defaults to 50. Requests run in small parallel groups (2 up to… |
| `maxDepth` | integer |  | 2 | Explore one to four discovery levels. Level 1 uses each seed and selected research modifiers; later levels query returned phrases. Defaults to 2. A… |
| `branchFactor` | integer |  | 3 | Schedule at most this many unseen suggestions from each response for deeper exploration. Defaults to 3. Source order selects branches. Excluded… |
| `expansions` | array |  | ["base", "questions", "comparisons"] | Select first-level query patterns: original seed, English question words, comparisons, prepositions or a–z suffixes. Later levels use discovered… |
| `language` | string |  | "en" | Set the autocomplete language hint, such as en, ar or pt-BR. Defaults to en. This does not translate research modifiers. English intent rules return… |
| `country` | string |  | "US" | Set a two-letter market hint such as US, GB or PK. Defaults to US. Google may also use the request location and current context. A country hint does… |
| `minWords` | integer |  | 3 | Keep returned phrases with at least this many whitespace-separated words. Defaults to 3. Use 1 for languages that do not commonly separate words… |
| `customModifiers` | array |  |  | Append up to 20 literal suffixes to each seed at level 1. For example, add for small apartments. Use native-language suffixes for international… |
| `excludeKeywords` | array |  |  | Exclude suggestions containing any of these literal case-insensitive fragments. Excluded phrases are neither returned nor recursively queried. Up to… |
| `requestDelayMillis` | integer |  | 300 | Wait this many milliseconds before each sequential source call. Defaults to 300 and cannot be below 100. Higher delays can reduce source pressure.… |
| `requestTimeoutSecs` | integer |  | 10 | Limit each source request, including its response body, to this many seconds. Defaults to 10. Failed attempts consume maxRequests. No paid provider… |
| `engines` | array |  | ["google"] | Choose where suggestions come from: google (web search) and/or youtube (video search). Defaults to google. Each phrase is saved once even if both… |

**Output** (dataset rows; 21 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Run-local hash of phrase and locale. |
| `keyword` | string | Source-returned suggestion after filters. |
| `seedKeywords` | array | Seeds whose queries returned this phrase; not semantic cluster inference. |
| `depth` | integer | Breadth-first graph level on first observation. |
| `wordCount` | integer | Number of whitespace-separated tokens; not linguistic segmentation. |
| `isLongTail` | boolean | Mechanical word-count heuristic, not measured demand or competition. |
| `intent` | string enum: informational, commercial, transactional, unknown | English rules; unknown for unsupported languages or phrases. |
| `intentMethod` | string | Versioned rule set used for the intent label. |
| `language` | string | Requested Google language hint. |
| `country` | string | Requested Google country hint. |
| `source` | string enum: google-autocomplete, youtube-autocomplete, amazon-autocomplete, ebay-autocomplete, tiktok-autocomplete | Autocomplete feed that first returned this phrase. |
| `retrievedAt` | string | UTC observation timestamp. |
| `pathsMayBeTruncated` | boolean | True when more than 20 distinct paths were observed for this phrase. |
| `discoveryPaths` | array | Observed parent-to-keyword edges with exact source queries and timestamps. |
| `sources` | array | Every selected feed that returned this phrase. |
| `parentKeyword` | string | Phrase whose query first returned this keyword (the seed at depth 1). |
| `firstSeenQuery` | string | Exact query that first returned this keyword. |
| `isQuestion` | boolean | English question-word rule; false for other languages. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `keyword-discovered` (main) | $0.0012 | $1.20 | One source-returned, filtered unique keyword persisted to the dataset with its observed discovery paths. No event for seed or modifier generation,… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/keyword-fanout-longtail --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~keyword-fanout-longtail/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-trending-videos-scraper

**TikTok Trending Videos Scraper** · `khadinakbar/tiktok-trending-videos-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-trending-videos-scraper) · build 2.1.4

Get the videos TikTok is pushing right now: 21 Explore categories, views per hour, engagement and age filters, only-new mode, any country. No login.…

**Pick when:** Use for cultural and content demand signals.

**Use cases:** What content is trending now in a niche or country.

**Input** (no field required; 20 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `feed` | string enum: explore, foryou, weeklyChart |  | "explore" | Which TikTok list to read. 'explore' is TikTok's curated trending feed (default, 21 categories). 'foryou' is the mixed For You feed. 'weeklyChart'… |
| `categories` | array |  | ["All"] | Explore categories to collect, for example Food, Comedy, Technology. Leave empty or choose All for the general feed. Categories apply to the default… |
| `maxResults` | integer |  | 50 | Maximum videos to return for each country (1–500; the weekly chart has 100 per country). Runs usually finish in seconds. Each returned video is one… |
| `region` | string enum: , US, GB, IN, BR, MX, ID, JP… |  |  | Two-letter country code, for example US, GB, DE. Leave empty for the default US-centered feed. Other countries return the general trending feed for… |
| `regions` | array |  |  | Several two-letter country codes in one run, for example ["US","GB","DE"] (up to 5). Overrides the single Country field. Max videos applies to each… |
| `chartCountry` | string enum: US, JP, VN, TH, ID |  | "US" | Weekly chart only: the country of the Top 100 chart. TikTok publishes it for US, JP, VN, TH and ID. The newest week appears a few days after it… |
| `chartSortBy` | string enum: views, engagement, sixSecondViews |  | "views" | Weekly chart only: rank the Top 100 by views, engagement rate or 6-second view rate (share of viewers who watched at least 6 seconds). |
| `organicOnly` | boolean |  | false | Weekly chart only: leave out videos whose reach came from paid promotion. |
| `minPlays` | integer |  | 0 | Only keep videos with at least this many views. 0 = no minimum. |
| `minLikes` | integer |  | 0 | Only keep videos with at least this many likes. 0 = no minimum. |
| `minEngagementRate` | number |  | 0 | Only keep videos where (likes + comments + shares) / views is at least this percent (0–100). Example: 5 keeps videos with 5% or higher. 0 = no… |
| `postedWithinDays` | number |  | 0 | Only keep videos published in the last N days (0–365). Example: 2 keeps videos from the last 48 hours. 0 = any age. |
| `language` | string |  |  | Only keep videos whose caption language matches this code, for example en, es, pt. Leave empty for all languages. |
| `excludeAds` | boolean |  | false | Drop videos TikTok marks as ads. |

**Output** (dataset rows; 80 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `rank` | number | Position in the trending feed for this run (1 = surfaced first). |
| `videoId` | string | TikTok's unique numeric ID for the video. Stable across runs. |
| `videoUrl` | string | Canonical TikTok video page URL (https://www.tiktok.com/@handle/video/ID). |
| `description` | string | The video caption / description text, including inline hashtags as written by the author. |
| `createTime` | string | ISO 8601 timestamp of when the video was published. Null if unavailable. |
| `durationSec` | number | Video length in seconds. Null if unavailable. |
| `authorHandle` | string | Creator's unique @username (without the @). |
| `authorName` | string | Creator's display name (nickname). |
| `authorId` | string | TikTok's internal user ID for the creator. |
| `authorVerified` | boolean | True if the creator's account is verified by TikTok. |
| `authorFollowers` | number | Creator's follower count at scrape time. Null if unavailable. |
| `playCount` | number | Total play (view) count for the video. |
| `likeCount` | number | Total likes (diggs) on the video. |
| `commentCount` | number | Total comment count. |
| `shareCount` | number | Total share count. |
| `saveCount` | number | Total saves (favorites/collects). |
| `engagementRate` | number | (likes + comments + shares) / views, rounded to 4 decimals. Null if views unavailable. |
| `musicId` | string | TikTok ID of the sound used in the video. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.006 | $6.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `trending-video` (main) | $0.002 | $2.00 | Each trending TikTok video extracted from the Explore/For You feed. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-trending-videos-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-trending-videos-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
