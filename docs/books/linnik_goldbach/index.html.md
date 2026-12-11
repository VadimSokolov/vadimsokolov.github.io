# Linnik and Goldbach <small>Zeros, Powers of Two and the Thorin Programme</small>

By Nicholas G. Polson and [Vadim Sokolov](https://orcid.org/0000-0002-6618-2965).

[![PDF](https://vsokolov.org/books/icon-pdf.svg)](https://github.com/VadimSokolov/linnik_goldbach/releases/download/v1.0.0/linnik_goldbach.pdf "PDF") [![Source on GitHub](https://vsokolov.org/books/icon-github.svg)](https://github.com/VadimSokolov/linnik_goldbach/tree/v1.0.0 "Source on GitHub") [![DOI 10.5281/zenodo.25070599](https://zenodo.org/badge/DOI/10.5281/zenodo.25070599.svg)](https://doi.org/10.5281/zenodo.25070599)

## Description

This book studies the work of Yuri Linnik on additive prime number theory and on the arithmetic of probability laws, and asks how far statements about the zeros of L functions can carry the binary Goldbach problem. It covers Linnik's theorem on Goldbach numbers with a bounded number of powers of two, the least prime in an arithmetic progression and Linnik's constant, the dispersion method, the elementary solution of Waring's problem, the density method for three primes and the decomposition theory of probability laws, and it reads each of them through the Thorin programme, in which the Riemann hypothesis becomes the positivity of a measure attached to a generalised gamma convolution. The last part asks what would follow for the Linnik Goldbach problem from the proof of GRH for Dirichlet L functions announced in 2026, taken as a hypothesis, and proposes a non concentration conjecture that would reduce the number of powers of two. Every number the book quotes is checked by computation, and the code is in the repository.

The new results include an exact computation of the lacunary exponent behind the records for the powers of two, as a large deviation rate given by a pressure, which reproduces the constants of Pintz and Ruzsa and of Johnston and Trudgian and shows them optimal for their sets under a numerically checked hypothesis; one sided criteria in which a bound on averaged Goldbach counts, for sums of two or of k primes, is equivalent to the Riemann hypothesis; the generalised Riemann hypothesis for Dedekind zeta functions written as a support condition on Thorin measures; an unconditional bound on the negative part of the reciprocal law of the xi function; and, conditional on a zero free half plane for Dirichlet L functions and on a 2025 zero density estimate of Chen, Gupta and Li, the exponent seven thirds for the least prime in an arithmetic progression. The proof of the generalised Riemann hypothesis announced in November 2026 is treated throughout as a hypothesis, and the book explains why statements about zeros alone are not expected to prove binary Goldbach.

## How to cite

Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1, https://doi.org/10.5281/zenodo.25070599.

```bibtex
@book{polsonsokolov2026linnik_goldbach,
  author = {Polson, Nicholas G. and Sokolov, Vadim},
  title = {{Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme}},
  year = {2026},
  publisher = {Independently published},
  doi = {10.5281/zenodo.25070599},
  url = {https://vsokolov.org/books/linnik_goldbach/}
}
```

## Main results

- [Exact large deviation exponent of the complex lacunary sum over powers of two](https://vsokolov.org/books/linnik_goldbach/results.html#exact_lacunary_exponent) (Theorem 3.9, page 26): The measure of the set where the sum of e(2^k alpha) is large decays at an exact exponential rate given by a Legendre transform of the pressure; granted a hypothesis on the minimiser that the book checks numerically, the computed rates show that the constants of Pintz and Ruzsa and of Johnston and Trudgian cannot be improved for that set. Large deviation principles for the real lacunary sums are due to Aistleitner, Gantert, Kabluchko, Prochno and Ramanan (2023) and Fruhwirth, Juhos and Prochno (2022); the result here concerns the complex sum, the modulus of which defines the sets of the records. Status: conditional on the location of the minimiser in the interior of the domain of the rate function, checked numerically.
- [Generalised gamma convolutions with large Thorin mass have indecomposable components](https://vsokolov.org/books/linnik_goldbach/results.html#ggc_outside_i0) (Theorem 7.7, page 60): A generalised gamma convolution whose Thorin measure has mass above one, mass one with finite first moment, or an atom of mass at least one has an indecomposable component, so it lies outside the class of laws with no indecomposable components; this applies to the reciprocal law of the Riemann xi function under RH.
- [The reciprocal law is a probability law up to a negative mass of exp(-9e12)](https://vsokolov.org/books/linnik_goldbach/results.html#reciprocal_law_near_positivity) (Theorem 9.2, page 104): Unconditionally the reciprocal law of xi is a signed measure of total mass one whose negative part is below exp(minus 9 times 10 to the 12), using the verification of RH up to height 3 times 10 to the 12.
- [GRH for a number field equals a Thorin measure supported on [1, infinity)](https://vsokolov.org/books/linnik_goldbach/results.html#grh_in_thorin_coordinates) (Theorem 10.3, page 111): The Riemann hypothesis for a Dedekind zeta function is equivalent to its shifted reciprocal being a generalised gamma convolution whose Thorin measure lives on the half line from 1.
- [Linnik's exponent at most 7/3 under a zero free half plane and the Chen, Gupta and Li density estimate](https://vsokolov.org/books/linnik_goldbach/results.html#linnik_exponent_seven_thirds_half_plane) (Proposition 11.2, page 128): If some fixed zero free half plane holds for all Dirichlet L functions and the 2025 zero density estimate of Chen, Gupta and Li is true, then the least prime in a progression modulo q is at most q to the power 7/3 plus epsilon for large q. Status: conditional on a zero free half plane Re s > theta, for a fixed theta < 1, for all Dirichlet L functions; the zero density estimate of Theorem 1.2 of the 2025 preprint of Chen, Gupta and Li (not yet refereed), N(\sigma,T,q)\le C_\varepsilon(qT)^{\varepsilon}\big(q^{7(1-\sigma)/3}T^{2(1-\sigma)}+(qT)^{30(1-\sigma)/13}\big) uniformly in q, T\ge2 and 1/2<\sigma<1.
- [One sided smoothed Goldbach criterion for RH](https://vsokolov.org/books/linnik_goldbach/results.html#one_sided_smoothed_goldbach_criterion) (Theorem 12.11, page 148): The exponentially smoothed Goldbach count is an exact square, and a one sided lower bound on it is equivalent to the Riemann hypothesis.
- [A new proof of Granville's equivalence for two primes, and its extension to sums of k primes](https://vsokolov.org/books/linnik_goldbach/results.html#k_prime_count_equivalent_to_rh) (Theorem 14.4, page 166): For every number k of primes at least two, the averaged count of sums of k primes has error of size x to the k minus 1/2 plus epsilon, or satisfies either one sided bound of that size, exactly when RH holds; for two primes the two sided form is Granville's equivalence, and the proof through Landau's theorem applied to Linnik's exponential sum on the real axis is new.

All 105 results of the book (71 proved, 4 computed, 26 conditional, 4 open) are on the page [Results by chapter](https://vsokolov.org/books/linnik_goldbach/results.html), each with its statement, status and number.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/linnik_goldbach/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/linnik_goldbach/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
