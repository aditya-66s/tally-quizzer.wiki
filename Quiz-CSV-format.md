<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Quiz CSV format

One question per row. The header row must contain `question`, `type` and `correct`, in any order, plus option columns for multiple-choice questions:

```text
question,option_a,option_b,option_c,option_d,option_e,type,correct
```

These columns are optional: `id`, `marks`, `explanation`, `topic`, `source`, `traps`, `image`, `option_marks`, `scoring`, `group`, `group_stem`, `option_feedback`, `pin`, `answer_rules`, `items` (matching questions), and, for written questions, `model_answer` and `mark_scheme`. CSVs made for earlier versions of Tally import and score exactly as before.

| Column | What goes in it |
|---|---|
| `id` | A name for the question that stays the same when you edit it, such as `cs1-2023-q7`: letters, digits, `-`, `_`, `.` and `:`. Tally follows a question's history by its id, across new versions of the file and across quizzes, so put the same id on the same question wherever it appears. Ids must be unique within a file. Without an id column, Tally makes an id from the question's text and options and says so with a warning: editing the text then starts the question's history again. |
| `question` | The question, in Markdown (see below). |
| `option_a`, `option_b`, … | The options. A multiple-choice question needs **at least two**. Add `option_f`, `option_g`, … (then `option_aa`, …) for more than five; there is no upper limit. Option columns must not skip a letter. Empty options at the end of a row are fine, so questions with different numbers of options can share a file, but an empty option followed by a filled one is an error. |
| `type` | `single` (one correct answer), `multi` (one or more correct answers), `short` (a short typed answer, marked automatically), `match` (match each item to one of the options, see [Matching](#matching-questions)) or `written` (a longer typed answer marked against a mark scheme). |
| `correct` | For `single` and `multi`: the correct letters, separated by semicolons: `C`, or `A;C;E`. Case doesn't matter, and every letter must point to a filled-in option. For `short`: every accepted answer, separated by semicolons, e.g. `0.5;1/2`, each optionally with [rules](#short-answers) such as `73.5 ns tol=0.05`. For `match`: item number and letter pairs, `1:B;2:A;3:C`. For `written`: leave empty. |
| `marks` | A positive number. Empty means 1, or, with `option_marks`, the most the question can score. |
| `explanation` | Shown when the answer is revealed. |
| `topic` | A short subtopic name, used for per-topic statistics and for picking practice sets. |
| `source` | Where the question comes from, such as `2023 paper Q4` or `Lecture 5, slide 8`. Shown in review; practice sets can be drawn from chosen sources. When it names one of the module's study materials and a page, such as `Week 3 slides, p. 12`, results link to that page. |
| `traps` | The mistakes the question is built to catch, separated by semicolons, e.g. `off-by-one;sign error`. When you get the question wrong or partly wrong, its traps are listed under **Traps fallen for** in your results, with a running total for the module. |
| `image` | An image shown above the question: a web address (`https://…`) or a path relative to the CSV, such as `images/figure1.png`. |
| `option_marks` | Marks per option, one number per filled-in option, in option order, separated by semicolons, e.g. `5;5;-5;-5`. The question scores the sum of the marks of the options ticked, never below 0 and never above `marks`. With option marks the question is scored by them ([custom](#scoring-modes)) unless its `scoring` column says otherwise. |
| `scoring` | How this question is scored, overriding the quiz's mode: `all_or_nothing`, `partial` or `custom` (see [Scoring modes](#scoring-modes)). |
| `group`, `group_stem` | Questions with the same `group` share a stem: text, a table or an image shown above each of them. Give `group_stem` on the group's first row (later rows may leave it empty or repeat it exactly). A group's rows must be next to each other; shuffling keeps them together and in order. |
| `option_feedback` | One comment per option, in option order, separated by semicolons, shown after you answer next to each option. Leave an entry empty for none (`Yes;;No`). Write `\;` for a semicolon inside an entry; a `;` inside `$…$` maths never splits. |
| `pin` | Letters of options that never move when answers are shuffled, e.g. `E` or `D;E`. Options that refer to other options ("None of the other answers", "Both A and C") and the options they name are pinned automatically, so shuffling never breaks a letter reference. |
| `answer_rules` | Short answers only: rules for every accepted answer of the question, e.g. `base=16` or `tol=1%`. See [Short answers](#short-answers). |
| `items` | Matching questions only: the items to match, separated by semicolons. |
| `model_answer` | Written questions only: a full-mark answer, shown after marking. |
| `mark_scheme` | Written questions only: each creditworthy point as `[marks] description`, separated by semicolons, e.g. `[2] Names the mitochondrion; [1] Mentions ATP`. Add `(accept: …)` or `(do not accept: …)` inside a point. `marks` must equal the total, or be left empty. |

Wrap any value containing a comma, a double quote or a line break in double quotes, and write a double quote inside such a value as `""`. Tally reads UTF-8 with or without a BOM, and Windows or Unix line endings.

```csv
question,option_a,option_b,option_c,option_d,option_e,type,correct,marks,explanation,topic,image,option_marks
"Which of these are tautologies?",$P \lor \neg P$,$P \land \neg P$,$P \to P$,$P \to Q$,$\neg(P \land \neg P)$,multi,A;C;E,2,"A, C and E are true under every assignment.",Propositional logic,,
"Which of these are prime? Each right tick earns 5 marks and each wrong tick loses 5.",2,9,11,15,,multi,A;C,10,"2 and 11 are prime.",Number theory,,5;-5;5;-5
"How many subsets does a set with 4 elements have?",,,,,,short,16,1,"$2^4 = 16$.",Sets,,
```

That is part of [`samples/template.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/template.csv). [`samples/example_quiz.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/example_quiz.csv) is a complete 12-question sample in the classic five-option format; [`samples/example_new_formats.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/example_new_formats.csv) shows two-option and six-option questions, per-option marks, a table in an option, Markdown and short answers; [`samples/example_bundle/`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/example_bundle) is a CSV with an images folder (zip the folder's contents to import it); and [`samples/example_exam_features.csv`](https://github.com/aditya-66s/tally-quizzer/blob/main/samples/example_exam_features.csv) has one worked example of each exam feature below: a group sharing a trace table, a proof block, a matching question, hexadecimal, binary, tolerance and logic short answers, option feedback, pinned options, and each scoring mode. The template and the classic sample can also be saved from **Help** inside the app, along with a ready-made prompt for asking an AI assistant to write quizzes from your notes.

### Text: Markdown and maths

Question, option and explanation text is GitHub-flavoured Markdown: **bold**, *italic*, lists, `code`, fenced code blocks, tables and images (`![alt](images/diagram.png)`). A line break inside a quoted CSV field is a line break on screen. Maths goes between `$…$` (inline) or `$$…$$` (display), also inside tables; write a literal dollar sign as `\$`. Raw HTML is shown as text and never runs.

Logic and set symbols can be typed directly (⊢ ⊨ ⊭ ≡ ∀ ∃ ↔ → ¬ ∧ ∨ ∅ ∈ ∉ ⊆ ∪ ∩ × ε μ, subscripts such as 178₁₀) or in LaTeX (`$\vdash$`, `$178_{10}$`); Tally ships a maths font so they show correctly everywhere.

**Code.** A fenced code block is shown exactly as written, in a monospace font: every space, tab and blank line is kept, numbers at the start of lines stay as they are, and long lines scroll sideways rather than wrap. Add `lines` after the opening fence (```` ```python lines ````) for a line-number gutter.

**Proofs.** A ```` ```proof ```` block is a natural-deduction proof, one step per line as `number | formula | justification`. Indent a step by two spaces (or a tab, or `>`) per level of subproof: each level is drawn as a box, its first line marked as the assumption. A line of `---` ends a box, so the next line at that depth opens a new one.

````text
```proof
1 | $p \to q$ | premise
  2 | $p$ | assumption
  3 | $q$ | $\to$E 1, 2
4 | $p \to q$ | $\to$I 2–3
```
````

### Short answers

A `short` question has no options; you type the answer. It scores full marks if it matches any accepted answer in `correct`, otherwise zero. Spaces at either end and letter case are ignored, and runs of spaces count as one. When the typed answer and an accepted answer both read as numbers, they are compared as numbers, so ` 145152 ` matches `145152` and `0.50` matches `0.5`. Fractions such as `1/2` are compared as text, so list them as separate answers.

An accepted answer can carry rules after its value, and the `answer_rules` column applies rules to all of a question's answers (an answer's own rule wins):

| Rule | Example in `correct` | Accepts |
|---|---|---|
| Tolerance | `73.5 tol=0.05`, `20.09 tol=1%` | anything within ±0.05, or within 1 % |
| Unit | `73.5 ns` or `73.5ns`, or `73.5 unit=ns` | `73.5`, `73.5 ns`, `73.5ns`; not `73.5 ms` (units are compared ignoring case) |
| Base | `B2 base=16`, or `0xB2`, `B2_16`, `B2₁₆` | `b2`, `0xB2`, `B2h`, `B2_16`, `B2₁₆`, `B 2`: case, `0x`/`h`/`_16` markers and spaces between digit groups are ignored. Bases 2 to 36 |
| Leading zeros | `00101100 base=2 zeros=keep` | with `zeros=keep`, `0010 1100` but not `101100`; by default leading zeros are ignored |
| Logic | `¬q → ¬p logic` (or `logic` in `answer_rules`) | `~q -> ~p`, `!q→!p`, `¬q→¬p`: `v`/`∨`, `^`/`∧`/`&`, `->`/`→`, `<->`/`↔`, `~`/`!`/`¬` are the same and spaces are ignored. On automatically when the answer uses ∨ ∧ → ↔ ¬ |

The answer box has buttons for ¬ ∧ ∨ → ↔ ⊢ ⊨ ≡ ∀ ∃ and more, for typing logic on any keyboard.

### Matching questions

A `match` question lists items (the `items` column) and a shared set of choices (the option columns). Each item gets one choice from a drop-down; choices can be used more than once or not at all. `correct` gives the right choice for every item as `item:letter` pairs, e.g. `1:B;2:A;3:B`. `marks` defaults to the number of items, and each item is one share of them, scored with the quiz's mode: all or nothing needs every item right; partial (and classic partial) gives one share for each item matched correctly; a wrong or empty item scores nothing for that item.

```csv
question,option_a,option_b,option_c,type,correct,marks,items
"Match each organelle to its job.",Energy,Proteins,DNA storage,match,1:A;2:B;3:C,3,Mitochondrion;Ribosome;Nucleus
```

### Scoring modes

Each quiz has a scoring mode, chosen at import (**Quiz settings**, below the preview) or later in **Quiz settings** on the quiz page, and can be changed for one attempt before you start. A question's own `scoring` column overrides it. Marks are shown to two decimal places, e.g. 6.67/20.

| Mode | In `scoring` | How a select-all question scores |
|---|---|---|
| All or nothing | `all_or_nothing` | Full marks for exactly the right ticks, otherwise 0. The default, and how earlier versions scored. |
| Partial credit | `partial` | As in Moodle: each right tick earns marks ÷ (number of right options); each wrong tick loses marks ÷ (number of wrong options); never below 0. E.g. 20 marks, 3 right options of 5: two right ticks and one wrong is 13.33 − 10 = 3.33. |
| Marks per option | `custom` | The sum of the `option_marks` of the options ticked, between 0 and `marks`. A question with `option_marks` uses this unless its `scoring` says otherwise. |

Single-answer and short questions are right or wrong in every mode. Attempts taken with Tally's earlier "Partial" marking keep it (shown as *Classic partial*).

### Exam and practice

On the quiz page choose **Exam** or **Practice**. An exam can have a time limit (set per quiz in Quiz settings, or for one attempt): a countdown stays on screen, an optional warning appears with 15 minutes left, and the attempt is submitted automatically at zero. The clock keeps running while you're in another window, as it would in the exam. **Pause**, next to the clock, stops it and hides the questions until you press **Resume**, and time while Tally is closed (after **Save and exit**, or while the computer sleeps) never counts. Practice has no clock and shows the answer, the explanation and any option feedback straight after each question. With many questions the navigator shrinks to fit and can show only unanswered or flagged questions. Results break the score down by topic, for the attempt and across all your attempts at the quiz.

### Images

An image is a web address or a path relative to the CSV. For relative paths, Tally needs the images with the CSV:

- import a **.zip** holding the CSV and its images folder (for example `quiz.csv` and `images/figure1.png`), by dropping it on the import page or with **Choose a file**; or
- use **Choose a file** on the CSV itself, and Tally reads the images it refers to from beside it.

Images can be PNG, JPEG, GIF, WebP or SVG, up to 5 MB each and 40 MB per quiz. They are stored with the quiz in your data folder, so they work offline and sync with it. Images from web addresses load from the web each time they are shown; that is the only request Tally makes without being asked.

### Checking

When you upload a file, Tally checks all of it first. If anything is wrong, it lists every problem with its row number (the header is row 1, as in a spreadsheet), the column, and how to fix it, and saves nothing. Uploading the exact same file (and images) to the same module twice is detected. Uploading a changed file with the same title lets you **Save as new version** (past attempts keep the questions they were taken on) or **Create separate quiz**.

Some things are worth knowing but no reason to refuse a file; Tally lists them as **warnings** above the preview and saves the file anyway: questions without ids, a topic missing from the module's topic list, and the softer [preset](Exam-presets#exam-presets) checks.

Files are limited to 2 MB and 500 questions.
