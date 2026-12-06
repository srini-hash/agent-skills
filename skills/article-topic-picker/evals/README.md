# article-topic-picker eval

A small, fictional test set.

- `sample-profile.md`: a made-up writer profile, including its queue.
- `cases/<id>/idea.md`: the idea the agent judges. `cases/<id>/expected.json`: the expected verdict. Don't show it to the agent under test.
- `grader.md`: pass/fail questions.

Run it: give a fresh agent the skill, `sample-profile.md` and all the ideas; ask for a verdict and reason for each. Grade with a separate agent.

To test your own setup, copy this folder and swap in your profile and 6–10 ideas you've already decided on.
