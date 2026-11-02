# AI instructions for Introduction to Marketing

This file is for AI assistants working on this book only. The platform's general rules for writing chapters are in `tools/system-files/authoring-chapters.md` in the monorepo (also published at https://availabooks-system.pages.dev/authoring-chapters.md), and they apply here too. Where this file and that one disagree, this file wins for this book.

This file, `CLAUDE.md` and `reference/` are not published. The build reads only `chapters/`, `assessments/` and `images/`.

## About this book

*Introduction to Marketing* is the textbook for an introductory undergraduate marketing course in a business school. It's written for sophomores and juniors with no earlier marketing coursework. It covers the core of the discipline (strategy, the environment, buyer behavior, research, segmentation and positioning, and the 4Ps), and it stays current by showing throughout how AI is changing each part of marketing practice.

- **Class:** one 14-week semester, one chapter per week. Chapter 14 is a capstone in which students finish the marketing plan they have built since chapter 2.
- **Outcomes:** by the end, students can analyze a market, choose segments and positioning, make decisions across the 4Ps, read basic marketing metrics, combine these in a short marketing plan, and use AI tools critically along the way.
- **Tone:** clear, direct and practical. Speak to the reader as "you". Prefer concrete business examples to abstraction. Be even-handed about AI: neither hype nor alarm.

The level and outcomes were the assistant's best guess, which the author accepted for now. Revisit them if the author changes them.

## How to treat AI in the book

AI is a major theme, but it doesn't take over the book. It appears in two ways in every chapter:

1. **A section on how AI is changing the chapter's topic**, such as AI in pricing or AI in research. It covers what AI does well, where it fails, and what stays a human judgment.
2. **A "Try it with AI" exercise**, in which the reader uses an AI assistant on a marketing task and then checks the output against real sources, data or the chapter's frameworks. Chapter 14 doesn't have one. Its "Documenting AI use" section does the same job.

Rules for readers, introduced in chapter 1 and applied throughout:

- **Disclose it.** Say when and how AI helped with your work.
- **Verify it.** AI can invent facts, figures and sources. Check every claim that matters against a real source before you rely on it.
- **Protect data.** Don't paste confidential, customer or personal data into a public AI tool.
- **Own the decision.** AI can draft and suggest, but the judgment, and the responsibility for it, is yours.

## Conventions

### Files and names

- Chapter files are `chapters/NN-slug.md`. Each `id` in `config.json` is the slug, such as `introduction` for `01-introduction.md`.
- **No `#` (H1) headings.** The build adds the chapter title. Use `##` and `###`, unnumbered.
- **Never hard-code a chapter number in text.** Link with `[Title](id){.book-link}` using the ids in `config.json`.

### Chapter structure

1. A **Learning Objectives** box (a `.learning` div wrapping a numbered `.objectives` list).
2. An **opening** of one to three paragraphs that sets up the chapter with a scene from the Lumen Cycles case or a real marketplace situation.
3. The **`##` sections** from the chapter's plan, in order. Concepts come first, then an example, then what the concept means for a marketer's decisions.
4. The **AI section** for the chapter.
5. **`## Lumen Cycles: ...`**: what the chapter means for the running case, ending with the part of the marketing plan the reader drafts this week ("Your marketing plan" in bold).
6. **`## Try it with AI`**: the exercise (not in chapter 14).
7. **`## Summary`**: a short paragraph or two.
8. **`## Review Questions`**: five to eight numbered questions that mix recall, application and discussion.

### Callouts

- `.term` defines a key term the first time it appears, as a blockquote: `> **Value proposition** — The full set of benefits...`. Use the same wording for the term everywhere afterward.
- `.note` gives background, `.tip` gives practical advice, `.caution` warns about a common mistake, and `.review` holds a short "check your understanding" prompt.

### AI conversations

Show prompts the reader can try as `.ai-conversation` blocks. Replies aren't captured yet, so mark each one `status="pending"` and describe what the reply needs to contain in a "Needs:" line, the way the stats book does:

```markdown
::: {.ai-conversation prompt="The exact prompt the reader types." assistant="Claude" status="pending"}
Needs: what a good reply covers, and what the text after this block expects from it.
:::
```

Never write a reply and present it as real AI output. The text around a pending block should work whatever the reply says. For example, it tells the reader what to check rather than quoting the reply.

### The running case

The book's running example is **Lumen Cycles**, a fictional e-bike company described in `reference/case.md`. Use only the facts in that file, and add new case facts there when a chapter needs them, so chapters stay consistent.

### Facts and examples

- Real companies and well-known, stable marketing examples are welcome. Never invent statistics, quotes, studies or survey results and attribute them to real sources. When a number is needed, use the fictional case, say it's illustrative, or describe the trend without a figure.
- Describe fast-changing AI products in general terms ("AI shopping assistants", "AI answer engines") rather than by product version, so the text doesn't date quickly.
