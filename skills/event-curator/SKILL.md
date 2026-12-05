---
name: event-curator
description: Find, rank and recommend upcoming tech summits, conferences and meetups for a person based on their role, interests and goals. Use when someone asks which tech events, conferences or summits they should attend, or wants a regular shortlist of relevant events in a city or country.
license: MIT
---

# Event Curator

Finds upcoming tech events, scores each one against a person's profile, and returns a short, ranked list that says what to attend and why. It works for any city or country. Reference lists for recurring events are in `references/`.

## 1. Load or build the profile

Look for a profile in this order:

1. A profile the user gives in the conversation.
2. A file named `event-profile.md` (or a path the user names) in the working directory.
3. A row in a spreadsheet or database the user points to. One row per person, with the fields below.

If there is no profile, ask for these fields in one message and save the answers in `event-profile.md` using the format in `references/profile-template.md`:

- Role and seniority, and the next role they are aiming for
- 3-6 topics they care about
- Home city, and the cities or countries they will travel to
- Purpose: learning, hiring, job search/networking, selling, or speaking
- Budget per event (free only / up to an amount / any)
- People, roles or companies they want to meet
- Event types to exclude

Never put the profile in this file. It holds personal information.

## 2. Search

Use the agent's web search tool, running the queries in parallel where possible. Build the queries from the profile, covering today through the next 3 months. Take the year from today's date and never hard-code it.

- Topic queries, such as "<topic> conference <city> <month year>" and "<topic> summit <country> <year>".
- Recurring series: if `references/` has a file for the user's country or city (for example `references/india.md`), check whether each series there has announced its next edition.
- Event listing sites: luma.com, meetup.com, allevents.in, konfhub.com, hasgeek.com, eventbrite.com, plus any local sites the reference file lists.

Read a single event page only when the search result leaves its date, venue, price or registration status unclear.

Don't scrape ticketing sites that block automated access. Many of their events appear on the listing sites above anyway.

## 3. Filter hard

Search results are full of past events. Apply these rules strictly:

- Drop any event whose date has passed, or whose upcoming date can't be confirmed.
- A recurring series with no announced date goes under "Watch for", with the month it usually runs. It never goes in the main list.
- Merge duplicates found on different sites.
- If the user keeps a history of events already shown to them (a `seen-events.md` file, or a sheet tab), drop events already listed there unless their details have changed.

## 4. Score and rank

Score each event out of 10:

| Factor | Points | Question |
|---|---|---|
| Topic fit | 0-4 | How closely does the agenda match the profile's topics? |
| Audience fit | 0-3 | Will the people this person wants to meet be there? |
| Practicality | 0-2 | Do the location, date and cost work for them? |
| Signal | 0-1 | Credible organizer, named speakers, past turnout? |

Keep events scoring 6 or more. Mark the top 1-3 as **Attend**.

## 5. Output

Start with the recommendations. For each event:

- **Name**: date, city/venue, cost, link
- Score, plus a verdict: Attend / Consider / Skip unless...
- Why it fits *this person*, in one or two sentences tied to their goals. Don't just describe the event.
- Next action: register by a date, apply to speak, request an invite, or who to reach out to.

Then add a short "Watch for" list. Keep the whole output short.

Never invent dates, prices or speakers. If something isn't confirmed, say "not confirmed".

## 6. Record

If the user keeps a history, add each event shown to it with these columns: profile name, event, event date, city, score, verdict, link, date first shown. That way the next run only surfaces new or changed events.

## Running on a schedule

If the agent supports scheduled or recurring runs, this skill can run weekly without supervision. Do steps 1-6 without asking questions. Send the result as a notification starting with "New this week: N events". If nothing new scores 6 or more, send one line: "Nothing new worth attending this week."

## Multiple people

For each person, load their profile, then run steps 2-6 separately. Search results can be shared across people, but each person's scores and output are their own.
