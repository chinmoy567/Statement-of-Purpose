# CLAUDE.md — Statement of Purpose (SOP) Workspace Instructions

This repository is a self-contained **LaTeX + Claude Code** workspace for researching, drafting, refining, auditing, and compiling Statements of Purpose (SOPs).

---

## 0. University Context Files

Each university folder has its own `SOP/<University>/<name>-content.md` (same base name as its `.tex` file) with that university's links, verified facts and open items. **Read it before working on that university's SOP, and update it whenever any of these change.** Keep personal details out of it.

---

## 1. Directory & File Structure

- `build/` — Directory for all LaTeX auxiliary files (`.aux`, `.log`, `.out`, `.toc`, `.fls`, `.fdb_latexmk`, `.synctex.gz`). Keep the workspace root and `SOP/` free of auxiliary clutter.
- `SOP/<University>/` — One folder per university, holding its tailored `.tex` and `.pdf` (e.g., `SOP/University-of-Calgary/UCalgary-MEng-Software-ECE.tex`).
- `SOP/` — Working directory used by the SOP agent pipeline for structured intake notes, voice profiles, stories, research notes, outlines, markdown drafts, and audit reports:
  - `SOP/01-intake.md`, `SOP/01b-voice-profile.md`, `SOP/01c-stories.md`, `SOP/samples/`
  - `SOP/02-program-research.md`, `SOP/02b-positioning.md`, `SOP/03-outline.md`
  - `SOP/04-draft-v1.md`, `SOP/05-draft-v2.md`, `SOP/universities/<name>.md`
  - `SOP/06-review.md`, `SOP/07-ai-audit.md`, `SOP/08-uniqueness-audit.md`, `SOP/09-fact-check.md`, `SOP/teacher-read.md`, `SOP/readability-report.md`, and edit logs.
- `.claude/skills/` — Modular SOP skills (`sop-*`).
- `.claude/agents/` — Specialized SOP subagents (`sop-*`).

---

## 2. Compile Rules

**Mandatory: every change to a `.tex` file, however small, is recompiled in the same turn, so its PDF always matches the source.** Do not wait to be asked. The user can also type **`compile`** (default target: all three files in `SOP/`).

1. **Compile twice**, sending all output to `build/`, so `Page X of Y` resolves:
   - A file in `SOP/<University>/`, run from inside that folder:
     ```powershell
     pdflatex -interaction=nonstopmode -halt-on-error -output-directory=../../build <name>.tex
     pdflatex -interaction=nonstopmode -halt-on-error -output-directory=../../build <name>.tex
     ```
2. **Move the PDF** from `build/<name>.pdf` to sit next to its `.tex`, replacing the old one.
3. **No junk files** (`*.aux`, `*.log`, `*.out`, `*.toc`, `*.fls`, `*.fdb_latexmk`, `*.synctex.gz`) in the root or `SOP/`. They belong only in `build/`.
4. **Verify**: check the exit code and `build/<name>.log` for errors, missing references and severe overfull boxes. Report the PDF path and page count, and check any page limit. If compiling fails, fix it before committing.

---

## 3. Workflow Integration (`.claude/skills/` & `.claude/agents/`)

Follow the end-to-end workflow defined in `.claude/skills/sop-write/SKILL.md` and orchestrate the existing agents and skills in `.claude/agents/` and `.claude/skills/` rather than writing generic prose in one shot.

### Phase A — Raw Material & Voice
- **`sop-interviewer`** (uses `sop-intake`) -> collects facts, experiences, metrics, and goals into `SOP/01-intake.md`. Ask in small batches (3–4 questions).
- **`sop-voice-analyst`** (uses `sop-voice-profile`) -> studies `SOP/01-intake.md` and writing samples in `SOP/samples/` to produce `SOP/01b-voice-profile.md`.
- **`sop-story-miner`** (uses `sop-story-mining`) -> surfaces specific, memorable, non-generic stories into `SOP/01c-stories.md`.

### Phase B — Strategy & Outlining
- **`sop-researcher`** (uses `sop-program-research`) -> verifies official prompt, word/page limit, deadlines, 2–4 faculty with recent papers/projects, labs, and courses into `SOP/02-program-research.md`.
- **`sop-positioning-strategist`** (uses `sop-positioning`) -> defines the applicant's core angle and differentiators in `SOP/02b-positioning.md`.
- **`sop-outliner`** (uses `sop-outline`) -> creates paragraph-by-paragraph structure and word budgets in `SOP/03-outline.md`.
- **Gate**: Pause and obtain user approval on `SOP/03-outline.md` before drafting.

