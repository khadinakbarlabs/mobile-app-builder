# Ad Intelligence Analyst: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [meta-ad-library-scraper](#meta-ad-library-scraper) | Default for Meta ads. | none | $1.00 / 1,000 ad-result |
| [facebook-ads-library-scraper](#facebook-ads-library-scraper) | Use when you have exact page or ad IDs. | none | $1.00 / 1,000 ad-scraped |
| [tiktok-ads-library-scraper](#tiktok-ads-library-scraper) | Default for TikTok ads. | none | $0.90 / 1,000 ad-scraped |
| [google-ads-transparency-scraper](#google-ads-transparency-scraper) | Default for Google ads. | none | $0.90 / 1,000 scraped-ad |
| [linkedin-ads-scraper](#linkedin-ads-scraper) | Use for B2B apps. | none | $1.20 / 1,000 ad-found |
| [pinterest-ads-library-scraper](#pinterest-ads-library-scraper) | Use for lifestyle, food, home or fashion apps. | none | $0.12 / 1,000 ad-scraped |
| [snapchat-ads-scraper](#snapchat-ads-scraper) | Use for Gen Z audiences. | none | $2.00 / 1,000 ad-scraped |

## meta-ad-library-scraper

**Meta Ad Library Scraper — Ad Creatives, Spend & Targeting** · `khadinakbar/meta-ad-library-scraper` · [Store page](https://apify.com/khadinakbar/meta-ad-library-scraper) · build 1.4.7

Extract Facebook and Instagram ad creatives, spend ranges, impressions, targeting data and landing pages from Meta Ad Library. Works with Apify MCP…

**Pick when:** Default for Meta ads.

**Use cases:** Competitor Facebook and Instagram ads, copy and run dates.

**Input** (no field required; 22 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQueries` | array |  | ["running shoes"] | Words or phrases to look for in ads, one per line. Example: running shoes. |
| `advertiserNames` | array |  |  | Brand or company names. The Actor finds the matching Facebook page for each and shows which page it picked. Up to 25. |
| `advertiserPageIds` | array |  |  | Facebook page IDs, if you already know them. |
| `startUrls` | array |  |  | Paste a Meta Ad Library search link or a Facebook page link. Filters in the link are read for you. |
| `adId` | string |  |  | Look up one ad by its Ad Library ID. |
| `countries` | array |  | ["US"] | Two-letter country codes, for example US, GB, DE, or ALL. Up to 5. |
| `adStatus` | string enum: ALL, ACTIVE, INACTIVE |  | "ALL" | All ads, only ads running now, or only ads that stopped. |
| `adType` | string enum: ALL, POLITICAL_AND_ISSUE_ADS |  | "ALL" | All ads, or political and social-issue ads. Only political and social-issue ads come with spend and reach ranges. |
| `mediaType` | string enum: ALL, IMAGE, VIDEO, MEME, NONE |  | "ALL" | Only ads with this kind of media. |
| `publisherPlatforms` | array |  |  | Limit to facebook, instagram, messenger or audience_network. Leave empty for all. |
| `contentLanguages` | array |  |  | Advertiser-page ads language (two letters, for example EN). Only the first is used and only for advertiser pages. |
| `startDate` | string |  |  | Ads delivered on or after this date (YYYY-MM-DD). |
| `endDate` | string |  |  | Ads delivered on or before this date (YYYY-MM-DD). |
| `maxResults` | integer |  | 100 | Most ads to return in total, from 10 up to 10,000. You pay per ad returned. The Free Apify plan is limited to 50 per run. |

**Output** (dataset rows; 48 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `ad_id` | string | Meta's public ID for this ad. |
| `page_id` | string | Facebook page ID of the advertiser. |
| `page_name` | string | Name of the advertiser page. |
| `page_url` | string | Link to the advertiser's Facebook page. |
| `page_like_count` | integer | Followers of the advertiser page when shown. |
| `page_categories` | array | Categories of the advertiser page. |
| `ad_creative_body` | string | Main text of the ad. |
| `ad_creative_link_title` | string | Headline of the ad. |
| `ad_creative_link_caption` | string | Caption shown under the link, usually the site name. |
| `ad_creative_link_description` | string | Description line of the ad. |
| `ad_snapshot_url` | string | Link to this ad in the public Meta Ad Library. |
| `landing_page_url` | string | Where the ad's button sends people. |
| `landing_page_domain` | string | Website domain of the landing page. |
| `image_urls` | array | Picture links of the ad. |
| `video_urls` | array | Video links of the ad. |
| `carousel_cards` | array | Cards of a carousel ad with title, text, button and links. |
| `cta_type` | string | Call-to-action button type chosen by the advertiser. |
| `display_format` | string | Ad format such as IMAGE, VIDEO or CAROUSEL. |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `ad-result` (main) | $0.001 | $1.00 | One Ad scraped from Ads library |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/meta-ad-library-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~meta-ad-library-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## facebook-ads-library-scraper

**Facebook Ads Library Scraper - Meta Ad Spy** · `khadinakbar/facebook-ads-library-scraper` · [Store page](https://apify.com/khadinakbar/facebook-ads-library-scraper) · build 1.0.19

Scrape public Meta/Facebook Ad Library ads by keyword, Ad Library URL, advertiser page ID or name, or ad ID. Advertiser, copy, CTA, landing page,…

**Pick when:** Use when you have exact page or ad IDs.

**Use cases:** Meta ads by page ID, company or ad ID with landing pages.

**Input** (no field required; 33 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `mode` | string enum: auto, search, companyAds, adDetails |  | "auto" | Choose how to find ads. Auto uses ad IDs first, then company inputs, then keyword search. |
| `searchTerms` | array |  | ["running shoes"] | Keywords or exact phrases to search in the Meta Ad Library. Use this for competitor research by niche, offer, product category, or campaign theme. |
| `companyPageIds` | array |  |  | Facebook Ad Library page IDs. Use the page_id returned by company search or provider docs examples. |
| `companyNames` | array |  |  | Company names to resolve to Facebook Ad Library page IDs before scraping ads. Page IDs are more reliable when you have them. |
| `adIds` | array |  |  | Meta Ad Library archive IDs for direct detail lookup. |
| `adUrls` | array |  |  | Direct public Facebook Ad Library URLs such as https://www.facebook.com/ads/library?id=3557423444566854. Login-only, restricted, or… |
| `libraryUrls` | array |  |  | Paste Meta Ad Library search or advertiser-page URLs (facebook.com/ads/library/?q=...&country=US or ?view_all_page_id=...). Country, status, media… |
| `country` | string |  | "ALL" | Two-letter country code such as US, GB, DE, or ALL. Meta Ad Library provider APIs accept one country per request. |
| `countries` | array |  |  | Two-letter country codes such as US, GB, DE. Each country runs as its own search in the same run and gets an equal share of Max results; each ad row… |
| `status` | string enum: ACTIVE, INACTIVE, ALL |  | "ACTIVE" | Whether to return active, inactive, or all ads. |
| `mediaType` | string enum: ALL, IMAGE, VIDEO, MEME, IMAGE_AND_MEME, NONE |  | "ALL" | Filter by creative media type exposed by the provider. |
| `adType` | string enum: all, political_and_issue_ads |  | "all" | Search all ads or only political and issue ads. |
| `searchType` | string enum: keyword_unordered, keyword_exact_phrase |  | "keyword_unordered" | Use unordered keyword matching for broad discovery or exact phrase matching for precise research. |
| `sortBy` | string enum: total_impressions, relevancy_monthly_grouped |  | "total_impressions" | Sort keyword results by estimated impressions or recent relevance. |

**Output** (dataset rows; 58 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `adId` | string | Meta Ad Library archive ID. |
| `adUrl` | string | Direct Facebook Ad Library URL. |
| `pageId` | string | Facebook page ID running the ad. |
| `pageName` | string | Advertiser or page display name. |
| `pageUrl` | string | Facebook page/profile URL for the advertiser. |
| `pageProfilePictureUrl` | string | Advertiser profile image URL. |
| `pageLikeCount` | integer | Likes on the advertiser's Facebook page, from the same Ad Library answer. Null when not shown. |
| `pageCategories` | array | Facebook page categories of the advertiser, for example 'Clothing (Brand)'. |
| `pageIsDeleted` | boolean | True when the advertiser's Facebook page has been deleted. |
| `advertiserInstagram` | string | Instagram username of the advertiser. Filled when you search by company name (companyNames); null otherwise. |
| `advertiserInstagramFollowers` | integer | Instagram followers of the advertiser. Filled when you search by company name; null otherwise. |
| `advertiserVerified` | boolean | True when the advertiser's Facebook page has a verified badge. Filled when you search by company name; null otherwise. |
| `isActive` | boolean | Whether the ad is currently active. |
| `startDate` | string | ISO timestamp for when the ad started running. |
| `endDate` | string | ISO timestamp for when the ad ended or is scheduled to end. |
| `publisherPlatforms` | array | Meta platforms where the ad ran, such as FACEBOOK or INSTAGRAM. |
| `country` | string | Country ISO code from the creative snapshot when exposed. |
| `targetedCountries` | array | Countries targeted or reached when exposed. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.008 | $8.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `ad-scraped` (main) | $0.001 | $1.00 | Charged for each Facebook/Meta Ad Library ad record successfully written to the dataset. Cheaper on paid Apify plans. |
| `detail-enriched` | $0.005 | $5.00 | Charged for each saved ad that also got its EU/UK transparency record (total reach, age and gender by country, payer and beneficiary, targeting).… |
| `ad-analyzed` | $0.002 | $2.00 | Charged for each saved ad that got its AI read (hook, angle, offer type, call to action, audience guess, format, strengths, weaknesses). Only when… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/facebook-ads-library-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~facebook-ads-library-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-ads-library-scraper

**TikTok Ads Library Scraper** · `khadinakbar/tiktok-ads-library-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-ads-library-scraper) · build 1.1.19

Search TikTok's public Ads Library by advertiser, keyword, business ID or copied library URL for EU/EEA competitor ad research. Returns creative…

**Pick when:** Default for TikTok ads.

**Use cases:** Competitor TikTok ads in the EU/EEA ads library.

**Input** (no field required; 12 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `libraryUrl` | string |  |  | Currently unavailable: pasted TikTok Ads Library URLs are not supported while TikTok is not answering that kind of search, and a run with a URL ends… |
| `country` | string enum: ALL, AT, BE, BG, CH, CY, CZ, DE… |  | "ALL" | Use this only to search all countries (ALL, the default). Single-country searches are currently unavailable because TikTok is not answering that… |
| `searchQuery` | string |  | "adidas" | Use this when searching the public library by advertiser name or words in an ad, for example adidas. It accepts one phrase and defaults to adidas… |
| `searchType` | string enum: keyword, advertiser |  | "keyword" | Use this to tell TikTok whether searchQuery is a keyword or an advertiser name. Choose keyword for words appearing in creatives and advertiser for a… |
| `advertiserBusinessId` | string |  |  | Use this when you know TikTok's advertiser business ID and need an exact advertiser filter. Enter digits such as 6885261436319171329 together with… |
| `dateFrom` | string |  |  | Use this to keep only ads shown on or after this date, in YYYY-MM-DD format, for example 2026-01-01. Leave blank for no start limit on the fast… |
| `dateTo` | string |  |  | Use this to keep only ads first shown on or before this date, in YYYY-MM-DD format, for example 2026-03-31. Leave blank for no end limit. It must be… |
| `maxResults` | integer |  | 20 | Use this to cap the ads saved to the dataset. Enter a whole number from 1 to 5000; the default is 20 and each saved ad charges the ad-scraped event.… |
| `includeDetails` | boolean |  | false | Use this when you need each ad's targeting countries, age and gender groups, audience size and landing page. It defaults to false to keep runs fast… |
| `requestTimeoutSecs` | integer |  | 60 | Currently has no effect while the browser route is unavailable. Enter a value from 20 to 120; the default is 60. This is not the overall Apify run… |
| `countOnly` | boolean |  | false | Use this to find out how many public ads match a search without saving any. You pay only the start fee, no ad charges. The count comes from TikTok… |
| `adStatus` | string enum: all, active, inactive |  | "all" | Use this to keep only ads that are still running (active) or only ended ads (inactive). All keeps both. This is not a date filter. |

**Output** (dataset rows; 34 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `adId` | string | TikTok's public Ads Library identifier for this ad. |
| `adDetailUrl` | string | Public TikTok Ads Library link for this ad record. |
| `libraryUrl` | string | Reproducible filtered public Ads Library URL used for the row. |
| `country` | string | Two-letter country used for a browser-route search, or ALL when no country filter was set. |
| `searchQuery` | string | Advertiser name or keyword used to produce the record. |
| `advertiserName` | string | Advertiser display name exposed by TikTok. |
| `advertiserBusinessId` | string | TikTok advertiser business ID when available from public details. |
| `advertiserRegistryLocation` | string | Advertiser registration location exposed in the public detail response. |
| `sponsor` | string | Sponsor or paying entity when TikTok exposes it. |
| `auditStatus` | string | Normalized public ad status: ACTIVE, INACTIVE, or UNKNOWN. |
| `adType` | string | TikTok public-library ad type code when available. |
| `title` | string | Creative caption or title displayed by the public library. |
| `callToAction` | string | Public call-to-action label such as Watch now when exposed. |
| `landingPageUrl` | string | External destination URL shown by TikTok when exposed. |
| `advertisingObjective` | string | Public campaign objective such as Video views when available. |
| `firstShownAt` | string | ISO timestamp for the first appearance recorded by TikTok. |
| `lastShownAt` | string | ISO timestamp for the latest appearance recorded by TikTok. |
| `estimatedAudience` | string | TikTok public audience-size range for the ad when exposed. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `ad-scraped` (main) | $0.0009 | $0.90 | Charged for each validated TikTok Ads Library record written to the dataset. |
| `detail-enriched` | $0.006 | $6.00 | Charged only when the optional ad-detail lookup returns targeting countries, age and gender groups, audience size and landing page for an ad. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-ads-library-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-ads-library-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## google-ads-transparency-scraper

**Google Ads Transparency Scraper: Ads, Copy & Reach** · `khadinakbar/google-ads-transparency-scraper` · [Store page](https://apify.com/khadinakbar/google-ads-transparency-scraper) · build 1.7.3

Export Google Ads Transparency Center ads by domain, brand or advertiser ID: ad copy, images, run dates, countries, EU reach and new-ad alerts.…

**Pick when:** Default for Google ads.

**Use cases:** Competitor Google ads by domain or advertiser.

**Input** (no field required; 30 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQuery` | string |  | "nike.com" | One domain (e.g. nike.com) or one brand name (e.g. Nike; set Search By to Advertiser Name). For several targets use the lists below. Optional when… |
| `searchType` | string enum: domain, advertiserName |  | "domain" | Use 'domain' when searchQuery is a website domain like 'example.com'. Use 'advertiserName' when searchQuery is a brand name like 'Nike'. Domain… |
| `domains` | array |  |  | List of advertiser domains to search in one run, for example nike.com and adidas.com. Each domain is searched in turn. Use this instead of… |
| `advertiserIds` | array |  |  | List of Google advertiser IDs (AR followed by digits, from an advertiser page URL). Gets that exact advertiser's ads, with no name matching. |
| `advertiserNames` | array |  |  | List of brand or company names, for example Nike and HelloFresh. Each name is matched to Google's advertiser list (best match by ad count first).… |
| `creativeIds` | array |  |  | Exact ads to fetch, as an ad link (adstransparency.google.com/advertiser/AR.../creative/CR...) or 'AR...,CR...'. Up to 200. Full details are always… |
| `countryCode` | string |  | "US" | Two-letter country code (US, GB, DE ...) for ads shown in that country. Default US. Use ANY for all regions. For several countries at once use… |
| `countries` | array |  |  | Two-letter country codes searched in one pass, e.g. US, GB, CA. Up to 20. Overrides Country / Region when filled. |
| `adFormat` | string enum: ALL, TEXT, IMAGE, VIDEO |  | "ALL" | Filter by ad creative format. 'ALL' returns every format. 'TEXT' returns text-only search ads. 'IMAGE' returns display/banner ads. 'VIDEO' returns… |
| `platforms` | array |  |  | Only ads shown on these Google platforms: SEARCH, YOUTUBE, SHOPPING, MAPS, PLAY. Leave empty for all platforms. When exactly one platform is chosen,… |
| `startDate` | string |  |  | Only ads that were showing at some point inside the window that starts on this date. Written YYYY-MM-DD. If you give only this, the window ends… |
| `endDate` | string |  |  | Only ads that were showing at some point inside the window that ends on this date. Written YYYY-MM-DD. If you give only this, the window starts 365… |
| `topic` | string enum: ALL, POLITICAL |  | "ALL" | Political ads come with Google's spend and impression ranges. With Political and no advertiser, the run lists political ads for the chosen country. |
| `sortBy` | string enum: DEFAULT, SPEND, IMPRESSIONS, LAST_SHOWN |  | "DEFAULT" | Works only when Ad topic is Political (Google offers sorting only there). |

**Output** (dataset rows; 48 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `advertiser_name` | string | The display name of the advertiser as shown on Google Ads Transparency Center. |
| `advertiser_id` | string | Google's internal advertiser ID (format: AR followed by digits). Use this to look up more ads from the same advertiser directly. |
| `advertiser_domain` | string | The domain used in the search query to find this advertiser's ads. |
| `ad_id` | string | Google's unique identifier for this specific ad creative. |
| `ad_headline` | string | The main headline or title of the ad. Present for text ads and some display ads. |
| `ad_text` | string | The body text or description of the ad creative. Contains the main ad copy. |
| `ad_format` | string enum: TEXT, IMAGE, VIDEO, SHOPPING, UNKNOWN | The format/type of the ad creative. One of: TEXT, IMAGE, VIDEO, SHOPPING. |
| `ad_image_url` | string | Direct preview image associated with this creative, when exposed. Text and video creatives may also have image previews. |
| `ad_video_url` | string | YouTube link of a video ad, when the preview shows a YouTube video. |
| `destination_url` | string | The landing page URL users are taken to when they click the ad. |
| `regions_shown` | array | Region labels explicitly returned by the source; empty when unavailable. The requested filter alone is not region evidence. |
| `platforms` | array | Google platforms where this ad appears. Values: GOOGLE_SEARCH, YOUTUBE, DISPLAY, MAPS. |
| `first_shown_date` | string | Valid source-reported first shown date in YYYY-MM-DD form, when available. Public detail pages may omit it. |
| `last_shown_date` | string | Valid source-reported last shown date in YYYY-MM-DD form, when available. Dates may vary by source route, region and creative variation. |
| `is_political_ad` | boolean | True when Google marks the ad political; false when Google gives a non-political category; absent when Google does not say. |
| `scraped_at` | string | ISO 8601 timestamp of when this record was extracted. |
| `source_url` | string | The Google Ads Transparency Center URL that was scraped to produce this record. |
| `result_type` | string | 'ad' for an ad creative row, 'advertiser' for an advertiser summary row. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.001 | $1.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `scraped-ad` (main) | $0.0009 | $0.90 | Charged for each Google ad row saved to the dataset (or advertiser summary row). Ads dropped by your filters are never charged. |
| `image-saved` | $0.0015 | $1.50 | Only when 'Save ad images' is on: charged for each ad image copied into your run's storage. |
| `image-words` | $0.0004 | $0.40 | Only when 'Read words in image ads' is on: charged for each image ad where readable words were found. No charge when nothing readable is found. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/google-ads-transparency-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~google-ads-transparency-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## linkedin-ads-scraper

**LinkedIn Ads Scraper (Ad Library)** · `khadinakbar/linkedin-ads-scraper` · [Store page](https://apify.com/khadinakbar/linkedin-ads-scraper) · build 0.2.13

Scrape LinkedIn Ad Library ads by advertiser, payer, keyword or pasted Ad Library URL. Extract ad copy, creatives, landing-page click URL, CTA,…

**Pick when:** Use for B2B apps.

**Use cases:** B2B competitor ads on LinkedIn.

**Input** (no field required; 17 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchTerms` | array |  | ["monday", "crm software"] | Advertiser names, payer names, or ad-copy keywords to search in LinkedIn's public Ad Library. Use focused terms such as competitor names, product… |
| `startUrls` | array |  |  | Paste LinkedIn Ad Library URLs instead of, or in addition to, search terms. Search URLs such as… |
| `query` | string |  |  | Optional single search query alias for API and MCP callers. Ignored when search terms are provided. |
| `keyword` | string |  |  | Optional single keyword alias for API callers. Ignored when search terms or query are provided. |
| `searchMode` | string enum: accountOwner, payer, keyword |  | "accountOwner" | Where LinkedIn should match the search term. Advertiser searches company or advertiser name. Payer searches the entity paying for the ad. Keyword… |
| `countries` | array |  | ["US"] | ISO 3166-1 alpha-2 country codes where ads were served, e.g. US, GB, DE, FR. Use ALL to search all countries. Multiple countries are combined in one… |
| `country` | string |  |  | Optional single ISO country code alias for API and MCP callers. Ignored when countries are provided. |
| `dateOption` | string enum: last-30-days, current-month, current-year, last-year |  | "last-year" | LinkedIn date filter. Ignored when custom start or end dates are provided. |
| `startDate` | string |  |  | Optional custom start date in YYYY-MM-DD format. When set, the actor uses LinkedIn's custom date range filter. |
| `endDate` | string |  |  | Optional custom end date in YYYY-MM-DD format. Use with custom start date to narrow campaign windows. |
| `sortOrder` | string enum: DESCENDING, ASCENDING |  | "DESCENDING" | LinkedIn result ordering. Newest first is best for monitoring new competitor ads; oldest first is useful for historical review. |
| `maxResults` | integer |  | 100 | Hard cap on saved and billable ad records across all searches. Each saved ad is one ad-found event; detail enrichment adds one detail-enriched event… |
| `maxPagesPerSearch` | integer |  |  | LinkedIn returns about 24 ads per page. Leave empty to let the Actor choose from Maximum ads (payer searches scan 5 pages unless you raise this).… |
| `startPaginationToken` | string |  |  | Optional token from a previous run summary. Use it to resume a single search from a later LinkedIn page. |

**Output** (dataset rows; 33 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `adId` | string | Unique LinkedIn Ad Library numeric ad identifier. |
| `adUrl` | string | LinkedIn Ad Library detail URL. |
| `creativeType` | string | LinkedIn creative type code from the ad card. |
| `adFormat` | string | Human-readable ad format from the detail page when enrichment is enabled. |
| `advertiserName` | string | Company, page, or profile shown as the ad advertiser. |
| `payerName` | string | Entity shown as paid for by on the detail page when available. |
| `adRunStart` | string | Start date LinkedIn reports for this ad when transparency data is available. |
| `adRunEnd` | string | End date LinkedIn reports for this ad when transparency data is available. |
| `estimatedImpressions` | string | LinkedIn's disclosed total-impression range for eligible ads, not a measured exact count. |
| `impressionsMin` | integer | Lower bound of the disclosed impression range, parsed to a number (e.g. 5k-10k gives 5000). |
| `impressionsMax` | integer | Upper bound of the disclosed impression range, parsed to a number; null for open-ended ranges. |
| `impressionCountries` | array | Country-level impression shares disclosed by LinkedIn for eligible ads. |
| `targetingSummary` | array | Top targeting parameters LinkedIn discloses for eligible ads; this is not a complete audience definition. |
| `advertiserLogoUrl` | string | Advertiser logo image URL. |
| `advertiserLinkedInUrl` | string | LinkedIn company or profile URL linked from the ad. |
| `headline` | string | Ad headline or primary creative title. |
| `adCopy` | string | Primary ad commentary text. |
| `bodyText` | string | Secondary ad body text or description when present. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `ad-found` (main) | $0.0012 | $1.20 | Charged for each LinkedIn Ad Library ad saved to the dataset. Price falls with your Apify plan. |
| `detail-enriched` | $0.001 | $1.00 | Charged only when an ad detail lookup adds data (payer, dates, impressions, targeting, landing page) that the search result did not have. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/linkedin-ads-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~linkedin-ads-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## pinterest-ads-library-scraper

**Pinterest Ads Library Scraper - EU Ad Repository** · `khadinakbar/pinterest-ads-library-scraper` · [Store page](https://apify.com/khadinakbar/pinterest-ads-library-scraper) · build 2.0.7

Scrape the Pinterest Ads Library (EU, Norway, Brazil, Turkey): advertiser names, creatives, targeting, numeric reach and run dates. Many countries…

**Pick when:** Use for lifestyle, food, home or fashion apps.

**Use cases:** Competitor Pinterest ads.

**Input** (no field required; 13 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `countries` | array |  | ["FR"] | Countries whose public ad records to search, for example FR, DE, IT. Pick one or many (up to all 30: EU countries, Norway, Brazil, Turkey). Defaults… |
| `startDate` | string |  |  | First day to search, YYYY-MM-DD, for example 2026-01-01. Leave empty for the 31 days before the end date. The range can be up to 366 days; the Actor… |
| `endDate` | string |  |  | Last day to search, YYYY-MM-DD. Leave empty for today. Must be on or after the from date. |
| `advertiserNames` | array |  |  | Optional. Only ads from these advertisers, for example Zalando or Temu.France. Use the name as shown in the Pinterest Ads Repository (exact match).… |
| `adIds` | array |  |  | Optional. Look up specific ads instead of searching: paste ad IDs (for example 4602889996429476416) or repository links containing pin_id=. Up to… |
| `category` | string enum: ALL, ANIMALS, ARCHITECTURE, ART, BEAUTY, CHILDRENS_FASHION, DESIGN, DIY_AND_CRAFTS… |  | "ALL" | Optionally filter by Pinterest's public ad category, for example HOME_DECOR. Defaults to ALL and only controls the Ads Repository filter. Use it for… |
| `gender` | string enum: ALL, FEMALE, MALE, UNSPECIFIED |  | "ALL" | Optionally apply the Ads Repository's disclosed gender filter: ALL, FEMALE, MALE, or UNSPECIFIED. Defaults to ALL. It reflects Pinterest's public… |
| `age` | string enum: ALL, AGE_18_24, AGE_25_34, AGE_35_44, AGE_45_49, AGE_50_54, AGE_55_64, AGE_65_PLUS |  | "ALL" | Optionally apply Pinterest's public age-bucket filter, for example AGE_25_34. Defaults to ALL. Use the public filter values exactly as shown. This… |
| `onlyNewSinceDatasetId` | string |  |  | Optional, for daily watching. Pick the dataset of an earlier run of this Actor: ads already in it are skipped and not charged, so you only pay for… |
| `maxResults` | integer |  | 100 | Most ads to save, 1 to 10,000. Each saved ad is charged once; you are never charged for ads that are not saved. Free plan runs are limited to 10 ads. |
| `requestTimeoutSecs` | integer |  | 45 | How long to wait for one answer from the repository, 10 to 120 seconds. The default suits almost every run. |
| `includeAdvertiserNames` | boolean |  | true | On (default): each ad gets its advertiser name from its detail record. Pinterest limits how fast these can be read, so this adds roughly 1 to 3… |
| `simulateRefusal` | boolean |  | false | For automated tests only. Leave off. |

**Output** (dataset rows; 43 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `adId` | string | Pinterest ad (pin) ID in the public Ads Repository. |
| `repositoryUrl` | string | Public Ads Repository link for this ad. |
| `country` | string | Country code of the search that first found this ad; null for ad-ID lookups. |
| `matchedCountries` | array | Every searched country (code) whose results contained this ad. |
| `advertiserName` | string | Advertiser name disclosed in the repository (from the ad detail record). |
| `advertiserNames` | array | Every advertiser name the repository lists for the ad. |
| `title` | string | Title of the ad creative. |
| `creativeText` | string | Description text of the ad, cut at 1,500 characters. |
| `creativeType` | string | video, image, idea (multi-page) or unknown. |
| `imageUrl` | string | Ad image link as given by the repository. |
| `imageUrlLarge` | string | Larger (736 px) version of the ad image. |
| `videoUrl` | string | Ad video link when the ad is a video. |
| `creativeKey` | string | File key of the picture or video; ads with the same key use the same creative. |
| `creativeGroupSize` | integer | How many ads in this run share this creative (same picture or video). |
| `startDate` | string | First day the ad was shown (YYYY-MM-DD). |
| `endDate` | string | Last day the ad was shown (YYYY-MM-DD). |
| `daysRunning` | integer | Days from start date to end date (or to today if still running). |
| `isActive` | boolean | True when the end date is today or later. |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `ad-scraped` (main) | $0.00012 | $0.12 | Charged for each validated public Pinterest Ads Repository ad record written to the dataset. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/pinterest-ads-library-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~pinterest-ads-library-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## snapchat-ads-scraper

**Snapchat Ads Scraper** · `khadinakbar/snapchat-ads-scraper` · [Store page](https://apify.com/khadinakbar/snapchat-ads-scraper) · build 0.1.10

Scrape Snapchat ads from the Snap Ads Gallery API and Political Ads Library, with creatives, impressions, targeting and spend. Works with Apify MCP…

**Pick when:** Use for Gen Z audiences.

**Use cases:** Competitor Snapchat ads.

**Input** (no field required; 18 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `mode` | string enum: search, creator, political |  | "search" | Which Snapchat data source to scrape. 'search' queries the official EU Ads Gallery for a brand's commercial ads; 'creator' pulls sponsored/branded… |
| `advertiserName` | string |  | "Nike" | One paying advertiser to search in the Ads Gallery (e.g. 'Nike'). Use this OR 'Advertiser names'. Required in 'search' mode if no list is given. NOT… |
| `advertiserNames` | array |  | ["Nike", "Adidas"] | Several paying advertisers in one run, e.g. ['Nike','Adidas','Puma'] (up to 50). Fetched 4 at a time; the same ad is returned once. Names with no… |
| `countries` | array |  |  | EU/EEA countries (2-letter ISO codes) to include in 'search' mode. The Ads Gallery only covers ads delivered in these markets in the last 12 months.… |
| `status` | string enum: ANY, ACTIVE, PAUSED |  | "ANY" | Filter Ads Gallery results by delivery status. 'ANY' returns both active and paused ads; 'ACTIVE' only currently delivering ads; 'PAUSED' only… |
| `startDate` | string |  |  | Only return Ads Gallery ads delivered on or after this date. Use ISO-8601 format (e.g. '2025-01-01'). Leave empty for no lower bound. Applies only… |
| `endDate` | string |  |  | Only return Ads Gallery ads delivered on or before this date. Use ISO-8601 format (e.g. '2025-12-31'). Leave empty for no upper bound. Applies only… |
| `creatorName` | string |  |  | Creator / public profile name for 'creator' mode (e.g. 'kyliejenner'). Returns sponsored and branded content associated with that creator. Required… |
| `politicalYears` | array |  | ["2025"] | Years of the Political Ads Library archive to download in 'political' mode. Each year is a separate official Snap CSV archive of political/advocacy… |
| `politicalCountry` | string |  |  | Optional country filter for 'political' mode: a 2-letter code ('us'), a name ('United States') or several separated by commas ('us, gb, fr').… |
| `politicalCountries` | array |  |  | Same as the country filter but as a list, e.g. ['us','gb','fr'] or ['Norway']. Combined with the single filter if both are set. |
| `politicalSearchTerm` | string |  |  | Optional free-text filter for 'political' mode; keeps only rows containing this term (advertiser, organization, candidate, etc.). Case-insensitive… |
| `minImpressions` | integer |  | 0 | Keep only ads with at least this many total impressions (Ads Gallery and Political modes). 0 = no filter. Skipped ads are not billed. |
| `creativeTypes` | array |  |  | Keep only these creative or ad types, e.g. ['WEB_VIEW','APP_INSTALL','REMOTE_WEBPAGE']. Empty = all. Skipped ads are not billed. |

**Output** (dataset rows; 45 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `source` | string | Origin of the record: ads_gallery, creator_content, or political. |
| `id` | string | Snapchat ad / record identifier. |
| `name` | string | Internal ad/creative name. |
| `advertiserName` | string | Paying advertiser (Ads Gallery). |
| `payingAdvertiserName` | string | Paying advertiser (Political). |
| `adAccountName` | string | Ad account name. |
| `profileName` | string | Public Snapchat profile/handle. |
| `creatorName` | string | Creator handle (Creator mode). |
| `creatorUrl` | string | Creator profile URL (Creator mode). |
| `sponsorName` | string | Sponsoring brand of the content (Creator mode). |
| `sponsorUrl` | string | Sponsor profile URL (Creator mode). |
| `contentType` | string | Sponsored content type (Creator mode). |
| `contentUrl` | string | Sponsored content URL (Creator mode). |
| `thumbnailUrl` | string | Content thumbnail URL (Creator mode). |
| `status` | string | Delivery status (ACTIVE/PAUSED). |
| `creativeType` | string | Creative format, e.g. WEB_VIEW. |
| `adType` | string | Ad type, e.g. REMOTE_WEBPAGE. |
| `headline` | string | Ad headline text. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `ad-scraped` (main) | $0.002 | $2.00 | Per Snapchat Ads Gallery ad or creator content item returned. |
| `political-ad-scraped` | $0.002 | $2.00 | Per Political Ads Library record (spend + targeting). |
| `apify-actor-start` | $0.001 | $1.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/snapchat-ads-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~snapchat-ads-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
