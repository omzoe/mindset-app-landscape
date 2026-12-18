# Methodology

Every cell is a value, a one-line factual note, and the public URLs it was read from, checked on the row's `checkDate`. Nothing is taken from memory, from a third-party review site's ranking, or from older research. If a fact cannot be read on the app's own public pages (its website, pricing page, help centre, terms, privacy policy, App Store or Google Play listing), it is `Not disclosed` for a transparency criterion, or the value is left blank. A guess is never stored as a fact.

Desk research only: no product on this list was bought or used. Nothing here describes the quality of an app's content.

## Peer groups

| `peerGroup` | Who | Why separate |
| --- | --- | --- |
| `audio-affirmation` | Affirmation and voice-loop specialists | One format, done deeply |
| `manifestation-spiritual` | Multi-format manifestation or spiritual platforms | The closest category to Omzoe |
| `mainstream-audio` | Meditation and sleep libraries | A price and distribution benchmark, not a like-for-like rival |

Omzoe has its own row (`peerGroup: omzoe`), scored from its own public pages under the same rules. A feature that is not yet live on Omzoe's production app is not scored as live.

## Tiers

`Yes`, `Partial`, `No`, `Not disclosed`.

- **Yes**: the app states it plainly and its public product material matches.
- **Partial**: the commitment or feature exists but is incomplete, limited to some products or plans, or buried.
- **No**: the app's public material states the opposite, or plainly contradicts the criterion.
- **Not disclosed**: the obvious public places were checked and say nothing either way.

## Practice formats (features CSV)

| Column | Yes means |
| --- | --- |
| `affirmations` | Affirmations are a core format. The note says `static library`, `user-written` or `generated` |
| `believabilityCalibrationGate` | Lines are scored or gated for believability before the user hears them (Partial: the user can rate or skip lines but there is no stated gate) |
| `guidedMeditation` | Guided meditations offered |
| `subliminalAudio` | Subliminal audio (statements under masking sound) offered |
| `sleepStories` | Narrated sleep stories offered |
| `affirmativeSongs` | Songs written or generated for the user's own goal (Partial: a library of affirmation songs not made for the user) |
| `dailyPracticeCardsOrReframes` | A day-by-day guided programme of practices or short reframing readings |
| `visionBoards` | Vision boards (images, collage or video) |
| `selfReflectionCompassOrIkigai` | A structured self-reflection exercise or assessment about purpose or personality |

Other columns:

- `personalizationDepth`: `static-library` (same content for everyone), `quiz-filtered` (library filtered by an onboarding quiz), `own-voice-recording` (user records their own lines), `single-intention-generated` (material generated for one stated goal).
- `permanentOwnership`: whether anything bought stays available after a subscription ends.
- Prices: US list prices in USD from the app's own pricing page or US App Store in-app purchase list. Where the list does not say which price belongs to which plan, the monthly and annual columns are blank and `pricingSummary` quotes the list.
- `freeBrowserTools`: free tools usable on the web with no sign-up; `0` when none were found.
- `appStoreAgeRating`: the US App Store content rating as listed.
- `whereThisAppWins`: one or two concrete, sourced strengths where the app is ahead of Omzoe.

## Transparency criteria (transparency CSV)

The ten criteria of The Honest Practice Standard (https://www.omzoe.com/articles/the-honest-practice-standard), scored only from public sources.

| Key | Criterion | Yes | No |
| --- | --- | --- | --- |
| `c1` | Believability over forced positivity | Lines can be adapted, stepped down, rewritten or removed, or a published rule says they are checked for believability | Only fixed absolute lines with no way to change them |
| `c2` | Plain non-clinical boundaries | A public disclaimer separates self-practice from professional care and names a crisis or professional route | Public material offers to fix a named condition or replace professional care |
| `c3` | No predictions or specific-person promises | Practices framed around the user's own state and conduct | Sells forecasts, readings of what will happen, or "specific person" programmes. Astrology offered as reflection is Partial; sold as prediction of events, No |
| `c4` | Audio craft safety | Public material marks sleep audio as for sleep and warns against listening while driving, or documents a return phase | Sleep audio presented for any time of day with no driving warning anywhere |
| `c5` | Human and AI transparency | States what is AI-generated and whether voices are human or synthesised (or that all is human-made by named people) | Generated material presented as human-made |
| `c6` | Ownership clarity | Terms say before purchase that one-off purchases stay after cancelling, or that everything is subscription-only | Terms remove purchases (silence is Not disclosed) |
| `c7` | Upfront pricing and easy cancellation | Prices on a public page and the cancellation route documented | Prices only after sign-up or a quiz, or cancellation only by contacting support |
| `c8` | Journal-class privacy and AI training | Privacy policy says user content is not sold, not used for advertising, and states whether it trains AI models | Policy allows sale or ad use of user content |
| `c9` | Age boundaries and healthy framing | States a minimum age and makes no body-change promises to young users. The App Store rating is a content rating and does not lower this score | Markets appearance or body change to minors |
| `c10` | Honest sourcing without hype or cynicism | Cites real sources and distinguishes research from tradition and design | Lab-sounding claims with no source, or medical claims |

A cell scored anything but `Not disclosed` has at least one source. A `Not disclosed` cell lists the pages that were checked and found silent.

## Sources

`sources.json` lists every URL read, with its kind, the app it belongs to, the check date and the HTTP status seen on that date. A URL cited in a CSV returned 200 (after redirects). Some stores and sites refuse automated requests; such a page is recorded with the status seen and is never the only source of a fact.

## Wording

Facts, never labels: no description of a company's motives. For example, "Privacy policy does not state whether journal entries are used for model training (checked 2026-12-15)", not a judgement.

## Refresh

Quarterly. A row older than 90 days is stale and is not cited until it has been re-checked.
