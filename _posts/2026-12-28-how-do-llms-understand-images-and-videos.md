---
layout: post
title: "How do LLMs understand images and videos?"
date: 2026-12-28
tags: [llms, multimodal]
---

I got curious about this at work, when we were talking about how LLMs are used for content understanding. At first I was confused, because the LLMs I learned about in school seemed totally text-based. Images seemed like a separate thing, fed into a CV model with convolutions.

## What I learned

Basically, an image is split into tiny pieces (patches), and each piece is fed into a translator (a vision encoder). The encoder turns it into a list of numbers. The LLM turns text into lists of numbers too, so it can take in both together.

For a video, it's the same idea, except each frame is treated as one image. Usually only some of the frames are used, because a video has so many.

## Why break it down into little pieces?

This was my follow-up question. Part of it is how LLMs work. They read everything as a sequence of tokens. In text, a token is a word or part of a word. In an image, each piece is roughly one token. So splitting up the image gives the LLM a sequence it can read.

Naturally, I wondered: "Why can't the whole image be one token then?" It'd be easier to just swallow the thing whole, instead of chopping it into pieces. Answering this was an enlightening moment for me.

It's because LLMs work using attention: by scoring which tokens are the most important to the query. So turning a whole image into one token would keep the LLM from focusing on parts of it.

An image is also really large. Even a small 224 x 224 color image would have about 150k values (224 x 224 x 3). So encoding all that into one token would create a very rough summary.
