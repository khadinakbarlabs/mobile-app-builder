# Social Media Analyst: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [tiktok-profile-videos-scraper](#tiktok-profile-videos-scraper) | Default for a known competitor TikTok account. | none | $0.72 / 1,000 video-scraped |
| [tiktok-search-scraper](#tiktok-search-scraper) | Use for topic research on TikTok. | none | $1.20 / 1,000 search-result-scraped |
| [tiktok-hashtag-scraper](#tiktok-hashtag-scraper) | Use for niche hashtag analysis. | none | $1.20 / 1,000 hashtag-video-found |
| [tiktok-comments-scraper](#tiktok-comments-scraper) | Use for audience reaction and objections. | none | $1.20 / 1,000 comment |
| [instagram-posts-scraper](#instagram-posts-scraper) | Default for a known Instagram account. | none | $1.20 / 1,000 scraped-post |
| [instagram-hashtag-scraper](#instagram-hashtag-scraper) | Use for niche hashtag analysis on Instagram. | none | $1.20 / 1,000 apify-default-dataset-item |
| [instagram-reels-search-scraper](#instagram-reels-search-scraper) | Use for short-form format research. | none | $1.50 / 1,000 apify-default-dataset-item |
| [youtube-channel-scraper](#youtube-channel-scraper) | Default for a known YouTube channel. | channelUrls | $6.00 / 1,000 channel-profile |
| [youtube-comments-scraper](#youtube-comments-scraper) | Use for objections and feature requests. | none | $0.60 / 1,000 scraped-comment |
| [x-twitter-search-scraper](#x-twitter-search-scraper) | Use for launch reactions and founder chatter. | none | $2.00 / 1,000 x-search-result |
| [threads-search-scraper](#threads-search-scraper) | Use when the audience is on Threads. | queries | $2.20 / 1,000 post-scraped |
| [social-media-sentiment-analyzer](#social-media-sentiment-analyzer) | Use for a quick sentiment summary. | none | $3.00 / 1,000 sentiment-analyzed |

## tiktok-profile-videos-scraper

**TikTok Profile Videos Scraper - All Posts & Stats** · `khadinakbar/tiktok-profile-videos-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-profile-videos-scraper) · build 0.4.5

Get every public video from TikTok profiles by username, URL or user id: views, likes, saves, captions, hashtags, subtitle and download…

**Pick when:** Default for a known competitor TikTok account.

**Use cases:** Competitor TikTok posting cadence and top videos.

**Input** (no field required; 23 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `profileHandles` | array |  | ["stoolpresidente"] | Creators to scrape. Accepts nike, @nike or https://www.tiktok.com/@nike. One row per video is returned, plus one stats row per profile. Not for… |
| `usernames` | array |  |  | Same as the field above: TikTok usernames such as nike or @nike. Use either field or both; duplicates are removed. |
| `startUrls` | array |  |  | TikTok profile URLs such as https://www.tiktok.com/@nike, when you already have links. Video links are not accepted. |
| `userIds` | array |  |  | Numeric TikTok user ids (for example 127905465618821121) or secure ids starting with MS4wLjAB. Useful when a creator changes their username. A… |
| `sections` | array |  | ["videos"] | videos = the creator's own posts (default). reposts = videos the creator reposted. liked = videos the creator liked (only when their liked list is… |
| `maxVideosPerProfile` | integer |  | 50 | Most videos saved per profile and per section. 1 to 10000. Defaults to 50; prefill 10 for a quick test. This is the main cost guard. |
| `maxTotalVideos` | integer |  | 10000 | Cap for the whole run across all profiles and sections. 1 to 50000. Defaults to 10000. Free Apify plans get up to 10 videos per run. |
| `includeProfileStats` | boolean |  | true | Adds one row per profile: followers, total likes, video count, posts per week, most active weekday and hour, median and average views, engagement… |
| `sortBy` | string enum: latest, popular |  | "latest" | latest = newest first (default). popular = most viewed first. Only-new mode always uses latest. |
| `postedAfter` | string |  |  | Only videos posted on or after this date, format YYYY-MM-DD (for example 2026-10-01). Older videos are skipped and not charged. |
| `postedBefore` | string |  |  | Only videos posted on or before this date (whole day counts), format YYYY-MM-DD. |
| `minLikes` | integer |  |  | Skip videos with fewer likes. Filters read at most twice the asked number of videos per profile, so a strict filter can return fewer rows. |
| `minPlays` | integer |  |  | Skip videos with fewer views. |
| `minComments` | integer |  |  | Skip videos with fewer comments. |

**Output** (dataset rows; 92 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | Row type: "video" for a video, repost or liked video; "profile" for the per-profile stats or status row. |
| `sourceType` | string | How this row was requested. This actor returns profile-feed videos. |
| `provider` | string | Data route that returned the row: main, backup-1 or backup-2. |
| `input` | string | Original creator handle or profile URL that produced this row. |
| `profileHandle` | string | Creator handle requested for this profile-feed row. |
| `sortBy` | string | Profile feed sort order used for this row. |
| `resultPosition` | integer | Position within the requested creator profile feed. |
| `page` | integer | Provider page number that returned this row. |
| `videoId` | string | TikTok video ID. |
| `videoUrl` | string | Canonical TikTok video page URL when it can be built or returned. |
| `caption` | string | TikTok video caption text. |
| `createdAt` | string | ISO 8601 timestamp when the video was published, if returned. |
| `authorUsername` | string | TikTok creator handle. |
| `authorNickname` | string | TikTok creator display name. |
| `authorVerified` | boolean | Whether TikTok marks the creator as verified. |
| `authorAvatarUrl` | string | Creator avatar image URL when returned by the provider. |
| `authorFollowerCount` | integer | Creator follower count if returned by the provider. |
| `region` | string | TikTok region code returned for the video. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `video-scraped` (main) | $0.00072 | $0.72 | Charged for each video, repost or liked video row saved to the dataset. Videos skipped by filters or only-new mode are not charged. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `profile-stats` | $0.0009 | $0.90 | Charged once per profile that was read, for its stats row (followers, posting rhythm, median views, best video). Rows for missing, private or failed… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-profile-videos-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-profile-videos-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-search-scraper

**TikTok Search Scraper - [Videos, Hashtags & Users]** · `khadinakbar/tiktok-search-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-search-scraper) · build 0.1.16

Scrape TikTok keyword, top, hashtag and user search results in one run: videos, creators, captions, engagement metrics and profile URLs. No cookies…

**Pick when:** Use for topic research on TikTok.

**Use cases:** Videos about a topic or competitor on TikTok.

**Input** (no field required; 16 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `searchQueries` | array |  | ["nike running"] | Keywords or phrases to search on TikTok. Used with Search Type. |
| `searchType` | string enum: keyword, top, users, all |  | "keyword" | Choose the TikTok search surface for Search Queries. All runs keyword, top, and user search for each query. |
| `keywordQueries` | array |  |  | Always run TikTok keyword video search for these queries, regardless of Search Type. |
| `topQueries` | array |  |  | Always run TikTok top search for these queries. Top search can include videos and photo carousels. |
| `hashtags` | array |  |  | Hashtags to search without or with #. Example: skincare or #skincare. |
| `userQueries` | array |  |  | Search TikTok creator profiles by keyword, brand name, or person name. |
| `maxResultsPerQuery` | integer |  | 100 | Maximum rows saved for each query, hashtag or user search. Each saved row is one billed result. Free plan runs are capped at 25 rows in total. |
| `maxPagesPerQuery` | integer |  | 20 | Safety cap for result-page pagination per search target. |
| `region` | string |  | "US" | Alpha-2 country code for TikTok search localization when supported by the provider. |
| `datePosted` | string enum: all-time, yesterday, this-week, this-month, last-3-months, last-6-months |  | "all-time" | Only return videos posted in this window: yesterday, this week, this month, last 3 months or last 6 months. Applies to keyword search; top search… |
| `publishTime` | string enum: all-time, yesterday, this-week, this-month, last-3-months, last-6-months |  | "all-time" | Same time window as Date Posted, but for top search only (videos and photo posts). If left empty it follows Date Posted. |
| `sortBy` | string enum: relevance, most-liked, date-posted |  | "relevance" | Sort order for keyword and top search where supported. |
| `includeRawData` | boolean |  | false | Include raw provider payloads on each row for debugging and custom downstream parsing. |
| `minViews` | integer |  | 0 | Skip videos with fewer plays than this. Applies to video rows only; creator rows are never filtered. 0 means no filter. |

**Output** (dataset rows; 47 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | video, top_result, or user. |
| `searchType` | string | keyword, top, hashtag, or users. |
| `query` | string | Search query or hashtag. |
| `hashtag` | string | Hashtag for hashtag search rows. |
| `resultPosition` | integer | Position within the normalized result list. |
| `page` | integer | Provider page number used to fetch the row. |
| `cursor` | string\|number | Cursor used for this provider page. |
| `contentType` | string | TikTok content type when returned. |
| `videoId` | string | TikTok video ID. |
| `videoUrl` | string | TikTok video URL. |
| `caption` | string | Video caption text. |
| `createdAt` | string | Video creation timestamp. |
| `authorId` | string | Video author ID. |
| `authorSecUid` | string | TikTok secure user ID. |
| `authorUsername` | string | Video author username. |
| `authorNickname` | string | Video author display name. |
| `authorVerified` | boolean | Whether the author is verified. |
| `authorAvatarUrl` | string | Author avatar URL. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `search-result-scraped` (main) | $0.0012 | $1.20 | Charged for each TikTok search result row successfully saved to the dataset. Cheaper on paid Apify plans. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-hashtag-scraper

**TikTok Hashtag Scraper - Video Analytics** · `khadinakbar/tiktok-hashtag-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-hashtag-scraper) · build 0.1.11

Scrape public TikTok hashtag videos: views, likes, comments, shares, saves, engagement rate, creator bio emails, hashtag totals, dates and ad flags.…

**Pick when:** Use for niche hashtag analysis.

**Use cases:** Content and volume under a hashtag.

**Input** (no field required; 25 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `hashtags` | array |  | ["fitness", "booktok"] | Use this when you want videos from one or more public TikTok hashtag feeds. Enter names with or without '#', for example 'fitness' or '#booktok'.… |
| `hashtagUrls` | array |  |  | Use this when you already have TikTok /tag/ URLs instead of plain hashtag names. Accepts URLs like 'https://www.tiktok.com/tag/skincare'. Empty by… |
| `maxVideosPerHashtag` | integer |  | 50 | Maximum videos to save and pay for per hashtag, after all filters. Accepts 1 to 10000, for example 100. Defaults to 50. This is a per-hashtag cap,… |
| `region` | string |  | "US" | Two-letter country code used to localize hashtag results. Use values like 'US', 'GB', or 'DE'. Defaults to 'US'. Not a language filter; use the… |
| `minViews` | integer |  | 0 | Keep only videos with at least this many plays/views. Use 100000 to focus on viral posts. Defaults to 0, which keeps all view counts. Filtered-out… |
| `minLikes` | integer |  | 0 | Keep only videos with at least this many likes. Use 5000 to focus on posts with proven engagement. Defaults to 0. Not a sort option; it removes rows… |
| `minComments` | integer |  | 0 | Keep only videos with at least this many comments. Use 100 to find discussion-heavy hashtag posts. Defaults to 0. Not for downloading comments; use… |
| `minShares` | integer |  | 0 | Keep only videos with at least this many shares. Use 100 to find posts spreading beyond the original audience. Defaults to 0. Not a share-export… |
| `minDurationSeconds` | integer |  | 0 | Keep only videos at least this many seconds long. Use 15 to skip very short clips. Defaults to 0. Videos missing duration are dropped only when this… |
| `maxDurationSeconds` | integer |  | 0 | Keep only videos no longer than this many seconds. Use 60 to focus on short-form clips. Defaults to 0, meaning no upper limit. Videos missing… |
| `includePhotoPosts` | boolean |  | true | TikTok hashtag feeds can include image carousel posts. Keep true to include them, or set false to keep video posts only. Defaults to true. Not a… |
| `postedWithinDays` | integer |  | 0 | Keep only videos posted in the last N days. Use 7 for the last week. Defaults to 0, which means any date. Combine with Posted after for a window. |
| `postedAfter` | string |  |  | Keep only videos posted on or after this date, for example '2026-10-01'. Leave empty for no start date. Not a relative date; use Posted within days… |
| `postedBefore` | string |  |  | Keep only videos posted on or before this date, for example '2026-11-01'. Leave empty for no end date. |

**Output** (dataset rows; 45 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `hashtag` | string | The TikTok hashtag feed that returned this row. |
| `provider` | string | Which data route served this row (primary-route or fallback-route). |
| `resultPosition` | integer | 1-based rank of the video within the hashtag results. |
| `page` | integer | Provider page the video was found on. |
| `isPhotoPost` | boolean | True when TikTok returned an image carousel post instead of a normal video. |
| `videoId` | string | TikTok aweme or video ID. |
| `videoUrl` | string | Canonical TikTok URL for this video when it can be inferred. |
| `caption` | string | Video caption or description text. |
| `createdAt` | string | ISO 8601 timestamp when the video was posted. |
| `durationSeconds` | integer | Video length in seconds. |
| `region` | string | TikTok region code returned for the video. |
| `authorId` | string | Creator numeric user ID when exposed by TikTok. |
| `authorSecUid` | string | Creator stable secUid when exposed by TikTok. |
| `authorUsername` | string | Creator TikTok handle without the @ prefix. |
| `authorNickname` | string | Creator display name. |
| `authorVerified` | boolean | Whether the creator account is verified. |
| `authorAvatarUrl` | string | Creator profile picture URL. |
| `authorBio` | string | Creator profile bio when the hashtag feed includes it. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `hashtag-video-found` (main) | $0.0012 | $1.20 | Charged once per TikTok hashtag video saved to the dataset after filters. Filtered-out videos are never charged. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-hashtag-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-hashtag-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## tiktok-comments-scraper

**TikTok Comments Scraper - Replies & Authors** · `khadinakbar/tiktok-comments-scraper` · [Store page](https://apify.com/khadinakbar/tiktok-comments-scraper) · build 1.0.15

Scrape public TikTok video comments with replies, authors, likes, timestamps, pinned status, language and source video URL. No login or cookies…

**Pick when:** Use for audience reaction and objections.

**Use cases:** What viewers say under competitor videos.

**Input** (no field required; 12 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `postURLs` | array |  | ["https://www.tiktok.com/@stoolpresidente/video/7623818255903329566"] | Use this when you have public TikTok video links and need comment text, authors, likes, timestamps, and replies. Accepts full video URLs such as… |
| `maxCommentsPerPost` | integer |  | 10 | Most top-level comments to save per video (0 to 100,000). Default 10. Set 0 to keep going until the comments run out or the page limit is hit.… |
| `maxTotalComments` | integer |  | 100 | Hard limit on comments saved across all videos in one run (1 to 500,000). Default 100. Free Apify plans save at most 200 comments per run. Use it to… |
| `includeReplies` | boolean |  | true | Fetch the replies under each comment and attach them to it. Default on. Turn off for faster, cheaper runs when you only need top-level comments. |
| `maxRepliesPerComment` | integer |  | 5 | Most replies to attach to each comment (0 to 10,000). Default 5. Set 0 to collect every reply up to the reply page limit. |
| `maxPagesPerPost` | integer |  | 5 | Safety limit on comment pages read per video (1 to 500). Default 5. Raise it for videos with large comment sections, together with a total comment… |
| `maxReplyPagesPerComment` | integer |  | 3 | Safety limit on reply pages read per comment (1 to 100). Default 3. Stops one viral thread from using up the whole run. |
| `minLikes` | integer |  | 0 | Keep only comments with at least this many likes. Default 0 (keep all). |
| `commentsSince` | string |  |  | Keep only comments posted on or after this date. Use a date like 2026-11-01 or a full timestamp. Leave empty to keep all dates. |
| `languages` | array |  |  | Keep only comments in these languages, using two-letter codes such as en or es. Leave empty to keep all languages. |
| `onlyPinned` | boolean |  | false | Keep only comments the video owner pinned. Default off. |
| `onlyNewSinceLastRun` | boolean |  | false | Keep only comments posted after the newest comment saved by your previous run for the same video. Good for scheduled monitoring. The first run saves… |

**Output** (dataset rows; 20 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `comment_id` | string | Unique TikTok comment identifier. |
| `video_id` | string | TikTok video or aweme ID this comment belongs to. |
| `video_url` | string | Public TikTok video URL used for scraping. |
| `text` | string | Text content of the top-level comment. |
| `author_username` | string | TikTok username of the commenter without the @ sign. |
| `author_profile_url` | string | Link to the commenter's public TikTok profile. |
| `author_nickname` | string | Display name of the commenter. |
| `author_id` | string | Numeric TikTok user ID of the commenter. |
| `author_sec_uid` | string | Stable TikTok secUid for the commenter when TikTok returns it. |
| `author_avatar_url` | string | Profile picture thumbnail URL for the commenter. |
| `like_count` | integer | Number of likes on the comment. |
| `reply_count` | integer | Total number of replies reported by TikTok for this comment. |
| `is_pinned` | boolean | Whether the comment was pinned by the video author. |
| `language` | string | Detected language code returned by TikTok. |
| `created_at` | string | ISO 8601 timestamp for when the comment was posted. |
| `replies` | array | Nested reply objects under this top-level comment. Replies include reply_id, parent_comment_id, text, author fields, like_count,… |
| `provider_page` | integer | 1-based comment page number where this comment was found. |
| `result_position` | integer | 1-based position of the comment within the current input video. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `comment` (main) | $0.0012 | $1.20 | Charged once per top-level TikTok comment saved to the dataset. The price steps down with your Apify plan. |
| `reply-thread` | $0.007 | $7.00 | Charged once for each saved comment that has its replies collected and attached. Comments without replies are not charged this event. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/tiktok-comments-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~tiktok-comments-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## instagram-posts-scraper

**Instagram Posts Scraper – Profiles, Hashtags & URLs** · `khadinakbar/instagram-posts-scraper` · [Store page](https://apify.com/khadinakbar/instagram-posts-scraper) · build 1.5.21

Extract Instagram posts from profiles, hashtags and post URLs, with caption, likes, comments, post type, media URLs, mentions, tagged users and…

**Pick when:** Default for a known Instagram account.

**Use cases:** Competitor Instagram posts and engagement.

**Input** (no field required; 8 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `instagramUsernames` | array |  | ["natgeo"] | Use this field when the user provides Instagram usernames (e.g. 'natgeo', 'nasa') or profile URLs (e.g. 'https://instagram.com/natgeo'). Do NOT use… |
| `hashtags` | array |  |  | Use this field when the user provides hashtags (with or without the # symbol). Scrapes recent public posts tagged with each hashtag. Do NOT use for… |
| `directPostUrls` | array |  |  | Use this field when the user provides specific Instagram post, reel, or carousel URLs (e.g. 'https://instagram.com/p/ABC123/'). Scrapes exactly… |
| `maxPostsPerTarget` | integer |  | 50 | Maximum number of posts to scrape per profile or hashtag. For direct post URLs, each URL counts as one post regardless of this limit. |
| `onlyPostsNewerThan` | string |  |  | Skip posts older than this date. Accepts absolute dates (YYYY-MM-DD) or relative dates (e.g. '7 days', '2 months', '1 year'). |
| `postTypes` | array |  |  | Use this field when the user wants only certain kinds of posts. Pick any of photo, video, reel, carousel; leave empty for all types. Posts that do… |
| `skipPinned` | boolean |  | false | Use this field when pinned posts at the top of a profile should be left out, for example when tracking only fresh posts. Pinned posts that are… |
| `onlyNewSincePreviousRun` | boolean |  | false | Use this field for monitoring: the Actor remembers the posts it saved for each profile or hashtag and, on the next run, returns and charges only… |

**Output** (dataset rows; 37 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Instagram's internal numeric post ID. |
| `shortcode` | string | Post shortcode used in the URL (instagram.com/p/{shortcode}/). |
| `url` | string | Direct URL to the Instagram post. |
| `post_type` | string enum: IMAGE, VIDEO, CAROUSEL_ALBUM, REEL, UNKNOWN | Type of post: IMAGE, VIDEO, CAROUSEL_ALBUM, or REEL. |
| `caption` | string | Full caption text of the post, including hashtags and mentions. |
| `hashtags` | array | Hashtags extracted from the caption (without # symbol). |
| `mentions` | array | Usernames @mentioned in the caption (without @ symbol). |
| `accessibility_caption` | string | Auto-generated or user-provided alt text describing the image. |
| `like_count` | integer | Number of likes on the post. |
| `comment_count` | integer | Total number of comments on the post. |
| `video_view_count` | integer | Number of views. Null for image posts. |
| `video_play_count` | integer | Number of plays. May differ from view count. Null for image posts. |
| `video_duration` | number | Duration of the video in seconds. Null for image posts. |
| `thumbnail_url` | string | URL of the post thumbnail or cover image. |
| `display_url` | string | Full resolution display image URL. |
| `media_urls` | array | Available images in slide order. See media_incomplete for carousels with unverified or missing slides. |
| `media_incomplete` | boolean | Present and true when the Actor could not verify a complete set of carousel slides. |
| `video_url` | string | Direct URL to the video file. Null for image posts. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $0.002 | $2.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `apify-default-dataset-item` | $1e-05 | $0.01 | Single result in the default dataset. |
| `scraped-post` (main) | $0.0012 | $1.20 | Charged for each Instagram post successfully extracted |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/instagram-posts-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~instagram-posts-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## instagram-hashtag-scraper

**Instagram Hashtag Posts Scraper** · `khadinakbar/instagram-hashtag-scraper` · [Store page](https://apify.com/khadinakbar/instagram-hashtag-scraper) · build 1.6.5

Scrape public Instagram posts and Reels by hashtag, with co-hashtags already parsed into a list plus likes, comments, views, author and post URL.…

**Pick when:** Use for niche hashtag analysis on Instagram.

**Use cases:** Posts and engagement under an Instagram hashtag.

**Input** (no field required; 23 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `hashtags` | array |  | ["fitness"] | Use this when you know the Instagram hashtags you want. Enter tags with or without #, for example fitness, streetphotography or #skincare. Up to 100… |
| `keywords` | array |  |  | Use this when you know the topic but not the hashtags. Enter words such as home workout or vegan recipes; each keyword is looked up and its… |
| `hashtagsPerKeyword` | integer |  | 3 | How many of the most-used matching hashtags to scrape for each keyword. Enter 1 to 10; the default is 3. The chosen hashtags and their post counts… |
| `startUrls` | array |  |  | Use this when you already have hashtag page links such as https://www.instagram.com/explore/tags/fitness/. The tag is read from the link and… |
| `feed` | string enum: recent, top, reels |  | "recent" | Which Instagram hashtag feed to read. Recent gives the newest posts first (30 per page, best for monitoring); Top gives Instagram's most popular… |
| `maxPostsPerHashtag` | integer |  | 50 | The most posts to save for each hashtag. Enter 1 to 10,000; the default is 50. This is per hashtag, not for the whole run. How many posts a hashtag… |
| `datePosted` | string enum: any, last-hour, last-day, last-week, last-month, last-year |  | "any" | Keep only posts from a recent time window. Choose any (the default) or a preset such as last-week. For an exact range use the date fields below;… |
| `postedWithinDays` | integer |  | 0 | Keep only posts from the last N days, for example 3. Enter 0 to 3,650; the default 0 turns it off. Free; posts outside the window are never charged. |
| `postedAfter` | string |  |  | Exact start date, YYYY-MM-DD (for example 2026-11-01) or a full UTC timestamp. Leave blank for no start date. Posts outside the range are never… |
| `postedBefore` | string |  |  | Exact end date, YYYY-MM-DD (the whole day counts) or a full UTC timestamp. Leave blank for no end date. Posts outside the range are never charged. |
| `mediaType` | string enum: all, reels, videos, photos |  | "all" | Keep all posts, only Reels, all videos (Reels and other videos), or only photos (single photos and photo albums). The default is all. Posts of other… |
| `minimumLikes` | integer |  | 0 | Keep only posts with at least this many likes, for example 100. Enter 0 or more; the default 0 keeps all. Posts below the minimum are never charged. |
| `minimumComments` | integer |  | 0 | Keep only posts with at least this many comments, for example 10. Enter 0 or more; the default 0 keeps all. Posts below the minimum are never charged. |
| `minimumViews` | integer |  | 0 | Keep only videos and Reels with at least this many plays, for example 5000. Enter 0 or more; the default 0 keeps all. Posts with no play count… |

**Output** (dataset rows; 73 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `hashtag` | string | Source Instagram hashtag without the # symbol. |
| `post_id` | string | Instagram internal media ID when available. |
| `shortcode` | string | Instagram shortcode for the post or Reel. |
| `post_url` | string | Direct public Instagram post or Reel URL. |
| `caption` | string | Post caption text returned by the provider. |
| `caption_hashtags` | array | Hashtags extracted from the caption text. |
| `mentions` | array | Instagram usernames mentioned in the caption. |
| `tagged_users` | array | Photo/video tagged usernames when available. |
| `like_count` | integer | Public like count at scrape time. |
| `comment_count` | integer | Public comment count at scrape time. |
| `comments` | array | Public comments with the post: the preview comments when Include preview comments is on (often none). Each comment has id, text, like_count,… |
| `video_view_count` | integer | Video views or plays when Instagram shows them. |
| `play_count` | integer | Instagram Reel play count when available. |
| `video_duration_secs` | number | Video duration in seconds when available. |
| `is_reel` | boolean | True when the record is an Instagram Reel. |
| `media_type` | string | IMAGE, VIDEO, or CAROUSEL_ALBUM. |
| `thumbnail_url` | string | Thumbnail image URL. Instagram CDN URLs may expire. |
| `display_url` | string | Full display image URL when available. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-default-dataset-item` (main) | $0.0012 | $1.20 | One scraped Instagram post or Reel with full engagement data, location, and author metadata |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `hashtag-search` | $0.011 | $11.00 | One hashtag or keyword looked up on Instagram (once per hashtag, keyword or related-hashtags lookup). Price falls with your Apify plan. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/instagram-hashtag-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~instagram-hashtag-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## instagram-reels-search-scraper

**Instagram Reels Search Scraper - Keyword & Hashtag** · `khadinakbar/instagram-reels-search-scraper` · [Store page](https://apify.com/khadinakbar/instagram-reels-search-scraper) · build 0.1.19

Search public Instagram Reels by keyword or hashtag. Returns Reel URL, caption, plays, likes, comments, author, location and date. Word…

**Pick when:** Use for short-form format research.

**Use cases:** Reels about a topic, ranked by performance.

**Input** (no field required; 14 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `keywords` | array |  | ["home workout"] | Topics to search, one search per entry. Plain keywords or phrases (e.g. 'home workout', 'vegan breakfast') and hashtags (e.g. '#homeworkout') find… |
| `maxResultsPerKeyword` | integer |  | 20 | Most Reels saved per keyword; you are charged only for saved Reels. About 9 Reels per provider page and up to 11 pages, so roughly 99 Reels per… |
| `mustIncludeWords` | array |  |  | Keep only Reels whose caption contains EVERY word or phrase listed (whole words, any letter case; Chinese/Japanese/Korean terms match as text).… |
| `anyOfWords` | array |  |  | Keep only Reels whose caption contains AT LEAST ONE of these words, phrases or #hashtags (OR). Example: ['#fitness','gym']. Filtered Reels are never… |
| `excludeWords` | array |  |  | Drop Reels whose caption contains any of these words or phrases (NOT). Example: ['giveaway','sponsored']. Filtered Reels are never charged. Default… |
| `datePosted` | string enum: any, last-week, last-month, last-year |  | "any" | Ask the search source for Reels from the last week, month or year. 'any' applies no window. Hour or day windows are not offered by the source. |
| `sortBy` | string enum: relevance, most-played, newest |  | "relevance" | 'relevance' keeps the search source's order and stops early once enough Reels are found. 'most-played' and 'newest' fetch up to the page limit, then… |
| `minimumLikes` | integer |  | 0 | Skip Reels with fewer public likes than this. Skipped Reels are never charged. Default 0 (keep all). |
| `minPlayCount` | integer |  | 0 | Skip Reels with fewer plays than this. Skipped Reels are never charged. Default 0 (keep all). |
| `onlyReelsNewerThan` | string |  |  | Skip Reels posted before this date (ISO 8601, e.g. 2026-01-01). Skipped Reels are never charged. Default empty (no date cut). For a quick window use… |
| `maxProviderPages` | integer |  | 5 | Most provider pages fetched per keyword (about 9 Reels each, maximum 11). Raise it when filters discard many Reels; lower it for cheap test runs.… |
| `outputMode` | string enum: full, compact |  | "full" | Use this to choose between concise agent-friendly rows and richer research rows. Choose compact for the most important Reel and author fields, or… |
| `providerOrder` | string enum: scrapecreators-first, tikhub-first, sociavault-first, scrapecreators-only, tikhub-only, sociavault-only |  | "scrapecreators-first" | Which data route is tried first; the others are automatic backups. Leave the default unless a route is failing for you. |
| `startCursor` | string |  |  | Continue ONE keyword from a previous run: paste keywordSummaries[].nextCursor from that run's RUN_SUMMARY (a page number for the main route). Leave… |

**Output** (dataset rows; 41 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `keyword` | string | The keyword or hashtag query that produced this Reel. |
| `reel_id` | string | Provider-stable internal ID for the Reel. |
| `shortcode` | string | Bare Instagram shortcode used in the Reel URL. |
| `reel_url` | string | Canonical Instagram Reel URL. |
| `caption` | string | Full caption text of the Reel. |
| `caption_hashtags` | array | Hashtags extracted from the caption, lowercased, without #. |
| `mentions` | array | @-mentions extracted from the caption, lowercased. |
| `like_count` | integer | Public like count. |
| `comment_count` | integer | Public comment count. |
| `play_count` | integer | Video play count if exposed by the provider. |
| `video_view_count` | integer | View count (distinct from plays on some providers). |
| `video_duration_secs` | number | Reel duration in seconds. |
| `is_reel` | boolean | True when the provider signals this is a short-form Reel (product_type=clips or /reel/ URL). |
| `thumbnail_url` | string | Cover image URL. |
| `video_url` | string | MP4 video URL if exposed by the provider. |
| `posted_at` | string | ISO 8601 timestamp when the Reel was posted. |
| `location_name` | string | Location tag on the Reel. |
| `music_title` | string | Song or audio title. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-default-dataset-item` (main) | $0.0015 | $1.50 | One public Instagram Reel found by your search and saved to the dataset. Reels removed by your filters and duplicates are not charged. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/instagram-reels-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~instagram-reels-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## youtube-channel-scraper

**YouTube Channel Scraper** · `khadinakbar/youtube-channel-scraper` · [Store page](https://apify.com/khadinakbar/youtube-channel-scraper) · build 0.1.14

Scrape public YouTube channel profiles and recent videos by URL, channel ID or @handle, with subscribers, views, links, country, tags and video…

**Pick when:** Default for a known YouTube channel.

**Use cases:** Competitor YouTube channel videos and views.

**Input** (`channelUrls` required; 8 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `channelUrls` | array | yes | ["https://www.youtube.com/@Apify"] | Use this when you know the YouTube channels to inspect. Accepts full URLs, @handles, /channel IDs, or bare handles such as @Apify. Defaults to one… |
| `maxVideosPerChannel` | integer |  | 5 | Use this to include recent regular videos from each channel. Set 0 for channel profile only, 5 for fast agent calls, or up to 100 for deeper… |
| `includeShorts` | boolean |  | false | Use this when Shorts are part of the channel audit. If true, the actor also requests Shorts up to maxShortsPerChannel. Defaults to false for faster… |
| `maxShortsPerChannel` | integer |  | 0 | Use this to cap Shorts collected when includeShorts is true. Accepts 0 to 50 and defaults to 0. Keep it small for MCP calls. Not used when… |
| `sortVideosBy` | string enum: latest, popular |  | "latest" | Use this to choose how channel videos are listed. Accepted values are latest or popular, with latest as the default. The setting applies to regular… |
| `providerMode` | string enum: auto, direct, providerOnly |  | "auto" | Use this to control the managed provider path. auto tries managed public-data routes when the owner secret is configured and falls back to direct… |
| `country` | string |  | "US" | Use this to localize YouTube responses with a two-letter country code. Example: US, GB, PK, or DE. Defaults to US. Not a filter for channels by… |
| `language` | string |  | "en" | Use this to localize text labels returned by YouTube. Example: en, es, de, or fr. Defaults to en. Not a translation feature for channel descriptions. |

**Output** (dataset rows; 27 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | Always channel for this actor so downstream agents can route the record safely. |
| `source` | string | Which path produced the record: managed (primary), managed-backup, or native (direct from YouTube). |
| `input` | string | Original channel URL, ID, or handle supplied by the user. |
| `channelId` | string | Canonical YouTube channel ID when exposed by YouTube or the provider. |
| `handle` | string | Public @handle shown on the channel, or null when YouTube does not expose one. |
| `channelName` | string | Display name of the YouTube channel. |
| `channelUrl` | string | Canonical YouTube channel URL for the channel. |
| `handleUrl` | string | Handle-based URL when available. |
| `description` | string | Public channel description text. |
| `subscriberCount` | integer | Numeric subscriber count when available. |
| `subscriberCountText` | string | Human-readable subscriber count as shown by YouTube. |
| `videoCount` | integer | Numeric channel video count when available. |
| `videoCountText` | string | Human-readable channel video count. |
| `viewCount` | integer | Numeric total channel views when exposed on the about page or provider response. |
| `viewCountText` | string | Human-readable total channel views. |
| `joinedDateText` | string | Channel creation text shown by YouTube or the provider. |
| `country` | string | Public country listed for the channel when exposed. |
| `avatarUrl` | string | Best available channel avatar image URL. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `channel-profile` (main) | $0.006 | $6.00 | Charged for each YouTube channel profile returned in the dataset. |
| `channel-video` | $0.0015 | $1.50 | Charged for each recent video or Short listed inside a channel result. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/youtube-channel-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~youtube-channel-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## youtube-comments-scraper

**YouTube Comments Scraper (with Replies)** · `khadinakbar/youtube-comments-scraper` · [Store page](https://apify.com/khadinakbar/youtube-comments-scraper) · build 1.3.7

Scrape YouTube comments and replies from videos and Shorts by URL or ID. Returns author, text, likes, reply count, timestamps and pinned/hearted…

**Pick when:** Use for objections and feature requests.

**Use cases:** Viewer comments on reviews and tutorials.

**Input** (no field required; 6 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `startUrls` | array |  |  | Use this field when the user provides full YouTube video URLs (e.g. https://youtube.com/watch?v=dQw4w9WgXcQ, youtu.be/dQw4w9WgXcQ, or YouTube Shorts… |
| `videoIds` | array |  |  | Use this field when the user provides bare YouTube video IDs (the 11-character alphanumeric strings, e.g. 'dQw4w9WgXcQ'). Do NOT use this for full… |
| `maxComments` | integer |  | 100 | Maximum comments to scrape per video (replies count toward the limit when 'Include Replies' is on). Each saved comment is one scraped-comment event;… |
| `includeReplies` | boolean |  | false | When enabled, also scrapes reply comments nested under top-level comments. Replies count toward the maxComments limit. Each reply is also one… |
| `sortBy` | string enum: top, newest |  | "top" | Use 'top' for the most-liked comments first (YouTube default) or 'newest' for the latest comments first. Use 'newest' with publishedAfter to monitor… |
| `publishedAfter` | string |  |  | Keep only comments newer than this. Use an ISO date like 2026-11-01 or a relative age like '30 days', '2 weeks', '12 hours'. Comment dates are… |

**Output** (dataset rows; 19 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `video_id` | string | The YouTube video ID (11-character alphanumeric string) that this comment belongs to. |
| `video_title` | string | The title of the YouTube video. Null if the title could not be extracted. |
| `video_url` | string | Full URL of the YouTube video this comment was scraped from. |
| `comment_id` | string | YouTube's unique identifier for this comment. Use to deduplicate or reference comments. |
| `comment_text` | string | The full text content of the comment as written by the author. |
| `author_name` | string | The display name of the user who posted the comment. |
| `author_channel_url` | string | Full URL to the YouTube channel of the comment author. |
| `author_channel_id` | string | YouTube's internal channel ID for the comment author (starts with 'UC'). |
| `like_count` | integer | Number of likes (thumbs up) this comment has received. Null if not available. |
| `reply_count` | integer | Number of replies to this top-level comment. Always null for reply comments (is_reply=true). |
| `is_reply` | boolean | True if this comment is a reply to another comment. False if it is a top-level comment. |
| `parent_comment_id` | string | The comment_id of the parent comment this reply belongs to. Null for top-level comments. |
| `published_at` | string | Relative timestamp of when the comment was posted as shown by YouTube (e.g. '3 months ago', '2 days ago'). |
| `published_at_iso` | string | Approximate absolute publish time computed from YouTube's relative text (for example '3 days ago') at scrape time. Precision matches the relative… |
| `is_pinned` | boolean | True if the comment is pinned to the top of the comment section by the video creator. |
| `is_hearted` | boolean | True if the video creator has given this comment a heart (creator heart badge). |
| `scraped_at` | string | ISO 8601 timestamp of when this comment was scraped by the actor. |
| `source_url` | string | The exact YouTube video URL that was scraped to produce this record. |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `scraped-comment` (main) | $0.0006 | $0.60 | Charged per comment or reply scraped. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/youtube-comments-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~youtube-comments-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## x-twitter-search-scraper

**X Twitter Search Scraper - Tweets, People & Media** · `khadinakbar/x-twitter-search-scraper` · [Store page](https://apify.com/khadinakbar/x-twitter-search-scraper) · build 1.2.4

Search X (Twitter) by keyword, hashtag, user or advanced search. Collect tweets, people and media in big runs with date ranges and free filters.…

**Pick when:** Use for launch reactions and founder chatter.

**Use cases:** Posts about a competitor, launch or topic on X.

**Input** (no field required; 59 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array |  | ["ai agents"] | X/Twitter search queries, hashtags, usernames, or advanced operators. Examples: ai agents, #buildinpublic, from:openai min_faves:100, (marketing OR… |
| `searchType` | string enum: Top, Latest, People, Photos, Media, Lists |  | "Latest" | Which X search tab to scrape. Top and Latest return posts. People returns accounts. Photos and Media return posts with pictures or video. Lists… |
| `sinceDate` | string |  |  | Only tweets posted on or after 00:00 UTC of this date, written YYYY-MM-DD. Leave empty for no start limit. If your query already contains since:,… |
| `untilDate` | string |  |  | Only tweets posted before 00:00 UTC of this date (the date itself is not included), written YYYY-MM-DD. Must not be earlier than the From date. If… |
| `language` | string |  |  | Two-letter language code such as en, es, ja, pt, de. Only tweets in that language are returned. Leave empty for all languages. If your query already… |
| `minLikes` | integer |  |  | Only posts with at least this many likes, from 0 to 10000000. 0 or empty means no minimum. |
| `minRetweets` | integer |  |  | Only posts with at least this many reposts (retweets), from 0 to 10000000. 0 or empty means no minimum. |
| `minReplies` | integer |  |  | Only posts with at least this many replies, from 0 to 10000000. 0 or empty means no minimum. |
| `verifiedOnly` | boolean |  | false | Only posts from verified accounts. Same as adding filter:blue_verified to the search. |
| `onlyImages` | boolean |  | false | Same as adding filter:images. |
| `onlyVideos` | boolean |  | false | Same as adding filter:videos. |
| `onlyQuotes` | boolean |  | false | Same as adding filter:quote. |
| `excludeReplies` | boolean |  | false | Same as adding -filter:replies. |
| `excludeRetweets` | boolean |  | false | Same as adding -filter:nativeretweets. |

**Output** (dataset rows; 43 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string enum: tweet, profile, list, media, unknown, reply, follower, following… | Normalized result family returned by the selected X search tab. |
| `searchQuery` | string | Query that produced this result. |
| `searchType` | string | X search tab used for this result (Top, Latest, People, Photos, Media or Lists). |
| `position` | integer | 1-based position within this run after normalization and dedupe. |
| `tweetId` | string | X/Twitter tweet status ID when available. |
| `tweetUrl` | string | Canonical X/Twitter tweet URL when available. |
| `text` | string | Tweet text, profile bio, list description, or best available result text. |
| `createdAt` | string | ISO timestamp when the result was created or posted, if available. |
| `authorUsername` | string | Tweet author or profile username. |
| `authorName` | string | Tweet author or profile display name. |
| `authorId` | string | Numeric X/Twitter user ID when available. |
| `authorUrl` | string | Canonical X/Twitter profile URL. |
| `authorVerified` | boolean | Whether the author/profile is verified when available. |
| `authorFollowers` | integer | Follower count for profile/person results when available. |
| `authorFollowing` | integer | Following count for profile/person results when available. |
| `replyCount` | integer |  |
| `retweetCount` | integer |  |
| `quoteCount` | integer |  |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `x-search-result` (main) | $0.002 | $2.00 | One public X/Twitter search result saved to the dataset. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `x-reply` | $0.001 | $1.00 | One reply saved when the replies option is on. |
| `x-follower` | $0.0002 | $0.20 | One follower or followed account saved when the followers option is on. |
| `x-trend` | $0.001 | $1.00 | One trending topic saved when the trends option is on. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/x-twitter-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~x-twitter-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## threads-search-scraper

**Threads Search Scraper** · `khadinakbar/threads-search-scraper` · [Store page](https://apify.com/khadinakbar/threads-search-scraper) · build 0.2.14

Search Meta Threads by keyword for public posts or by username for profiles. Each post row has text, hashtags, mentions, likes, replies, reposts,…

**Pick when:** Use when the audience is on Threads.

**Use cases:** Posts about a topic on Threads.

**Input** (`queries` required; 17 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array | yes | ["ai agents"] | One or more search terms. For 'posts' these are content keywords or hashtags (e.g. 'ai agents', 'climate tech'); for 'users' these are username… |
| `searchType` | string enum: posts, users |  | "posts" | What to search Meta Threads for. 'posts' searches the text of public Threads posts by keyword (e.g. 'ai agents'). 'users' searches for public… |
| `maxResults` | integer |  | 100 | Hard cap on total results pushed across all queries, used for cost control. Each result is billed (see pricing). Defaults to 100. The actor stops… |
| `maxResultsPerQuery` | integer |  |  | Cap on results taken from each query. One provider call returns roughly 5-20 posts, so for more per query turn on Deep search. Defaults to 25 (or to… |
| `startDate` | string |  |  | Optional earliest date for 'posts' search, format YYYY-MM-DD (e.g. '2026-01-01'). Ignored for 'users' search. Leave empty for no lower bound. With… |
| `endDate` | string |  |  | Optional latest date for 'posts' search, format YYYY-MM-DD (e.g. '2026-06-30'). Ignored for 'users' search. Leave empty for today. With Deep search… |
| `deepSearch` | boolean |  | false | Search day by day to collect many more posts per keyword than one call returns. Needs Max results above 9. Slower and uses more provider calls, so… |
| `maxDays` | integer |  | 7 | How many days back Deep search covers when no start date is set. Bounds: 1-30. Defaults to 7. |
| `requireKeywordInText` | boolean |  | false | Keep only posts whose text contains at least one search word. Posts filtered out are not billed. Default off. |
| `excludeWords` | array |  |  | Drop posts whose text contains any of these words (e.g. 'giveaway', 'crypto'). Filtered posts are not billed. |
| `minLikes` | integer |  | 0 | Keep only posts with at least this many likes. Filtered posts are not billed. Default 0. |
| `minReplies` | integer |  | 0 | Keep only posts with at least this many replies. Filtered posts are not billed. Default 0. |
| `language` | string |  |  | Keep only posts in this language, as a two-letter code (e.g. 'en', 'es'). Posts with no detected language are dropped when set. |
| `hasMedia` | boolean |  | false | Keep only posts that include an image or video. Default off. |

**Output** (dataset rows; 0 fields in total)

No published dataset schema. Read the README and one sample row.

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `post-scraped` (main) | $0.0022 | $2.20 | Charged per Threads post returned in posts mode. Cheaper on paid Apify plans. Posts removed by your filters or already seen in monitor mode are not… |
| `user-found` | $0.004 | $4.00 | Charged per Threads account returned in users mode. Cheaper on paid Apify plans. |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/threads-search-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~threads-search-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## social-media-sentiment-analyzer

**Social Media Sentiment Analyzer** · `khadinakbar/social-media-sentiment-analyzer` · [Store page](https://apify.com/khadinakbar/social-media-sentiment-analyzer) · build 1.4.10

Analyze social media sentiment for any keyword, hashtag, or brand across Reddit, YouTube, X/Twitter, and Instagram. Returns per-post sentiment,…

**Pick when:** Use for a quick sentiment summary.

**Use cases:** Positive, negative and neutral share for a brand across platforms.

**Input** (no field required; 13 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `query` | string |  | "ChatGPT" | The keyword, hashtag, brand or topic to search for on each platform, e.g. 'Tesla', 'climate change', '#AI'. Leave empty only if you give post links… |
| `postUrls` | array |  |  | Links to specific posts or videos whose comments you want analyzed (YouTube, TikTok, Instagram, Facebook, Reddit). Used in addition to the keyword. |
| `texts` | array |  |  | Paste your own reviews, comments or messages (one per entry). When filled, the Actor skips data collection and only scores these. Up to 1,000 entries. |
| `platforms` | array |  | ["reddit", "youtube"] | Which platforms to search. All eight work with no login or cookies. Defaults to Reddit + YouTube. |
| `maxItems` | integer |  | 100 | Hard cap on how many posts/comments are analyzed across all platforms combined, split evenly. Default 100, range 10-1000. Each analyzed post is one… |
| `timeRange` | string enum: 24h, 7d, 30d, all |  | "7d" | How far back to look for posts, where the platform supports it. '24h' for breaking/crisis monitoring, '7d' for launch tracking, '30d' for… |
| `engine` | string enum: llm, lexicon |  | "llm" | 'llm' (default) uses AI for sentiment, emotion, topics and language. 'lexicon' is a fast offline word-list scorer (polarity only, English). If no AI… |
| `llmProvider` | string enum: openai, anthropic |  | "openai" | Only used with your own AI key below. Without your own key the Actor uses its built-in small model. |
| `llmApiKey` | string |  |  | Optional. Your own OpenAI or Anthropic key. With it, AI work is billed to your account and the report also uses your key. Leave blank to use the… |
| `includeToxicity` | boolean |  | false | When enabled, the AI engine also returns a 0-1 toxicity score per post (hate, harassment, threats, profanity). Useful for community moderation and… |
| `includeReport` | boolean |  | true | If true (default), one AI brand-health report is added: score 0-100, sentiment split, praise, complaints, crisis signals, recommendations. One extra… |
| `responseFormat` | string enum: concise, detailed |  | "detailed" | 'concise' returns short text + sentiment label + score per post (~90 tokens/item — best for AI agents). 'detailed' returns full text, author,… |
| `maxCostUsd` | number |  | 0 | Hard cap on this run's total charges (posts + report). The Actor stops gracefully when reached. 0 = no cap. |

**Output** (dataset rows; 29 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `recordType` | string | 'report' for the aggregate brand-health record (first dataset item), or 'post' for an individual analyzed post/comment. |
| `_summary` | boolean | True on the aggregate report record. Absent or false on post records. |
| `query` | string | The search query, hashtag, or brand that was analyzed. |
| `brandHealthScore` | number | 0-100 overall sentiment health score (100 = overwhelmingly positive). Report record only. |
| `headline` | string | One-line AI headline summarizing overall sentiment. Report record only. |
| `summary` | string | Plain-English narrative summary, 3-5 sentences. Report record only. |
| `sentimentBreakdown` | object | Aggregate sentiment counts and percentages. Report record only. |
| `emotionDistribution` | object | Map of emotion -> count across all analyzed posts (joy, anger, fear, sadness, surprise, disgust, trust, anticipation). Report record only. |
| `topPraise` | array | Top positive themes extracted by the AI. Report record only. |
| `topComplaints` | array | Top negative themes extracted by the AI. Report record only. |
| `crisisSignals` | array | Detected reputational risks (boycotts, lawsuits, viral negativity, safety concerns). Empty if none. Report record only. |
| `recommendations` | array | Actionable next steps suggested by the AI. Report record only. |
| `platformCounts` | object | Posts analyzed per platform. Report record only. |
| `platform` | string | Source platform: reddit \| youtube \| tiktok \| twitter \| instagram \| threads \| text. Post record only. |
| `sourceUrl` | string | Direct URL to the post or comment. |
| `author` | string | Author handle / username. |
| `text` | string | The post or comment text that was analyzed. |
| `title` | string | Title of the parent post/video, where applicable. |

**Pricing:** PAY_PER_EVENT (Apify platform usage also billed)

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `sentiment-analyzed` (main) | $0.003 | $3.00 | Per post/comment analyzed with sentiment, emotion, aspects, language, toxicity. |
| `intelligence-report` | $0.1 | $100.00 | Per run when the AI aggregate report is generated. |
| `apify-actor-start` | $0.002 | $2.00 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/social-media-sentiment-analyzer --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~social-media-sentiment-analyzer/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
