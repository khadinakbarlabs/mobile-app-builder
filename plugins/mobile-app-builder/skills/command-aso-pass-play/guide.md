---
name: "command-aso-pass-play"
description: "Coordinate the cross-platform /aso-pass-play workflow for Expo projects. Use when the user asks for this outcome."
---

# Command workflow: /aso-pass-play

Use this as a host-agnostic workflow. Adapt command names and capabilities to the active coding-agent host.

## Workflow contract

```yaml
description: "Full Play ASO refresh: keywords, screenshots, listing experiments, custom store listings, localization"
argument-hint: "<context>"
```

# /aso-pass-play

Full Play ASO refresh: keywords, screenshots, listing experiments, custom store listings, localization

## Workflow

Run from the project root. Assign the relevant agency role; delegate only when the user asks or active host instructions permit it and dispatch tools are available. Otherwise perform the same role sequentially and identify that mode. Reuse session authorization; role assignment does not authorize paid runs or external publication.

Use [the Play keyword guide](../aso-keywords-play/guide.md) for listing research. Use the publisher's matching Actor or its export for external evidence. Follow [Apify sign-in and run limits](../research-coordinator/references/apify-research.md). Steps depend on the request.

## Related skills

Skills called by this command live in `skills/`. Sub-agents spawned live in `agents/`.

See plugin README.md for full skill index.
