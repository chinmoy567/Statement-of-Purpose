---
name: sop-write
description: End-to-end workflow for writing a unique, human-sounding Statement of Purpose (SOP) per university by coordinating the sop-* agents. Use when the user wants to write or improve an SOP.
---

# SOP writing workflow

Pause for user approval after the outline and after each draft. Files live in `sop/`.

**Phase A: Raw material (the SOP is only as unique as this)**
1. `sop-interviewer` -> `sop/01-intake.md`
2. `sop-voice-analyst` -> `sop/01b-voice-profile.md` (needs the applicant's own writing samples)
3. `sop-story-miner` -> `sop/01c-stories.md`

**Phase B: Strategy**
4. `sop-researcher` -> `sop/02-program-research.md` (one entry per university)
5. `sop-positioning-strategist` -> `sop/02b-positioning.md`
6. `sop-outliner` -> `sop/03-outline.md` (user approves)

**Phase C: Writing**
7. `sop-drafter` -> `sop/04-draft-v1.md` (master draft)
8. `sop-humanizer` -> removes AI patterns, restores voice
9. `sop-plain-english-writer` + `sop-word-choice-advisor` -> simple, meaningful words and sentences
10. `sop-sentence-naturalizer` -> rewrites any machine-sounding lines
11. `sop-flow-editor` -> natural connections between sentences and paragraphs
12. `sop-grammar-checker` -> grammar, spelling, punctuation
13. `sop-readability-analyst` -> numbers check; loop back to step 9 if targets are missed
14. `sop-editor` -> final polish and word limit

**Phase D: Per university**
15. `sop-university-tailor` -> `sop/universities/<name>.md`

**Phase E: Quality gates (all must pass, loop back if not)**
16. `sop-ai-auditor` -> score 8+/10 on "sounds human and specific"
17. `sop-uniqueness-auditor` -> passes name swap, university swap, cross-version checks
18. `sop-teacher-reader` -> a professor skim test, would they shortlist you?
19. `sop-reviewer` -> committee rubric, verdict "ready"
20. `sop-fact-checker` -> every claim verified
(Run steps 12-14 again on each university version after tailoring.)

Principles:
- An SOP is about academic/research goals and fit, not a life story.
- Every fact comes from the applicant. Nothing is invented, ever.
- Specific evidence beats claims; one real, unusual story beats five generic strengths.
- Each university gets its own version.
- The applicant should read the final text aloud and recognize their own voice. They must be able to defend every line in an interview.
- No one can guarantee admission; the aim is the strongest honest case.

**Structure rule:** one paragraph per topic, with all its information inside it in chronological order; one page carries only one argument; keep everything organized (see CLAUDE.md, Paragraph and page rule).
