# AI-Pattern Audit: Memorial University, MASc in Software Engineering

- Audited: 2026-12-23, `SOP/Memorial-University-of-Newfoundland/MUN-MASc-Software-Engineering.tex`, lines 70-84 (59 sentences)
- Rules used: `sop-ai-tells`, `sop-specificity-pass`
- This is a judgement about style. It cannot show who or what wrote a line.
- Facts were not checked. Replacements use only facts already in the statement.

## Verdict

**Score: 7/10 for "sounds human and specific". FAIL, narrowly (the pass mark is 8).**

The statement does not read as AI-generated overall. The robot paragraph and the college-software story are specific and believable. The score is held down by a few abstract sentences, mainly in the second half of line 78 and the closing at line 84, and by one idea ("I need to learn design and testing") repeated about eight times.

## Count of each tell

| Tell | Count | Note |
|---|---|---|
| Blacklisted phrases ("passion for", "delve", "leverage"...) | 0 | Clean |
| Em-dashes or colon-then-reveal | 0 | Clean |
| "Not only X, but also Y" | 0 | Clean |
| Sweeping opening claim | 0 | Opens plainly |
| Self-praise adjectives | 0 | Clean |
| Marketing praise of the university | 0 | Clean |
| "I can build it, but I need deeper knowledge" formula | 2 | Lines 70, 78 |
| Neat lesson or summary sentence | 4 | Lines 78 (two), 82, 84 |
| Design/testing need restated | about 8 | Lines 70 (2), 78 (3), 80, 82, 84 |
| Abstract list instead of an action | 2 | Line 78 |
| Sentences starting with "I" | 18 of 59 | Acceptable |
| "many" as a vague quantity | 6 | Lines 72, 76 (3), 80, 82 |
| "proper" / "properly" | 4 | Lines 70, 72, 78 (2) |

## A. Reads as AI-generated or formulaic

**A1. Strong, line 78**
> "What I know now is enough to build working systems, but maintaining them, scaling them and making big decisions about them take deeper knowledge of software engineering."

Reason: balanced concession, three-part list and an abstract ending. It also repeats line 70.
Replacement: "My team and I could build the college software, but we could not stop one change from breaking another part."

**A2. Strong, line 78**
> "A master's would teach me proper methods for writing requirements, designing and testing, and I could then apply them to real systems."

Reason: true of any master's and any applicant.
Replacement: "At Memorial, I want to learn how to write requirements, design a system and test it, and then use that on software like the college system."

**A3. Strong, line 84 (the whole closing)**
> "My degree and client work have prepared me for this program. After it, I could bring better design and testing to my clients, my team and, later, my own company."

Reason: a stock closing with a three-part list and no new detail. It is the last thing the reader sees.
Replacement: "At work, I want my team to find a broken part before the college has to tell us. Later, I want the same for my own company's apps."

**A4. Strong, line 78**
> "This work has taught me to understand what clients need and plan around it."

Reason: a stock "this taught me" lesson with no example.
Replacement: "Before we build, I talk with clients about what they need, and we plan the software around it."

**A5. Mild, line 78**
> "The college software taught me what I do not know."

Reason: a quotable line announcing a lesson. The story after it earns it, so keeping it is reasonable.
Replacement: "The college software showed me a problem I could not solve well."

**A6. Mild, line 82**
> "What I learn about design, testing and maintenance at Memorial will prepare me for systems of that size."

Reason: a standard "will prepare me" link and the same list again.
Replacement: "In systems of that size, one change can affect many other parts, and I want to learn at Memorial how to handle that."

## B. Reads as generic but human

**B1. Strong, line 76**
> "I also worked with many agencies and their freelancing teams."

Reason: no name, number or task, and it nearly repeats the sentence before it.
Replacement: "I also joined the freelancing teams of other agencies." `TODO: ask applicant` for one agency and one thing they built.

**B2. Mild, line 70**
> "I can already build working software, but I need to learn how to design, test and maintain large systems properly."

Reason: a clear thesis, but many applicants could write it.
Replacement: "I can already build working software, but at work, changing one part has sometimes broken another, and I want to learn how to prevent that."

**B3. Mild, line 70**
> "Memorial's course-based program can teach me to design and test them through practical projects, which is how I learn best."

