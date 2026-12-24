# Memorial University of Newfoundland (MUN): MASc in Software Engineering

Read this file for context before working on this SOP. Update it whenever a fact, link or decision changes. Keep personal details out of it.

All facts checked 2026-12-19 on official pages unless marked otherwise. Recheck before submitting.

## Links

Given by the user:
- [Main program page](https://mun.ca/become/graduate/programs-and-courses/software-engineering/)
- [Faculty of Engineering program page](https://www.mun.ca/engineering/graduate/programs/software-engineering/) (updated May 2026)

Found during research:
- [Calendar 2026-2027, section 8.7](https://www.mun.ca/university-calendar/school-of-graduate-studies/school-of-graduate-studies/8/7/) (official rules)
- [Calendar, section 32.9 Computer Science](https://www.mun.ca/university-calendar/school-of-graduate-studies/school-of-graduate-studies/32/9/) (COMP course titles)
- [How to apply](https://www.mun.ca/become/graduate/apply-to-memorial/) and [deadlines](https://www.mun.ca/become/graduate/apply-to-memorial/application-deadlines/)
- [Tuition and fees](https://www.mun.ca/become/graduate/tuition-fees-and-funding/) and [funding](https://www.mun.ca/become/graduate/tuition-fees-and-funding/graduate-funding--scholarships/)
- [Graduate Internship Program 2027](https://www.mun.ca/engineering/graduate/graduate-internship-program-2027/)
- [Research group: Software Engineering and Programming Languages](https://www.mun.ca/engineering/ece/research/research-groups/software-engineering-and-programming-languages/)

## Project sources (for section 3, Academic Projects)

- [Rescue robot code and docs](https://github.com/baiust999/robort-code-from-pi): README, `docs/TEST_REPORT.md`, `docs/SOFTWARE_ARCHITECTURE.md`, `.claude/skills/q1-research-paper-writing/references/project-context.md` (measurements, cost, limits).
- [Recommendation letters repo](https://github.com/chinmoy567/RECOMENDATION-LATER): the two MUN letters are in `letters/mahmudur-rahman/` and `letters/shakil-mahmud/`.
- **Do not repeat the letters.** They already cover: rescue use, laptop driving over Wi-Fi, camera, gas/temperature/location, screen and speaker with tap-to-answer, person detection, map marks, repeating voice message, password, restart after crash, setup guide, 2-second motor stop, team of three and self-funded.
- **Unique to the SOP:** measured trials (30 and 30), the 146 passing tests that tested a model, not the firmware (two differences found by compiling the real firmware against a stub), the Arduino-level stop independent of the Pi, the watchdog restarting frozen programs, the honest limit (drive removal measured, not wheel stop), and the cost (37,158 BDT, about 310 USD, receipts; recheck the exchange rate before submitting).
- Papers in preparation (stated 2026-12-21; neither is published or submitted as far as we know): (1) research paper on the robot, target IEEE Access, authors Chinmoy Sarkar, Sadman Adib, Sadia Sultana; its abstract confirms the 2,042 ms result (30 of 30 trials, mean 2022.5 ms). (2) [Systematic review of rescue robots](https://github.com/baiust999/robort-code-from-pi/blob/master/research%20paper/review_paper_v34_final.md) (39 papers, PRISMA, four-way autonomy taxonomy), authors Sadman Adib Avi, Sadia Sultana, Chinmoy Sarker (note the spelling "Sarker" differs from "Sarkar"; fix before submission). Do not call either "published" in the SOP until accepted.
- Robot paragraph facts (checked in repo 2026-12-21): 121 passing Pi tests on 2026-10-22 (later more, so "more than 120"); native compile of real firmware found 2 differences from the mock (trip at >= 2000 ms; pan/tilt/status do not reset the timer); dead-man 30/30 trials max 2042 ms on P1's clock (research paper Table 5.2b), measures drive removal not wheel stop; process-kill recovery 10 trials each for P1, P2, P3, all recovered, mean 12.8 to 16.0 s (Table 5.6); AI person detection not evaluated (SOFTWARE_ARCHITECTURE A.10.3 item 9).
- Review paper (repo https://github.com/chinmoy567/ReviewPaper_A-Systematic-Review-of-Teleoperation-Human-Robot-Collaboration-and-Autonomous-Approaches, checked 2026-12-21): 39 SAR robotics papers from 2025-2026, 130 records found, 125 screened; groups papers into four autonomy/human-control modes and compares with validation depth; only 15% tested a physical system at a real site. Applicant says he did most of the work and is publishing it himself. Repo's cover letter is addressed to the Journal of Field Robotics, but submission is not confirmed; do not name a journal or say submitted until confirmed. Cover letter says data extraction and drafting were AI-assisted, so be ready to explain this if asked.
- Diagram web app (repo https://github.com/chinmoy567/Markdown-Diagram-Extraction-and-Editable-Diagram-Web-App, checked 2026-12-21): Next.js/React/React Flow; runs in the browser, nothing uploaded; extracts Mermaid and ASCII diagrams from Markdown and makes them editable, exports SVG/PNG/PDF. Applicant says he built it alone and that it is live and hosted for many users (live URL not in the repo; add it here when known).
- IELTS app (stated 2026-12-21): applicant is building it completely alone; users can practice and take tests for all IELTS modules; to be published very soon for many users. Not yet live; recheck status before submitting.
- Freelance products (stated 2026-12-22): the pharmacy inventory and sales software and the e-commerce platforms were built for local clients, not international ones.
- DOT-iT role (stated 2026-12-23): joined as software engineer intern in June 2026; full-time software engineer there since 1 December 2026. Recommendation letters, CV and appointment letter must match.
- Applicant asked 2026-12-22 to leave the doctors' websites out of section 4.
- Applicant asked 2026-12-22: present the diagram web app only as a personal project (no 'live for many users' claim, no mention of ASCII; applicant said 'I didn't build any ASCII diagram', which differs from the repo description above, so confirm before naming that feature). IELTS app: for exam candidates, practice and tests for every module, like computer-delivered IELTS; launching very soon.
- Stated 2026-12-22: the Cumilla Biggan College system and the study abroad agency software were built by a DOT-iT team that included the applicant, not by the applicant alone.
- College name (stated 2026-12-23): the applicant gives it as "Comilla Bigyan College"; use this spelling (replaces "Cumilla Biggan College" above).
- IELTS app (confirmed by the applicant 2026-12-22): still being built, not completed; to be launched soon as a SaaS application. Never write that it is built or live until they say so.
- IELTS app timing (stated 2026-12-23): to be published very soon after the applicant takes their own IELTS exam. If the exam is taken before submission, update this sentence.
- Applicant asked 2026-12-22 to remove the diagram web app from the statement completely; do not add it back.
- 2026-12-22: goals paragraph reworded at the applicant's request: keep the goals but do not use the words 'short-term' or 'long-term' (say 'after graduation' and 'in the future'). Name only BJIT and Brain Station 23 (Dhaka), not DataSoft.
- Style requested 2026-12-21: simple, easy English.
- 2026-12-22: section 5 (Why This Master's Program?) shortened to 120 words at the applicant's request, keeping every point.
- 2026-12-22: section 6 (Why This University?) rewritten at the applicant's request: at most 110 words, simple English, no course list, with a clear reason for choosing MUN. Reason used: the Faculty page says the program has an increased focus on software engineering and less on hardware, digital design and communications (rechecked 2026-12-22).

- 2026-12-22: applicant approved a new section 6 built on the program's structure (joint delivery, software focus, core courses, the robot's unverified stop, Dr. Czarnuch, internship, one capstone line). Cost and C-RISE are left out of the statement. No current search-and-rescue project by Dr. Czarnuch was found; do not imply one.

- 2026-12-22 (latest): section 6 is 130 words at the applicant's request: software specialisation, four core courses, rescue robot stack (Pi, Arduino, React dashboard; checked in repo), capstone, two electives (database; services and cloud computing), software engineer. Dr. Czarnuch and the internship are no longer in section 6.
- Confirmed by the applicant 2026-12-22: the robot's Raspberry Pi and the laptop join the same Wi-Fi network (the robot does not make its own). Statement corrected.

- 2026-12-22 (later): applicant wants section 6 to be about Memorial, not about their own projects. Robot and undergraduate capstone removed from section 6; it now covers program focus, joint faculties, core courses, two electives, projects and team capstone, and the internship (about 130 words).
- 2026-12-22 (newest, replaces the section 6 notes above): applicant does not want website facts repeated (software-over-hardware focus, joint faculties, course list). Section 6 now gives each course type a reason from the applicant's work, then a Memorial-specific reason: Dr. Norvell (correctness, verification) and Dr. Peters (requirements, automated testing). Peters is now Associate Dean Undergraduate and Norvell's page is from 2022; neither is confirmed to teach in the program.
- 2026-12-22 (after that): applicant rejected the Norvell/Peters paragraph as AI-sounding and unrelated to them, and deleted the college-system and IELTS sentences from section 6. Do not add them back. A personal reason for choosing MUN is still needed from the applicant.
- 2026-12-22 (current section 6): applicant gave their real reason for choosing MUN: to learn by doing and applying; they were excited about their undergraduate capstone and MUN's course-based degree also has one. About 120 words, simple English, course types only (capstone is the one course named), then existing work (DOT-iT, IELTS app) tied to the courses.
- 2026-12-22 (latest wording for section 6): mostly about why the curriculum is the reason to choose MUN; link own work only lightly; both capstones in one sentence. Mention the rescue robot only in section 3 (removed from sections 6 and 8 at the applicant's request).
- 2026-12-22: added to section 6 from the applicant: lab and practical work were always their first priority as an undergraduate; many theory courses in the degree were not needed for software work; MUN's program covers what they work on.

- 2026-12-23: introduction = the unchanged 'I am applying...' sentence plus exactly three short sentences giving the main message of the whole statement: (1) learned software by doing, (2) needs to learn proper design, testing and maintenance, (3) why Memorial's program fits how they learn. The applicant does not want the future goal (job, own company) stated in the introduction; it stays in the goals paragraph. The applicant rejected a version packed with details (robot, DOT-iT, college, pharmacy software): keep project and company details out of the introduction.

- 2026-12-23 (replaces the earlier section 6 and conclusion notes above): at the applicant's request, repetition was cut. Learning by doing now appears only in the introduction, 'I want to' only once (career goal), and the lab-work-first sentence is gone. Section 6 opens with the program's software engineering focus. A personal reason for choosing MUN is still needed.

- 2026-12-23 (latest for sections 5 and 6): the applicant asked to cut the AI sentences; do not add them back without a real example. Section 6 now names Software Verification and Validation and Applied Algorithms (both core), the applicant's A+ in algorithms (CSE 221), the two electives, and the team capstone. The reasons were worded by Claude at the applicant's request; the applicant confirmed on 2026-12-23 that they are true.
- College software story in section 5 (confirmed true by the applicant 2026-12-23): fees, results and student records share the same data; changing one part sometimes broke another and the college reported it; the applicant traced and fixed each error, then checked connected parts by hand before every update. Open: whether DOT-iT is comfortable with the college being named next to this problem.

- 2026-12-23 (section 6): the applicant rejected "so every student learns to test software properly", "is also core" and "I would like to go further" as AI-sounding. Replaced with two plain sentences; do not add them back.

- 2026-12-23 (section 6): do not say there that the applicant did most of the undergraduate capstone alone; it reads as poor teamwork. The capstone reason is now their team work at DOT-iT. The robot paragraph keeps the division of work.

## The Statement of Interest (MUN's name for the SOP)

**Applicant's target intake: Fall 2027.**

Use the name **Statement of Interest** in the document and in anything sent to MUN. It is a section of the online application. MUN says "most academic units place considerable emphasis on this section."

The only written guidance on the [apply page](https://www.mun.ca/become/graduate/apply-to-memorial/) (updated Dec 02, 2026): "Ensure that the "Statement of Interest" section is properly completed, as most academic units place considerable emphasis on this section."

### Format rules (checked 2026-12-19)

| Item | Official rule | What we use |
|---|---|---|
| Word count | None written. MUN's video says about 600 to 1,000 words unless a program says otherwise | 700 to 900 words |
| Character or page limit | None published | Two pages at most |
| Font and text size | None published | Times (TeX Gyre Termes) 12 pt, black only |
| Spacing, margins, paper size | None published | 1.5 spacing, 1 inch, US Letter |
| File format | Not stated. It is called a "section" of the online application, so it may be a typed text box | PDF, plus plain text ready to paste |
| Prompt or headings | None published | Title STATEMENT OF INTEREST in bold capitals, centred; no section headings; no name or header on either page (asked by applicant 2026-12-22; no MUN rule requiring a name found); the .txt copy has no title |

The "What we use" column is our choice, not a MUN rule.

Checked and found nothing on format: the apply page, the [program page](https://mun.ca/become/graduate/programs-and-courses/software-engineering/) (updated Oct 27, 2026), the [Faculty program page](https://www.mun.ca/engineering/graduate/programs/software-engineering/), the [Engineering graduate page](https://www.mun.ca/engineering/graduate/), calendar sections 8.7, 4.1 and 4.2 (partly read as tool summaries), and the [additional forms page](https://www.mun.ca/become/graduate/apply-to-memorial/additional-forms/) (no entry for this program). apply.mun.ca shows only a sign-in page, so the form itself has not been seen.

### Application upload rules (apply page)

- The application must be completed in English and submitted online.
- Documents go under "Documents and Supplemental Items" and **cannot be deleted once uploaded**, so upload final versions only.
- Transcripts are uploaded after submitting. Non-English ones need an official or notarized translation.
- Also uploaded: an updated resume, and degree confirmation if the degree is not on the transcript.
- Referees are entered by email and submit online. They can't be family, friends, students or people who report to you.
- All documents must be received by the deadline.

### MUN's official video guidance

Source: [How to write an effective statement of interest](https://www.youtube.com/watch?v=72w8mUo0_8g), linked from the apply page. Speaker: Dr. Rodolphe Devillers, graduate officer (Geography), who leads an admissions committee. General MUN advice, not specific to Software Engineering. Summary of the transcript:

**Purpose:** explain why you are applying to this program and why you are a good candidate.

**Possible content:** earlier studies; related employment; related publications; relevant extracurricular activities; your interest in the field; how the program helps your career goals.

**Tip 1: tailor it to this application.**
- Don't recycle much text from another university's statement.
- Research the program: courses, instructors, unique focus or structure, resources, graduate careers, professors and projects.
- Be specific about what draws you here.

**Tip 2: make it "just right".**
- Length: about **600 to 1,000 words**, unless a program requires otherwise.
- Avoid vague lines such as praising the reputation or wanting an intellectual challenge.
- Show focus but also some flexibility; a very narrow interest may look like a poor fit.
- For research programs, summarise a proposal; don't paste it (not relevant to this course-based degree).

**Tip 3: check the writing.**
- The committee also reads it as a sample of your writing.
- Check typos, grammar, clear sentences and logical order. Poor writing can sink a strong file.
- Proofread and ask other people to review it.

### Draft plan (our suggestion, not a MUN rule)

- 700 to 900 words, within two pages.
- Why software engineering; one or two projects with your own part and the result; the skill gap the courses fill (design, verification, algorithms); why a course-based program with a capstone suits the goal; career goal.
- Don't frame it around a research thesis.

## Other MUN application videos

**[Applying to graduate school: key points](https://www.youtube.com/watch?v=hmkyh--jqjk)** (Dr. Amanda Bittner, Political Science):
- Know why you want the degree and what you want to do afterwards.
- Choose programs that fit your interests; check requirements, tests, cost and location.
- Start two to three months before the deadline. Include every required document, since a missing one can lead to rejection, and follow up yourself.
- Don't email the program with questions the website already answers.

**[Reference letters: who do you ask?](https://www.youtube.com/watch?v=4vub1rBaDoI)** (Dr. Danine Farquharson, Associate Dean of Graduate Studies):
- Ask people who know your academic work well, ideally who taught you in more than one class with high grades.
- Ask early and formally: who you are, course, term, grade, number of letters, deadlines.
- After they agree, thank them and send a table of programs, deadlines and submission steps.
- Keep backup referees. Check about four working days before each deadline and remind only once.

## Program

- Master of Applied Science (M.A.Sc.) in Software Engineering. Course-based only, four terms (main page says 16 months), St. John's campus, 30 credit hours.
- Offered jointly by the Faculty of Engineering and Applied Science (ECE) and the Faculty of Science (Computer Science).
- Intake: Fall only.
- Students gain practice through course projects and a team capstone.

### Core courses (calendar 8.7)

| Code | Title |
|---|---|
| ENGI 9818 | Software Fundamentals (program page: "Software Foundations") |
| ENGI 9867 | Advanced Computing Concepts for Engineering |
| ENGI 9874 | Software Design and Specification |
| ENGI 9839 | Software Verification and Validation |
| ENGI 9837 | Software Engineering Capstone (normally final term) |
| COMP 6901 | Applied Algorithms |
| COMP 6905 | Software Engineering |

### Electives (three courses, 9 credits)

- AI 6001 Topics in Artificial Intelligence
- COMP 6903 Concurrent Computing, or ENGI 9869 Advanced Concurrent Programming
- COMP 6904 Advanced Computer Architecture, or ENGI 9861 High-Performance Computer Architecture
- COMP 6908 Database Technology and Applications
- COMP 6910 Services Computing, Semantic Web and Cloud Computing
- COMP 6916 Security and Privacy, or ENGI 9807 Computer Security (program page lists it as ENGI 9823)
- COMP 6921 Syntax and Semantics of Programming Languages
- COMP 6922 Compiling Methods
- COMP 6925 Advanced Operating Systems, or ENGI 9875 Embedded and Real-Time Systems Design
- COMP 6934 Introduction to Data Visualization
- ENGI 9838 Software Engineering Practice
- ENGI 9872 Digital Communications
- ENGI 9876 Advanced Data Networks
- ENGI 9877 Cryptography

Listing is not a promise of offering: the CS calendar marks COMP 6904, 6921, 6922 and 6925 as inactive. Don't name those in the SOP.

### Course content

No official course descriptions were found. The only outline read is [ENGI 9874, Fall 2020](https://www.engr.mun.ca/~theo/Courses/ssd/9874-downloads/9874-infosheet.pdf) (instructor Theodore Norvell): textbook Martin, *Agile Software Development*; UML and design-pattern references; Java, Git, Visual Paradigm; 35% project. It is old, so don't present it as the current syllabus.

## Admission

- A four-year bachelor's degree (or equivalent) in computer science, computer engineering or a related area, normally at least second class.
- Admission is limited and competitive, based on overall academic performance. No minimum GPA is stated in section 8.7 or on the program pages.
- English: the main program page points to the **higher** requirement. The apply page's higher tier is IELTS Academic 7, TOEFL 4.5 (new scale) or 92 (old scale), Duolingo 125, or PTE 58 in each skill. Prior study in English can give an exemption, possibly with a Medium of Instruction Letter.
- The [General Regulations 4.1](https://www.mun.ca/university-calendar/school-of-graduate-studies/school-of-graduate-studies/4/1/) (read only as a tool summary) give a lower TOEFL figure (80 internet-based) and list no IELTS score. Confirm the score with gradapply@mun.ca before booking a test.
- In the program: at least 65% in every course.

## Application

- Apply at apply.mun.ca and choose the course route. Fee: CAD 60 (Canadian) or CAD 120 (international), non-refundable.
- Needed: Statement of Interest, CV, transcript(s), two reference letters (academic or professional), self-declared average, and English proof if required.
- **Fall 2027 deadlines: April 1, 2027** (international), **May 1, 2027** (Canadian). The pages give month and day only.
- The apply page says Fall 2027 applications opened in September 2026. Send referees their requests early.

## Cost and funding

- Tuition per semester: CAD 1,858.50 (Canadian), CAD 2,416.50 (international), plus special, ancillary and insurance fees. Listed program totals: CAD 7,434 and CAD 9,666.
- No funding specific to this program was found. MUN's general funding statement is about research programs.
- Graduate Internship Program: MASc Software Engineering is eligible. Students are nominated by cumulative average (up to four per program) and a placement is not guaranteed. The dates on the page are for the 2027 cohort, not Fall 2027 entrants.

## People

- Program Chair: [Dr. Stephen Czarnuch](https://www.mun.ca/engineering/about/our-people/stephen-czarnuch/), sczarnuch@mun.ca
- Program Officer: Nicole Parisi, nparisi@mun.ca
- Application help: gradapply@mun.ca

A course-based program needs no supervisor, so naming faculty is optional. Name one only if it ties to real experience.

| Faculty | Interests | Source note |
|---|---|---|
| [Jonathan Anderson](https://www.mun.ca/engineering/about/our-people/jonathan-anderson/) | Operating-system security, secure systems, marine and critical-system cybersecurity, sandboxing | Page updated Dec 2026; projects undated |
| [Theodore Norvell](https://www.mun.ca/engineering/about/our-people/theodore-s-norvell/) | Formal development and verification, software correctness, concurrent languages | Page updated 2022 |
| [Dennis Peters](https://www.mun.ca/engineering/about/our-people/dennis-k-peters/) | Requirements specification, automated testing, design documentation (interests from a 2023 listing) | Now Associate Dean Undergraduate |

Current course instructors are not confirmed.

## Files

- `MUN-MASc-Software-Engineering.tex` and `.pdf`: the only Statement of Interest, the full draft, 2 pages, 1000 words (counted 2026-12-24), no `[PLACEHOLDER]` markers. Intake is Fall 2027.
- `MUN-MASc-Software-Engineering.txt`: the same text as plain text, to paste into the online form (about 5858 characters). Regenerate it after every `.tex` change.
- **Do not trim it.** The applicant will trim it later.
- 2026-12-22: section 3 (Academic Projects and Research Experience) rewritten to 150 words or fewer at the applicant's request, worded and angled differently from both MUN letters (re-read 2026-12-22). The LLM/RAG testing sentences were dropped from it. Later the same day, at the applicant's request: plain explanation of the robot, test details removed, and a statement that they are going to publish both the review paper and a research paper on the capstone.
- [Review-Paper-Project](https://github.com/chinmoy567/Review-Paper-Project) (given 2026-12-22) is a different, larger draft pipeline (100+ papers). The SOP uses the 39-paper review only; applicant to confirm.
- 2026-12-20 and 2026-12-22: new web searches (on 2026-12-22 also a re-read of the apply page, both program pages and the Engineering research-student FAQ) found no official word limit or format rule. The apply page only asks that the section be properly completed and points to the video below.

## Review of the statement (2026-12-23)

Full reports: `SOP/06-review.md` (logic, order), `SOP/07-ai-audit.md`, `SOP/09-fact-check.md`, `SOP/teacher-read.md`. The statement itself was not changed.

- Memorial facts rechecked: degree name, course-based, Fall intake, course projects and required team capstone are correct. Algorithms is core; databases (COMP 6908) and cloud computing (COMP 6910) are electives.
- "Very few of the fully self-driving robots were tested in real conditions" is supported: 2 of 27 fully autonomous papers had a real-world field test (`data/analysis_output.md`, review repo). The 15% figure is for all 39 papers. This replaces finding 4 in `07-ai-audit.md` and the "check the exact count" note in `06-review.md`.
- Robot limits in its repo: tested only on indoor floors, no rubble trials; tap-to-answer works on the real screen (confirmed by the applicant 2026-12-24; the repo still marks test I29 `[NOT VERIFIED]`, so update it there); the Wi-Fi comes from an ordinary router.
- Both papers are still drafts in their repos; no submission record found.
- Program English tier (6.5 or 7) is unclear: the 2026-12-23 reading did not find the higher tier on the program page. Ask gradapply@mun.ca.

## Open items

- Applicant to confirm: Canadian or international status, and English test or exemption.
- Degree, university and grades are in `SOP/profile.md`. Check the certificate dates noted there, and whether the medium-of-instruction certificate removes the need for an English test.
- Sign in at apply.mun.ca and check whether the Statement of Interest is a text box or an upload, and whether it has a character limit.
- Before submitting, check that the `.txt` copy matches the `.tex`.
- Not collected: special and ancillary fee amounts, official course descriptions, current course instructors.
