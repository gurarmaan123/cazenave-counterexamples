# Prior-art check (30 Nov 2026)

## Where I searched
- **arXiv API:** `all:TxGraffiti` (12 papers) and `Cazenave AND conjectures` (3 papers).
- **Web search:** "<conjecture> counterexample" and "<conjecture> disproved" for each claim.
- **Semantic Scholar** for papers citing the sources:
  - arXiv:2611.03879 has 0 citations.
  - arXiv:2507.17780 could not be checked (HTTP 429, rate-limited). Its citing papers were found through the arXiv TxGraffiti search instead.
- **Google Scholar:** NOT checked. It blocks automated queries.
- **GitHub, four public repos:** idirectships/solved-conjectures, AmirMakir/broken-conjectures, deepujain/randic-matching-conjecture and Sulayman22S/gap-is-one. I also read trureturing issues #25720, #26398 and #29416, and the rddtz/math-llm-bullshit page.

## Claims checked
- **TxGraffiti Conj. 4 (mu* <= H): NOT NEW.**
  - Bıyıkoğlu, MATCH 96(3) 2026, refuted it first.
  - Gupta, arXiv:2606.15761 (Jun 2026), names F4 as a smallest counterexample, which is exactly our finding.
  - Lean disproofs are open as PRs: google-deepmind/formal-conjectures #4278 and kyleglsn22-spec/open-problems-lab #52.
- **TxGraffiti Conj. 1 (alpha >= (a+R)/Delta) failing at K2: NOT NEW.** arXiv:2606.29553 proves the conjecture apart from the single edge.
- **TxGraffiti alpha-Z conjecture (zero forcing): already FALSE.** arXiv:2607.23664 gives counterexamples on 24 vertices (subcubic) and 36 vertices (cubic). Our searches (cubic n<=22, subcubic n<=16) correctly found nothing.
- **Cazenave corpus: 65 refuted IDs.**
  - **7 are refuted by ID elsewhere:**
    - #1128 and #6055: deepujain.
    - #1053896 and #2637105: idirectships.
    - #753029: broken-conjectures.
    - #861166 and #1053490: broken-conjectures and gap-is-one.
  - **46 in total are refuted by previously published witness graphs.** I rebuilt those graphs and evaluated our statements on them with `prior_check.py`.
    - deepujain coronas/windmills: 35 IDs.
    - idirectships W(7,2): 5 IDs.
    - broken-conjectures graphs: 3 IDs.
    - K7xK2 from trureturing #25720: 3 more IDs.
  - **19 are NOT refuted by any published witness found:**
    - Turan(60,3) = K_{20,20,20}: 112893, 2588315, 2588340 (lambda1 <= R + rank^2 / ^rad / ^diam).
    - Cocktail party n=120: 1439249, 1439729, 1440062, 1446525, 1446865 (rad <= max X^(2/temp)).
    - K98 + 2 pendants: 2579773, 2595011 (lambda1 <= 2(R - log rad), lambda1 <= 2R - sqrt(rad)).
    - Rook K2xK_m, m = 10-12: 1053551, 2631650, 2634943, 2637100, 2652766.
      - CAVEAT: this rook family is itself known. Trureturing issue #25720 used K7xK2 against a different lambda2 log bound (#118968).
    - 10-vertex graph I?ouPzMLo: 720695, 732667, 736731, 738071 (one inequality, lambda2 <= rank^(R/8)).
    - These 19 IDs are 14 inequivalent inequalities on 6 witness graphs. Equivalent rewordings: the four rank^(R/8) forms; log(diam)*mu1 and log(diam^mu1); the two edge-max cocktail-party forms.
  - **Caveats on the 19:**
    - Absence of evidence only. Google Scholar is unchecked, and one citation list was rate-limited.
    - Many independent groups are mining this corpus right now, and other repos may exist.
    - All 19 are machine-generated corpus entries, not human-posed conjectures.
