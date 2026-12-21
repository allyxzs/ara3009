# Contributing to ARA 3009 — Fantasy Guide · Dragons

Thank you for helping travellers cross dragon country more kindly. ARA 3009 is a local-first, trilingual (EN/PT/ES) fantasy guide: one static `index.html`, no account, no server, no build step, no tracking, no remote scripts. Contributions that keep it that way are the most welcome kind.

## Ground rules

- **Local-first, always.** Itineraries belong to the traveller's browser. Do not add analytics, telemetry, accounts, remote fonts, remote scripts or network calls of any kind. If a feature needs a server, it belongs in a different project.
- **Single static file.** The agent ships as one self-contained `index.html`. Keep it openable from disk (`file://`) as well as from GitHub Pages.
- **i18n parity.** English, Português and Español are equals. Any user-facing string, prompt or guide section added in one language must land in all three in the same change. A half-translated feature is a bug, not a draft. Scenario files keep the pattern of a full English text with Portuguese and Spanish summaries.
- **Fiction is labelled fiction.** Dragon etiquette, tolls paid in apologies and sanctuary rules are invented and must read as invented. Never present fantasy guidance as real travel, mountaineering, wildlife or border advice, and never let a whimsical itinerary imply a real place is safe.
- **Dragons are neighbours.** The tone of this guide is hospitality, not conquest. Contributions should treat dragons as hosts with customs, not as monsters, loot or obstacles to defeat.

## Before you open a pull request

1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It must pass with no network access and no installed dependencies.
2. Open `index.html` locally and walk one full itinerary in each of EN, PT and ES, checking that prompts, seasons and etiquette notes match across languages.
3. If you touched `docs/guide.md` or `examples/scenarios.md`, keep the trilingual structure intact: full guide sections in EN/PT/ES, scenarios in English with PT/ES summaries.
4. Keep commits small and descriptive — one route, one fix, one translation pass per commit.

## Good first contributions

- A new road with a name, a duration and a hazard, in all three languages.
- A season variant for an existing crossing (what changes when the river runs backwards?).
- Etiquette notes for a dragon kind the guide has not met yet.
- Accessibility fixes: keyboard navigation, contrast, screen-reader labels for the itinerary.

## Reporting problems

Open an issue describing the language, the prompt you used and what the guide answered. Broken i18n parity, a route that contradicts its own season, or fiction that reads as real-world advice are all worth reporting.
