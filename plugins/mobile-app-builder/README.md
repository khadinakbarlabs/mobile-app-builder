# Mobile App Builder

![Mobile App Builder](https://raw.githubusercontent.com/khadinakbarlabs/mobile-app-builder/main/assets/mobile-app-builder-logo-v9.png)

Research, design, build, launch and grow iOS, Android and web apps with 31 focused skills, 8 specialist leads and 8 commands. The set includes 191 detailed workflow guides. Start with a new idea, improve an existing app, or request one focused task. [Meet the mobile app team](docs/APP-TEAM.md) to find the lead and guide for each outcome.

## Choose your outcome

- **New app:** research the opportunity, define the first useful feature, and design the mobile and web experience.
- **Existing app:** inspect the actual stack, preserve working features and design, reproduce issues, and verify focused fixes.
- **One task:** improve UI/UX, research competitors or creators, prepare screenshots and metadata, check quality, or improve SEO.

See [Start here](docs/START-HERE.md), [workflow index](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/agency/INDEX.md), [web development](skills/build-web-app/guide.md), [resources](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/docs/RESOURCES.md) and [prompt examples](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/docs/PROMPTS.md). Start with `/mobile-app-builder:new-app` or `/mobile-app-builder:improve-app`; the other commands cover research, design, build, testing, launch and growth.

The [context and reporting workflow](docs/INTELLIGENT-WORKFLOW.md) helps the assistant use your current app state, keep decisions in a reviewable project card and recommend one useful next move. For multi-finding work, it can make a self-contained visual HTML report from evidence you choose to include. [Recurring-work recipes](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/plugins/mobile-app-builder/docs/RECURRING-WORK.md) are available when you choose ongoing checks, and [feedback](docs/FEEDBACK.md) is optional. Installation creates no schedule or publisher telemetry.

## Platforms and workflow

The library covers iOS and Android development, native capabilities, store readiness, responsive web UI, routing, rendering, browser accessibility and SEO. Existing apps retain their actual framework; use that framework's appropriate tools and current documentation. Shared code changes require checks on all affected platforms.

Specialists cover research, strategy, UI/UX, engineering, QA, launch and growth. You do not need to learn role names or run a full process for one result. External research starts with the publisher's Apify Actors or their exports, and other sources the user has can fill gaps. See [Apify sign-in and research](skills/research-coordinator/references/apify-research.md) for setup, scope and run limits.

## Install

Add it from the Claude plugin directory, or follow [Claude Code's plugin guide](https://code.claude.com/docs/en/discover-plugins) with the marketplace `khadinakbarlabs/mobile-app-builder` and the plugin name `mobile-app-builder`.

## Execution and data handling

This core provides readable skills, specialist instructions, resources and written procedures. It has no startup hook, declared remote connector, automatic dependency installation, plugin-owned telemetry or hosted backend. It ships no executable code. Framework examples and development commands apply to the consuming user's project and authorized development environment.

This directory edition is a lean, text-only core: it ships no scripts and keeps the research desks, the 49-Actor map and the main build, design, launch and growth guides. The full Actor library (about 650 Actors), research playbooks, Android-specific guides and advanced growth extras are in the [full edition](https://github.com/khadinakbarlabs/mobile-app-builder), and links to them point there. Personal data: this edition does not collect personal contact details such as emails or phone numbers. Creator research covers public profile stats only, and the user contacts creators through each platform's own messaging. Project inspection and reports are written procedures. Read the app's manifests yourself, and write reports in the shape of [the example](templates/decision-report.json).

The host controls file, shell and network access. Workflows can guide user-authorized project changes, research, builds and release preparation. Accounts, paid runs, deployment and store operations require the user's actual scope. Never discover credentials in arbitrary files or include them in chat or public outputs. Some workflows send user-authorized project sources, builds, assets or research inputs to services beyond declared connectors and can save personal data in the user workspace. The [technical CLI and data-handling page](https://github.com/khadinakbarlabs/mobile-app-builder/blob/main/docs/CLI-DATA-HANDLING.md) lists those destinations and boundaries. The publisher operates no data receiver or datastore.

Validation, behavioral tests, deployed URLs, device evidence, store acceptance and directory approval are separate checks. A release of this workflow library does not establish those outcomes for a consuming app.

[Privacy](PRIVACY.md) · [Terms](TERMS.md) · [Support](SUPPORT.md) · [Security](SECURITY.md) · [License](LICENSE)
