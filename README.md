# Swish Analytics Data Challenge

Three prediction problems from the Swish Analytics data challenge, one per sport. Each one asks the same thing in a different setting: using only what is known **before** the play, how well can we predict a rare or hard-to-call outcome, and can the probabilities be trusted?

Each folder has a Quarto source file (`.qmd`) and the rendered report (`.html`). Download the HTML and open it in a browser to read the full analysis with code and charts.

| Sport | Question | Data | Result |
|---|---|---|---|
| [Soccer](Soccer/) | Can "winning fouls" be measured as a player skill? | StatsBomb events, 2015/16 Premier League: 380 matches, about 1.3M events, 323,322 ball-gains (1.6% win a foul) | Touch-level model ROC-AUC about 0.78–0.80. Fouls Won Over Expected is repeatable (split-half r ≈ 0.59). Top: Zaha, Mahrez, Naismith. |
| [MLB](MLB/) | What pitch is coming next, using only pre-pitch information? | 2011 MLB pitch-by-pitch (PITCHf/x): about 712,000 labelled pitches, 2,467 games, 662 pitchers | Fastball-or-not 68% (vs 65% baseline). Exact pitch type right 39% of the time, in the top three 77%. |
| [NFL](NFL/) | How likely is a dropback to end in a sack, before the snap? | nflverse play-by-play 2021–2023: about 64,800 dropbacks, 6.4% sacks | Tested on the held-out 2023 season: ROC-AUC 0.61, PR-AUC 0.10 (vs 0.067 base rate). The riskiest 10% of plays are sacked about 13% of the time vs 4% for the safest. |

## How the three are built

- **No leakage.** Only fields available before the event are used. History features (a pitcher's season-to-date mix, a team's recent sack rate) are built so a row never sees its own outcome.
- **Honest validation.** Soccer holds out whole matches. MLB trains on the early season and tests on the latest 20% of dates. NFL trains on 2021–2022 and tests on 2023.
- **Simple baseline first.** Each model is compared with the obvious guess (no foul, always fastball, base sack rate) and with logistic regression before gradient-boosted trees.
- **Calibration.** Probabilities are checked against what actually happened, not just ranked.

Code is MIT-licensed. Data comes from StatsBomb open data, MLBAM/PITCHf/x and nflverse, under their own terms.
