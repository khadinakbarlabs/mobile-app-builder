# User Insights Researcher: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [reddit-search-scraper](#reddit-search-scraper) | Default for Reddit pain-point discovery. | none | $0.99 / 1,000 search-result-found |
| [reddit-comments-search-scraper](#reddit-comments-search-scraper) | Use when the useful evidence is in comments, not posts. | none | $2.40 / 1,000 comment-found |
| [reddit-trends-scraper](#reddit-trends-scraper) | Use to size community interest before deep mining. | none | $1.50 / 1,000 reddit-post |
| [trustpilot-reviews-scraper](#trustpilot-reviews-scraper) | Use when competitors are reviewed outside app stores. | companyIdentifiers | $0.50 / 1,000 review-scraped |
| [g2-product-reviews-scraper](#g2-product-reviews-scraper) | Use for business, SaaS or productivity apps. | none | $7.00 / 1,000 review-scraped |

## reddit-search-scraper

**Reddit Search Scraper** · `khadinakbar/reddit-search-scraper` · [Store page](https://apify.com/khadinakbar/reddit-search-scraper) · build 1.0.12

Search public Reddit posts by keyword, phrase or subreddit, with title, body, subreddit, author, score, comment count and date. Sort by relevance,…

**Pick when:** Default for Reddit pain-point discovery.

**Use cases:** Find threads where people describe a problem your app solves; Competitor complaints and switching stories.

**Input** (no field required; 12 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQuery` | string |  | "artificial intelligence trends" | Use this when the user wants to search public Reddit posts by keyword, topic, brand, phrase, or question. Plain text such as 'OpenAI API pricing', a… |
| `queries` | array |  |  | Optional extra search terms searched in the same run, up to 25 in total with searchQuery. Posts found by several terms are saved and charged once.… |
| `withinSubreddit` | string |  |  | Optional single subreddit for the search, with or without r/, such as 'learnpython' or 'r/MachineLearning'. For several communities use… |
| `withinSubreddits` | array |  |  | Optional list of up to 20 subreddits to search in one run, such as ['learnpython', 'r/MachineLearning']. Your search term is run inside each one,… |
| `maxResults` | integer |  | 25 | Maximum number of distinct Reddit posts to save across all search terms. Each saved post is charged as one result event; repeated posts are never… |
| `sortBy` | string enum: relevance, new, top, comments |  | "relevance" | How to sort Reddit search results. Use 'relevance' for the closest keyword match, 'new' for recent posts, 'top' for highly scored posts, or… |
| `timeFilter` | string enum: day, week, month, year, all |  | "month" | Time window for Reddit search results. Use 'day', 'week', 'month', 'year', or 'all'. Defaults to month for useful recent monitoring results. This is… |
| `postDateLimit` | string |  |  | Optional post creation cutoff applied after provider search results are returned. Use ISO 8601 format such as '2026-01-01' or… |
| `deepSearch` | boolean |  | false | When on, and one sort order runs out before maxResults is reached, the Actor also searches the other sort orders (new, top, comments) and merges… |
| `onlyNewSinceLastRun` | boolean |  | false | When on, posts saved by an earlier run with the same search terms and subreddit are skipped and not charged. Good for scheduled monitoring. The… |
| `excludePostIds` | array |  |  | Optional list of Reddit post IDs (such as 1xl3evj or t3_1xl3evj) to skip without charge, for example posts you already have. |
| `includeNsfw` | boolean |  | false | When enabled, includes Reddit posts marked NSFW in the dataset. Disabled by default to keep monitoring and business research outputs safer. This… |

**Output** (dataset rows; 23 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | Discriminator for the dataset row. This search-only actor returns 'search_result'. |
| `redditId` | string | Unique Reddit post identifier, usually prefixed with t3_. |
| `title` | string | The public Reddit post title returned by the search provider. |
| `body` | string | Selftext/body content of the Reddit post when available. Null for link posts or removed content. |
| `author` | string | Reddit username of the post author, prefixed with u/. Returns '[deleted]' when unavailable. |
| `subreddit` | string | Subreddit where the post was submitted, prefixed with r/. |
| `score` | integer | Reddit score reported by the provider for the post. |
| `commentCount` | integer | Number of comments reported for the post at scrape time. |
| `engagementScore` | integer | Score plus comment count, a quick way to rank posts by attention. |
| `url` | string | Direct Reddit permalink for the post. |
| `externalUrl` | string | External destination URL for link posts. Null for text posts and Reddit-hosted media. |
| `postType` | string | Content category inferred from Reddit metadata: text, link, image, video, or gallery. |
| `isNsfw` | boolean | Whether the post is marked Not Safe For Work by Reddit/provider metadata. |
| `isSpoiler` | boolean | Whether the post is marked as containing spoilers. |
| `isStickied` | boolean | Whether the post is pinned or stickied in its subreddit. |
| `createdAt` | string | ISO 8601 timestamp for when the Reddit post was created. |
| `ageHours` | number | Hours between the post time and the scrape time. |
| `sourceQuery` | string | Search query used to discover this result. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `search-result-found` (main) | $0.00099 | $0.99 | Charged once per distinct public Reddit post saved to the dataset. Repeated posts are not charged. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/reddit-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~reddit-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## reddit-comments-search-scraper

**Reddit Comments Search Scraper** · `khadinakbar/reddit-comments-search-scraper` · [Store page](https://apify.com/khadinakbar/reddit-comments-search-scraper) · build 1.1.1

Search public Reddit comments by keyword and get clean, structured records for social listening and research. Works with Apify MCP and the API.

**Pick when:** Use when the useful evidence is in comments, not posts.

**Use cases:** Pull comment-level quotes about a competitor or feature; Language users use for a problem.

**Input** (no field required; 15 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array |  | ["artificial intelligence"] | Use this to find public Reddit comments that mention one or more phrases. Pass phrases such as "AI coding assistant" or "best standing desk". Up to… |
| `subreddits` | array |  |  | Use this to search inside specific communities. Pass names such as "MachineLearning" or "r/MachineLearning", up to 10. Leave empty to search all of… |
| `subreddit` | string |  |  | Older way to limit the search to one community. Still works; it is added to the subreddits list. Prefer the subreddits list. |
| `author` | string |  |  | Use this to keep only comments written by one Reddit user. Pass a name such as "spez" or "u/spez". Leave empty for any author. |
| `maxComments` | integer |  | 100 | Use this to cap the comments saved across all phrases and communities, from 1 to 1,000. You are charged only for comments saved, so this also caps… |
| `sort` | string enum: relevance, new, top, comments |  | "relevance" | Use this to choose how matches are ordered. "Newest first" is best together with a date range because the search stops as soon as results get older… |
| `time` | string enum: hour, day, week, month, year, all |  | "all" | Use this for a quick time window. For exact dates use the date range fields below. "hour" is widened to the past day, so check the createdAt field… |
| `dateFrom` | string |  |  | Use this to keep only comments written on or after a date, in the form 2026-10-01 (UTC). Leave empty for no start date. |
| `dateTo` | string |  |  | Use this to keep only comments written on or before a date, in the form 2026-10-31 (UTC). Leave empty for no end date. |
| `maxDaysOld` | integer |  |  | Use this to keep only comments from the last N days, for example 30. If you also set an earliest date, the later of the two applies. Leave empty for… |
| `minScore` | integer |  |  | Use this to keep only comments with at least this Reddit score, for example 5. Comments whose score is hidden are skipped when this is set. Comments… |
| `exactPhrase` | boolean |  | false | Use this to keep only comments that contain your phrase word for word. When off, a comment is kept if it contains every word of your phrase in any… |
| `commentType` | string enum: all, top-level, replies |  | "all" | Use this to keep only top-level comments (direct answers to the post) or only replies to other comments. Rows from the backup source cannot tell the… |
| `includeNsfw` | boolean |  | false | Use this only when adult-marked public content fits your research. Off by default. It does not give access to private communities. |

**Output** (dataset rows; 23 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | Always comment for this focused actor. |
| `commentId` | string | Reddit comment identifier, usually prefixed t1_. |
| `commentUrl` | string | Canonical public Reddit URL for the comment. |
| `body` | string | Plain-text public comment body, or null when unavailable. |
| `author` | string | Reddit author name without the u/ prefix, or null for deleted authors. |
| `authorUrl` | string | Canonical public Reddit profile URL, when available. |
| `subreddit` | string | Canonical public community label with the r/ prefix. |
| `subredditUrl` | string | Canonical public community URL. |
| `postId` | string | Reddit post identifier that contains the comment. |
| `postTitle` | string | Containing post title, when Reddit returns it. |
| `postUrl` | string | Canonical public URL for the containing post, when available. |
| `parentId` | string | Parent comment id for replies, or the post id for top-level comments. |
| `score` | integer | Reddit score at retrieval time. |
| `createdAt` | string | ISO-8601 creation time, when Reddit returns it. |
| `isNsfw` | boolean | Whether Reddit explicitly marks the result as adult content. |
| `searchQuery` | string | Input phrase that matched the comment. |
| `source` | string | Always reddit-comments. |
| `scrapedAt` | string | ISO-8601 normalization time. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `comment-found` (main) | $0.0024 | $2.40 | Charged once for each public Reddit comment that matches your search and filters and is saved to the dataset. Platform usage is included. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/reddit-comments-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~reddit-comments-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## reddit-trends-scraper

**Reddit Trends Scraper** · `khadinakbar/reddit-trends-scraper` · [Store page](https://apify.com/khadinakbar/reddit-trends-scraper) · build 1.1.6

Find the fastest-rising Reddit posts in the subreddits you choose, ranked by points and comments per hour, with Rising fast labels and changes since…

**Pick when:** Use to size community interest before deep mining.

**Use cases:** Which subreddits and topics are rising for a niche.

**Input** (no field required; 12 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `subreddits` | array |  | ["artificial", "technology", "Futurology"] | Use this to choose which communities to watch. Enter names without r/, for example artificial, technology, Futurology. Defaults to artificial,… |
| `sort` | string enum: hot, rising, top, new |  | "hot" | Use this to pick the main feed. Accepted values: hot, rising, top, new. Defaults to hot. Use timeRange with top. The controversial feed is no longer… |
| `extraFeeds` | array |  |  | Use this to read more than one feed per subreddit in one run, for example ["rising","top"] next to the main sort. Posts found in several feeds are… |
| `timeRange` | string enum: hour, day, week, month, year, all |  | "week" | Use this when the top feed needs a time window: hour, day, week, month, year or all. Defaults to week. The hour window is widened to day because the… |
| `maxResults` | integer |  | 50 | Use this to cap how many posts are saved and charged. Accepted range 1 to 500, default 50. The best-ranked posts by trendScore are kept. Not a page… |
| `maxPagesPerSource` | integer |  | 2 | Use this to read deeper into each subreddit feed. Accepted range 1 to 10 pages (about 25 posts each), default 2. Not a result limit. |
| `minScore` | integer |  | 0 | Use this to drop low-score posts. Non-negative whole number, default 0. This is Reddit score (points), not trendScore. |
| `minComments` | integer |  | 0 | Use this to keep only posts with real discussion. Non-negative whole number, default 0. |
| `maxAgeHours` | integer |  |  | Use this to keep only fresh posts, for example 24 for the last day. Leave empty for no age limit. Applies to every feed. |
| `includeNsfw` | boolean |  | false | Use this when NSFW Reddit posts should be included in the dataset. Defaults to false, so NSFW records are skipped. Set true only when your workflow… |
| `trackChanges` | boolean |  | true | Use this to add isNewSinceLastRun, scoreChange and commentChange to each row, compared with your previous run of the same subreddits and feeds.… |
| `responseFormat` | string enum: concise, detailed |  | "concise" | Use this to choose detail. concise (default) returns the stable trend fields; detailed adds fullname and a text preview of self posts. Not a file… |

**Output** (dataset rows; 35 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `postId` | string | Reddit base36 post ID. |
| `rank` | integer | Position after ranking by trendScore (1 = fastest rising). |
| `title` | string | Reddit post title. |
| `subreddit` | string | Community where the post was submitted. |
| `author` | string | Reddit username when visible. |
| `postUrl` | string | External or Reddit URL attached to the post. |
| `permalink` | string | Canonical Reddit comments permalink. |
| `domain` | string | Linked domain shown by Reddit. |
| `score` | integer | Visible Reddit score when available. |
| `commentCount` | integer | Visible Reddit comment count. |
| `upvoteRatio` | number | Upvote ratio from Reddit JSON when available. |
| `createdAt` | string | Post creation time in ISO 8601 when available. |
| `ageHours` | number | Approximate post age at scrape time. |
| `isSelfPost` | boolean | Whether the post points to Reddit self text. |
| `isVideo` | boolean | Whether Reddit marked the post as video when known. |
| `isNsfw` | boolean | Whether Reddit marked the post as adult content. |
| `flair` | string | Post flair label when visible. |
| `sourceMode` | string | Whether this row came from a subreddit listing. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `reddit-post` (main) | $0.0015 | $1.50 | One ranked Reddit post saved to the dataset with trendScore, velocity, trend label, score, comments, author and links. Cheaper on paid Apify plans. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/reddit-trends-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~reddit-trends-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## trustpilot-reviews-scraper

**Trustpilot Reviews Scraper — Ratings, Replies & Sentiment** · `khadinakbar/trustpilot-reviews-scraper` · [Store page](https://apify.com/khadinakbar/trustpilot-reviews-scraper) · build 1.1.4

Extract Trustpilot reviews in bulk with rating, text, reviewer, date, verified status, company reply, TrustScore and a sentiment label. Works with…

**Pick when:** Use when competitors are reviewed outside app stores.

**Use cases:** Reviews of web-first competitors and subscription brands.

**Input** (`companyIdentifiers` required; 15 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `companyIdentifiers` | array | yes | ["postmarkapp.com"] | Domains (apple.com), Trustpilot review URLs (https://www.trustpilot.com/review/apple.com) or company names (Apple), one per line. Use this when the… |
| `maxReviewsPerCompany` | integer |  | 100 | How many reviews to save for each company. Trustpilot shows only 200 reviews per filter view to visitors; this Actor splits the view by star rating… |
| `filterStars` | array |  |  | Only keep these star ratings. Leave empty for all. Use for only negative (1, 2) or only positive (4, 5) reviews. |
| `languages` | array |  |  | Language codes such as en, de, fr, es, nl. Leave empty for English reviews (Trustpilot default). Use all for every language. |
| `filterDateRange` | string enum: , last30days, last3months, last6months, last12months |  |  | Quick date window. For an exact cut-off use Published after. |
| `publishedAfter` | string |  |  | Only reviews published on or after this date, for example 2026-01-31. Overrides Published within. |
| `lookbackDays` | integer |  |  | Only reviews from the last N days. Ignored when Published after is set. |
| `searchText` | string |  |  | Only reviews whose text contains this word or phrase, for example refund or delivery. |
| `topics` | array |  |  | Trustpilot topic ids such as delivery_service, customer_service, product, order, service. The ids a company supports are listed in its topic… |
| `reviewerCountries` | array |  |  | Two-letter country codes such as US, GB, DE. Only reviews from reviewers in these countries are saved. Applied after fetching, so narrow filters may… |
| `onlyVerified` | boolean |  | false | Only reviews Trustpilot marks as verified. |
| `onlyWithReplies` | boolean |  | false | Only reviews the company has replied to. |
| `sortBy` | string enum: recency, relevance |  | "recency" | Most recent first, or Trustpilot relevance order. |
| `includeCompanyInfo` | boolean |  | true | Adds company name, trust score, total reviews and categories to every row. |

**Output** (dataset rows; 34 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `reviewId` | string | Trustpilot's unique identifier for this review. |
| `reviewUrl` | string | Direct link to this individual review on Trustpilot. |
| `title` | string | The headline/title of the review as written by the reviewer. |
| `text` | string | Full body text of the review. |
| `rating` | integer | Numeric star rating given by the reviewer, from 1 (terrible) to 5 (excellent). |
| `publishedAt` | string | ISO 8601 timestamp when the review was published on Trustpilot. |
| `updatedAt` | string | ISO 8601 timestamp of the last update to the review. Null if never updated. |
| `experienceDate` | string | Date when the reviewer had the experience with the company (not when review was written). |
| `language` | string | ISO 639-1 language code of the review text. |
| `isVerified` | boolean | Whether the review is verified (came from an invitation or verified purchase). |
| `verificationLevel` | string | The specific verification method used, e.g. VERIFIED_ORDER or InvitationLink. |
| `reviewSource` | string | How the review was collected, e.g. InvitationLink, OrganicReview, API. |
| `usefulVotes` | integer | Number of users who found this review helpful. |
| `reviewerDisplayName` | string | Display name of the reviewer as shown on Trustpilot. |
| `reviewerCountry` | string | ISO 3166-1 alpha-2 country code of the reviewer. |
| `reviewerTotalReviews` | integer | Total number of reviews this reviewer has written on Trustpilot. |
| `reviewerAvatarUrl` | string | URL of the reviewer's profile image. |
| `reviewerId` | string | Trustpilot's internal identifier for the reviewer. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `review-scraped` (main) | $0.0005 | $0.50 | Per review extracted |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/trustpilot-reviews-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~trustpilot-reviews-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## g2-product-reviews-scraper

**G2 Reviews Scraper — Ratings, Pros & Cons** · `khadinakbar/g2-product-reviews-scraper` · [Store page](https://apify.com/khadinakbar/g2-product-reviews-scraper) · build 1.3.2

Get G2 product reviews and details: star ratings, pros, cons, reviewer role and company size. Paste product URLs or search by name. Up to 20 public…

**Pick when:** Use for business, SaaS or productivity apps.

**Use cases:** B2B and productivity app reviews, pros and cons.

**Input** (no field required; 7 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `startUrls` | array |  | [{"url": "https://www.g2.com/products/slack/reviews"}] | G2 product addresses to read, like https://www.g2.com/products/slack/reviews. The /reviews ending is optional. Use this or searchQuery. Category,… |
| `searchQuery` | string |  |  | Product name or keyword to search on G2, then scrape the matching products' reviews. Free text, e.g. 'project management software' or 'Salesforce'.… |
| `maxReviewsPerProduct` | integer |  | 10 | How many reviews to return for each product, 1 to 20. Default 10. G2 shows visitors who are not signed in at most 10 reviews per sort order, so 20… |
| `maxProductsPerSearch` | integer |  | 1 | With searchQuery, how many matching products to read (1 to 100). Default 5. Ignored when you only give startUrls. |
| `includeReviews` | boolean |  | true | With searchQuery: true (default) reads each matching product's reviews; false returns only product cards (name and address). |
| `sortReviewsBy` | string enum: newest, helpful |  | "newest" | Which reviews come first: 'newest' or 'helpful'. When you ask for more than 10, both orders are read and duplicates are removed. Default 'newest'. |
| `publishedAfter` | string |  |  | Keep only reviews published on or after this date, written as YYYY-MM-DD, for example 2026-01-31. Leave empty to keep all. Reviews without a date… |

**Output** (dataset rows; 23 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `platform` | string | Always "g2". |
| `recordType` | string | "review" for a review row, "product" for a product summary row. |
| `productName` | string | Software product name on G2. |
| `productSlug` | string | G2 product slug (single path segment, e.g. "slack"). |
| `productUrl` | string | Canonical G2 reviews URL for the product. |
| `productRating` | number | Aggregate product star rating (0–5). |
| `productReviewCount` | integer | Total number of reviews G2 reports for the product. |
| `vendor` | string | Vendor / brand that publishes the product. |
| `category` | string | G2 application category. |
| `rating` | number | This review's star rating (0–5). |
| `reviewTitle` | string | Review headline. |
| `reviewBody` | string | Full review text (problem-solving / general commentary, with the pros and cons split into their own fields). |
| `pros` | array | Reviewer-listed pros ("What do you like best?"). |
| `cons` | array | Reviewer-listed cons ("What do you dislike?"). |
| `subRatings` | object | Per-aspect ratings (ease of use, customer support, value for money, features, ease of setup, likelihood to recommend). |
| `reviewer` | object | Reviewer firmographics: name, title, companyName, companySize, industry, verified. |
| `reviewDate` | string | Review publish date, ISO 8601 UTC. |
| `reviewUrl` | string | Direct URL to the review when available. |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `review-scraped` (main) | $0.007 | $7.00 | Charged once per G2 review extracted with rating, body, pros, cons, sub-ratings, firmographics, date. |
| `product-found` | $0.01 | $10.00 | Charged once per product summary card in search mode. |
| `apify-actor-start` | $0.005 | $5.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/g2-product-reviews-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~g2-product-reviews-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
