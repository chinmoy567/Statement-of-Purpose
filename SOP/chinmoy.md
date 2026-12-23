# Review: Memorial Statement of Interest (MASc in Software Engineering)

Reviewed 2026-12-23. File: `SOP/Memorial-University-of-Newfoundland/MUN-MASc-Software-Engineering.tex`. The statement itself was not changed.

**Verdict: close, but not ready to submit.** The facts are mostly sound and the college software story is a real strength. The main problems are overlap with the recommendation letters, a claim about testing that the robot repo contradicts, and a "why Memorial" paragraph that misses its best course.

Checked against Memorial's live pages, the transcript notes, both letters, and the robot and review repos. Calgary and UNB are still placeholders, so there is nothing to review there yet.

| Goals | Preparation | Fit | Voice | Writing | Believability |
|---|---|---|---|---|---|
| 4/5 | 4/5 | 3/5 | 3/5 | 3/5 | 3/5 |

"Ready" means 4 or more in every column.

## Serious flaws: fix these first

### 1. The robot paragraph repeats the letters

| Statement | Letters |
|---|---|
| "The internet may be down after a disaster" | "the internet may be down after a disaster" (Dr. Rahman) |
| "can answer by tapping its screen if they cannot speak" | "can answer by tapping a button if they cannot speak" (Mr. Mahmud) |

The laptop, camera, gas readings, automatic stop, team of three and self-funding also appear in the letters. A committee reading all three may think one person wrote them.

**Fix:** cut the feature list to two sentences and add something only you can tell. Your research paper (section 6) has an example:

> My 146 automated tests all passed, but they ran against a software model of the robot's controller, not its real code. When I compiled the real code and compared them, the model was wrong about the safety stop in two ways. I learned that passing tests mean little if they test the wrong thing.

You removed test details on December 22. This one is worth bringing back, because it leads straight to Memorial's verification course. Use it only if you found the problem yourself and can explain it.

### 2. "I do not yet know... how to test it properly" is too broad

The public robot repo reports 187 passing tests, and the statement mentions an A+ in Software Engineering. A reader could ask how both are true.

**Fix:** narrow the gap.

> I have written automated tests for my robot, but I do not know how to choose what to test in a system with so many connected parts, or how to design it so that a change stays in one place.

### 3. The course that solves your problem is missing

In your story, changing one part breaks another. That is mainly a design problem. **Software Design and Specification (ENGI 9874)** is a core course, but it is never named. Applied Algorithms is named, but it doesn't address the story.

**Fix:** replace the opening of paragraph 6.

> Two of Memorial's core courses match what went wrong with the college software: Software Design and Specification, and Software Verification and Validation. Both are required, so they are the centre of the degree.

The current reason, "the whole program is about software engineering", fits any software engineering master's, including Calgary's. A true personal reason would still help.

### 4. The capstone reason contradicts your work history

You say Memorial's capstone will teach you to share work with other engineers. But paragraph 4 says you joined many companies' teams and built software with your DOT-iT team. "I did most of the work" also appears twice, which can sound like poor teamwork.

**Fix:** say it once, in paragraph 3. In paragraph 6, use this if it's true:

> My teams have been small and had no formal design reviews or shared test plan. Memorial's team capstone would let me practise both.

### 5. Tap-to-answer isn't confirmed on the real robot

The test report says it "has not been checked on the physical display" (test I29), and an early attempt failed. The hardware and field test results are also blank.

**Fix:** test it and record the result, or write "is designed to let them answer by tapping".

### 6. The documents disagree with each other

| Topic | Statement | Letter | Fix |
|---|---|---|---|
| Wi-Fi | Robot and laptop join the same network | "works on its own Wi-Fi" | Ask Dr. Rahman to correct it |
| Robot work | Team of three; they did documentation and funding | "he did all of it himself" | Ask Dr. Rahman to correct it |
| IELTS app | "I am building" | "He built it by himself" | Agree on one status |
| Company | DOT-iT | DOT-IT | Use the appointment letter's spelling |

The surname is also "Sarker" on the review paper and "Sarkar" everywhere else.

### 7. A client is named next to its software's failures

Paragraph 4 names Comilla Bigyan College, and paragraph 5 describes what broke there. This could embarrass DOT-iT, and the repository is public.

