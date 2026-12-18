# Dataset card: Manifestation, Affirmation and Mindset App Landscape 2027: 15 Apps Audited from Public Sources

## Summary

| | |
| --- | --- |
| Version | 1.0.0 (released 2026-12-18) |
| Rows | 15 apps (Omzoe and 14 others) |
| Check date | 2026-12-15 |
| Columns | 9 practice formats, personalisation, ownership, pricing, free tools, App Store rating; 10 transparency criteria |
| Sources | 127 public URLs |
| Licence | CC BY 4.0 |
| Home | https://www.omzoe.com/articles/manifestation-and-mindset-apps-compared |

## What it is for

Comparing manifestation, affirmation and meditation apps on what their own public pages say: which formats each offers, how personal it gets, what it costs, what stays after cancelling, and how plainly each states its boundaries, pricing, data use and use of AI. It suits people choosing an app, journalists and researchers looking at the category, and app makers checking their own row.

It is not a review. No app was bought or used, nothing measures the quality of anyone's content, and nothing reports results for users.

## Cohort

Three peer groups, kept apart so a passive audio library is never compared with a multi-format practice app as if they were one product:

- **Audio affirmation apps** (`audio-affirmation`): I am, Innertune, Noesis, Selfpause, ThinkUp.
- **Manifestation and spiritual platforms** (`manifestation-spiritual`): Gaia, Law of Attraction Toolbox, Manifestive, Mindvalley, Perfectly Happy.
- **Mainstream meditation and sleep libraries** (`mainstream-audio`): Balance, Calm, Headspace, Insight Timer.

Omzoe's own row sits beside each group (`peerGroup: omzoe`).

## Collection

- Every row was read on its `checkDate` from the app's website, pricing page, help centre, terms, privacy policy and US App Store listing (Google Play where it could be attributed).
- A fact that could not be read on a public page is `Not disclosed` (transparency) or left blank, never guessed.
- Every scored cell cites at least one URL that returned HTTP 200 on the check date; a `Not disclosed` cell lists the pages that were checked and found silent.
- Notes state facts, never labels or motives.

## Conflict of interest

Omzoe makes one of the apps in this dataset and wrote the criteria. Its row is scored under the same rules from its own public pages, including where it scores Partial. Every cell of every row carries its sources so anyone can check it, and the comparison article names the cases where another app is the better pick.

## Known limits

- Some help centres refuse automated requests; for those apps, facts come from terms, privacy policies and homepage FAQs, and gaps are marked `Not disclosed`.
- App Store in-app purchase lists often do not say which price belongs to which plan; those prices stay in `pricingSummary` and the monthly and annual columns are blank.
- Prices are US list prices in USD on the check date; local prices, trials and discounts differ.
- `Not disclosed` means the public pages read say nothing either way. The app may still offer it inside the product.
- The App Store rating is Apple's content rating, not the app's minimum account age.

## Maintenance

Re-checked quarterly, next by 2027-03-15. Each re-check is released as a new minor version; earlier versions stay available. Corrections: through [omzoe.com/support](https://www.omzoe.com/support), with a dated public link. A cell changes only on public evidence.

## Licensing

Omzoe's compilation, scores and notes are released under CC BY 4.0. App names and trademarks belong to their owners and are used to identify the apps. Quoted wording is short and attributed to its source URL.
