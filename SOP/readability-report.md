# Readability report: Memorial MASc Software Engineering

Checked 2026-12-23. Source: `SOP/Memorial-University-of-Newfoundland/MUN-MASc-Software-Engineering.txt`. Counts come from a script; passive voice and repeated ideas were then checked by reading. The statement was not edited.

P5S9 means paragraph 5, sentence 9. Hyphenated words count as one word.

**Verdict:** every sentence-level number passes. The problems are repetition of the "design and test" goal, three long paragraphs, one flat paragraph and a few unclear links.

## Scorecard

| Check | Result | Target | Status |
|---|---|---|---|
| Total words | 944 | MUN video: about 600 to 1,000. Our own aim: 700 to 900 | Inside MUN's guidance, 44 over our aim |
| Sentences | 59 in 8 paragraphs | none | |
| Average sentence | 16.0 words (median 16) | 12 to 22 | Pass |
| Longest sentence | 32 words | 35 at most | Pass |
| Under 12 / 12 to 22 / over 22 words | 16 / 34 / 9 sentences | none | Good mix |
| Passive voice | 1 clear case (1.7%); 2 (3.4%) if "was completely self-funded" counts | 15% at most | Pass |
| Sentences starting with "I" | 18 of 59 (31%) | no more than 2 in a row | One run of 3: P1S1 to S3 |
| Paragraphs over about 150 words | P3 173, P4 156, P5 217 | about 150 | Miss |
| Repeated words and ideas | "design" with "test" in 7 sentences | none | Miss |

## By paragraph

| P | Topic | Words | Sentences | Average | Shortest to longest | Spread (SD) | "I" starts | Lengths in order |
|---|---|---|---|---|---|---|---|---|
| 1 | Opening | 77 | 4 | 19.2 | 17 to 20 | **1.3** | 3 | 20, 17, 20, 20 |
| 2 | Background | 89 | 6 | 14.8 | 11 to 19 | 2.9 | 3 | 19, 13, 15, 18, 13, 11 |
| 3 | Robot | **173** | 12 | 14.4 | 9 to 24 | 4.2 | 2 | 24, 17, 19, 15, 12, 9, 12, 12, 9, 16, 12, 16 |
| 4 | Work | **156** | 10 | 15.6 | 5 to 25 | 6.7 | 4 | 23, 10, 25, 13, 5, 12, 9, 23, 22, 14 |
| 5 | Gap | **217** | 14 | 15.5 | 7 to 27 | 6.2 | 4 | 21, 7, 14, 10, 10, 19, 17, 11, 24, 7, 22, 27, 11, 17 |
| 6 | Why Memorial | 121 | 8 | 15.1 | 9 to 24 | 4.8 | 2 | 18, 17, 10, 10, 17, 16, 9, 24 |
| 7 | Goals | 81 | 3 | **27.0** | 18 to 32 | 6.4 | 0 | 31, 18, 32 |
| 8 | Close | 30 | 2 | 15.0 | 11 to 19 | 4.0 | 0 | 11, 19 |

Same-length runs (3 or more sentences within 3 words of each other):
- **P1S1 to S4** (20, 17, 20, 20): the whole opening has one rhythm.
- **P3S5 to S9** (12, 9, 12, 12, 9): five short, flat statements in a row, from "The robot's Raspberry Pi..." to "My teammates helped me...".

P4 and P5 have the best variety.

## Longest sentences (none over 35)

- 32, P7S3: "In the future, I plan to build my own company and publish applications such as my IELTS app, small SaaS apps, and web applications that many people use, like the popular iLovePDF."
- 31, P7S1: "After graduation, I want to work as a software engineer at BJIT or Brain Station 23 in Dhaka, because these companies build large systems, such as enterprise software and banking apps."
- 27, P5S12: "What I know now is enough to build working systems, but maintaining them, scaling them and making big decisions about them take deeper knowledge of software engineering."

## Passive voice

- Clear: "Very few of the fully self-driving robots were tested in real conditions." (P3S11) Natural here; keep it.
- Borderline: "the project was completely self-funded" (P3S7). Fine; "completely" adds nothing.

## Repeated ideas, most important first

