<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Studying a module

Each module has its own preset, topic list (in **Module settings**) and statistics. Its **Study** panel draws on every quiz in the module (the latest version of each, each question once by id):

- **Generate a set** picks N questions, optionally only from chosen topics, sources or traps, and optionally more often from your weak topics (a topic you always get wrong is picked about three times as often as one you always get right). Questions that share a stem stay together, so a set can run a question or two over N. The module's preset applies: its scoring, and in exam mode a time limit of the preset's pace × N.
- **Redo my mistakes** asks every question whose latest answer was wrong or partly wrong.
- **Review due** is spaced repetition: a question you get right comes back after 1 day, then 3, 7, 14, 30 and 60; partly right moves it back a step; wrong brings it back at once. Most overdue first.

Sets are practice runs: they don't count as numbered attempts at any quiz, but every answer adds to each question's history. In results, each question shows its source, its traps, every past answer to it (✓/✗), and when it is next due.

### Pace

With a time limit, results compare your time with the target per question, the time limit spread over the exam's questions (12 minutes for FC1, 4.8 for CS1), overall and by topic. Turn on **Show whether I'm on pace** (in Quiz settings, at the start of an attempt, or when generating a set) for a note by the clock while you answer: *On pace* while your time fits the target for the questions answered plus the one in hand, otherwise how far behind you are.

### Exporting

**Results** can export the attempt's answers, and **History** every answer in the attempts it shows, as CSV (for a spreadsheet) or JSON. One row per question answered: `attempt_id`, `attempt_date`, `module`, `quiz`, `set`, `attempt_number`, `practice`, `question_id`, `position`, `topic`, `traps`, `source`, `type`, `my_answer`, `correct_answer`, `score`, `marks`, `correct` and `time_seconds`. Answers use the CSV's own option letters whatever order they were shown in (`A;C`, matching as `1:B;2:A`). **Attempts CSV** in History still exports one row per attempt.
