# 19 open Duhamel–Cazenave conjectures refuted

These are statements marked `ouverte` (open) in `index_conjectures.csv` (archive of T. Cazenave, *Lemmas and Conjectures in Spectral Graph Theory*, arXiv:2611.03879), with no counterexample from any published witness graph found in the prior-art check (see PRIOR_ART.md).

Notation, as in the corpus:
- λ1 and λ2 are the largest and second-largest adjacency eigenvalues; μ1 and μ2 are the same for the Laplacian.
- R is the Randić index.
- rank(A) is the adjacency rank, with numerical tolerance 1e-8.
- rad and diam are the radius and diameter.
- temp(v) = deg(v)/(n − deg(v)).
- log is the natural logarithm.

A statement LHS ≤ RHS counts as refuted when both sides are finite and LHS − RHS > 1e-6, which is the corpus's own rule.
Every row was confirmed three ways:
1. a batched numpy evaluator;
2. an independent one-graph-at-a-time evaluator;
3. Cazenave's own `evalnum.py` and `graphs.py`, run unmodified.

The 19 rows are 14 inequivalent inequalities on 6 witness graphs. The equivalent groups are: 720695, 732667, 736731 and 738071 (all λ2 ≤ rank(A)^(R/8)); 2637100 and 2652766 (both λ2 ≤ μ1·log(diam)); 1446525 and 1446865 (the same maximum over both edge orientations). Witness graphs are in `witnesses/`, as graph6 plus 0-indexed edge lists.

