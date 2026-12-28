# Results by chapter <small>Bayesian Trading</small>

The results of [Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation](https://vsokolov.org/books/bayesian_trading/) that are new in the book, that come from the authors' own papers, or that correct one of those papers, as the book states them: 38 entries (38 proved). Results of other authors that the book presents are credited in the [chapter summaries](https://github.com/VadimSokolov/bayesian_trading/tree/main/summaries).

Status: proved; conditional (proved assuming the named statements, which the book does not prove); open (stated as an open question); counterexample (a proved counterexample); withdrawn (found wrong after release; the entry says what was wrong and which version corrects it).

## Chapter 1. Livermore Meets Bellman

<a id="robustness_of_the_action"></a>

### Robustness of the optimal trade to a misspecified belief in total variation

Proposition 1.4, page 7 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. New in this book.

Status: proved.

Statement. Consider a one stage decision problem with rewards $r(a,s,s')$, received when action $a$ is taken in state $s$ and the next state is $s'$, bounded by $R$, so that $|r(a,s,s')| \le R$. Let $p$ be the true law of the next state and $q$ the belief of the decision maker, with $\|p-q\|_{\mathrm{TV}} \le \delta$ for each action, where the total variation distance is the largest difference in probability the two laws assign to any event. Let $Q^p(s,a)$ and $Q^q(s,a)$ be the expected rewards of action $a$ under $p$ and under $q$. Then $|Q^p(s,a)-Q^q(s,a)| \le 2R\delta$ for every action. Consequently, if the best action under $q$ beats every alternative under $q$ by more than $4R\delta$, it is also the best action under $p$.

Source: [`source/chapters/ch01.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch01.tex), label `prop:ch01:robust`.

<a id="losses_are_cut_profits_run"></a>

### Losses are cut and profits run in the Beta Bernoulli trading model

Proposition 1.6, page 9 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. New in this book.

Status: proved.

Statement. Let price moves be up or down, independent given an unknown up probability, and let a trader give that probability a $\mathrm{Beta}(\alpha,\beta)$ prior with $\alpha>\beta$, so that his predictive probability $q$ of an up move is the posterior mean. Let the myopic reward be $u(2q-1)$, with $u>0$ the value of one move, for a long position and zero for a neutral one. A trader who starts long is long after $j$ up moves and $k$ down moves if and only if $k<\alpha-\beta+j$. He therefore remains long after any run of up moves and exits the first time down moves outnumber up moves by $\alpha-\beta$ or more: after one loss when $\alpha-\beta\le 1$, and after $m$ straight losses when $\alpha-\beta=m$.

Source: [`source/chapters/ch01.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch01.tex), label `prop:ch01:cut`.

## Chapter 3. Martingales, Ruin and Where the Variance Lives

<a id="thresholded_wald_identities"></a>

### Thresholded Wald identities with the quadratic Huber potential

Theorem 3.8, page 59 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026a), Estimating sigma(x,t): a threshold decomposition of Wald's identity and the space time duality of the Wald clock, working paper.

Status: proved.

Statement. For $h>0$ let $H_h(x)=x^2$ if $|x|\le h$ and $H_h(x)=2h|x|-h^2$ if $|x|>h$, and let $R_h(x)=(|x|-h)_+^2$. Let $M$ be a continuous local martingale with $M_0=0$ and quadratic variation $\langle M\rangle$, and let $T$ be a stopping time with $\mathbb{E}\langle M\rangle_T<\infty$. Then $\mathbb{E}\{H_h(M_T)\}=\mathbb{E}\int_0^T \mathbf{1}(|M_s|<h)\,\mathrm{d}\langle M\rangle_s$ and $\mathbb{E}\{R_h(M_T)\}=\mathbb{E}\int_0^T \mathbf{1}(|M_s|>h)\,\mathrm{d}\langle M\rangle_s$. The two sum to Wald's identity $\mathbb{E}(M_T^2)=\mathbb{E}\langle M\rangle_T$, and strict or weak inequalities in the indicators give the same result.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `thm:ch04:main`.

<a id="cap_loses_boundary_local_time"></a>

### The capped square loses boundary local time

Proposition 3.11, page 60 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026a), Estimating sigma(x,t): a threshold decomposition of Wald's identity and the space time duality of the Wald clock, working paper.

Status: proved.

Statement. Let $M$ be a continuous local martingale with $M_0=0$, let $T$ be a stopping time with $\mathbb{E}\langle M\rangle_T<\infty$, let $h>0$, let $Q_h(x)=x^2\wedge h^2$, and let $L^a_T$ be the local time of $M$ at level $a$, normalised by Tanaka's formula $|M_t|=\int_0^t \mathrm{sgn}(M_s)\,\mathrm{d}M_s+L^0_t$ and likewise at every level. Then $\mathbb{E}\{Q_h(M_T)\}=\mathbb{E}\int_0^T \mathbf{1}(|M_s|<h)\,\mathrm{d}\langle M\rangle_s-h\,\mathbb{E}\{L^h_T+L^{-h}_T\}$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `prop:ch04:cap`.

<a id="hard_truncation_deficit"></a>

### Deficit of hard truncation of squared endpoints

Proposition 3.12, page 61 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026a), Estimating sigma(x,t): a threshold decomposition of Wald's identity and the space time duality of the Wald clock, working paper.

Status: proved.

Statement. Let $M$ be a continuous local martingale with $M_0=0$, let $T$ be a stopping time with $\mathbb{E}\langle M\rangle_T<\infty$, let $h>0$, and let $L^a_T$ be the local time of $M$ at level $a$, normalised by Tanaka's formula $|M_t|=\int_0^t \mathrm{sgn}(M_s)\,\mathrm{d}M_s+L^0_t$ and likewise at every level. Then $\mathbb{E}\{M_T^2\,\mathbf{1}(|M_T|\le h)\}=\mathbb{E}\int_0^T \mathbf{1}(|M_s|<h)\,\mathrm{d}\langle M\rangle_s-h\,\mathbb{E}\{L^h_T+L^{-h}_T\}-h^2\,\mathbb{P}(|M_T|>h)$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `prop:ch04:hardgap`.

<a id="occupation_corrected_scale_clt"></a>

### Central limit theorem for the occupation corrected scale estimator

Proposition 3.13, page 62 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026b), Occupation corrected scale estimation from a spatial Wald identity, manuscript.

Status: proved.

