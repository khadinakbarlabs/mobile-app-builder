---
name: "run-paid-acquisition"
description: "Run paid acquisition for a mobile app — Apple Search Ads (intent capture), TikTok Spark Ads (demand generation from creator content), and Meta Advantage+ app campaigns. Use when the user says 'Apple Search Ads', 'ASA', 'TikTok ads', 'Spark Ads', 'Meta app install ads', 'paid acquisition', 'paid CPI', 'app install campaign', or 'user acquisition'."
---

# Run paid acquisition

Check the app's activation and paid conversion before proposing a test. Use public ad libraries the user opens or exports ([research sources](../research-coordinator/references/research-sources.md)) for competitor ads and creative research. Use authorized first-party campaign results for costs, conversion and retention. If costs are unknown, set the test budget and label the estimates as hypotheses.

| Channel | Best use |
|---|---|
| Apple Ads | Reach App Store users who are actively searching |
| Google App campaigns | Test the app message across available campaign placements |
| Meta app campaigns | Test creative angles and audience response |
| TikTok Spark Ads | Test relevant creator posts with the necessary permissions |

Evaluate whether the app has a measured onboarding and conversion path, a clear target action, and enough budget to judge it. Verify attribution and campaign options with current platform documentation. Use the user's own results to decide whether to expand.

## Apple Search Ads

Use search intent and the app's own conversion data to decide which keywords to test.

- **Two tiers**: Basic (automated, CPI billing, max-CPI you set, $100 first-campaign credit) and Advanced (keyword control, CPT second-price auction, broad + exact match, Search Match automation).
- **Four placements**: Today tab, Search tab, Search results, product pages.
- **Deterministic AdServices attribution** — no ATT prompt, keyword-level data. The iOS attribution edge.
- **Custom Product Pages (CPP)** power ad variations per audience/keyword (Creative Sets retired). See `custom-product-pages`.

## TikTok Spark Ads

- **App Promotion** objective (automated placement/audience); interest/behavior + creative-led.
- **Spark Ads** can promote creator posts when the creator grants permission. Use observed pilot results to choose which posts to test. See `build-creator-program`.
- Confirm that the sampled creator audience fits the app's intended users.

## Meta Advantage+ app campaigns

- Broad Advantage+ targeting + custom audiences + 1–3% lookalikes off your highest-value cohorts (from RevenueCat/PostHog).
- **Vertical video, UGC-style creative** performs best (same creative principle as TikTok).
- Compare cost per useful app action across the app's own test groups.

## Test creator-led ads

1. Shortlist creators and research public creative from profiles and ad libraries the user shares.
2. Measure the app's authorized organic pilot against the agreed action.
3. Draft paid versions from content the user has permission to run. Compare the cost per useful app action and stop at the agreed limit.

## SKAdNetwork / Privacy Sandbox (attribution reality)

**Apple SKAdNetwork (SKAN)** is the privacy-preserving paid-attribution path: cryptographic signatures verify ad-driven installs at the OS level; Apple sends a delayed, cohort-randomized postback with no device ID. SKAN 4.0: 4-digit hierarchical source IDs (up to 10,000 campaigns), 64 conversion values, 3-postback window system (0–2d install → 3–7d mid-funnel → 8–35d LTV). **Android equivalent: Privacy Sandbox / Attribution Reporting API** (the path away from GAID).

Because iOS attribution is foggy outside Apple Ads, **start paid on Apple Search Ads** (deterministic attribution) and expand to social once you have a baseline.

## Measure (CAC vs LTV)

```text
spend                  {channel, campaign}
impressions / taps / installs
trial_started_attributed   {channel}    // the unit you optimize toward
qualified_trial            // fires hours in, for users still active — quality metric
trial_converted_attributed
CAC = spend / paying_user_acquired
LTV (per cohort)                       // from RevenueCat
CAC:LTV ratio                          // target < 0.33 (payback < 1/3 of LTV) for healthy paid
```

The health metric is **CAC:LTV** — if you pay more to acquire a user than they're worth, you have a leaky bucket, not a growth engine. Track by channel and by cohort.

## What not to do

- **Don't run paid before the funnel is tested.** Paid accelerates bleeding on a leaky funnel.
- **Don't optimize for raw installs** — optimize for qualified trials or paying users.
- **Don't trust iOS attribution** on non-Apple-Ads channels without understanding SKAdNetwork's limitations.
- **Don't run cold brand creative on TikTok/Meta** — UGC-style native creative wins.
- **Don't scale a campaign past your CAC:LTV target.** Kill what doesn't hit, scale what does.
- **Don't run paid without retention data** — high-churn cohorts acquired by paid can be worth less than they cost even at a low CPI.

## Pair with

- `instrument-growth-funnel` — CAC/LTV and funnel measurement paid depends on.
- `build-creator-program` — feeds Spark Ads creative (the Cal AI loop).
- `design-onboarding-funnel`, `pricing-strategy` — the funnel paid traffic lands in.
- `custom-product-pages`, `asa-to-aso` — Apple Ads + ASO interlock.
- `integrate-revenuecat-rn` — LTV and subscription attribution.
