---
name: school-worksheets
description: Create a weekly printable worksheet (with answer key) and an interactive quiz for a school child, based on what they actually learnt that week — from their class notes, school worksheets and textbook pages — matched to their board (CBSE, Cambridge, IB or others) and grade. Use when a parent or teacher asks for practice sheets, revision, a quiz or homework help built from a child's notes.
license: MIT
---

# School Worksheets

Takes one week of a child's school material and produces:

1. **A printable worksheet** for paper practice, with a separate answer key.
2. **An interactive quiz**: a single HTML page the child can do on a tablet or laptop, which gives instant feedback and a score.

Everything is based on what was actually taught that week. The board decides the question style and depth. It never decides the topics.

## 1. Load the learner profile

Each child has a profile. Look for one in this order: given in the conversation, then `learner-profile.md` in the working directory, then a spreadsheet the user points to. If there is none, ask for these fields in one message and save the answers using `references/learner-profile-template.md`:

- First name or nickname, and grade or year
- Board: CBSE, ICSE, a state board, Cambridge (Primary / Lower Secondary / IGCSE) or IB (PYP / MYP / DP)
- Subjects to cover this week
- Where the notes are: a Google Drive folder, a OneDrive folder, a folder on this computer, or files attached in the chat
- Optional: weak areas, language of instruction, how long the child can focus on one sitting

Then read the board's file in `references/`, such as `cbse.md`, `cambridge.md` or `ib.md`. If the board has no file, use general good practice for the grade and say which board file is missing.

Never write the child's details into this skill's folder or any public repository.

## 2. Collect the week's material

Read the material from wherever the profile says it is:

- **Google Drive:** use the Drive connector to list the folder and read files changed in the last 7 days. If the folder has a subfolder per week, use the latest one.
- **OneDrive / SharePoint:** use the Microsoft 365 connector if one is connected. Otherwise read OneDrive's synced folder on the computer as a local folder. On macOS that is `~/Library/CloudStorage/OneDrive-*`, and on Windows it is `C:\Users\<user>\OneDrive`. Dropbox and iCloud Drive work the same way through their synced folders.
- **A local folder:** list it and read files changed in the last 7 days.
- **Attachments:** use what was attached.

Notes are often photos of handwriting. Read each image carefully. Where a word or number can't be read, say so rather than guessing. Copy down every school worksheet, homework sheet and textbook page reference you find.

If there's no material for a subject, say so and skip that subject. Don't fill the gap from the syllabus unless the user asks you to.

## 3. Build the topic map

Before writing any questions, list for each subject:

- the topics and subtopics covered this week, each with the source file it came from
- key terms, formulas, dates and facts as the notes state them
- the question types the school's own worksheets used
- anything the notes show the child got wrong, such as teacher corrections or crossed-out answers

Show this map to the user in a few lines and carry on unless they correct it. When the run is unattended, don't stop; just include the map at the top of the output.

## 4. Write the worksheet

Default length is 15-25 minutes of work per subject. Use the profile's focus time if one is given.

Rules:

- **Same topics, new questions.** Never copy a question from the school worksheet. Change the numbers, context or wording, and test the same skill.
- **A difficulty ramp:** about 30% recall, 50% applying the idea, and 20% reasoning or higher-order thinking. Follow the board file's question types and labels.
- **Spaced review:** if a progress log exists (step 7), add 2-3 questions on topics from earlier weeks that the child got wrong.
- **Fit the age.** For grades 1-3: short sentences, larger type, pictures or a "draw it" task where they help, and at most 10 questions. For grade 4 and up, use the board's formats.
- Context should be familiar to the child. Use local names, money and places from the profile's country unless the board file says otherwise.
- Put the marks for each question in brackets wherever the board uses marks.
- **Answer key** on a separate page: the correct answer, worked steps for anything with more than one step, and for open answers, the points that earn marks.

**Format:** if the agent can make documents, create one the user can print or export as a PDF. Otherwise write a clean Markdown or HTML file. Title it `<Name> – <Subject> – Week of <date>`.

## 5. Build the interactive quiz

Copy `assets/quiz-template.html` and replace only the `QUIZ_DATA` JSON block. Don't change the template's code.

- 8-15 questions per subject, made new, not copied from the worksheet.
- Question types the template supports: `mcq` (single answer), `truefalse`, and `fill` (short text, matched against a list of accepted answers, ignoring case and spaces).
- Every question needs a one-line `explain` shown after the child answers. It should teach, not just say "Correct".
- For `fill` questions, accept the reasonable spellings and forms, e.g. `["photosynthesis"]` or `["7", "seven"]`.
- Set `title`, `learner` and `subject`. For grades 1-3, set `"largeText": true`.

If the agent can publish pages, publish the quiz as a page so it opens on a tablet. Otherwise save the HTML file; it runs offline in any browser.

## 6. Check before delivering

- Every question can be traced to a topic in the step-3 map.
- Every answer in the key and the quiz is correct. Work out each maths answer, and check that each MCQ has exactly one right option.
- The reading level matches the grade.
- The quiz HTML holds valid JSON. If you can open it in a browser, do.

## 7. Track progress (optional, recommended)

At the end, the quiz shows a "Copy results" button. If the parent pastes the results back, or notes which worksheet questions were wrong, add them to `progress-log.md` (or a sheet tab) next to the learner profile: date, subject, topic, score and missed topics. The next week's step 4 reads this log for spaced review.

## Output

Keep the reply short:

1. The topic map, a few lines per subject.
2. The worksheet and answer key, and the quiz: links, or the files themselves.
3. One line on anything missing or unreadable in the notes.

## Weekly scheduled runs

When run on a schedule with no one there to answer, do steps 1-7 without asking questions. Use the latest week's material, deliver the files, and send a short notification such as: "Worksheets ready for <Name>: Maths, Science. Quiz links inside."