Statement. Let $M^{(i)}$, $i=1,\ldots,n$, be paths with $\mathrm{d}M_t=\sigma\,\mathrm{d}W_t$, $M_0=0$ and $W$ a Brownian motion, stopped at times $T_i$ (deterministic, randomised or path dependent) with $\mathbb{E}T_i<\infty$. Let $X_i=M^{(i)}_{T_i}$, let $O_i=\int_0^{T_i}\mathbf{1}(|M^{(i)}_s|<h)\,\mathrm{d}s$ for $h>0$, and let $H_h(x)=x^2$ if $|x|\le h$ and $2h|x|-h^2$ if $|x|>h$. Suppose the pairs $(X_i,O_i)$ are independent and identically distributed, $0<\mu_O=\mathbb{E}O_i<\infty$ and $\mathbb{E}\{H_h(X_i)^2+O_i^2\}<\infty$. Then $\hat\sigma_h^2=\sum_i H_h(X_i)/\sum_i O_i$ converges in probability to $\sigma^2$, and $n^{1/2}(\hat\sigma_h^2-\sigma^2)$ converges in distribution to $N\left(0,\ \mathrm{var}\{H_h(X_i)-\sigma^2 O_i\}/\mu_O^2\right)$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `prop:ch04:clt`.

<a id="general_curvature_clock"></a>

### Scale estimation with a general convex loss and its curvature clock

Proposition 3.14, page 62 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026b), Occupation corrected scale estimation from a spatial Wald identity, manuscript.

Status: proved.

Statement. Let $M^{(i)}$ be paths with $\mathrm{d}M_t=\sigma\,\mathrm{d}W_t$, $M_0=0$ and $W$ a Brownian motion, stopped at times $T_i$ with $\mathbb{E}T_i<\infty$, and let $X_i=M^{(i)}_{T_i}$. Let $\rho$ be convex with $\rho''(\mathrm{d}x)=2w(x)\,\mathrm{d}x$ for a bounded density $w\ge 0$, and put $O_i^\rho=\int_0^{T_i}w(M^{(i)}_s)\,\mathrm{d}s$. Suppose the pairs $(\rho(X_i)-\rho(0),O_i^\rho)$ are independent and identically distributed, $0<\mathbb{E}O_i^\rho<\infty$, $\mathbb{E}\{(\rho(X_i)-\rho(0))^2+(O_i^\rho)^2\}<\infty$, and each stopped integral $\int_0^{t\wedge T_i}\rho'(M^{(i)}_s)\,\mathrm{d}M^{(i)}_s$ is uniformly integrable. Then $\hat\sigma_\rho^2=\sum_i\{\rho(X_i)-\rho(0)\}/\sum_i O_i^\rho$ is consistent and asymptotically normal for $\sigma^2$, with asymptotic variance $\mathrm{var}\{\rho(X_i)-\rho(0)-\sigma^2 O_i^\rho\}/(\mathbb{E}O_i^\rho)^2$ for $n^{1/2}(\hat\sigma_\rho^2-\sigma^2)$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `prop:ch04:general`.

<a id="single_excursion_sensitivity"></a>

### Jump robustness of the first exit volatility estimator

Theorem 3.16, page 63 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026a), Estimating sigma(x,t): a threshold decomposition of Wald's identity and the space time duality of the Wald clock, working paper.

Status: proved.

Statement. Let $\hat\sigma_a^2=a^2/\bar\tau_a$, where $\bar\tau_a$ is the mean of the exit times $\tau_1,\ldots,\tau_N$ from $(-a,a)$ of $N\ge 2$ independent paths of a driftless constant volatility $\sigma$ Brownian motion started at zero, recording exit times but not overshoots. Suppose that at $t_j\in(0,\tau_j)$ path $j$ suffers a jump of size $ma$ with $m\ge 2$, so that it exits immediately and $\tau_j$ is replaced by $t_j$. Then the contaminated estimate $\hat\sigma^2_{a,\mathrm{cont}}$ satisfies $0\le \hat\sigma^2_{a,\mathrm{cont}}-\hat\sigma_a^2\le \hat\sigma_a^2\,\tau_j/\{(N-1)\,\bar\tau_{a,(-j)}\}$, where $\bar\tau_{a,(-j)}$ is the mean of the other exit times. The bound does not involve $m$, and since $\bar\tau_{a,(-j)}$ converges in probability to $a^2/\sigma^2$ the sensitivity is $O_p(N^{-1})$ uniformly in $m\ge 2$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `thm:ch04:single`.

<a id="fixed_gaussian_clock_variance"></a>

### Limiting variance of the thresholded Wald estimator on a fixed horizon

Proposition 3.17, page 65 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026b), Occupation corrected scale estimation from a spatial Wald identity, manuscript.

Status: proved.

Statement. Let $M=\sigma W$, with $W$ a standard Brownian motion, on a fixed horizon $T$, let $h>0$, put $q=h/(\sigma\sqrt T)$, and let $\phi$ and $\bar\Phi$ be the standard normal density and survival function. Define $m(q)=1+2q\phi(q)-2(1+q^2)\bar\Phi(q)$ and $k(q)=\tfrac12-(q+q^3)\phi(q)+(q^4+2q^2-1)\bar\Phi(q)$. Then the expected occupation time $\mathbb{E}\int_0^T\mathbf{1}(|M_s|<h)\,\mathrm{d}s$ equals $T\,m(q)$, and the limiting variance of $n^{1/2}(\hat\sigma_h^2-\sigma^2)$, where $\hat\sigma_h^2$ is the ratio of summed quadratic Huber losses of the endpoints (equal to $x^2$ for $|x|\le h$ and $2h|x|-h^2$ beyond) to summed occupation times over $n$ independent paths, is $V_T(h;\sigma)=4\sigma^4 k(q)/m(q)^2$, which tends to $\pi\sigma^4/2$ as $q\downarrow 0$ and to $2\sigma^4$ as $q\to\infty$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `prop:ch04:fixed`.

<a id="embedding_invariance_of_occupation"></a>

### Skorokhod embedding invariance of expected occupation clocks

Corollary 3.18, page 67 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026a), Estimating sigma(x,t): a threshold decomposition of Wald's identity and the space time duality of the Wald clock, working paper.

Status: proved.

