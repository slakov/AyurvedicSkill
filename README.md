# Ayurvedic Constitution Guide Skill

This repository contains an OpenClaw skill draft for reflective Ayurvedic constitution assessment and low-risk nutrition, health, and lifestyle guidance.

The skill is intentionally instruction-only. It does not run code, request credentials, or require external services.

## Skill

- Path: `skills/ayurvedic-constitution-guide`
- Invocation name: `ayurvedic-constitution-guide`
- Purpose: estimate likely Vata, Pitta, Kapha, dual, or unclear patterns from a questionnaire, then provide conservative food and lifestyle suggestions.

## Safety Positioning

This skill must remain a wellness reflection tool, not a medical tool. It should not diagnose disease, prescribe treatments, recommend supplements or detoxes, or suggest medication changes. The safety reference cites NCCIH, FDA, WHO, Frontiers, Zenodo, and CCRAS resources for cautious framing around Ayurveda, Prakriti assessment limits, and traditional medicine safety.

## Reference Strategy

The skill uses open/public sources where possible:

- Public health and safety: NCCIH, FDA, WHO.
- Open-access Prakriti assessment review: Frontiers in Medicine.
- Open psychometric dataset: Zenodo Brief Prakriti Inventory package.
- Official but restricted context: CCRAS Ayur Prakriti portal and manual. The skill must not copy CCRAS scale content or claim to be official.

## Local Checks

```bash
ruby -ryaml -e 'p YAML.load_file("skills/ayurvedic-constitution-guide/SKILL.md")'
```

When the ClawHub CLI is available:

```bash
npm i -g clawhub
clawhub skill publish ./skills/ayurvedic-constitution-guide --dry-run
```

## Publishing

ClawHub is the registry for OpenClaw skills. For a public listing, publish with the `clawhub` CLI under your own ClawHub owner handle. Use a pull request for review in this repository or in a curated catalog repository; do not open a PR against `openclaw/clawhub` unless you are changing the registry app or its documentation.
