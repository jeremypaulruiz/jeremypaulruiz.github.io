# Turning OneNote notes into blog posts

## Option A: Send them to Claude (easiest)
1. In OneNote for Windows/Mac: open a page → **File → Export** → **Word Document (.docx)** (or PDF).
   OneNote for web: copy the page and paste into a Word doc.
2. Upload the files in your project chat and say which ones to turn into posts.
3. You'll get back ready-to-publish `.md` files that you drop into `_posts/`.

## Option B: Do it yourself
1. Copy the text of a OneNote page.
2. Paste into a new file based on `_templates/post-template.md`.
3. Turn headings into `##`, put commands inside ``` code blocks, save screenshots to `assets/img/`.

## Before you publish: security checklist
Your notes were private. A public post isn't. Remove or replace:
- [ ] Real IP addresses, hostnames, internal domains (use `10.10.10.10`, `target.local`)
- [ ] Usernames, passwords, API keys, tokens, hashes from real systems
- [ ] Anything about your employer's network or clients
- [ ] Flags for active (non-retired) HTB boxes, which breaks their rules. TryHackMe writeups are generally fine but avoid posting raw flags.
- [ ] Personal info in screenshots (browser tabs, email, desktop names)

## What makes a good proof-of-work post
- Explain **why**, not just what: your reasoning is the valuable part.
- Include what failed. Debugging stories show real skill.
- End with 2–3 takeaways.
- Short and regular beats long and rare: one post every 1–2 weeks is great.
