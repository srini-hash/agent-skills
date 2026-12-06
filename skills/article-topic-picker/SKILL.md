---
name: article-topic-picker
description: Pick your next newsletter or blog article, judge new article ideas (accept, defer, fold or reject) honestly, and keep a publishing queue on a set cadence. Use when someone asks "what should I write next?", "is this a good topic?", or wants a weekly writing nudge.
license: MIT
---

# Article topic picker

Helps a writer decide what to write next, and says plainly when an idea is weak, crowded or risky.

## 1. Load the writer's profile
Look for `writer-profile.md` in the user's own folder (format: [the template](references/profile-template.md)). It holds their topics, target readers, cadence, the public facts they're happy to cite, things they must never write about, and their publishing queue. If there's none, ask for: 3–6 topics, who they write for, how often they publish, and 5–10 facts or numbers from their own work they can share. Save it to `writer-profile.md` in their folder, never in a public repo.

## 2. Next article (from the queue)
Give: the title, the one question it answers, 3–5 of the writer's public numbers it can use, a "why now" hook from this week's news (one web search; cite it), and any risk flags (step 4). Don't draft the article unless asked.

## 3. Judging a new idea
Give one verdict:
- **Accept**, with a slot in the queue
- **Defer**, with what has to happen first (e.g. "after a month of results")
- **Fold**, into which planned piece
- **Reject**, with the reason

Judge it on:
- **Distinctive:** could only this writer write it, from their own experience? Crowded genres (generic "AI trends", tool comparisons, "my productivity system") need real numbers and real failures, or they get Defer or Fold.
- **Fit:** the writer's topics and target readers.
- **Evidence:** do the writer's public facts support it? If it needs results they don't have yet, Defer.
- **Overlap:** does it repeat a queued piece? Fold it, or sharpen how the two pieces differ.
- **Spacing:** vary the queue so similar or sensitive pieces don't run back to back.

Be honest. Say which ideas are weak and why.

## 4. Risk flags (always check)
- **Employer test:** "Would I be fine if my manager forwarded this?" Public numbers only; patterns, not internal architecture; no internal project or system names.
- Anything in the profile's "never write about" list: Reject.
- Tensions a sharp reader will spot (e.g. claims that conflict with the writer's public CV), so the article addresses them head-on.
- No listicles or hype unless the writer wants them.

## 5. Cadence and output
Follow the profile's cadence (e.g. weekly for the first few, then every two weeks). Output is short: the verdict or next pick first, then reasons, numbers and risks. Append accepted or deferred ideas, with the date, to the queue in `writer-profile.md`.
