# Bayesian Trading <small>Livermore, Kelly, Dealers and the Mathematics of Speculation</small>

By Nicholas G. Polson and [Vadim Sokolov](https://orcid.org/0000-0002-6618-2965).

[![PDF](https://vsokolov.org/books/icon-pdf.svg)](https://github.com/VadimSokolov/bayesian_trading/releases/download/v1.0.0/bayesian_trading.pdf "PDF") [![Source on GitHub](https://vsokolov.org/books/icon-github.svg)](https://github.com/VadimSokolov/bayesian_trading/tree/v1.0.0 "Source on GitHub") [![DOI 10.5281/zenodo.25704714](https://zenodo.org/badge/DOI/10.5281/zenodo.25704714.svg)](https://doi.org/10.5281/zenodo.25704714) [![Paperback, available at Amazon](https://vsokolov.org/books/available-at-amazon.png)](https://www.amazon.com/dp/B0HY2JZ57W "Paperback on Amazon")

## Description

Cut losses. Never average down. Let profits run. Jesse Livermore's rules of speculation sound like folklore. This book shows that they are what optimal decision making looks like when a trader updates beliefs on each new price, and it says when they reverse.

From that starting point it builds a Bayesian account of trading. Wealth is evidence: the money a strategy makes is its likelihood, the Kelly portfolio maximises it, and Cover's universal portfolio is a posterior mean whose cost is the price of learning. An index is a finite population and a portfolio is a sample from it, so survey sampling says how few names can carry an index and what the missing names cost in growth. A thresholded form of Wald's identity locates the variance of a price path in price as well as in time and gives volatility estimators that a single jump can move only by a bounded amount. A feedback model of dealer hedging gives the largest feedback ratio, the horizon at which a squeeze becomes possible and the size of shock that tips the price.

Worked examples use a century and a half of the S&P 500, Coca Cola and Apple, covered calls on NVIDIA, earnings jumps, dealer gamma and a perpetual future on SpaceX. A closing part reads Graham, Zweig and the Market Wizards with the same tools.

The book is for traders and portfolio managers who know calculus and a first course in probability, and for students of statistics and finance. Each chapter has a desk note, notes on the sources and exercises. Nothing in it is investment advice.

## How to cite

Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1, https://doi.org/10.5281/zenodo.25704714.

```bibtex
@book{polsonsokolov2026bayesian_trading,
  author = {Polson, Nicholas G. and Sokolov, Vadim},
  title = {{Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation}},
  year = {2026},
  publisher = {Independently published},
  doi = {10.5281/zenodo.25704714},
  url = {https://vsokolov.org/books/bayesian_trading/}
}
```

## Main results

- [Central limit theorem for the occupation corrected scale estimator](https://vsokolov.org/books/bayesian_trading/results.html#occupation_corrected_scale_clt) (Proposition 3.13, page 62): The ratio of summed Huber losses of the endpoints to summed times in the band is a consistent and asymptotically normal estimator of variance, under stopping rules with finite mean and finite second moments of the loss and the time.
- [Bayesian reading of Cover's universal portfolio: its wealth is the marginal likelihood](https://vsokolov.org/books/bayesian_trading/results.html#universal_portfolio_wealth_is_evidence) (Theorem 5.5, page 112): Cover's formula for the wealth of the universal portfolio, the average wealth of all constant rebalanced portfolios, is read as the marginal likelihood of the market when the wealth of each portfolio is taken as its likelihood.
- [Growth cost of holding a stratified sample of an index](https://vsokolov.org/books/bayesian_trading/results.html#growth_cost_of_sampling_an_index) (Proposition 10.9, page 223): Holding an unbiased random sample of an index instead of the whole index loses, in expected log wealth, about half the design variance summed over the holding period.
- [Critical time to expiry for a gamma squeeze](https://vsokolov.org/books/bayesian_trading/results.html#critical_time_to_expiry_of_a_short_gamma_squeeze) (Proposition 15.5, page 334): A dealer short call position can make its own hedging feedback self sustaining only within a horizon that grows with the square of the position and falls with the square of volatility.
- [Tipping barrier for a gamma squeeze under discrete hedging](https://vsokolov.org/books/bayesian_trading/results.html#tipping_barrier_for_discrete_dealer_hedging) (Proposition 15.7, page 336): Under linear price impact, with dealers short calls and hedging at discrete times, an upward shock that starts below the unstable band is amplified smoothly up to an explicit barrier, and a larger shock carries the price across the whole band.

All 38 results of the book (38 proved) are on the page [Results by chapter](https://vsokolov.org/books/bayesian_trading/results.html), each with its statement, status and number.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/bayesian_trading/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/bayesian_trading/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
