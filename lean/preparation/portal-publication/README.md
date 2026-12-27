# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Primality of the least separating modulus for Ramanujan tau products

## Original statement

    Let $\tau(k)$ be Ramanujan’s tau function, defined by the formal power series
    $$\sum_{k\ge1}\tau(k)q^k=q\prod_{d\ge1}(1-q^d)^{24}.$$
    Set $c(k)=\tau(k)(\tau(k)-1)$. For each integer $n\ge1$, let $a(n)$, when it exists, be the least positive integer $m$ for which $c(1),\ldots,c(n)$ are pairwise incongruent modulo $m$.
    
    For every positive integer $n\notin\{1,37\}$, does $a(n)$ exist and is it prime?

## Source or original work

    Zhi-Wei Sun proposed this conjecture in January 2026. His earlier work studies least moduli for different sequences. The Open Math Agents contributions by longvvy and jmillertasirio cover finite initial ranges.

## Definitions and assumptions

    All positive moduli are eligible, including $1$. Distinctness is required for every $1\le i<j\le n$. The products are formed over the integers before reduction.
