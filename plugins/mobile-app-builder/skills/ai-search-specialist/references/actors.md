# Ai Search Specialist: Actor reference

Generated from public Apify Store metadata by `tools/build_actor_map.py`. Prices are the free-plan rate per event; paid Apify plans get lower tiers. Re-check the live schema and price with the Apify CLI before every run.

| Actor | Pick when | Required input | Main price |
|---|---|---|---|
| [llm-visibility-tracker](#llm-visibility-tracker) | Default AI recommendation check. | brand | $90.00 / 1,000 keyword-visibility-check |
| [ai-citations-tracker](#ai-citations-tracker) | Use to find pages worth getting featured on. | prompts | $60.00 / 1,000 citation-scan |
| [google-ai-overviews-scraper](#google-ai-overviews-scraper) | Use for Google AI search specifically. | queries | $4.00 / 1,000 ai-overview-query |
| [ai-search-brand-monitor](#ai-search-brand-monitor) | Use for before/after comparisons. | brandName | $80.00 / 1,000 brand-query-checked |

## llm-visibility-tracker

**AI Brand Visibility Tracker: ChatGPT, Perplexity, Gemini, Grok** · `khadinakbar/llm-visibility-tracker` · [Store page](https://apify.com/khadinakbar/llm-visibility-tracker) · build 1.3.5

Track brand mentions, list rank, share of voice and cited sites by keyword in ChatGPT, Perplexity, Gemini, Grok and Claude. Repeat questions for a…

**Pick when:** Default AI recommendation check.

**Use cases:** Does ChatGPT, Perplexity or Gemini recommend your app for a question?.

**Input** (`brand` required; 16 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `brand` | string | yes | "Notion" | REQUIRED. The brand, product, company, or tool name to track in LLM answers (e.g., 'Notion', 'Ahrefs', 'HubSpot', 'Stripe'). This is the only… |
| `domain` | string |  | "notion.so" | Optional but recommended. The brand's primary domain (e.g., 'notion.so', 'ahrefs.com'). Used to detect when an LLM cites the brand's own site as a… |
| `aliases` | array |  |  | Optional. Other names the brand is known by (e.g., ['Notion', 'Notion HQ', 'Notion AI']). The actor treats any alias mention as a brand mention.… |
| `competitors` | array |  |  | Optional but high-value. Up to 10 competitor brand names (e.g., ['Coda', 'ClickUp', 'Asana']). Drives the share_of_voice_pct metric and competitor… |
| `category` | string |  | "productivity software" | Optional. The category the brand competes in (e.g., 'project management', 'SEO tools', 'CRM', 'AI writing assistant'). Used to make the… |
| `llms` | array |  | ["chatgpt", "perplexity", "gemini"] | Optional. The AI engines to ask. Defaults to ChatGPT, Perplexity and Gemini. Valid values: 'chatgpt' (OpenAI with live web search), 'perplexity'… |
| `mode` | string enum: quick, standard, deep |  | "standard" | Optional. Audit depth preset: 'quick' (3 prompts × selected LLMs), 'standard' (5 prompts × selected LLMs, default), or 'deep' (10 prompts × selected… |
| `promptIntents` | array |  | ["recommendation", "alternatives", "how_to"] | Optional. Categories of prompts to auto-generate. Defaults to a balanced mix. Available intents: 'recommendation' (best/top X for use case),… |
| `customPrompts` | array |  |  | Optional. Specific prompts to send to each LLM, in the natural phrasing your customers use (e.g., 'What's the best note-taking app for engineers?',… |
| `maxPrompts` | integer |  |  | Optional override. Hard cap on how many unique prompts to send to each LLM. Each prompt × LLM = one paid check. Leave blank to use the 'mode'… |
| `runsPerPrompt` | integer |  | 1 | Optional. AI answers change from one ask to the next. Set 2-5 to ask every question that many times per engine and get a stability score (0-100: how… |
| `webhookUrl` | string |  |  | Optional. HTTPS URL that receives a POST with the full run summary (visibility_index, share_of_voice_pct, per-engine scores, stability, most-cited… |
| `alertDropPoints` | integer |  |  | Optional. Works with 'Compare with last run'. When the visibility index falls by this many points or more since your last run for the same brand and… |
| `demoMode` | boolean |  | false | Optional. When true, runs a connectivity check without calling any LLM and exits successfully. Use this to validate scheduling and wiring without… |

**Output** (dataset rows; 23 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `run_id` | string | The Apify actor run ID that produced this record. Group rows by run_id to compare visibility across weekly or monthly checks. |
| `llm` | string | The AI engine that produced this answer: 'chatgpt', 'perplexity', 'gemini', 'grok' or 'claude'. Every engine answers with live web search. |
| `prompt` | string | The exact prompt sent to the LLM. |
| `prompt_intent` | string | The intent category of this prompt. One of: recommendation, alternatives, how_to, comparison, use_case, review, pricing, custom. |
| `brand` | string | The brand being tracked in this run. |
| `is_mentioned` | boolean | True if the brand name (or any provided alias) appears anywhere in the LLM's answer. Primary signal for LLM visibility. |
| `mention_count` | integer | Total times the brand (including aliases) appears in the answer. Higher counts suggest the LLM treats the brand as a central recommendation. |
| `rank_in_response` | integer | If the LLM gave a ranked or numbered list of options, this is the brand's position in that list (1 = first place, 2 = second, etc.). 0 means the… |
| `position_score` | integer | How early in the answer the brand first appears. Scale: 1 = mentioned in the first 10% of the answer (most prominent), 10 = not mentioned at all.… |
| `share_of_voice_pct` | number | Percentage of competitive brand mentions that belong to your brand within this single answer. Calculated as: brand_mentions / (brand_mentions +… |
| `is_cited` | boolean | True if the brand's domain appears in the LLM's cited URLs or in the answer text itself. Most reliable on engines that return source links… |
| `brand_citation_url` | string | The first cited URL belonging to the brand's domain, if any. Null if the brand was not cited. |
| `all_citations` | array | All URLs the LLM cited in this answer. Use to map the competitive citation landscape — which sites the LLM trusts when answering this kind of prompt. |
| `competitors_mentioned` | array | Competitors (from your input list) that appeared in the same answer as the tracked brand. Empty if no competitors were configured or none were… |
| `sentiment` | string | Sentiment of the LLM's language about the brand in this answer. One of: 'positive', 'neutral', 'negative'. |
| `excerpt` | string | ~330-character excerpt around the first mention of the brand, showing the surrounding context. Null if the brand was not mentioned. |
| `full_answer` | string | First 1200 characters of the LLM's full answer, for downstream analysis or quoting in reports. |
| `model` | string | The exact model that answered (for example 'gpt-4.1-mini + web_search', 'google/gemini-3.5-flash-lite + web', 'perplexity/sonar', 'x-ai/grok-4.3 +… |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `keyword-visibility-check` (main) | $0.09 | $90.00 | One prompt answered by one AI engine (ChatGPT or Claude, with live web search) and checked for your brand: mention, rank in list, share of voice,… |
| `keyword-visibility-check-lite` | $0.05 | $50.00 | One prompt answered by Perplexity or Gemini with live web search and checked for your brand. Same data fields as the main check at a lower price.… |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/llm-visibility-tracker --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~llm-visibility-tracker/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## ai-citations-tracker

**AI Citations Tracker — Perplexity Source Evidence** · `khadinakbar/ai-citations-tracker` · [Store page](https://apify.com/khadinakbar/ai-citations-tracker) · build 1.1.4

Run buyer prompts against Perplexity and record the source URLs it returns, their domains, owned-domain citation status, an answer excerpt and the…

**Pick when:** Use to find pages worth getting featured on.

**Use cases:** Which sources AI answers cite for your category.

**Input** (`prompts` required; 7 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `prompts` | array | yes | ["What are the best web scraping platforms for product teams?"] | Full buyer questions to send to Perplexity, one item per check. For example, use "What are the best web scraping platforms for product teams?". Up… |
| `trackedDomains` | array |  |  | Domains whose citations you want flagged, such as "apify.com" or "docs.apify.com". A bare domain or URL is accepted and subdomains count as a match.… |
| `competitorDomains` | array |  |  | Rival domains to count next to yours, such as "zenrows.com". Each row shows which of them were cited, and the run summary shows your share of all… |
| `maxPrompts` | integer |  | 5 | Maximum number of unique prompts to run after duplicate removal. For example, set 3 to keep a quick audit bounded. Defaults to 5 and accepts 1… |
| `answerDetail` | string enum: concise, extended |  | "concise" | Choose how much answer text to retain alongside citations. Use "concise" for normal monitoring or "extended" when a human needs more context.… |
| `demoMode` | boolean |  | false | Use this to validate input and storage wiring without calling a provider. Set true for a zero-value connectivity check. Defaults to false for an… |
| `compareToPreviousRun` | boolean |  | true | Remember the sources found for each prompt and show what changed next time: new sources, lost sources, and whether your domain was gained or lost.… |

**Output** (dataset rows; 15 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `runId` | string | Apify run that produced this evidence row. |
| `prompt` | string | Exact buyer prompt sent to the provider. |
| `provider` | string enum: perplexity | Answer engine that produced the evidence. |
| `modelUsed` | string | Provider model identifier returned by the response. |
| `citationCount` | integer | Number of unique source URLs observed in this answer. |
| `providerCitationCount` | integer | Sources exposed directly in provider citation metadata, excluding answer-link fallback evidence. |
| `trackedDomainCited` | boolean | True when one of the configured domains or a subdomain appears in observed evidence. |
| `trackedCitationUrls` | array | Observed source URLs that match a configured tracked domain. |
| `trackedFirstPosition` | integer | 1-based position of your first cited source in the order the answer service returned them. Empty when none of your domains was cited. It is the… |
| `competitorDomainsCited` | array | Competitor domains from your input that appear among the observed sources. |
| `sourceDomains` | array | Deduplicated domains from all observed source URLs. |
| `citations` | array | Evidence items with raw URL, domain, provenance, and tracked-domain match state. |
| `answerExcerpt` | string | Bounded response text for human evidence review; it does not replace the cited URL list. |
| `changeSinceLastRun` | object | Comparison with the previous saved run of the same prompt: new and lost sources and domains, and whether your domain was gained or lost. Marked as a… |
| `checkedAt` | string | ISO 8601 completion time for the provider response. |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `citation-scan` (main) | $0.06 | $60.00 | One persisted Perplexity prompt result with source URLs, provenance, and tracked-domain citation evidence. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/ai-citations-tracker --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~ai-citations-tracker/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## google-ai-overviews-scraper

**Google AI Overviews Scraper** · `khadinakbar/google-ai-overviews-scraper` · [Store page](https://apify.com/khadinakbar/google-ai-overviews-scraper) · build 0.1.39

Scrape the Google AI Overview for any query, with the AI answer text, cited source domains, URLs and titles, citation positions and optional…

**Pick when:** Use for Google AI search specifically.

**Use cases:** Capture Google AI Overviews and their cited links for a query.

**Input** (`queries` required; 5 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `queries` | array | yes | ["best project management software for small teams"] | List of Google search queries to check for AI Overviews (e.g., ['best CRM software 2026', 'how to scrape Google AI Overviews']). One record per… |
| `targetDomain` | string |  |  | Your brand domain to match against AIO source citations (e.g., 'apify.com', or comma-separated 'apify.com,docs.apify.com'). When set, output… |
| `countryCode` | string enum: us, gb, de, fr, es, it, nl, br… |  | "us" | Two-letter ISO 3166-1 alpha-2 country code for geo-targeting Google SERP (e.g., 'us', 'gb', 'de'). Affects which results and which AIO variant… |
| `languageCode` | string enum: en, de, es, fr, it, nl, pt, ru… |  | "en" | Two-letter ISO 639-1 language code for Google interface language (e.g., 'en', 'de', 'es'). Sets the hl= URL param. Defaults to 'en'. NOT a locale… |
| `device` | string enum: desktop, mobile |  | "desktop" | Browser viewport to emulate when fetching the SERP. Google sometimes shows different AIO content for mobile vs desktop. Defaults to 'desktop'. NOT a… |

**Output** (dataset rows; 15 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `query` | string | Search query the AIO was checked for |
| `countryCode` | string | ISO 3166-1 alpha-2 country used |
| `languageCode` | string | ISO 639-1 language used |
| `device` | string enum: desktop, mobile | Viewport emulated |
| `serpUrl` | string | Google SERP URL fetched |
| `aioPresent` | boolean | Whether AI Overview rendered for this query |
| `aioText` | string | Concatenated AI Overview answer text (plain text) |
| `aioTextBlocks` | array | Individual AIO answer text blocks in render order |
| `sources` | array | AIO source citations in order of appearance |
| `sourceCount` | integer | Total cited sources |
| `uniqueDomainCount` | integer | Distinct cited source domains |
| `brandMatch` | object | Brand-match result when targetDomain provided |
| `source` | string enum: search-api, backup-api | Which built-in route produced the data |
| `scrapedAt` | string | ISO 8601 timestamp of scrape |
| `warnings` | array | Non-fatal warnings (e.g., selector drift, partial parse) |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |
| `ai-overview-query` (main) | $0.004 | $4.00 | One Google search query for which Google showed an AI Overview, with the answer text, cited sources and brand matching. Queries where Google shows… |
| `brand-match-detected` | $0.002 | $2.00 | Charged only when your target domain is cited in the AI Overview. |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/google-ai-overviews-scraper --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~google-ai-overviews-scraper/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```

## ai-search-brand-monitor

**AI Brand Monitor: ChatGPT, Gemini, AI Mode & Perplexity** · `khadinakbar/ai-search-brand-monitor` · [Store page](https://apify.com/khadinakbar/ai-search-brand-monitor) · build 1.8.17

Track your brand in real ChatGPT and Gemini app answers, Perplexity, Google AI Overviews, AI Mode, Claude, Grok and DeepSeek. GEO score, citations,…

**Pick when:** Use for before/after comparisons.

**Use cases:** Brand mention share across AI engines over time.

**Input** (`brandName` required; 17 fields in total)

| Field | Type | Req | Default / example | Meaning |
|---|---|---|---|---|
| `brandName` | string | yes | "Ahrefs" | Use this field when the user provides their brand, company, product, or tool name to monitor (e.g., 'Ahrefs', 'HubSpot', 'Notion'). This is the… |
| `brandDomain` | string |  | "ahrefs.com" | The primary website domain of the brand (e.g., 'ahrefs.com', 'hubspot.com'); a full address such as 'https://www.ahrefs.com/' also works. Used to… |
| `brandAliases` | array |  |  | Alternate names, acronyms, or handles the brand is known by (e.g., ['Ahrefs', 'ahrefs.com']). The actor will search for all of these in AI… |
| `competitors` | array |  |  | Use this field when the user wants to track competitor co-mentions — which competing brands appear in the same AI responses as their brand. Provide… |
| `platforms` | array |  | ["perplexity", "chatgpt", "gemini"] | Use this field when the user says 'only check Perplexity', 'include Claude', or names specific platforms. Valid values: 'perplexity' (Sonar with… |
| `queryTemplates` | array |  | ["best_tools", "alternatives", "recommendations"] | Use customQueries instead when the user provides specific questions. For standard checks, select from: 'best_tools' (category roundups),… |
| `customQueries` | array |  |  | Exact questions or prompts to submit to the selected AI platforms (e.g., 'Which SEO tool has the best backlink database?'). Choose Query source =… |
| `querySelectionMode` | string enum: templates_and_custom, custom_only, templates_only |  | "templates_and_custom" | Controls which queries this run uses. Choose 'Custom queries only' when you want only the exact prompts in Custom queries; selected template… |
| `maxQueriesPerPlatform` | integer |  | 3 | Maximum number of unique queries to submit per platform. Each completed query x platform answer = one check (brand-query-checked), including answers… |
| `country` | string enum: US, GB, CA, AU, DE, FR, ES, IT… |  | "US" | Use this field when the user wants answers as seen from a specific country (for example 'check what UK users see'). Two-letter code such as US, GB,… |
| `repeats` | integer |  | 1 | Use this field when the user wants to see how steady AI answers are. Each question is asked this many times on each platform in one run (1 to 3);… |
| `repeatIndex` | integer |  | 1 | Use this field when the same questions are checked several times to see how steady the answers are. Which sample this run is (1 to 10). It is copied… |
| `trendMode` | boolean |  | true | Use this field when the user runs the same brand on a schedule and wants to see change over time. When on (default), the run compares its GEO score,… |
| `responseFormat` | string enum: detailed, concise |  | "detailed" | Controls how much AI response text is stored per check. 'detailed' (default) keeps the first 800 chars of each AI response — best for human review… |

**Output** (dataset rows; 33 fields in total)

| Field | Type | Meaning |
|---|---|---|
| `run_id` | string | The Apify actor run ID that produced this record. Use this to group all checks from the same run for per-run aggregation and trend comparison across… |
| `platform` | string | The AI search platform that generated this response. One of: 'perplexity', 'chatgpt' (real ChatGPT app answer; model_used shows a backup route when… |
| `query` | string | The exact search query or prompt submitted to the AI platform to check brand visibility. |
| `query_category` | string | The template category that generated this query, or 'custom' if provided directly. Categories: best_tools, alternatives, recommendations, reviews,… |
| `brand_name` | string | The brand or company being monitored in this check. |
| `brand_mentioned` | boolean | True if the brand name (or any alias) appears anywhere in the AI's response. False if the AI did not mention the brand at all. This is the primary… |
| `brand_mention_count` | integer | Total number of times the brand name (including aliases) appears in the AI's response. Higher counts suggest the brand is a more central… |
| `brand_share_of_voice` | number | Brand mention count divided by (brand mentions + sum of competitor mentions) for this single AI response. 0–1 scale (e.g. 0.6 = brand has 60% of… |
| `mention_position_score` | integer | Measures how early in the response the brand first appears. Scale: 1 = brand is mentioned in the very first 10% of the response (most prominent), 10… |
| `mention_context` | string | A ~330-character excerpt from the AI response surrounding the first mention of the brand, showing the context in which the brand was recommended or… |
| `citation_status` | string | How the citations of this answer were checked. 'verified': source page links were checked. 'no_links': the answer listed no sources.… |
| `is_cited_as_source` | boolean | True if a cited source belongs to the brand's website (the domain itself or a subdomain). False if sources were checked and none belongs to it. Null… |
| `domain_mentioned_in_text` | boolean | True if the answer text names the brand's website address. This is separate from being cited as a source. Null if no brandDomain was given. |
| `cited_url` | string | The first cited page that belongs to the brand's website. Null if none was found or citations could not be judged. |
| `cited_sites` | array | Source websites named without page links. Empty for most answers; filled when citation_status is 'site_names_only'. |
| `cited_urls` | array | Source page addresses cited in the answer. Search forwarding addresses are never included. Can be empty. |
| `total_sources_cited` | integer | Number of sources listed for the answer: source page links, or named source sites when no page links are given. 0 when the answer lists no sources. |
| `sentiment` | string | The sentiment of the AI's language when discussing your brand in this response. One of: 'positive' (AI uses endorsing, recommending language),… |

**Pricing:** PAY_PER_EVENT

| Event | Price (free plan) | Per 1,000 | Charged when |
|---|---|---|---|
| `brand-query-checked` (main) | $0.08 | $80.00 | One brand × query × platform check (Perplexity, ChatGPT, Gemini, Claude or Google AI Overviews). Failed checks, and AI Overview checks where Google… |
| `apify-actor-start` | $5e-05 | $0.05 | Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event). |

**Bounded run** (after the user approves the price preview; see [CLI workflow](../../research-operations-manager/references/cli-workflow.md)):

```sh
apify actors info khadinakbar/ai-search-brand-monitor --input --json   # confirm live schema
apify api POST /v2/acts/khadinakbar~ai-search-brand-monitor/runs --body - \
  --params '{"maxItems": 20, "maxTotalChargeUsd": 1}' < input.json
```
