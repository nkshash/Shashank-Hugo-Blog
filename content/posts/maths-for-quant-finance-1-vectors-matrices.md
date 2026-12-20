---
title: "Maths for Quant Finance, Part 1: Vectors, Matrices and Linear Transformations"
date: 2026-11-28
weight: 1
draft: false
description: "Learning notes from MIT 18.02: the dot product, matrices as functions, determinants as area scaling, and why matrix multiplication is defined the way it is."
math: true
---

## Why I am studying this

Pricing models, portfolio optimisation and risk systems are all written in the language of vectors and matrices. I am working through MIT's multivariable calculus course (18.02, using Bjorn Poonen's Fall 2021 lecture notes) to fill gaps in my mathematics before a Master's in Financial Engineering. This is the first of three write-ups. Each one covers a block of the course in my own words, with worked examples and a link back to finance.

## Vectors and the dot product

A vector in \(\mathbb{R}^3\) is an ordered triple of numbers, and you can picture it as an arrow with a length and a direction. Its length is

$$
|\mathbf{v}| = \sqrt{a^2 + b^2 + c^2} \quad \text{for } \mathbf{v} = (a, b, c).
$$

Multiplying two vectors entry by entry gives nothing geometrically useful. The **dot product** adds up the products instead:

$$
\mathbf{a}\cdot\mathbf{b} = a_1b_1 + a_2b_2 + a_3b_3 = |\mathbf{a}|\,|\mathbf{b}|\cos\theta .
$$

The course explains the cosine form with the law of cosines. Expand \(|\mathbf{a}-\mathbf{b}|^2\) as a dot product, compare it with the law of cosines, and the cross term gives \(|\mathbf{a}||\mathbf{b}|\cos\theta\). Two consequences are worth remembering:

- \(\mathbf{a}\perp\mathbf{b}\) exactly when \(\mathbf{a}\cdot\mathbf{b}=0\).
- The **scalar component** of \(\mathbf{a}\) in the direction of \(\mathbf{b}\) is \(\dfrac{\mathbf{a}\cdot\mathbf{b}}{|\mathbf{b}|}\). It answers the question "how much of \(\mathbf{a}\) points along \(\mathbf{b}\)?"

### Worked example: distance from a point to a plane

The plane with normal vector \(\mathbf{n}=(1,2,3)\) through \((4,5,6)\) is \(x+2y+3z=32\). How far is the point \((2,3,5)\) from it?

Take any point on the plane, say \((4,5,6)\), and form \(\mathbf{v}=(2,3,5)-(4,5,6)=(-2,-2,-1)\). The straight-line distance \(|\mathbf{v}|\) is too long, because it does not run perpendicular to the plane. What we want is the part of \(\mathbf{v}\) along the normal:

$$
\text{distance} = \left|\frac{\mathbf{v}\cdot\mathbf{n}}{|\mathbf{n}|}\right| = \frac{|-2-4-3|}{\sqrt{14}} = \frac{9}{\sqrt{14}} \approx 2.41 .
$$

### Where this shows up in finance

A portfolio's value is a dot product: the vector of holdings dotted with the vector of prices. Correlation is also a cosine. If you subtract the mean from two return series and treat them as vectors, their correlation is the cosine of the angle between them. Uncorrelated assets are perpendicular, and perfectly correlated ones point the same way.

## Matrices act on vectors

An \(m\times n\) matrix times a vector can be read in two equivalent ways.

1. **Row view:** each output entry is the dot product of a row with the vector.
2. **Column view:** the output is a linear combination of the columns, with the vector's entries as the weights.

$$
\begin{pmatrix}1&2&3\\2&3&5\end{pmatrix}
\begin{pmatrix}100\\1\\10\end{pmatrix}
=\begin{pmatrix}132\\253\end{pmatrix}.
$$

The column view leads to a useful fact: \(A\mathbf{e}_1\) is the first column of \(A\), \(A\mathbf{e}_2\) is the second, and so on.

