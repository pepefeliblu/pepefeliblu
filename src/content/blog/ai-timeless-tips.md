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
        The horn stretches to infinity. The paint bucket does not. Sound familiar?
    </figcaption>
</figure>

A friend shared a YouTube video on WhatsApp. I tapped it. YouTube opened, but so did the chat with her, right there in the app. The conversation had followed the video. I didn't have to switch back to WhatsApp to reply.

That feature [shipped in June 2026](https://blog.youtube/news-and-events/youtube-in-app-video-sharing-messaging/). YouTube removed direct messaging in 2019 and brought it back seven years later, rebuilt around cross-app sharing. And Spotify did something similar: it launched [in-app DMs in August 2025](https://techcrunch.com/2025/08/26/spotify-launches-a-messages-feature-in-a-bid-to-become-more-social/), so you can share a track and have the conversation without leaving the player.

A video platform and a music player both shipping chat, within months of each other. That's not a coincidence. Chat is not a weekend project. It used to take quarters of planning and a dedicated team. The fact that it's now a sprint tells you something about what has changed in software development. And what changed is AI in the loop.

That's the moment I started thinking seriously about where this is actually going.

## What "AI" Actually Is

Let's clear something up first: "Artificial Intelligence" is a marketing term. What we actually have are [Large Language Models](https://en.wikipedia.org/wiki/Large_language_model), LLMs, and the honest description of an LLM is a very sophisticated text predictor.

Picture a matrix of dials, millions of them. Each dial controls the weight of a neuron, nudging the model toward one word or away from another. Training is turning those dials, over and over, against an enormous corpus of human-written text, until the predictions match what a person would actually say. That's it. No understanding. No reasoning. Pattern completion at a scale we've never seen before.

The 2017 paper that started the modern era is called ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762). It introduced the Transformer architecture that powers every serious LLM running today. Worth at least skimming if you want to understand the actual machinery, not the marketing.

## Gabriel's Horn

There is a shape in calculus called [Gabriel's Horn](https://en.wikipedia.org/wiki/Gabriel%27s_horn), sometimes called Torricelli's Trumpet. It narrows forever, stretching to infinity along its axis. The paradox: its volume is finite, exactly π cubic units, but its surface area is infinite. You could fill it with paint. You could never paint it.

I keep thinking about AI progress this way.

The *interior* of the horn is AGI, the actual bounded goal: real machine intelligence. We may get there. But the *surface* we travel across to reach it is infinite. Every new model, every benchmark, every new capability is another step across that surface. The surface never ends.

LLMs are racing across the outside, faster every year. That race is genuinely useful. It is what shipped YouTube's messaging feature and Spotify's DMs faster than any previous engineering cycle could have. But racing across an infinite surface is not the same as arriving at the core. Confusing the two is where all the panic and all the hype come from.

## Context is the Whole Game

The most practical thing to understand about LLMs is the context window. The model has no memory of you. No opinions. What it has is a window: the current conversation and whatever instructions it was given up front.

Every response is a prediction of the best next token *given that specific window*. Change the window, you change the model. Same weights, completely different behavior. This is why a vague prompt gives a generic answer and a precise one with good context feels almost telepathic. Anthropic and OpenAI have both demoed this directly: same base model, different context, different personality entirely.

Understanding this is worth more than any course on prompt engineering.

## Agents Are Just Context with Hands

The step from LLMs to agentic tools is smaller than it looks. When people say "AI agent" they mean: an LLM with a structured context, a defined set of rules, and a set of tools it can call. That's the whole thing. [Claude](https://www.anthropic.com/claude), [Kiro](https://kiro.dev), [Gemini](https://deepmind.google/technologies/gemini/). A prediction engine that can read files, run code, browse the web. The prediction engine has hands, and that changes what engineering teams can ship in a sprint.

## The Outage

On November 12, 2026, [Microsoft 365 went down for nearly 24 hours](https://en.wikipedia.org/wiki/2026_Microsoft_outage). Outlook, Teams, SharePoint, Defender. 70+ countries. A latent bug in Exchange Online gateway servers, sitting undetected for three months, lined up with a routine failover and a capacity dip. The whole stack collapsed.

Copilot went down with it. The AI layer is not separate infrastructure running on hardened servers somewhere. It is woven into the same plumbing that couldn't survive a health check cascade.

That is the thing worth sitting with. The biggest software company in the world, at the peak of its AI push, just had one of its worst recent outages. And the AI products that are supposed to be the future of work went offline with the email server.

Kernel code is still hand-written. Microprocessor assembly is still hand-written. The gap between "LLMs generate plausible code" and "that code runs safely at the lowest layers of the stack" has not been closed. We are on the surface of the horn, and the surface is very long.

## Finding Your Footing

You are not going to outlearn this by reading about it. A new model drops every few weeks. A new paradigm every few months. The only move that actually compounds is finding your own tools, going deep enough to understand what they are doing, and building a practice around that.

For me that has been [Kiro Crew](https://kiro.dev). Agentic tooling, memory, scheduling, all inside the editor I already use. With a router like OmniRouter that dispatches to whichever model fits the task, it stops feeling like a sprint and starts feeling like a craft.

The goal is not to know every model. It's to understand *prediction, context, and tools* well enough that you can direct any of them. That understanding doesn't rot when the next version drops.

The horn is infinite. You don't need to paint the whole surface. You just need to know which part of it you're standing on.

---

*Stay curious, stay skeptical, and keep the paint bucket close.*
