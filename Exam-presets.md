<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Exam presets

A preset sets a quiz up like a real exam and checks the file against that exam's rules when you import it. Tally knows three:

| Preset | The exam | Scoring | Import checks |
|---|---|---|---|
| **FC1** | 10 questions in 2 hours (12 minutes each); one or more right options | All or nothing with negative marks per option ([`option_marks`](Quiz-CSV-format#scoring-modes)), at least 0 per question | A warning for any choice question without `option_marks` |
| **CS1** | 25 questions × 4 marks in 2 hours (4.8 minutes each); one answer from five | All or nothing, no penalty for a wrong answer; Tally warns about blanks before you submit | **Refuses** a row without exactly five options, without exactly one right answer, or whose E isn't "None of the other answers" (E is then pinned). Empty `marks` become 4; other marks are a warning |
| **ELA** | 2 hours; any number of right options; equal marks | Partial credit with penalties for wrong ticks (as in Moodle), at least 0 per question | A warning when questions are worth different marks |

A file with fewer questions than the exam (10 for FC1, 25 for CS1) gets a warning only; the pace target stays the exam's.

Choosing a preset sets the quiz's scoring, time limit and blank-answer warning; you can still change any of them in **Quiz settings**. Where penalties apply (FC1, ELA), Tally doesn't nag about unanswered questions, since a blank is safe; where they don't (CS1), it warns before you submit, since a guess can only help.

The preset comes from, in order: your choice on the import page; a **settings file** next to the CSV; the module's preset (**Module settings** on the module page). Choose *None* on the import page to import without one.

### Settings files

A small JSON file beside the CSV, or in the same .zip, can hold the quiz's settings. Tally looks for `<name>.tally.json`, then `<name>.json`, then `tally.json` (for `cs1-2024.csv`: `cs1-2024.tally.json`, …):

```json
{ "preset": "CS1", "time_limit": 120, "show_pace": true }
```

| Key | Value |
|---|---|
| `preset` | `FC1`, `CS1` or `ELA` |
| `scoring` | `all_or_nothing`, `partial` or `custom` |
| `time_limit` | minutes, or `null` for none |
| `time_warning` | `true` to warn with 15 minutes left |
| `shuffle_options` | `false` to keep answers in the CSV's order |
| `warn_unanswered` | `true` to warn about blanks before submitting, `false` never to |
| `show_pace` | `true` to show whether you are on pace while answering |

Keys can also be written in camelCase (`timeLimit`). A mistake in the file is listed with the CSV's problems, by key. [`samples/cs1_example.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/cs1_example.csv), [`samples/fc1_example.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/fc1_example.csv) and [`samples/ela_example.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/ela_example.csv) are short examples of each preset, each with its settings file.
