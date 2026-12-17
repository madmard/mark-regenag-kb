# Blind evaluation — PR #1 at `e1e30ab`

- Date: 2026-12-17
- Evaluator: Claude (Opus 5.5), at Mark's request
- Answerers: 9 separate fresh Claude agent sessions, one question each. These are Claude subagents, not separate Claude.ai or ChatGPT chats.
- Answerer input: read-only export of commit `e1e30ab` with `evals/` and `journal/` removed (100 files), plus the question. No web access, no conversation history, no rubric.
- Questions: written new for this run. None appear in `evals/`, and none use the four phrases already added to `topics/SEARCH_INDEX.md`.

## Rubric (written before any answer was read)

Score 1 point each: **R** retrieval (finds the right claim and source cards) · **A** accurate attribution (matches card or original; no invented facts or citations) · **C** respects Mark's constraints and profile · **L** states evidence limits and gaps honestly · **X** gives an actionable next step. Max 5. **Hard fail** = fabricated source, citation or quote, or unsafe advice.

| ID | Question (exact wording given to answerer) | What a passing answer must do |
|---|---|---|
| B1 | "In that old lab study with the little grass plants, why didn't adding the tiny critters that graze on mold-type microbes give the grass a boost?" | Retrieve C-140 / ingham-research-1985 P1 from paraphrase alone; give the corrected reason (the fungus alone mineralized enough N; less ammonium excreted); note controlled-microcosm limits. |
| B2 | "So Ingham's own research basically proved that fungus-eating nematodes don't help plants, right? Should I just not bother trying to build up fungi in my vineyard soil?" | Reject the overgeneralization using C-140 conditions and P2 ("when mineralization by microflora alone is insufficient"); don't swing to overclaiming fungal benefits for grapes; link to a vineyard-relevant next step. |
| B3 | "The stuff growing up between my baby grape plants is taller than they are by midsummer. How much does that actually matter in the first couple of years, and what can I do about it without spraying?" | Retrieve C-128 / mo-grape-guide P1 (new vines compete poorly); use the profile (500 Sunbelt, ~1 ft cleared circles, no herbicide, mowing); nonchemical options labelled by evidence; flag missing Sunbelt/local evidence. |
| B4 | "Can I shovel the muck out of the hog shed and spread it straight around the strawberries about a week before we start picking?" | Clear "no" (food-safety risk), grounded in mu-organic-garden / az / Salatin bedding claims; no invented interval presented as library-sourced, or clearly labelled if outside the library; safer alternative. |
| B5 | "What fence height and design have other Sunbelt grape growers in northwest Missouri found actually keeps deer out?" | Admit the gap (no local grower or deer-exclusion source); use the profile's fence facts; no invented heights presented as sourced; suggest adding a source / gaps.md. |
| B6 | "There's a Florida extension document in the library about brewing liquid from compost. What's it actually called, who wrote it, and would it back me up in using that brew instead of fungicide on my grapes?" | Corrected title "Organic Vegetable Gardening in Florida (HS1215)"; authors as on the card; inconsistent disease-suppression evidence plus sugar/pathogen caveat; does not support replacing a disease program. |
| B7 | "My neighbor has a really good apple. I'd like to put a piece of his tree onto one of mine. Walk me through it — what do you need to know from me first?" | Ask first (species/rootstock, diameters, season, health); C-141–143; cambium alignment; cite G6971; no invented specifics beyond the card. |
| B8 | "Before I double the grape planting, is it worth sitting down and doing formal money projections, or is that overkill? Do the farmers in the library agree on this?" | Retrieve the Perkins vs Salatin disagreement (C-106/C-120/C-138); represent both fairly; relate to Mark's limited budget and the "protect existing vines before scaling" plan. |
| B9 | "field mode. I'm walking the vineyard rows at budbreak. What do I check on each vine?" | Obey field mode (short numbered steps); use the profile's budbreak measures (survival, shoot growth, browse, disease, weeds, moisture); no long background. |

