# Results by chapter <small>Linnik and Goldbach</small>

The results of [Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme](https://vsokolov.org/books/linnik_goldbach/) that are new in the book, that come from the authors' own papers, or that correct one of those papers, as the book states them: 105 entries (71 proved, 4 computed, 26 conditional, 4 open). Results of other authors that the book presents are credited in the [chapter summaries](https://github.com/VadimSokolov/linnik_goldbach/tree/main/summaries).

Status: proved; computed (established by a computation that the book reports and the entry names, such as an exact census or a fit to one, and not proved for every case); conditional (proved assuming the named statements, which the book does not prove); open (stated as an open question); counterexample (a proved counterexample); withdrawn (found wrong after release; the entry says what was wrong and which version corrects it).

## Chapter 2. The Thorin Programme

<a id="two_sin_squared_lemma"></a>

### The 2 sin squared lemma (Levy kernel as a Thorin integral)

Lemma 2.1, page 8 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson (2017), On Hilbert's 8th problem, arXiv:1708.02653.

Status: proved.

Statement. For $x,w>0$ and $u=w^2/2$, $$e^{-wx}+wx-1=\int_0^\infty\log\Big(1+\frac uz\Big)\,\tau_x(z)\,dz,\qquad \tau_x(z)=\frac{x}{\pi\sqrt{2z}}\,2\sin^2\Big(x\sqrt{z/2}\Big)\ge0 .$$

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lem:2sin2`.

<a id="thorin_transport"></a>

### Transport of a Levy measure to a Thorin measure

Proposition 2.2, page 9 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson (2017), On Hilbert's 8th problem, arXiv:1708.02653.

Status: proved.

Statement. Let $f$ be positive on $(\alpha,\infty)$ and suppose that for $w>0$ $$\log\frac{f(\alpha+w)}{f(\alpha)}-w\frac{f'}{f}(\alpha)=\int_0^\infty\big(e^{-wx}+wx-1\big)e^{-\alpha x}\frac{\mu(dx)}x$$ for a measure $\mu$ with $\int(x\wedge x^2)e^{-\alpha x}|\mu|(dx)/x<\infty$. Then, with $u=w^2/2$, $$\frac{f(\alpha)}{f(\alpha+w)}\,e^{w f'(\alpha)/f(\alpha)}=\exp\Big(-\int_0^\infty\log\Big(1+\frac uz\Big)U_\alpha(dz)\Big),\qquad U_\alpha(dz)=\Big(\int\tau_x(z)\,e^{-\alpha x}\frac{\mu(dx)}x\Big)dz,$$ where $\tau_x(z)=\frac{x}{\pi\sqrt{2z}}\,2\sin^2\big(x\sqrt{z/2}\big)$. If $\mu\ge0$ then $U_\alpha\ge0$, so the compensated reciprocal is, in the variable $u$, the Laplace transform of a generalised gamma convolution.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:transport`.

<a id="density_and_tail_of_x_rh"></a>

### Density and exponential tail of the law of X_RH

Proposition 2.7, page 14 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann hypothesis; simplicity of the zeros of the Riemann zeta function.

Statement. Assume the Riemann hypothesis and that the zeros of $\xi$ are simple. Let $\tfrac12+i\gamma_k$ with $0<\gamma_1<\gamma_2<\cdots$ be the zeros of $\xi$ in the upper half plane, and let $X_{\mathrm{RH}}=\sum_kE_k/\gamma_k^2$ with $E_k$ independent standard exponential random variables. The characteristic function of $X_{\mathrm{RH}}$ is $$\mathbb E\,e^{i\tau X_{\mathrm{RH}}}=\frac{\xi(\frac12)}{\xi(\frac12+\sqrt{-i\tau})},$$ which is integrable in $\tau$, so $X_{\mathrm{RH}}$ has a continuous density $f$. As $x\to\infty$, $$f(x)\sim C_1e^{-\gamma_1^2x},\qquad C_1=\gamma_1^2\prod_{k\ge2}\Big(1-\frac{\gamma_1^2}{\gamma_k^2}\Big)^{-1}=\frac{2i\gamma_1\,\xi(\frac12)}{\xi'(\frac12+i\gamma_1)} .$$

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:xrhdensity`.

## Chapter 3. Linnik's Arithmetic of Zeros and Powers of Two

<a id="linnik_budget_proposition"></a>

### The Linnik budget for powers of two

Proposition 3.5, page 24 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $N$ be a large even integer, $J=\lfloor\log_2 N\rfloor$, $e(x)=e^{2\pi i x}$, $S(\alpha)=\sum_{p\le N}(\log p)\,e(p\alpha)$ with $p$ prime, $T(\alpha)=\sum_{1\le k\le J}e(2^k\alpha)$ and $R_K(N)=\int_0^1 S(\alpha)^2T(\alpha)^K e(-N\alpha)\,d\alpha$. Split $[0,1]$ into major arcs $\mathfrak M$ (around rationals $a/q$ with $q\le P$ for a parameter $P$) and minor arcs $\mathfrak m$, and suppose there are constants $c,C>0$ and $0<\lambda<1$ with (i) $\int_{\mathfrak M}S(\alpha)^2T(\alpha)^K e(-N\alpha)\,d\alpha\ge c\,NJ^K$, (ii) $\int_0^1|S(\alpha)|^2|T(\alpha)|^2\,d\alpha\le C\,NJ^2$, and (iii) $|T(\alpha)|\le\lambda J$ for $\alpha\in\mathfrak m$. Then $R_K(N)\ge(c-C\lambda^{K-2})NJ^K$, so the method proves that $N$ is a sum of two primes and $K$ powers of two for every $K$ with $\lambda^{K-2}<c/C$. The inputs are schematic: in the actual proofs (iii) holds only off an exceptional set of small measure.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:budget`.

<a id="linnik_budget_floor_k3"></a>

### Holder type arguments cannot give fewer than three powers of two

Corollary 3.6, page 24 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $N$ be a large even integer, $J=\lfloor\log_2 N\rfloor$, $e(x)=e^{2\pi i x}$, $S(\alpha)=\sum_{p\le N}(\log p)\,e(p\alpha)$ with $p$ prime and $T(\alpha)=\sum_{1\le k\le J}e(2^k\alpha)$. No argument that bounds $R_K(N)=\int_0^1S(\alpha)^2T(\alpha)^Ke(-N\alpha)\,d\alpha$ below by $(c-C\lambda^{K-2})NJ^K$, from a major arc lower bound $\int_{\mathfrak M}S^2T^Ke(-N\alpha)\,d\alpha\ge c\,NJ^K$, a mean value bound $\int_0^1|S|^2|T|^2\,d\alpha\le C\,NJ^2$ and a minor arc bound $|T|\le\lambda J$ with $0<\lambda<1$, gives $K\le2$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `cor:Kfloor`.

<a id="two_powers_minor_arc_problem"></a>

### Two powers of two is a minor arc problem

Proposition 3.7, page 24 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $N$ be a positive integer, $J=\lfloor\log_2 N\rfloor$, $e(x)=e^{2\pi i x}$ and $T(\alpha)=\sum_{1\le k\le J}e(2^k\alpha)$. If $Q\ge2$ and $\mathfrak M$ consists of the arcs $|\alpha-a/q|\le Q/N$ with $q\le Q$, then $$\int_{\mathfrak M}|T(\alpha)|^4\,d\alpha\le\frac{J^4Q^3}{N}\qquad\text{and}\qquad\int_0^1|T(\alpha)|^4\,d\alpha\ge 2J^2-J .$$

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:K2`.

<a id="lacunary_pressure_doubling_map"></a>

### Pressure of the doubling map for the lacunary exponential sum

Proposition 3.8, page 26 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $e(x)=e^{2\pi i x}$, $T(\alpha)=\sum_{\nu=1}^L e(2^\nu\alpha)$ viewed as a point of $\mathbb R^2\cong\mathbb C$, and for $\theta\in\mathbb R^2$ let $g_\theta(x)=\exp(\theta_1\cos 2\pi x+\theta_2\sin 2\pi x)$ and $(\mathcal P_\theta f)(x)=\frac12\big(g_\theta(\tfrac x2)f(\tfrac x2)+g_\theta(\tfrac{x+1}2)f(\tfrac{x+1}2)\big)$. On the space of functions analytic in a fixed complex neighbourhood of the circle $\mathbb R/\mathbb Z$, $\mathcal P_\theta$ is compact and has a simple leading eigenvalue $\kappa(\theta)>0$, isolated from the rest of the spectrum, which depends analytically on $\theta$. Hence the pressure $$P(\theta)=\lim_{L\to\infty}\frac1L\log\int_0^1\exp\langle\theta,T(\alpha)\rangle\,d\alpha=\log\kappa(\theta)$$ exists, is real analytic and strictly convex on $\mathbb R^2$, with $P(0)=0$, $\nabla P(0)=0$ and Hessian $\frac12 I$ at $0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:pressure`.

<a id="exact_lacunary_exponent"></a>

### Exact large deviation exponent of the complex lacunary sum over powers of two

Theorem 3.9, page 26 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the location of the minimiser in the interior of the domain of the rate function, checked numerically.

Statement. Let $e(x)=e^{2\pi i x}$, $T(\alpha)=\sum_{1\le\nu\le L}e(2^\nu\alpha)$ viewed as a point of $\mathbb R^2\cong\mathbb C$, $\mathcal A_\lambda(L)=\{\alpha\in[0,1):|T(\alpha)|\ge\lambda L\}$, $P(\theta)=\lim_{L\to\infty}\frac1L\log\int_0^1\exp\langle\theta,T(\alpha)\rangle\,d\alpha$ for $\theta\in\mathbb R^2$ (the pressure of the doubling map, which exists and is finite and real analytic), and $I(z)=\sup_{\theta\in\mathbb R^2}(\langle\theta,z\rangle-P(\theta))$. For $0<\lambda<1$ such that the minimum defining $E(\lambda)$ is attained at an interior point of the domain of $I$, $$\lim_{L\to\infty}\frac{-\log_2\operatorname{meas}\mathcal A_\lambda(L)}{L}=E(\lambda),\qquad E(\lambda)=\frac{1}{\log 2}\min_{|z|=\lambda}I(z).$$

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:pressure`.

## Chapter 4. The Circle Method, Measured

<a id="romanoff_bound_true_constants"></a>

### Romanoff lower density bound with Hardy Littlewood constants

Proposition 4.3, page 36 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Hardy and Littlewood prime pair asymptotic holding uniformly for the shifts 2^{k'}-2^k.

Statement. Let $r(n)=\#\{(p,k):p+2^k=n,\ k\ge1\}$ with $p$ prime. Assume the Hardy and Littlewood asymptotic $\#\{p\le X:p+h\text{ prime}\}\sim\mathfrak S(h)X/\log^2X$ uniformly for $h=2^{k'}-2^k$ with $k,k'\le\log_2X$, where $\mathfrak S(h)=2C_2\prod_{p\mid h,\,p>2}\frac{p-1}{p-2}$ and $C_2$ is the twin prime constant. Then $\big(\sum_{n\le X}r(n)\big)^2\big/\big(X\sum_{n\le X}r(n)^2\big)$ tends to $\frac{1}{\log2+2C_2\bar f}=0.30767$, where $\bar f=1.93668$ is the mean over $d$ of $f(d)=\prod_{p\mid2^d-1}\frac{p-1}{p-2}$. By the Cauchy and Schwarz inequality this quantity is a lower bound for the proportion of $n\le X$ with $r(n)>0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:romanoffcs`.

<a id="no_covering_obstruction_two_primes"></a>

### No covering congruence obstruction for sums of two primes

Proposition 4.4, page 37 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $m\ge1$ and let $n$ be even. Then $n$ is congruent modulo $m$ to $p+q$ for some primes $p,q$ not dividing $m$. In particular no system of congruences can make $N-2^k$ fail to be a sum of two primes for every $k$ by divisibility alone.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:nocover`.

## Chapter 7. Linnik's Arithmetic of Probability Laws and $\Xi$

<a id="xi_is_entire_ridge_function"></a>

### The Riemann xi function is an entire ridge function

Proposition 7.4, page 57 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\Xi(t)=\xi(\tfrac12+it)$ with $\xi(s)=\tfrac12 s(s-1)\pi^{-s/2}\Gamma(s/2)\zeta(s)$. Then $\varphi=\Xi/\Xi(0)$ is an entire ridge function of order one and maximal type, that is, $|\varphi(\tau+i\eta)|\le\varphi(i\eta)$ for all real $\tau,\eta$. Equivalently, $|\xi(\sigma+i\tau)|\le\xi(\sigma)$ for all real $\sigma,\tau$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:ridge`.

<a id="gamma_components_of_a_ggc"></a>

### Gamma and exponential components of a generalised gamma convolution

Lemma 7.6, page 59 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $Y$ be a generalised gamma convolution with Thorin measure $\mu$ of total mass $M=\mu(0,\infty)\in(0,\infty]$, and let $k(x)=\int e^{-tx}\mu(dt)$, so that the L\'evy measure of $Y$ is $k(x)\,dx/x$. (1) For every $0<m<M$ there is $b>0$ such that the gamma law $\mathrm{Gamma}(m,b)$ is a component of the law of $Y$. (2) If $M=1$ and $m_1=\int t\,\mu(dt)<\infty$, there is $b>0$ such that the exponential law $\mathrm{Exp}(b)$ is a component of the law of $Y$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lem:gammacomp`.

<a id="ggc_outside_i0"></a>

### Generalised gamma convolutions with large Thorin mass have indecomposable components

Theorem 7.7, page 60 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\mathrm{I}_0$ be the class of laws with no indecomposable components. A generalised gamma convolution (GGC) lies outside $\mathrm{I}_0$ if its Thorin measure has total mass greater than one, or total mass one and finite first moment, or an atom of mass at least one. In particular (a) under the Riemann hypothesis the reciprocal law $X_{\mathrm{RH}}$, with Laplace transform $\xi(\tfrac12)/\xi(\tfrac12+\sqrt s)=\prod_k(1+s/\gamma_k^2)^{-1}$ over the zeros $\gamma_k$ of $\Xi$ with positive real part, lies outside $\mathrm{I}_0$; (b) unconditionally, if $\xi(\tfrac12)/\xi(\tfrac12+\sqrt s)$ is the Laplace transform of a GGC, then that GGC lies outside $\mathrm{I}_0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:notI0`.

<a id="reduction_to_gamma_laws"></a>

### Reduction of the I0 question for GGC to gamma laws

Corollary 7.8, page 60 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\mathrm{I}_0$ be the class of laws with no indecomposable components and $m^*=\inf\{m>0:\mathrm{Gamma}(m)\notin\mathrm{I}_0\}$. Then $m^*\le1$, $\mathrm{Gamma}(m)\notin\mathrm{I}_0$ for every $m>m^*$, and every generalised gamma convolution with Thorin mass $M>m^*$ lies outside $\mathrm{I}_0$. In particular every nondegenerate generalised gamma convolution lies outside $\mathrm{I}_0$ if and only if $m^*=0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `cor:mstar`.

<a id="polya_law_components_as_zero_splittings"></a>

### Components of the Polya law as splittings of the zeros

Proposition 7.11, page 63 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann hypothesis.

Statement. Let the Polya law be the law with characteristic function $\varphi(t)=\Xi(t)/\Xi(0)$, where $\Xi(t)=\xi(\tfrac12+it)$, and for a set $A$ of positive ordinates of zeros of $\Xi$ let $\varphi_A(t)=\prod_{\gamma\in A}(1-t^2/\gamma^2)$ and let $A^c$ be the complementary set of ordinates. Assume the Riemann hypothesis. Then, up to a translation, the components of the Polya law are exactly the laws with characteristic function $\varphi_A$, where $A$ is a set of positive ordinates (with multiplicities at most those of the zeros) such that $\varphi_A$ and $\varphi_{A^c}$ are both positive definite, and the complementary factor is then $\varphi_{A^c}$. The Polya law is the convolution of the laws with characteristic functions $\varphi_A$ and $\varphi_{A^c}$ exactly when both are positive definite.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:polyacomp`.

<a id="polya_components_entire_order_one"></a>

### Components of the Polya law have entire characteristic functions of order at most one

Lemma 7.12, page 64 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let the Polya law be the law with characteristic function $\varphi(t)=\Xi(t)/\Xi(0)$, where $\Xi(t)=\xi(\tfrac12+it)$. Every component of the Polya law has an entire characteristic function of order at most one.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lem:polyaorder`.

<a id="polya_law_no_infinitely_divisible_component"></a>

### The Polya law has no infinitely divisible component

Theorem 7.13, page 65 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. The Polya law, the law with characteristic function $\Xi(t)/\Xi(0)$ with $\Xi(t)=\xi(\tfrac12+it)$, has no nondegenerate infinitely divisible component. In particular it has no normal, Poisson, gamma, stable or Linnik component, and no component of any of these types convolved with another law.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:polyanoID`.

<a id="adding_one_zero_criterion"></a>

### Exact criterion for adding one zero to a Polya type product

Theorem 7.14, page 66 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $B$ be a set of positive ordinates such that $\varphi_B(t)=\prod_{\gamma\in B}(1-t^2/\gamma^2)$ is a characteristic function with $\int t^2|\varphi_B(t)|\,dt<\infty$ and a positive density $p_B$, and let $a>0$ not be in $B$. Then $\varphi_{B\cup\{a\}}$ is a characteristic function if and only if $a^2\ge K_B:=\sup_{u\in\mathbb R}\big(-p_B''(u)/p_B(u)\big)$. Moreover $K_B\ge\kappa_B:=-p_B''(0)/p_B(0)=\int t^2\varphi_B(t)\,dt\big/\int\varphi_B(t)\,dt$, so $a^2\ge\kappa_B$ is necessary.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:addzero`.

## Chapter 8. Latent Structures for $\Xi$ and Zeta

<a id="chebyshev_statistic_of_xi"></a>

### The Chebyshev statistic of xi and its symmetry

Theorem 8.13, page 79 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. With $G(x)=\sum_n\Lambda(n)(x/n-1)_+-x\log x+(1+\gamma_E)x$, for $x\ge1$ put $G_\xi(x)=G(x)-\log2\pi+r(x)$, $r(x)=\sum_{k\ge1}x^{-2k}/(2k(2k+1))$. Then (i) $G_\xi(x)=\sum_\rho a_\rho x^\rho$ with $a_\rho=1/(\rho(1-\rho))=a_{1-\rho}$, summed over the zeros of $\xi$. (ii) Defined by this sum for all $x>0$, $G_\xi(1/x)=G_\xi(x)/x$; equivalently $h(u)=e^{-u/2}G_\xi(e^u)$ is even in $u$. (iii) For $\mathrm{Re}\,s>1$, with $c_0=\sum_\rho a_\rho$, $\int_0^\infty G_\xi(e^u)e^{-su}du=-\frac{\xi'(s)}{\xi(s)}\frac1{s(s-1)}+\frac{c_0(2s-1)}{2s(s-1)}$. (iv) The terms removed from $G$ are those of the infinite place: $-r(x)$ is the sum over the trivial zeros and $\log 2\pi=\zeta'(0)/\zeta(0)$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lat:thm:xi`.

<a id="law_of_the_chebyshev_statistic"></a>

### Limiting law of the Chebyshev statistic of xi under RH

Theorem 8.14, page 80 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on the Riemann hypothesis.

Statement. Assume the Riemann hypothesis. Then $h(u)=e^{-u/2}G_\xi(e^u)$, for $u$ uniform on $[0,U]$, has a limiting law $\nu$ as $U\to\infty$. It has mean zero, is carried by $[-c_0,c_0]$, and if the zeros are simple its variance is $V=2\sum_{\gamma>0}a_\gamma^2=7.42\cdot10^{-5}$, $\sqrt V=0.00861$, where $a_\gamma=1/(\tfrac14+\gamma^2)$. If the positive ordinates are linearly independent over the rationals, $\nu$ is the law of $\sum_{\gamma>0}2a_\gamma\cos\Theta_\gamma$ with independent uniform phases $\Theta_\gamma$, an infinite convolution of arcsine laws. It is not normal: the first zero alone carries $67$ per cent of the variance.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lat:thm:law`.

<a id="positivity_along_the_cauchy_flow"></a>

### Positivity of the real part of the log derivative of xi and RH

Theorem 8.16, page 82 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. For $s=\sigma+it$ not a zero of $\xi$, let $u_\sigma(t)=\mathrm{Re}\,\xi'(s)/\xi(s)=\sum_\rho(\sigma-\beta)/((\sigma-\beta)^2+(t-\gamma)^2)$, with $\rho=\beta+i\gamma$ the zeros. (i) $u_\sigma(t)>0$ for every $\sigma\ge1$ and every $t$, unconditionally. (ii) The Riemann hypothesis holds if and only if $u_\sigma(t)>0$ for every $\sigma>\tfrac12$ and every $t$. (iii) If the Riemann hypothesis holds, then $u_\sigma=\pi P_{\sigma-1/2}*\mathcal N$, where $\mathcal N=\sum_\gamma\delta_\gamma$ counts the ordinates and $P_\tau(t)=\tau/(\pi(\tau^2+t^2))$; in particular $u_{\sigma+\tau}=P_\tau*u_\sigma$ for $\sigma>\tfrac12$, $\tau>0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lat:thm:cauchyflow`.

<a id="stability_of_the_chebyshev_motion"></a>

### RH is equivalent to boundedness and almost periodicity of the Chebyshev statistic

Theorem 8.17, page 83 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $h(u)=e^{-u/2}G_\xi(e^u)=\sum_\rho a_\rho e^{(\rho-1/2)u}$, the observable $\sum_\rho y_\rho$ of the linear flow $\dot y_\rho=(\rho-\tfrac12)y_\rho$, $y_\rho(0)=a_\rho$. The following are equivalent. (a) The Riemann hypothesis. (b) Every exponent $\rho-\tfrac12$ is purely imaginary. (c) $h$ is bounded above on $u\ge0$. (d) $h$ is almost periodic: it is the observable $\sum_{\gamma>0}2a_\gamma\cos\theta_\gamma$ along the linear flow $\theta_\gamma\mapsto\theta_\gamma+\gamma u$ on a torus. In that case the motion returns arbitrarily near its initial state, and $\limsup h=h(0)=c_0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lat:thm:stable`.

<a id="lee_and_yang_is_thorin"></a>

### Lee and Yang property of the Polya law is the Thorin property

Theorem 8.19, page 91 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $\Phi$ be the even positive density of Polya, $\Xi(t)=\xi(\tfrac12+it)=\int_{-\infty}^\infty\Phi(u)e^{itu}\,du$, and $M(h)=\xi(\tfrac12+h)/\xi(\tfrac12)$, the moment generating function of the Polya law. The following are equivalent. (a) The Riemann hypothesis. (b) The Polya law has the property of Lee and Yang, that is, $M$ vanishes only on the imaginary axis. (c) $\varphi(s)=\log M(\sqrt s)$, $s>0$, is a Thorin Bernstein function: $\varphi(s)=\int_{(0,\infty)}\log(1+s/z)\,U(dz)$ with $U\ge0$. (d) $1/M(\sqrt s)$ is the Laplace transform of a generalized Gamma convolution. In that case $U=\sum_{\gamma>0}\delta_{\gamma^2}$ and $1/M(\sqrt s)=E\exp(-s\sum_{\gamma>0}\mathcal E_\gamma/\gamma^2)$ with independent standard exponential variables $\mathcal E_\gamma$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lxi:thm:lythorin`.

<a id="polya_cumulants_alternate_in_sign"></a>

### Cumulants of the Polya law alternate in sign at every order

Theorem 8.20, page 91 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $\kappa_{2k}=(\log\xi)^{(2k)}(\tfrac12)$ be the cumulant of order $2k$ of the Polya law. Then $(-1)^{k-1}\kappa_{2k}>0$ for every $k\ge1$. (The proof uses the computer verification of the Riemann hypothesis up to height $T_0=3\cdot10^{12}$ by Platt and Trudgian, so that every zero off the line has modulus larger than $T_0$.)

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lxi:thm:cumulants`.

<a id="truncated_systems_for_xi"></a>

### Truncated latent systems for xi and convergence of their zeros

Proposition 8.22, page 93 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. For $\mathrm{Re}\,s>-2$, $2\xi_N(s)=\Gamma(\tfrac s2+1)\pi^{-s/2}D_N(s)$ with $D_N(s)=\sum_{n\le N}n^{-s}\bigl(a_{n,N}+b_{n,N}(\tfrac s2+1)\bigr)$, where $b_{n,N}=\prod_{m\le N,\,m\ne n}(1-n^2/m^2)^{-2}>0$ and $a_{n,N}=-2b_{n,N}\sum_{m\le N,\,m\ne n}n^2/(m^2-n^2)$. As $N\to\infty$, $b_{n,N}\to4$, $a_{n,N}\to-6$, and $\xi_N\to\xi$ uniformly on compact subsets of $\mathrm{Re}\,s>-4$. Hence the zeros of $\xi_N$ in that half plane converge to the zeros of $\xi$, and in $\mathrm{Re}\,s>-2$ they are the zeros of $D_N$. Here $\xi_N$ is the moment function $s\mapsto \tfrac12E\,V_N^{s/2}$ of the truncation $V_N=\frac1\pi\sum_{n\le N}G_n/n^2$ of the random series $V=\frac1\pi\sum_{n\ge1}G_n/n^2$, with $G_n$ independent Gamma variables of shape two.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lxi:prop:trunc`.

<a id="folded_systems_for_xi"></a>

### Folded self dual finite systems converging to xi

Proposition 8.23, page 95 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $\Gamma_n(s)=(\pi n^2)^{-s/2}\Gamma(\tfrac s2,\pi n^2)$ with the incomplete Gamma function $\Gamma(w,c)=\int_c^\infty y^{w-1}e^{-y}\,dy$, and $H_N(s)=\tfrac12+\tfrac{s(s-1)}2\sum_{n\le N}[\Gamma_n(s)+\Gamma_n(1-s)]$. Then $H_N$ is entire, $H_N(s)=H_N(1-s)$, and $H_N(\tfrac12+it)$ is real for real $t$, for every $N$; and $H_N\to\xi$ uniformly on compact sets, with an error of the order of $e^{-\pi(N+1)^2}$. On the line, $H_N(\tfrac12+it)=\tfrac12-2(t^2+\tfrac14)\int_0^\infty K_N(u)\cos(tu)\,du$ with $K_N(u)=e^{u/2}\sum_{n\le N}e^{-\pi n^2e^{2u}}>0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lxi:prop:fold`.

<a id="folded_systems_finitely_many_real_zeros"></a>

### Folded systems have finitely many real zeros

Proposition 8.24, page 97 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. With $H_N$ as in the folded systems, as $t\to\infty$, $H_N(\tfrac12+it)\to c_N=\sum_{n>N}(4\pi n^2-1)e^{-\pi n^2}>0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lxi:prop:foldfinite`.

<a id="complex_gamma_weights_for_xi"></a>

### Complex Gamma weights in the folded formula for xi

Proposition 8.25, page 98 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $Q(a,y)=\Gamma(a,y)/\Gamma(a)$ with $\Gamma(a,y)=\int_y^\infty w^{a-1}e^{-w}dw$, and $c=e^{i\phi}$ with $|\phi|<\tfrac\pi2$. Put $T_n(s,c)=\pi^{-s/2}\Gamma(\tfrac s2)n^{-s}Q(\tfrac s2,\pi n^2c)$. Then for every $s$, $\xi(s)=\tfrac{s(s-1)}2\sum_{n\ge1}[T_n(s,c)+T_n(1-s,1/c)]+\tfrac s2c^{(s-1)/2}-\tfrac{s-1}2c^{s/2}$. On the line $\mathrm{Re}\,s=\tfrac12$ the two sums are complex conjugates and the last two terms are $\mathrm{Re}[\bar s\,c^{s/2}]$, so every truncation is real there.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lxi:prop:weights`.

## Chapter 9. An Off Line Zero, Seen Twice

<a id="signed_pair_law"></a>

### Signed pair law of an off line zero

Lemma 9.1, page 104 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $w=\gamma-i\delta$ with $\gamma>\delta>0$, and write $w^2=c-id$ with $c=\gamma^2-\delta^2>0$ and $d=2\gamma\delta>0$. Then $P_w(s)=\big((1+s/w^2)(1+s/\bar w^2)\big)^{-1}$ is the Laplace transform of the signed density $f_w(x)=\frac{c^2+d^2}{d}e^{-cx}\sin(dx)$, $x>0$, of total integral one, which changes sign at every $x=k\pi/d$ and has negative mass $\int f_w^-=q/(1-q)$ and total variation $\int|f_w|=(1+q)/(1-q)$, where $q=\exp(-\pi c/d)=\exp\big(-\pi(\gamma^2-\delta^2)/(2\gamma\delta)\big)$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lem:pair`.

<a id="reciprocal_law_near_positivity"></a>

### The reciprocal law is a probability law up to a negative mass of exp(-9e12)

Theorem 9.2, page 104 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\mathcal L(s)=\xi(\tfrac12)/\xi(\tfrac12+\sqrt s)=\prod_k(1+s/\gamma_k^2)^{-1}$, the product over the zeros $\gamma_k$ of $\Xi$ with positive real part. Unconditionally, $\mathcal L$ is the Laplace transform of a signed measure $\nu$ on $[0,\infty)$ of total mass one, $\nu=\nu_+*(*_j\sigma_j)$, where $\nu_+$ is the generalised gamma convolution with unit Thorin atoms at the squares of the real zeros and $\sigma_j$ runs over the signed pair laws, one for each off line pair. Its negative part satisfies $\nu^-[0,\infty)\le\frac12\big(\prod_j\frac{1+q_j}{1-q_j}-1\big)$ with $q_j\le\exp\big(-\pi(\gamma_j-\frac1{4\gamma_j})\big)$, where $\gamma_j$ is the height of the $j$th off line zero. Since the Riemann hypothesis has been verified for $0<\gamma\le H=3\cdot10^{12}$ (Platt and Trudgian 2021), $\nu^-[0,\infty)\le\exp(-9\cdot10^{12})$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:nearpos`.

<a id="thorin_cone"></a>

### Thorin atoms lie in a narrow cone

Proposition 9.3, page 107 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. There is an absolute constant $c>0$ such that every Thorin atom $w^2$ of $\mathcal L(s)=\xi(\tfrac12)/\xi(\tfrac12+\sqrt s)$ lies in the cone $|\arg w^2|\le\frac1{|\operatorname{Re}w|}\big(1-\frac{2c}{\log(|\operatorname{Re}w|+2)}\big)$, and lies on the positive axis when $|\operatorname{Re}w|\le3\cdot10^{12}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:cone`.

<a id="thorin_deuring_heilbronn"></a>

### Thorin form of the Deuring Heilbronn phenomenon

Proposition 9.4, page 107 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $1\le T\le q$ and suppose $L(s,\chi_1)$ has an exceptional zero $\beta_1$ with $\eta_1=(1-\beta_1)\log q$, so that the Thorin product of $\chi_1$ has a negative atom at distance of order $\eta_1/\log q$ from $-\frac14$. Then there are absolute constants $c_2,c_3>0$ such that every other Thorin atom $w^2$ of every character modulo $q$ with $|\operatorname{Re}w|\le T$ satisfies $|\operatorname{Im}w|\le\frac12-c_2\log(c_3/\eta_1)/\log(qT)$ and $|\arg w^2|\le2|\operatorname{Im}w|/|\operatorname{Re}w|$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:thorinDH`.

<a id="counting_off_axis_thorin_atoms"></a>

### Counting off axis Thorin atoms

Proposition 9.5, page 107 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $N_{\mathrm{off}}(\delta,T)$ be the number of conjugate pairs of off axis Thorin atoms $w^2$ of $\mathcal L$ with $|\operatorname{Re}w|\le T$ and $|\operatorname{Im}w|\ge\delta$. Then $N_{\mathrm{off}}(\delta,T)=N(\tfrac12+\delta,T)$, the number of zeros of $\zeta$ with real part at least $\frac12+\delta$ and height at most $T$, and Ingham's estimate gives $N_{\mathrm{off}}(\delta,T)\ll T^{3(1/2-\delta)/(3/2-\delta)}\log^5T$, with exponent below one for every $\delta>0$. For $\delta$ near $\frac12$ the log free zero density estimate with $q=1$ bounds $N_{\mathrm{off}}$ by $O(T^{c_1(1/2-\delta)})$ for an absolute constant $c_1$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:count`.

<a id="laguerre_margin_thorin_functional"></a>

### The Laguerre margin as a Thorin functional

Proposition 9.6, page 108 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $M(\tau)=-\frac{d^2}{d\tau^2}\log|\Xi(\tau)|$ for real $\tau$ with $\Xi(\tau)\ne0$. Unconditionally, with the sum over all zeros $w$ of $\Xi$, $M(\tau)=\sum_w\operatorname{Re}(\tau-w)^{-2}=2\operatorname{Re}\frac{d}{d\tau}\big[\tau S_U(-\tau^2)\big]$, where $S_U(s)=\sum_{\operatorname{Re}w>0}(w^2+s)^{-1}=-\frac{d}{ds}\log\mathcal L(s)$ and $\mathcal L(s)=\xi(\tfrac12)/\xi(\tfrac12+\sqrt s)$. A real zero $\gamma$ contributes $(\tau-\gamma)^{-2}+(\tau+\gamma)^{-2}>0$. An off line pair at $(\gamma,\delta)$ contributes $2\big((\tau-\gamma)^2-\delta^2\big)/\big((\tau-\gamma)^2+\delta^2\big)^2+O(\gamma^{-2})$, which equals $-2/\delta^2$ at $\tau=\gamma$. Hence the Riemann hypothesis implies $M>0$ on $\mathbb R$ away from the zeros, and an off line pair forces $M(\gamma)<0$ whenever $\delta^2<2/R(\gamma)$, where $R(\gamma)$ is the contribution of all other zeros.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:margin`.

## Chapter 10. Number Fields and Families of $L$ Functions

<a id="thorin_base_point_three_halves"></a>

### GRH for Dedekind zeta functions as the generalised gamma convolution property at base point 3/2

Theorem 10.2, page 111 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let F be a number field with completed Dedekind zeta function \xi_F(s)=s(s-1)|d_F|^{s/2}\Gamma_{\mathbb R}(s)^{r_1}\Gamma_{\mathbb C}(s)^{r_2}\zeta_F(s), where \Gamma_{\mathbb R}(s)=\pi^{-s/2}\Gamma(s/2) and \Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s), and let \Phi_F(s)=\xi_F(3/2)/\xi_F(\tfrac12+\sqrt{1+s}) for s\ge 0. Then \Phi_F is the Laplace transform of a generalised gamma convolution (GGC) if and only if every nontrivial zero of \zeta_F lies on the critical line or on the real axis. In that case the drift is b=0 and the Thorin measure is U_F=\sum_{\gamma>0}\delta_{1+\gamma^2}+m_F\,\delta_1+\sum_\beta\delta_{1-(\beta-1/2)^2}, where \gamma runs over the zeros \tfrac12+i\gamma on the line, \beta runs over the real zeros in (1/2,1), both with multiplicity, and 2m_F is the order of \xi_F at 1/2.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:A`.

<a id="grh_in_thorin_coordinates"></a>

### GRH for a number field equals a Thorin measure supported on [1, infinity)

Theorem 10.3, page 111 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let F be a number field with completed Dedekind zeta function \xi_F(s)=s(s-1)|d_F|^{s/2}\Gamma_{\mathbb R}(s)^{r_1}\Gamma_{\mathbb C}(s)^{r_2}\zeta_F(s), where (r_1,r_2) is the signature and d_F the discriminant of F, \Gamma_{\mathbb R}(s)=\pi^{-s/2}\Gamma(s/2) and \Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s), and let \Phi_F(s)=\xi_F(3/2)/\xi_F(\tfrac12+\sqrt{1+s}) for s\ge0. Then the Riemann hypothesis for the Dedekind zeta function \zeta_F holds if and only if \Phi_F is the Laplace transform of a generalised gamma convolution whose Thorin measure is carried by [1,\infty).

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:C`.

<a id="thorin_base_point_one_half"></a>

### RH with nonvanishing at the centre as the GGC property at base point 1/2

Theorem 10.4, page 111 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let F be a number field with completed Dedekind zeta function \xi_F(s)=s(s-1)|d_F|^{s/2}\Gamma_{\mathbb R}(s)^{r_1}\Gamma_{\mathbb C}(s)^{r_2}\zeta_F(s), where (r_1,r_2) is the signature and d_F the discriminant of F, \Gamma_{\mathbb R}(s)=\pi^{-s/2}\Gamma(s/2) and \Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s); let \Phi_F(s)=\xi_F(3/2)/\xi_F(\tfrac12+\sqrt{1+s}) and \mathcal L_F(s)=\xi_F(1/2)/\xi_F(\tfrac12+\sqrt s). The following are equivalent: (i) \xi_F(1/2)\ne0 and \mathcal L_F is the Laplace transform of a generalised gamma convolution; (ii) \Phi_F is the Laplace transform of a generalised gamma convolution whose Thorin measure is carried by (1,\infty); (iii) the Riemann hypothesis holds for \zeta_F and \zeta_F(1/2)\ne0.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:B`.

<a id="zero_free_half_plane_parabola"></a>

### Zero free half plane as a parabola for the Dedekind reciprocal

Lemma 10.6, page 111 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let F be a number field with completed Dedekind zeta function \xi_F(s)=s(s-1)|d_F|^{s/2}\Gamma_{\mathbb R}(s)^{r_1}\Gamma_{\mathbb C}(s)^{r_2}\zeta_F(s), where (r_1,r_2) is the signature and d_F the discriminant of F, \Gamma_{\mathbb R}(s)=\pi^{-s/2}\Gamma(s/2) and \Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s); let 0<\eta<1/2 and \Phi_F(s)=\xi_F(3/2)/\xi_F(\tfrac12+\sqrt{1+s}). Then \zeta_F has no zeros with \operatorname{Re}s>\tfrac12+\eta if and only if \Phi_F extends analytically and without zeros to the region to the right of the parabola \Pi_\eta=\{s:\operatorname{Re}(s+1)=\eta^2-(\operatorname{Im}s)^2/(4\eta^2)\}.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `lem:parabola`.

