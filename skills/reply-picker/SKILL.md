---
name: reply-picker
description: Find a few social posts (X, Substack, Reddit) worth replying to each day on your topics, and draft a short reply for each in your own voice. Drafts only; you post. Use when someone asks what to reply to, or for a daily brief.
---

# Reply picker

Pick the few posts worth your time to reply to, and draft a reply that sounds like you.

## Before you start
Read the user's profile file (`reply-profile.md` in their own folder, built from [the template](references/profile-template.md)). It holds:
- topics, accounts and communities to watch
- how many picks a day and how many replies a week they aim for
- account mix (small expert accounts vs big accounts)
- voice rules and one or two example replies they liked / pieces they disliked
- **public facts** they're happy to cite, and anything they must never say
- posts to always skip, and posts to flag rather than skip

If there's no profile, ask for: 3–6 topics, 3–10 accounts, and 2 example replies they liked, then save them to `reply-profile.md` in the user's own folder (not a public repo). Don't guess.

## 1. Gather (last 72 hours)
- **X:** if a logged-in browser is available, read only. Search the watched accounts (`(from:a OR from:b) since:<date>`, Latest) and topic searches on Top with practitioner words, e.g. `(<topic terms>) (we OR our OR my) min_faves:8 lang:en since:<date> -filter:replies -filter:links`.
- **Substack:** fetch each watched newsletter's `/archive` for recent posts.
- **Reddit:** many agent tools can't open Reddit. Use posts the user pastes; otherwise say it was skipped.

## 2. Choose (default 3)
- Follow the profile's account mix (default: 2 small expert accounts, 1 big).
- **Keep:** practitioners sharing real data or a real postmortem; people who disagree with evidence; on-topic.
- **Skip:** politics, hot topics, engagement bait, listicles, hype, vendor promos, and anything in the profile's skip list.
- **Flag, don't skip:** anything the profile lists as "your call" (e.g. posts about the user's own employer).
- Only pick a post if the user's public facts add something the post is missing.

## 3. Draft
- 2–4 sentences. Lead with the point. Use one real number from the user's public facts if it fits. End with a specific question when it opens a conversation.
- Follow the profile's voice rules. Never invent experience or numbers. Never use private or internal names.
- Avoid AI-sounding patterns: "it's not X, it's Y" contrasts, neat lists of three, twist endings, heavy em dashes, self-praise.

## 4. Output (draft only)
For each pick: platform, account and its size (small / mid / big), link, date, engagement, one line on why, the draft reply. Then a short "Skipped" list with reasons. Never post, like, follow or DM.

## Measuring it
Track conversations started and impressions per reply. Add the user's verdict on each draft (posted / edited / skipped, and why) back into the profile's examples.
