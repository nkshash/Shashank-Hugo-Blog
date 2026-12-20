---
title: "Maths for Quant Finance, Part 2: Span, Basis and Eigenvalues"
date: 2026-12-21
weight: 2
draft: false
description: "Learning notes from MIT 18.02: linear independence, bases and changing coordinates, when a linear system has a solution, and how to find eigenvalues and eigenvectors."
math: true
---

## Where this fits

[Part 1](../maths-for-quant-finance-1-vectors-matrices/) treated a matrix as a function. This part asks which vectors a set of vectors can reach, how to describe the same point in different coordinate systems, and which directions a matrix leaves unchanged apart from stretching. The last idea, eigenvalues, is the one I expect to meet most often in quantitative finance.

## Span and linear independence

A **linear combination** of vectors \(\mathbf{v}_1,\dots,\mathbf{v}_n\) is any vector \(c_1\mathbf{v}_1+\dots+c_n\mathbf{v}_n\). Their **span** is the set of all such combinations.

- The span of one nonzero vector is a line through the origin.
- The span of two vectors in \(\mathbb{R}^3\) is usually a plane, but not always. The vectors \((1,2,3)\) and \((2,4,6)\) span only a line, because the second is a multiple of the first.

Vectors are **linearly dependent** when one of them is a combination of the others. Equivalently, some combination with not-all-zero coefficients equals \(\mathbf{0}\). Dependent vectors are redundant: they add nothing new to the span. For example, \((4,5,7)=2(1,1,1)+1(2,3,5)\), so those three vectors span only a plane.

## Basis and coordinates

A **basis** of \(\mathbb{R}^n\) is a list of vectors that is linearly independent and spans the whole space. Any two of these three conditions imply the third:

- the vectors span \(\mathbb{R}^n\),
- they are linearly independent,
- there are exactly \(n\) of them.

There is also a quick test. Put the vectors in the columns of a matrix \(B\). They form a basis exactly when \(\det B\neq0\).

A basis defines a new coordinate system. The coordinates of \(\mathbf{v}\) with respect to a basis \(\mathbf{b}_1,\mathbf{b}_2\) are the numbers \(c_1,c_2\) with \(c_1\mathbf{b}_1+c_2\mathbf{b}_2=\mathbf{v}\). Independence makes them unique, and spanning makes them exist.

### Worked example

Find the coordinates of \((7,6)\) in the basis \((2,1),(1,3)\). Solve

$$
2c_1+c_2=7,\qquad c_1+3c_2=6 ,
$$

which gives \(c_1=3,\ c_2=1\). With \(B=\begin{pmatrix}2&1\\1&3\end{pmatrix}\) (determinant 5, so it is a valid basis), the two descriptions are linked by

$$
\mathbf{x}=B\mathbf{c},\qquad \mathbf{c}=B^{-1}\mathbf{x}.
$$

Changing basis is just multiplying by a matrix. This is the mechanical idea behind rotating data onto new axes.

## When does \(A\mathbf{x}=\mathbf{b}\) have a solution?

For a square system, everything depends on the determinant.

| | \(\det A\neq0\) | \(\det A=0\) |
|---|---|---|
| \(A\mathbf{x}=\mathbf{0}\) | only \(\mathbf{x}=\mathbf{0}\) | infinitely many solutions |
| \(A\mathbf{x}=\mathbf{b}\) | exactly one, \(\mathbf{x}=A^{-1}\mathbf{b}\) | infinitely many or none |

Two small cases show the "none" and "infinitely many" outcomes. The system \(x+2y=3,\ 2x+4y=6\) has infinitely many solutions, because the second equation repeats the first. The system \(x+2y=3,\ 2x+4y=7\) has none, because the equations contradict each other. Geometrically, a \(3\times3\) system is the intersection of three planes. When \(\det A=0\), the planes fail to meet at a single point.

In practice this is why nearly singular matrices cause trouble. If \(\det A\) is close to zero, tiny changes in the data swing the solution wildly. Calibration and regression problems with strongly correlated inputs run into exactly this.

## Eigenvalues and eigenvectors