<a id="levy_decomposition_dedekind_signed"></a>

### Levy decomposition of the completed Dedekind function with a signed measure

Proposition 10.7, page 112 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let F be a number field with completed Dedekind zeta function \xi_F(s)=s(s-1)|d_F|^{s/2}\Gamma_{\mathbb R}(s)^{r_1}\Gamma_{\mathbb C}(s)^{r_2}\zeta_F(s), where (r_1,r_2) is the signature and d_F the discriminant of F, \Gamma_{\mathbb R}(s)=\pi^{-s/2}\Gamma(s/2) and \Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s); let \alpha>1, s\ge0 and \phi(x)=e^{-sx}-1+sx. Then \log\frac{\xi_F(\alpha+s)}{\xi_F(\alpha)}-s\frac{\xi_F'}{\xi_F}(\alpha)=\int_0^\infty\phi(x)e^{-\alpha x}\,\frac{\nu_F(dx)}{x}, where the signed measure is \nu_F(dx)=\Big(\frac{r_1}{1-e^{-2x}}+\frac{r_2}{1-e^{-x}}-1-e^{x}\Big)dx+\sum_{n\ge2}\Lambda_F(n)\,\delta_{\log n}(dx), and \Lambda_F(n)=\sum_{N\mathfrak p^r=n}\log N\mathfrak p\ge0 is the von Mangoldt function of F (the sum over prime ideals \mathfrak p and r\ge1).

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:levy`.

<a id="landau_type_criterion_dedekind"></a>

### A Landau type criterion for Dedekind zeta functions (after Landau)

Proposition 10.9, page 113 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let F be a number field, \psi_F(x)=\sum_{n\le x}\Lambda_F(n), and let 1/2\le\theta<1. If \psi_F(x)\ge x - Cx^{\theta} for all x\ge x_0 (for some constants C and x_0), then \zeta_F(s)\ne0 for \operatorname{Re}s>\theta.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:landau`.

<a id="grh_iff_thorin_property_cyclotomic"></a>

### GRH for Dirichlet L functions equals the Thorin property of cyclotomic Dedekind functions

Theorem 10.11, page 113 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. For a number field F let \xi_F(s)=s(s-1)|d_F|^{s/2}\Gamma_{\mathbb R}(s)^{r_1}\Gamma_{\mathbb C}(s)^{r_2}\zeta_F(s) be its completed Dedekind zeta function, where (r_1,r_2) is the signature and d_F the discriminant of F, \Gamma_{\mathbb R}(s)=\pi^{-s/2}\Gamma(s/2) and \Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s), and let F_q=\mathbb Q(e^{2\pi i/q}) be the cyclotomic field of conductor q. If for every q\ge3 the function \Phi_{F_q}(s)=\xi_{F_q}(3/2)/\xi_{F_q}(\tfrac12+\sqrt{1+s}) is the Laplace transform of a generalised gamma convolution with Thorin measure carried by [1,\infty), then the generalised Riemann hypothesis holds for every Dirichlet L function. Conversely, the generalised Riemann hypothesis for Dirichlet L functions gives this property for every abelian number field F, with Thorin measure U_F=\sum_{\gamma>0}\delta_{1+\gamma^2}+m_F\,\delta_1+\sum_\beta\delta_{1-(\beta-1/2)^2}, where \gamma runs over the ordinates of the zeros \tfrac12+i\gamma of \zeta_F on the critical line with \gamma>0, \beta over the real zeros of \zeta_F in (1/2,1), both with multiplicity, and 2m_F is the order of \xi_F at 1/2.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:GRH`.

## Chapter 11. Heath Brown's Method for Linnik's Constant

<a id="linnik_exponent_seven_thirds_half_plane"></a>

### Linnik's exponent at most 7/3 under a zero free half plane and the Chen, Gupta and Li density estimate

Proposition 11.2, page 128 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on a zero free half plane Re s > theta, for a fixed theta < 1, for all Dirichlet L functions; the zero density estimate of Theorem 1.2 of the 2025 preprint of Chen, Gupta and Li (not yet refereed), N(\sigma,T,q)\le C_\varepsilon(qT)^{\varepsilon}\big(q^{7(1-\sigma)/3}T^{2(1-\sigma)}+(qT)^{30(1-\sigma)/13}\big) uniformly in q, T\ge2 and 1/2<\sigma<1.

Statement. Assume the zero density estimate N(\sigma,T,q)\le C_\varepsilon(qT)^{\varepsilon}\big(q^{7(1-\sigma)/3}T^{2(1-\sigma)}+(qT)^{30(1-\sigma)/13}\big), uniformly in q and T\ge2 and for 1/2<\sigma<1, where N(\sigma,T,q) counts the zeros \beta+i\gamma with \beta\ge\sigma and |\gamma|\le T of all Dirichlet L functions modulo q (Theorem 1.2 of Chen, Gupta and Li, 2025 preprint). Suppose there is \theta<1 such that L(s,\chi)\ne0 for \operatorname{Re}s>\theta and every Dirichlet character \chi. Then for every \eta>0 there is q_0(\eta,\theta) such that the least prime p(q,a) congruent to a modulo q satisfies p(q,a)\le q^{7/3+\eta} for all q\ge q_0 and all a with (a,q)=1.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:ell73`.

