---
layout: post
title: "Why do neural networks need layers?"
date: 2026-12-31
tags: [neural-networks]
---

I was watching 3Blue1Brown's [first video on neural networks](https://www.youtube.com/watch?v=aircAruvnKk), about the MNIST dataset. It was one of my first assignments in my university CV course. As I was watching this video, though, I started wondering why it needs layers at all. My guess was that they stop the model from overfitting and help it generalize, but I had no logic to back it up.

## What I learned

It's not really about overfitting. Actually, middle layers can make overfitting worse, because they increase the number of weights.

Layers help the model **build complex ideas out of simple ones**.

Say there were no layers in the middle, and every pixel connected straight to the 10 digits. Then each pixel could only add or subtract points for each digit, like "ink here is +2 for 7, and -1 for 0." It can't say "ink here only matters if there's also ink over there."

With layers in between, the model can look at relationships between pixels first, and then combine those insights to guess the digit.

The usual example is that the first layer finds edges, the next one finds shapes, and the last one finds digits. I didn't find it super helpful that everyone mentions this idea when explaining the MNIST model, because it's not what actually happens (at least 3b1b's model doesn't). But apparently it does happen in some image models. Point is, the models figure out their own steps in training, and they don't always make sense to us.

## Follow-up 1: Why do we need a nonlinear function?

After each layer, the numbers go through a nonlinear function, like sigmoid. Without it, each layer is just a matrix multiplication, and multiplying matrices together just gives you another matrix. So 10 layers would be the same as 1.

But then I wondered, doesn't adding a bias already make it not linear? It turns out that's not enough. Say we have two layers:

- Layer 1: $$2x + 1$$
- Layer 2: $$3(2x + 1) + 5 = 6x + 8$$

It's still just one multiplication and one shift, so the two layers collapse into one.

## Follow-up 2: Isn't sigmoid just there to fit everything between 0 and 1?

That's what I thought. Sigmoid does do that, but it's not the main point. Today I learned about another function called **ReLU**. If the input is negative, it becomes 0. Otherwise, it stays the same.

ReLU **lets a neuron stay quiet until a certain threshold is met**. For example, say we want a neuron that only turns on if there's ink at both pixel A and pixel B. We can add them up, use a bias of -1, and then apply ReLU:

| A | B | A + B - 1 | After ReLU |
|---|---|---|---|
| 0 | 0 | -1 | 0 |
| 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

It only turns on when both have ink. The bias sets the threshold, and ReLU keeps the neuron quiet until it's reached. That's how the model can say "this pixel only matters if that one has ink too."

It's interesting, because I *had* learned of ReLU functions in school. But I'd only internalized that it exists and is widely used -- not *why* it matters. Personally, it's been a meaningful journey to revisit these concepts, guided by my curiosity. It's definitely helped me develop a more intuitive understanding of and familiarity with these tools. 
