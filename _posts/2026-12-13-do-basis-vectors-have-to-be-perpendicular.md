---
layout: post
title: "Do basis vectors have to be perpendicular?"
date: 2026-12-13
tags: [linear-algebra]
---

I was learning about [gradient descent](https://www.youtube.com/watch?v=IHZwWFHWa-w) and wanted a linear algebra refresher, so I went back to 3Blue1Brown's [video on basis vectors](https://www.youtube.com/watch?v=k7RM-ot2NWY). That's when this question came up.

## The question

It makes sense that $$\begin{bmatrix} 1 \\ 0 \end{bmatrix}$$ and $$\begin{bmatrix} 0 \\ 1 \end{bmatrix}$$ are basis vectors. They're the x and y axes, and any vector $$\begin{bmatrix} a \\ b \end{bmatrix}$$ can be expressed as:

$$
a \begin{bmatrix} 1 \\ 0 \end{bmatrix} + b \begin{bmatrix} 0 \\ 1 \end{bmatrix}
$$

But do basis vectors have to be perpendicular? My gut said yes, but my brain said they just can't be parallel.

## Working it out

Let's take any two vectors, and see if we can combine them to make any other vector:

$$
A \begin{bmatrix} a \\ b \end{bmatrix} + B \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} e \\ f \end{bmatrix}
$$

where $$a$$ through $$f$$ are constants. This gives us two equations with two variables, so we should be able to solve for $$A$$ and $$B$$:

$$
\begin{aligned}
Aa + Bc &= e \\
Ab + Bd &= f
\end{aligned}
$$

Multiply the first equation by $$\frac{b}{a}$$, so that both equations have $$Ab$$:

$$
\begin{aligned}
Ab + B \cdot \frac{cb}{a} &= \frac{eb}{a} \\
Ab + Bd &= f
\end{aligned}
$$

Then subtract the first from the second, and solve for $$B$$:

$$
\left( d - \frac{cb}{a} \right) B = f - \frac{eb}{a}
$$

$$
B = \frac{f - \frac{eb}{a}}{d - \frac{cb}{a}}
$$

For $$A$$, plug this back in. (This assumes $$a$$ isn't 0. If it is, the first equation is just $$Bc = e$$, which is even easier to solve.)

## When it doesn't work

If $$d = \frac{cb}{a}$$, the denominator is 0 and it won't work. We can rearrange that to:

$$
\frac{a}{b} = \frac{c}{d}
$$

So $$a:b = c:d$$, i.e. they're parallel!

So any 2 nonparallel, nonzero vectors can be a basis of 2D space. They don't have to be perpendicular.

The same idea works for N dimensions, but not being parallel isn't enough there. You need N vectors where none of them can be made by combining the others.