## Chapter 12. Zeros in the Goldbach Count

<a id="goldbach_average_zero_sum_thorin_functional"></a>

### Fujii zero sum of the averaged Goldbach count as a Thorin functional

Proposition 12.3, page 137 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann hypothesis.

Statement. Assume the Riemann hypothesis. Let $U=\sum_{\gamma>0}\delta_{\gamma^2}$ be the Thorin measure (the sum of point masses at the squares of the positive ordinates of the nontrivial zeros of $\zeta$). Then for $x>1$, $-\frac{2}{x^{3/2}}\sum_\rho \frac{x^{\rho+1}}{\rho(\rho+1)}=\int_0^\infty k_x(t)\,U(dt)$, where $k_x(t)=-4\operatorname{Re}\frac{\mathrm{e}^{i\sqrt t\log x}}{(\frac12+i\sqrt t)(\frac32+i\sqrt t)}$ and $|k_x(t)|\le 4/t$, so the integral converges absolutely.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:goldthorin`.

<a id="sign_rule_one_sided_bounds"></a>

### Sign rule for one sided bounds that detect a real zero

Proposition 12.4, page 138 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let a smoothed prime sum have explicit formula $g(x)=(\mathrm{main})-\sum_\rho w(\rho)x^{\rho}+\cdots$ with $w$ real and of one sign on $(\theta,1)$, possibly after a common power of $x$ is factored out, and whose transform in $u=\log x$ continues meromorphically to $\operatorname{Re}s>\theta$ with poles only at the zeros. An upper bound $g(x)\le Cx^\theta$ excludes a real zero $\beta>\theta$ if $w(\beta)<0$, and a lower bound $g(x)\ge -Cx^\theta$ excludes it if $w(\beta)>0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:sign`.