**Fix:** write "a large college in Cumilla", or get DOT-iT's permission.

## Medium flaws

**8. Paragraph 5 is too long and repeats itself.** It has 217 words, almost a quarter of the statement. Cut these:
- "I take part in these decisions daily" repeats the sentence before it.
- "What I know now is enough to build working systems..." repeats paragraph 1.
- "I want to learn this at Memorial" and "A master's would teach me..." make the same point.
- The thesis comparison isn't needed, because this program is course-based only.

**9. Maintenance is promised, but no course title mentions it.** Paragraph 7 says you'll learn "design, testing and maintenance at Memorial". Use:

> What I learn about design and testing at Memorial will help me maintain systems of that size.

**10. The freelancing sentences are vague.** They say "many" twice and never say what you did. Use:

> At university, I freelanced with companies in Bangladesh, India and Dubai, including IMBD Agency and Beyond Bracket Ltd, where I [your actual task].

**11. "After my IELTS exam" raises a needless question.** It tells the reader your test isn't done. Use "I plan to launch it in 2027" if true.

**12. The long-term goal is weak.** iLovePDF doesn't connect to your story. About a dozen pharmacies already use your software, which is a stronger base. If you'd want this, say:

> Later, I plan to start my own company, beginning with the kind of software I already build for pharmacies and shops.

**13. The review finding is vague and unconnected.** The paper has the exact number:

> Of the 27 fully self-driving robots, only two were tested in real conditions.

Expect the question "Was yours?" The repo shows no completed field trial.

**14. The ending is generic.** Try:

> The next time I change a system that people depend on, I want to know what it will break before they do.

## Small fixes

- **"CSE degree":** write "Computer Science and Engineering (CSE) degree".
- **"Many are still in use":** say what. "Many of these systems are still in use."
- **"I have worked there full-time":** add "as a software engineer".
- **"publish applications":** use "release applications".
- **"take deeper knowledge":** use "require deeper knowledge", if you keep the sentence.
- **Grades order:** the A+ came in Fall 2024, so put it before the final 3.69 to follow the time-order rule.
- **Page break:** paragraph 4 spills two lines onto page 2, against the one-argument-per-page rule. The cuts above should help.

## Outside the statement

- **English test:** Memorial accepts a Medium of Instruction letter from universities that teach in English, so you may not need IELTS. Confirm with gradapply@mun.ca.
- **That certificate has a date problem:** it is dated October 6 and says the degree was awarded, but the transcript says November 26. Ask BAIUST to correct it.
- **AI use:** no Memorial rule on AI in application statements was found, but the form itself could not be seen. The repo's edit history is public, so answer honestly if asked.
- **Deadline:** April 1 for international applicants.

## What to keep

- The college software story, especially "I still missed things".
- The honest GPA sentence, which matches the transcript.
- The simple English.
- The length: 943 words, within the 600 to 1,000 Memorial's video suggests.

## Four answers needed from you

1. Did you find the robot test problem yourself, and can you explain it?
2. What did you do at IMBD Agency and Beyond Bracket?
3. Do your teams use design reviews or a shared test plan?
4. Why Memorial over Calgary? Cost, location or someone you know all count.

Rough English is fine. These fixes would cut some sentences, so they wait for your approval.

## Sources

- [Program page](https://mun.ca/become/graduate/programs-and-courses/software-engineering/)
- [Faculty page](https://www.mun.ca/engineering/graduate/programs/software-engineering/)
- [Calendar 8.7](https://www.mun.ca/university-calendar/school-of-graduate-studies/school-of-graduate-studies/8/7/)
- [How to apply](https://www.mun.ca/become/graduate/apply-to-memorial/)
- [Deadlines](https://www.mun.ca/become/graduate/apply-to-memorial/application-deadlines/)
- [Memorial Senate statement on generative AI](https://mun.ca/senate/media/production/memorial/administrative/senate/media-library/reports/Statement%20on%20Generative%20AI.pdf) (seen only in search results)
- [Robot repo](https://github.com/baiust999/robort-code-from-pi)
- [Letters repo](https://github.com/chinmoy567/RECOMENDATION-LATER)
