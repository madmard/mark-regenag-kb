# Retrieval-index smoke test (nonblind, 2026-12-17)

Method: exact case-insensitive phrase search across source, claim and topic Markdown on the pre-revision snapshot and the proposed revised snapshot. Checked that matching index line points to existing claims/source cards.

| Phrase | Before matching files | After matching files | Routed to |
|---|---|---|---|
| worms that eat fungi | 0 | 1 | C-110, C-140; sources/ingham-research-1985.md |
| sales goal | 0 | 1 | C-106, C-120, C-138; conflicts/three-experts-decision-guide.md |
| weed killer | 0 | 1 | C-111, C-128–130, C-136; sources/mo-grape-guide.md; profile/my-land.md |
| hog bedding on lettuce | 0 | 1 | C-117, C-131–132, C-135; sources/az-compost-tea.md; sources/mu-organic-garden.md |

This is a deliberately nonblind regression check using Claude's four known failure phrases, not independent paraphrase or AI answer evaluation. It demonstrates a cheap indexing fix, not generalizable semantic retrieval. The new index directly contains these phrases; use novel holdout questions in fresh sessions. No blind test has been run.