1. **Learning to design and test, 7 sentences.** This is the main theme, but P1, P7 and P8 add little to what P5 explains.
   - P1S3 "I need to learn how to design, test and maintain large systems properly"
   - P1S4 "can teach me to design and test them"
   - P5S9 "I do not yet know how to design a system so that one change does not break another, or how to test it properly"
   - P5S11 "would teach me proper methods for writing requirements, designing and testing"
   - P6S8 "better ways to design and test software together"
   - P7S2 "What I learn about design, testing and maintenance at Memorial"
   - P8S2 "bring better design and testing to my clients, my team and, later, my own company"
2. **"I can build, but I need more", said twice.** P1S3 "I can already build working software, but I need to learn..." and P5S12 "What I know now is enough to build working systems, but...". P6S8 "I already build software with a team" is a weaker echo.
3. **The gap, said twice inside P5.** P5S4 "The college software taught me what I do not know." and P5S9 "I do not yet know how to design a system...". S9 is specific and stronger.
4. **Daily design discussions.** P5S2 "I take part in these decisions daily." repeats P5S1 "Much of my day goes into discussing...".
5. **Large systems.** P1S3 "large systems", P7S1 "large systems", P7S2 "systems of that size". Acceptable.
6. **Checking by hand.** P5S7 and P6S4. A useful callback; keep it.

## Repeated words

- "software" 19 (mostly key term or course names), "design" 12 (3 are "graphic design", "Design Patterns" and "a robot designed to"), "test" forms 8, "system" forms 8, "Memorial" 7.
- "I" 43 times, "my" 21 times. Normal for this kind of document.
- "many" 6: "many videos", "many companies", "many agencies", "Many are still in use", "many areas", "many people". P4S1 and S2 are next to each other and sound vague.
- "properly" 3 and "proper" 1: P1S3, P2S3, P5S9, P5S11.
- "daily" 3: twice in P4S8 ("uses daily", "daily office work"), again in P5S2.
- "taught me" in back-to-back sentences: P5S3 "This work has taught me", P5S4 "The college software taught me".
- "applications ... app ... apps ... applications" in one sentence: P7S3.
- "software" twice in one sentence: P6S8.

Long words: none need replacing. Those of 3 or more syllables are nearly all names, course titles or ordinary technical terms.

## Flow problems

1. **P5 does three jobs in 217 words:** daily work (S1 to S3), the college software problem (S4 to S8), and why a master's (S9 to S14). A natural break is before S9, or before S11.
2. **P5S3 to S4 jumps.** "The college software" was last mentioned in P4S8, with the IELTS app in between. Naming Comilla Bigyan College again, or saying "the software we built for the college", would fix it. The notes still list as open whether DOT-iT is comfortable with the college being named beside this problem.
3. **P3 changes topic at S10,** from the robot to the review of 39 papers. A break there gives 129 and 44 words. The project rule of one topic per paragraph may be a reason to keep them together.
4. **P2 and P4 both cover freelancing.** P2S2 "I freelanced, editing many videos..." and P4S1 "At university, I freelanced heavily...". It is unclear whether P2S2 came before university.
5. **P4S5 "Many are still in use."** Unclear whether this means the clothing shops' sites or the pharmacy software too.
6. **P4S1 ending "joining their teams"** hangs loosely off the end of a long list.
7. **P3S3 "tapping its screen"** follows "a trapped person", so "its" needs a second look. "The robot's screen" is clear.
8. **P6S2 "only some of them were about this"** is vague. "This" means software engineering.
9. **P5S14 "These are several subjects, so..."** is stiff, though the reasoning is good.
10. **P8S2 "After it,"** is abrupt, and P8 as a whole mostly restates P7 and P1.

## Fixes to hand to `sop-plain-english-writer`

No fact needs to be cut. The project rule is not to trim unless the applicant asks, so deletions below are their choice.

1. Reduce the design/test repetition. Keep P5S9, P5S11 and P6S8; reword P1S4, P7S2 and P8S2 so each adds something new.
2. Vary P1: make one sentence clearly shorter and change one of the three "I" openings.
3. Decide on a paragraph break in P5, then P3.
4. Fix the unclear references: P3S3 "its screen", P4S5 "Many", P5S4 "The college software", P6S2 "this".
5. Join two of the short sentences in P3S5 to S9, for example S8 and S9 on who did what.
6. Merge or drop P5S2 (applicant's choice).
7. Untangle the app/application list in P7S3.
8. Finish by reading aloud, especially P1, P3S5 to S9 and P7.
