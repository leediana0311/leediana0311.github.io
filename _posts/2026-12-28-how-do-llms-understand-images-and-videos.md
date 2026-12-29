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

## Follow-up 1: Why break it down into little pieces?

The first answer I found was that LLMs read everything as a sequence of tokens. In text, a token is a word or part of a word. In an image, each piece is roughly one token. So splitting up the image gives the LLM a sequence it can read.

## Follow-up 2: Why can't the whole image be one token?

But then I wondered why the image couldn't just be one big token. Answering this was an enlightening moment for me.

It's because LLMs work using **attention**: each token **scores which other tokens are the most important to it**, and uses them to update its own meaning. For example, in "I sat on the river bank," the word "bank" pays a lot of attention to "river," so the model knows it's not a money bank.

The same thing happens with images. Say I have a photo of my orange cat, Cannoli, lying on an orange blanket. One patch might just be orange fuzz, which could be the cat or the blanket. But when it pays attention to the patches with a pointy ear and whiskers, the model can tell it's part of a cat.

If the whole image were a single token, there would be no separate patches to compare. It would just be a crude summary, instead of letting the model pay attention to parts of it.

An image is also really large. Even a small 224 x 224 color image would have about 150k values (224 x 224 x 3). So encoding all that into one token would lose a lot of detail.