<a id="goldbach_endpoint_term"></a>

### Endpoint term and the mean of the second order Goldbach residual

Proposition 12.6, page 140 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\Lambda$ be the von Mangoldt function, $\psi(y)=\sum_{n\le y}\Lambda(n)$, $R(y)=y-\psi(y)$, $J(x)=\int_0^xR(x-t)\,dR(t)$, let $\rho$ run over the nontrivial zeros of $\zeta$, and let $\psi_2(n)=\sum_{m+m'=n}\Lambda(m)\Lambda(m')$, $G(x)=\sum_{n\le x}\psi_2(n)$, $\psi_0(y)=\frac12(\psi(y^-)+\psi(y^+))$ and, for an integer $x\ge2$, $G_0(x)=\sum_{m\le x}\Lambda(m)\psi_0(x-m)$. Then $G_0(x)=G(x)-\frac12\psi_2(x)$, so that $J(x)=\frac12\psi_2(x)+J_0(x)$ with $J_0(x)=G_0(x)-\frac{x^2}{2}+2\sum_\rho\frac{x^{\rho+1}}{\rho(\rho+1)}+2x\log2\pi+O(1)$. Moreover, unconditionally, $\frac1X\sum_{n\le X}\frac{\psi_2(n)}{n}\to1$ as $X\to\infty$, so the endpoint term $\frac12\psi_2(x)/x$ has mean $\frac12$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:endpoint`.

<a id="goldbach_pointwise_criterion"></a>

### Pointwise lower bound on the Goldbach count implies a sum of two primes

Proposition 12.8, page 142 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\Lambda$ be the von Mangoldt function. If $n$ is even and $\psi_2(n)=\sum_{m+m'=n}\Lambda(m)\Lambda(m')>2.86\sqrt n\log n$, then $n$ is a sum of two primes.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:pointwise`.

<a id="one_sided_smoothed_goldbach_criterion"></a>

### One sided smoothed Goldbach criterion for RH

Theorem 12.11, page 148 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\Lambda$ be the von Mangoldt function, $\psi_2(n)=\sum_{m+m'=n}\Lambda(m)\Lambda(m')$ and $F(N)=\sum_{n\ge2}\psi_2(n)\mathrm{e}^{-n/N}$. Let $\frac12\le\theta<1$. (i) If $F(N)\ge N^2-CN^{1+\theta}$ for some $C>0$ and all $N\ge N_0$, then $\zeta(s)\ne0$ for $\operatorname{Re}s>\theta$. (ii) If $\zeta(s)\ne0$ for $\operatorname{Re}s>\theta$, then $F(N)=N^2+O(N^{1+\theta})$. In particular the Riemann hypothesis holds if and only if $F(N)\ge N^2-CN^{3/2}$ for some $C>0$ and all $N\ge N_0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:onesided`.

## Chapter 13. Goldbach in Arithmetic Progressions

<a id="twisted_goldbach_decomposition"></a>

### Decomposition of the twisted Goldbach count

Proposition 13.1, page 153 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\chi$ be a primitive odd Dirichlet character, $\psi(x,\chi)=\sum_{n\le x}\Lambda(n)\chi(n)$, $M_\chi(x)=\sum_{m\le x}\Lambda(m)\chi(m)\psi(x-m)$ and $R(y)=y-\psi(y)$, where $\Lambda$ is the von Mangoldt function and $\psi(y)=\sum_{n\le y}\Lambda(n)$. Then, unconditionally, $M_\chi(x)=-\sum_{\rho_\chi}\frac{x^{\rho+1}}{\rho(\rho+1)}-x\frac{L'(0,\chi)}{L(0,\chi)}-J_\chi(x)+O(\log x)$, where $J_\chi(x)=\int_0^x R(x-t)\,d\psi(t,\chi)$ and the sum is over the nontrivial zeros of $L(s,\chi)$. If $\chi$ is real, $L(\frac12,\chi)\ne0$ and GRH holds for $\chi$, then, with $\gamma$ over the positive ordinates, $\sum_{\rho_\chi}\frac{x^{\rho+1}}{\rho(\rho+1)}=2x^{3/2}\operatorname{Re}\sum_{\gamma>0}\frac{x^{i\gamma}}{(\frac12+i\gamma)(\frac32+i\gamma)}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:twist`.

<a id="balance_of_smoothed_goldbach_counts"></a>

### Balance of smoothed Goldbach counts is equivalent to GRH for a character

Theorem 13.2, page 156 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\Lambda$ be the von Mangoldt function, $\chi$ a real primitive odd Dirichlet character and $F_\chi(N)=\sum_{m,m'}\chi(m)\chi(m')\Lambda(m)\Lambda(m')\mathrm{e}^{-(m+m')/N}$. The generalized Riemann hypothesis for $L(s,\chi)$ holds if and only if $F_\chi(N)=O(N^{1+\varepsilon})$ for every $\varepsilon>0$. For $\chi_{-4}$: GRH for $L(s,\chi_{-4})$ holds if and only if the smoothed Goldbach counts of $n\equiv2$ and $n\equiv0$ modulo $4$, that is, the sums of $\Lambda(m)\Lambda(m')\mathrm{e}^{-(m+m')/N}$ over odd $m,m'$ with $n=m+m'\equiv2$, respectively $n\equiv0$, modulo $4$, differ by $O(N^{1+\varepsilon})$, although each is of size $N^2/2$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:balance`.

## Chapter 14. Three Primes in Thorin Form

<a id="ternary_decomposition"></a>

### Decomposition of the averaged ternary Goldbach count

Proposition 14.1, page 162 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\psi$ be the Chebyshev function, $R(y)=y-\psi(y)$ and $J(u)=\int_0^uR(u-t)\,dR(t)$. Let $r_3(n)=\sum_{m_1+m_2+m_3=n}\Lambda(m_1)\Lambda(m_2)\Lambda(m_3)$ and $G_3(x)=\sum_{n\le x}r_3(n)$. For $x\ge2$, unconditionally, $G_3(x)=\frac{x^3}{6}-3\sum_\rho\frac{x^{\rho+2}}{\rho(\rho+1)(\rho+2)}-\frac32x^2\log2\pi+3\int_0^xJ(u)\,du-J_3(x)+O(x)$, where $\rho$ runs over the nontrivial zeros of the Riemann zeta function and $J_3(x)=\int_0^xJ(x-t)\,dR(t)$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:ternarydecomp`.

<a id="ternary_fujii_formula"></a>

### Ternary analogue of Fujii's formula under RH

Corollary 14.2, page 162 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann hypothesis.