### Phase C — Drafting & Iterative Editing
- **`sop-drafter`** (uses `sop-opening-hook`, `sop-draft-section`, `sop-fit-paragraph`, `sop-voice-profile`, `sop-ai-tells`) -> writes `SOP/04-draft-v1.md`.
- **`sop-humanizer`** (uses `sop-ai-tells`, `sop-humanize-rewrite`, `sop-rhythm-and-voice`, `sop-specificity-pass`) -> strips AI patterns and restores authentic voice.
- **`sop-plain-english-writer`** (uses `sop-plain-english`, `sop-word-choice`) & **`sop-word-choice-advisor`** (uses `sop-word-choice`) -> simplifies inflated phrasing and fixes collocations.
- **`sop-sentence-naturalizer`** (uses `sop-natural-sentences`) -> rewrites machine-sounding lines using concrete details.
- **`sop-flow-editor`** (uses `sop-flow-and-transitions`) -> connects paragraphs logically without stock transition phrases.
- **`sop-grammar-checker`** (uses `sop-grammar-rules`) -> fixes grammar, articles, prepositions, tense, and punctuation.
- **`sop-readability-analyst`** (uses `sop-readability-check`) -> audits word count, sentence length, passive voice, and repetition; loop back if targets miss.
- **`sop-editor`** (uses `sop-edit-checklist`) -> final line polish and strict word-limit compliance.

### Phase D — University Tailoring & LaTeX Formatting
- **`sop-university-tailor`** (uses `sop-university-tailoring`) -> produces tailored per-university drafts (`SOP/universities/<university>.md`).
- Format each tailored university version into `SOP/<University>/<file>.tex`:
  - Escape LaTeX special characters (`&`, `%`, `$`, `#`, `_`, `{`, `}`) properly.
  - Use `--` for en-dashes and `---` for em-dashes; use proper LaTeX quotes (`` ``...'' ``).
  - Compile to PDF and verify page count and layout.

### Phase E — Quality Gates (Must Pass Before Submission)
- **`sop-ai-auditor`** (uses `sop-ai-tells`, `sop-specificity-pass`) -> must score 8+/10 on "sounds human and specific" (`SOP/07-ai-audit.md`).
- **`sop-uniqueness-auditor`** (uses `sop-uniqueness-test`) -> passes name-swap, university-swap, and generic-SOP checks (`SOP/08-uniqueness-audit.md`).
- **`sop-teacher-reader`** (uses `sop-teacher-reader-test`) -> busy professor skim test (`SOP/teacher-read.md`).
- **`sop-reviewer`** (uses `sop-final-check`) -> admissions committee rubric verdict `"ready"` (`SOP/06-review.md`).
- **`sop-fact-checker`** -> verifies every claim against `SOP/01-intake.md` and `SOP/02-program-research.md` (`SOP/09-fact-check.md`).
- Re-run grammar, readability, and line-editing checks on each tailored version in `SOP/` before final compilation.

---

## 4. Interactive Refinement & Integrity Rules

1. **Verify missing details before drafting**: Never start drafting until you have confirmed:
   - Target degree (MS / PhD / etc.), program name, and university
   - Intake term and official SOP prompt
   - Strict word limit and/or page limit (and paper size preference: Letter vs. A4)
   - Verified CV/academic details (degree, GPA/rank, key projects/research with metrics, publications, roles)
   - Target faculty members, labs, or courses of interest (or permission to research them)
2. **Never fabricate information**:
   - Do not invent metrics, project outcomes, dates, titles, publications, faculty interests, or anecdotes.
   - If a detail is missing, ask the user in focused batches (3–4 questions at a time) or insert an explicit `[PLACEHOLDER: ...]` marker in the draft / `.tex` file.
3. **Human-in-the-loop checkpoints**:
   - Always pause for user review after the outline and after major drafts.
   - Ensure the user can read every line aloud and defend every claim in an interview.

---

**Write everything; trim only when told.** While writing or updating an SOP, add everything the user tells you. Ignore word and page limits, and do not delete, shorten or condense any existing sentence. Trim only when the user asks for it. This overrides the word-limit steps in Sections 2 and 3 until then.

---

**Paragraph and page rule (STRICT; applies to every SOP, outline and draft).**
1. Each paragraph holds one set of related information, and everything about that topic goes in that one paragraph.
2. Inside a paragraph, information runs in chronological order (earliest to latest).
3. Each page carries only one argument. Do not mix arguments on a page; start a new page for a new argument.
4. Arrange all information in an organized way: group by topic, then order by time. Nothing is scattered across paragraphs.

---

## 5. Version Control Rules (Strict)

**Every single change, however small, is committed and then pushed immediately.** The user has given standing permission for this; do not ask each time.

1. One logical change = one commit with a clear message. Do not batch unrelated changes.
2. For a `.tex` change: edit, compile (Section 2), then commit the `.tex` and its updated PDF together.
3. Commit all project files. `build/` is ignored by Git, so `git status` should be clean afterwards.
4. Run `git push` right after each commit. If the commit or push fails, tell the user; do not force-push.
5. This repository is **public**, and the user knows it and accepts it (stated 2026-12-19). Commit and push the user's own information (contact details, date of birth, grades, ID numbers, transcripts, CV, intake notes, writing samples) without warning or asking.
6. Ask before running `git init` or modifying `.gitignore`.
