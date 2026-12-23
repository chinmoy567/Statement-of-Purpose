# Uniqueness Audit: Memorial, MASc in Software Engineering

Date: 2026-12-23. Report only; the statement was not changed.
Audited: `SOP/Memorial-University-of-Newfoundland/MUN-MASc-Software-Engineering.tex` (P1 to P8 = its eight paragraphs).
`SOP/02-program-research.md` and `SOP/02b-positioning.md` do not exist, so Memorial facts come from the content file. They were not rechecked online.

| Test | Result |
|---|---|
| 1. Name swap | PASS overall; P1 and P8 fail on their own |
| 2. University swap | FAIL |
| 3. Anyone could write this (target under 10%) | FAIL: 19 of 59 sentences, 32% |
| 4. Cross-version check | NOT TESTABLE: Calgary and UNB are templates |
| 5. Memory test | PASS |

## 1. Name swap: PASS

A classmate could not claim P2 to P4 or the college story in P5:
- "My GPA fell to 2.89 in my second semester, then rose every semester to 3.69 in my last."
- "The rescuer can talk to a trapped person, who can answer by tapping its screen if they cannot speak."
- "I built inventory and sales software for about a dozen local pharmacies, including my father's medicine shop and other stores beside it."
- "When we changed one part, another part sometimes broke, and we found out only after the college told us."

P1 and P8 would fit almost any working developer. They are the first and last things a reader sees.

## 2. University swap: FAIL

"Memorial" appears seven times. In five of them another school's name fits with no other change:
- "I am applying to the Master of Applied Science in Software Engineering at Memorial University of Newfoundland for Fall 2027." (needs only the degree title changed)
- "Memorial's course-based program can teach me to design and test them through practical projects, which is how I learn best."
- "I want to learn this at Memorial."
- "I chose Memorial because the whole program is about software engineering, which is what I do at work."
- "What I learn about design, testing and maintenance at Memorial will prepare me for systems of that size."

The other two hold only through a course title:
- "Software Verification and Validation is a core course at Memorial."
- "Memorial's Software Engineering Capstone is also a team project."

Calgary shows the problem. The Calgary template lists "advanced software testing" and "a team design project", so P6 would work there after changing two course names.

The sentence "I chose Memorial because..." gives a reason to choose a type of program, not this university. The content file already lists a personal reason for choosing MUN as still needed.

## 3. Anyone could write this: FAIL (19 of 59, 32%)

| Paragraph | Sentences | Generic |
|---|---|---|
| P1 Introduction | 4 | 4 |
| P2 Background | 6 | 0 |
| P3 Robot and review | 12 | 0 |
| P4 Work | 10 | 1 |
| P5 Skill gap | 14 | 8 |
| P6 Why Memorial | 8 | 3 |
| P7 Goals | 3 | 1 |
| P8 Closing | 2 | 2 |

The classification is a judgement. Leaving out the standard "I am applying" line gives 18 of 59, 31%.

P1
1. "I am applying to the Master of Applied Science in Software Engineering at Memorial University of Newfoundland for Fall 2027." (standard and harmless)
2. "I learned software by doing, first through freelancing and university projects, and now as a software engineer."
3. "I can already build working software, but I need to learn how to design, test and maintain large systems properly."
4. "Memorial's course-based program can teach me to design and test them through practical projects, which is how I learn best."

P4

5. "I also worked with many agencies and their freelancing teams."

P5

6. "Much of my day goes into discussing with clients and teammates what to build and how to design our software's architecture."
7. "I take part in these decisions daily."
8. "This work has taught me to understand what clients need and plan around it."
9. "I want to learn this at Memorial."
10. "A master's would teach me proper methods for writing requirements, designing and testing, and I could then apply them to real systems."
11. "What I know now is enough to build working systems, but maintaining them, scaling them and making big decisions about them take deeper knowledge of software engineering."
12. "For that, I need courses in architecture, design, verification and algorithms."
13. "These are several subjects, so a course-based degree suits me better than a thesis on one topic."

P6

14. "I chose Memorial because the whole program is about software engineering, which is what I do at work."
15. "My computer science degree covered many areas of computing, and only some of them were about this."
16. "Electives in databases and cloud computing would help me with the systems I build for clients."

P7

17. "What I learn about design, testing and maintenance at Memorial will prepare me for systems of that size."

P8

18. "My degree and client work have prepared me for this program."
19. "After it, I could bring better design and testing to my clients, my team and, later, my own company."

Borderline, not counted: "At DOT-iT, I already build software with a team, and the capstone would let me practise better ways to design and test software together." It names the employer, but the reason is general.

Sentences 3, 10, 11, 12, 17 and 19 all repeat one idea: the applicant can build but needs to learn design and testing. The college story already proves it.

## 4. Cross-version check: NOT TESTABLE

- Calgary: template. One drafted sentence; everything else is `[PLACEHOLDER]`.
- UNB: template. Two drafted sentences about the program; everything else is `[PLACEHOLDER]`.
- No sentence is shared with the Memorial statement now.
- Calgary is the main future risk. Its drafted sentence uses the same three points as Memorial (course-based, testing, team project). It needs a different opening, fit paragraph, goals framing and closing.
- UNB needs a real security example. The Memorial text has none.
- Do not copy P1, P6, P8 or the end of P5 into either version.

## 5. Memory test: PASS

- Most memorable: "The rescuer can talk to a trapped person, who can answer by tapping its screen if they cannot speak."
- Second: the pharmacy software, "including my father's medicine shop and other stores beside it."
- Best for the argument: "we found out only after the college told us."

Weakness: neither P1 nor P8 points to any of these. Also, the content file says the tap-to-answer feature is marked `[NOT VERIFIED]` on the physical display (test I29) and that the recommendation letters already describe it. Confirm it works before relying on it.

## Fixes, in priority order

These are options for the applicant. They avoid ideas already rejected in the content file: the Norvell and Peters paragraph, joint faculties, course lists, and project details in the introduction.

1. **P6: add the applicant's own reason for Memorial.** Only they can supply it. Questions to ask: How did you find this program? Which other programs did you compare, and what decided it? Do you know anyone who studied there? Is there a practical reason, such as cost or location?
2. **P5 and P6: name Software Design and Specification (ENGI 9874), a core course.** The main gap is "I do not yet know how to design a system so that one change does not break another", but no design course is named. The title fits the gap. No current course description was found, so do not claim what it covers.
3. **P6: replace the electives sentence's general reason** with one real database or hosting problem from the pharmacy, e-commerce or IELTS software. Ask the applicant for it.
4. **P5: replace "I take part in these decisions daily."** with one real decision: what was chosen, for which client, and why. Ask the applicant for it.
5. **P5: consider cutting sentences 10 to 12**, which repeat the college story's point. Cut only if the applicant agrees.
6. **P8: end on something only they could write**, such as the college software or the pharmacies.
7. **P1: the applicant chose a short introduction without project details**, so this is a trade-off to point out, not an error.

Fixes 1 and 2 matter most for the university swap. Fixes 3 to 6 lower the generic share.