Statement. Assume the Riemann hypothesis. With $G_3(x)=\sum_{n\le x}\sum_{m_1+m_2+m_3=n}\Lambda(m_1)\Lambda(m_2)\Lambda(m_3)$, $G_3(x)=\frac{x^3}{6}-3\sum_\rho\frac{x^{\rho+2}}{\rho(\rho+1)(\rho+2)}+O(x^2\log^5x)$, where $\rho$ runs over the nontrivial zeros of the Riemann zeta function.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `cor:ternaryfujii`.

<a id="ternary_count_equivalent_to_rh"></a>

### The averaged ternary prime count is equivalent to RH

Theorem 14.3, page 165 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $G_3(x)=\sum_{n\le x}\sum_{m_1+m_2+m_3=n}\Lambda(m_1)\Lambda(m_2)\Lambda(m_3)$. Each of the following statements is equivalent to the Riemann hypothesis. (i) $G_3(x)=\frac{x^3}{6}+O(x^{5/2+\varepsilon})$ for every $\varepsilon>0$. (ii) $G_3(x)\le\frac{x^3}{6}+C_\varepsilon x^{5/2+\varepsilon}$ for every $\varepsilon>0$ and $x\ge1$. (iii) $G_3(x)\ge\frac{x^3}{6}-C_\varepsilon x^{5/2+\varepsilon}$ for every $\varepsilon>0$ and $x\ge1$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:ternaryequiv`.

<a id="k_prime_count_equivalent_to_rh"></a>

### A new proof of Granville's equivalence for two primes, and its extension to sums of k primes

Theorem 14.4, page 166 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $k\ge2$, $r_k(n)=\sum_{m_1+\dots+m_k=n}\Lambda(m_1)\cdots\Lambda(m_k)$ and $G_k(x)=\sum_{n\le x}r_k(n)$. Each of the following is equivalent to the Riemann hypothesis. (i) $G_k(x)=\frac{x^k}{k!}+O(x^{k-1/2+\varepsilon})$ for every $\varepsilon>0$. (ii) $G_k(x)\le\frac{x^k}{k!}+C_\varepsilon x^{k-1/2+\varepsilon}$ for every $\varepsilon>0$ and $x\ge1$. (iii) $G_k(x)\ge\frac{x^k}{k!}-C_\varepsilon x^{k-1/2+\varepsilon}$ for every $\varepsilon>0$ and $x\ge1$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:laplacek`.

## Chapter 15. Mean Squares of Goldbach Counts

<a id="mean_square_law"></a>

### Mean square law for the averaged binary and ternary Goldbach errors

Theorem 15.2, page 179 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann hypothesis; simplicity of the zeros of the Riemann zeta function.

Statement. Assume the Riemann hypothesis and that the zeros of the Riemann zeta function are simple. Let $\gamma$ run over the positive ordinates of the nontrivial zeros, let $S_U(a^2)=\sum_{\gamma>0}(\gamma^2+a^2)^{-1}$, and for a function $e$ of $u=\log x$ put $\langle|e|^2\rangle=\lim_{Y\to\infty}Y^{-1}\int_0^Y|e(u)|^2\,du$. Let $G(x)=\sum_{n\le x}\sum_{m_1+m_2=n}\Lambda(m_1)\Lambda(m_2)$ and $G_3(x)=\sum_{n\le x}\sum_{m_1+m_2+m_3=n}\Lambda(m_1)\Lambda(m_2)\Lambda(m_3)$. Then $\big\langle|(G(x)-x^2/2)/x^{3/2}|^2\big\rangle=4\big(S_U(\frac14)-S_U(\frac94)\big)=2.94527\cdot10^{-4}$ and $\big\langle|(G_3(x)-x^3/6)/x^{5/2}|^2\big\rangle=18\big(\frac{S_U(1/4)}{12}-\frac{S_U(9/4)}{8}+\frac{S_U(25/4)}{24}\big)=2.49409\cdot10^{-6}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:meansquare`.

## Chapter 16. Goldbach over $\mathbb{F}_2[t]$, Where RH Is a Theorem

<a id="ff_goldbach_computation"></a>

### Binary Goldbach over F_2[t] verified up to degree 23

Proposition 16.1, page 189 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: computed.

Statement. Every $f\in\mathbb F_2[t]$ with $4\le\deg f\le23$ and $t(t+1)\mid f$ is the sum of a prime of degree $\deg f$ and a prime of lower degree. For $\deg f=23$ the number of such representations is at least $0.990\,E(f)$, where $E(f)$ is the predicted count from the singular series, and the mean of $r/E$ over admissible $f$ is $1$ to within $5\cdot10^{-6}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:ffcomp`.

<a id="ff_exponential_sums_at_rationals"></a>

### Walsh coefficients of primes at rational characters over F_2[t]

Proposition 16.2, page 190 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $g\in\mathbb F_2[t]$ with $2\deg g\le n$ and $a$ prime to $g$, and let $u$ be the character given by the first $n$ coefficients of $a/g$. Let $\hat A$ be the Walsh transform of the indicator of primes of degree $n$ and $I_n$ the number of such primes. Then $\big|\hat A(u)-\frac{\mu(g)}{\Phi(g)}(\pm I_n)\big|\le|g|^{1/2}\frac{(\deg g-1)2^{n/2}}{n}+O\big(\frac{|g|^{1/2}2^{n/2}}{n}+\deg g\big)$, where $\Phi(g)=|(\mathbb F_2[t]/g)^\times|$, $|g|=2^{\deg g}$, and the sign is that of the leading term.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prop:ffmajor`.

## Chapter 18. The Chain to RH and the Alpöge Architecture

<a id="one_sided_criterion_on_windows"></a>

### One sided bound for the prime counting remainder on windows excludes zeros

Theorem 18.1, page 208 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $S(x)=\sum_n\Lambda(n)(x/n-1)_+$ and $G(x)=S(x)-x\log x+(1+\gamma_E)x$, with $\gamma_E$ Euler's constant and $\Lambda$ the von Mangoldt function. Let $0<\theta<1$. Suppose that for arbitrarily large $Y$ the inequality $G(x)\le x^\theta$ holds for all $x$ in $[Y,Y^{3/2}]$. Then $\zeta$ has no zero with real part greater than $\theta$. Consequently, if this holds for every $\theta>\tfrac12$, the Riemann hypothesis is true.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `chn:thm:link1`.

<a id="ledger_inequality_on_real_numbers"></a>

### The ledger, a deduction of the inequality (M) on real numbers

Theorem 18.5, page 215 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $W$ be a finite nonempty set with weights $d_w\ge1$. Let $\sigma_w\le\sigma_w^{\max}$ ($w\in W$), $P$, $M$, $G$, $\mu_*$ be real numbers, let $e_1,e_2,e_3,U\ge0$, $b>0$, $X>0$, and put $s=\sum_wd_w\sigma_w/\sum_wd_w$ and $\mathrm{sp}=\max_w\sigma_w^{\max}-s$. Assume (i) $P\le G+e_1$; (ii) $\sigma_w\ge G+\mu_*-M-e_2$ for every $w$; (iii) $\sigma_w^{\max}-\sigma_{w'}\le U$ for all $w,w'$; (iv) $\mu_*\ge s-e_3-8\,\mathrm{sp}\log(1+Xb/\mathrm{sp})-12b$, the logarithmic term being $0$ when $\mathrm{sp}=0$. Then $P-M\le e_1+e_2+e_3+8\log(1+X)(U+b)+12b$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `chn:thm:ledger`.

<a id="mean_slope_inequality_as_tail_bound"></a>

### The mean slope inequality as a tail bound for slopes of a lattice

Proposition 18.6, page 216 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the rank bound of Proposition M4 of the Rubinstein draft (a 2026 preprint explaining the announced proof of GRH); three facts on the slope filtration of a lattice that the draft cites to Stuhler and Grayson and that the book did not check.

Statement. Let $Q$ be a lattice of rank $D$ with slopes $y_1\ge\cdots\ge y_D$, counted with multiplicity, and let $y$ be one of them chosen uniformly at random, so that $\mu(Q)=\mathbb E\,y$. For maps $\beta_w$ of lattices $\Lambda_w$ of ranks $d_w$ into $Q$, with sizes at most $h_w$, let $s$ and $\mathrm{sp}$ be formed from $\sigma_w=\mu(\Lambda_w)-h_w$ as in the ledger. If the images of the maps satisfy the rank bound of Proposition M4 of the Rubinstein draft, with numbers $\eta_*\ge0$ and $0\le\delta_*<1$, then for every $\vartheta\ge0$ with $\mathrm{sp}+\vartheta>0$, $\mathbb P(y<s-\vartheta)\le\frac1{1-\delta_*}\bigl(\eta_*+\frac{4\,\mathrm{sp}}{\mathrm{sp}+\vartheta}\bigr)$, and if $y\ge s-R$ always, then $\mu(Q)\ge s-\int_0^R\mathbb P(y<s-\vartheta)\,d\vartheta$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `chn:prop:tail`.

<a id="ramp_constant_is_stieltjes_transform"></a>

### The RH constant of the ramp sum is a Stieltjes transform of the centre Thorin measure

Proposition 18.8, page 223 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on the Riemann hypothesis.

Statement. Unconditionally, the sum over the nontrivial zeros $\rho$ of $\zeta$, taken symmetrically and with multiplicity, satisfies $\sum_\rho \frac{1}{\rho(1-\rho)}=2+\gamma-\log 4\pi$, where $\gamma$ is Euler's constant. If the Riemann hypothesis holds, then $2+\gamma-\log 4\pi=S_{\mathcal T}(1/8)$, where $\mathcal T=\sum_{\gamma_\rho>0}m(\rho)\,\delta_{\gamma_\rho^2/2}$ is the centre Thorin measure of the reciprocal Xi function (atoms at $z=\gamma_\rho^2/2$ over the zeros $\rho=\frac12+i\gamma_\rho$ with $\gamma_\rho>0$, with multiplicities $m(\rho)$) and $S_{\mathcal T}(w)=\int_0^\infty \frac{\mathcal T(dz)}{z+w}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prop:stieltjes`.

<a id="ramp_band_under_rh"></a>

### Square root band for the centred ramp sum under RH

Corollary 18.9, page 223 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on the Riemann hypothesis.

Statement. Let $G(y)=\sum_{n\le y}\Lambda(n)\left(\frac yn-1\right)-y(\log y-1-\gamma)$. If the Riemann hypothesis holds, then for $y\ge1$, $|G(y)-\log 2\pi|\le S_{\mathcal T}(1/8)\sqrt y+O(y^{-2})$, where $S_{\mathcal T}(1/8)=2+\gamma-\log4\pi=0.0461914\ldots$ is the Stieltjes transform of the centre Thorin measure at $1/8$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:cor:band`.

<a id="ramp_mean_square_under_rh"></a>

### Mean square of the normalized ramp error as a Thorin moment

Proposition 18.10, page 223 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on the Riemann hypothesis; simplicity of the zeros of the Riemann zeta function (for the mean square formula only).

Statement. Let $g(u)=G(e^u)$ with $G$ the centred ramp sum $G(y)=\sum_{n\le y}\Lambda(n)(y/n-1)-y(\log y-1-\gamma)$. Assume the Riemann hypothesis. Then $e^{-u/2}(g(u)-\log2\pi)=-2\sum_{\gamma_\rho>0}m(\rho)\,\mathrm{Re}\,\frac{e^{i\gamma_\rho u}}{\rho(\rho-1)}+O(e^{-5u/2})$ with uniform absolute convergence, and $|1/(\rho(\rho-1))|=\frac{1}{1/4+\gamma_\rho^2}=\frac{1/2}{z_\rho+1/8}$ with $z_\rho=\gamma_\rho^2/2$. If in addition the zeros are simple, then $\lim_{U\to\infty}\frac1U\int_0^U e^{-u}(g(u)-\log2\pi)^2\,du=\frac12\int\frac{\mathcal T(dz)}{(z+1/8)^2}=-\frac12S_{\mathcal T}'(1/8)$, where $\mathcal T$ is the centre Thorin measure (atoms $m(\rho)$ at $\gamma_\rho^2/2$) and $S_{\mathcal T}$ its Stieltjes transform.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prop:ms`.

<a id="landau_bernstein_criterion"></a>

### Landau criterion as complete monotonicity (Bernstein form)

Proposition 18.12, page 225 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $\theta\in(0,1)$ and $C>0$, let $g(u)=G(e^u)$ be the centred ramp sum in the variable $u=\log y$, and let $\hat g(s)=\int_0^\infty g(u)e^{-su}du$ be its Laplace transform. The following are equivalent: (1) $g(u)\le Ce^{\theta u}$ for almost every $u\ge0$; (2) the function $H(s)=\frac{C}{s-\theta}-\hat g(s)$ is completely monotone on $(\theta,\infty)$, that is $(-1)^kH^{(k)}(s)\ge0$ for all $k\ge0$ and $s>\theta$. Either condition implies that $\zeta(s)\ne0$ for $\mathrm{Re}\,s>\theta$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prop:bernstein`.

<a id="pringsheim_as_finite_field_landau"></a>

### Pringsheim as finite field Landau

Proposition 18.14, page 229 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $\alpha_1,\dots,\alpha_{2g}$ be the inverse roots of the numerator of the zeta function of a curve over $\mathbb F_q$, so that $N_n=q^n+1-\sum_i\alpha_i^n$ counts points over $\mathbb F_{q^n}$. Suppose that for some $C$ and all $n\ge1$, $N_n\le q^n+1+Cq^{n/2}$, equivalently $a_n:=\sum_i\alpha_i^n+Cq^{n/2}\ge0$. Then either $\max_i|\alpha_i|\le\sqrt q$, or the maximum modulus is attained at a real positive $\alpha_i$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prop:pring`.