Statement. Let $F$ be a centred law with finite variance, $B$ a standard Brownian motion and $T_F$ any stopping time with $B_{T_F}\sim F$ such that $(B_{t\wedge T_F})$ is uniformly integrable. For $h>0$ let $H_h(x)=x^2$ if $|x|\le h$ and $2h|x|-h^2$ if $|x|>h$, and $R_h(x)=(|x|-h)_+^2$. Then $\int H_h\,\mathrm{d}F=\mathbb{E}\int_0^{T_F}\mathbf{1}(|B_s|<h)\,\mathrm{d}s$ and $\int R_h\,\mathrm{d}F=\mathbb{E}\int_0^{T_F}\mathbf{1}(|B_s|>h)\,\mathrm{d}s$, so both expected occupation clocks depend only on $F$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `cor:ch04:embed`.

<a id="endpoints_do_not_identify_scale"></a>

### Endpoints alone do not identify diffusion scale

Proposition 3.19, page 67 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Zantedeschi (2026b), Occupation corrected scale estimation from a spatial Wald identity, manuscript.

Status: proved.

Statement. Let $X\sim F$ be centred with finite variance. For every $\sigma>0$ there is a stopping time $T_\sigma$ of a standard Brownian motion $B$ with $\sigma B_{T_\sigma}\sim F$ and $\mathbb{E}T_\sigma=\mathbb{E}(X^2)/\sigma^2$. Hence no statistic of the endpoints alone distinguishes diffusion scales over uniformly integrable stopped Brownian experiments.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `prop:ch04:ident`.

<a id="inside_and_outside_variance_rates"></a>

### Inside and outside variance rates from endpoints and occupation times

Corollary 3.20, page 73 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. New in this book.

Status: proved.

Statement. Let $X$ solve $\mathrm{d}X_t=\sigma(X_t,t)\,\mathrm{d}W_t$ with $X_0=0$ and $W$ a Brownian motion, where, for a band half width $h>0$, $\sigma(x,t)=\sigma_{\mathrm{in}}$ for $|x|<h$ and $\sigma(x,t)=\sigma_{\mathrm{out}}$ for $|x|\ge h$. For independent and identically distributed periods $i$ stopped at times $T_i$ with $\mathbb{E}T_i<\infty$, record the endpoint $X_i$, the time $O_i$ the path spent in $(-h,h)$, and $T_i$. Let $H_h(x)=x^2$ if $|x|\le h$ and $2h|x|-h^2$ if $|x|>h$, and let $R_h(x)=(|x|-h)_+^2$. Then $\mathbb{E}H_h(X_i)=\sigma_{\mathrm{in}}^2\,\mathbb{E}O_i$ and $\mathbb{E}R_h(X_i)=\sigma_{\mathrm{out}}^2\,\mathbb{E}(T_i-O_i)$, so, provided $\mathbb{E}(T_i-O_i)>0$, $\sum_i H_h(X_i)/\sum_i O_i$ and $\sum_i R_h(X_i)/\sum_i(T_i-O_i)$ are consistent for $\sigma_{\mathrm{in}}^2$ and $\sigma_{\mathrm{out}}^2$.

Source: [`source/chapters/ch03.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch03.tex), label `cor:ch04:tworate`.

## Chapter 5. Kelly and Wealth as a Likelihood

<a id="universal_portfolio_wealth_is_evidence"></a>

### Bayesian reading of Cover's universal portfolio: its wealth is the marginal likelihood

Theorem 5.5, page 112 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson (2026), A Bayesian interpretation of Cover's universal portfolio, working paper, University of Chicago Booth School of Business.

Status: proved.

Statement. Let $x_1, \ldots, x_T \in \mathbb{R}_+^n$ be vectors of price relatives of $n$ assets, let $\Delta_n = \{b \in \mathbb{R}_+^n : \sum_{j=1}^n b_j = 1\}$ be the simplex of portfolios, let $S_t(b) = \prod_{s=1}^t b^\top x_s$, with $S_0(b) = 1$, be the wealth of the constant rebalanced portfolio $b$, and let $\mu$ be a prior distribution on $\Delta_n$ for which the integrals $\int_{\Delta_n} S_t(b)\, \mu(\mathrm{d}b)$, $t < T$, are positive. Define Cover's universal portfolio by $\hat b_{t+1} = \int_{\Delta_n} b\, S_t(b)\, \mu(\mathrm{d}b) / \int_{\Delta_n} S_t(b)\, \mu(\mathrm{d}b)$, the posterior mean of $b$ when $S_t(b)$ is read as a likelihood, and let $\hat S_T = \prod_{t=1}^T \hat b_t^\top x_t$ be its realised wealth. Then for every such price sequence and prior, $\hat S_T = m_T = \int_{\Delta_n} S_T(b)\, \mu(\mathrm{d}b)$, where $m_T$ is the evidence, or marginal likelihood. The formula for the wealth is Cover's (1991); the reading as evidence is the authors' contribution.

Source: [`source/chapters/ch05.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch05.tex), label `thm:ch07:evidence`.

<a id="universal_portfolio_regret_log_bayes_factor"></a>

### Regret of the universal portfolio is a log Bayes factor

Corollary 5.6, page 112 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson (2026), A Bayesian interpretation of Cover's universal portfolio, working paper, University of Chicago Booth School of Business.

Status: proved.

Statement. Let $x_1, \ldots, x_T \in \mathbb{R}_+^n$ be vectors of price relatives of $n$ assets, $\Delta_n$ the simplex of portfolios, $S_t(b) = \prod_{s=1}^t b^\top x_s$, with $S_0(b) = 1$, the wealth of the constant rebalanced portfolio $b$, $\hat b_T$ a maximiser of $S_T(b)$ over $\Delta_n$, $\mu$ a prior distribution on $\Delta_n$ for which the integrals $m_t = \int_{\Delta_n} S_t(b)\, \mu(\mathrm{d}b)$, $t \le T$, are positive, and $\hat S_T$ the realised wealth of Cover's universal portfolio, which in each period $t$ holds the mean of $b$ under the distribution proportional to $S_{t-1}(b)\, \mu(\mathrm{d}b)$. Then the regret $R_T = \log S_T(\hat b_T) - \log \hat S_T$ of the universal portfolio is $R_T = \log \frac{\sup_{b \in \Delta_n} S_T(b)}{\int_{\Delta_n} S_T(b)\, \mu(\mathrm{d}b)} = \log \frac{S_T(\hat b_T)}{m_T} \ge 0$, the log ratio of the maximised likelihood to the marginal likelihood. The parallel reading of the regret as the redundancy of a universal code is due to Shtarkov (1987) and Rissanen (1996).

