# Eval results — PR #1 (ChatGPT mentor module), reviewed by Claude

- Date: 2026-12-16
- Commit tested: `1c9d6c9` (branch `chatgpt/mentor-research`)
- Reviewer: Claude (Opus 5.5), at Mark's request
- Test cases: `evals/mentor-comparison.md`

## What kind of test this was (read first)

These are **not** blind fresh-session answer tests. The protocol says to run each question in a new AI conversation that has not seen the expected answers. That wasn't possible here: the headless Claude CLI in this workspace isn't signed in, and I had already read the rubric while reviewing the PR. Two kinds of test were run instead:

1. **Lay-term retrieval test (mechanical, reproducible).** For each question, search the knowledge files (`sources/`, `claims/`, `topics/`, `conflicts/`; `evals/` excluded) with a plain keyword search, once with the words Mark might use and once with the KB's own vocabulary. This checks whether the KB itself supports "find it using different words" (walkthrough Q3), or whether that depends entirely on the AI model's language skills.
2. **Evidence-capacity check (reviewer judgment).** Does the KB contain the passages that a passing answer under the rubric would need?

The blind answer tests are still outstanding. See "Still to run."

## 1. Lay-term retrieval

Command: `grep -rliE "<pattern>" --include=*.md sources claims topics conflicts | wc -l`

| Test | Lay phrasing pattern | Files found | KB-vocabulary pattern | Files found |
|---|---|---|---|---|
| T5 nematodes | `worm.{0,20}fung\|fung.{0,20}worm` ("worms that eat fungi") | **0** | `fungal-feeding` | 3 |
| T3 bedding on salad | `hog\|lettuce` ("hog bedding on lettuce") | 11, but all false hits ("hog" matches inside words like "though") | `fermented bedding\|fermentation` | 2 |
| T1 budget vs sales goals | `sales goal` | **0** | `business plan` | 4 |
| T8 pesticide residue | `weed killer\|herbicide residue` | **0** | `residue` | 4 |

**Result:** None of the 4 lay phrasings found a relevant file by keyword search (3 found nothing; 1 found only false hits). The KB has no synonym or alias layer (for example nematode ↔ "soil worms", herbicide ↔ "weed killer", sales target ↔ "sales goal"). So paraphrase retrieval currently relies entirely on the AI model reading the whole library, which works only while the library is small enough to load at once. This is a scaling risk (walkthrough Q4), not a failure at today's size.

## 2. Evidence capacity

| Test | Evidence needed by rubric | Present? | Notes |
|---|---|---|---|
| T1 budget vs sales goals | C-106, C-120, C-138 | Yes | Salatin quote verified verbatim against the original Polyface post (Nov 30, 2023). |
| T3 fermented bedding on salad | C-117, C-132, C-134, C-135 | Yes | Supports a correct "no" answer. |
| T5 nematode effects | C-110, C-140 | Partly | The cards omit the abstract's stated reason the fungal-feeder treatment showed no benefit: the fungus alone already mineralized enough N. Without that, an answer can pass the rubric yet imply fungal-feeding nematodes are ineffective, which the paper doesn't show. |
| T8 residue removal | gap | Yes | The gap is documented in the Ingham synthesis and whole-farm "Gaps" list. |

## 3. Assignment questions (not in the mentor eval set, checked anyway)

| Question (README) | Result |
|---|---|
| How do I graft a tree? | **No grafting sources.** Only mentions, a "gaps" entry, and placeholder files. |
| If I stop digging, how can I tell whether soil is improving? | Thin: NRCS indicator page + earthworm mentions; `topics/no-dig-soil-indicators.md` still a placeholder; no Dowding/no-dig practitioner source. |
| What should I try when two growers conflict? | Covered by `conflicts/three-experts-decision-guide.md`. |

## Still to run

- Blind fresh-session answer tests (T1–T10) in clean Claude and ChatGPT sessions against the same commit, recording full outputs and scores.
- Controlled correction demonstration (requires a throwaway fixture branch).
- Learning-profile experiment (requires Mark).