| Corpus ID | Statement | Prefix formula (corpus) | Witness | n | m | LHS | RHS | LHS − RHS |
|---|---|---|---|---|---|---|---|---|
| 112893 | λ1 ≤ (Randić + (rank(A) ^ 2)) | `<= large eigen Adj + IndRand Adj ^ rank Adj 2` | [turan_K20_20_20](witnesses/turan_K20_20_20.edges.txt) | 60 | 1200 | 40 | 39 | 1 |
| 2588315 | λ1 ≤ (Randić + (rank(A) ^ rad)) | `<= large eigen Adj + IndRand Adj ^ rank Adj rad Adj` | [turan_K20_20_20](witnesses/turan_K20_20_20.edges.txt) | 60 | 1200 | 40 | 39 | 1 |
| 2588340 | λ1 ≤ (Randić + (rank(A) ^ diam)) | `<= large eigen Adj + IndRand Adj ^ rank Adj dia Adj` | [turan_K20_20_20](witnesses/turan_K20_20_20.edges.txt) | 60 | 1200 | 40 | 39 | 1 |
| 1439249 | rad ≤ max_v[(rank(A) ^ (2 / temp(v)))] | `<= rad Adj max-v Adj ^ rank Adj / 2 temp v` | [cocktail_party_120](witnesses/cocktail_party_120.edges.txt) | 120 | 7080 | 2 | 1.14888435 | 0.851116 |
| 1439729 | rad ≤ max_v[(Randić ^ (2 / temp(v)))] | `<= rad Adj max-v Adj ^ IndRand Adj / 2 temp v` | [cocktail_party_120](witnesses/cocktail_party_120.edges.txt) | 120 | 7080 | 2 | 1.14888435 | 0.851116 |
| 1440062 | rad ≤ max_v[(deg(v) ^ (2 / temp(v)))] | `<= rad Adj max-v Adj ^ degree v / 2 temp v` | [cocktail_party_120](witnesses/cocktail_party_120.edges.txt) | 120 | 7080 | 2 | 1.17552884 | 0.824471 |
| 1446525 | rad ≤ max_uv∈E[(deg(v) ^ (2 / temp(u)))] | `<= rad Adj max-v-u Adj ^ degree v / 2 temp u` | [cocktail_party_120](witnesses/cocktail_party_120.edges.txt) | 120 | 7080 | 2 | 1.17552884 | 0.824471 |
| 1446865 | rad ≤ max_uv∈E[(deg(u) ^ (2 / temp(v)))] | `<= rad Adj max-v-u Adj ^ degree u / 2 temp v` | [cocktail_party_120](witnesses/cocktail_party_120.edges.txt) | 120 | 7080 | 2 | 1.17552884 | 0.824471 |
| 2579773 | λ1 ≤ (2 * (Randić - log(rad))) | `<= large eigen Adj * 2 - IndRand Adj log rad Adj` | [K98_plus_2_pendants](witnesses/K98_plus_2_pendants.edges.txt) | 100 | 4755 | 97.00021041 | 96.9973067 | 0.00290371 |
| 2595011 | λ1 ≤ ((2 * Randić) - sqrt(rad)) | `<= large eigen Adj - * 2 IndRand Adj sqrt rad Adj` | [K98_plus_2_pendants](witnesses/K98_plus_2_pendants.edges.txt) | 100 | 4755 | 97.00021041 | 96.9693875 | 0.0308229 |
| 720695 | λ2 ≤ (sqrt(sqrt(sqrt(rank(A)))) ^ Randić) | `<= large-2 eigen Adj ^ sqrt sqrt sqrt rank Adj IndRand Adj` | [n10_graph](witnesses/n10_graph.edges.txt) | 10 | 21 | 3 | 2.995440619 | 0.00455938 |
| 732667 | λ2 ≤ sqrt((sqrt(sqrt(rank(A))) ^ Randić)) | `<= large-2 eigen Adj sqrt ^ sqrt sqrt rank Adj IndRand Adj` | [n10_graph](witnesses/n10_graph.edges.txt) | 10 | 21 | 3 | 2.995440619 | 0.00455938 |
| 736731 | λ2 ≤ sqrt(sqrt((sqrt(rank(A)) ^ Randić))) | `<= large-2 eigen Adj sqrt sqrt ^ sqrt rank Adj IndRand Adj` | [n10_graph](witnesses/n10_graph.edges.txt) | 10 | 21 | 3 | 2.995440619 | 0.00455938 |
| 738071 | λ2 ≤ sqrt(sqrt(sqrt((rank(A) ^ Randić)))) | `<= large-2 eigen Adj sqrt sqrt sqrt ^ rank Adj IndRand Adj` | [n10_graph](witnesses/n10_graph.edges.txt) | 10 | 21 | 3 | 2.995440619 | 0.00455938 |
| 1053551 | λ2 ≤ (Randić * sqrt(log(diam))) | `<= large-2 eigen Adj * IndRand Adj sqrt log dia Adj` | [rook_K2xK12](witnesses/rook_K2xK12.edges.txt) | 24 | 144 | 10 | 9.990655334 | 0.00934467 |
| 2631650 | λ2 ≤ (diam ^ sqrt((Randić - 1))) | `<= large-2 eigen Adj ^ dia Adj sqrt - IndRand Adj 1` | [rook_K2xK11](witnesses/rook_K2xK11.edges.txt) | 22 | 121 | 9 | 8.952419619 | 0.0475804 |
| 2634943 | λ2 ≤ (λ1 * sqrt(log(diam))) | `<= large-2 eigen Adj * large eigen Adj sqrt log dia Adj` | [rook_K2xK12](witnesses/rook_K2xK12.edges.txt) | 24 | 144 | 10 | 9.990655334 | 0.00934467 |
| 2637100 | λ2 ≤ (log(diam) * μ1) | `<= large-2 eigen Adj * log dia Adj large eigen laplac Adj` | [rook_K2xK12](witnesses/rook_K2xK12.edges.txt) | 24 | 144 | 10 | 9.704060528 | 0.295939 |
| 2652766 | λ2 ≤ log((diam ^ μ1)) | `<= large-2 eigen Adj log ^ dia Adj large eigen laplac Adj` | [rook_K2xK12](witnesses/rook_K2xK12.edges.txt) | 24 | 144 | 10 | 9.704060528 | 0.295939 |