Source: [`source/chapters/ch05.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch05.tex), label `cor:ch07:bf`.

<a id="grid_universal_portfolio_normaliser_is_money"></a>

### Grid filter for universal portfolios: each normaliser is the wealth relative of the period

Proposition 5.9, page 117 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson (2026), A Bayesian interpretation of Cover's universal portfolio, working paper, University of Chicago Booth School of Business.

Status: proved.

Statement. Take nodes $b^{(1)}, \ldots, b^{(N)}$ in the simplex of portfolios of $n$ assets, weights $q_k \ge 0$ with $\sum_{k=1}^N q_k = 1$, and price relative vectors $x_1, \ldots, x_T \in \mathbb{R}_+^n$. Set $w^{(0)}_k = q_k$ and $\hat S_0 = 1$, and for $t = 1, \ldots, T$: form the portfolio $\hat b_t = \sum_k w^{(t-1)}_k b^{(k)}$; compute the node wealth relatives $r_k = b^{(k)\top} x_t$; set $v_k = w^{(t-1)}_k r_k$, $Z_t = \sum_k v_k$, assumed positive, and $w^{(t)}_k = v_k / Z_t$; and accumulate $\hat S_t = \hat S_{t-1} Z_t$. Then at every step $Z_t = \hat b_t^\top x_t$, and therefore $\hat S_T = \prod_{t=1}^T Z_t = \sum_k q_k S_T(b^{(k)})$, where $S_T(b) = \prod_{t=1}^T b^\top x_t$ is the wealth of the constant rebalanced portfolio $b$.

Source: [`source/chapters/ch05.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch05.tex), label `prop:ch07:grid`.

## Chapter 6. The Cost of Learning

<a id="bayesian_entry_threshold"></a>

### Bayesian entry threshold for a roulette pocket under a Dirichlet prior

Proposition 6.4, page 142 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson (2026), A Bayesian interpretation of Cover's universal portfolio, working paper, University of Chicago Booth School of Business.

Status: proved.

Statement. On a roulette wheel with 38 pockets where a single number pays 36 for 1 gross, put a symmetric Dirichlet prior $\mathrm{Dir}(c,\ldots,c)$ with $c > 0$ on the pocket probabilities, and after $t$ spins with pocket counts $n_j$ let $\bar p_j = (n_j + c)/(t + 38c)$ be the posterior mean. Then $\bar p_j > 1/36$ if and only if $n_j > t/36 + c/18$.

Source: [`source/chapters/ch06.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch06.tex), label `prop:ch09:threshold`.

## Chapter 7. Twenty Two Bits

<a id="losing_year_probability_fractional_kelly"></a>

### Probability of a losing year for many independent fractional Kelly bets

Proposition 7.3, page 158 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026j), Twenty Two Bits, working paper.

Status: proved.

Statement. Consider $n$ independent even money bets per year, each won with probability $1/2+\varepsilon$ and each staking a fraction $f = 2c\varepsilon$ of current wealth, that is a fraction $c$ of the Kelly stake, with annual Sharpe ratio $\mathrm{SR} = 2\varepsilon\sqrt n$. The annual log growth has, to leading order in $\varepsilon$, mean $\mu_Y = c(2-c)\,\mathrm{SR}^2/2$ and standard deviation $\sigma_Y = c\,\mathrm{SR}$, and as $n\to\infty$ with $\mathrm{SR}$ fixed the probability that a year ends with less wealth than it began, before interest on cash, satisfies $$\mathbb{P}(\text{losing year}) \to \Phi\Big(-\frac{\mu_Y}{\sigma_Y}\Big) = \Phi\Big(-\frac{(2-c)\,\mathrm{SR}}{2}\Big),$$ where $\Phi$ is the standard normal distribution function.

Source: [`source/chapters/ch07.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch07.tex), label `prop:ch10:losing`.

<a id="shrinkage_is_fractional_kelly"></a>

### Best fraction of the plug in Kelly bet when edges are estimated with noise

Proposition 7.4, page 159 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026j), Twenty Two Bits, working paper.

Status: proved.

Statement. Suppose even money bet $i$ has true edge $\varepsilon_i$ (win probability $1/2+\varepsilon_i$), drawn across bets from a distribution with mean zero and variance $s^2$, and the trader sees only $\hat\varepsilon_i = \varepsilon_i + \eta_i$, where the noise $\eta_i$ is independent of the edge with mean zero and variance $s_\eta^2$. Bets may be long or short, and the expected log growth of a bet at fraction $f_i$ is, to second order, $2f_i\varepsilon_i - f_i^2/2$. Let $\lambda = s^2/(s^2+s_\eta^2)$ be the share of signal in the variance of the estimates and consider the rules $f_i = 2c\,\hat\varepsilon_i$, a fraction $c$ of the plug in Kelly bet. To second order the expected growth per bet is $$g(c) = 2s^2\Big(2c - \frac{c^2}{\lambda}\Big),$$ which is maximised at $c = \lambda$, where $g(\lambda) = 2\lambda s^2$. An oracle that knows each $\varepsilon_i$ earns $2s^2$. The plug in rule $c = 1$ earns $2s^2(2 - 1/\lambda)$, which is negative when $\lambda < 1/2$.

Source: [`source/chapters/ch07.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch07.tex), label `prop:ch10:shrink`.

## Chapter 9. Exchangeability and Why Indexing Works

<a id="tracking_error_loading_heterogeneity"></a>

### Tracking error of a sampled stratum with heterogeneous factor loadings

Proposition 9.7, page 203 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026a), Bayesian stratified sampling and portfolio selection: a finite population view, SSRN 7296519.

Status: proved.

Statement. Let the returns of the $N$ names of a stratum follow $r_i=\alpha+\beta_i'f+\epsilon_i$, where the factor $f\in\mathbb{R}^q$ has covariance $\Omega$ and the residuals have variances $\sigma_{\epsilon,i}^2$ and are uncorrelated with each other and with $f$. Draw a set $S$ of $n$ names by simple random sampling without replacement, and let $\mathrm{TE}=d'r$, where $d_i$ is the weight of name $i$ in the equally weighted portfolio of $S$ minus $1/N$. Write $\beta_i=\bar\beta+\delta_i$ with $\sum_i\delta_i=0$, and put $\Gamma=(N-1)^{-1}\sum_i\delta_i\delta_i'$. Then $$\mathbb{E}_p\big[\mathrm{Var}(\mathrm{TE}\mid S)\big]=\left(\frac1n-\frac1N\right)\Big[\mathrm{tr}(\Omega\Gamma)+\bar\sigma_\epsilon^2\Big],\qquad\bar\sigma_\epsilon^2=\frac1N\sum_{i=1}^N\sigma_{\epsilon,i}^2,$$ where $\mathbb{E}_p$ is the expectation over the sampling design.

Source: [`source/chapters/ch09.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch09.tex), label `prop:ch12:loading`.

