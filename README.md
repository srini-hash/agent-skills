# agent-skills

Everyday agent skills by [@srini-hash](https://github.com/srini-hash): school worksheets and quizzes, a tech-event curator, and more. They're built in Hyderabad, India, and can be adapted to other regions.

The skills use the open [Agent Skills](https://skills.sh) `SKILL.md` format, so they work with Claude, Claude Code, Cursor and other agents that support skills.

## How regions work

Each skill keeps its general method in `SKILL.md`. Anything specific to a place or a curriculum, such as recurring events or exam-board conventions, goes in `references/<region>.md`. To use a skill somewhere new, add a reference file for your region or board. You don't need to change the skill itself. Pull requests are welcome.

## Skills

| Skill | What it does |
|---|---|
| [event-curator](skills/event-curator/SKILL.md) | Finds upcoming tech summits, conferences and meetups, scores them against your role, interests and goals, and tells you which to attend and why. Supports several people's profiles and weekly scheduled runs. |

## Install

```bash
npx skills add srini-hash/agent-skills
```

To install a single skill:

```bash
npx skills add srini-hash/agent-skills -s event-curator
```

## Using event-curator

1. Ask your agent something like: *"Which tech summits should I attend in the next three months?"*
2. On the first run it asks for your profile (role, topics, cities, budget, goals) and saves it to `event-profile.md`. To fill it in yourself instead, start from [the template](skills/event-curator/references/profile-template.md).
3. You get a ranked shortlist. For each event it gives a verdict, why it fits you, and what to do next.
4. Optional: run it weekly. Agents that support scheduled tasks can run it each week and notify you only about new events.

India's recurring events are listed in [references/india.md](skills/event-curator/references/india.md). For another country or city, add a file next to it in the same format.

## Coming next

- **school-worksheets**: weekly worksheets and interactive quizzes built from a child's class notes and school worksheets, for CBSE, Cambridge and IB.

## License

MIT