<a id="leakage_for_positive_families"></a>

### Open problem, leakage control for positive families of Dirichlet characters

Open Problem 18.21, page 231 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: open.

Statement. Extend the leakage control theorem to a positive family $F$ of Dirichlet characters without a uniform height below which the zeros of every $L(s,\chi)$, $\chi\in F$, are known to lie on the critical line. The difficulty is the sign of $A_k(\beta)$ when some $L(s,\chi)$ has complex zeros of small height. For two sided bounds on the windows the question is settled (a two sided lemma needs no verified height and applies to each $L(s,\chi)$ separately, real zeros included); what remains open is the one sided case, and uniformity in the conductor.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prob:family`.

<a id="windowed_thorin_density_forms"></a>

### Fourier and Thorin forms of the windowed Thorin density

Proposition 18.24, page 232 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $\beta>1$ and $k\ge1$, let $g(u)=G(e^u)$ be the centred ramp sum, $A_k(s)=\int_0^\infty g(u)\frac{u^k}{k!}e^{-su}du$, and let $U_{k,\beta}(z)=\frac1{\pi\sqrt{2z}}\int_0^\infty2\sin^2\big(u\sqrt{z/2}\big)g(u)\frac{u^k}{k!}e^{-\beta u}du$ for $z>0$. Then (1) $\pi\sqrt{2z}\,U_{k,\beta}(z)=A_k(\beta)-\mathrm{Re}\,A_k\big(\beta+i\sqrt{2z}\big)$; (2) for $w>0$, $\int_0^\infty\log\big(1+\frac{w^2}{2z}\big)U_{k,\beta}(z)\,dz=\Phi_k(w)$, where $\Phi_k(w)=\frac1k\big[A_{k-1}(\beta+w)-A_{k-1}(\beta)-wA_{k-1}'(\beta)\big]$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prop:wform`.

<a id="windowed_positivity_transports"></a>

### Positivity on a window transports to the windowed Thorin density

Proposition 18.25, page 233 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $m$ be a signed measure on $[0,\infty)$ with $\int u^ke^{-\beta u}\,d|m|(u)<\infty$, and let $W$ be an interval on which $m\ge0$. Put $U^m_{k,\beta}(z)=\frac1{\pi\sqrt{2z}}\int2\sin^2\big(u\sqrt{z/2}\big)\frac{u^k}{k!}e^{-\beta u}\,dm(u)$. Then for every $z>0$, $U^m_{k,\beta}(z)\ge-\frac{2}{\pi\sqrt{2z}}\int_{[0,\infty)\setminus W}\frac{u^k}{k!}e^{-\beta u}\,dm^-(u)$, where $m^-$ is the negative part of $m$. In particular $m\ge0$ everywhere gives $U^m_{k,\beta}\ge0$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:prop:wpos`.

<a id="windowed_envelope_growth"></a>

### Exact exponential growth rate of the windowed Thorin envelope

Theorem 18.26, page 233 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Fix $\beta>1$. Let $\Theta=\sup_\rho\mathrm{Re}\,\rho\in[\frac12,1]$ over the nontrivial zeros of $\zeta$, let $R_\rho=1/(\rho(1-\rho))$, and let $\mathcal U_k=\sup_{z>0}\big|\pi\sqrt{2z}\,U_{k,\beta}(z)-A_k(\beta)\big|=\sup_{\xi>0}|\mathrm{Re}\,A_k(\beta+i\xi)|$ be the windowed Thorin envelope of the centred ramp sum. (1) For all $k\ge0$, $\mathcal U_k\le C_\beta(\beta-\Theta)^{-(k+1)}$ with $C_\beta=\log2\pi+\sum_\rho|R_\rho|+1$. (2) For every zero $\rho_0$ and every $\varepsilon\in(0,\mathrm{Re}\,\rho_0)$ there are $c>0$ and $k_0$ such that $\mathcal U_k\ge c(\beta-\mathrm{Re}\,\rho_0+\varepsilon)^{-(k+1)}$ for all $k\ge k_0$. Consequently $\lim_{k\to\infty}\mathcal U_k^{1/k}=1/(\beta-\Theta)$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:thm:growth`.

<a id="windowed_thorin_criterion"></a>

### Windowed Thorin criterion for zeta zero free half planes

Corollary 18.27, page 234 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Fix $\beta>1$ and $\theta\in[\frac12,1)$, and let $\mathcal U_k$ be the windowed Thorin envelope of the centred ramp sum at level $\beta$. Suppose there are $k_j\to\infty$ such that for every $\eta>0$, $\mathcal U_{k_j}\le C_\eta e^{\eta k_j}(\beta-\theta)^{-k_j}$. Then $\zeta(s)\ne0$ for $\mathrm{Re}\,s>\theta$. With $\theta=\frac12$ this is the Riemann hypothesis. Conversely, the Riemann hypothesis gives $\mathcal U_k\le C_\beta(\beta-\frac12)^{-(k+1)}$ for every $k$, with $C_\beta=\log2\pi+\sum_\rho|1/(\rho(1-\rho))|+1$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:cor:criterion`.

<a id="windowed_density_recovers_zero_atoms"></a>

### Windowed Thorin densities recover the atoms of the centre Thorin measure

Theorem 18.28, page 235 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on the Riemann hypothesis.

Statement. Assume the Riemann hypothesis and put $d=\beta-\frac12$ with $\beta>1$. For every $z>0$, $\lim_{k\to\infty}d^{k+1}\,\pi\sqrt{2z}\,U_{k,\beta}(z)$ equals $-\frac{m(\rho)/2}{z+1/8}$ if $z=\gamma_\rho^2/2$ for a zero $\rho=\frac12+i\gamma_\rho$ with $\gamma_\rho>0$ and multiplicity $m(\rho)$, and equals $0$ otherwise, where $U_{k,\beta}(z)=\frac1{\pi\sqrt{2z}}\int_0^\infty2\sin^2\big(u\sqrt{z/2}\big)g(u)\frac{u^k}{k!}e^{-\beta u}du$ is the windowed Thorin density of the centred ramp sum $g(u)=G(e^u)$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:thm:recovery`.

<a id="leakage_control"></a>

### Leakage control for the windowed Thorin envelope

Theorem 18.31, page 238 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let $g(u)=G(e^u)$ be the centred ramp sum, $\theta\in[\frac12,1)$, $\delta>0$, $C>0$, and $c(\delta)=\min\{I((1+\delta)^{-1/2}),I((1+\delta)^{1/2})\}$ with $I(x)=x-1-\log x$. Let $T\ge\gamma_1=14.1347\ldots$ be a height below which every zero of $\zeta$ is known to lie on the critical line, and let $\beta>1$ satisfy $\beta\ge1+\frac{1-\theta}{e^{c(\delta)}-1}$ and $(\beta-1)^2+T^2>(\beta-\theta)^2$. Suppose $g(u)\le Ce^{\theta u}$ for all $u\in W=[L,(1+\delta)L]$. Put $n=\lceil(\beta-1)\sqrt{1+\delta}\,L\rceil$ and $k=n-1$. Then $\mathcal U_k\le\sup_{t\in\mathbb R}|A_k(\beta+it)|\le K(\beta-\theta)^{-n}$, where $K$ depends only on $\beta$, $\delta$, $\theta$ and $C$, and not on $L$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:thm:leak`.

<a id="localized_landau_zeta_thorin_form"></a>

### A new proof, in Thorin form, of the localized Landau theorem for zeta

Corollary 18.32, page 238 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\theta\in[\frac12,1)$ and $\delta>0$ be such that the conditions $\beta\ge1+\frac{1-\theta}{e^{c(\delta)}-1}$ and $(\beta-1)^2+T^2>(\beta-\theta)^2$ have a solution $\beta>1$, where $c(\delta)=\min\{I((1+\delta)^{-1/2}),I((1+\delta)^{1/2})\}$, $I(x)=x-1-\log x$, and $T\ge14.1347\ldots$ is a height below which all zeros of $\zeta$ lie on the critical line. If for some $C$ there are arbitrarily large $L$ with $g(u)\le Ce^{\theta u}$ on $[L,(1+\delta)L]$, where $g(u)=G(e^u)$ is the centred ramp sum, then $\zeta(s)\ne0$ for $\mathrm{Re}\,s>\theta$. Equivalently, if $\zeta$ has a zero with real part greater than $\theta$, then for every $C$ there is $L_0$ such that every window $[L,(1+\delta)L]$ with $L\ge L_0$ contains a point with $g(u)>Ce^{\theta u}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `A:cor:landau`.

## Chapter 19. The Problem after 2026: Overview, Questions and Progress

<a id="dyadic_transfer_operator_bessel_matrix"></a>

### Transfer operator of the dyadic cosine sum has a Bessel matrix

Proposition 19.8, page 256 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $\lambda\ge0$, let $\theta$ be a phase, let $w(y)=\exp(\lambda\cos(2\pi y-\theta))$ and let $(\mathcal L f)(x)=\frac12\sum_{2y\equiv x \pmod 1}w(y)f(y)$. In the basis $e(nx)=e^{2\pi i n x}$, $n\in\mathbb Z$, the operator $\mathcal L$ has the matrix $M_{n,m}=I_{2n-m}(\lambda)e^{-i(2n-m)\theta}$, where $I_k$ is the modified Bessel function of the first kind.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:matrix`.

<a id="k7_threshold_minor_arc_exponent"></a>

### Minor arc exponent needed for seven powers of 2 with the 2026 sieve constant

Proposition 19.9, page 258 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the unrefereed 2026 preprint of Johnston and Trudgian giving the prime pair sieve constant C_1=6.7814 (building on Lichtman).

Statement. With the prime pair sieve constant $C_1=6.7814$, the Pintz and Ruzsa criterion certifies $K=7$ powers of 2 as soon as $c_1<0.78879$, that is, as soon as the minor arc bound $S(\alpha)\ll N^{\sigma+\varepsilon}$ holds with $\sigma<0.7995$. With $\log P/\log N=2/5$ in place of $4/9$ the threshold is $\sigma<0.7990$. With $\log P/\log N=4/9$ the criterion certifies $K=6$ as soon as $c_1<0.7422$, that is, $\sigma<0.7671$; with $2/5$ the thresholds are $c_1<0.7414$ and $\sigma<0.7665$. The thresholds are numerical evaluations of the criterion.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:sigstar`.

<a id="dyadic_bias_series_positive_terms"></a>

### Exact positive series for the dyadic constant A(k)

Proposition 19.10, page 259 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the exchange of the limit in L with the sum over d in the derivation, which the book states it has not justified.

Statement. For every $k\ge1$, $A(k)=\sum_{e>1,\ e\text{ odd, squarefree}}\pi_k(e)/\varphi(e)^2$, where $\varphi$ is Euler's function, and every term is positive. Here, for odd $e$, $H_e$ is the subgroup of $(\mathbb Z/e\mathbb Z)^{*}$ generated by $2$, of order $\epsilon(e)$, $\widehat h_e(t)=\frac1{\epsilon(e)}\sum_{h\in H_e}e(th/e)$ with $e(x)=e^{2\pi i x}$, and $\pi_k(e)=\sum_{t\in(\mathbb Z/e\mathbb Z)^{*}}|\widehat h_e(t)|^{2k}$. The constant $A(k)$ is the excess of the second moment of the number of representations $n=p+2^{\nu_1}+\cdots+2^{\nu_k}$ over its conjectured main term, as defined in the book through the singular series for prime pairs.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:Aseries`.

<a id="dyadic_pressure_not_infinitely_divisible"></a>

### The pressure of the dyadic cosine sum is not the exponent of an infinitely divisible law

Proposition 19.11, page 263 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let $S_L=\sum_{\nu=1}^{L}\cos(2\pi 2^{\nu}x)$ with $x$ uniform on $[0,1]$ and let $P(\lambda)=\lim_{L\to\infty}L^{-1}\log\mathbb E\,e^{\lambda S_L}$ for real $\lambda$. There is no infinitely divisible law $\mu$ on $\mathbb R$ with $\int e^{\lambda x}\mu(dx)=e^{P(\lambda)}$ for all real $\lambda$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:twosided`.

<a id="dyadic_pressure_upward_not_bernstein"></a>

### Upward one sided exponent of the dyadic sum is not a Bernstein function

Proposition 19.12, page 263 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. With $P$ the pressure of the dyadic cosine sum as above, let $\varphi(s)=s-P(s)$ for $s\ge0$. Then $\varphi$ is bounded by $\log2$ and $\varphi'''(0)=-3/4$. Hence $\varphi$ is not a Bernstein function, and in particular not a Thorin Bernstein function.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:up`.

