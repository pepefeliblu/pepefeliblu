---
title: "The Infinite Surface of AI: What No One Tells You"
pubDate: 2026-12-04
description: "AI is everywhere now, even in your WhatsApp. But strip the buzzwords and you're left with a very powerful text predictor. Here's how to stay ahead of a tool that grows faster than you can learn it."
author: "Juan Rueda"
tags: ["ai", "llm", "software-engineering", "agents", "career"]
image: "/pepefeliblu/images/blog/ai-timeless-tips.webp"
published: true
---

<figure style="text-align: center;">
    <img src="/pepefeliblu/images/blog/ai-timeless-tips.webp" alt="A small figure in a coat stands beside an enormous brass horn that stretches to the horizon, holding a tiny bucket of paint" width="500" style="display: block; margin: 0 auto; border-radius: 10px;" />
    <figcaption style="font-size: 0.9em; color: #666; margin-top: 10px;">
        The horn stretches forever but holds exactly π cubic units of paint. That's AI development in one image.
    </figcaption>
</figure>

I opened WhatsApp to send a voice note and there it was: a blue circle, a chat prompt, an AI assistant baked right into the app. No install, no opt-in. Just there. I had the same jolt on YouTube a few days later, an "Ask" button sitting quietly next to a video I was watching.

Here's the thing: [Meta AI landed inside WhatsApp in April 2024](https://en.wikipedia.org/wiki/Meta_AI), and [YouTube's conversational AI tool rolled out the same year](https://blog.youtube/inside-youtube/2024-in-youtube-ai/) as a Premium feature. These are not niche developer tools. These are apps that billions of people open every single day, and they now have chat.

That stopped me cold. Not because it's scary. Because it made me realize the conversation about AI has been happening in the wrong room.

## What "AI" Actually Is

Let's be honest: "Artificial Intelligence" is a marketing term at this point. What we actually have are [Large Language Models](https://en.wikipedia.org/wiki/Large_language_model), and the most accurate way to describe them is as very sophisticated text prediction engines.

Picture a matrix of dials, millions of them. Each one controls the "weight" of a connection inside a neural network, nudging the model toward one word or away from another. Training turns those dials by exposing the model to enormous amounts of human-written text until its predictions match what a person would actually say. The result is a system that is *brilliant at completing patterns*, not one that understands or reasons the way you do.

This is not a dismissal. It is a superpower. But knowing what it is tells you exactly where it breaks.

If you want to go deeper, the paper that started the modern era is ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762) by Vaswani et al. (2017). It introduced the Transformer architecture that powers every major LLM today, including the ones writing back to you in WhatsApp.

## Gabriel's Horn and the Paradox of Progress

There is a shape in mathematics called [Gabriel's Horn](https://en.wikipedia.org/wiki/Gabriel%27s_horn), sometimes called Torricelli's Trumpet. It narrows forever, stretching to infinity along its axis. The paradox: its volume is finite (exactly π cubic units), but its surface area is infinite. You could fill it with paint, but you could never paint it.

I keep thinking about AI development this way.

The *interior* of the horn is AGI, the actual bounded goal. It's real, it's finite, we might reach it. But the *surface* we are traveling across to get there is infinite. Every new model, every new benchmark, every new capability is another step along that surface, and the surface never ends.

LLMs are not moving through the inside. They are racing across the outside, faster and faster, without getting closer to the core. This is not failure. It is a genuinely useful thing. But it is not intelligence.

## Context is Everything

One of the most practical things to understand about how LLMs work is the concept of context. The model does not remember you. It does not have opinions. What it has is a *context window*: the conversation you are currently in, plus any instructions it was given up front.

Every response is a prediction of the best next token *given that specific window*. Change the context, change the output entirely. This is why a vague prompt gives a generic answer and a precise one gives something sharp.

Understanding this is worth more than any AI course. The model is not smart or dumb. It is shaped by what you put in front of it.

## Agents: a Fancy Word for Rules and Context

From there, the step to agentic tools is smaller than it looks. Tools like [Claude](https://www.anthropic.com/claude), [Kiro](https://kiro.dev), and [Gemini](https://deepmind.google/technologies/gemini/) are essentially LLMs with a persistent, structured context. The "agent" part means: a defined set of rules, a set of tools the model can call, and a loop that keeps the conversation going until a goal is met.

That's it. It's not magic. It's context engineering.

What makes it powerful is the tooling. When an agent can read files, run commands, and browse the web, the prediction engine suddenly has hands. And *that* is where things get genuinely interesting.

## The Outage Nobody Is Talking About Honestly

In July 2024, a faulty update from [CrowdStrike](https://en.wikipedia.org/wiki/2024_CrowdStrike-related_IT_outages) brought down 8.5 million Windows machines worldwide. Airports, hospitals, banks. The largest IT outage in recorded history, costing Fortune 500 companies an estimated $5.4 billion.

It was not caused by AI. But it happened at exactly the moment when AI was being handed serious engineering responsibilities. The same systems too fragile to survive a bad sensor update are being asked to auto-merge pull requests and deploy to production.

Kernel code is still hand-written. Microprocessor assembly is still hand-written. The bridge between "LLMs generate code" and "that code runs safely at the lowest layers of the stack" has not been built yet. We are on the surface of the horn, and the surface is very, very long.

## How to Stay Ahead

Here's my honest answer: stop trying to learn AI and start using it.

Every week a new model drops. Every month a new paradigm. You cannot read your way ahead of this curve. What you can do is find a workflow that fits you and get deep enough that you understand what the tool is actually doing.

For me that has been [Kiro Crew](https://kiro.dev), which bundles agentic tooling, memory, and scheduling into a single layer I can reach from the same editor I already use. Combined with a router like OmniRouter that can dispatch to whichever model fits the task, it stops feeling like a race and starts feeling like a practice.

The goal is not to know every model. The goal is to understand *prediction, context, and tools* well enough that you can direct any of them.

That understanding doesn't expire when the next version drops.

---

*The horn is infinite. But you only need to travel far enough to do useful work.*
