# CLAUDE.md — Statement of Purpose (SOP) Workspace Instructions

This repository is a self-contained **LaTeX + Claude Code** workspace for researching, drafting, refining, auditing, and compiling Statements of Purpose (SOPs).

---

## 1. Directory & File Structure

- `sop.tex` — Clean, single-column master LaTeX SOP template (`article`, `geometry`, `lmodern`, `microtype`, `hyperref`, `xcolor`).
- `sop.pdf` — Compiled PDF output from `sop.tex`.
- `build/` — Directory for all LaTeX auxiliary files (`.aux`, `.log`, `.out`, `.toc`, `.fls`, `.fdb_latexmk`, `.synctex.gz`). Keep the workspace root and `sops/` free of auxiliary clutter.
- `sops/` — Tailored, university- and program-specific SOP files (e.g., `sops/stanford-cs-phd.tex` and `sops/stanford-cs-phd.pdf`).
- `sop/` — Working directory used by the SOP agent pipeline for structured intake notes, voice profiles, stories, research notes, outlines, markdown drafts, and audit reports:
  - `sop/01-intake.md`, `sop/01b-voice-profile.md`, `sop/01c-stories.md`, `sop/samples/`
  - `sop/02-program-research.md`, `sop/02b-positioning.md`, `sop/03-outline.md`
  - `sop/04-draft-v1.md`, `sop/05-draft-v2.md`, `sop/universities/<name>.md`
  - `sop/06-review.md`, `sop/07-ai-audit.md`, `sop/08-uniqueness-audit.md`, `sop/09-fact-check.md`, `sop/teacher-read.md`, `sop/readability-report.md`, and edit logs.
- `.claude/skills/` — Modular SOP skills (`sop-*`).
- `.claude/agents/` — Specialized SOP subagents (`sop-*`).

---

## 2. Compile Command Rules

When the user types **`compile`** (or asks to compile a specific `.tex` file such as `compile sops/mit-eecs.tex`):

1. **Default target**: If no filename is given, compile `sop.tex`.
2. **Compilation**:
   - For root `sop.tex`:
     ```powershell
     pdflatex -interaction=nonstopmode sop.tex
     pdflatex -interaction=nonstopmode sop.tex
     ```
     (Run twice so `Page X of Y` via `lastpage` and `hyperref` references resolve cleanly.)
   - For a tailored file in `sops/` (e.g., `sops/<name>.tex`):
     ```powershell
     pdflatex -interaction=nonstopmode -output-directory=sops sops/<name>.tex
     pdflatex -interaction=nonstopmode -output-directory=sops sops/<name>.tex
     ```
3. **Clean up auxiliary files into `build/`**:
   - Move all generated auxiliary files (`*.aux`, `*.log`, `*.out`, `*.toc`, `*.fls`, `*.fdb_latexmk`, `*.synctex.gz`) from the workspace root and/or `sops/` into `build/`.
   - Keep only `.tex` and `.pdf` in the root and `sops/`.
4. **Verification**:
   - Check the exit code and `build/<name>.log` for errors, missing references, or severe overfull boxes.
   - Report the output PDF path and final page count (and verify it meets any university page limit).

---

## 3. Workflow Integration (`.claude/skills/` & `.claude/agents/`)

Follow the end-to-end workflow defined in `.claude/skills/sop-write/SKILL.md` and orchestrate the existing agents and skills in `.claude/agents/` and `.claude/skills/` rather than writing generic prose in one shot.

### Phase A — Raw Material & Voice
- **`sop-interviewer`** (uses `sop-intake`) -> collects facts, experiences, metrics, and goals into `sop/01-intake.md`. Ask in small batches (3–4 questions).
- **`sop-voice-analyst`** (uses `sop-voice-profile`) -> studies `sop/01-intake.md` and writing samples in `sop/samples/` to produce `sop/01b-voice-profile.md`.
- **`sop-story-miner`** (uses `sop-story-mining`) -> surfaces specific, memorable, non-generic stories into `sop/01c-stories.md`.

