---
title: "Maths for Quant Finance, Part 3: Gradients, Least Squares and Lagrange Multipliers"
date: 2026-11-28
weight: 3
draft: false
description: "Learning notes from MIT 18.02: partial derivatives, the gradient, finding maxima and minima, least-squares fitting, and constrained optimisation with Lagrange multipliers."
math: true
---

## Where this fits

The first two parts were about linear algebra. This one is about calculus with many inputs, and about the question that sits behind most of quantitative finance: how do I find the best values of several variables? Fitting a model to market prices is an optimisation. So is choosing portfolio weights. Both rest on the tools below.

## Partial derivatives and the gradient

For a function \(f(x,y)\), the **partial derivative** \(f_x=\partial f/\partial x\) is the ordinary derivative in \(x\) with \(y\) held fixed, and likewise for \(f_y\). The **gradient** collects them:

$$
\nabla f=\begin{pmatrix}f_x\\ f_y\end{pmatrix}.
$$

Three facts make the gradient useful.

1. **Linear approximation.** Near a point, \(f(\mathbf{x}+\Delta\mathbf{x})\approx f(\mathbf{x})+\nabla f\cdot\Delta\mathbf{x}\).
2. **Directional derivatives.** The rate of change in the direction of a unit vector \(\mathbf{u}\) is \(D_{\mathbf{u}}f=\nabla f\cdot\mathbf{u}\).
3. **Steepest ascent.** Because of the dot-product formula from Part 1, \(D_{\mathbf{u}}f\) is largest when \(\mathbf{u}\) points along \(\nabla f\), and the gradient is perpendicular to the level curves of \(f\).

In finance the "Greeks" are partial derivatives of an option price. If \(C\) depends on spot \(S\) and volatility \(\sigma\), then linear approximation says

$$
\Delta C\approx \frac{\partial C}{\partial S}\,\Delta S+\frac{\partial C}{\partial \sigma}\,\Delta\sigma ,
$$

which is delta times the move in the underlying plus vega times the move in volatility.

## Maxima and minima

At an interior maximum or minimum of a smooth function, every partial derivative is zero. Points where \(\nabla f=\mathbf{0}\) are **critical points**. To classify one, use the **second derivative test** with

$$
D=f_{xx}f_{yy}-f_{xy}^2 .
$$

- \(D>0\) and \(f_{xx}>0\): local minimum.
- \(D>0\) and \(f_{xx}<0\): local maximum.
- \(D<0\): saddle point.
- \(D=0\): the test is inconclusive.

A global maximum or minimum on a restricted region can also sit on the boundary, at a point where the function is not differentiable, or "at infinity" if the function keeps growing. The notes stress checking all of these, not just the critical points.

## Least squares: fitting a line

Suppose data points \((x_i,y_i)\) lie roughly on a line \(y=ax+b\). Measuring error by the sum of absolute values makes the derivative awkward, so the standard choice is the sum of **squared** errors:

$$
D(a,b)=\sum_{i=1}^n\bigl(y_i-(ax_i+b)\bigr)^2 .
$$

The minimum is where both partial derivatives vanish:

$$
\frac{\partial D}{\partial a}=\sum_i 2\bigl(y_i-ax_i-b\bigr)(-x_i)=0,\qquad
\frac{\partial D}{\partial b}=\sum_i 2\bigl(y_i-ax_i-b\bigr)(-1)=0 .
$$

These are two linear equations in \(a\) and \(b\), so Part 2 tells us when they have a unique solution.

### Worked example

Take the points \((0,1),(1,3),(2,4)\). Then \(n=3\), \(\sum x=3\), \(\sum x^2=5\), \(\sum y=8\), \(\sum xy=11\), and the equations become

$$
5a+3b=11,\qquad 3a+3b=8 .
$$

Subtracting gives \(a=1.5\), and then \(b=7/6\approx1.17\). The residuals are \(-0.17,\ 0.33,\ -0.17\). They sum to zero and are uncorrelated with \(x\), which is exactly what the two equations demand.

The same idea works for a quadratic. For a power law \(y=cx^d\), take logarithms first: \(\ln y=\ln c+d\ln x\) is a straight line in \((\ln x,\ln y)\).

