---
title: "I built my own website tonight (theory: yes, hands-on: zero) lol"
date: 2026-12-08
tags: [journey, learning-in-public, website]
description: "From not knowing what GitHub Pages was to a live site at jeremypaulruiz.com in one night, for about $10 a year."
---

For the longest time I wanted a personal website. Somewhere I could link on LinkedIn and actually *show* what I've been doing in cybersecurity, instead of just listing it. All my notes, labs and CTF stuff were sitting in OneNote where nobody (including future me) ever looked at them.

The funny part: I work in cybersecurity, so I *know* this stuff on paper. DNS records, domains, certificates, I deal with them in investigations all the time. But knowing how DNS works and actually setting up hosting, buying a domain and pointing it somewhere yourself are two very different things. I'd never done the hands-on part, so I kept putting it off.

Tonight I finally did it. And honestly? It feels weird seeing my name as a domain, but awesome at the same time hahaha.

## What it cost me

| Thing | Cost |
|---|---|
| Hosting (GitHub Pages) | **Free** |
| Editor (Pages CMS) | **Free** |
| Domain (jeremypaulruiz.com via Cloudflare) | **~$10/year** |

That's it. No monthly subscription, no website builder plan.

## How it went, step by step

1. **Picked the "free hosting + own domain" route.** I compared blog platforms, website builders and doing it myself. A simple static site on GitHub Pages won: free, fast, and common in the security community.
2. **Made a GitHub account and a repo called `jeremypaulruiz.github.io`.** That special name is what tells GitHub "this is a website".
3. **Dragged the site files into GitHub in the browser.** No terminal, no installing anything. A minute later the site was live. That moment was 🔥.
4. **Filled in my info.** Name, headline, About page, my TryHackMe, LetsDefend and KC7 profiles.
5. **Set up Pages CMS** so I can edit with normal forms and a Word-like editor instead of touching files.
6. **Bought my domain on Cloudflare** and pointed it at GitHub with a few DNS records.
7. **Added a "random" section** for stuff that isn't strictly cybersecurity, because it's *my* site lol.

## Things that tripped me up (so they don't trip you up)

- **"My changes aren't showing!"** They were. My browser was showing an old saved copy. `Ctrl + Shift + R` forces a fresh load. Learned that one twice.
- **Sometimes GitHub just doesn't publish.** One update sat there unpublished. Checking the **Actions** tab shows whether the build passed or failed.
- **Cloudflare's orange cloud.** When adding DNS records, set them to **DNS only** (grey cloud) or GitHub can't issue the HTTPS certificate.
- **Ignore the shiny buttons.** Cloudflare offered to "deploy a site with Workers" and Pages CMS offered to "auto-generate" my config. I didn't need either. Stick to the plan.
- **Time zones are real.** GitHub runs on UTC, I'm in the Philippines (UTC+8), so a post dated "today" can be "tomorrow" for GitHub. Small thing, but it hid a post on me.

## Why I'm sharing this

Because if you're in security (or anything technical) and you've been thinking "I should have a site but I don't know web stuff", you can absolutely do this in an evening. I used a general-purpose LLM as my guide, had it walk me through everything click by click, and just kept asking questions whenever I got lost. No shame in that, that's literally how we learn in this field.

Here's the thing though: everyone has ideas. I had this one for years. The tools to do it are free and the help is one question away. What actually makes the difference is **execution**, sitting down and doing it, even when you don't fully know what you're doing yet.

The banner on my LinkedIn says *"Just make it exist first, you can make it good later."* This site exists now. Making it good is the next part.

Next up: turning my OneNote notes into proper writeups. Stay tuned.