### Phase B — Strategy & Outlining
- **`sop-researcher`** (uses `sop-program-research`) -> verifies official prompt, word/page limit, deadlines, 2–4 faculty with recent papers/projects, labs, and courses into `sop/02-program-research.md`.
- **`sop-positioning-strategist`** (uses `sop-positioning`) -> defines the applicant's core angle and differentiators in `sop/02b-positioning.md`.
- **`sop-outliner`** (uses `sop-outline`) -> creates paragraph-by-paragraph structure and word budgets in `sop/03-outline.md`.
- **Gate**: Pause and obtain user approval on `sop/03-outline.md` before drafting.

### Phase C — Drafting & Iterative Editing
- **`sop-drafter`** (uses `sop-opening-hook`, `sop-draft-section`, `sop-fit-paragraph`, `sop-voice-profile`, `sop-ai-tells`) -> writes `sop/04-draft-v1.md`.
- **`sop-humanizer`** (uses `sop-ai-tells`, `sop-humanize-rewrite`, `sop-rhythm-and-voice`, `sop-specificity-pass`) -> strips AI patterns and restores authentic voice.
- **`sop-plain-english-writer`** (uses `sop-plain-english`, `sop-word-choice`) & **`sop-word-choice-advisor`** (uses `sop-word-choice`) -> simplifies inflated phrasing and fixes collocations.
- **`sop-sentence-naturalizer`** (uses `sop-natural-sentences`) -> rewrites machine-sounding lines using concrete details.
- **`sop-flow-editor`** (uses `sop-flow-and-transitions`) -> connects paragraphs logically without stock transition phrases.
- **`sop-grammar-checker`** (uses `sop-grammar-rules`) -> fixes grammar, articles, prepositions, tense, and punctuation.
- **`sop-readability-analyst`** (uses `sop-readability-check`) -> audits word count, sentence length, passive voice, and repetition; loop back if targets miss.
- **`sop-editor`** (uses `sop-edit-checklist`) -> final line polish and strict word-limit compliance.

### Phase D — University Tailoring & LaTeX Formatting
- **`sop-university-tailor`** (uses `sop-university-tailoring`) -> produces tailored per-university drafts (`sop/universities/<university>.md`).
- Format the approved master draft into `sop.tex` and each tailored university version into `sops/<university>-<program>.tex`:
  - Escape LaTeX special characters (`&`, `%`, `$`, `#`, `_`, `{`, `}`) properly.
  - Use `--` for en-dashes and `---` for em-dashes; use proper LaTeX quotes (`` ``...'' ``).
  - Compile to PDF and verify page count and layout.

### Phase E — Quality Gates (Must Pass Before Submission)
- **`sop-ai-auditor`** (uses `sop-ai-tells`, `sop-specificity-pass`) -> must score 8+/10 on "sounds human and specific" (`sop/07-ai-audit.md`).
- **`sop-uniqueness-auditor`** (uses `sop-uniqueness-test`) -> passes name-swap, university-swap, and generic-SOP checks (`sop/08-uniqueness-audit.md`).
- **`sop-teacher-reader`** (uses `sop-teacher-reader-test`) -> busy professor skim test (`sop/teacher-read.md`).
- **`sop-reviewer`** (uses `sop-final-check`) -> admissions committee rubric verdict `"ready"` (`sop/06-review.md`).
- **`sop-fact-checker`** -> verifies every claim against `sop/01-intake.md` and `sop/02-program-research.md` (`sop/09-fact-check.md`).
- Re-run grammar, readability, and line-editing checks on each tailored version in `sops/` before final compilation.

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

## 5. Version Control Rules

- **Ask before initializing or committing**: Do not run `git init`, stage/commit files automatically, or push to a remote repository without explicit user permission.
- **Ignore policy**: Ask the user before modifying `.gitignore` or tracking generated PDFs / `build/` artifacts.
