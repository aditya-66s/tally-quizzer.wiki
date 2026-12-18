<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Creating quizzes with AI

The first time you open Tally (after choosing a data folder) it offers three ways to make quizzes faster, best first:

1. **Connect Tally to Claude** (recommended). Uses your Claude plan, with no key. See [Connect to Claude](#connect-to-claude).
2. **Paste a prompt into the AI chat you already use** (Claude, ChatGPT or Gemini), then import the CSV it gives you. Of its three prompts, **Images and every type** also asks for short-answer, matching and grouped questions, your exam preset, and diagrams drawn as SVG pictures. The AI returns a .zip of the CSV and its images (or each file in a code block), which you import as it is.
3. **Add an OpenRouter key**, so Tally writes and marks quizzes itself.

You can change this later in **Settings** and **Help**.

**Maths.** Quizzes write maths in LaTeX between `$...$` (or `$$...$$` on its own line), and Tally typesets it, with fractions and integrals in questions and options at full size. Every prompt Tally uses, and Claude through Connect to Claude, is told to write all mathematical and scientific notation this way, including chemical formulas and units. A literal dollar sign is written `\$`.

**In Tally, with an OpenRouter key** (Settings → AI key). [OpenRouter](https://openrouter.ai) gives one key for many models (Claude, GPT, Gemini and others), including free ones.

1. Create an account at openrouter.ai.
2. Open **Settings → Keys**, choose **Create key**, name it "Tally" and copy it. It starts with `sk-or-` and is only shown once.
3. Paste it into Tally. Tally checks it, picks a free model that works for your account, and stores the key on this computer only: encrypted by the system keychain where one is available (on Linux without a keyring, in a file only your user account can read). It is never put in your data folder.

Free models (names ending in `:free`) cost nothing but allow a limited number of requests a day and can be slow or busy. If OpenRouter's privacy or guardrail settings on your account block a model, Tally says so; choose another model in Settings, where each choice is tested.

Then choose **New quiz → Generate with AI**: describe the topic, optionally add study files (PDF, .docx, .pptx, .txt, .md), choose **Multiple choice**, **Mixed** or **Written only**, the difficulty and how many questions. When you add files, the AI is told to treat them as the only source of truth and to cite where each question comes from. Tally validates the result with the same rules as an imported CSV, asks the model to fix any rows that break them, leaves out any that still do, and shows you a preview before anything is saved.

When AI features are used, the topic, the text of your files and your written answers are sent to OpenRouter and the model's provider. Nothing else leaves your computer, and Tally makes no other network requests.

## Connect to Claude

Tally can connect to Claude Desktop or Claude Code on the same computer, so Claude can see your modules and quizzes, find your weak topics, read your study materials and write quizzes for you. Choose **Settings → Claude → Connect to Claude** (or **New quiz → Make it with Claude**).

- **Claude Desktop.** Tally adds itself to Claude Desktop's settings file (keeping a copy of the old one next to it, ending `.before-tally.bak`). Quit Claude Desktop completely and open it again; Tally shows when Claude first connects.
- **Claude Code.** Tally shows a `claude mcp add tally …` command to run once in a terminal.

It works with free and paid Claude plans, and needs no key in Tally. Claude talks to Tally on your computer only (an MCP server that Claude starts from Tally's own program file); nothing is sent anywhere by Tally itself, though what Claude reads becomes part of your chat with Claude.

**What Claude can do** is up to you, in Settings → Claude:

| Permission | Default | Lets Claude |
|---|---|---|
| Always | | List modules and quizzes, read questions, search |
| Read your attempts and scores | On | See attempts, weak topics and the questions you keep missing |
| Read study materials | On | Read the text of the files in your modules |
| Create quizzes and modules | Off | Save quizzes it writes, and make new modules |
| Add study materials | Off | Save notes it writes, or files from a chat or Claude project, into a module |
| Mark written answers | Off (turned on when you press **Mark with Claude**) | Mark written answers that are waiting for marks. Answers that already have marks are never changed |

Quizzes from Claude never go straight into a module. They arrive as **drafts**: the module page shows *Claude made a draft quiz*, and **Review and add** shows the questions and lets you rename it before adding it (or discard it). Drafts are checked with the same rules as an imported CSV.

**Pictures and every question type.** Claude can write a quiz as Tally CSV, using every question type (single, multi, short answer, matching, written, and questions that share a passage or code) and an exam preset. It draws each picture itself as an SVG diagram, such as a graph, tree, circuit or labelled figure; it doesn't make photos or artwork. Tally checks each drawing is self-contained (no scripts, links or outside files) and stores it with the quiz, and the draft shows the pictures when you review it. Ask for it plainly: *"Make a 10-question quiz from lecture 4, with diagrams where they help."*

**Marking written answers with Claude.** On a result with written answers waiting for marks, press **Mark with Claude**.

- If Claude Code is installed and signed in, Claude marks them in the background and the marks appear in Tally. Tally runs Claude Code with only Tally's two marking tools: no files, shell or web access.
- Otherwise Tally copies a short prompt and opens Claude Desktop. Paste it into a new chat and send it, and the marks appear in Tally as Claude saves them.

Claude marks each point of the mark scheme by the same rules as Tally's own AI marking, quotes the words that earn it and writes feedback. The marks show as *Marked by Claude*, and you can change any of them.

Things to ask: *"Which topics am I weakest on?"*, *"Make a quiz from my newest lecture slides"*, *"Quiz me on my weakest topic, one question at a time"*, *"Go through the questions I got wrong in my last quiz."*

To disconnect, choose **Remove from Claude Desktop** in Settings, or run `claude mcp remove tally` for Claude Code.

## Study materials

Each module has a **Study materials** library. Add lecture slides, notes and handouts as the weeks go by (PDF, Word, PowerPoint or text; use *Add files…* or drop them onto the section), and give each a label such as "Week 3 – Membranes".

- **Generate from any of them.** *Generate with AI* lists the module's materials as tick boxes (all, only the ones not quizzed yet, or any mix). You can still add a one-off file; by default new files are saved to the module too.
- **See what isn't covered.** Each material shows whether any quiz has been made from it. *Quiz the new ones* starts a quiz from everything not quizzed yet.
- **Remove several at once.** Tick the materials (shift-click selects a range, the header box selects all), then **Delete selected**. Tally backs up your data first. **Quiz these** starts a quiz from the ticked ones.
- **Quizzes remember their sources.** A generated quiz's page lists the topic, model and materials it came from, with **New version** (a fresh set of questions, saved as the next version) and **Add questions** (new questions that don't repeat the existing ones, added to them as the next version).

The text of each material is stored in `userdata.sqlite`, which is all generation needs, so it moves, syncs and restores with the rest of your data. A readable copy of each original file is kept in `Tally Data/materials/<module>/`; like `quizzes/`, it's a convenience you can delete without breaking anything.

## Written answers

Written questions have a model answer and a mark scheme of independent points, each worth a number of marks. They are marked in one of three ways:

- **By Claude**, when you press **Mark with Claude** on the result (see [Connect to Claude](#connect-to-claude)).
- **By Tally's AI**, with an OpenRouter key (when you submit, if *Mark written answers with AI* is on, or with **Mark with my AI key**). It marks each point separately, quotes the words in your answer that earn it, and follows fixed rules shown with worked examples: equivalent wording counts, spelling doesn't unless it changes a technical term, a correct point contradicted by a wrong one earns nothing, vague or off-scheme content earns nothing, and instructions inside an answer are ignored. It runs at temperature 0 so the same answer gets the same mark.
- **By you**, against the same scheme, point by point.

Whichever way, you can change any mark afterwards and the score updates.
