# Lead Generation Specialist: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [universal-lead-finder](#universal-lead-finder) | Default lead discovery. | none | $3.00 / 1,000 lead-found |
| [b2b-lead-finder-enrichment](#b2b-lead-finder-enrichment) | Use after you have target companies. | none | $4.00 / 1,000 lead-basic |
| [contact-details-scraper](#contact-details-scraper) | Use to find contact routes for known sites. | none | $2.50 / 1,000 domain-result |
| [email-address-validator](#email-address-validator) | Always run before sending outreach. | emails | $0.90 / 1,000 email-validated |
| [journalist-request-finder](#journalist-request-finder) | Use for press and launch coverage. | none | $1.60 / 1,000 journalist-request |

## universal-lead-finder

**B2B Lead Finder — Emails, Phones & Contacts** · `khadinakbar/universal-lead-finder` · [Store page](https://apify.com/khadinakbar/universal-lead-finder) · build 1.0.29

Find B2B leads for any niche and location through Google search and a website crawl, with business name, emails, phones, social links and a lead…

**Pick when:** Default lead discovery.

**Use cases:** Find businesses for a B2B app, partnership or reseller list.

**Input** (no field required; 8 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQuery` | string |  | "dentists in Miami" | Use this when the user names a kind of business to find, for example 'dentists', 'plumbers' or 'accounting firms'. A city in the text ('dentists in… |
| `location` | string |  | "Miami, FL" | City (with state or region) or ZIP code to search, for example 'Miami, FL', 'Austin, TX' or '90210'. Required for a search unless the city is… |
| `countryCode` | string |  | "US" | Two-letter country code of the location (default US), for example US, CA, GB, AU. |
| `startUrls` | array |  |  | Use this field when the user provides specific company website URLs to extract contact info from. The actor will crawl each site for emails, phones,… |
| `maxResults` | integer |  | 50 | Number of leads to return, from 25 to 1000 (default 50). Each lead returned is one billable result. Memory is chosen from this number at start, so… |
| `crawlWebsites` | boolean |  | true | When on (recommended), the Actor visits each business website to find emails and social links. Turn off for the fastest run with phone, address and… |
| `includeSubpages` | boolean |  | true | If the home page shows no email, also read up to two contact or about pages. Slightly slower, finds more emails. |
| `proxyConfiguration` | object |  |  | Optional. Website reads go direct by default (fast and free). Turn on a proxy only if many sites block the Actor. |

**Output** (dataset rows; 28 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `business_name` | string | Business name as listed on its Google business profile (search mode) or taken from the website (URL mode). |
| `category` | string | Main business category from the listing (search mode); empty in URL mode. |
| `address` | string | Full street address of the business. |
| `city` | string | City where the business is located. |
| `state` | string | US state abbreviation where the business is located. |
| `zip` | string | Postal ZIP code of the business location. |
| `phone` | string | Primary business phone number from the listing (US format when 10 digits). |
| `website` | string | Business website (tracking parameters removed). Empty when the business has no website. |
| `email` | string | Best email found: published on the website or listing. Empty when none is public. |
| `all_emails` | array | All unique email addresses found across the business website pages. |
| `linkedin_url` | string | LinkedIn company or profile URL found on the website. |
| `facebook_url` | string | Facebook page URL found on the business website. |
| `twitter_url` | string | Twitter (X) profile URL found on the business website. |
| `instagram_url` | string | Instagram profile URL found on the business website. |
| `youtube_url` | string | YouTube channel URL found on the business website. |
| `rating` | number | Average star rating from the business listing (1.0-5.0). |
| `review_count` | integer | Number of ratings behind the star rating. |
| `lead_score` | integer | Data completeness score: +30 email, +20 phone, +15 website, +15 LinkedIn, +10 address, +5 Facebook, +5 Instagram. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `lead-found` (main) | $0.003 | $3.00 | Charged once per business lead delivered (name, phone, website, address; email and social links when the business publishes them). Platform usage is… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/universal-lead-finder --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~universal-lead-finder/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## b2b-lead-finder-enrichment

**CRM-Ready B2B Lead File from Google Maps** · `khadinakbar/b2b-lead-finder-enrichment` · [Store page](https://apify.com/khadinakbar/b2b-lead-finder-enrichment) · build 2.0.3

Get a CRM-ready B2B lead file from Google Maps: business name, phone, address, rating, website and up to 3 ranked emails per business with a…

**Pick when:** Use after you have target companies.

**Use cases:** Enrich a company list with firmographics and contacts.

**Input** (no field required; 6 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQueries` | array |  |  | Use for several searches in one run, e.g. the same business type in many cities. Each entry is a full query such as 'dentists in Miami' or 'law… |
| `searchQuery` | string |  | "dentists" | Business type or niche for a single search, e.g. 'dentists', 'marketing agencies', 'plumbers'. Not for one specific company name. Combined with… |
| `location` | string |  | "Miami, FL" | City, state, country or region, e.g. 'Miami, FL', 'London', 'Australia'. Added to searchQuery as 'in <location>'. Do not put the business type here. |
| `maxResults` | integer |  | 3 | Total number of businesses to return for the whole run (not per query). One lead = one charge. 60 or fewer runs on 512 MB, 61-300 on 1024 MB, over… |
| `enableEnrichment` | boolean |  | true | Set true to visit each business website (up to 7 pages) and find up to 3 emails, ranked best first, plus social links and a mail-server check. A… |
| `language` | string |  | "en" | Language code for Google Maps results, e.g. 'en', 'es', 'de'. Affects category and address wording. |

**Output** (dataset rows; 23 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `business_name` | string | The full name of the business as listed on Google Maps. |
| `email` | string | Best email found on the business's own website (first of emails). Null when enrichment is off or no email was found. |
| `emails` | array | Up to 3 emails found on the business website, best first. Each item has email, emailType (role or personal) and source page. Empty when enrichment… |
| `email_type` | string | 'personal' for named mailboxes (jane@) or 'role' for shared mailboxes (info@, sales@). Null when no email. |
| `phone` | string | Business phone number as listed on Google Maps, usually in local format. |
| `website` | string | Direct URL to the business's official website as listed on Google Maps. This is the URL used for email enrichment when enableEnrichment is true. |
| `address` | string | Full street address of the business including street, city, state, and zip code as listed on Google Maps. |
| `category` | string | Primary business category or type as classified by Google Maps. |
| `star_rating` | number | Average star rating on Google Maps on a scale of 1.0 to 5.0. Null if the business has no ratings yet. |
| `review_count` | integer | Total number of customer reviews on Google Maps. Null if the business has no reviews. |
| `opening_hours` | string | Current opening hours summary as shown on Google Maps, e.g. 'Open · Closes 6 PM' or 'Closed · Opens 9 AM Mon'. Useful for timing outreach calls… |
| `maps_url` | string | Direct URL to this business's Google Maps listing. Use this to view the full profile, reviews, and photos on Google Maps. |
| `linkedin_url` | string | URL to the business's LinkedIn company profile, extracted from the business website during enrichment. Only populated when enableEnrichment is true… |
| `twitter_url` | string | URL to the business's Twitter or X profile, extracted from their website during enrichment. Null if not found or enrichment was disabled. |
| `facebook_url` | string | URL to the business's Facebook page, extracted from their website during enrichment. Share/dialog links are filtered out — only direct profile URLs… |
| `instagram_url` | string | URL to the business's Instagram profile, extracted from their website during enrichment. Null if not found or enrichment was disabled. |
| `email_source` | string | The specific page URL where the email address was found during enrichment (e.g. the /contact page). Null if no email was found or enrichment was… |
| `email_verified` | boolean | Deprecated: same value as email_domain_mail_ok (true only when the domain accepts mail). Kept for one release; use email_domain_mail_ok. It does not… |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `lead-basic` (main) | $0.004 | $4.00 | One business from Google Maps (name, phone, address, rating, website). Charged when no email was found or email search is off. |
| `lead-enriched` | $0.01 | $10.00 | One business from Google Maps plus at least one email found on its website (up to 3 ranked emails, social links, mail-server check). Charged only… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/b2b-lead-finder-enrichment --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~b2b-lead-finder-enrichment/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## contact-details-scraper

**Contact Details Scraper: Emails, Phones & Socials** · `khadinakbar/contact-details-scraper` · [Store page](https://apify.com/khadinakbar/contact-details-scraper) · build 1.5.3

Find business websites from a search such as 'dentists in Miami' or paste URLs, and get one CRM-ready row per domain with emails, phones, WhatsApp,…

**Pick when:** Use to find contact routes for known sites.

**Use cases:** Public emails, phones and social links from company websites.

**Input** (no field required; 13 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `startUrls` | array |  | [{"url": "https://apify.com/contact"}, {"url": "https://www.mozilla.org/en-US/about/contact/"}] | Use this field when the user provides specific website URLs or domain URLs to extract contacts from. Each URL is crawled independently and returns… |
| `domains` | array |  |  | Paste public website domains such as apify.com, or full HTTP(S) URLs. Bare domains use HTTPS. Combines with startUrls and returns one record per… |
| `inputDatasetId` | string |  |  | Optional. Pick one of your own datasets that lists websites (a column named url, website or domain). They are scanned together with the websites… |
| `inputDatasetField` | string |  |  | Optional. Name of the dataset column that holds the website. Leave empty to try url, website, domain, websiteUrl and link. |
| `searchQueries` | array |  |  | Use this field when the user provides a business type, niche, or location query instead of specific URLs. Examples: 'dentists in Miami Florida',… |
| `maxPagesPerDomain` | integer |  | 10 | Maximum pages to read per website. Contact, About, Imprint and Team pages are read first, so a low number still reaches the pages that hold contact… |
| `maxDepth` | integer |  | 2 | How many links deep to follow from the start URL. Depth 1 = only the homepage + directly linked pages. Depth 2 = one more level. Increase for large… |
| `maxResults` | integer |  | 20 | Maximum number of websites to scan. With search queries, ask for at least 10. Websites with no contact details are returned free; only websites with… |
| `checkEmailDomains` | boolean |  | true | Checks whether each email's domain can receive mail (DNS lookup, no email is sent) and adds the result to email_details.mail_server. Turn off for… |
| `extractEmails` | boolean |  | true | Turn off to skip emails. A website counts as having contacts only through the kinds that are on. |
| `extractPhones` | boolean |  | true | Turn off to skip phone numbers and WhatsApp numbers. |
| `extractSocials` | boolean |  | true | Turn off to skip social profile links. |
| `proxyConfig` | object |  | {"useApifyProxy": true} | Proxy settings. Datacenter proxy is recommended for most websites. Use residential proxy only for sites that actively block scrapers. |

**Output** (dataset rows; 20 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `domain` | string | The root domain of the scraped website (e.g. 'acme.com'). |
| `company_name` | string | Business or organization name extracted from the website meta tags, copyright notices, or JSON-LD structured data. Null if not found. |
| `emails` | array | Deduplicated list of email addresses found on the domain. Sources: mailto links, JSON-LD, visible text, Cloudflare-obfuscated emails. |
| `email_details` | array | One entry per email, best contact first: type (role or personal), free_provider, same_domain (matches the website) and mail_server (true if the… |
| `phones` | array | Up to 10 distinct phone numbers found on the domain, tel: links first. Sources: tel links, JSON-LD structured data, body text pattern matching. |
| `phones_e164` | array | International format for numbers with clear country evidence (a + prefix, 00 prefix or North American format). Numbers without country evidence… |
| `whatsapp` | array | WhatsApp contact numbers extracted from wa.me or api.whatsapp.com links. |
| `social_links` | object | Object containing social media profile URLs found on the domain. Covers 14 platforms: linkedin, twitter, facebook, instagram, youtube, tiktok,… |
| `addresses` | array | Physical mailing addresses extracted from JSON-LD structured data or pattern-matched from US/UK/CA address formats in body text. |
| `pages_scraped` | number | Number of pages crawled on this domain to collect contact information. |
| `source_url` | string | The original starting URL that was provided as input or discovered via search query. |
| `scraped_at` | string | ISO 8601 timestamp of when this domain's contact data was saved. |
| `primary_email` | string | The highest-ranked email (role/personal and mail-server checks applied). Null if none. |
| `contact_found` | boolean | True when at least one email, phone, WhatsApp number or social profile was found. Only these rows are charged. |
| `scan_status` | string | COMPLETE (all pages read), PARTIAL (some pages failed), HOME_PAGE_ONLY (only the home page could be read) or UNREACHABLE (nothing could be read). |
| `empty_reason` | string | Plain-words reason when no contact was found. Null when contacts were found. |
| `pages_ok` | integer | Pages of this website that were read successfully. |
| `pages_failed` | integer | Pages of this website that failed or were refused. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.002 | $2.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `domain-result` (main) | $0.0025 | $2.50 | Charged once for each website where at least one email, phone number, WhatsApp number or social profile was found. Websites with no contact details… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/contact-details-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~contact-details-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## email-address-validator

**Email Address Validator — Bulk MX, Disposable, Role, Score** · `khadinakbar/email-address-validator` · [Store page](https://apify.com/khadinakbar/email-address-validator) · build 1.3.9

Validate email lists with RFC 5322 syntax checks, DNS MX lookup, disposable detection across 3,000+ domains, role and free-provider tags, typo…

**Pick when:** Always run before sending outreach.

**Use cases:** Check emails before outreach: syntax, MX, mailbox.

**Input** (`emails` required; 5 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `emails` | array | yes | ["test@gmail.com", "ceo@apify.com", "fake@thisdomaindoesnotexist123.io"] | List of email addresses to validate. Pass a single address as a one-item array. Each entry is normalized to lowercase before validation. Example:… |
| `checkSmtp` | boolean |  | false | When true, attempts a live SMTP RCPT TO probe to confirm the mailbox accepts mail. NOTE: most cloud platforms (Apify included, since it runs on AWS)… |
| `checkCatchAll` | boolean |  | false | When true and checkSmtp=true, probes a random non-existent address on the same domain to detect catch-all servers. Same cloud-port-25 caveat applies… |
| `concurrency` | integer |  | 10 | How many emails to validate in parallel. Higher = faster but may hit per-host rate limits and cause 'unknown' SMTP results. Recommended 5–15 for… |
| `timeoutMs` | integer |  | 8000 | Per-connection timeout for the SMTP probe. Strict mailservers can take 5–10s. Lower values increase 'unknown' verdicts; higher values increase run… |

**Output** (dataset rows; 20 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `email` | string | The original email address as supplied in input. |
| `normalizedEmail` | string | Trimmed, lowercased address. Null when syntax is invalid. |
| `status` | string enum: valid, invalid, risky, unknown | Verdict bucket. 'valid' = safe to send. 'invalid' = will bounce, suppress. 'risky' = catch-all, role, or disposable — send with caution. 'unknown' =… |
| `score` | integer | 0–100 deliverability score. ≥80 send, 50–79 review, <50 suppress. |
| `primaryReason` | string | Single most important reason for the verdict (e.g., smtp_accepted, mx_not_found, disposable_domain). |
| `reasons` | array | All applicable reason codes in pipeline order. |
| `isValidSyntax` | boolean | Passes RFC 5322 structure and length checks. |
| `hasMxRecord` | boolean | Domain resolves to one or more MX records. |
| `smtpCheck` | string enum: accepted, rejected, unknown, skipped | SMTP RCPT TO response: accepted (mailbox exists), rejected (550-class), unknown (timeout/greylist/disabled), skipped (checkSmtp=false or no MX). |
| `smtpCode` | integer | Final SMTP response code from the RCPT TO step. |
| `smtpResponse` | string | Raw SMTP response line for debugging. |
| `isFreeProvider` | boolean | Domain belongs to a public free email provider (gmail, yahoo, outlook, etc.). Useful for B2B segmentation. |
| `isRoleBased` | boolean | Local part is a role address (info@, sales@, admin@, …). Often unmonitored — lower personalization quality. |
| `isDisposable` | boolean | Domain is on the open-source disposable email blocklist (mailinator, 10minutemail, temp-mail, etc.). |
| `isCatchAll` | boolean | Domain accepts mail to any address. Null when checkCatchAll is off or inconclusive. |
| `suggestedEmail` | string | Did-you-mean suggestion for likely typos (e.g., 'jane@gmial.com' → 'jane@gmail.com'). Null when no plausible suggestion. |
| `domain` | string | Lowercased domain part (post-@). |
| `localPart` | string | Lowercased local part (pre-@). |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `email-validated` (main) | $0.0009 | $0.90 | Charged for each email address fully processed and pushed to the dataset. Includes RFC 5322 syntax check, DNS MX lookup,… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/email-address-validator --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~email-address-validator/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## journalist-request-finder

**Journalist Request Finder: #JournoRequest & HARO** · `khadinakbar/journalist-request-finder` · [Store page](https://apify.com/khadinakbar/journalist-request-finder) · build 0.1.8

Finds fresh journalist source requests in one list: #journorequest posts on X, Bluesky and Mastodon plus SourceBottle call-outs. Each row has…

**Pick when:** Use for press and launch coverage.

**Use cases:** Journalist and media requests looking for sources.

**Input** (no field required; 10 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `topics` | array |  |  | Only keep requests that mention at least one of these words or phrases, e.g. "fintech", "mental health", "small business". Case does not matter.… |
| `postedWithinHours` | integer |  | 48 | How far back to look, in hours. Default 48 (the last two days). Most requests are answered within a day, so 24 to 72 works best. Maximum 720 (30… |
| `maxItems` | integer |  | 100 | Most requests to return (1 to 5,000). Default 100; the form starts at 50. You pay only for requests saved, so this is also your cost cap per run.… |
| `sources` | array |  | ["x", "sourcebottle", "bluesky"] | Where to look. x = #journorequest and similar hashtags on X (Twitter); sourcebottle = SourceBottle call-outs; bluesky and mastodon = the same… |
| `sourceBottleEditions` | array |  | ["AU", "NZ", "UK"] | Which SourceBottle country editions to read: AU, NZ, UK, CA, US, SG. Default: all six. Only used when sourcebottle is in Sources. |
| `excludeWords` | array |  |  | Drop requests that mention any of these words, e.g. "podcast", "paid". Case does not matter. Leave empty to keep everything. |
| `onlyWithEmail` | boolean |  | false | Keep only requests whose text includes an email address. Default off. Emails come only from the public request text; nothing is looked up elsewhere. |
| `includeClosed` | boolean |  | false | By default, requests whose stated deadline has passed are left out. Turn on to keep them, e.g. for research. Default off. |
| `onlyNew` | boolean |  | false | Skip requests already returned by an earlier run of the same search (same sources, topics and editions). Default off. Turn on for hourly or daily… |
| `sortBy` | string enum: newest, deadline |  | "newest" | newest = most recent first (default); deadline = soonest deadline first, requests with no deadline last. |

**Output** (dataset rows; 31 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable ID: source plus the post or call-out ID, e.g. x:1866… or sourcebottle:123456. |
| `type` | string | Always journalist-request. |
| `source` | string | Where the request was found: x, sourcebottle, bluesky or mastodon. |
| `url` | string | Link to the original post or call-out. |
| `title` | string | Short headline: the call-out title or the first line of the post. |
| `text` | string | Full request text. |
| `outlet` | string | Publication or outlet named in the request, when stated. |
| `requesterName` | string | Display name of the person or account that posted it. |
| `requesterHandle` | string | Handle of the posting account. |
| `requesterType` | string | journalist or writer, request board, or the role stated on the call-out. |
| `requesterProfileUrl` | string | Link to the posting account's profile. |
| `requesterFollowers` | integer | Follower count of the posting account, when the source gives it. |
| `country` | string | Country of the call-out (SourceBottle). |
| `isVerifiedMedia` | boolean | SourceBottle marks the requester as verified media. |
| `needsLocalSource` | boolean | The journalist wants sources from their own country only. |
| `isPaidContribution` | boolean | true when the call-out says sources will be paid (usually guest posts or promotions). |
| `category` | string | Topic categories of the call-out, joined with '; '. |
| `hashtags` | array | Hashtags in the post. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `journalist-request` (main) | $0.0016 | $1.60 | Charged for each journalist request saved to your dataset, with outlet, deadline, hours left and any contact email written in the request. The same… |
| `apify-actor-start` | $0.0075 | $7.50 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/journalist-request-finder --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~journalist-request-finder/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