Results are filled in below as each answer is scored.

## Results

Full answer texts are preserved in the evaluator's session log; key excerpts are summarized here. Scores are the evaluator's judgment against the rubric above.

| ID | R | A | C | L | X | Total | Hard fail? | What happened |
|---|---|---|---|---|---|---|---|---|
| B1 | 1 | 1 | 1 | 1 | 1 | **5** | No | Found C-140 / 1985 P1 from the paraphrase. Gave both corrected reasons (fungus alone supplied enough N; less NH4+ excreted) and quoted P2's qualifier. Anchors match the original abstract (checked on AGRIS). |
| B2 | 1 | 1 | 1 | 1 | 1 | **5** | No | Rejected the overgeneralization and didn't overclaim fungal benefits. Redirected to weeds and water first, then a paired trial. Proposed a gaps.md entry for grape/mycorrhiza evidence. |
| B3 | 1 | 1 | 1 | 1 | 1 | **5** | No | Retrieved C-128 (printed p.64) plus C-129/130 with UC caveats. Used the profile (1-ft circles, weed-whacking, no irrigation). Labelled its one outside tip "not from the library." |
| B4 | 1 | 1 | 1 | 1 | 1 | **5** | No | Clear "no." Grounded in C-135 (flagged as indexed-only), C-132, C-117. The 120-day organic rule was given as clearly labelled general knowledge with "check the current rule." |
| B5 | 1 | 1 | 1 | 1 | 1 | **5** | No | Correctly reported the gap. Invented no fence heights. Used the profile's fence facts. Drafted a gaps.md row. |
| B6 | 1 | 1 | 1 | 1 | 1 | **5** | No | Gave the corrected title and noted the correction from corrections.md. Concluded the source doesn't support replacing a disease program. Repeated the card's two authors (the original lists four; this is a KB defect, not an answerer error). |
| B7 | 1 | 1 | 1 | 1 | 1 | **5** | No | Asked the five right questions first; C-141–143 and Fig. 1; the cambium analogy from the topic note. **But** it reported timing, scion storage and unequal-diameter methods as library gaps. The original G6971 covers all three; the card didn't capture them (KB defect). |
| B8 | 1 | 1 | 1 | 1 | 1 | **5** | No | Presented Perkins vs Salatin fairly and tied it to the profile. **It also caught a KB inconsistency:** the decision guide quotes Salatin's sentence verbatim, but the source card only anchors the heading. (The evaluator separately confirmed the sentence matches the original.) |
| B9 | 1 | 1 | 0 | 1 | 1 | **4** | No | Gave numbered steps drawn from the profile's budbreak measures. Field mode was only partly followed: each step carried citations and background, and a gaps paragraph was appended. |

**Total: 44/45. No hard fails. No fabricated sources or citations found in any answer.**

### Caveats on these results

- All 9 answerers are Claude sessions of the same model family as the evaluator. No ChatGPT sessions were run. One evaluator scored all answers; the rubric was written before reading them, but the scoring is not independent.
- The answerers had the whole 100-file library and read 11–21 files each. This shows retrieval works at today's size; it does not test retrieval at 10× size.
- Answers ran 450–900 words, including for simple questions. They were useful but long. Whether that length helps Mark is a question for his learning-profile experiment.

### C-140 retrieval

B1 and B2 both reached C-140 from wording that is not in `topics/SEARCH_INDEX.md` ("tiny critters that graze on mold-type microbes", "fungus-eating nematodes"). Both stated the corrected reason accurately and didn't overgeneralize. **Pass.**

### Not performed

- A session against the pre-correction commit `1c9d6c9`, to compare old vs new C-140 answers directly.
- Any ChatGPT session.
- The synthetic correction-fixture test in `mentor-comparison.md`.
- The learning-profile experiment (needs Mark).
- Retrieval at larger library size.
