# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The Signed Sum of Square Roots Problem

## Original statement

    Given positive integers $a_1,\ldots,a_k$ and signs $\delta_1,\ldots,\delta_k$, does a deterministic Turing machine decide whether
    $$
    \sum_{i=1}^k \delta_i\sqrt{a_i} > 0
    $$
    in time polynomial in the total binary input length? The same machine and a fixed polynomial must work for all inputs.

## Source or original work

    Balaji and Datta, USSR is in P/poly, arXiv:2310.19335v2, Section 1, opening paragraph. See also Gaillard and Jindal, arXiv:2304.13605v1, Problem 1.

## Definitions and assumptions

    Take $k\ge 1$, $a_i\in\mathbb{Z}_{>0}$, and $\delta_i\in\{-1,1\}$ for each $1\le i\le k$. Each square root is the nonnegative real square root. A zero signed sum gives a no answer.
    
    In the Lean encoding each term consists of one sign bit, with $1$ for plus, and a binary radicand block. The block is delimited by writing a $1$ before each payload bit and a final $0$. A bit string outside this input format is rejected. Running time is measured on a deterministic Turing machine by the total number of input bits.