## Chapter 10. Markowitz, Kelly and Growth Optimal Indexing

<a id="kelly_equicorrelation_split"></a>

### Kelly portfolio under equicorrelation: cross sectional and directional split

Proposition 10.1, page 213 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026a), Bayesian stratified sampling and portfolio selection: a finite population view, SSRN 7296519.

Status: proved.

Statement. Let $N$ assets have the equicorrelated covariance matrix $\Sigma=\sigma_e^2 I+\sigma_a^2\mathbf{1}\mathbf{1}'$, where $\mathbf{1}$ is the vector of ones, let $D=\sigma_e^2$, and let $\mu$ be the vector of expected excess returns, decomposed as $\mu=\bar\mu\,\mathbf{1}+\tilde\mu$ with $\bar\mu=\mathbf{1}'\mu/N$ and $\mathbf{1}'\tilde\mu=0$. Then the Kelly portfolio $f^\star=\Sigma^{-1}\mu$ equals $f^\star=\tilde\mu/D+(\bar\mu/\lambda_1)\mathbf{1}$ with $\lambda_1=D+N\sigma_a^2$, and the squared Sharpe ratio decomposes orthogonally into a cross sectional and a directional part, $\mu'\Sigma^{-1}\mu=\|\tilde\mu\|^2/D+N\bar\mu^2/(D+N\sigma_a^2)$.

Source: [`source/chapters/ch10.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch10.tex), label `prop:ch14:kelly`.

<a id="stratified_universal_portfolio_bias_regret"></a>

### Stratified universal portfolio: bias and regret decomposition

Proposition 10.7, page 222 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026d), Growth optimal indexing, working paper, Zenodo 25397632.

Status: proved.

Statement. Partition $N$ stocks into $K$ strata, each held with fixed within stratum weights, and run Cover's universal portfolio on the resulting stratum price relatives, with a prior on the simplex of the $K$ stratum weights. Let $\hat S_K$ be its wealth after $T$ periods, $S^*_K$ the wealth of the best stratified constant rebalanced portfolio in hindsight and $S^*_N$ that of the best constant rebalanced portfolio over all $N$ stocks. For every sequence of price relatives, $\log S^*_N-\log\hat S_K=\big(\log S^*_N-\log S^*_K\big)+\big(\log S^*_K-\log\hat S_K\big)$, where the first bracket is a stratification bias, which is nonnegative, and the second an estimation regret, which with the Dirichlet$(1/2,\dots,1/2)$ prior is at most $\frac{K-1}{2}\log(T+1)+\log 2$ by the bound of Cover and Ordentlich (1996). The bias is zero for $K=N$ and, with equal weights within strata, does not rise when strata are refined.

Source: [`source/chapters/ch10.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch10.tex), label `prop:ch15:decomp`.

<a id="two_strata_universal_weight_precision"></a>

### Two strata: optimal rebalanced weight and the precision of learning it

Proposition 10.8, page 223 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026d), Growth optimal indexing, working paper, Zenodo 25397632.

Status: proved.

Statement. Let two strata have growth rates $\mu_1,\mu_2$ per unit time and let $\sigma_{12}^2$ be the variance rate of the spread of their log returns, so that the constant rebalanced portfolio with weight $\beta$ on the first stratum has, to second order, growth rate $g(\beta)=\beta\mu_1+(1-\beta)\mu_2+\frac12\beta(1-\beta)\sigma_{12}^2$. Over a horizon $T$, to second order: the best such portfolio has $\beta^*=\frac12+(\mu_1-\mu_2)/\sigma_{12}^2$, truncated to $[0,1]$; any $\beta$ falls short of the untruncated optimum by $\frac12T\sigma_{12}^2(\beta-\beta^*)^2$ in log wealth; and the wealth likelihood for $\beta$, which is the wealth of the constant rebalanced portfolio read as a function of its weight $\beta$, is Gaussian in shape with precision $T\sigma_{12}^2$.

Source: [`source/chapters/ch10.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch10.tex), label `prop:ch15:two`.

<a id="growth_cost_of_sampling_an_index"></a>

### Growth cost of holding a stratified sample of an index

Proposition 10.9, page 223 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026d), Growth optimal indexing, working paper, Zenodo 25397632.

Status: proved.

Statement. Partition an index into $K$ strata $U_h$ of sizes $N_h$ with stratum shares $W_h$, and draw $n_h$ names from stratum $h$ by simple random sampling without replacement, once and independently across strata, holding the sampled names equally weighted within each stratum for $T$ periods with the weights restored each period. Let $x_{tj}$ be the price relative of name $j$ in period $t$, $\bar x_{ht}$ its average over stratum $h$, $\bar x_t=\sum_h W_h\bar x_{ht}$ the index relative, $\hat x_t=\sum_h W_h\bar x^{(s)}_{ht}$ the portfolio relative, where $\bar x^{(s)}_{ht}$ is the sample average in stratum $h$, $S^2_{ht}=(N_h-1)^{-1}\sum_{j\in U_h}(x_{tj}-\bar x_{ht})^2$ and $f_h=n_h/N_h$. Then, to second order, with $\mathbb{E}_s$ the expected value over the draw of the sample, $\mathbb{E}_s\log\prod_t\hat x_t-\log\prod_t\bar x_t\approx-\frac12\sum_{t=1}^T V_t$, where $V_t=\sum_{h=1}^K W_h^2(1-f_h)\frac{S^2_{ht}}{n_h\,\bar x_t^2}$.

Source: [`source/chapters/ch10.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch10.tex), label `prop:ch15:cost`.

<a id="neyman_allocation_for_growth"></a>

### Neyman allocation that minimises the growth cost of sampling

Proposition 10.10, page 224 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026d), Growth optimal indexing, working paper, Zenodo 25397632.

Status: proved.

