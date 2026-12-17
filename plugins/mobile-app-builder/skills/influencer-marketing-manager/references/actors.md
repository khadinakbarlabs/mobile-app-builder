# Influencer Marketing Manager: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [instagram-niche-influencer-finder](#instagram-niche-influencer-finder) | Default discovery on Instagram. | none | $13.00 / 1,000 influencer-analyzed |
| [tiktok-user-search-scraper](#tiktok-user-search-scraper) | Default discovery on TikTok. | searchQueries | $2.00 / 1,000 profile-scraped |
| [youtube-search-scraper](#youtube-search-scraper) | Default discovery on YouTube. | searchQueries | $2.00 / 1,000 result |
| [influencer-marketing-intelligence-scraper](#influencer-marketing-intelligence-scraper) | Use after discovery to vet a shortlist. | none | $40.00 / 1,000 creator-intelligence-report |
| [tiktok-profile-scraper](#tiktok-profile-scraper) | Use to rank a TikTok shortlist. | none | $3.00 / 1,000 scraped-profile |
| [instagram-profile-stats-scraper](#instagram-profile-stats-scraper) | Cheap bulk size check. | usernames | $3.50 / 1,000 profile-stats-scraped |
| [youtube-channel-email-extractor](#youtube-channel-email-extractor) | Use only for creators already qualified. | none | $20.00 / 1,000 result-found |

## instagram-niche-influencer-finder

**Instagram Influencer Finder — Niche Search, Engagement & Emails** · `khadinakbar/instagram-niche-influencer-finder` · [Store page](https://apify.com/khadinakbar/instagram-niche-influencer-finder) · build 1.2.4

Find Instagram influencers by niche: describe a topic like 'vegan skincare' or paste known usernames, and get a ranked shortlist with followers,…

**Pick when:** Default discovery on Instagram.

**Use cases:** Ranked Instagram creator shortlist for a niche with engagement and contact routes.

**Input** (no field required; 25 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `topics` | array |  | ["vegan skincare"] | Use this to describe the niche each influencer should match. Enter plain phrases such as 'vegan skincare' or 'home coffee brewing'. The Actor… |
| `hashtags` | array |  |  | Use this to find creators who recently posted under a hashtag, such as 'veganskincare' or 'cleanbeauty'. The leading # is optional; up to 10… |
| `usernames` | array |  |  | Use this to score known creators without topic discovery, or alongside topics. Enter Instagram usernames or profile URLs such as 'natgeo' or… |
| `similarToUsernames` | array |  |  | Use this to find lookalike creators: enter up to 10 Instagram accounts you already like (usernames or profile URLs, such as 'pinchofyum'). Each… |
| `excludeUsernames` | array |  |  | Use this to skip creators you already contacted or listed. Paste up to 5,000 usernames or profile links. Skipped creators are never checked and… |
| `bioKeywords` | array |  |  | Use this to keep creators whose bio, name or category contains at least one of your words, such as 'vegan' or 'coach'. Up to 20 words, 2 to 40… |
| `maxInfluencers` | integer |  | 25 | Use this to cap the ranked influencer shortlist and its billable rows. Enter a whole number from 1 to 500; the default is 25. The actor enriches… |
| `minFollowers` | integer |  | 1000 | Use this to exclude small or spammy accounts from the shortlist. Enter a whole number such as 5000; the default is 1000, a common nano-influencer… |
| `maxFollowers` | integer |  | 500000 | Use this to keep the shortlist inside an affordable creator tier. Enter a whole number such as 100000; the default is 500000, which includes most… |
| `minEngagementRatePct` | number |  | 0 | Use this to drop creators whose audience rarely interacts. Enter a percentage such as 1.5; the default is 0, which keeps every influencer. The rate… |
| `requireEmail` | boolean |  | false | Use this when outreach-ready contacts are required. Enable it to keep only influencers that expose an email in their public business contact field… |
| `requireVerified` | boolean |  | false | Use this when the blue check is a campaign requirement. Enable it to keep only publicly verified accounts; the default is off. Verified status comes… |
| `lastPostWithinDays` | integer |  | 0 | Use this to keep only active creators. Enter a whole number such as 30 to require a post in the last 30 days; the default is 0, which turns the… |
| `minPostsInPeriod` | integer |  | 0 | Use this to keep only creators who post often. Set how many posts (from their 12 newest) must fall inside the period below; 0 turns the filter off.… |

**Output** (dataset rows; 46 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `username` | string | Public Instagram username without the @ prefix. |
| `fullName` | string | Public display name. |
| `profileUrl` | string | Canonical public Instagram profile URL. |
| `profilePicUrl` | string | Public profile picture URL, when available. |
| `biography` | string | Public biography text, when available. |
| `categoryName` | string | Public Instagram creator or business category, when available. |
| `isVerified` | boolean | Whether the profile is publicly verified. |
| `isBusinessAccount` | boolean | Whether the profile is flagged as a business account. |
| `followerCount` | integer | Public follower count at collection time. |
| `followingCount` | integer | Public following count, when available. |
| `postCount` | integer | Public media count, when available. |
| `followerTier` | string | Creator tier derived from follower count: nano (1K-10K), micro (10K-100K), mid (100K-500K), macro (500K+), or unknown. |
| `avgLikes` | number | Average likes across the analyzed recent posts. |
| `avgComments` | number | Average comments across the analyzed recent posts. |
| `engagementRatePct` | number | Average likes plus comments per recent post divided by followers, in percent. |
| `medianEngagementRatePct` | number | Median likes plus comments per analyzed post divided by followers, as a percentage. Less sensitive to one viral post than the average. |
| `postsAnalyzed` | integer | Number of recent posts used for the engagement average. |
| `latestPostAt` | string | ISO 8601 timestamp of the most recent analyzed post, when available. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `influencer-analyzed` (main) | $0.013 | $13.00 | One public Instagram influencer record enriched with recent-post engagement metrics, scored for niche relevance, filtered to the requested follower… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/instagram-niche-influencer-finder --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~instagram-niche-influencer-finder/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-user-search-scraper

**TikTok User Search Scraper - Creator Profiles** · `khadinakbar/tiktok-user-search-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-user-search-scraper) · build 0.2.4

Search TikTok users by keyword and extract public creator profiles with handles, bios, follower counts, verification, avatars and profile URLs. No…

**Pick when:** Default discovery on TikTok.

**Use cases:** Find TikTok creators by keyword.

**Input** (`searchQueries` required; 9 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQueries` | array | yes | ["Taylor Swift"] | Use this to find TikTok users or creators by keyword, brand, niche or person name. One query per line, for example Taylor Swift, beauty creator or… |
| `maxProfilesPerQuery` | integer |  | 50 | Use this to cap how many TikTok accounts are saved for each search query. Accepts integers from 5 to 300 (the search goes about 300 accounts deep).… |
| `maxPagesPerQuery` | integer |  | 10 | Use this as a safety cap on search depth. One page is about 30 accounts, so 10 pages reach about 300 accounts. Accepts integers from 1 to 500.… |
| `maxTotalProfiles` | integer |  | 5000 | Use this to cap the whole run across all search queries. Accepts integers from 1 to 50000. Defaults to 5000; the prefill is 50. This prevents… |
| `minFollowerCount` | integer |  | 0 | Use this to keep only accounts at or above a follower count, for example 10000 for micro-influencer discovery. Accepts 0 or any positive integer.… |
| `maxFollowerCount` | integer |  | 0 | Use this to keep only accounts at or below a follower count, for example 100000 to skip big celebrities. Accepts 0 or any positive integer. Defaults… |
| `verifiedOnly` | boolean |  | false | Use this to keep only accounts that TikTok marks as verified. Defaults to false so discovery is broad. Set true for brand safety, public figures or… |
| `excludePrivateAccounts` | boolean |  | false | Use this to skip accounts marked private by TikTok. Defaults to false. Set true when you only want public creator candidates. This does not bypass… |
| `includeRawData` | boolean |  | false | Use this to attach the original search result to each row, for debugging or custom parsing. Defaults to false. Not recommended for AI-agent runs… |

**Output** (dataset rows; 30 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | Record category. This actor returns one normalized TikTok user profile per dataset item. |
| `searchType` | string | TikTok search surface used for the row. This actor uses user search. |
| `query` | string | Search query that produced this TikTok user profile. |
| `resultPosition` | integer | Position within the normalized saved profile list for the query. |
| `page` | integer | Search call number that returned this account. |
| `cursor` | string\|number | Search position (offset) used for the call that returned this account. |
| `userId` | string | TikTok numeric user ID. |
| `userSecUid` | string | TikTok secure user ID used by some TikTok APIs and profile lookups. |
| `username` | string | TikTok handle. |
| `profileUrl` | string | Canonical public TikTok profile URL built from the username. |
| `nickname` | string | TikTok display name. |
| `bio` | string | Profile bio. The keyword search does not return bios, so this is empty unless the search result includes one. It is never filled with the display… |
| `bioLink` | string | Public bio link when the search result includes one. |
| `verified` | boolean | True when TikTok marks the account as verified, false when the search result shows no verified mark, empty if unknown. |
| `customVerify` | string | Verification label shown by TikTok (for example Verified account), when present. |
| `verificationType` | integer | TikTok verification type code. Not a verified flag by itself: use the verified field. |
| `avatarUrl` | string | Largest available TikTok profile avatar URL. |
| `avatarThumbUrl` | string | Smaller TikTok profile avatar URL when available. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `profile-scraped` (main) | $0.002 | $2.00 | Charged for each TikTok account saved to the dataset. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-user-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-user-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## youtube-search-scraper

**YouTube Search Scraper: Videos, Channels, Shorts** · `khadinakbar/youtube-search-scraper` · [Store page](https://apify.com/khadinakbar/youtube-search-scraper) · build 0.2.18

Scrape YouTube search results for videos, channels, playlists and movies with title, channel, views, duration, publish date and thumbnails. Every…

**Pick when:** Default discovery on YouTube.

**Use cases:** Find YouTube channels and videos for a topic.

**Input** (`searchQueries` required; 18 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQueries` | array | yes | ["how to bake sourdough"] | One or more free-text YouTube search terms, exactly as you would type them into the YouTube search bar (e.g. 'how to bake sourdough'). Each query is… |
| `maxResultsPerQuery` | integer |  | 50 | Maximum number of results to return for each search query, across pagination. The actor stops paginating once this many items are collected.… |
| `resultType` | string enum: all, video, channel, playlist, movie |  | "all" | Restrict results to a single content type on YouTube. 'all' returns the natural mix YouTube serves (videos, channels, playlists). Choose 'video',… |
| `sortBy` | string enum: relevance, uploadDate, viewCount, rating |  | "relevance" | Ordering of the search results, mirroring YouTube's own sort options. 'relevance' is YouTube's default ranking; the others sort by upload recency,… |
| `uploadDate` | string enum: any, lastHour, today, thisWeek, thisMonth, thisYear |  | "any" | Restrict to videos uploaded within a recent time window, matching YouTube's 'Upload date' filter chips. 'any' applies no time filter. Only… |
| `duration` | string enum: any, short, medium, long |  | "any" | Restrict videos by length, matching YouTube's 'Duration' filter. 'short' is under 4 minutes, 'medium' is 4–20 minutes, 'long' is over 20 minutes.… |
| `features` | array |  |  | Optional YouTube feature filters, applied together (e.g. ['hd','subtitles']). Mirrors YouTube's 'Features' filter chips such as Live, 4K, HD,… |
| `minViews` | integer |  | 0 | Drop videos with fewer views than this. 0 keeps everything. Channels and playlists are never dropped by this filter. |
| `maxAgeDays` | integer |  | 0 | Drop videos published more than this many days ago, based on the 'x days ago' text YouTube shows (approximate). 0 keeps everything. |
| `excludeShorts` | boolean |  | false | Drop YouTube Shorts (vertical videos up to 60 seconds) from the results. |
| `onlyShorts` | boolean |  | false | Return only YouTube Shorts (vertical videos up to 60 seconds). Searches YouTube's 'under 4 minutes' videos so Shorts are found. Overrides Exclude… |
| `dedupeAcrossQueries` | boolean |  | false | Return each video, channel or playlist only once even if several of your queries find it. By default each query keeps its own full result list. |
| `includeVideoDetails` | boolean |  | false | Adds likes, comment count, tags, category, exact publish date and full description to every video row. Billed per video with details as the… |
| `country` | string |  | "US" | Two-letter ISO country code used as YouTube's geo context (gl parameter), affecting which regional results and trending content appear (e.g. 'US',… |

**Output** (dataset rows; 29 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | Result kind: video, channel, playlist, or movie. |
| `query` | string | The search query that produced this result. |
| `source` | string enum: youtube, managed-fallback | Data source: 'youtube' (direct HTTP scrape) or 'managed-fallback' (last-resort managed path). |
| `position` | integer | 1-based rank of this result within its query. |
| `videoId` | string | YouTube video ID (for type=video/movie); null otherwise. |
| `playlistId` | string | YouTube playlist ID (for type=playlist); null otherwise. |
| `channelId` | string | YouTube channel ID of the owner/channel result. |
| `title` | string | Video/channel/playlist title. |
| `url` | string | Canonical URL to the video, channel, or playlist. |
| `channelName` | string | Owning channel display name. |
| `channelUrl` | string | URL of the owning channel. |
| `viewCount` | integer | Parsed numeric view count; null if unavailable (e.g. channel results). |
| `viewCountText` | string | Raw view count string as shown by YouTube (e.g. '1.2M views'). |
| `publishedTimeText` | string | Relative publish time as shown by YouTube (e.g. '2 years ago'). |
| `durationText` | string | Video length as shown (e.g. '10:23'); null for live/channels/playlists. |
| `durationSeconds` | integer | Video length in seconds, parsed from durationText. |
| `thumbnailUrl` | string | Highest-resolution thumbnail URL available. |
| `description` | string | Short description snippet shown under the result. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `result` (main) | $0.002 | $2.00 | Charged per YouTube search result (video, channel, playlist or movie) returned to the dataset. Price depends on your Apify plan. |
| `video-details` | $0.002 | $2.00 | Charged per video when 'Add video details' is on and likes, comments, tags or the exact date are returned for it. |
| `managed-fallback-query` | $0.01 | $10.00 | Charged once per query that uses the managed fallback after direct scraping is blocked, or when fallbackMode is always. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/youtube-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~youtube-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## influencer-marketing-intelligence-scraper

**Influencer Analytics Report: Instagram, TikTok, YouTube** · `khadinakbar/influencer-marketing-intelligence-scraper` · [Store page](https://apify.com/khadinakbar/influencer-marketing-intelligence-scraper) · build 0.4.5

Analyze known Instagram, TikTok and YouTube creators from a plain list of links. Get engagement, posting rate, sponsor signals, audience signals and…

**Pick when:** Use after discovery to vet a shortlist.

**Use cases:** Vet known creators: recent content, engagement, sponsorship cues.

**Input** (no field required; 6 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `creators` | array |  | ["https://www.instagram.com/natgeo/"] | Public creator profile links, one per line, for example https://www.instagram.com/natgeo/ or https://www.tiktok.com/@natgeo or… |
| `defaultPlatform` | string enum: instagram, tiktok, youtube |  |  | Only needed if some list entries are plain handles without a link or prefix. They are treated as this platform. |
| `maxRecentPosts` | integer |  | 5 | How many of each creator's latest public posts or videos are analyzed. 5 is a quick check, up to 20 gives a deeper view. Instagram returns at most… |
| `includePublicContacts` | boolean |  | false | Off by default. When on, each report adds an email or phone only if the creator shows it publicly (business contact button, bio text or channel… |
| `maxRunSeconds` | integer |  |  | Optional safety limit. When reached, the run stops starting new creators and returns what it has as a partial result. Leave empty to use the normal… |
| `creatorTargets` | array |  |  | Older input format, still accepted: a list of objects like {"platform":"instagram","handle":"natgeo"}. Prefer the simple list above. |

**Output** (dataset rows; 45 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | Stable item type for this report. |
| `platform` | string enum: instagram, tiktok, youtube | Social platform of this creator. |
| `profileId` | string | Public platform identifier when shown. |
| `handle` | string | Public handle without an at-sign. |
| `displayName` | string | Public name on the profile. |
| `bio` | string | Public biography or channel description. |
| `profileUrl` | string | Public profile link used as the source of this report. |
| `avatarUrl` | string | Public profile image link. |
| `followerCount` | integer | Public audience size at collection time. A snapshot, not a reach estimate. |
| `followingCount` | integer | Accounts followed, when the platform shows it. |
| `contentCount` | integer | Public posts or videos, when shown. |
| `totalViewCount` | integer | Platform total when shown. Meaning differs by platform (TikTok: total likes, YouTube: total views). |
| `verified` | boolean | Whether the platform shows a verified badge. Not an identity guarantee. |
| `privateAccount` | boolean | Whether the profile is marked private. |
| `category` | string | Business or creator category when the profile shows one. |
| `bioLink` | string | Website link shown on the profile. |
| `country` | string | Country shown on the channel page (YouTube). |
| `accountCreatedAt` | string | Account creation time or date when shown (TikTok time, YouTube join date text). |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `creator-intelligence-report` (main) | $0.04 | $40.00 | Charged when one validated public creator report is written, including a profile snapshot and available recent-content analysis. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/influencer-marketing-intelligence-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~influencer-marketing-intelligence-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-profile-scraper

**TikTok Profile Scraper — Followers, Bio & Influencer Score** · `khadinakbar/tiktok-profile-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-profile-scraper) · build 1.5.4

Get TikTok profile data by username: followers, hearts, videos, bio link, verification and a 0–80 Influencer Score to rank creators. $0.003 per…

**Pick when:** Use to rank a TikTok shortlist.

**Use cases:** Score known TikTok creators with an influencer score.

**Input** (no field required; 16 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `profiles` | array |  | ["example.creator", "sample.studio"] | Enter public TikTok usernames or profile URLs, one per line. Accepts example.creator, @example.creator, or https://www.tiktok.com/@example.creator.… |
| `usernames` | array |  |  | Optional. Same as TikTok usernames or profile URLs above, for tools and AI agents that send a usernames list. Merged with the other profile fields;… |
| `startUrls` | array |  |  | Optional. TikTok profile links such as https://www.tiktok.com/@example.creator. Merged with the fields above; duplicates are removed. Video and… |
| `maxResults` | integer |  | 10 | Cap how many profile rows this run processes, starting from the top of the profiles list. Use this as a cost control. Default 10, maximum 10000. |
| `searchKeywords` | array |  |  | Optional. One niche or topic per line, for example fitness or vegan recipes. The Actor finds public creators for each keyword, then returns the same… |
| `maxProfilesPerKeyword` | integer |  | 20 | How many creators to take from each keyword, 1 to 100. The overall Maximum number of profiles above still applies. |
| `verifiedOnly` | boolean |  | false | Return only accounts with a TikTok verification badge. Profiles that do not match are not returned and not charged. |
| `minFollowers` | integer |  |  | Return only profiles with at least this many followers. Leave empty for no minimum. |
| `maxFollowers` | integer |  |  | Return only profiles with at most this many followers. Leave empty for no maximum. |
| `shopSellersOnly` | boolean |  | false | Return only accounts that sell through TikTok Shop. Profiles where this cannot be confirmed are skipped. |
| `postedAfter` | string |  |  | Keep only creators whose newest video was posted on or after this date, written YYYY-MM-DD. Leave empty for no limit. Each date check is a separate… |
| `postedBefore` | string |  |  | Keep only creators whose newest video was posted on or before this date, written YYYY-MM-DD. Use with the field above to find inactive or recently… |
| `includeLastPostDate` | boolean |  | false | Off by default. When on, each returned creator gets last_post_at, the date of their newest video. Each date check is a separate charge… |
| `scrapeRecentVideos` | boolean |  | true | Kept so saved inputs keep working. Does not change the profile-only output. |

**Output** (dataset rows; 22 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `username` | string | TikTok username (handle) without the @ symbol. |
| `display_name` | string | The user's public display name as shown on their profile. |
| `bio` | string | The profile bio / description text. Null if not set. |
| `bio_link` | string | The clickable link in the user's bio (decoded URL). Null if no link is set. |
| `follower_count` | number | Total number of followers. |
| `following_count` | number | Number of accounts this user follows. |
| `heart_count` | number | Cumulative number of likes received across all videos. |
| `video_count` | number | Total number of videos posted on this profile. |
| `verified` | boolean | Whether the account has a TikTok verification badge. |
| `is_private` | boolean | Whether the account is set to private (content not visible to non-followers). |
| `avatar_url` | string | URL to the profile picture thumbnail. |
| `region` | string | Two-letter country code of the user's registered region. |
| `influencer_score` | number | Composite influence score from 0 to 80, derived from public profile-card stats: follower tier (0–30 pts), heart-to-follower loyalty ratio (0–20… |
| `profile_url` | string | Full TikTok profile URL. |
| `scraped_at` | string | ISO 8601 timestamp of when this profile was scraped. |
| `source_url` | string | The exact URL used to scrape this profile, for traceability. |
| `profile_status` | string enum: found, not_found, blocked | found when the public profile was read and the row was charged. not_found when TikTok says that username does not exist. blocked when the page… |
| `not_found_reason` | string | Why TikTok treated the username as missing. Present only on not_found rows. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `scraped-profile` (main) | $0.003 | $3.00 | Charged once per TikTok profile successfully scraped and returned in the dataset. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `post-date-check` | $0.0065 | $6.50 | Charged once per creator whose newest video date was read, only when the last post date add-on or a date filter is used. A failed check is not… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-profile-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-profile-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## instagram-profile-stats-scraper

**Instagram Profile Stats Scraper** · `khadinakbar/instagram-profile-stats-scraper` · [Store page](https://apify.com/khadinakbar/instagram-profile-stats-scraper) · build 0.1.7

Bulk-scrape public Instagram follower, following and post counts from usernames, @handles or profile URLs. One dataset row per profile with verified…

**Pick when:** Cheap bulk size check.

**Use cases:** Follower, following and post counts for many handles.

**Input** (`usernames` required; 5 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `usernames` | array | yes | ["natgeo", "@nasa", "https://www.instagram.com/instagram/"] | Instagram profiles to look up. Accepts usernames (natgeo), @handles (@nasa) or profile URLs (https://www.instagram.com/instagram/). Each value… |
| `deduplicate` | boolean |  | true | Collapse repeated handles to a single request after normalization. Keep this on for CRM lists that repeat the same creator. |
| `maxItems` | integer |  | 500 | Read at most this many input values, in list order. Use it as a cost ceiling for big lists. Default 500. |
| `maxRequestRetries` | integer |  | 2 | Extra tries per profile when a data source is busy or gives an incomplete answer. Default 2. |
| `requestTimeoutSecs` | integer |  | 30 | Seconds to wait for one profile before trying again. Default 30. |

**Output** (dataset rows; 22 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `input` | string | Exact username, @handle, or profile URL submitted for this row. |
| `username` | string | Normalized Instagram handle used for the lookup. |
| `profileUrl` | string | Canonical public profile URL, https://www.instagram.com/{username}/. |
| `followersCount` | integer | Public follower total (exact). Empty on rows that are not OK. |
| `followingCount` | integer | Public following total (exact). Empty on rows that are not OK. |
| `postsCount` | integer | Public post total (exact). Empty on rows that are not OK. |
| `isPrivate` | boolean | True when Instagram marks the account private. Public follower totals can still be present. |
| `isVerified` | boolean | True when Instagram shows the verified badge. |
| `fullName` | string | Display name shown on the public profile. |
| `source` | string | Where the data came from: public profile data. |
| `status` | string enum: OK, VALID_EMPTY, INVALID_INPUT, UPSTREAM_FAILED, FREE_PLAN_LIMIT | OK = saved and charged. VALID_EMPTY = no such public profile. INVALID_INPUT = not a username. UPSTREAM_FAILED = could not read after retries.… |
| `statusMessage` | string | Short explanation of the row outcome for operators and agents. |
| `scrapedAt` | string | ISO 8601 collection timestamp for this row. |
| `userId` | string | Instagram numeric user ID. |
| `isBusinessAccount` | boolean | True for business or creator accounts when known. |
| `biography` | string | Profile bio text. |
| `externalUrl` | string | Main link shown on the profile. |
| `bioLinks` | array | All links shown in the bio. |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `profile-stats-scraped` (main) | $0.0035 | $3.50 | Charged once per Instagram profile whose follower, following and post counts were saved with status OK. Not charged for not-found, failed or invalid… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/instagram-profile-stats-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~instagram-profile-stats-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## youtube-channel-email-extractor

**YouTube Channel Email Scraper — Emails, Phones & Socials** · `khadinakbar/youtube-channel-email-extractor` · [Store page](https://apify.com/khadinakbar/youtube-channel-email-extractor) · build 1.9.12

Find YouTube creator emails in bulk: search a niche for hundreds of channels, filter by subscribers, country and activity, stop at N emails. Checks…

**Pick when:** Use only for creators already qualified.

**Use cases:** Public business contact routes for YouTube channels.

**Input** (no field required; 31 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `channelUrls` | array |  |  | Use this when the user names specific YouTube channels. Accepts @handles, channel URLs (/@name, /channel/UC..., /c/, /user/), bare channel IDs, or… |
| `searchQueries` | array |  | ["fitness coach"] | Use this when the user describes a niche instead of naming channels (e.g. 'fitness coach', 'tech reviewer', 'real estate investing'). The Actor… |
| `nichePreset` | string enum: none, fitness, gaming, beauty, tech, finance, cooking, travel… |  | "none" | Pick a ready-made niche and the Actor searches 3 proven keywords for it. Works together with your own keywords. Leave on "No preset" to use only… |
| `similarToChannels` | array |  |  | Give one or more channels you like (URL or @handle). The Actor finds lookalike creators: channels YouTube recommends next to their latest videos,… |
| `searchCountry` | string |  |  | Two-letter country code that YouTube search results are tailored to (e.g. US, GB, IN, DE). Default US. Only affects searchQueries. |
| `expandSearch` | boolean |  | true | When a keyword runs out of YouTube results, keep going with related YouTube autocomplete keywords (e.g. "fitness coach" -> "fitness coach for… |
| `maxResults` | integer |  | 60 | Upper limit on channels checked across all inputs. Channels without an email are still saved (free) unless onlyWithEmail is on. Channels removed by… |
| `maxEmails` | integer |  | 5 | Stop the run once this many channels with a public email have been saved. This is what you pay for ($0.05 Channel Result each), so it doubles as a… |
| `onlyWithEmail` | boolean |  | false | When on, channels without a public email are checked but not saved, so the dataset contains only contactable channels. Rows without email are always… |
| `minSubscribers` | integer |  |  | Skip channels with fewer subscribers than this (e.g. 10000 for micro-influencers and up). Skipped channels are not saved, not charged and do not… |
| `maxSubscribers` | integer |  |  | Skip channels with more subscribers than this (e.g. 500000 to avoid mega-creators who rarely answer). |
| `countries` | array |  |  | Keep only channels whose About page lists one of these countries. Use names (United States, India) or two-letter codes (US, IN). Channels with no… |
| `activeWithinDays` | integer |  |  | Skip channels that have not uploaded a video in this many days (e.g. 30). Inactive creators rarely answer outreach. Skipped channels are free and do… |
| `minAvgViews` | integer |  |  | Skip channels whose latest uploads average fewer views than this (e.g. 1000). Filters out dead or bought-subscriber channels. Skipped channels are… |

**Output** (dataset rows; 50 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `channel_name` | string | The display name of the YouTube channel as shown on the channel page. |
| `channel_handle` | string | The @username handle of the YouTube channel (e.g. '@MrBeast'). Unique identifier on YouTube. |
| `channel_url` | string | Full URL to the YouTube channel page. |
| `channel_id` | string | Permanent YouTube channel ID (starts with UC). Stable even if the handle changes. |
| `subscriber_count` | string | Number of channel subscribers as displayed by YouTube (e.g. '250M subscribers'). Formatted string, not a number. |
| `subscriber_count_number` | integer | Subscriber count as a number, parsed from the displayed text (e.g. 70.2K -> 70200). Use it for sorting and filtering. |
| `video_count` | string | Total number of public videos on the channel as shown on the About page. |
| `total_views` | string | Cumulative view count for all videos on the channel. |
| `joined_date` | string | Date the channel was created, as shown on its About panel. |
| `country` | string | Country or region listed on the YouTube channel's About page. Null if not set by the creator. |
| `description` | string | The channel's About page description text (truncated to 1000 characters). Often contains contact info, niche, and links. |
| `email` | string | The best business contact email found for this channel. Public sources: YouTube About page, linked website, or link aggregator. Optional BYOK unlock… |
| `all_emails` | array | All email addresses found for this channel across all sources (YouTube About page, linked website, Linktree, etc.). Null if none found. |
| `has_business_email_button` | boolean | True when YouTube shows a sign-in-gated "View email address" button on the channel. The email behind that button is only returned with the optional… |
| `email_verified` | boolean | True when the primary email domain has a working mail server (DNS MX check). Null when there is no email or the check was off or inconclusive. |
| `email_domain_type` | string | free_provider (gmail, yahoo, outlook...) or custom_domain (the creator or company owns the domain). |
| `email_is_role` | boolean | True for shared inboxes such as info@, contact@, business@, booking@. |
| `email_is_duplicate` | boolean | True when this email was already saved for another channel in this run (or skip list). Not charged again. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `result-found` (main) | $0.02 | $20.00 | Charged when a channel record is persisted with a public-path email whose domain passed the mail-server check (About text, video descriptions,… |
| `inquiry-email-unlocked` | $0.12 | $120.00 | Charged only when the optional BYOK View-email unlock succeeds for a channel that had no public email. Requires caller YouTube session cookies.… |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `mailbox-checked` | $0.015 | $15.00 | Optional add-on, charged only when "Check that the mailbox exists" is turned on and a delivered channel email was actually checked (confirmed,… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/youtube-channel-email-extractor --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~youtube-channel-email-extractor/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