## A matrix is a function

Every \(m\times n\) matrix \(A\) defines a function \(\mathbf{x}\mapsto A\mathbf{x}\) from \(\mathbb{R}^n\) to \(\mathbb{R}^m\) (note that \(m\) and \(n\) swap places). These functions are called **linear transformations**. Each output coordinate is a linear combination of the input coordinates, with no squares or products of inputs.

If you only know what a transformation does geometrically, you can recover its matrix. Put \(f(\mathbf{e}_1)\) in the first column, \(f(\mathbf{e}_2)\) in the second, and so on. For a rotation by angle \(\theta\), \(\mathbf{e}_1\) goes to \((\cos\theta,\sin\theta)\) and \(\mathbf{e}_2\) goes to \((-\sin\theta,\cos\theta)\), so

$$
R_\theta=\begin{pmatrix}\cos\theta & -\sin\theta\\ \sin\theta & \cos\theta\end{pmatrix}.
$$

### Determinants measure scaling

For a \(2\times2\) matrix, \(\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc\). Geometrically, the transformation multiplies areas by \(|\det A|\). The matrix \(\begin{pmatrix}3&0\\0&3\end{pmatrix}\) stretches every direction by 3, so it multiplies area by 9, and its determinant is 9. In three dimensions the determinant scales volume. The sign records whether the transformation flips orientation.

A useful check from the notes: if \(A\) is \(3\times3\) with \(\det A=5\), then \(\det(2A)=2^3\cdot5=40\). Doubling the matrix doubles each of three rows, and each doubling multiplies the determinant by 2.

### Composition is matrix multiplication

Applying \(B\) first and then \(A\) gives the same result as applying \(AB\):

$$
A(B\mathbf{x})=(AB)\mathbf{x}.
$$

Matrix multiplication is defined as it is so that this holds. It also explains why \(AB\ne BA\) in general: rotating then stretching is not the same as stretching then rotating. For rotations in the plane the order does not matter, and comparing entries of \(R_\alpha R_\beta=R_{\alpha+\beta}\) gives the angle-addition formulas for sine and cosine.

## Inverses and solving \(A\mathbf{x}=\mathbf{b}\)

The inverse \(A^{-1}\) undoes \(A\) and exists exactly when \(\det A\neq0\). For a \(2\times2\) matrix,

$$
A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}.
$$

To solve \(2x_1+3x_2=4,\; 4x_1+5x_2=6\), write it as \(A\mathbf{x}=\mathbf{b}\) with \(A=\begin{pmatrix}2&3\\4&5\end{pmatrix}\). Here \(\det A=-2\), so

$$
\mathbf{x}=A^{-1}\mathbf{b}=\frac{1}{-2}\begin{pmatrix}5&-3\\-4&2\end{pmatrix}\begin{pmatrix}4\\6\end{pmatrix}=\begin{pmatrix}-1\\2\end{pmatrix}.
$$

Check: \(2(-1)+3(2)=4\) and \(4(-1)+5(2)=6\). For larger matrices nobody inverts by hand, and in practice a computer solves the system directly.

## Try it yourself

1. Find the scalar component of \((3,4)\) along \((1,0)\) and along \((1,1)\).
2. What matrix rotates the plane by 90° counterclockwise? Check it on \(\mathbf{e}_1\).
3. A matrix has determinant \(-4\). By what factor does it scale area, and does it preserve orientation?

**Answers.** (1) 3, and \(7/\sqrt2\approx4.95\). (2) \(\begin{pmatrix}0&-1\\1&0\end{pmatrix}\), which sends \(\mathbf{e}_1\) to \(\mathbf{e}_2\). (3) Area is multiplied by 4, and orientation is reversed because the determinant is negative.

*These notes follow Bjorn Poonen's MIT 18.02 lecture notes (Fall 2021). The explanations, examples chosen and finance connections are my own, so any mistakes are mine.*
