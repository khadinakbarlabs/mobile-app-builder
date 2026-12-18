# Start where your app is

Describe what you want to do in one sentence. Start with what you have, whether that's an idea, a screenshot, a store link, build logs, or a connected project.

The [mobile app team](APP-TEAM.md) picks the right lead for the job and brings in another role when it needs a handoff.

| Start with | Share | Get back |
| --- | --- | --- |
| Plan a new app | Who it helps and the problem you want to solve | One first feature, a small build plan, and a way to test demand |
| Review an existing app | A repo you want reviewed, screenshots, build logs, or a description of the issue | The highest-priority fix with evidence and a way to check it |
| Research a market | An app category, competitor links, target market, or an Apify Actor export | A comparison with source links, recurring problems, and a feature or change to test |
| Launch or grow an app | Your store listing or website, active channels, and a result you want | One release priority or growth test with an owner and evidence |

Use the material already in the conversation. Ask one focused question only when the answer changes the next step. Give the user a useful first result even if some facts are missing. Label assumptions and give one next action.

The assistant can keep a small, user-owned project context card so later tasks reuse your goals, stack and accepted decisions. For a repository, the local manifest snapshot provides safe starting clues; it does not replace reading the actual app. See [how context and reporting work](INTELLIGENT-WORKFLOW.md).

In Claude, describe the goal in plain language. Hosts that support native commands also offer `/mobile-app-builder:new-app` for an idea and `/mobile-app-builder:improve-app` for an existing project. Related shortcuts cover research, design, building, testing, launch, and growth.

## I have an idea or want to research an opportunity

Say:

> I want to build an app for [audience] that helps with [problem]. Start by researching the opportunity before choosing features. My target market is [country/language].

External research starts with [the publisher's Apify Actors](../skills/research-coordinator/references/apify-research.md). Sign in once with the Apify CLI (`apify login`) in a terminal; a research desk of eight specialists then picks the right Actor and previews the cost. Without a terminal, run the suggested commands yourself or share a matching Actor export. Expect a scoped plan first and an evidence brief once data is available.

Keep the first feature platform-neutral while the platform is open. Choose a platform once the user goal or implementation requires it. For a demand check, use [market research](../skills/research-coordinator/SKILL.md) to connect the evidence to one feature or change the user can test.

## I already have an app

Say:

> Inspect this app and help me [fix a problem / improve the design / add a feature / prepare a release / grow it]. Preserve the current product direction and working features.

With repo access, start with its instructions, current stack, working changes, and evidence for the affected journey. With screenshots or notes, review the evidence they contain and give a focused next check. When the user provides only an issue description, give a short triage and name the most useful file, screenshot, or log to share next. Keep the existing app as the project.

For a reported bug, it reproduces the affected interaction where tools permit, makes a focused fix and verifies the behavior. For design work, it reviews the actual flow and preserves established choices unless you ask for a redesign. For launch work, it checks the intended build, store assets and release evidence. For growth, it begins with your current audience, listing, website, creators, ads and available analytics; recommendations distinguish observed results from estimates.

Existing apps can use any relevant framework. Expo instructions apply when the app actually uses Expo; native iOS, Android, Flutter or another stack needs its own appropriate tools and documentation. The assistant names framework coverage gaps before applying incompatible commands or proposing a migration.

## I only need one result

| Your request | What you receive |
| --- | --- |
| Research a niche or competitors | Dated evidence, review themes, opportunities and unknowns |
| Improve onboarding or a paywall | Flow review, screen/error states, design changes and acceptance checks |
| Fix a bug or add a feature | Focused repository change and affected-behavior verification |
| Analyze Apple App Store and Google Play | Store comparison, ASO opportunities and listing experiments |
| Find TikTok, Instagram or YouTube creators | Source-linked shortlist, fit rationale and campaign pilot |
| Research TikTok, Meta or Google ads | Creative library, original angles and measurable test brief |
| Improve website SEO | Query/intent map, verified technical issues and content priorities |
| Plan content for my app | A brief or draft for a page, email, social post, or video with a way to verify claims |
| Prepare screenshots and metadata | Genuine UI capture plan, truthful copy and asset checklist |
| Check launch readiness | Evidence of what passes and exact outstanding device/store gates |

Research, design, development, QA, release and growth are independent entry points. The assistant should produce a useful first result without forcing the whole project process.

## A good first response

The assistant states the outcome it understands, the next concrete action and any meaningful assumption. It gathers context from available files before asking for it again. If one missing choice blocks the work, it asks one short question with sensible choices and continues independent preparation. It keeps technical setup details secondary unless they help you resolve a real blocker.

At completion you receive the result, what changed, how it was checked and any remaining decision. Source changes, device evidence, deployments, paid runs and store approval are reported separately. Publication, outreach, payments, account changes and submissions follow your actual authorized scope.

If you ask for a broader audit or comparison, request a [visual decision report](INTELLIGENT-WORKFLOW.md#report-the-result-at-the-right-depth). If you want the app checked again later, choose a [recurring-work recipe](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/docs/RECURRING-WORK.md); the plugin does not set one up on its own. You can also [share feedback](FEEDBACK.md) with the maintainer if a workflow missed your goal.