**Link to calibration.** Fitting an option model to market quotes is the same problem with a more complicated function. You choose parameters to minimise the sum of squared differences between model and market prices. The difference is that the model is no longer linear in its parameters, so there is no closed-form solution and the optimiser searches numerically. That is what a least-squares routine does in a Heston calibration.

## Constrained optimisation: Lagrange multipliers

Often the variables must satisfy a condition, such as weights summing to 1. To maximise or minimise \(f(x,y)\) subject to \(g(x,y)=c\), solve

$$
g(x,y)=c,\qquad \nabla f=\lambda\,\nabla g
$$

for \(x,y,\lambda\). Then also check points where \(\nabla g=\mathbf{0}\), points where \(f\) or \(g\) is not differentiable, behaviour at infinity, and any boundary points.

### Why it works

Picture \(f\) as the height of a mountain and the constraint curve \(g=c\) as a train track. At the highest point on the track, the slope of the mountain along the track is zero, so \(\nabla f\) is perpendicular to the track. But \(\nabla g\) is also perpendicular to the track, since it is perpendicular to the level curve \(g=c\). Two vectors perpendicular to the same curve in the plane must be parallel, so \(\nabla f=\lambda\nabla g\).

### Worked example from the course

Find the highest point on the intersection of the cylinder \(x^2+y^2=13\) and the plane \(2x+3y-z=8\).

Eliminating \(z=2x+3y-8\), maximise \(f=2x+3y-8\) subject to \(x^2+y^2=13\). Then \(\nabla f=(2,3)\) and \(\nabla g=(2x,2y)\), giving

$$
x^2+y^2=13,\qquad 2=\lambda(2x),\qquad 3=\lambda(2y).
$$

Dividing the last two equations gives \(2y=3x\). Substituting, \(x^2+\tfrac94x^2=13\), so \(x=\pm2\). The candidates are \((2,3)\) and \((-2,-3)\), where \(f=5\) and \(f=-21\). The constraint curve is a closed circle, so there are no boundary or infinity cases to check. The highest point is \((2,3,5)\).

### A finance example (my own illustration)

Two assets have volatilities 20% and 30% and zero correlation. The weights \(w_1,w_2\) must sum to 1. To minimise variance, take

$$
f=0.04\,w_1^2+0.09\,w_2^2,\qquad g=w_1+w_2=1 .
$$

Then \(\nabla f=\lambda\nabla g\) gives \(0.08\,w_1=\lambda=0.18\,w_2\), so \(w_1:w_2=1/0.08:1/0.18=9:4\). The weights are \(w_1=9/13\approx69\%\) and \(w_2=4/13\approx31\%\). The portfolio variance is \(4.68/169\approx0.0277\), a volatility of about 16.6%, lower than either asset alone. The numbers are made up, but the method is the one used for minimum-variance portfolios. With many assets it uses the covariance matrix from Part 2, and the constrained optimum becomes a linear system.

## Try it yourself

1. Find and classify the critical point of \(f(x,y)=x^2+xy+y^2-3x\).
2. Maximise \(xy\) subject to \(x+y=10\) using Lagrange multipliers.
3. Fit a least-squares line through \((1,2),(2,3),(3,5)\).

**Answers.** (1) Setting \(f_x=2x+y-3=0\) and \(f_y=x+2y=0\) gives \((2,-1)\). Here \(f_{xx}=2\), \(f_{yy}=2\), \(f_{xy}=1\), so \(D=3>0\) with \(f_{xx}>0\): a minimum. (2) \(y=\lambda\) and \(x=\lambda\), so \(x=y=5\) and the maximum is 25. (3) \(n=3\), \(\sum x=6\), \(\sum x^2=14\), \(\sum y=10\), \(\sum xy=23\), so \(14a+6b=23\) and \(6a+3b=10\), giving \(a=1.5\) and \(b=1/3\).

*These notes follow Bjorn Poonen's MIT 18.02 lecture notes (Fall 2021). The explanations, examples chosen and finance connections are my own, so any mistakes are mine.*
