# Project Context

Read this file when you need context about this project. Update it whenever a fact, link, decision or file changes.

## Goal

Three separate Statements of Purpose, one per university, each as a `.tex` file and a matching PDF.

## Links given by the user

### 1. Memorial University of Newfoundland (MUN): MASc in Software Engineering
- Main program page: https://mun.ca/become/graduate/programs-and-courses/software-engineering/
- Faculty of Engineering page: https://www.mun.ca/engineering/graduate/programs/software-engineering/

### 2. University of Calgary: MEng Software (Electrical and Computer Engineering)
- Main graduate program page: https://grad.ucalgary.ca/future-students/explore-programs/electrical-and-computer-engineering-meng-software-course
- Schulich School of Engineering page: https://schulich.ucalgary.ca/electrical-computer/programs/graduate/master-engineering-course-based-software

### 3. University of New Brunswick (UNB): Master of Applied Cybersecurity (MACSec)
- Program page: https://www.unb.ca/fredericton/cs/grad/masters/macsec/index.html

## Verified facts (official pages, checked 2026-12-19)

Recheck before submitting. None of the pages read gave an SOP word or page limit.

### MUN
- Course-based, four terms (the main page says 16 months). Fall intake.
- Requires a degree in computer science, computer engineering or a cognate area.
- Deadlines: April 1 (international), May 1 (Canadian).
- The general application has a "Statement of Interest" section.
- Courses include ENGI 9874 (Software Design and Specification), ENGI 9839 (Software Verification and Validation), ENGI 9837 (Capstone).

### University of Calgary
- Software specialization requires a four-year bachelor's degree in engineering. Minimum GPA 3.0/4.0 over the last two years.
- Deadline for September entry with a software engineering background: April 1. December 1 (international, May entry, other backgrounds) has passed.
- The pages disagree on which intakes are offered.
- No supervisor needed. The grad page lists no references or work samples.
- Other source: https://calendar.ucalgary.ca/programs/ENECMENG/admissions-cMwRI

### UNB
- One year, three semesters, with the Canadian Institute for Cybersecurity.
- Minimum GPA of B. Requires software engineering, data structures, operating systems, algorithms, and computer architecture or machine-level programming.
- Fall deadline: January 15, annotated "extended to February 28" (the year it applies to is unclear).
- Courses include CS6415 (Network Security), CS6417 (Software Security), CS6419 (Digital Forensics), CS6495 (Capstone).
- Other source: https://www.unb.ca/fredericton/cs/grad/admission.html

## Files

- `sop.tex`: master template.
- `SOP/<University>/`: one tailored `.tex` and `.pdf` per university. Currently skeletons with `[PLACEHOLDER]` markers.
- `.claude/CLAUDE.md`: working rules (recompile, commit, push).
- `build/`: LaTeX auxiliary files only.

## Status and open items

- The three skeletons are committed locally but not pushed: they contain contact details and the repository is public. Waiting for the user's decision.
- Still needed from the user: degree, university, year and GPA; two or three projects or jobs with results; career goal; intake term and whether applying as an international student.
