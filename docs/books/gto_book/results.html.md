# Results by chapter <small>GTO: The Mathematics of Optimal Poker</small>

The results of [GTO: The Mathematics of Optimal Poker: Von Neumann, Bellman, Bayes and the Machines](https://vsokolov.org/books/gto_book/) that are new in the book, that come from the authors' own papers, or that correct one of those papers, as the book states them: 4 entries (4 computed). Results of other authors that the book presents are credited in the [chapter summaries](https://github.com/VadimSokolov/gto_book/tree/main/summaries).

Status: proved; computed (established by a computation that the book reports and the entry names, such as an exact census or a fit to one, and not proved for every case); conditional (proved assuming the named statements, which the book does not prove); open (stated as an open question); counterexample (a proved counterexample); withdrawn (found wrong after release; the entry says what was wrong and which version corrects it).

## Chapter 15. Push or Fold: A Solved Endgame

<a id="pushfold_equilibrium_fictitious_play"></a>

### Heads up push or fold equilibrium by fictitious play

Table 15.1, page 103 of Polson and Sokolov (2026), *GTO: The Mathematics of Optimal Poker: Von Neumann, Bellman, Bayes and the Machines*, edition 1. New in this book.

Status: computed.

Statement. In the heads up push or fold game (small blind half a big blind, big blind one big blind, no antes, the small blind either moves all in or folds and the big blind calls or folds), hand class equities were estimated by simulating 700 random boards for each pair of the 169 hand classes, and an approximate equilibrium was computed by fictitious play with 3000 iterations, in which card removal is respected within each pair of classes but each opposing class is weighted by its full number of combinations, ignoring the blockers in the player's own hand. The fraction of hands the small blind shoves and the big blind calls, in percent, is as follows. At an effective stack of 3 big blinds: 77.7 and 91.9. At 5: 71.3 and 62.2. At 8: 61.9 and 44.4. At 10: 58.4 and 37.4. At 12: 51.8 and 32.6. At 15: 45.7 and 27.5. At 20: 40.6 and 21.1. At 25: 36.3 and 16.7.

Source: [`chapters/ch12.tex`](https://github.com/VadimSokolov/gto_book/blob/v1.0.0/chapters/ch12.tex), label `tab:pushsummary`.

## Chapter 22. Build Your Own River Solver

<a id="river_solver_three_sizes_vs_indifference"></a>

### River solver solution with three bet sizes against the bluff share formula

Table 22.2, page 145 of Polson and Sokolov (2026), *GTO: The Mathematics of Optimal Poker: Von Neumann, Bellman, Bayes and the Machines*, edition 1. New in this book.

Status: computed.

Statement. The authors solved one river spot by CFR+ (regret matching with regrets floored at zero), to an exploitability of one ten thousandth of the pot: board K$\heartsuit$ 8$\spadesuit$ 3$\clubsuit$ 4$\spadesuit$ Q$\diamondsuit$, a bettor range of 91 combinations and a caller range of 92, no raising, the bettor choosing among check, a bet of 0.33 of the pot, a pot sized bet and a bet of twice the pot, and the caller choosing between calling and folding. A betting hand is counted as a bluff if it loses to more than half of the range that calls. With bet size $b$ in units of the pot, the solution is compared with the bluff share $b/(1+2b)$ and the caller's fold rate $b/(1+b)$. For the bet of 0.33 of the pot (used by $4.1\%$ of the range), bluffs are $20.0\%$ of bets against $19.9\%$ in theory, and the caller folds $31.0\%$ against $24.8\%$. For the pot sized bet (used by $11.3\%$ of the range), bluffs are $30.5\%$ against $33.3\%$ and the caller folds $56.3\%$ against $50.0\%$. For the bet of twice the pot (used by $53.9\%$ of the range), bluffs are $35.0\%$ against $40.0\%$ and the caller folds $69.9\%$ against $66.7\%$. The bluff share rises with the bet size, with near exact agreement for the small bet, while the solver bluffs somewhat less than the formula for the larger bets and the caller folds somewhat more at every size. The chapter attributes the gaps to the traps in the caller's range and to card removal, and says the table alone does not separate the two effects.

Source: [`chapters/ch38.tex`](https://github.com/VadimSokolov/gto_book/blob/v1.0.0/chapters/ch38.tex), label `tab:riversum`.

## Chapter 34. Reading the Numbers: Statistics on Opponents

<a id="hud_sample_size_table"></a>

### Hands needed to estimate opponent statistics

Table 34.2, page 213 of Polson and Sokolov (2026), *GTO: The Mathematics of Optimal Poker: Von Neumann, Bellman, Bayes and the Machines*, edition 1. New in this book.

Status: computed.

Statement. If the true frequency of a statistic is $p$ and it has been observed over $m$ opportunities, the standard error of the observed frequency is $\sqrt{p(1-p)/m}$. Using this formula with a reference value for each statistic and rough estimates of how often each situation arises, the book tabulates the opportunities and hands needed for a statistic to be known to within about ten points (95 percent). VPIP and PFR arise once per hand and need 75 opportunities, so 75 hands. Three bet arises once per 5 hands and needs 30 opportunities, so 150 hands. Fold to three bet arises once per 40 hands and needs 95 opportunities, so 3{,}800 hands. Flop continuation bet arises once per 12 hands and needs 90 opportunities, so 1{,}100 hands. Fold to continuation bet arises once per 15 hands and needs 95 opportunities, so 1{,}400 hands. Turn continuation bet arises once per 30 hands and needs 95 opportunities, so 2{,}900 hands. River bet when checked to arises once per 60 hands and needs 90 opportunities, so 5{,}400 hands. River bluff frequency arises once per 300 hands and needs 80 opportunities, so 24{,}000 hands. The hands needed are the product of the two columns, rounded.

Source: [`chapters/ch49.tex`](https://github.com/VadimSokolov/gto_book/blob/v1.0.0/chapters/ch49.tex), label `tab:hudsample`.

## Chapter 35. Mixing in Practice

<a id="purify_cost_of_not_mixing"></a>

### Cost of departures from equilibrium mixing in the river game

Table 35.1, page 217 of Polson and Sokolov (2026), *GTO: The Mathematics of Optimal Poker: Von Neumann, Bellman, Bayes and the Machines*, edition 1. New in this book.

Status: computed.

Statement. In the river spot solved earlier in the book, one player's equilibrium strategy was replaced by a perturbed one, and the other player's gain was computed, in percent of the pot, both when he keeps his equilibrium strategy (unadjusted) and when he responds perfectly (best response). The pairs (unadjusted, best response) are as follows. The caller rounds every mix to a pure action: 0.0 and 2.8. The bettor rounds every mix to a pure action: 0.0 and 3.4. The caller calls 30 percent more often, mixed hands only: 0.0 and 1.5. The caller calls 30 percent less often, pure calls included: 3.0 and 8.9. The bettor never bluffs: 0.6 and 19.3.

Source: [`chapters/ch44.tex`](https://github.com/VadimSokolov/gto_book/blob/v1.0.0/chapters/ch44.tex), label `tab:purify`.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/gto_book/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/gto_book/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
