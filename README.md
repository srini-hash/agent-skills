# agent-skills

Everyday agent skills by [@srini-hash](https://github.com/srini-hash): school worksheets and quizzes, a tech-event curator, and more. They're built in Hyderabad, India, and can be adapted to other regions.

The skills use the open [Agent Skills](https://skills.sh) `SKILL.md` format, so they work with Claude, Claude Code, Cursor and other agents that support skills.

## How regions work

Each skill keeps its general method in `SKILL.md`. Anything specific to a place or a curriculum, such as recurring events or exam-board conventions, goes in `references/<region>.md`. To use a skill somewhere new, add a reference file for your region or board. You don't need to change the skill itself. Pull requests are welcome.

## Skills

| Skill | What it does |
|---|---|
| [school-worksheets](skills/school-worksheets/SKILL.md) | Turns a week of a child's class notes and school worksheets into a printable worksheet with answer key and an interactive quiz, styled for their board (CBSE, Cambridge, IB) and grade. Tracks missed topics and brings them back in later weeks. |
| [article-topic-picker](skills/article-topic-picker/SKILL.md) | Picks your next newsletter article from a queue, judges new ideas honestly (accept, defer, fold or reject), flags risky or crowded topics, and keeps a publishing cadence. |
| [event-curator](skills/event-curator/SKILL.md) | Finds upcoming tech summits, conferences and meetups, scores them against your role, interests and goals, and tells you which to attend and why. Supports several people's profiles and weekly scheduled runs. |

## Install

```bash
npx skills add srini-hash/agent-skills
```

To install a single skill:

```bash
npx skills add srini-hash/agent-skills -s school-worksheets
```

## Using event-curator

1. Ask your agent something like: *"Which tech summits should I attend in the next three months?"*
2. On the first run it asks for your profile (role, topics, cities, budget, goals) and saves it to `event-profile.md`. To fill it in yourself instead, start from [the template](skills/event-curator/references/profile-template.md).
3. You get a ranked shortlist. For each event it gives a verdict, why it fits you, and what to do next.
4. Optional: run it weekly. Agents that support scheduled tasks can run it each week and notify you only about new events.

India's recurring events are listed in [references/india.md](skills/event-curator/references/india.md). For another country or city, add a file next to it in the same format.

## Using school-worksheets

1. Ask your agent: *"Make this week's worksheets for my daughter."*
2. On the first run it asks for a learner profile: grade, board, subjects, and where the notes live (a Google Drive folder, a local folder, or attachments). The format is in [the template](skills/school-worksheets/references/learner-profile-template.md). Keep that profile in your own folder, not in a public repo.
3. You get a topic map of the week, a printable worksheet with a separate answer key, and a self-contained quiz page that works offline on a tablet.
4. Paste the quiz's "Copy results" text back to your agent, and missed topics will come back in next week's set.

Board guides: [CBSE](skills/school-worksheets/references/cbse.md), [Cambridge](skills/school-worksheets/references/cambridge.md), [IB](skills/school-worksheets/references/ib.md). To add ICSE, a state board or another country's curriculum, add a file to `references/`.

## Using article-topic-picker

1. Ask your agent: *"What should I write next?"* or *"Is this a good article idea: …?"*
2. On the first run it asks for your writer profile (topics, readers, cadence, public facts, things you never write about) and saves it to `writer-profile.md`. The format is in [the template](skills/article-topic-picker/references/profile-template.md). Keep it in your own folder.
3. You get the next article from your queue with a "why now" hook, or a verdict on your idea with reasons and risk flags.

## License

MIT
