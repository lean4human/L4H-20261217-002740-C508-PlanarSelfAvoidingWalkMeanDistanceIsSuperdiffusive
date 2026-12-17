# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Superdiffusive mean endpoint distance for planar self-avoiding walks

## Original statement

    For a uniformly chosen planar self-avoiding walk of length $n$, does the mean Euclidean distance of its endpoint from the origin grow faster than the square root of the number of steps?
    
    $$\lim_{n\to\infty}\frac{D_2(n)}{\sqrt n}=+\infty.$$
    
    Equivalently, for every real $A>0$, is there an integer $N\ge 1$ such that $D_2(n)>A\sqrt n$ for every integer $n\ge N$?

## Source or original work

    Paul Erdős, Some unsolved problems, Magyar Tud. Akad. Mat. Kutató Int. Közl. 6 (1961), 221–254. Printed p. 254, item 5, second paragraph, planar clause about the ratio to the square root of the number of steps. Erdős Problems, no. 529, first question.

## Definitions and assumptions

    For a positive integer $d$ and a nonnegative integer $n$, let $\mathcal W_{d,n}$ be the set of walks $\omega=(\omega_0,\ldots,\omega_n)$ in $\mathbb Z^d$ with $\omega_0=0$, increments $\omega_{t+1}-\omega_t\in\{\pm e_1,\ldots,\pm e_d\}$ for $0\le t<n$, and pairwise distinct vertices $\omega_0,\ldots,\omega_n$. The vectors $e_1,\ldots,e_d$ are the coordinate unit vectors.
    
    Choose a walk uniformly from $\mathcal W_{d,n}$. This is the law of the $n$-step simple random walk conditioned on having no repeated vertices. The set contains the walk that takes every step in direction $e_1$. Its mean Euclidean endpoint distance is
    
    $$D_d(n)=\frac{1}{|\mathcal W_{d,n}|}\sum_{\omega\in\mathcal W_{d,n}}\|\omega_n\|_2,\qquad \|x\|_2=\sqrt{\sum_{j=1}^d x_j^2}.$$
