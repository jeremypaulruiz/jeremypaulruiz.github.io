---
title: "Hello world: why I'm writing this down"
date: 2026-12-07
tags: [journey, learning-in-public]
description: "Why a working defence analyst started a blog, and what I'll be writing about."
---

<!-- PLACEHOLDER: a suggested first post. Rewrite anything that doesn't sound like you. -->

For years my notes have lived in OneNote: KQL queries I keep reaching for, investigation steps, CTF solutions, things I learned the hard way. They've been useful to me, but nobody else can see them, and I don't revisit them as often as I should.

So I'm starting to write them up in public.

## What I'll post here

- **Hunting & detection:** KQL queries for Sentinel and what they actually catch
- **Investigation lessons:** how I approach an alert, built from labs and public data (never client data)
- **CTF writeups:** the reasoning behind the solve, not just the flag
- **TIL:** short notes on one thing I learned that week

## Why bother?

1. Writing it down forces me to understand it properly.
2. It gives back to a community I've learned a lot from.
3. If one post saves another analyst an hour, that's a win.

## Example: a query I reach for often

```kql
// Failed sign-ins by account and IP in the last 24 hours
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize Failures = count() by UserPrincipalName, IPAddress
| where Failures > 10
| order by Failures desc
```

Just make it exist first. You can make it good later.
