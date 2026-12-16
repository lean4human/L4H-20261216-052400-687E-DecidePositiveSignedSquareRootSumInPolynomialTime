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

## Source attribution

Authors: Nikhil Balaji, Samir Datta

Location: USSR is in P/poly, arXiv:2310.19335v2, Section 1, opening paragraph, signed SSR and its conjectured membership in P.

Balaji and Datta provide the selected explicit signed formulation and record its conjectured membership in P. Gaillard and Jindal give the same strict decision as Problem 1 earlier in 2023 and cite Malajovich for the polynomial-time hypothesis. Garey, Graham and Johnson give the integer-threshold antecedent.

Previous manuscript commit: `70552526b04225d7e90dd2bec3b76a58548c080f`

## 中文题名

有符号平方根和问题

## 中文题面

给定正整数 $a_1,\ldots,a_k$ 和符号 $\delta_1,\ldots,\delta_k$，是否存在一台确定型图灵机，能在总二进制输入位长的多项式时间内判定
$$
\sum_{i=1}^k \delta_i\sqrt{a_i} > 0
$$
是否成立？同一台机器和同一个固定多项式须适用于所有输入。

## 中文假设

取 $k\ge 1$，对每个 $1\le i\le k$ 取 $a_i\in\mathbb{Z}_{>0}$ 和 $\delta_i\in\{-1,1\}$。平方根取非负实根。有符号和等于零时答案为否。

Lean 编码对每一项先写一位符号，$1$ 表示正号，再写被开方数的二进制块。块内在二进制表示的每位前加 $1$，并用末尾的 $0$ 分隔。格式之外的位串予以拒绝。时间复杂度按确定型图灵机的步数计，以总输入位长为规模。

## 中文来源说明

Balaji 和 Datta，《一元平方根和问题属于 P/poly》，arXiv:2310.19335v2，第 1 节首段。另见 Gaillard 和 Jindal，arXiv:2304.13605v1，问题 1。