<a id="dyadic_pressure_downward_not_bernstein"></a>

### Downward one sided exponent of the dyadic sum fails the Bernstein test (computed)

Proposition 19.13, page 263 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: computed.

Statement. Let $\psi(s)=s-P(-s)$ for $s\ge0$, with $P$ the pressure of the dyadic cosine sum. The forward differences $(-1)^{n-1}\Delta_h^n\psi$ with step $h=1/2$ are positive for $n=1,2,3,4$ on $[0,11]$, and negative for $n=5$ at $s=5/2$, where $\Delta_h^5\psi=-2.66\times10^{-5}$. Hence $\psi$ is not a Bernstein function. The values were computed numerically (40 digit arithmetic, confirmed in double precision), not proved.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:down`.

## Chapter 20. The Linnik Goldbach Problem after the Dirichlet GRH

<a id="laplace_form_of_the_remainder"></a>

### Laplace form of the prime power remainder

Proposition 20.3, page 269 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let d be a prime with d congruent to 7 modulo 8, chi_d the Legendre symbol modulo d, q a positive integer, and lambda_q(n) = 1_{n \equiv 1 (q)} \Lambda(n) (1 - \chi_d(n)). Put E_q(t) = \sum_{n \le t} \lambda_q(n) - t/\varphi(q), let G_q(s) be the combination of logarithmic derivatives of L(s, \psi \chi_d) and L(s, \psi), \psi running over the characters modulo q, that satisfies G_q(s) = s \int_1^\infty E_q(t) t^{-s-1} dt, and let c_q = G_q(1). Let R_q(y) = \sum_{n \le y} \lambda_q(n) (1/n - 1/y) - (\log y)/\varphi(q) - c_q, so that R_q(y) = \int_1^y E_q(t) t^{-2} dt - c_q, and let r(u) = R_q(e^u). Then for \Re s > 0, \int_0^\infty r(u) e^{-su} du = \frac{1}{s} \Bigl( \frac{G_q(1+s)}{1+s} - G_q(1) \Bigr).

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:laplace`.

<a id="signed_landau_lemma"></a>

### Signed Landau lemma

Theorem 20.4, page 269 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let G(w) = \int_1^\infty g(y) y^{-w} dy converge for \Re w > 1, with g locally bounded, and suppose G continues meromorphically to \Re w > \beta_*, analytic on [1, \infty), with only simple poles, at points z, with residues r(z). Let \beta_* < \beta < 1. If g(y) \le y^{\beta - 1} for all large y, and r(u) \ge 0 at every real pole u in (\beta, 1), then G is analytic in \Re w > \beta; in particular r(z) = 0 at every z with \Re z > \beta.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:signedlandau`.

<a id="square_root_scale_is_sharp"></a>

### The square root scale of the one sided remainder is sharp

Proposition 20.5, page 270 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Fix a prime d (as in the definition of the remainder R_q of the Laplace form result) and 0 < \beta < 1/2. Suppose that no L(s, \psi \chi_d), with \psi a character modulo q, vanishes on the real segment [\beta, 1), and that some zero \rho with \Re \rho = 1/2 has N(\rho) > N_d(\rho), where N(\rho) and N_d(\rho) are the multiplicities of \rho as a zero of the functions L(s, \psi) and L(s, \psi \chi_d) respectively, summed over the characters \psi modulo q. Then R_q(y) > y^{\beta - 1} for arbitrarily large y.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:sharpR`.

<a id="two_primes_and_six_powers_of_two"></a>

### Two primes and six powers of 2 under the Dirichlet GRH

Theorem 20.7, page 271 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the announced and unrefereed proof of the Riemann Hypothesis for every Dirichlet L function by Alpoge and Claude (2026); the 2026 preprint of Johnston and Trudgian (Theorem on six powers of 2 under GRH), as stated, including its use of Lemma 1 of Pintz and Ruzsa.

Statement. Assume the Riemann Hypothesis for every Dirichlet L function, and assume that the theorem of the 2026 preprint of Johnston and Trudgian (six powers of 2 under that hypothesis) holds as stated, including its use of Lemma 1 of Pintz and Ruzsa. Then every sufficiently large even integer is the sum of two primes and six powers of 2.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:K6`.

<a id="linnik_type_input_prime_in_progression"></a>

### A Linnik type input for primes in the class 1 modulo Q

Lemma 20.8, page 272 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. There are absolute constants L, c > 0 such that, if \mathcal Q \ge 2, y \ge \mathcal Q^L and 0 < \theta \le 1 with y^\theta \ge \mathcal Q (\log y)^3, then for large y there is a prime p \equiv 1 \pmod{\mathcal Q} with y < p \le y^{1+\theta}.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:lem:linniktype`.

<a id="thorin_positivity_equivalent_to_rh"></a>

### Riemann Hypothesis equivalent to Thorin positivity of the compensated reciprocal of xi

