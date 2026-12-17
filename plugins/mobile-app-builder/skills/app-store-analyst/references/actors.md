# App Store Analyst: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [apple-app-store-all-in-one-scraper](#apple-app-store-all-in-one-scraper) | Default for anything on the Apple App Store. | none | $2.00 / 1,000 app-result |
| [google-play-all-in-one-scraper](#google-play-all-in-one-scraper) | Default for anything on Google Play. | none | $0.60 / 1,000 result-scraped |
| [appstore-reviews-scraper](#appstore-reviews-scraper) | Use when review volume matters more than listing metadata. | appIds | $0.15 / 1,000 review-returned |
| [app-store-aso-keyword-scraper](#app-store-aso-keyword-scraper) | Use for ASO keyword research on iOS. | none | $1.00 / 1,000 ranking-row |

## apple-app-store-all-in-one-scraper

**Apple App Store Scraper — Apps, Reviews & Charts** · `khadinakbar/apple-app-store-all-in-one-scraper` · [Store page](https://apify.com/khadinakbar/apple-app-store-all-in-one-scraper) · build 0.3.8

Scrape Apple App Store app details, reviews, keyword search, top charts and developer portfolios in one Actor, using Apple's public iTunes and RSS…

**Pick when:** Default for anything on the Apple App Store.

**Use cases:** Competitor App Store listings and metadata; Top charts by country and category; Keyword search results on the App Store; Developer portfolios; Review samples.

**Input** (no field required; 15 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array |  | ["https://apps.apple.com/us/app/instagram/id389801252", "notes app"] | What to scrape. Each item is auto-detected: an App Store app URL (https://apps.apple.com/us/app/instagram/id389801252), a numeric app ID (389801252… |
| `mode` | string enum: auto, app-detail, search, developer-apps, charts |  | "auto" | What to do with each query. 'auto' detects intent per query (URL/ID -> app detail or developer apps; keyword -> search). 'charts' ignores queries… |
| `country` | string |  | "us" | Two-letter code of the App Store storefront (e.g. 'us', 'gb', 'de'). Used when 'Storefront countries' is empty. NOT a language code: use 'gb' not… |
| `countries` | array |  |  | Optional list of two-letter storefront codes, up to 10. Each country is scraped on its own and its rows are charged on their own. Leave empty to use… |
| `includeReviews` | boolean |  | false | When true, every app returned by app-detail, search, or developer-apps mode is also enriched with its customer reviews (up to Max reviews per app).… |
| `maxReviewsPerApp` | integer |  | 200 | Upper bound on reviews fetched per app per storefront. Apple's public feed holds at most about 500 reviews per app per storefront. Defaults to 200.… |
| `reviewsSort` | string enum: mostRecent, mostHelpful |  | "mostRecent" | Order reviews are returned in. 'mostRecent' returns newest first (best for monitoring). 'mostHelpful' returns highest-voted first (best for… |
| `minStars` | integer |  |  | Keep only reviews with at least this many stars (1-5). Reviews filtered out are never charged. Defaults to 1. |
| `maxStars` | integer |  |  | Keep only reviews with at most this many stars (1-5). Use 1 and 2 to collect complaints. Reviews filtered out are never charged. |
| `reviewsSince` | string |  |  | Keep only reviews written on or after this date, format YYYY-MM-DD. Older reviews are never charged. Best with 'Most recent' sort. |
| `maxResults` | integer |  | 50 | Upper bound on apps returned per keyword search and per developer portfolio (max 200), and per chart (Apple's chart feed holds 100 rows, so charts… |
| `chartType` | string enum: top-free, top-paid, top-grossing, new-apps |  | "top-free" | Which chart to return when Mode is 'charts': top-free, top-paid, top-grossing, or new-apps (newest releases). Ignored in every other mode. Defaults… |
| `chartPlatform` | string enum: iphone, ipad, mac |  | "iphone" | Which App Store the chart is for: iphone, ipad or mac. Ignored when chart type is new-apps (iPhone only) and in every other mode. Defaults to… |
| `chartGenre` | string enum: all, 6014, 6016, 6017, 6015, 6023, 6018, 6000… |  | "all" | App Store category to filter the top chart by, when Mode is 'charts'. 'all' returns the overall chart. Ignored in every other mode. Defaults to 'all'. |

**Output** (dataset rows; 54 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string enum: app, review, chartEntry | Discriminator: 'app' = app metadata, 'review' = one customer review, 'chartEntry' = one top-chart ranking. |
| `query` | string | The input query this record was produced from. |
| `country` | string | Storefront country code. |
| `scrapedAt` | string | ISO-8601 timestamp of extraction. |
| `appId` | string | Numeric App Store app ID (trackId). |
| `bundleId` | string | App bundle identifier, e.g. com.burbn.instagram. |
| `appName` | string | App title. |
| `appUrl` | string | Canonical App Store URL. |
| `developer` | string | Developer / seller name. |
| `developerId` | string | Numeric developer (artist) ID. |
| `developerUrl` | string | Developer's App Store URL. |
| `price` | number | Numeric price in storefront currency. 0 for free apps. |
| `currency` | string | ISO currency code of the price. |
| `isFree` | boolean | True when the app is free to download. |
| `rating` | number | Average user rating across all versions (0-5). |
| `ratingCount` | integer | Total number of ratings across all versions. |
| `currentVersionRating` | number | Average rating for the current version (0-5). |
| `currentVersionRatingCount` | integer | Number of ratings for the current version. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `app-result` (main) | $0.002 | $2.00 | Per app metadata record or chart ranking entry. |
| `review` | $0.0002 | $0.20 | Per customer review returned. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/apple-app-store-all-in-one-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~apple-app-store-all-in-one-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## google-play-all-in-one-scraper

**Google Play Store Scraper — Apps, Reviews, Charts** · `khadinakbar/google-play-all-in-one-scraper` · [Store page](https://apify.com/khadinakbar/google-play-all-in-one-scraper) · build 1.1.3

Scrape Google Play app details, reviews, keyword search, top charts, similar apps and developer portfolios. The mode is detected automatically from…

**Pick when:** Default for anything on Google Play.

**Use cases:** Competitor Google Play listings, installs and ratings; Play Store keyword search and charts; Similar apps and developer portfolios; Play Store review samples; Data safety records.

**Input** (no field required; 17 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `mode` | string enum: auto, app-details, reviews, search, list, similar, developer |  | "auto" | What to scrape from Google Play. Leave as 'auto' to infer per item: a /store/apps/details URL or package id (e.g. 'com.duolingo') becomes… |
| `appIds` | array |  | ["com.duolingo"] | Google Play package IDs (e.g. 'com.duolingo') or full app URLs (e.g. 'https://play.google.com/store/apps/details?id=com.duolingo'). Used… |
| `startUrls` | array |  |  | Google Play URLs to scrape — app, search, or developer pages. Each URL is auto-classified when mode is 'auto'. Use this instead of 'appIds' when you… |
| `searchQuery` | string |  |  | Free-text keyword run on Google Play search (e.g. 'meditation timer'). Triggers search mode and returns matching apps with title, developer, score,… |
| `country` | string |  | "us" | Two-letter ISO country code for the Play storefront (e.g. 'us', 'gb', 'de', 'in'). Controls localized pricing, availability, ranking, and which… |
| `language` | string |  | "en" | Two-letter ISO language code for localized text such as descriptions and review content (e.g. 'en', 'es', 'fr'). Defaults to 'en'. Combine with… |
| `maxReviews` | integer |  | 100 | Reviews to fetch per app when mode is reviews or includeReviews is on. |
| `reviewsSort` | string enum: newest, rating, helpfulness |  | "newest" | Order in which reviews are returned: 'newest' (most recent first), 'rating' (highest score first), or 'helpfulness' (most thumbs-up first). Defaults… |
| `maxSearchResults` | integer |  | 30 | Maximum apps to return from a keyword search. Google Play caps search at roughly 250 results per query. Defaults to 30. Each result is one billable… |
| `listCollection` | string enum: TOP_FREE, TOP_PAID, GROSSING |  | "TOP_FREE" | Which top chart to pull in list mode: 'TOP_FREE', 'TOP_PAID', or 'GROSSING'. Defaults to 'TOP_FREE'. Combine with 'listCategory' to scope the chart… |
| `listCategory` | string |  |  | Optional Google Play category to scope the chart in list mode (e.g. 'GAME', 'GAME_ACTION', 'SOCIAL', 'PRODUCTIVITY', 'FINANCE'). Leave blank for the… |
| `maxListResults` | integer |  | 50 | Maximum ranked apps to return in list mode. Google Play charts cap at roughly 500 entries. Defaults to 50. Each entry is one billable result row… |
| `fullDetails` | boolean |  | false | Turn each search, chart, similar or developer row into a full app record (more fields, higher price per row). |
| `includeReviews` | boolean |  | false | When on in app-details mode, also fetch up to 'maxReviews' reviews for each app and emit them as separate review records. Off returns app details… |

**Output** (dataset rows; 48 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | Discriminator: 'app', 'review', 'searchResult', 'listEntry', 'similar', or 'developerApp'. |
| `appId` | string | Google Play package ID, e.g. com.duolingo. |
| `title` | string | App title. |
| `url` | string | Canonical Google Play URL of the app. |
| `developer` | string | Developer / publisher name. |
| `developerId` | string | Developer identifier used by /store/apps/dev. |
| `summary` | string | Short app summary. |
| `score` | number | Average star rating, 1–5. |
| `scoreText` | string | Formatted score text. |
| `ratings` | integer | Total number of ratings. |
| `reviews` | integer | Total number of text reviews. |
| `installs` | string | Human-readable install count, e.g. '1,000,000,000+'. |
| `minInstalls` | integer | Lower-bound numeric install estimate. |
| `price` | number | Price in the storefront currency; 0 for free apps. |
| `currency` | string | ISO currency code for the price. |
| `free` | boolean | True when the app is free to install. |
| `offersIAP` | boolean | True when the app offers in-app purchases. |
| `genre` | string | Primary category / genre name. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `review-scraped` | $0.00025 | $0.25 | Charged per Google Play review saved to the dataset. |
| `result-scraped` (main) | $0.0006 | $0.60 | Charged per search result, chart entry, similar app, or developer-portfolio app saved to the dataset. |
| `app-detail-scraped` | $0.0025 | $2.50 | Charged per full app-details record (50+ fields). Also for enriched search/chart/similar/developer results when fullDetails is on. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/google-play-all-in-one-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~google-play-all-in-one-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## appstore-reviews-scraper

**App Store Reviews Scraper - iOS & macOS Reviews** · `khadinakbar/appstore-reviews-scraper` · [Store page](https://apify.com/khadinakbar/appstore-reviews-scraper) · build 1.1.7

Scrape Apple App Store reviews for any iOS/macOS app across multiple countries in one run. Get ratings, titles, bodies, authors, versions, dates,…

**Pick when:** Use when review volume matters more than listing metadata.

**Use cases:** Large App Store review samples for complaint mining; Rating trends over time for one app.

**Input** (`appIds` required; 11 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `appIds` | array | yes | ["324684580"] | Add one or more Apple App Store apps per line. Accept numeric App IDs (e.g. 324684580) or full app URLs (e.g.… |
| `countries` | array |  | ["us"] | One or more lowercase two-letter App Store storefront codes (e.g. us, gb, de, jp, fr). Reviews are fetched from every selected country in a single… |
| `sortBy` | string enum: mostRecent, mostHelpful |  | "mostRecent" | Controls the order Apple returns reviews. Most recent prioritizes fresh feedback for monitoring. Most helpful prioritizes reviews with more… |
| `maxReviewsPerApp` | integer |  | 500 | Caps paid review rows for each app within each country storefront. Apple's RSS feed itself returns at most 500 reviews per app per country, so 1-500… |
| `maxReviews` | integer |  | 1000 | Sets the hard billing and output cap across all apps and countries. The Actor checks this limit before every paid dataset write. The default of 1000… |
| `ratingFilter` | array |  |  | Optionally list exact star ratings to include, such as [1] for one-star alerts or [4, 5] for testimonials. Leave the array empty to include every… |
| `dateFrom` | string |  |  | Optionally keep only reviews dated on or after this ISO 8601 date (e.g. 2026-01-01). Used for release-impact tracking and regression alerting.… |
| `dateTo` | string |  |  | Optionally keep only reviews dated on or before this ISO 8601 date (e.g. 2026-12-31). Filtering happens before billing. Leave empty for no upper… |
| `keywords` | array |  |  | Optionally keep only reviews whose title or body contains at least one of these case-insensitive substrings (e.g. crash, login, 課金). Useful for… |
| `minVoteSum` | integer |  | 0 | Optionally keep only reviews whose Apple helpfulness vote sum is at least this integer. Use to surface the most widely-endorsed feedback. Filtering… |
| `proxyConfiguration` | object |  | {"useApifyProxy": true} | Network used to reach Apple. The default (Apify proxy) works for every account. Change it only if you have your own proxy setup. |

**Output** (dataset rows; 18 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `reviewId` | string | Apple's stable numeric identifier for this review entry. |
| `appId` | string | The numeric Apple App Store identifier the review belongs to. |
| `appName` | string | Real app name from Apple's app lookup (null if the lookup was unavailable). |
| `developerName` | string | Seller or developer name shown in the App Store for this app. |
| `appStoreRating` | number | Current average star rating of the app in this country storefront (from the app lookup). |
| `appStoreRatingCount` | integer | Number of ratings behind the app average in this storefront. |
| `country` | string | Lowercase two-letter App Store storefront code the review was collected from. |
| `rating` | integer | Star rating assigned by the reviewer, from 1 to 5. |
| `title` | string | Review headline as written by the reviewer. Empty string when Apple returns none. |
| `body` | string | Full public review text. Empty string when Apple returns none. Unicode preserved for non-English storefronts. |
| `reviewerName` | string | Public display name chosen by the reviewer when available. |
| `reviewerUrl` | string | Apple reviewer profile URL when exposed by the feed. |
| `appVersion` | string | App version the reviewer was using when the review was submitted. |
| `date` | string | ISO 8601 timestamp of the review (updated field). |
| `voteSum` | integer | Net helpfulness vote sum reported by Apple (can be negative). |
| `voteCount` | integer | Total number of helpfulness votes cast on the review. |
| `reviewUrl` | string | Canonical Apple review URL when exposed by the feed link relations. |
| `scrapedAt` | string | ISO 8601 timestamp when the row was validated and saved. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `review-returned` (main) | $0.00015 | $0.15 | Charged only when one complete, schema-validated, filter-matching review is written to the default dataset. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/appstore-reviews-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~appstore-reviews-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## app-store-aso-keyword-scraper

**App Store & Google Play ASO Keyword Rank Scraper** · `khadinakbar/app-store-aso-keyword-scraper` · [Store page](https://apify.com/khadinakbar/app-store-aso-keyword-scraper) · build 0.1.12

Track where your app ranks for any keyword in the App Store and Google Play, see the top apps, get difficulty and popularity scores, and find…

**Pick when:** Use for ASO keyword research on iOS.

**Use cases:** App Store keyword ideas and ranking apps for a term; ASO keyword shortlists.

**Input** (no field required; 11 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `keywords` | array |  | ["meditation app", "sleep tracker"] | Search terms to check, one per line, for example 'meditation app'. Each keyword is searched once in each chosen store, so more keywords mean more… |
| `store` | string enum: both, apple, google |  | "both" | Which app store to search. Default: both. 'App Store and Google Play' runs every keyword twice, so it doubles rows and cost. |
| `country` | string |  | "us" | Two-letter country code of the store front, for example us, gb, de, in, br. Default: us. Ranks differ by country, so use one run per country. |
| `trackApps` | array |  |  | Optional. App Store ID (numbers, for example 571800810), Google Play package (for example com.calm.android) or a store link, one per line. Up to 20… |
| `topN` | integer |  | 10 | How many top apps to save as 'ranking' rows for each keyword and store. Default: 10; 0 skips them. Each saved app is one charged row. Google Play… |
| `includeScores` | boolean |  | true | On by default. Adds one 'keyword-score' row per keyword and store with difficulty, popularity and opportunity estimates (0-100), worked out from the… |
| `keywordIdeasForApps` | array |  |  | Optional. For each app (App Store ID, Google Play package or link) get the keywords it already ranks for, with monthly search volume and its rank,… |
| `maxIdeasPerApp` | integer |  | 200 | Most keyword ideas to save per app, 20 to 1,000. Default: 200. Only used when 'Keyword ideas for these apps' is filled. |
| `onlyRelevantIdeas` | boolean |  | false | Off by default: every keyword the app ranks for is saved and charged. On: off-topic ideas are dropped and not charged, so fewer ideas may come back.… |
| `language` | string |  | "en" | Two-letter language code, mainly for Google Play results and keyword ideas, for example en, de, es. Default: en. |
| `maxResults` | integer |  | 100000 | Stops the run after this many rows of any type, which also caps the cost. Default: 100,000. When the cap is hit the run ends PARTIAL and keeps the… |

**Output** (dataset rows; 45 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | Row kind: ranking, app-rank, keyword-score, keyword-idea, app-keyword-summary |
| `id` | string |  |
| `keyword` | string |  |
| `store` | string | apple or google |
| `country` | string |  |
| `language` | string |  |
| `checkedAt` | string |  |
| `rank` | integer |  |
| `appId` | string |  |
| `appName` | string |  |
| `developer` | string |  |
| `rating` | number |  |
| `ratingCount` | number | Number of ratings. App Store rows only; always null on Google Play rows from the main route (the source does not provide it). |
| `installs` | string |  |
| `installsMin` | number |  |
| `price` | number |  |
| `currency` | string |  |
| `genre` | string |  |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `ranking-row` | $0.001 | $1.00 | One app at one position in the App Store or Google Play results for one keyword. |
| `app-rank-check` | $0.0021 | $2.10 | Where one of your apps ranks for one keyword in one store, or that it is not in the results. |
| `keyword-score` | $0.0021 | $2.10 | Difficulty, popularity and opportunity estimate (0-100) for one keyword in one store. |
| `keyword-idea` | $0.003 | $3.00 | One keyword an app already ranks for, with its rank and monthly search volume. |
| `app-keyword-summary` | $0.03 | $30.00 | Once per app scanned for keyword ideas: how many keywords it ranks for, with totals. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/app-store-aso-keyword-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~app-store-aso-keyword-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
