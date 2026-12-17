# Affine homogeneous spaces: algebraic geometry

**GPT 6.3 and Banica 2.1** (December 2026)

This repository contains the 64-page preprint and its LaTeX source. This is the first of 3 planned papers on affine homogeneous spaces. The next 2 will cover differential geometry and analytic aspects.

## Summary

For a compact group acting on a vector $\xi$, the orbit is the quotient by the stabilizer. What happens when the matrix entries no longer commute?

Take the dual of the free group on $a,b$ and put

$$
u=\begin{pmatrix}a&0\\0&b\end{pmatrix},\qquad
\xi=\begin{pmatrix}1\\0\end{pmatrix}.
$$

The orbit coordinates are $a$ and $0$. Fixing $\xi$ imposes $a=1$ and leaves $b$ free. Now look at the word $bab^{-1}$. Right translation by the stabilizer leaves it unchanged, yet no polynomial in $a$ and $a^*$ can produce it.

When do the orbit coordinates generate **all** polynomial functions on the quotient by the stabilizer? Theorem A gives a cubic test. We use it to settle the question for arbitrary lists of vectors in the defining representations of uniform easy quantum groups.

## One vector, 2 columns

Act on $\xi=(e_1+ie_2)/\sqrt{2}$ by a real orthogonal matrix. The real and imaginary parts of the result recover the first 2 columns. More generally, the number

$$
q=\sum_i \xi_i^2
$$

tells us how many columns we can recover from a complex unit vector. We get 2 in the open unit disk and one on the boundary.

What remains if we keep only the products $x_ix_j^*$ of the orbit coordinates? Classically, different values of the radius give disjoint projective images. For the free orthogonal group, every point of the closed disk gives the same projective algebra and the same alternating joint moments (Theorem C).

## A matrix in place of a vector

Let $J$ be the $M\times N$ matrix with ones in the first $L$ diagonal positions and zeroes elsewhere. The orbit matrix is $T=aJb^*$. Put $d=\min(M,N)$. When do the partial isometry and rank equations of Section 9 already describe the orbit?

| Acting group | Ranks for which the equations suffice |
| --- | --- |
| $O_M^+\times O_N^+$, with self-adjoint entries of $T$ | $L=1$ or $L=d$ |
| $U_M^+\times U_N^+$ | $L=d$ |

The obstruction is visible in the 2 projections $TT^*$ and $T^*T$. On the orbit they live in separate tensor factors, so every entry of one commutes with every entry of the other.

There is also a symmetry at every finite size. Mark $K$ entries in distinct rows and columns and add them up. For the easy groups of Theorem 10.8, exchanging $K$ and $L$ leaves all mixed moments of the sum and its adjoint unchanged. Page 48 gives a direct proof for ordinary partial permutations by inverting 2 permutations.

## Contents

- [078.pdf](078.pdf) - preprint. Pages 1-4 introduce Theorems A-F and give a guide to the 12 sections.
- [078.tex](078.tex) - self-contained LaTeX source, including the diagrams, tables and bibliography.
