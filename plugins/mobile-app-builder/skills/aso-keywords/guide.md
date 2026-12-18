---
name: "aso-keywords"
description: "Research and place keywords across App Store Name + Subtitle + Keywords field for max search ranking. Use when the user says 'ASO keywords', 'keyword research', 'App Store SEO', 'title and keywords'."
---

# ASO Keywords

Your entire search surface lives in **160 indexed characters per locale**: 30 (Name) + 30 (Subtitle) + 100 (Keywords field).

## Indexing rules
- **Don't repeat words** between Name/Subtitle/Keyword field — Apple deduplicates
- **Comma-separated, no spaces** in Keywords (`fitness,workout,health` not `fitness, workout, health`) — every space wasted
- **No hashtags, no plurals if singular present** — Apple stems both
- **Promotional Text** not indexed but editable any time (use for launches, sales)
- **Description** not indexed since 2017 (but converts; first 3 lines do 80%)
- **Screenshot caption text** indexed since mid-2025 (use real keywords)

## Keyword research

The publisher's matching Actor or its export is the first choice for external evidence; other sources can fill gaps when labeled. Follow [Apify sign-in and run limits](../research-coordinator/references/apify-research.md). Use App Store search results for observed positions, the Reddit Actor for audience wording, and the Google keyword Actor for web demand estimates. Report a store term's volume only when store-specific evidence supports it. Keep authorized first-party campaign reports for evaluating the app's own ads.

## Distribution example
Bad (repetition wastes slots):
```
Name: FitTrack: Fitness Workout Logger
Subtitle: Workout Tracker for Fitness Goals
Keywords: fitness,workout,tracker,gym
```
17 distinct terms? Actually 6 (heavy repetition).

Good:
```
Name: FitTrack: Workout Logger
Subtitle: Gym Plans & Meal Tracker
Keywords: fitness,nutrition,calorie,routine,strength,cardio,health,exercise
```
~13 distinct terms across 90 chars used.

## Reference
`references/04-discovery-listing.md`
