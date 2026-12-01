---
title: "It worked on my laptop: the bug that only existed in production"
description: "I built RagaStream, a personal Android music app, to learn how to ship an app end to end. Everything worked on my laptop. In the installed APK, music didn't. Here's why."
date: "2026-12-02"
cover: "/blog/ragastream-dev-vs-prod/cover.png"
coverAlt: "Title card reading It worked on my laptop, next to a log panel where calls from a home IP return 200 OK and calls from a shared Render IP return 429 and then 403, above a two-lane diagram comparing the dev setup with the installed APK"
coverCaption: "Same code, different IP: the dev lane gets a 200, the production lane gets a 429 and then a 403."
---

It worked on my laptop. Then I installed the APK on my phone, signed in, opened a playlist and pressed play. Everything worked except the one feature the app exists for. No music.

The server logs had an answer, sort of: `429 Too Many Requests`, and a little later `403 Forbidden`. The same code had been fine on my laptop. I found this on 22 October 2026, and it taught me more about the gap between development and production than anything else I built this year.

## Why I built RagaStream

RagaStream is a personal Android music app. It isn't a product, it has one user (me), and I built it purely to learn how to take an app from first commit to an installed build on a real phone. I wanted something hard enough to be worth it: auth, a backend, a database, audio playback, and a lot of CRUD in a lot of shapes. Playlists, a library, liked songs, history, import. Each of those is the same create, read, update, delete problem wearing different clothes, which is exactly why I picked them.

The first commit went in on 18 March 2026. By 24 November the repo had 99 commits and I'd redesigned the UI three times. Total spend: ₹0, because everything runs on free tiers.

## The stack

- **App:** React Native, Expo SDK 57 and TypeScript. Zustand for app state, React Query for server state, expo-audio for playback. I tested in Expo Go and built the APK with EAS.
- **Backend:** FastAPI on Python 3.11, in Docker, on Render's free plan in the Singapore region.
- **Database and auth:** Supabase, for Postgres and for auth (JWT, with Google sign-in).

The Zustand and React Query split is deliberate. What the screen is doing and what the server knows are different kinds of state, and they're easier to reason about when they live in different places.

![Diagram titled Same code, different IP. In the dev lane, the app calls FastAPI on my laptop, which reaches a third-party audio source from a home internet IP and gets a 200. In the prod lane, the installed APK calls the same FastAPI code on Render's free plan, which reaches the same source from a shared outgoing IP and gets a 429, then a 403.](/blog/ragastream-dev-vs-prod/dev-vs-prod.png "Same code, different IP. The only thing that changed between the two lanes was where the server's requests came from.")

## The first problem was the boring kind

At first, music didn't even play locally. I fixed that, and for a while the app felt finished. Sign in, browse, build a playlist, press play: all of it worked on my laptop.

Then I did what I should have done much earlier. A full test of the installed APK, on my phone, against the deployed backend.

## The bug that only existed in production

Auth worked. Playlists, library, history and import worked. Playback didn't. The backend on Render was getting 429 Too Many Requests from the third-party source the audio comes from, and then 403.

My first instinct was the usual one: something must be out of date. I updated to the latest libraries. Same errors.

The 429 was the clue. A 429 doesn't mean your code is wrong. It means a service thinks whoever is calling it is calling too often, and the important word there is *whoever*.

On my laptop, requests to the audio source left from my home internet connection. One house, one person, a handful of requests. On Render's free plan, outgoing requests leave from IP addresses that are shared with many other apps. The source sees all of that traffic as coming from the same few addresses, and it rate-limits shared data-centre IPs. My own request rate barely mattered. I was sharing a limit with strangers.

Same code. Different IP.

That isn't a complaint about Render. Shared outgoing IPs are normal on free and shared infrastructure; it's part of how a free tier can be free. The bug was my assumption that my server would see the internet the way my laptop does.

## Making the app behave under rate limits

I couldn't control who else used those IPs. I could control how my backend behaved when the source pushed back. Retrying straight away is the worst option: it adds load to a service that has just asked you to slow down, and in a music app it shows up as one skipped song after another.

So every call to the source now goes through a small policy:

| Rule | What it does | Why |
|---|---|---|
| At most 2 calls to the source at once | Caps concurrency | Bursts trip limits fastest |
| After a 429, cool down for 10 s, doubling up to 5 min | Exponential backoff | Gives the limit time to reset |
| Random jitter on every cooldown | Spreads retries out | Otherwise every waiting request retries in the same instant |
| A longer Retry-After wins | Respects the server's own hint | The source knows its limit better than my guess |
| Fail fast during a cooldown | No call goes out while cooling down | The app gets a clear answer instead of a hanging request |
| Identical simultaneous requests share one fetch | Single-flight | Five screens asking for the same thing cost one call |
| The app shows "busy" | Honest UI | Better than a silent retry that skips songs |

That made the app far better behaved under rate limits. It did not fix the problem on its own, and I want to be clear about that, because "add exponential backoff" gets offered as the answer to every 429. Backoff changes how your app behaves under a limit. It doesn't lift the limit. If the limit sits on a shared IP you don't control, being polite just makes you a polite client that still gets refused.

RagaStream plays music now. How that part works isn't what this write-up is about. The lesson that transfers to any project is the gap between the environment you test in and the one you ship to.

## The second surprise: the server goes to sleep

Render's free plan puts a service to sleep after about 15 minutes without traffic. The next request wakes it, and that takes about a minute. On my laptop the server was always awake, so I'd never seen it.

For a personal app that's fine, as long as the app expects it, so RagaStream is built to tolerate a slow first request instead of treating it as a failure. If you build on a free tier, that first minute is part of your design whether you plan for it or not.

## A checklist before you call your first deployed app done

1. **Test the installed build on a real phone**, against the deployed backend, not only the dev setup.
2. **Your laptop's IP is not your server's IP.** Any third-party API can treat a shared cloud IP differently from a home connection.
3. **Free tiers sleep.** Design for a slow first request.
4. **Treat a 429 as a signal**, not a glitch: cap concurrency, back off with jitter, respect Retry-After, fail fast while cooling down.
5. **Tell the user what's happening** instead of silently retrying.

## Building it with a coding agent

I built RagaStream with Claude Code as my coding agent, and the git history says so: the commits are co-authored by Claude Opus 5.5. I did the architecture, the product decisions, the testing on my phone and the debugging. I won't put a percentage on the split, because there isn't an honest one.

What I will say is that the bug wasn't in the code. It was in the gap between two networks, and I only found it by installing the app and pressing play. A coding agent amplifies the architecture you give it. It doesn't test your assumptions for you.

## What I'm not claiming

- **This is one app with one user.** It's a learning project, not a load test.
- **It's not a review of Render.** Shared outgoing IPs and sleeping free instances are normal trade-offs of free hosting, and the free plan did what free plans do.
- **Backoff is not a fix for being refused.** It made my app behave better. It didn't change the source's limit.
- **The repo is private.** It was a learning project, so I'm describing the architecture rather than sharing the code.

## What's next

RagaStream also has a small recommendation engine with an offline evaluation script, and that deserves its own write-up.

If you've hit a bug that only showed up after you deployed, I'd like to hear about it. Mine was a 429 from an IP I didn't own.
