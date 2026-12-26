# Bayesian Clinical Trials

By Nicholas G. Polson and [Vadim Sokolov](https://orcid.org/0000-0002-6618-2965).

[![PDF](https://vsokolov.org/books/icon-pdf.svg)](https://github.com/VadimSokolov/bayesian_clinical_trials/releases/download/v1.4.1/bayesian_clinical_trials.pdf "PDF") [![Online edition](https://vsokolov.org/books/icon-web.svg)](https://vsokolov.org/bayesian_clinical_trials/ "Online edition") [![Source on GitHub](https://vsokolov.org/books/icon-github.svg)](https://github.com/VadimSokolov/bayesian_clinical_trials/tree/v1.4.1 "Source on GitHub") [![DOI 10.5281/zenodo.25658693](https://zenodo.org/badge/DOI/10.5281/zenodo.25658693.svg)](https://doi.org/10.5281/zenodo.25658693) [![Paperback, available at Amazon](https://vsokolov.org/books/available-at-amazon.png)](https://www.amazon.com/dp/B0HXTXXCCB "Paperback on Amazon")

## Description

This book is for the people who run clinical trials: investigators, physicians, biostatisticians at sponsors and contract research organizations, data monitoring committee members, and regulatory reviewers. It assumes an introductory statistics course and nothing more.

The book starts from the traditional trial, with a fixed sample size, equal randomization, alpha spending for interim looks, and a p value and confidence interval in the study report. It then shows the Bayesian version of the same decision on the same numbers, and says plainly where the traditional design is the better choice. Each chapter after the first names the statute, regulation or guidance that governs its topic, with its status and date.

Our main claim is that a Bayesian adaptive design can reach the regulatory standard of evidence sooner without lowering the bar. With a flat prior and a normally distributed estimate of known variance, declaring benefit at a single final analysis when the posterior probability of benefit exceeds 97.5 percent is the same decision as a one sided z test at 2.5 percent. When the data are examined more than once, we calibrate the threshold over all planned looks to keep the type I error at the planned level. The saving comes from frequent monitoring, from analyzing several arms together, from prior information where the regulator accepts less strict control of the type I error, and from stopping when more data are not worth their cost, and we measure each one with calibrated rules and simulated operating characteristics.

We test this on real trials. In our reconstruction of the semaglutide trial SELECT, simulated at a true hazard ratio of 0.80, a calibrated Bayesian rule stops at a median of 486 events over all simulated trials (464 among those that declare efficacy), against 817 for SELECT's planned design (one interim analysis with Lan-DeMets spending, then the final), with power of 95 percent against 97 percent; an anytime valid evidence rule is slower and less powerful than the Bayesian rule. The reconstruction is ours, not the sponsor's. We also estimate what the longer trial costs the sponsor and the patients: the money spent on the trial, the sales lost while the cardiovascular label waits inside a fixed patent life, and the health lost inside and outside the trial. Each estimate is a modeled counterfactual with its assumptions stated. A scheduled design can win when the effect is modest, as the dulaglutide trial REWIND shows.

The opening chapters say why a sponsor would run a Bayesian trial, then cover hypothesis testing, randomization, covariate adjustment, the regulatory framework, and the life of a drug from first in human to postmarketing, with recruitment and the value of speed told through the 1995 Larry King appeal for prostate cancer families. The Bayesian basics are worked on trial data: the beta binomial on an early trial of four duodenal ulcer operations and on the BNT162b2 vaccine success rule, the gamma Poisson for event rates, and normal normal shrinkage, followed by a chapter on hierarchical models and how much related groups should borrow from each other. Later chapters cover safety signals (rofecoxib, the gamma Poisson shrinker, toxicity stopping rules), time to event endpoints, noninferiority, and what trials can borrow from online experimentation. A chapter on Bayes in landmark trials goes through I-SPY 2, REMAP-CAP, the heparin multiplatform trial, BNT162b2, REBYOTA, GBM AGILE, DINAMO, DAWN and SNAP, giving for each the design, the decision rule, what happened and, where the sources report it, what regulators accepted. The book also reanalyzes GUSTO, EOLIA, ANDROMEDA-SHOCK and RECOVERY, and describes trials running now, among them SURMOUNT-MMO and OCEAN(a)-Outcomes. A companion book, Bayesian Personalized Medicine, turns from the trial to the patient.

The worked calculations and figures come from the companion R package bayestrials (https://github.com/VadimSokolov/bayestrials), an interactive lab at https://vsokolov.org/bayesian_trials_lab/labs.html lets readers run the trials themselves, and an online encyclopedia at https://vsokolov.org/bayesian_trials_lab/encyclopedia/ links the methods, trials and documents to the sections of the book that treat them.

## How to cite

Polson and Sokolov (2026), *Bayesian Clinical Trials*, edition 1, https://doi.org/10.5281/zenodo.25658693.

```bibtex
@book{polsonsokolov2026bayesian_clinical_trials,
  author = {Polson, Nicholas G. and Sokolov, Vadim},
  title = {{Bayesian Clinical Trials}},
  year = {2026},
  publisher = {Independently published},
  doi = {10.5281/zenodo.25658693},
  url = {https://vsokolov.org/books/bayesian_clinical_trials/}
}
```

## Main results

- [The evidence required on the three deviation scales](https://vsokolov.org/books/bayesian_clinical_trials/results.html#evidence_tolls_three_scales) (Section 12.9.1, page 261): A fixed level test, a Bayes rule and an anytime valid rule act at three different sizes of the squared standardized score; for the normal mixture the anytime valid bar exceeds the Bayes bar at posterior odds of one by a surcharge that is about 2 log(1/alpha) at large information.
- [The surcharge for validity at every stopping time is about 70 percent of the fixed trial requirement, as a comparison of boundary terms](https://vsokolov.org/books/bayesian_clinical_trials/results.html#surcharge_seventy_percent) (Section 12.9.3, page 263): For the normal mixture e value rule, against the uncalibrated Bayes factor bar (posterior odds of one), the large information surcharge 7.38 is about 70 percent of the fixed trial standardized requirement 10.51; this compares boundary terms and is not an exact sample size identity.
- [Moderate deviation sample size equation](https://vsokolov.org/books/bayesian_clinical_trials/results.html#moderate_deviation_sample_size) (Section 10.3.1, page 214): A Bayes rule whose bar on the squared score grows like the logarithm of the sample size has an implicit large sample equation for its size, the textbook formula with the critical value replaced by the square root of the sum of log n and a constant.
- [Calibration of a posterior probability rule by the null maximum](https://vsokolov.org/books/bayesian_clinical_trials/results.html#null_maximum_calibration) (Section 15.4, page 312): The smallest threshold that holds a monitored posterior probability rule to level alpha is the (1 minus alpha) quantile of the largest posterior probability reached over the looks under the null, estimated from null simulations, so one simulation serves every threshold when the schedule and any binding futility rule do not depend on the threshold.
- [Exact backward induction for binary endpoints on a cubic lattice](https://vsokolov.org/books/bayesian_clinical_trials/results.html#backward_induction_states) (Section 16.6.2, page 344): For a two arm binary trial the Bayes optimal stopping rule depends only on the success counts and the stage, so backward induction is exact on a lattice of order T cubed states.
- [SELECT reconstruction, median events at decision with conditioning](https://vsokolov.org/books/bayesian_clinical_trials/results.html#select_reconstruction_medians) (Section 22.1.1, page 469): In our reconstruction of SELECT at hazard ratio 0.80, a calibrated Bayesian rule stops at a median of 464 events among trials that declare efficacy and 486 over all trials, against 817 for SELECT's planned design (one interim analysis with Lan-DeMets spending, then the final); the two e-value rules are slower and less powerful than the Bayesian rule, and a four look O'Brien-Fleming design is slower and more powerful than it. Status: computed.
- [Reproduction of the BNT162b2 beta binomial analysis](https://vsokolov.org/books/bayesian_clinical_trials/results.html#bnt162b2_beta_binomial_reproduction) (Section 6.6, page 122): The statistical analysis plan's beta binomial model with a Beta(0.700102, 1) prior, applied to 8 versus 162 cases, gives a posterior probability that vaccine efficacy exceeds 30 percent of 1 minus 2e-28 and a posterior median of 94.9 percent, with a credible interval that matches the published one within a tenth of a point. Status: computed.

All 12 results of the book (5 proved, 7 computed) are on the page [Results by chapter](https://vsokolov.org/books/bayesian_clinical_trials/results.html), each with its statement, status and number.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/bayesian_clinical_trials/tree/main)). The numbers and pages are those of the PDF, [version 1.4.1](https://github.com/VadimSokolov/bayesian_clinical_trials/releases/tag/v1.4.1).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
