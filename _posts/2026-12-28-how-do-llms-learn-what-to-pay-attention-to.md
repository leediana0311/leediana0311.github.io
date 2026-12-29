---
layout: post
title: "How do LLMs learn what to pay attention to?"
date: 2026-12-28 12:00:00 +0000
tags: [llms, attention]
---

In my [last post]({% post_url 2026-12-28-how-do-llms-understand-images-and-videos %}), I wrote that in "I sat on the river bank," the word "bank" pays a lot of attention to "river." But how does the model know to pick "river," and not a word like "the"?

## What I learned

It learns by **guessing which word comes next**. Take this sentence:

> I sat on the river bank and watched the ___

If "bank" ignores "river," the model might guess "teller." But the real word is "water," so the model would get it wrong. Then, it adjusts its weights so that "river" counts more next time. After doing this over huge volumes of text, it becomes skilled at finding the words that matter.

The cool part is that the next word is already there in the text. So every sentence comes with its own answer key, and people don't have to label anything.

## Next steps

I still don't fully get how the model actually calculates these scores or stores what it learns. I know it has something to do with "queries" and "keys," so I'm going to watch [3Blue1Brown's video on attention](https://www.youtube.com/watch?v=eMlx5fFNoYc) next.
