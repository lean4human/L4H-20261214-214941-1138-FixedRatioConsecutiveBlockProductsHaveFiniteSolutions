# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s finiteness conjecture for a fixed rational ratio of disjoint consecutive block products

## Original statement

    For each fixed rational number $r$, is the set of ordered quadruples $(n_1,n_2,k_1,k_2)$ satisfying the following equality finite?
    
    $$\prod_{i=1}^{k_1}(n_1+i)=r\prod_{j=1}^{k_2}(n_2+j).$$

## Source or original work

    Paul Erdős, Problems and Results on Number Theoretic Properties of Consecutive Integers and Related Questions, Proceedings of the Fifth Manitoba Conference on Numerical Mathematics, 1976, pp. 25–44. Printed pages 28–29, the unnumbered rational-multiplier conjecture beginning at the end of page 28 and completed at the top of page 29.

## Definitions and assumptions

    The offsets $n_1,n_2$ are nonnegative integers and the lengths $k_1,k_2$ are integers with $\min(k_1,k_2)\ge 3$. Require $n_1+k_1\le n_2$. The blocks consist of positive integers and may be adjacent. The multiplier $r\in\mathbb{Q}$ is held fixed while both offsets and both lengths vary.

## Source attribution

Authors: Paul Erdős

Location: Printed pages 28–29, the unnumbered rational-multiplier conjecture beginning at the end of page 28 and completed at the top of page 29.

Paul Erdős proposed the rational-multiplier conjecture. Beukers, Shorey and Tijdeman established the relevant fixed-length theorem. The Formal Conjectures Authors formulated the fixed positive integer coefficient version in Lean.

Previous manuscript commit: `2cc8e729a66a8268c28e107c3999615ab1c54e9d`

## 中文题名

埃尔德什关于两段不相交连续整数乘积定有理比解有限的猜想

## 中文题面

对每个固定有理数 $r$，满足下式的有序四元组 $(n_1,n_2,k_1,k_2)$ 是否只有有限个？

$$\prod_{i=1}^{k_1}(n_1+i)=r\prod_{j=1}^{k_2}(n_2+j).$$

## 中文假设

起点偏移量 $n_1,n_2$ 为非负整数，两段的整数长度满足 $\min(k_1,k_2)\ge 3$。要求 $n_1+k_1\le n_2$。两段正整数可以相邻。固定 $r\in\mathbb{Q}$ 后，两个偏移量和两段长度均可变化。

## 中文来源说明

Paul Erdős，《连续整数的数论性质及相关问题》，第五届曼尼托巴数值数学会议论文集，1976 年，第 25–44 页。印刷第 28–29 页，从第 28 页末开始、第 29 页首写完的固定有理倍数猜想。

## Mathematical value

The target fixes the multiplier before counting solutions. It asks whether that ratio can recur for infinitely many different pairs of disjoint blocks whose lengths can vary and may be as small as three.

## 中文价值说明

这项命题先固定倍数，再数满足条件的解。它问同一有理比能否出现在无穷多对不相交的连续整数段上，每段长度可变且至少为三。
