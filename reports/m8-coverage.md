# The C-E3 measure at the start of M8

This report gives C-E3 for the whole library after the first draft of all 35 volumes. M8 needs C-E3 at 100% at the edition commit (spec 15, row M8). The report gives the distance to that goal and the plan for M8.

## How the numbers are made

The method is the same as in `reports/m5-coverage.md`. The new part is the curated part of C-E3 (mathlib-agent#37). It counts only the E3 candidates from a curated list or from the top of the used-by ranking.

- Mathlib commit: e54979a532 (the index of the edition).
- Handbook: v0.8.0, with the first draft of V00 to V34.
- The record is `records/coverage.json`, with the date 2026-11-28.

## The numbers

The column "Curated" gives the curated part of C-E3. V00 has no E3 candidate, so it is not in the table.

| Volume | Declarations | E3 candidates | C-home | C-depth | C-E3 | Curated |
|---|---|---|---|---|---|---|
| V01 | 5,002 | 60 | 38% | 35% | 7% | 0% |
| V02 | 7,978 | 124 | 42% | 40% | 11% | 40% |
| V03 | 12,412 | 132 | 30% | 27% | 11% | 55% |
| V04 | 21,777 | 329 | 23% | 16% | 7% | 25% |
| V05 | 24,928 | 377 | 19% | 17% | 4% | 25% |
| V06 | 12,225 | 228 | 27% | 26% | 12% | 54% |
| V07 | 11,967 | 432 | 32% | 30% | 8% | 38% |
| V08 | 5,928 | 163 | 69% | 66% | 14% | 52% |
| V09 | 15,250 | 536 | 10% | 9% | 4% | 17% |
| V10 | 8,612 | 534 | 30% | 28% | 6% | 50% |
| V11 | 4,132 | 252 | 86% | 80% | 15% | 61% |
| V12 | 7,355 | 351 | 35% | 33% | 9% | 30% |
| V13 | 20,493 | 489 | 27% | 24% | 8% | 27% |
| V14 | 8,617 | 198 | 67% | 63% | 8% | 38% |
| V15 | 6,632 | 249 | 56% | 51% | 6% | 21% |
| V16 | 13,515 | 593 | 27% | 26% | 7% | 45% |
| V17 | 4,095 | 110 | 76% | 69% | 20% | 33% |
| V18 | 13,872 | 419 | 52% | 46% | 11% | 33% |
| V19 | 4,481 | 177 | 66% | 61% | 19% | 37% |
| V20 | 4,358 | 224 | 77% | 73% | 23% | 87% |
| V21 | 1,197 | 55 | 100% | 97% | 51% | 86% |
| V22 | 4,821 | 178 | 98% | 94% | 34% | 52% |
| V23 | 4,795 | 163 | 97% | 92% | 14% | 36% |
| V24 | 34,110 | 180 | 29% | 28% | 11% | 87% |
| V25 | 13,161 | 160 | 38% | 37% | 14% | 60% |
| V26 | 14,280 | 88 | 54% | 53% | 28% | 50% |
| V27 | 8,301 | 85 | 99% | 98% | 19% | 100% |
| V28 | 7,613 | 263 | 100% | 96% | 30% | 100% |
| V29 | 4,974 | 284 | 100% | 96% | 37% | 100% |
| V30 | 8,131 | 384 | 52% | 50% | 26% | 66% |
| V31 | 3,268 | 42 | 98% | 95% | 40% | 85% |
| V32 | 4,442 | 192 | 100% | 97% | 59% | 94% |
| V33 | 5,632 | 92 | 100% | 98% | 42% | 100% |
| V34 | 7,451 | 82 | 5% | 1% | 0% | 0% |
| All | 335,808 | 8,225 | 44% | 41% | 14% | 44% |

At M5, C-E3 was 6% and the curated part was 24%. The drafts of M6 and M7 gave the increase.

## What the numbers show

1. The volumes of M6 and M7 (V21, V22, V27 to V29 and V31 to V33) have a home for almost every module. The writers of these volumes got a list of all the modules of the volume, and each module went into one section.
2. The older volumes have a home for less than half of their modules. V34 (5%), V09 (10%), V05 (19%), V04 (23%) and V24 (29%) are the lowest. Their sections cover the main modules of each area, but many modules have no section.
3. The curated part is at 100% only in V27, V28, V29 and V33. V01 and V34 have no curated candidate with E3 text.
4. The docstring part is far from 100% in all volumes. Most of its names are technical steps of one proof.

## The plan for M8

1. **Homes for all modules.** For each volume with C-home below 95%, a pass gives each module with no home to one section, the same way as for the volumes of M6 and M7. A module that has no place in a section gets a new section. When this pass is complete, C-home is 100% and C-depth follows from the E1 and E0 records.
2. **The E3 pass of the curated part.** For each volume, the pass adds each curated name with an E3 proof in a section to `explains: E3` in the front matter of that section. Where no section proves a curated name, the pass writes the proof. The target is 100% for the curated part.
3. **Lowered names.** `mlib coverage` does not read the `lower` field of 04.4 yet. When it does, a name under a "Main results" heading that a section lowers with a reason counts as done, and it needs E2 text.
4. The measure runs again at the end of each pass and at each edition.


## The measure at the end of M8

This part gives the numbers again after the passes of M8. C-E3 is now 100% for the whole library, and so is the curated part.

- Mathlib commit: e54979a532 (the index of the edition).
- Handbook: commit 4a60d43 of tamnd/mathlib-handbook, after the docstring pass of V18.
- The record is `records/coverage.json`, with the date 2026-12-01.
- `mlib coverage` now reads the field `lower` of 04.4, so item 3 of the plan is done.

| Volume | Declarations | E3 candidates | C-home | C-depth | C-E3 | Curated |
|---|---|---|---|---|---|---|
| V01 | 5,002 | 60 | 100% | 96% | 100% | 100% |
| V02 | 7,978 | 124 | 100% | 97% | 100% | 100% |
| V03 | 12,412 | 132 | 100% | 93% | 100% | 100% |
| V04 | 21,777 | 329 | 100% | 90% | 100% | 100% |
| V05 | 24,928 | 377 | 100% | 97% | 100% | 100% |
| V06 | 12,225 | 228 | 100% | 97% | 100% | 100% |
| V07 | 11,967 | 432 | 100% | 98% | 100% | 100% |
| V08 | 5,928 | 163 | 100% | 99% | 100% | 100% |
| V09 | 15,250 | 536 | 100% | 94% | 100% | 100% |
| V10 | 8,612 | 534 | 100% | 98% | 100% | 100% |
| V11 | 4,132 | 252 | 100% | 99% | 100% | 100% |
| V12 | 7,355 | 351 | 100% | 99% | 100% | 100% |
| V13 | 20,493 | 489 | 100% | 95% | 100% | 100% |
| V14 | 8,617 | 198 | 100% | 97% | 100% | 100% |
| V15 | 6,632 | 249 | 100% | 95% | 100% | 100% |
| V16 | 13,515 | 593 | 100% | 98% | 100% | 100% |
| V17 | 4,095 | 110 | 100% | 93% | 100% | 100% |
| V18 | 13,872 | 419 | 100% | 93% | 100% | 100% |
| V19 | 4,481 | 177 | 100% | 97% | 100% | 100% |
| V20 | 4,358 | 224 | 100% | 98% | 100% | 100% |
| V21 | 1,197 | 55 | 100% | 99% | 100% | 100% |
| V22 | 4,821 | 178 | 100% | 98% | 100% | 100% |
| V23 | 4,795 | 163 | 100% | 98% | 100% | 100% |
| V24 | 34,110 | 180 | 100% | 99% | 100% | 100% |
| V25 | 13,161 | 160 | 100% | 99% | 100% | 100% |
| V26 | 14,280 | 88 | 100% | 99% | 100% | 100% |
| V27 | 8,301 | 85 | 100% | 100% | 100% | 100% |
| V28 | 7,613 | 263 | 100% | 99% | 100% | 100% |
| V29 | 4,974 | 284 | 100% | 99% | 100% | 100% |
| V30 | 8,131 | 384 | 100% | 99% | 100% | 100% |
| V31 | 3,268 | 42 | 100% | 98% | 100% | 100% |
| V32 | 4,442 | 192 | 100% | 99% | 100% | 100% |
| V33 | 5,632 | 92 | 100% | 99% | 100% | 100% |
| V34 | 7,451 | 82 | 100% | 88% | 100% | 100% |
| All | 335,808 | 8,225 | 100% | 96% | 100% | 100% |

## What changed in M8

1. **Homes.** Each module of the library now has a home section, so C-home is 100% in every volume.
2. **The curated part.** Each curated name has an E3 treatment in a section. The last three names were the two covering theorems of Besicovitch and the divergence theorem of `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` in V18.
3. **The docstring part.** The docstring pass treated 6,506 names under a "Main" heading that had no E3 treatment. Of these, 364 names got E3, and 6,142 names were lowered to E2 with a reason in the field `lower`. Each lowered name has a numbered statement with a short proof or a proof idea.
4. **New sections.** The passes added new theory sections where no section had room. The handbook now has 1,753 sections.

## What is still open

1. C-depth is below 95% in V03, V04, V09, V17, V18 and V34. These are declarations that need E1, but the home section of their module gives them only E0. The E1 records of these volumes close the gap.
2. Some sections are over 3,500 words. A later pass splits them.
3. The measure runs again at each edition, so that C-E3 stays at 100% when Mathlib adds new main results.
