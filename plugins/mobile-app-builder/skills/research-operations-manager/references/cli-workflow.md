# Apify CLI workflow

The user signs in once with `apify login` in their own terminal and approves the browser prompt. The CLI keeps the session. Run the commands below only in a terminal the user has authorized. Keep tokens and sign-in codes out of chat, scripts, project files and command arguments.

## 1. Check the CLI and account

```sh
apify --version
apify info            # shows the signed-in account
```

If `apify info` says you are not signed in, ask the user to run `apify login` themselves.

## 2. Read the Actor before you build input

Find the Actor first if you do not have one: search `actor-library/index.json` for the goal words and check `playbooks/index.json` for a matching playbook; the category file named in the index row has the snapshot inputs, example and outputs. Then confirm live:

```sh
apify actors info khadinakbar/<slug> --json            # title, build, pricing
apify actors info khadinakbar/<slug> --input --json    # live input schema
apify actors info khadinakbar/<slug> --readme          # modes, limits, examples
```

Compare with the specialist's Actor reference (references/actors.md). Use the live schema when they differ. Write the input to a new JSON file in the project's ignored research folder (for example `research/inputs/<date>-<slug>.json`). Check required fields, enum values, country/language codes and every limit field (`maxResults`, `maxItems`, per-query limits). Leave out modes that need an extra credential.

## 3. Preview the cost and get a yes

Cost = start event + rows × main event price + optional events the input enables (for example review enrichment, contact unlocks, email checks). Platform usage may also be billed; the reference says when. Show the Actor, input file, expected rows, estimate and the cap you will set. Wait for the user's yes.

## 4. Start one capped run

`apify call` has no spend cap flag, so start the run through the API with the CLI's stored session:

```sh
apify api POST /v2/acts/khadinakbar~<slug>/runs --body - \
  --params '{"maxItems": 100, "maxTotalChargeUsd": 2}' < research/inputs/<file>.json
```

- `maxTotalChargeUsd` caps pay-per-event charges. Set it to the approved budget.
- `maxItems` caps billable rows for pay-per-result Actors and bounds output for others.
- Also set the Actor's own input limits. A timeout or row limit alone does not cap every charge.

Save `data.id` (run ID) and `data.defaultDatasetId` from the response. If the response is unclear, check `apify runs ls khadinakbar/<slug>` before starting again.

## 5. Check the run and export rows

```sh
apify runs info <runId> --json
apify datasets get-items <datasetId> --format csv --limit <approvedRows> > research/exports/<date>-<slug>.csv
```

Check terminal status (`SUCCEEDED`, `FAILED`, `ABORTED`, `TIMED-OUT`), build number, item count and the charged amount. Mark missing charges as pending and incomplete runs as partial. Use `--format json` when the specialist needs nested fields. Open the export and confirm the expected columns before analysis.

## 6. Record it

Fill a [run manifest](../../apify-mobile-research/templates/run-manifest.json): Actor, build, input file, run ID, dataset ID, market, collected date, rows, charge, coverage gaps.

[Apify CLI reference](https://docs.apify.com/cli/docs/reference) · [Run Actor API](https://docs.apify.com/api/v2/act-runs-post)