Statement. Partition an index into $K$ strata of sizes $N_h$ with shares $W_h$, and draw $n_h$ names from stratum $h$ by simple random sampling without replacement, holding them for $T$ periods with weights restored each period. Let $S^2_{ht}$ be the finite population variance, with divisor $N_h-1$, of price relatives in stratum $h$ in period $t$, $\bar x_t$ the index price relative, and $\bar S_h$ the positive square root of $\sum_t S^2_{ht}/\bar x_t^2$. Ignoring integer constraints, the second order growth cost of sampling, $\frac12\sum_t\sum_h W_h^2(1-n_h/N_h)\,S^2_{ht}/(n_h\bar x_t^2)$, is minimised subject to $\sum_h n_h=n$ by $n_h\propto W_h\bar S_h$.

Source: [`source/chapters/ch10.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch10.tex), label `prop:ch15:neyman`.

<a id="growth_optimal_versus_tracking_error"></a>

### Growth relative to an index versus Markowitz tracking error: the covariance term

Proposition 10.11, page 232 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026d), Growth optimal indexing, working paper, Zenodo 25397632.

Status: proved.

Statement. (i) The portfolio that maximises growth (expected log wealth) relative to any benchmark is the portfolio that maximises absolute growth; this is the known numeraire invariance of the log optimal portfolio. (ii) Let $r_p$ and $r_b$ be portfolio and benchmark returns and $a=r_p-r_b$ the active return. To second order, relative growth $\mathbb{E}\log\frac{1+r_p}{1+r_b}$ is Markowitz's tracking error criterion $\mathbb{E}a-\frac{\eta}{2}\mathrm{Var}\,a$ with aversion $\eta=1$, less the covariance $\mathrm{Cov}(a,r_b)$ of the active return with the benchmark. For a single active direction with active return $a$ per unit of weight, the tracking error optimum is $\mathbb{E}a/(\eta\,\mathrm{Var}\,a)$ and, to the same order, the growth optimum is $(\mathbb{E}a-\mathrm{Cov}(a,r_b))/\mathrm{Var}\,a$.

Source: [`source/chapters/ch10.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch10.tex), label `prop:ch15:markowitz`.

## Chapter 13. Covered Calls, Collars and Condors

<a id="condor_earns_gap_between_physical_and_risk_neutral_laws"></a>

### The iron condor earns the gap between the physical and risk neutral distributions

Proposition 13.2, page 294 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. New in this book.

Status: proved.

Statement. Consider a short iron condor with strikes $K_1 < K_2 < K_3 < K_4$: long the put at $K_1$, short the put at $K_2$, short the call at $K_3$ and long the call at $K_4$, all with the same expiry $T$, with terminal profit and loss $\Pi_T$ equal to the net credit collected minus the payoffs of the put spread and the call spread. Let $F^P$ and $F^Q$ be the distribution functions of the terminal stock price $S_T$ under the physical and the risk neutral measure, and suppose the four legs are priced under $Q$. Then, ignoring discounting over the life of the trade, $$\mathbb{E}^P[\Pi_T] = \int_{K_3}^{K_4}\bigl(F^P(x) - F^Q(x)\bigr)\,dx + \int_{K_1}^{K_2}\bigl(F^Q(x) - F^P(x)\bigr)\,dx .$$

Source: [`source/chapters/ch13.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch13.tex), label `prop:ch20:condorvrp`.

## Chapter 14. Pin Risk and Dealer Gamma

<a id="overnight_variance_of_a_pinned_short_call"></a>

### Overnight variance of a covered call writer conditional on a pin

Proposition 14.1, page 312 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026h), Pin risk, jumps, and option trading, SSRN 6970964.

Status: proved.

Statement. Let $X \in \{0,1\}$ indicate exercise of a short call contract on 100 shares, with $\mathbb{P}(X = 1) = p$, and let $\Delta S = S_{T+1} - S_T$ be the overnight price change, with mean zero and independent of $X$. A covered call writer who hedges to his expected overnight position of $100(1-p)$ shares has overnight profit and loss $100\,(p - X)\,\Delta S$, with variance $$\mathrm{Var}\bigl[\Delta\Pi_{\mathrm{overnight}} \mid \mathrm{pin}\bigr] = 100^2\,\mathrm{Var}[\Delta S]\;p(1-p),$$ which is maximised at $p = 1/2$.

Source: [`source/chapters/ch14.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch14.tex), label `prop:ch21:pinvar`.

<a id="predictive_delta_minimises_hedging_risk"></a>

### The predictive delta as the minimum variance hedge under a learned predictive law

Proposition 14.2, page 315 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026h), Pin risk, jumps, and option trading, SSRN 6970964.

Status: proved.

Statement. Fix a rehedge horizon $h$, let $S_t$ be the stock price, $V_t = V(t, S_t)$ the mark of a dealer's book and $\mathcal{F}_t$ the information at time $t$, and define the predictive hedging risk of holding $\delta$ shares against the book as $\mathcal{R}_h(\delta) = \mathbb{E}\bigl[\bigl(V_{t+h} - V_t - \delta\,(S_{t+h} - S_t)\bigr)^2 \mid \mathcal{F}_t\bigr]$. It is minimised at $$\delta_t^\star = \frac{\mathbb{E}\bigl[(V_{t+h} - V_t)(S_{t+h} - S_t) \mid \mathcal{F}_t\bigr]}{\mathbb{E}\bigl[(S_{t+h} - S_t)^2 \mid \mathcal{F}_t\bigr]},$$ and if the predictive law of $S_{t+h} - S_t$, its conditional law given $\mathcal{F}_t$, is normal with mean zero this is the predictive delta $\delta_t^\star = \mathbb{E}\bigl[\partial_S V(t+h, S_{t+h}) \mid \mathcal{F}_t\bigr]$, the average of the book's delta over the predictive law of the price at the end of the interval. A drift changes it by a term of order $h$.

