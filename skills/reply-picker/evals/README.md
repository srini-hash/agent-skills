# reply-picker eval

A small, fictional test set for the reply-picker skill.

- `sample-profile.md`: a made-up user profile.
- `cases/<id>/post.md`: what the agent sees. `cases/<id>/expected.json`: the expected call. Don't show it to the agent under test.
- `grader.md`: pass/fail questions plus a run-level check.

Run it: give a fresh agent the skill, `sample-profile.md` and all the posts. Ask for Keep / Skip / Flag with a reason, a draft for each Keep or Flag, and the final 3 picks. Grade the output with a separate agent using `grader.md`.

To test your own setup, copy this folder, swap in your profile and 6–10 real posts you've already decided on.
