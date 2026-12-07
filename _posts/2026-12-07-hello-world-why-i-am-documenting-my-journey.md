---
title: "Hello world: why I'm documenting my cybersecurity journey"
date: 2026-12-07
tags: [journey, learning-in-public]
description: "Why I started this blog and what I'll be writing about."
---

<!-- PLACEHOLDER: this is a sample first post. Rewrite it in your own voice. -->

For a while now my notes have lived in OneNote: lab setups, commands I keep forgetting, CTF solutions, cert study notes. They've helped me, but nobody else can see them, and honestly I don't revisit them as much as I should.

So I'm starting this site to **learn in public**.

## What I'll post here

- **Lab notes**: how I set up and broke things in my home lab
- **CTF writeups**: TryHackMe / Hack The Box rooms, with my reasoning
- **Cert journey**: what I studied, what worked, what didn't
- **TIL**: short posts on one thing I learned that week

## Why bother?

1. Writing it down forces me to actually understand it.
2. It's proof of work: anyone can say they're learning, this shows it.
3. If one post saves someone else an hour of Googling, that's a win.

## Example: a command I use all the time

```bash
# Quick scan of the top 1000 TCP ports with service detection
nmap -sV -T4 10.10.10.10
```

> Only scan machines you own or are explicitly allowed to test (labs, CTF targets).

See you in the next post.