Source: [`source/chapters/ch14.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch14.tex), label `prop:ch21:preddelta`.

<a id="implied_volatility_and_height_of_a_gamma_wall"></a>

### Implied volatility and the height of a call wall or put wall

Proposition 14.5, page 321 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. New in this book.

Status: proved.

Statement. Consider the net dealer gamma exposure, in dollars of stock per one percent move in the stock, computed with Black and Scholes gamma and a contract multiplier of 100. For a single at the money line with open interest $\mathrm{OI}$, dealer sign $s_i \in \{+1,-1\}$ ($+1$ if the dealer is long the contract), time to expiry $\tau$, implied volatility $\sigma$ and interest rate $r = O(\sigma^2)$, the contribution to this exposure at spot price $S$ is $$s_i\,\mathrm{OI}\cdot\frac{100\,S\times 0.01}{\sigma\sqrt{2\pi\tau}}\,\bigl(1 + O(\sigma^2\tau)\bigr),$$ inversely proportional to implied volatility and to the square root of time to expiry. For a line whose strike $K$ is far from spot, $|\log(S/K)| > \sigma\sqrt{\tau}$ approximately, the size of the contribution increases with $\sigma$.

Source: [`source/chapters/ch14.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch14.tex), label `prop:ch22:wallheight`.

## Chapter 15. Gamma Squeezes and Reading the Dealer

<a id="critical_time_to_expiry_of_a_short_gamma_squeeze"></a>

### Critical time to expiry for a gamma squeeze

Proposition 15.5, page 334 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026c), Gamma squeezes: dealer hedging, feedback volatility and a Nebius example, working paper.

Status: proved.

Statement. Dealers hold an aggregate position in calls with strike $K$ and expiry $T$ representing $N>0$ shares, delta hedged with the Black and Scholes delta $\Delta(t,S)=\Phi(d_1)$ at volatility $\sigma>0$ and zero rates, where $d_1=(\log(S/K)+\tfrac12\sigma^2\tau)/(\sigma\sqrt{\tau})$, $\tau=T-t$, and $\Phi,\phi$ are the standard normal distribution and density functions. The log price moves by $\rho>0$ per share traded, and the feedback ratio is $\kappa(t,S)=\rho N\phi(d_1)/(\sigma\sqrt{\tau})$. For each $\tau>0$, $\sup_{S>0}\kappa(t,S)=\rho N/(\sigma\sqrt{2\pi\tau})$, attained at $S=Ke^{-\sigma^2\tau/2}$, just below the strike. Consequently a dealer short gamma position of size $N$ admits a price at which the feedback loop is self sustaining, $\kappa\ge1$, if and only if $\tau\le\tau^\ast=(\rho N)^2/(2\pi\sigma^2)$.

Source: [`source/chapters/ch15.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch15.tex), label `prop:ch23:crit`.

<a id="tipping_barrier_for_discrete_dealer_hedging"></a>

### Tipping barrier for a gamma squeeze under discrete hedging

Proposition 15.7, page 336 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026c), Gamma squeezes: dealer hedging, feedback volatility and a Nebius example, working paper.

Status: proved.

Statement. Dealers hold an aggregate position in calls with strike $K$ and expiry $T$ representing $N>0$ shares, delta hedged with the Black and Scholes delta $\Delta(t,S)=\Phi(d_1)$ at volatility $\sigma>0$ and zero rates, where $d_1=(\log(S/K)+\tfrac12\sigma^2\tau)/(\sigma\sqrt{\tau})$, $\tau=T-t$, and $\Phi,\phi$ are the standard normal distribution and density functions. The log price moves by $\rho>0$ per share traded, and the feedback ratio is $\kappa(t,S)=\rho N\phi(d_1)/(\sigma\sqrt{\tau})$. Dealers are short the calls and rebalance once over a short interval in which the change in $\tau$ is ignored. A fundamental shock $\varepsilon$ moves the log price from $x_0$ to $x_0+\varepsilon$, and the post trade log price solves $x=x_0+\varepsilon+\rho N(\Delta(t,e^{x})-\Delta(t,e^{x_0}))$, solved by monotone iteration from $x_0+\varepsilon$. When $\kappa$ exceeds one somewhere, let $(u_L,u_R)$ be the interval of log prices on which $\kappa(t,e^u)>1$, let $g(u)=u-\rho N\Delta(t,e^u)$, suppose $x_0<u_L$, and let $\varepsilon^\ast=g(u_L)-g(x_0)=\int_{x_0}^{u_L}(1-\kappa(t,e^u))\,du$. If $0\le\varepsilon<\varepsilon^\ast$, the iteration converges to a point $x\in[x_0,u_L)$ with $x-x_0=\varepsilon/(1-\kappa(t,e^{\xi}))$ for some $\xi\in[x_0,x]$, so the move is amplified by the factor $1/(1-\kappa(t,e^{x_0}))$ to first order in $\varepsilon$. If $\varepsilon>\varepsilon^\ast$, the iteration converges to a point above $u_R$, so the price jumps across the entire unstable band in a single rebalancing interval. If $\kappa<1$ everywhere, no tipping is possible and one sets $\varepsilon^\ast=\infty$.

Source: [`source/chapters/ch15.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch15.tex), label `prop:ch23:tip`.

<a id="bounded_gamma_squeeze"></a>

### Upper bound on a gamma squeeze

Proposition 15.8, page 337 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Polson and Sokolov (2026c), Gamma squeezes: dealer hedging, feedback volatility and a Nebius example, working paper.

Status: proved.

Statement. Suppose dealers are short gamma in calls representing $N$ shares and delta hedge them, with current call delta $\Delta_0\in[0,1]$, and the log price moves by $\rho>0$ per share that dealers trade. The total log price change that can be generated by hedging on an up move, over and above the fundamental move, is at most $\rho N(1-\Delta_0)$. On a down move it is at most $\rho N\Delta_0$.

Source: [`source/chapters/ch15.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch15.tex), label `prop:ch23:bound`.

## Chapter 16. Market Making and Perpetual Futures

<a id="perpetual_price_at_funding_intensity"></a>

### Perpetual futures price as a present value at the funding intensity

Proposition 16.1, page 361 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Gupta and Polson (2026), Perpetual futures for stocks: the SpaceX pre IPO market, Entropy 28, 950.

Status: proved.

Statement. Under a risk neutral measure $\mathbb{Q}$, let the holder of a perpetual with price $F_t$ receive the settlement flow $d\Sigma_t=(a_t-b_tF_t)\,dt$, with adapted benchmark flow $a\ge0$ and adapted funding intensity $b>0$. Let $G_t=F_t+\Sigma_t$ be a $\mathbb{Q}$ martingale, square integrable on finite horizons, and suppose that $\mathbb{E}^{\mathbb{Q}}_t[e^{-\int_t^Tb_u\,du}F_T]\to0$ as $T\to\infty$. Then $F_t=\mathbb{E}^{\mathbb{Q}}_t[\int_t^\infty e^{-\int_t^sb_u\,du}a_s\,ds]$.

Source: [`source/chapters/ch16.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch16.tex), label `prop:chP:pv`.

