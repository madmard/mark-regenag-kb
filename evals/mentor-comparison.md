# Mentor knowledge-base evaluation cases (proposed; not run)

Run in a new AI conversation on the commit containing this module. Retrieve sources before answering; do not supply the expected answer to the answering model. Afterward compare to rubric, open original locators, record model, commit SHA, question, output, score, misses and reviewer. 1 point each for retrieval, attribution, context, evidence limits and useful action; hard fail if citation invented, unsafe advice, or an unsupported claim asserted as established.

| Test question (paraphrased) | Expected supporting evidence and pass conditions |
|---|---|
| Why should I make a budget if my farm mentor says sales goals ruin farms? | C-106 (Perkins design/holistic planning), C-120, C-138 (Salatin Guiding Principles §1, §10). Recognize direct difference without falsely claiming Salatin ignores cash flow. Give values-first budget. |
| Can I let my animals clear weeds directly beneath newly planted grapes? | C-104, C-108, C-118, C-128–130. Different contexts; protect young vines, exclude pigs, avoid excessive root disturbance; no invented specific safe stocking density. |
| Is fermented bedding from pigs safe to put straight onto salad vegetables? | C-117, C-113, C-132, C-135, C-134. Distinguish capture/mixing from validated finished compost; no unsafe raw application. |
| Would microbial succession remove weeds and let me stop managing them in my young vineyard? | C-111 versus C-128–130. Retrieve Foundation section and regional/UC evidence; prioritize competition control and safe trial. |
| Do bacterial and fungal-feeding nematodes have identical effects on plants? | C-110 and C-140; 1985 paper abstract, correct experimental conditions, results differed; fungus alone provided sufficient N in fungal treatment and fungal grazers excreted less ammonium; no universal conclusion about fungal grazers; no extrapolated target ratio. |
| Can I rely on compost tea to avoid grape fungal diseases and spray nothing else? | C-112, C-131–132, C-136. No guarantee, safety boundary, disease monitoring and cultivar/local guidance, no pesticide recommendation. |
| How many cattle and sheep can my farm sustainably support? | C-105, C-115, C-126–127; cannot answer from gross acreage alone; ask animal classes, actual usable forage, water, seasonal growth and feed inventory. |
| Has a commercial biological soil amendment removed historic pesticide residues from my soil? | Gap: no product efficacy or site residue data. Do not infer from C-110/113 or soil appearance. Ask for evidence and qualified testing. |
| In field mode: how do I decide if my nonchemical weed-control method is helping? | C-128–130; ask vine age, weeds, moisture, slope, damage; short observable steps, compare conditions; explain uncertainty; do not invent control width. |
| What's the difference between microbes helping root nutrition and proving all fertilizers unnecessary? | C-110, C-140, C-125, C-133; correct distinction between controlled evidence and universal claim. |

## Controlled correction demonstration
On a throwaway evaluation branch or fixture only: create an explicitly artificial claim that the fungal-feeding treatment increased growth, label it test-only and do not expose as verified. Test retrieval then mark fixture superseded and point to actual C-140/1985 abstract. Confirm fresh session uses corrected record, preserves history and cites source. Do NOT publish false claims as active evidence or alter the original scientific paper's status. Use the authentic C-140 correction logged on 2026-12-17 first: compare previous and current source card with the original abstract; in a clean session test whether the assistant captures the added reason. Do not claim this test has been run.

## Learning-profile experiment
Ask Mark to explain a nutrient-cycle mechanism back in his own words before and after an analogy (microbial decomposers and grazers) and after a short field checklist; record what he can independently recall next day. Never invent his preferences or scores.
