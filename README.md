# Counterexamples to 19 open conjectures in the Duhamel–Cazenave corpus

T. Cazenave's [*Lemmas and Conjectures in Spectral Graph Theory*](https://arxiv.org/abs/2611.03879) (arXiv:2611.03879, Nov 2026) comes with an archive of 305,755 machine-generated spectral graph theory conjectures. Its index file, `index_conjectures.csv`, gives each one a status.

This repo lists **19 conjectures marked `ouverte` (open) that are false**, each with an explicit witness graph. The 19 IDs reduce to **14 inequivalent inequalities on 6 witness graphs**. We found no previously published witness graph that refutes any of them; see [PRIOR_ART.md](PRIOR_ART.md).

- [RESULTS.md](RESULTS.md) has the full table: ID, statement, the corpus's prefix formula, witness, n, m, LHS, RHS and margin.
- [witnesses/](witnesses/) has each graph as graph6 and as a 0-indexed edge list.

## The counterexamples

Notation follows the corpus:
- λ₁, λ₂ are the two largest adjacency eigenvalues.
- μ₁ is the largest Laplacian eigenvalue.
- R is the Randić index, R = Σ over edges uv of 1/√(d_u d_v).
- rank(A) is the adjacency rank.
- rad and diam are the radius and diameter.
- temp(v) = d_v/(n − d_v).
- log is the natural log.

| Witness | Conjecture IDs | Statement(s) | Why it fails |
|---|---|---|---|
| K₂₀,₂₀,₂₀ (n=60) | 112893, 2588315, 2588340 | λ₁ ≤ R + rank(A)^k for k = 2, rad, diam | λ₁ = 40, R = 30, rank = 3, rad = diam = 2, so RHS = 39 < 40. It fails for every K_{k,k,k} with k > 18. |
| Cocktail party graph, n=120 | 1439249, 1439729, 1440062, 1446525, 1446865 | rad ≤ max X^(2/temp) for X = rank(A), R or deg, over vertices or edges | rad = 2, but each d = 118 and temp = 59, so the RHS is about 1.15–1.18 (it tends to 1 as n grows). |
| K₉₈ plus 2 pendant vertices (n=100) | 2595011, 2579773 | λ₁ ≤ 2R − √rad, and λ₁ ≤ 2(R − log rad) | λ₁ = 97.00021 against RHS = 96.96939 and 96.99731. The first bound holds with equality on every complete graph (λ₁ = n − 1 = 2R − 1). |
| A 10-vertex graph (graph6 `I?ouPzMLo`) | 720695, 732667, 736731, 738071 | λ₂ ≤ rank(A)^(R/8), written four ways | λ₂ = 3, rank = 6, R = 4.8984, so RHS = 2.99544. Every graph on ≤ 9 vertices satisfies this, so 10 vertices is the smallest possible counterexample. |
| Rook graph K₂ × K₁₂ (n=24) | 2634943, 1053551, 2637100, 2652766 | λ₂ ≤ λ₁√(log diam), λ₂ ≤ R√(log diam), and λ₂ ≤ μ₁·log diam | λ₂ = 10, λ₁ = R = 12, μ₁ = 14 and diam = 2. So 12√(ln 2) = 9.9907 and 14 ln 2 = 9.7041, both below 10. |
| Rook graph K₂ × K₁₁ (n=22) | 2631650 | λ₂ ≤ diam^√(R − 1) | λ₂ = 9, R = 11, so 2^√10 = 8.9524 < 9. |

## How these were checked

A conjecture LHS ≤ RHS counts as refuted when both sides are finite and LHS − RHS > 10⁻⁶. This is the corpus's own rule, from `evalnum.py` in the authors' archive. Every row was confirmed three ways:
1. A batched numpy evaluator, validated against the authors' results on all connected graphs up to 8 vertices. It reproduced 3,000/3,000 sampled refutations and gave 0 false positives on 3,000 open conjectures.
2. An independent evaluator that handles one graph at a time with plain BFS and loops.
3. **The authors' own code** (`lang.py`, `graphs.py`, `evalnum.py` from their archive), run unmodified on each witness graph. It gives the same LHS, RHS and margin for every row, and every atom matches. On every witness, the threshold-dependent rank sits far from the 10⁻⁸ cutoff.

The witnesses came from structured graph families the corpus databases don't contain (Turán graphs, cocktail party graphs, rook graphs, cliques with pendant vertices), and from an exhaustive run over all 11,716,571 connected graphs on 10 vertices.

## Prior art and caveats

Our search refuted 65 open conjectures in total. **46 of them are not new.** Witness graphs already published in public repos refute them too, even where those repos didn't list the IDs. The repos are deepujain/randic-matching-conjecture, idirectships/solved-conjectures, AmirMakir/broken-conjectures, Sulayman22S/gap-is-one, and the-omega-institute/trureturing #25720. Only the remaining 19 are listed here. Further caveats:
- **The rook family is already known.** K₂ × K₇ was used in trureturing #25720 against a different log-type bound (#118968). The application to the IDs above appears to be new.
- **"Not found" is not "not known".** Google Scholar was not checked (it blocks automated queries), and several groups are actively mining this corpus.
- **These are machine-generated statements, not human-posed conjectures.** Each refutation is a small result.

Details: [PRIOR_ART.md](PRIOR_ART.md).

## Checking a witness yourself

Each `witnesses/*.g6` file holds one graph in [graph6](https://users.cecs.anu.edu.au/~bdm/data/formats.txt) format. It can be read by networkx (`nx.from_graph6_bytes`), SageMath and nauty. The matching `.edges.txt` lists the same graph's edges, one per line, 0-indexed. Computing the eigenvalues, Randić index, rank and radius/diameter of these graphs with any standard library reproduces the LHS and RHS in [RESULTS.md](RESULTS.md).