The matrix \(\begin{pmatrix}2&0\\0&1\end{pmatrix}\) stretches horizontally by a factor of 2 and leaves the vertical alone. The vector \(\mathbf{e}_1\) keeps its direction and is scaled by 2. That is the idea:

> An **eigenvector** of \(A\) is a nonzero vector \(\mathbf{v}\) with \(A\mathbf{v}=\lambda\mathbf{v}\) for some scalar \(\lambda\), called the **eigenvalue**.

An eigenvector is a direction that \(A\) only stretches (or flips, or squashes), without turning it.

### Finding eigenvalues

Rewrite \(A\mathbf{v}=\lambda\mathbf{v}\) as \((\lambda I-A)\mathbf{v}=\mathbf{0}\). A nonzero solution exists exactly when \(\det(\lambda I-A)=0\). So the eigenvalues are the roots of the **characteristic polynomial** \(\det(\lambda I-A)\). For a \(2\times2\) matrix there is a shortcut:

$$
\det(\lambda I-A)=\lambda^2-(\operatorname{tr}A)\,\lambda+\det A ,
$$

where the **trace** is the sum of the diagonal entries.

### Worked example

Let \(A=\begin{pmatrix}1&-2\\-1&0\end{pmatrix}\). Then \(\operatorname{tr}A=1\) and \(\det A=-2\), so

$$
\lambda^2-\lambda-2=(\lambda-2)(\lambda+1)=0 ,
$$

and the eigenvalues are \(2\) and \(-1\).

For \(\lambda=2\), solve \((A-2I)\mathbf{v}=\mathbf{0}\). Both rows reduce to \(-v-2w=0\), so the eigenvectors are the multiples of \((-2,1)\). Check: \(A(-2,1)^T=(-4,2)^T=2(-2,1)^T\). For \(\lambda=-1\), the eigenvectors are the multiples of \((1,1)\), and \(A(1,1)^T=(-1,-1)^T\).

The recipe for each eigenvalue is: compute \(A-\lambda I\), solve \((A-\lambda I)\mathbf{v}=\mathbf{0}\), and notice that one equation is redundant, so nonzero solutions always exist. If \(A\) is a multiple of the identity, such as \(3I\), every vector is an eigenvector.

A second example for practice: \(\begin{pmatrix}7&2\\3&5\end{pmatrix}\) has trace 12 and determinant 29, so its characteristic polynomial is \(\lambda^2-12\lambda+29\), with eigenvalues \(6\pm\sqrt7\).

## Why this matters for finance

The notes stop at the mechanics, so this part is my own reading of where it leads.

- **Covariance matrices.** A covariance matrix of asset returns is symmetric, which guarantees real eigenvalues. Its eigenvectors are the independent "directions" of risk, and the eigenvalues say how much variance each carries. This is the idea behind principal component analysis, which is often used on yield curves, where a few components capture most of the movement.
- **Positive variance.** A covariance matrix must have no negative eigenvalues, otherwise some portfolio would have negative variance. Checking eigenvalues is a standard test of a covariance estimate.
- **Stability.** In time-series models, whether eigenvalues of a coefficient matrix lie inside the unit circle decides whether the process settles down or blows up.

## Try it yourself

1. Are \((1,1,0),(0,1,1),(1,2,1)\) a basis of \(\mathbb{R}^3\)?
2. Find the eigenvalues and eigenvectors of \(\begin{pmatrix}2&1\\1&2\end{pmatrix}\).
3. Does \(x+y=2,\ 2x+2y=5\) have a solution?

**Answers.** (1) No, since the third vector is the sum of the first two, so the determinant is 0. (2) Trace 4 and determinant 3 give \(\lambda^2-4\lambda+3=0\), so \(\lambda=3\) with eigenvectors along \((1,1)\) and \(\lambda=1\) with eigenvectors along \((1,-1)\). (3) No. The second equation says \(x+y=2.5\), contradicting the first.

*These notes follow Bjorn Poonen's MIT 18.02 lecture notes (Fall 2021). The explanations, examples chosen and finance connections are my own, so any mistakes are mine.*