Reason: fits any course-based program.
Replacement: "Memorial's course-based program has a core course in verification and a team capstone, so I can learn this by studying it and by building."

**B4. Mild, line 80**
> "I chose Memorial because the whole program is about software engineering, which is what I do at work."

Reason: true of every software engineering master's, so it does not explain why Memorial.
Replacement: "I chose Memorial because its program is all about software engineering and includes a core course in verification and a team capstone."

**B5. Mild, line 80**
> "Electives in databases and cloud computing would help me with the systems I build for clients."

Reason: does not say which system or how.
Replacement: "Electives in databases and cloud computing would help me with systems like the college software, where fees, results and student records use the same data."

**B6. Mild, line 80**
> "At DOT-iT, I already build software with a team, and the capstone would let me practise better ways to design and test software together."

Reason: "better ways" is vague.
Replacement: "At DOT-iT, I already build software with a team, and in the capstone I could practise testing connected parts as a team, not only checking them by hand."

**B7. Mild, line 78**
> "Much of my day goes into discussing with clients and teammates what to build and how to design our software's architecture. I take part in these decisions daily."

Reason: the second sentence repeats the first, and neither names a decision.
Replacement: "Every day, I discuss with clients and teammates what to build and how to design our software's architecture." `TODO: ask applicant` for one real decision.

**B8. Mild, line 76**
> "At university, I freelanced heavily with many companies in Bangladesh, India and Dubai, including IMBD Agency and Beyond Bracket Ltd, joining their teams."

Reason: "heavily" and "many" are vague, though the names and places help.
Replacement: "At university, I freelanced for companies in Bangladesh, India and Dubai, including IMBD Agency and Beyond Bracket Ltd, and worked in their teams." `TODO: ask applicant` for a rough number of companies.

## C. Simple non-native English, which is fine

Do not treat these as AI signs. Over-polishing them would remove the applicant's voice.

- Line 72: "explored video editing, graphic design, then WordPress and PHP". Small list slip; "explored video editing and graphic design, then WordPress and PHP" is cleaner.
- Line 74: "The internet may be down after a disaster, so the robot does not need it." The cause and effect is slightly off; "so I built the robot to work without it" is clearer.
- Line 76: "I will launch it as a SaaS application very soon after my IELTS exam." Plain and personal; "very" can go.
- Line 80: "only some of them were about this". Slightly loose, but clear.
- Line 80: "Memorial's Software Engineering Capstone is also a team project." "Also" has nothing clear to refer to.
- Line 82: "web applications that many people use, like the popular iLovePDF". Informal, and an unusual, human choice of example.

## D. Generic sentences (could appear in anyone's SOP)

1. Line 70: "I can already build working software, but I need to learn..."
2. Line 70: "...through practical projects, which is how I learn best."
3. Line 76: "I also worked with many agencies and their freelancing teams."
4. Line 78: "I take part in these decisions daily."
5. Line 78: "This work has taught me to understand what clients need and plan around it."
6. Line 78: "A master's would teach me proper methods..."
7. Line 78: "What I know now is enough to build working systems, but..."
8. Line 82: "What I learn about design, testing and maintenance at Memorial will prepare me..."
9. Line 84: both sentences.

## E. Strongest lines, best left alone

- Line 72: "My GPA fell to 2.89 in my second semester, then rose every semester to 3.69 in my last."
- Line 74: "The rescuer can talk to a trapped person, who can answer by tapping its screen if they cannot speak."
- Line 74: "If that connection drops, the robot stops by itself."
- Line 76: "...about a dozen local pharmacies, including my father's medicine shop and other stores beside it."
- Line 78: "When we changed one part, another part sometimes broke, and we found out only after the college told us."
- Line 78: "That helped, but it was slow, and I still missed things."
- Line 80: "I need it, because checking by hand was not enough."

## Fix order for `sop-humanizer`

1. Closing, line 84 (A3).
2. Second half of line 78 (A1, A2), then A4.
3. Line 76 (B1), after asking the applicant for a detail.
4. "Why Memorial" opening, line 80 (B4).

Several replacements reuse the "one change breaks another" story. Use it in only one or two new places, or it becomes the new repetition. Fixing A1-A4 and B1 should be enough to reach 8.
