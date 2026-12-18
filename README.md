Canonical home: https://www.omzoe.com/articles/manifestation-and-mindset-apps-compared

# Manifestation, Affirmation and Mindset App Landscape 2027: 15 Apps Audited from Public Sources

Version 1.0.0 · released 2026-12-18 · rows checked 2026-12-15 · licence [CC BY 4.0](LICENSE)

Omzoe and 14 manifestation, affirmation and meditation apps, read from their own public pages on one date: which practice formats each offers, how personal it gets, what it costs, what you keep after cancelling, and how each scores against ten transparency criteria. Every cell holds a value, a one-line note and the public URLs it was read from. Desk research only: no app was bought or used, and nothing here rates the quality of anyone's content.

- Comparison article (the dataset's home): https://www.omzoe.com/articles/manifestation-and-mindset-apps-compared
- Transparency scorecard: https://www.omzoe.com/articles/mindset-app-transparency-scorecard-2027
- The ten criteria: https://www.omzoe.com/articles/the-honest-practice-standard

## Key findings (2026-12-15)

- **14 apps** besides Omzoe, in three peer groups: 5 audio affirmation apps, 5 manifestation and spiritual platforms, 4 mainstream meditation and sleep libraries.
- The most formats any of the 14 other apps' public pages describe is **5 of 9**; Omzoe's row (self-assessed under the same rules) has 9.
- **9 of 14** have a free tier; **5** list a one-off price.
- What stays after a subscription ends: 0 Yes, 6 Partial, 5 No, 3 not disclosed.
- Of 140 transparency cells across the 14 apps: 50 Yes, 58 Partial, 6 No, 26 not disclosed.

Y Yes · P Partial · N No · ND Not disclosed. c1–c10 are the transparency criteria (see `METHODOLOGY.md`). Prices are US list prices; blank where the app's store list does not say which price is which plan.

| App | Peer group | Formats (Yes of 9) | $/mo | $/yr | c1 | c2 | c3 | c4 | c5 | c6 | c7 | c8 | c9 | c10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Omzoe | omzoe | 9 | 14.99 |  | Y | Y | Y | Y | Y | Y | P | Y | Y | Y |
| I am | audio-affirmation | 1 | 14.99 | 59.99 | ND | ND | Y | ND | ND | P | P | N | Y | N |
| Innertune | audio-affirmation | 1 |  |  | P | Y | Y | P | Y | P | P | P | Y | P |
| Noesis | audio-affirmation | 2 |  |  | Y | Y | Y | ND | P | Y | P | Y | Y | Y |
| Selfpause | audio-affirmation | 1 |  |  | Y | P | Y | P | P | P | P | N | P | N |
| ThinkUp | audio-affirmation | 1 | 7.99 | 39.99 | Y | ND | Y | ND | ND | ND | P | P | Y | N |
| Gaia | manifestation-spiritual | 1 | 15.99 | 139.99 | ND | ND | P | ND | P | P | Y | P | ND | ND |
| Law of Attraction Toolbox | manifestation-spiritual | 3 | 12.99 | 29.99 | P | ND | Y | ND | P | ND | P | P | Y | P |
| Manifestive | manifestation-spiritual | 2 | 8.99 | 49.99 | P | Y | P | ND | Y | P | Y | P | Y | P |
| Mindvalley | manifestation-spiritual | 2 |  | 499.00 | ND | P | Y | ND | Y | P | P | P | Y | P |
| Perfectly Happy | manifestation-spiritual | 2 | 10.99 | 58.99 | P | P | Y | ND | ND | Y | Y | N | P | P |
| Balance | mainstream-audio | 2 | 11.99 | 69.99 | ND | Y | Y | P | P | Y | Y | P | P | P |
| Calm | mainstream-audio | 3 |  |  | ND | Y | Y | Y | P | Y | Y | P | Y | P |
| Headspace | mainstream-audio | 3 | 12.99 | 69.99 | ND | Y | Y | P | P | P | P | P | Y | P |
| Insight Timer | mainstream-audio | 5 | 9.99 | 59.99 | ND | Y | Y | P | Y | Y | Y | Y | P | P |

Omzoe compiled this dataset and its row is self-assessed under the same rules, from its own public pages. Read it with that in mind.

## Files

| File | What it holds |
| --- | --- |
| `manifestation-apps-features-2027.csv` | One row per app: nine practice formats, personalisation, ownership, prices, free tools, App Store rating and where the app is ahead of Omzoe. |
| `mindset-app-transparency-2027.csv` | One row per app: the ten transparency criteria, each with its note and sources. |
| `sources.json` | All 127 public URLs read, with kind, app, check date and the HTTP status seen. |
| `summary.json` | The counts the articles quote, computed from the rows. |
| `METHODOLOGY.md` | Peer groups, tiers, every column and criterion, and the sourcing rules. |
| `DATASET_CARD.md` | Scope, collection, limits, refresh schedule and licensing. |
| `CITATION.cff`, `LICENSE` | How to cite; CC BY 4.0. |

## Data dictionary

### `manifestation-apps-features-2027.csv`

| Column | Meaning |
| --- | --- |
| `id`, `name`, `peerGroup`, `checkDate` | The app, its peer group and the date its row was read. |
| `affirmations` | Affirmations: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `believabilityCalibrationGate` | Believability gate: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `guidedMeditation` | Guided meditation: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `subliminalAudio` | Subliminal audio: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `sleepStories` | Sleep stories: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `affirmativeSongs` | Songs for your goal: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `dailyPracticeCardsOrReframes` | Day-by-day programme: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `visionBoards` | Vision boards: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `selfReflectionCompassOrIkigai` | Self-reflection exercise: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `<column>Note`, `<column>Sources` | Each capability's one-line factual note and its source URLs, space-separated. |
| `personalizationDepth`, `personalizationNote` | `static-library`, `quiz-filtered`, `own-voice-recording` or `single-intention-generated`. |
| `permanentOwnership`, `permanentOwnershipNote` | Whether anything bought stays available after a subscription ends. |
| `monthlyUsd`, `annualUsd`, `oneOffUsd` | US list prices in USD; blank where the app does not say which price belongs to which plan. |
| `freeTier`, `pricingSummary`, `pricingSources` | Whether there is a free tier, the prices as published, and where they were read. |
| `freeBrowserTools` | Free tools usable on the web with no sign-up. |
| `appStoreAgeRating` | The US App Store content rating (not a minimum account age). |
| `whereThisAppWins` | Concrete strengths where the app is ahead of Omzoe, `|`-separated. |

### `mindset-app-transparency-2027.csv`

| Column | Meaning |
| --- | --- |
| `id`, `name`, `peerGroup`, `checkDate` | As above. |
| `c1` | Believability over forced positivity: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c2` | Plain non-clinical boundaries: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c3` | No predictions or specific-person promises: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c4` | Audio craft safety: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c5` | Human and AI transparency: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c6` | Ownership clarity: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c7` | Upfront pricing and easy cancellation: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c8` | Journal-class privacy and AI training: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c9` | Age boundaries and healthy framing: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `c10` | Honest sourcing without hype or cynicism: `Yes`, `Partial`, `No` or `Not disclosed`. |
| `<criterion>Note`, `<criterion>Sources` | The one-line factual note and source URLs behind each score. |

### `sources.json`

An array of `{ url, kind, app, checkedOn, httpStatus, note? }`. `kind` is one of `app-store`, `play-store`, `website`, `pricing`, `terms`, `privacy`, `help`, `other`. Every URL cited in a CSV loaded with status 200 on the check date.

## Updates and corrections

Every row is re-checked each quarter, next by 2027-03-15; each re-check is a new minor version. A row older than 90 days is not cited until it has been re-read. If you make one of these apps and a cell is out of date, contact us through [omzoe.com/support](https://www.omzoe.com/support) with a dated public link.

## Cite this dataset

Omzoe (2026). _Manifestation, Affirmation and Mindset App Landscape 2027: 15 Apps Audited from Public Sources_ (Version 1.0.0) [Data set]. https://www.omzoe.com/articles/manifestation-and-mindset-apps-compared

```bibtex
@misc{omzoe2026applandscape,
  author       = {{Omzoe}},
  title        = {Manifestation, Affirmation and Mindset App Landscape 2027: 15 Apps Audited from Public Sources},
  year         = {2026},
  version      = {1.0.0},
  howpublished = {\url{https://www.omzoe.com/articles/manifestation-and-mindset-apps-compared}},
  note         = {Dataset, CC BY 4.0}
}
```

## Licence

CC BY 4.0 for Omzoe's compilation, scores and notes: reuse, chart or build on it with attribution and a link to https://www.omzoe.com/articles/manifestation-and-mindset-apps-compared. App names are their owners' trademarks and are used to identify them. Facts are sourced from each app's own public pages, and any quoted wording is short and attributed to its source URL.