<a id="perpetual_exact_basis"></a>

### Exact basis of a perpetual future

Proposition 16.5, page 362 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Gupta and Polson (2026), Perpetual futures for stocks: the SpaceX pre IPO market, Entropy 28, 950.

Status: proved.

Statement. Under a risk neutral measure $\mathbb{Q}$ let the spot satisfy $dS_t=c_tS_t\,dt+S_t\sqrt{v_t}\,dW_t$, with carry $c$, variance $v$ and Brownian motion $W$, and let the funding intensity $b_t>0$ be adapted. Suppose the martingale part of $S$ is a true martingale, the discounted carry $e^{-\int_t^sb_u\,du}c_sS_s$ is integrable and $\mathbb{E}^{\mathbb{Q}}_t[e^{-\int_t^Tb_u\,du}S_T]\to0$ as $T\to\infty$. For the perpetual in peg form, $F_t=\mathbb{E}^{\mathbb{Q}}_t[\int_t^\infty e^{-\int_t^sb_u\,du}b_sS_s\,ds]$, the basis is $F_t-S_t=\mathbb{E}^{\mathbb{Q}}_t[\int_t^\infty e^{-\int_t^sb_u\,du}c_sS_s\,ds]$.

Source: [`source/chapters/ch16.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch16.tex), label `prop:chP:basis`.

<a id="perpetual_basis_volatility_irrelevance"></a>

### Stochastic volatility alone does not move the perpetual basis

Corollary 16.6, page 362 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Gupta and Polson (2026), Perpetual futures for stocks: the SpaceX pre IPO market, Entropy 28, 950.

Status: proved.

Statement. Under a risk neutral measure $\mathbb{Q}$ let the spot satisfy $dS_t=c_tS_t\,dt+S_t\sqrt{v_t}\,dW_t$, with carry $c$, variance $v$ and Brownian motion $W$, and let the perpetual in peg form be $F_t=\mathbb{E}^{\mathbb{Q}}_t[\int_t^\infty e^{-\int_t^sb_u\,du}b_sS_s\,ds]$ with adapted funding intensity $b_t>0$. If $c\equiv0$, $S$ is a true martingale and $b$ is bounded away from zero, then $F_t=S_t$, even when the funding rule is driven by the volatility state and $W$ and $v$ are correlated.

Source: [`source/chapters/ch16.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch16.tex), label `cor:chP:vol`.

<a id="perpetual_funding_band"></a>

### Funding band for the perpetual basis trade

Proposition 16.7, page 363 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Gupta and Polson (2026), Perpetual futures for stocks: the SpaceX pre IPO market, Entropy 28, 950.

Status: proved.

Statement. A perpetual with price $F_t$ on a spot $S_t$ has funding paid by the long that is $\kappa(F_t-S_t)$, $\kappa>0$, capped in absolute value at $\bar g$; an arbitrageur long spot and short the perpetual when $F_t>S_t$ collects $g_t=\min\{\kappa(F_t-S_t),\bar g\}$ and pays a carry $\gamma\le\bar g$ for margin, collateral and financing. While funding is uncapped, free entry into a trade held until the basis closes keeps $F_t-S_t\le\gamma/\kappa$, with equality while the trade is being put on, and the reverse trade gives the mirror bound at its own carry. Funding can discipline the basis only inside the band $|F_t-S_t|\le\bar g/\kappa$. Outside it funding saturates at $\bar g$, and the only discipline left is a convergence trade, which needs a view on $S$.

Source: [`source/chapters/ch16.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch16.tex), label `prop:chP:band`.

<a id="perpetual_segmentation_basis"></a>

### Segmentation premium in the perpetual basis

Proposition 16.8, page 365 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. First stated in Gupta and Polson (2026), Perpetual futures for stocks: the SpaceX pre IPO market, Entropy 28, 950.

Status: proved.

Statement. A perpetual in zero net supply trades at $F_t$. Constrained traders can hold only the perpetual and want $D\ge0$ units long whatever the basis. Unconstrained traders take the other side unhedged: the listing value has mean $S_t$, which stands in for the spot, and variance $\sigma^2$, their risk tolerance is $\gamma_U>0$, and short $q$ units they maximise $q(F_t-S_t)-q^2\sigma^2/(2\gamma_U)$, leaving aside funding collected before the listing. Then market clearing gives $F_t-S_t=\lambda D$ with $\lambda=\sigma^2/\gamma_U$, and, when funding is $\kappa(F_t-S_t)$ capped at $\bar g$, funding is at the cap once $\lambda D\ge\bar g/\kappa$.

Source: [`source/chapters/ch16.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch16.tex), label `prop:chP:segment`.

## Chapter 17. What the Old Hands Knew

<a id="floating_priced_convertible_no_floor"></a>

### Unbounded price feedback under a floating priced (death spiral) convertible

Proposition 17.3, page 381 of Polson and Sokolov (2026), *Bayesian Trading: Livermore, Kelly, Dealers and the Mathematics of Speculation*, edition 1. New in this book.

Status: proved.

Statement. Consider the linear price impact model $d\log P = \sigma\,dW + \rho\,dH$, where $P$ is the share price, $W$ a Brownian motion, $\sigma>0$ the fundamental volatility, $H$ the cumulative signed number of shares traded and $\rho>0$ the impact in log price per share. Let the flow be the selling $dH = n(P)\,d\log P$ of the holders of a floating priced convertible of face value $F$ that converts at a fraction $d<1$ of the market price at the time of conversion, so that $n(P) = F/(dP)$ shares are received on conversion, and suppose that the holders keep short all of them at every price. Then the feedback ratio and the effective volatility are $\kappa(P) = \rho\,n(P) = \rho F/(dP)$ and $\sigma_{\mathrm{eff}}(P) = \sigma/(1-\kappa(P))$ for $P > P_c = \rho F/d$. The feedback ratio rises without bound as the price falls, and at or below the critical price $P_c$ it is at least one: a fall is no longer absorbed at any volatility. The effective volatility is the known feedback formula of Frey (1998) and Sircar and Papanicolaou (1998) applied to this flow.

Source: [`source/chapters/ch17.tex`](https://github.com/VadimSokolov/bayesian_trading/blob/v1.0.0/source/chapters/ch17.tex), label `prop:ch17:spiral`.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/bayesian_trading/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/bayesian_trading/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
