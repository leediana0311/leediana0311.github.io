---
layout: post
title: "How do LLMs understand images and videos?"
date: 2026-12-28
tags: [llms, multimodal]
---

I got curious about this at work, when we were talking about how LLMs are used for content understanding. At first I was confused, because the LLMs I learned about in school seemed totally text-based. Images were a separate thing, fed into a CV model with convolutions. Turns out, they overlap.

## What I learned

Basically, an image is split into tiny pieces *(patches)*, and each piece is fed into a translator *(a vision encoder)*. The encoder turns each patch into a list of numbers. The LLM turns text into lists of numbers too, so it can take in both together.

For a video, it's the same, except each frame is treated as one image. Usually only some of the frames are used, because a video has so many.

## Follow Up Q1: Why break it down into little pieces?

The first answer I found was that LLMs read everything as a sequence of tokens. In text, a token is a word or part of a word. In an image, each piece is roughly one token. So splitting up the image gives the LLM a sequence it can read.

## Follow Up Q2: Why can't the whole image be one token?

But then I wondered why the image couldn't just be one big token. Answering this was an enlightening moment for me.

It's because LLMs work using **attention**: they **score which tokens are the most important to the query.** So turning a whole image into a single token would create a crude summary, instead of letting the model pay attention to parts of it.

An image is also really large. Even a small 224 x 224 color image would have about 150k values (224 x 224 x 3). So encoding all that into one token would lose a lot of detail.
