# Fact check: Memorial MASc Software Engineering, Statement of Interest

Checked 2026-12-23. Report only; the statement was not edited. The applicant is "they".

**Verdict:** no invented fact found. One claim should be reworded (1), one confirmed on the hardware (2) and three confirmed by the applicant (3 to 5).

Status: **verified**, **applicant's word only**, **conflict**, **not verifiable** (searched, no source).

Sources: [M1](https://mun.ca/become/graduate/programs-and-courses/software-engineering/) main page (updated 21 Dec 2026); [M2](https://www.mun.ca/engineering/graduate/programs/software-engineering/) Faculty page; [M3](https://www.mun.ca/university-calendar/school-of-graduate-studies/school-of-graduate-studies/8/7/) calendar 8.7; P = `SOP/profile.md`; C = the MUN content file; [R](https://github.com/baiust999/robort-code-from-pi) robot repo; [V](https://github.com/chinmoy567/ReviewPaper_A-Systematic-Review-of-Teleoperation-Human-Robot-Collaboration-and-Autonomous-Approaches) review repo. Web pages were read through a tool that summarises and quotes them.

## Act on these

1. **"the whole program is about software engineering"**: overstated. M2 says "increased focus on software engineering" and "decreased emphasis on" hardware, digital design and communications. Electives still include Digital Communications, Cryptography and Embedded Systems. "Focuses on software engineering" is safe.
2. **"can answer by tapping its screen"**: built in software, not confirmed on the real screen. The architecture document says touch input "was not connected to the Pi on 2026-10-30"; test I29 has no result. Confirm it works now, or say the robot was designed to do this.
3. **"my father's medicine shop"**: P also says the father is "involved with a diagnosis centre (role to confirm)". Both can be true; confirm.
4. **Future goal**: P (20 Dec) records an e-commerce company growing into a marketplace like Daraz. The statement says own company, IELTS app, small SaaS and web apps. Confirm the statement is current.
5. **DOT-iT**: no public page found under this name in three searches, so spelling and existence could not be checked online. Match the appointment letter.

## Claim by claim

### Introduction

| Quote | Status | Source and note |
|---|---|---|
| "Master of Applied Science in Software Engineering" | verified | M1, M2, M3 |
| "Fall 2027" | verified | M2: "Intake: Fall, each year"; the year is the applicant's target (C) |
| "course-based program" | verified | M1, M2, M3 |
| "through practical projects" | verified | M1: course projects and capstone |
| "first through freelancing and university projects, and now as a software engineer" | applicant's word only | P |

### Background

| Quote | Status | Source and note |
|---|---|---|
| "first computer during COVID-19", YouTube, video editing, graphic design, WordPress, PHP, freelancing | applicant's word only | P, consistent |
| University name and "BAIUST" | verified | P; search results from baiust.ac.bd (the direct fetch failed) |
| "fell to 2.89 in my second semester" | verified | P: 3.32 to 2.89 |
| "rose every semester to 3.69 in my last" | verified | P: 2.89, 3.04, 3.38, 3.39, 3.43, 3.53, 3.69 |
| "A+ in theory and lab for Software Engineering and Design Patterns" | verified | P: CSE 317 and 318 |
| "In November 2026, I completed my four-year CSE degree (CGPA 3.32/4.00)" | verified | P: 26 Nov 2026. Recalculated from semester GPAs: 3.32. The medium-of-instruction certificate, dated 6 Oct 2026, already says the degree was awarded |

### Robot and papers

| Quote | Status | Source and note |
|---|---|---|
| "designed to enter a dangerous place, like a damaged building" | verified as a design aim | R; no rubble or field trial, so keep "designed to" |
| "drives it from a laptop, sees through its camera" | verified as built | R; formal camera test I9 has no result |
| "checks for gas and temperature" | verified as built | R; accuracy tests H12 and H13 have no result |
| "can talk to a trapped person" | verified | R, architecture: "Both audio directions work on the robot" |
| "can answer by tapping its screen" | **conflict** | Item 2 |
| "the robot does not need it" (internet) | verified as designed | R; offline-map test I17a has no result |
| "Raspberry Pi and the laptop join the same Wi-Fi network" | verified | R README; C |
| "If that connection drops, the robot stops by itself" | verified as designed | R: Arduino stops the motors after 2 s without a command. C records 30 of 30 trials measuring drive removal, not wheel stop; the repo's context file says the physical stop test is pending. Do not claim a stopping time or distance |
| "team of three", "completely self-funded", division of work | applicant's word only | P, C; referees should agree |
| "reviewed 39 papers on rescue robots from 2025 and 2026" | verified | V |
| "With the same two teammates" | applicant's word only | C lists three authors, and says the applicant did most of the work |
| "Very few of the fully self-driving robots were tested in real conditions" | verified | V: 2 of 27 (strict) or 4 of 27 (lenient) |
| "preparing both ... for publication" | verified | V is an unsubmitted draft; C lists both as in preparation |

### Work

| Quote | Status | Source and note |
|---|---|---|
| "many companies in Bangladesh, India and Dubai", "many agencies" | applicant's word only | P. Both named companies list Dhaka; no Indian or Dubai company is named |
| "IMBD Agency" | verified (name) | [Own site](https://www.imbdagency.com/): "IMBD Agency Ltd."; without "Ltd" is acceptable. It is a digital marketing agency, so be ready to explain the role |
| "Beyond Bracket Ltd" | verified (name) | [Own site](https://beyondbracket.com/): "Beyond Bracket Ltd." |
| "about a dozen local pharmacies" | applicant's word only | P: 10 to 13 stores |
| "seven or eight e-commerce platforms", "Many are still in use" | applicant's word only | P |
| DOT-iT, intern June 2026, full-time since 1 December 2026 | applicant's word only | P, C; name not verifiable (item 5) |
| "Comilla Bigyan College" | verified (spelling) | [EIIN 135703 listing](https://locator.eduportalbd.com/institutes/?ins=135703) and [Sohopathi](https://www.sohopathi.com/comilla-bigyan-college-comilla/). A [Facebook page](https://www.facebook.com/p/Comilla-Biggan-College-100047698706494/) near the same mosque uses "Biggan"; ask the college which it prefers. "Cumilla" for the city and "Comilla" in the college name can both stand |
| College "uses daily"; study abroad system; "With my team" | applicant's word only | P, C |
| IELTS app: alone, four sections, unfinished, launch after own exam | applicant's word only | C. Update if the exam is taken before submission |
| Daily design discussions; college software errors and manual checks | applicant's word only | P, C. C leaves open whether DOT-iT accepts the college being named beside these errors |

### Why Memorial

| Quote | Status | Source and note |
|---|---|---|
| "the whole program is about software engineering" | **conflict** (overstated) | Item 1 |
| "Software Verification and Validation is a core course" | verified | M2, M3: ENGI 9839 |
| "Applied Algorithms" (not called core) | verified | M2, M3: COMP 6901, core |
| "algorithms course I took at BAIUST, where I got an A+" | verified | P: CSE 221 A+ (the lab, CSE 222, was A) |
| "Electives in databases and cloud computing" | verified | M2, M3: COMP 6908 and COMP 6910. Listing does not guarantee they run |
| "Software Engineering Capstone is also a team project" | verified | M1: "substantial team capstone project"; M2, M3: ENGI 9837 |
| "courses in architecture, design, verification and algorithms" | verified | M2. Design, verification and algorithms are course titles; software architecture is not |
| "What I learn about ... maintenance at Memorial" | not verifiable | No course title mentions maintenance |

### Goals

| Quote | Status | Source and note |
|---|---|---|
| BJIT "in Dhaka", large enterprise systems | verified | [BJIT](https://bjitgroup.com/about-us): Dhaka offshore development center, internal business software for enterprises. Its pages do not mention banking |
| Brain Station 23 "in Dhaka", banking apps | verified | [Own site](https://brainstation-23.com/): Dhaka office, digital banking software; [TBS](https://www.tbsnews.net/node/792466): City Touch banking app |
| "own company", IELTS app, SaaS and web apps | **conflict** with an older note | Item 4 |
| "popular iLovePDF" | verified | [Own site](https://www.ilovepdf.com/): spelling, "trusted by millions of users" |

## Consistency

- Dates agree: internship June 2026, degree November 2026, full-time December 2026.
- The review draft spells the applicant's surname differently from the transcript (noted in C). Fix it before submitting the paper.

## Could not open or confirm

- baiust.ac.bd: direct fetch failed. The college Facebook page opened with only its name; the mosque detail came from a search result.
- No official website found for DOT-iT or the college.
- MUN pages do not show which electives will run in 2027-28.