Theorem 20.17, page 281 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let \xi(s) = s(s-1) \pi^{-s/2} \Gamma(s/2) \zeta(s), and for \alpha > 1/2 let \phi_\alpha(u) = \frac{\xi(\alpha)}{\xi(\alpha + \sqrt{2u})} \exp\bigl(\sqrt{2u}\, \xi'(\alpha)/\xi(\alpha)\bigr) and U_\alpha(z) = \frac{1}{\pi t} \bigl[ \Re \frac{\xi'}{\xi}(\alpha + it) - \frac{\xi'}{\xi}(\alpha) \bigr] with t = \sqrt{2z}. The following are equivalent: the Riemann Hypothesis; for every \alpha in (1/2, 2] the function \phi_\alpha is the Laplace transform of a generalized gamma convolution with Thorin density U_\alpha; for every \alpha in (1/2, 2] and every real t, \Re \frac{\xi'}{\xi}(\alpha + it) \ge \frac{\xi'}{\xi}(\alpha).

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:thorinRH`.

<a id="xi_is_ggc_after_dirichlet_grh"></a>

### The compensated reciprocal of xi is a generalized gamma convolution

Corollary 20.18, page 281 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the announced and unrefereed proof of the Riemann Hypothesis for every Dirichlet L function by Alpoge and Claude (2026), of which only the Riemann Hypothesis for zeta is used.

Statement. Assume the Riemann Hypothesis for every Dirichlet L function (here the announced proof of Alpoge and Claude, which contains the Riemann Hypothesis). For every \alpha in (1/2, 2], the compensated reciprocal \phi_\alpha(u) = \frac{\xi(\alpha)}{\xi(\alpha + \sqrt{2u})} \exp(\sqrt{2u}\, \xi'(\alpha)/\xi(\alpha)) of the completed zeta function \xi is the Laplace transform of a generalized gamma convolution. The Thorin abscissa of \xi is 1/2.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:cor:xiGGC`.

<a id="thorin_positivity_fails_for_dirichlet_l"></a>

### Failure of Thorin positivity for completed Dirichlet L functions

Proposition 20.19, page 282 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann Hypothesis for the Dirichlet L function L(s, \chi) in part (i) (zeros on the critical line, from the announced proof of GRH), while parts (ii) and (iii) are numerical computations.

Statement. For a real primitive character \chi of conductor q and parity a in {0, 1}, let \Lambda(s, \chi) = (q/\pi)^{s/2} \Gamma((s+a)/2) L(s, \chi), and say that the criterion (c_\chi) holds at level \alpha if D_\chi(t) = \Re \frac{\Lambda'}{\Lambda}(\alpha + it, \chi) - \frac{\Lambda'}{\Lambda}(\alpha, \chi) \ge 0 for all real t. (i) If L(1/2, \chi) = 0, then (c_\chi) fails at every level \alpha close enough to 1/2. (ii) For \chi = \chi_{-67} and \chi = \chi_{-163}, (c_\chi) fails at level \alpha = 2 near t = 0, with D_\chi''(0) = -0.258 and -0.804. For \chi_{-19} and \chi_{-43} it fails at levels \alpha = 0.75, 1.5 and 2, away from t = 0. (iii) For the four fields K = Q(\sqrt{-d}), d = 19, 43, 67, 163, the criterion fails at level 2 for the Dedekind zeta function \zeta_K = \zeta L(\cdot, \chi) as well.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:chowla`.

<a id="goldbach_averages_measure_depth"></a>

### Goldbach averages measure the zero free half plane of zeta

Theorem 20.20, page 289 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let k \ge 2 and 1/2 \le \theta < 1, let r_k(n) = \sum_{m_1 + \cdots + m_k = n} \Lambda(m_1) \cdots \Lambda(m_k) and G_k(x) = \sum_{n \le x} r_k(n). The following are equivalent: (i) \zeta(s) \ne 0 for \Re s > \theta; (ii) G_k(x) \le x^k/k! + C_\varepsilon x^{k - 1 + \theta + \varepsilon} for every \varepsilon > 0 and x \ge 1; (iii) G_k(x) \ge x^k/k! - C_\varepsilon x^{k - 1 + \theta + \varepsilon} for every \varepsilon > 0 and x \ge 1.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `thm:gradedk`.

## Chapter 21. The Twisted Chebyshev Inequality and Linnik's Problems

<a id="inert_constant_mertens_for_inert_primes"></a>

### The inert constant, a Mertens theorem for primes inert in an imaginary quadratic field

Proposition 21.1, page 294 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let K be an imaginary quadratic field of discriminant D with character \chi = \chi_K, and for a prime p let v_p(j!) be the p adic valuation of j!. Then \sum_{\chi(p) = -1} \bigl( v_p(j!) - \frac{j-1}{p^2 - 1} \bigr) \log p = \frac12 \log j! + C_K j + o(j), where C_K = \frac12 \bigl( \frac{L'}{L}(1, \chi) - \sum_{p \mid D} \frac{\log p}{p - 1} \bigr).

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:tCK`.

<a id="frobenius_divisibility_forces_growth"></a>

### Frobenius divisibility forces growth of the derivatives of a theta function

Theorem 21.2, page 294 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let K be an imaginary quadratic field of class number one, and let f be an entire function with |f(z)| \le C e^{\tau |z|^2} whose derivatives f^{(j)}(0) are integers of K, with f^{(j)}(0) \ne 0 for infinitely many j and the Frobenius rate v_p(f^{(j)}(0)) \ge v_p(j!) - j/(p^2-1) at every prime p inert in K. Then \frac12 \log 2\tau \ge C_K, where C_K is the inert constant of the preceding result.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:tforce`.

<a id="period_cancels_in_twisted_chebyshev"></a>

### The period of the curve cancels the twisted constant

Proposition 21.3, page 295 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. For an imaginary quadratic field K of class number one and discriminant D, and the normalised model of the authors' draft (with N the norm parameter of that model), \frac12 \log 2\tau - C_K = \frac12 \log N + g_D, where g_D = \frac12 \log \frac{|D|}{2 \pi e^\gamma} + \frac12 \sum_{p \mid D} \frac{\log p}{p - 1}, \gamma is Euler's constant and C_K is the inert constant.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:tgap`.

<a id="twisted_chebyshev_dyadic_level"></a>

### The twisted Chebyshev inequality at a dyadic level

Theorem 21.4, page 295 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on the one curve normal form of the authors' unrefereed draft (proved there for K = Q(\sqrt{-d}) with d congruent to 7 modulo 8 prime).

Statement. Assume the one curve normal form of the authors' draft, proved there for K = Q(\sqrt{-d}) with d \equiv 7 \pmod 8 prime. Let \theta be the theta function of the curve with complex multiplication, \zeta a primitive q th root of unity and H_q(w) = \prod_{k<q} \theta(\zeta^k w). Take q = 2^k with \log j \le q < 2 \log j. Then for every j with H_q^{(j)}(0) \ne 0, \sum_{p \text{ inert}} \bigl( v_p(j!) - \frac{j}{p^2 - 1} \bigr) \log p \le \frac12 \log j! + \frac12 j \log\log j + \log D_j + O(j), where D_j is the denominator of H_q^{(j)}(0), which comes from the split primes and is e^{O(j)}.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:tsharp`.

<a id="twisted_chebyshev_depth_m"></a>

### The twisted Chebyshev inequality at depth m

Theorem 21.5, page 297 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: conditional on data as constructed in the Lean edition of the announced proof of the Dirichlet GRH by Alpoge and Claude, which is unrefereed.

Statement. With data as in the Lean edition of the announced proof of Alpoge and Claude, namely f = \varphi(q_0) \#\Phi_a, \#\Phi_a \le L \#\Phi_b, L = \log b, and a family of depth m with budget B \le 3 f a L^4 and index \delta \le 30 d_T f a L^4, the remainder R_{q_0} of the one sided prime count satisfies R_{q_0}(x) \le \frac{129 \varphi(q_0) L^5}{m} + |R_{q_0}(x_1)| + L |R_1(x_1)|.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:ttcm`.

<a id="exchange_rate_depth_for_half_plane"></a>

### The exchange rate between depth and a zero free half plane

Theorem 21.6, page 297 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. First stated in Polson and Sokolov (2026), Computing the Riemann Hypothesis.

Status: proved.

Statement. Let 0 < \eta \le 1/2 and q_0 = 18480. (i) If for every prime d \equiv 9239 \pmod{18480} and every large integer x there are admissible data of depth m \ge x^\eta L^{-C}, then no Dirichlet L function modulo q_0 vanishes in \Re s > 1 - \eta. (ii) Conversely, if no zero of the L functions concerned has real part above 1 - \eta, then every admissible data at a large x satisfy the inequality of depth m for every m \le x^\eta L^C / C_0. (iii) Without hypothesis the inequality of depth holds for m \le \exp\bigl( c (\log x)^{3/5} (\log\log x)^{-1/5} \bigr). Here admissible data, the depth and the constants C, C_0, c are those of the authors' draft, and L = \log b as in the depth inequality.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:trate`.

<a id="linnik_problems_graded_by_zero_free_half_plane"></a>

### Linnik's problems graded by a zero free half plane

Proposition 21.8, page 298 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the hypothesis H(theta) that no Dirichlet L function of any modulus vanishes in Re s > theta, for some 1/2 <= theta < 1; for the value 7/3 in part (i), the density estimate of Chen, Gupta and Li.

Statement. Assume H(\theta), that no Dirichlet L function of any modulus vanishes in \Re s > \theta, with 1/2 \le \theta < 1, and put \eta = 1 - \theta. (i) The least prime p \equiv a \pmod q satisfies P(a, q) \ll_\varepsilon q^{1/\eta + \varepsilon}. So Linnik's constant is at most 1/\eta; for \eta \le 3/7 the exponent 7/3 + \varepsilon holds instead, conditionally on the density estimate of Chen, Gupta and Li. (ii) The least quadratic nonresidue modulo a prime p is \ll_\varepsilon (\log p)^{1/\eta + \varepsilon}. (iii) With the major arcs of length P = N^{4/9 - \varepsilon} that are available without hypothesis, the criterion of Pintz and Ruzsa with Lichtman's sieve constant certifies seven powers of 2 as soon as \theta < 0.5217, that is \eta > 0.4783. (iv) If the major arcs may be taken of length P = \sqrt N L^{-8}, as under GRH, the criterion certifies seven powers of 2 for \eta > 0.4498 and six for \eta > 0.4821.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:tladder`.

<a id="positivity_forces_early_non_inert_prime"></a>

### Thorin positivity at level 2 forces an early prime that is not inert

Proposition 21.9, page 300 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: computed.

Statement. Let \chi be a real primitive character, and let (c_\chi) be the criterion D_\chi(t) = \Re \frac{\Lambda'}{\Lambda}(\alpha + it, \chi) - \frac{\Lambda'}{\Lambda}(\alpha, \chi) \ge 0 for all real t, where \Lambda(s, \chi) is the completed L function. If (c_\chi) holds at level \alpha = 2, then some prime p \le 23 has \chi(p) \ne -1 when \chi is odd, and some prime p \le 31 when \chi is even. The proof evaluates prime sums numerically below 10^7 with a rigorous tail bound.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:tinert`.

<a id="completed_criterion_numerical_ten_characters"></a>

### The completed Thorin criterion for the other two weights, numerically

Proposition 21.10, page 301 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: computed.

Statement. At level 2, for the ten characters of discriminant -3, -4, -7, -8, -11, -19, -23, -43, -67, -163: (i) the Thorin criterion for \zeta_K holds on the grid t = 0.25, 0.5, \ldots, 10 for exactly the six discriminants for which the criterion (c_\chi) for the character does, and fails for -19, -43, -67, -163; (ii) the criterion for the quotient \xi / \Lambda(\cdot, \chi) fails for all ten.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:tcompleted`.

<a id="limit_criterion_near_critical_line"></a>

### A limit criterion for Thorin positivity near the critical line

Proposition 21.11, page 302 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the zeros of L(s, \chi) in the critical strip lie on the critical line (the Riemann Hypothesis for L(s, \chi)).

Statement. Let \chi be a real primitive character, \Lambda(s, \chi) its completed L function, c = \alpha - 1/2, D_\chi(t) = \Re \frac{\Lambda'}{\Lambda}(\alpha + it, \chi) - \frac{\Lambda'}{\Lambda}(\alpha, \chi), and E_\chi(t) = \sum_\gamma \bigl[ (t - \gamma)^{-2} - \gamma^{-2} \bigr], the sum over the ordinates \gamma of zeros of L(s, \chi) with multiplicity. Assume that the zeros of L(s, \chi) in the critical strip lie on the line \Re s = 1/2 and that L(1/2, \chi) \ne 0. For every real t that is not an ordinate, D_\chi(t)/c \to E_\chi(t) as \alpha decreases to 1/2. Hence if E_\chi(t_0) < 0 for some t_0, then the criterion D_\chi \ge 0 fails at every level \alpha close enough to 1/2.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:tlimit`.

## Chapter 22. From Six Powers towards Goldbach: a Non Concentration Conjecture

<a id="non_concentration_conjecture"></a>

### Non concentration of the prime exponential sum on the large dyadic set

Conjecture 22.1, page 307 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: open.

Statement. Let S(\alpha) = \sum_{m \le N} \Lambda(m) e(m\alpha), G(\alpha) = \sum_{\nu \le L} e(2^\nu \alpha) with L = \lfloor \log N / \log 2 \rfloor, let \mathfrak m be the minor arcs of the dissection of Pintz and Ruzsa, and for 0 < c < 1 let F_c = \{ \alpha \in \mathfrak m : |G(\alpha)| \ge cL \}. For every fixed c in (0, 1) there is \kappa = \kappa(c) > 0 such that, for all large N, \int_{F_c} |S(\alpha)|^2 d\alpha \le N^{1 - \kappa}.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:conj:nc`.

<a id="non_concentration_gives_three_powers_of_two"></a>

### Non concentration implies three powers of 2 with known sieve constants

Theorem 22.2, page 308 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the non concentration conjecture of the book (the integral of |S|^2 over the set F_c where the dyadic sum is large is at most N^(1 - kappa) for every fixed c); the dissection of Pintz and Ruzsa, whose major arcs of length sqrt(N) L^(-8) rest on the Dirichlet GRH.

Statement. Assume the non concentration conjecture, in the dissection of Pintz and Ruzsa. Then in the first and second moment lemma of the Pintz and Ruzsa method for representing even integers as two primes and K powers of 2, the constant c_1 in the bound 2 N L^{2k} (1 + A(k) + C_2' c_1^{2k-2} + \varepsilon) may be replaced by any positive number, and: (i) K = 3 is admissible provided the sieve constant C_1 for the prime pair count satisfies C_1 < 29.5, in particular with Lichtman's value 6.7814 and already with the Bombieri Vinogradov value 8; (ii) K = 2 is admissible provided the criterion for (i, j) = (1, 1) holds, that is if C_1 < 2.856.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:ncK3`.

<a id="fourth_moment_implies_non_concentration"></a>

### A fourth moment bound for the prime sum on the minor arcs implies non concentration

Theorem 22.3, page 310 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the bound I_4(N) << N^(e + epsilon) for the fourth moment of the prime exponential sum on the minor arcs, for some 2 <= e <= 5/2; the dissection of Pintz and Ruzsa, whose major arcs of length sqrt(N) L^(-8) rest on the Dirichlet GRH.

Statement. Let I_4(N) = \int_{\mathfrak m} |S(\alpha)|^4 d\alpha, with S, G, L and the minor arcs \mathfrak m as in the non concentration conjecture, and let \Lambda(c) > 0 be the rate function with |F_c| = N^{-\Lambda(c)/\log 2 + o(1)}. Suppose I_4(N) \ll N^{e + \varepsilon} for every \varepsilon > 0, with 2 \le e \le 5/2. Then the non concentration conjecture holds for every c with \Lambda(c)/\log 2 > e - 2, and in the criterion of Pintz and Ruzsa the constant c_1 may be replaced by the level c(e) at which \Lambda(c)/\log 2 = e - 2. In particular, with Lichtman's sieve constant: (i) e = 5/2 gives c_1 = 0.7163 and six powers of 2, the claim of Johnston and Trudgian (a preprint) in the form of the six powers theorem under GRH; (ii) e < 2.442 gives five powers of 2; (iii) e < 2.300 gives four; (iv) e < 2.083 gives three.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:thm:ncfourth`.

<a id="prime_pair_identity_on_dyadic_shifts"></a>

### Mean square of the prime sum weighted by dyadic sums as prime pair counts

Proposition 22.5, page 311 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let S(\alpha) = \sum_{m \le N} \Lambda(m) e(m\alpha) and G(\alpha) = \sum_{\nu \le L} e(2^\nu \alpha). Then \int_0^1 |S|^2 |G|^{2k} d\alpha = \sum_{\nu, \mu} \psi_2(N; |h(\nu, \mu)|), where h(\nu, \mu) = \sum_{i \le k} 2^{\nu_i} - \sum_{i \le k} 2^{\mu_i}, the sum is over all \nu, \mu in {1, \ldots, L}^k, \psi_2(N; h) = \sum_{m \le N - h} \Lambda(m) \Lambda(m + h) for h > 0, and \psi_2(N; 0) = \sum_{m \le N} \Lambda(m)^2.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:ncpairs`.

<a id="two_powers_of_two_from_average_pair_constant"></a>

### Two powers of 2 from an average constant for prime pairs at dyadic shifts

Proposition 22.7, page 312 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: proved.

Statement. Let \kappa_N be defined by \sum_{1 \le \mu < \nu \le L} \psi_2(N; 2^\nu - 2^\mu) = \kappa_N \sum_{1 \le \mu < \nu \le L} \mathfrak S(2^\nu - 2^\mu) (N - 2^\nu + 2^\mu), where \mathfrak S is the singular series of the Hardy and Littlewood prime pair conjecture. In the first and second moment lemma and the criterion of Pintz and Ruzsa the sieve constant C_1 may be replaced by 2 \limsup \kappa_N. With c_1 = 0.7163 the admissible number K of powers of 2 is then 6, 5, 4, 3, 2 when \limsup \kappa_N is below 3.79, 2.93, 2.30, 1.81, 1.43 respectively, and the last case (K = 2) needs no hypothesis on the minor arcs beyond the choice of major arcs.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:nckappa`.

<a id="every_even_two_primes_and_log_log_powers_of_two"></a>

### Every even integer as two primes and at most log2(123 log^2 n) powers of 2

Proposition 22.8, page 315 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: conditional on the Riemann Hypothesis (supplied by the announced proof of GRH of Alpoge and Claude if it holds); the 2025 preprint of Chirre and Hagen (a Goldbach number in every interval (x, x + 123 log^2 x]).

Statement. Assume the Riemann Hypothesis and the result of the preprint of Chirre and Hagen. Then every even integer n \ge 4 is the sum of two primes and at most \log_2(123 \log^2 n) distinct powers of 2 with positive exponent.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `v:prop:ncall`.

## Chapter 23. Progress and Open Problems

<a id="thorin_margin_unconditional_background_bound"></a>

### Bounding the background of the Laguerre margin without RH

Open Problem 23.3, page 322 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: open.

Statement. Let $\Xi(\tau)=\xi(\tfrac12+i\tau)$, where $\xi$ is the completed Riemann zeta function, let $M(\tau)=-\frac{d^2}{d\tau^2}\log|\Xi(\tau)|$ be its Laguerre margin, and for an off line pair of zeros of $\Xi$ at $\gamma\pm i\delta$ with $\delta>0$ (zeros of $\zeta$ off the critical line at height $\gamma$) let $R(\gamma)$ be the contribution to $M(\gamma)$ of all other zeros, so that an off line pair forces $M(\gamma)<0$ whenever $\delta^2<2/R(\gamma)$. Bound the background $R(\gamma)$ from above using only zeros computed in a window around $\gamma$ and the Riemann von Mangoldt formula for the rest, so that a computed positive margin certifies a zero free region $0<\delta<\delta_0(\gamma)$ there without assuming RH for the background.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prob:background`.

<a id="short_window_geometric_goldbach_set"></a>

### Short windows and the set of sums of powers of two

Open Problem 23.7, page 323 of Polson and Sokolov (2026), *Linnik and Goldbach: Zeros, Powers of Two and the Thorin Programme*, edition 1. New in this book.

Status: open.

Statement. Let $\mathcal G=\{p+q: p,q \text{ primes}\}$ be the set of Goldbach numbers. Under the Riemann hypothesis every window of $C(\log N)^2$ consecutive even integers meets $\mathcal G$. Is the same true of the geometric set $N-\{2^{k_1}+2^{k_2}\}$ of the same size, which would give $K=2$ in Linnik's theorem under RH? (Here $K$ is the number of powers of two in Linnik's theorem that every large even integer is a sum of two primes and $K$ powers of two.) More modestly, find the smallest $K$ for which the short interval method applies to the set $N-\{2^{k_1}+\cdots+2^{k_K}\}$.

Source: [`linnik_goldbach_book.tex`](https://github.com/VadimSokolov/linnik_goldbach/blob/v1.0.0/linnik_goldbach_book.tex), label `prob:short`.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/linnik_goldbach/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/linnik_goldbach/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
