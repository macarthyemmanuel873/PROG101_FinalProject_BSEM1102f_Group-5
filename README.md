# PROG101_FinalProject_BSEM1102f_Group-5
A Tinder-style matching system that connects job seekers in Sierra Leone with service providers. Seekers swipe on ranked jobs, gigs and apprenticeships, and a match happens only when both sides agree. Designed with pseudocode, a draw.io flowchart and Flowgorithm for PROG101. Open source, aligned with SDG 8.
# WokKonek SL ðŸ‡¸ðŸ‡±
### Swipe right on work: connecting Sierra Leone's job seekers with the people who need them

![Licence: MIT](https://img.shields.io/badge/licence-MIT-green) ![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-blue) ![SDG 8](https://img.shields.io/badge/SDG-8%20Decent%20Work-a21942) ![Designed in Flowgorithm](https://img.shields.io/badge/designed%20in-Flowgorithm-orange)

**WokKonek SL** (from the Krio *wok*, "work", and *konek*, "connect") is a Tinder-style matching system that connects job seekers in Sierra Leone with service providers. Seekers swipe on ranked jobs, gigs and apprenticeships, and a match happens only when both sides agree.

| | |
|---|---|
| **Course** | PROG101 â€“ Principles of Programming Logic and Design |
| **Institution** | Limkokwing University of Creative Technology, Sierra Leone |
| **Assessment** | Final Group Project (20%) |
| **Semester** | Semester 01, September 2026 â€“ January 2027 |
| **Examiner** | Elijah Fullah |
| **Group name** | [Group Name] |
| **Class** | [Class code] |

---

## ðŸ‘¥ Group Members

| # | Full name | Student ID | Role in project |
|---|---|---|---|
| 1 | Choeramdeh Kemie Lewis | [Student ID] | [Role] |
| 2 | [Full name] | [Student ID] | [Role] |
| 3 | [Full name] | [Student ID] | [Role] |
| 4 | [Full name] | [Student ID] | [Role] |
| 5 | [Full name] | [Student ID] | [Role] |
| 6 | [Full name] | [Student ID] | [Role] |

---

## ðŸ“ Repository Contents

This repository holds every deliverable required by the project brief. The **report** folder contains the formal submission. The **flowcharts** and **pseudocode** folders contain the logic design: one system flowchart in draw.io and a complete runnable program in Flowgorithm, plus pseudocode for every function. The **presentation** folder has the slides for the 5-minute presentation, and **docs** holds the testing evidence and the group's meeting minutes. This README also reproduces the full report below, so the whole project can be read directly on GitHub.

| Folder / file | Description |
|---|---|
| `README.md` | Project overview, group members, repository guide and the full project report |
| `LICENSE` | MIT licence for the designs and code; documentation is CC BY 4.0 |
| `CONTRIBUTING.md` | How others can contribute (branches, commit messages, pull requests) |
| `report/WokKonek_SL_Final_Report.pdf` | Final report for submission (Tahoma 10, 1.15 spacing, justified) |
| `report/WokKonek_SL_Final_Report.docx` | Editable Word version of the report |
| `flowcharts/WokKonek_SL_Flowchart.png` | Complete system flowchart as a single draw.io-style diagram |
| `flowcharts/WokKonek_SL_Flowchart.drawio` | Editable source of the flowchart (open at app.diagrams.net) |
| `flowcharts/WokKonek_SL.fprg` | Runnable Flowgorithm program with all 19 functions |
| `pseudocode/WokKonek_SL_pseudocode.txt` | Pseudocode for all 19 functions |
| `presentation/WokKonek_SL_Presentation.pptx` | 10-slide project presentation with speaker notes |
| `docs/test-plan.md` | 16 desk-check test cases with expected results |
| `docs/meeting-minutes/` | Minutes of every group meeting (date, attendees, decisions, actions) |

---

## â–¶ï¸ How to Run the Design
1. Install [Flowgorithm](http://www.flowgorithm.org/) (Windows).
2. Open `flowcharts/WokKonek_SL.fprg` and press **Run**.
3. Choose **2** (Log in) and use the sample account: phone `076000001`, PIN `1234`.
4. Choose **4** to start swiping: type **R** (interested), **L** (skip) or **Q** (quit).

---

# ðŸ“„ Full Project Report

**Contents**

- [1. Executive Summary](#1-executive-summary)
- [2. Problem Identification and Community Relevance](#2-problem-identification-and-community-relevance)
- [3. Requirements Analysis](#3-requirements-analysis)
- [4. Computational Thinking Process](#4-computational-thinking-process)
- [5. Algorithm Design](#5-algorithm-design)
- [6. Functional Module Design](#6-functional-module-design)
- [7. Inputâ€“Processingâ€“Output (IPO) Design](#7-inputprocessingoutput-ipo-design)
- [8. Pseudocode](#8-pseudocode)
- [9. System Flowchart](#9-system-flowchart)
- [10. Expected Outputs](#10-expected-outputs)
- [11. Testing and Validation (Desk Check)](#11-testing-and-validation-desk-check)
- [12. Open Source, Digital Public Goods and SDG Integration](#12-open-source-digital-public-goods-and-sdg-integration)
- [13. GitHub Repository and Version Control](#13-github-repository-and-version-control)
- [14. Project Management](#14-project-management)
- [15. Limitations and Future Work](#15-limitations-and-future-work)
- [16. Conclusion](#16-conclusion)
- [References](#references)

---

## 1. Executive Summary

WokKonek SL (from the Krio word **wok**, meaning work, and **konek**, meaning connect) is a software design for a matching platform that connects job seekers in Sierra Leone with people and businesses that need their skills. It borrows the interaction model of dating apps such as Tinder: a job seeker sees one opportunity card at a time and swipes right (interested) or left (skip). A service provider sets the conditions under which they accept a candidate, which acts as the provider's own swipe. When both sides say yes, the system records a **mutual match** and shares contact details by SMS.

A key idea is that service providers can **improvise** the kind of opportunity they offer. Besides full-time and part-time jobs, they can post one-off gigs (a weekend catering job, a plumbing repair) or apprenticeships in which an experienced tailor, electrician or mechanic trains a young person for a stipend. The matching algorithm deliberately rewards apprenticeships for people who do not yet have the skill, so the system creates pathways into work and not only placements for people who are already qualified.

In line with the brief, this project focuses on **logic and design rather than implementation**. The deliverables are a problem and requirements analysis, a computational-thinking breakdown, algorithms, pseudocode, a complete multi-function program designed in **Flowgorithm** (19 functions), IPO tables, expected outputs, a test plan, an open-source and Digital Public Good (DPG) strategy, and a GitHub repository. The design was traced with test inputs to confirm that every path produces the expected results (Section 11).

## 2. Problem Identification and Community Relevance

### 2.1 Background

Sierra Leone has a young and growing population of about 8.6 million people and a labour force of about 2.86 million (World Bank, via Trading Economics and TheGlobalEconomy). At first glance the official unemployment rate looks low: the World Bank's modelled ILO estimate of youth unemployment (ages 15â€“24) was about 3.7% in 2025. This number hides the real problem. The ILO measure counts anyone who did even one hour of paid work in a week as employed, so it does not capture the many young people who survive on irregular, low-paid or unproductive work.

The clearer picture is informality: about **93% of all employment in Sierra Leone is informal** (World Bank / ILO, 2018), meaning most workers have no contract, no social protection and no stable income. Other estimates that use broader definitions put youth unemployment and underemployment far higher. For a young graduate in Freetown or a trained tailor in Kenema, the problem is rarely that no work exists at all. It is that they **cannot find the right work at the right time**, and employers cannot find reliable people they can trust.

### 2.2 Problem Statement

Job seekers and service providers in Sierra Leone lack a simple, trusted and affordable way to find each other. Hiring depends on word of mouth, personal connections and notice boards. This leads to:

- **Information gaps**: a skilled electrician in Bo does not know that a solar company in Freetown is hiring, and the company does not know he exists.

- **Unfair access**: opportunities go to people with connections, not necessarily to the best-suited candidate.

- **Wasted time and transport money**: job seekers travel to apply for jobs that do not match their skills, pay expectations or location.

- **No path for people without skills**: small businesses that could train an apprentice have no channel to advertise that they can train, not just hire.

- **No trust signals**: employers have no record of a worker's reliability, and workers have no record of which employers pay fairly.

### 2.3 Who is affected (stakeholders)

| **Stakeholder**                                                      | **Need**                                           | **How WokKonek SL helps**                                                  |
|----------------------------------------------------------------------|----------------------------------------------------|----------------------------------------------------------------------------|
| Unemployed and underemployed youth                                   | Find suitable, paid work or training close to home | Ranked opportunity cards that match skill, district, pay and work type     |
| Artisans and small businesses (tailors, mechanics, caterers)         | Find reliable workers or apprentices quickly       | Post a job, gig or apprenticeship in minutes and set a minimum match score |
| Larger employers and NGOs                                            | Reach candidates outside Freetown                  | District-based matching across all 16 districts                            |
| Government and development partners (e.g. Ministry of Youth Affairs) | Evidence about the labour market                   | Anonymous impact report (matches, completed jobs, success rate)            |
| Communities and families                                             | Stable household income                            | More young people in productive work                                       |

### 2.4 Why a Tinder-style design?

Swiping is simple, quick and familiar to young smartphone users. It reduces a complex search to a series of yes/no decisions, which suits people with limited data bundles and time. Because each card shows a **match percentage**, users understand at a glance why an opportunity was suggested. The two-sided acceptance (the seeker swipes right **and** the provider's rule accepts) means no one's time is wasted on one-sided interest.

## 3. Requirements Analysis

### 3.1 Functional requirements

| **ID** | **Requirement**                                                                                                                       | **Module / function** |
|--------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| FR1    | A job seeker can register with phone number, name, 4-digit PIN, skill, district, minimum pay and preferred work type.                 | RegisterSeeker        |
| FR2    | The system rejects a phone number that is already registered.                                                                         | FindSeeker            |
| FR3    | A registered seeker can log in with phone number and PIN; the account locks after 3 wrong PINs.                                       | Login                 |
| FR4    | A service provider can post a full-time job, part-time job, one-off gig or apprenticeship, with pay, slots and a minimum match score. | PostOpportunity       |
| FR5    | The system calculates a 0â€“100 match score between a seeker and each opportunity.                                                      | ComputeMatchScore     |
| FR6    | The system ranks opportunities from highest to lowest score.                                                                          | SortByScore           |
| FR7    | The seeker sees one card at a time and can swipe right (R), left (L) or quit (Q). Cards below 40% or with no slots are hidden.        | SwipeSession          |
| FR8    | A card a seeker has already swiped is never shown to them again.                                                                      | HasSwiped             |
| FR9    | A right swipe becomes a match only if the provider's rule accepts (score â‰¥ provider minimum and a slot is free).                      | ProviderDecision      |
| FR10   | A seeker can view all their matches and their status (Active / Completed).                                                            | ViewMatches           |
| FR11   | After a job, the seeker rates the provider 1â€“5 stars; the average rating is updated.                                                  | RateJob               |
| FR12   | The system produces a community impact report.                                                                                        | ImpactReport          |
| FR13   | Every numeric input is validated and the user is asked again until it is valid.                                                       | ReadIntInRange        |

### 3.2 Non-functional requirements

- **Usability**: simple numbered menus and one-letter swipe commands, so the design can later run on basic phones through USSD or SMS.

- **Accessibility**: plain language with Krio-friendly naming; future versions add Krio audio prompts for users with low literacy.

- **Security and privacy**: PIN-protected accounts, 3-attempt lock-out, and contact details shared only after a mutual match.

- **Performance**: each swipe session scores and sorts all opportunities in one pass; this is fast for the design limits (30 opportunities, 20 seekers per device demo).

- **Reliability**: every array write checks capacity first (for example counts[2] < 200) so the program never goes out of bounds.

- **Maintainability**: 19 small functions, each with one job, so contributors can improve one part without breaking others.

- **Openness**: all designs are published under an open-source licence on GitHub (see Section 12).

### 3.3 Constraints and assumptions

- As required by the brief, the solution is a logical design in Flowgorithm and pseudocode, not a deployed application.

- Flowgorithm has no records/structures or global variables, so data is held in **parallel arrays** declared in Main and passed by reference to functions.

- Because functions can return only one value, the four running totals are stored in one array, **counts[0..3]**, which every function can update.

- Pay is in New Leones (NLe). Contact sharing by SMS is represented by an output message.

- Sample data (six opportunities and two seekers) is loaded at start-up so the examiner can test immediately.

## 4. Computational Thinking Process

### 4.1 Decomposition

The large problem, 'connect unemployed people with work', was broken into smaller problems that can each be solved by one module:

- **Who is looking?** â†’ registration and log-in (RegisterSeeker, FindSeeker, Login).

- **What work is available?** â†’ posting opportunities (PostOpportunity).

- **How good is each fit?** â†’ scoring (ComputeMatchScore).

- **Which should be shown first?** â†’ ranking (SortByScore).

- **How does the user decide?** â†’ swiping (SwipeSession, HasSwiped).

- **Does the provider agree?** â†’ provider rule (ProviderDecision).

- **What happened afterwards?** â†’ matches, ratings and reporting (ViewMatches, RateJob, ImpactReport).

- **Shared helpers** â†’ input validation and list display (ReadIntInRange, ShowList, ShowMainMenu).

### 4.2 Pattern recognition

- Many inputs share one pattern, 'ask for a number until it is inside a range'. This became one reusable function, **ReadIntInRange**, used 17 times.

- Skills, districts and work types are all numbered lists, so they share one display function, **ShowList**.

- Finding a phone number, checking swipe history and counting matches all follow the **linear search / counting loop** pattern.

- Matching on a dating app and matching for jobs share the same pattern: two parties, a compatibility score, and mutual consent.

### 4.3 Abstraction

Real people and businesses have hundreds of attributes. We kept only the details that decide whether a match is good: **skill, district, pay and work type** for both sides, plus the provider's **minimum score** and **number of slots**. Names and phone numbers are stored only for identification. Skills and districts are stored as numbers (codes) instead of text, which makes comparisons simple and reliable.

### 4.4 Algorithm design

Each sub-problem was then written as a step-by-step algorithm (Section 5), expressed in pseudocode (Section 8) and drawn as one system flowchart (Section 9), and built as a runnable Flowgorithm program.

## 5. Algorithm Design

### 5.1 Match-scoring algorithm (ComputeMatchScore)

The heart of the system is a **weighted scoring algorithm** that turns four comparisons into a score from 0 to 100:

| **Factor** | **Rule** | **Points** | **Reason** |
|---|---|---|---|
| Skill | Opportunity skill = seeker skill<br>Otherwise, if the opportunity is an apprenticeship | 40<br>20 | Skill fit matters most; apprenticeships welcome beginners |
| Location | Same district | 25 | Avoids transport costs, which are a real barrier |
| Pay | Pay â‰¥ seeker minimum<br>Pay â‰¥ 75% of minimum | 20<br>10 | Partial credit for offers that are close |
| Work type | Same type, or seeker is 'open to anything' | 15 | Respects availability (studies, family) |
| Cap | If score > 100, set to 100 | â€“ | Keeps the scale consistent |

Steps: (1) set score to 0; (2) add skill points; (3) add district points; (4) add pay points (using integer arithmetic oPay Ã— 4 â‰¥ sMinPay Ã— 3 to test the 75% rule without decimals); (5) add work-type points; (6) cap at 100; (7) return score.

### 5.2 Ranking algorithm (SortByScore)

To show the best cards first, the system sorts an **index array** (order) by the scores using **bubble sort** in descending order. Sorting indexes instead of the data means the ten opportunity arrays never have to be rearranged. Steps: for each pass i from 0 to nâˆ’2, compare each neighbouring pair j and j+1 up to nâˆ’2âˆ’i; if scores[order[j]] < scores[order[j+1]], swap order[j] and order[j+1]. Because the swap uses strict 'less than', equal scores keep their original posting order (the sort is stable).

### 5.3 Swipe-session algorithm (SwipeSession)

1.  Score every opportunity for the logged-in seeker and store order[i] = i.

2.  Sort order by score (5.2).

3.  Walk through order while there are cards left and the user has not quit.

4.  Skip a card if its score is below 40, it has no slots left, or the seeker already swiped it (HasSwiped).

5.  Display the card: match %, title, provider, district, type, pay and slots.

6.  Read R, L or Q; repeat the question until the input is valid.

7.  Q â†’ stop. Otherwise record the swipe (seeker, opportunity, direction).

8.  R â†’ call ProviderDecision. If accepted: record a match, reduce slots by 1, and announce 'IT'S A MATCH!'. If not: tell the seeker their interest was sent.

9.  When the loop ends, tell the seeker if no cards were available.

### 5.4 Mutual-match rule (ProviderDecision)

A match needs consent from both sides. The seeker's right swipe is their consent; the provider's consent is the rule they set when posting: **accept = (slots > 0) AND (score â‰¥ minimum score)**. This lets small businesses take part without checking the app all day.

### 5.5 Secure log-in algorithm (Login)

Search for the phone number with a linear search (FindSeeker). If not found, show an error. Otherwise allow up to three PIN attempts in a WHILE loop that stops on success or after the third failure, showing the attempts left each time. On success return the seeker's index; otherwise return âˆ’1 and lock the account for the session.

### 5.6 Rating algorithm (RateJob)

List the seeker's matches; read the match number; check that it belongs to the seeker and is not already completed; read 1â€“5 stars; add the stars to the provider's total and increase the provider's rating count; mark the match completed and the seeker as employed; calculate **average = total Ã· count** as a real number and display it to one decimal place.

### 5.7 Input validation algorithm (ReadIntInRange)

Display the prompt with its allowed range, read a value, and WHILE the value is below the minimum or above the maximum, display an error and read again. Return the valid value. Using one function for this makes every menu in the system robust against invalid entries.

## 6. Functional Module Design

### 6.1 System overview

The whole system is drawn as one flowchart in Section 9 (Figure 1). It shows the start-up, the main menu and the path taken by each of the eight menu choices.

### 6.2 Module and function list

| **#** | **Function**            | **Module**           | **Returns** | **Purpose**                                                                                           |
|--------|-------------------------|----------------------|-------------|-------------------------------------------------------------------------------------------------------|
| 1      | Main                    | Control              | None        | Entry point: loads data, then runs the menu loop until the user chooses Exit.                         |
| 2      | ShowMainMenu            | User interface       | Integer     | Displays the main menu and returns a validated choice.                                                |
| 3      | ReadIntInRange          | Utility              | Integer     | Reusable input validation: keeps asking until the number is inside the allowed range.                 |
| 4      | ShowList                | Utility              | None        | Prints any numbered list (skills, districts, types).                                                  |
| 5      | LoadReferenceData       | Data setup           | None        | Loads the reference lists of skills, districts and opportunity types.                                 |
| 6      | LoadSampleOpportunities | Data setup           | None        | Adds six demo opportunities from local providers so the system can be tested.                         |
| 7      | LoadSampleSeekers       | Data setup           | None        | Adds two demo job seekers so log-in can be tested.                                                    |
| 8      | FindSeeker              | Accounts             | Integer     | Linear search: returns the index of a seeker with this phone number, or -1.                           |
| 9      | RegisterSeeker          | Accounts             | Integer     | Creates a job-seeker profile with validated inputs; returns the new seeker's index or -1.             |
| 10     | Login                   | Accounts             | Integer     | Finds the seeker by phone, allows up to 3 PIN attempts, returns the seeker index or -1.               |
| 11     | PostOpportunity         | Provider             | None        | Lets a service provider publish a job, gig or apprenticeship with validated details.                  |
| 12     | ComputeMatchScore       | Matching engine      | Integer     | Weighted scoring algorithm (0-100) comparing a seeker profile with an opportunity.                    |
| 13     | HasSwiped               | Matching engine      | Boolean     | Checks the swipe history so a seeker never sees the same card twice.                                  |
| 14     | SortByScore             | Matching engine      | None        | Bubble sort that orders opportunity indexes from best to worst match.                                 |
| 15     | ProviderDecision        | Matching engine      | Boolean     | Provider-side swipe: accepts the seeker if a slot is free and the score meets the provider's minimum. |
| 16     | SwipeSession            | Matching engine      | None        | Core feature: scores, ranks and shows opportunity cards; records swipes and creates mutual matches.   |
| 17     | ViewMatches             | Matches and feedback | Integer     | Lists every match that belongs to the logged-in seeker; returns how many were found.                  |
| 18     | RateJob                 | Matches and feedback | None        | Marks a match as completed, records a 1-5 star rating and updates the provider's average.             |
| 19     | ImpactReport            | Reporting            | None        | Summarises SDG 8 impact: seekers, opportunities, matches, completed jobs and success rate.            |

### 6.3 Data design

All data lives in arrays declared in Main. Arrays with the same prefix are **parallel**: index n in every skâ€¦ array describes the same job seeker.

| **Data group**      | **Arrays (size)**                                                                                                    | **Meaning**                                                     |
|---------------------|----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Reference lists     | skillName (10), districtName (16), typeName (5)                                                                      | Names for the skill, district and work-type codes               |
| Job seekers (skâ€¦)   | skName, skPhone, skPin, skSkill, skDistrict, skMinPay, skType, skEmployed (20 each)                                  | One job-seeker profile per index                                |
| Opportunities (opâ€¦) | opProvider, opTitle, opSkill, opDistrict, opPay, opType, opMinScore, opSlots, opRatingTotal, opRatingCount (30 each) | One opportunity per index, including provider ratings           |
| Swipes (swâ€¦)        | swSeeker, swOpp, swDir (200 each)                                                                                    | History of every swipe                                          |
| Matches (maâ€¦)       | maSeeker, maOpp, maStatus (50 each)                                                                                  | Mutual matches; status 0 = Active, 1 = Completed                |
| Counters            | counts (4)                                                                                                           | [0] seekers, [1] opportunities, [2] swipes, [3] matches |
| Session             | currentSeeker                                                                                                        | Index of the logged-in seeker, or âˆ’1                            |

### 6.4 Logical structures used

| **Structure**                    | **Where it is used**                                                                                                         |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Sequence                         | Every function, e.g. storing a new profile in RegisterSeeker                                                                 |
| Decision (IF / ELSE)             | Scoring rules, login check, menu routing, provider decision, capacity checks                                                 |
| Nested decisions (ELSE IF chain) | Main menu routing (choices 1â€“7)                                                                                              |
| Pre-test loop (WHILE)            | Input validation, PIN attempts, linear searches, swipe loop                                                                  |
| Post-test loop (DO â€¦ WHILE)      | Main menu: the menu must show at least once                                                                                  |
| Counter loop (FOR)               | Scoring every opportunity, listing items, report counts                                                                      |
| Nested loops                     | Bubble sort (two FOR loops)                                                                                                  |
| Functions with return values     | ReadIntInRange, FindSeeker, Login, ComputeMatchScore, HasSwiped, ProviderDecision, ViewMatches, ShowMainMenu, RegisterSeeker |
| Procedures (no return)           | ShowList, PostOpportunity, SortByScore, SwipeSession, RateJob, ImpactReport, data loaders                                    |
| Arrays and parallel arrays       | All stored data; arrays are passed by reference                                                                              |
| Searching and sorting            | Linear search (FindSeeker, HasSwiped); bubble sort (SortByScore)                                                             |

## 7. Inputâ€“Processingâ€“Output (IPO) Design

| **Module**       | **Input**                                                                     | **Processing**                                                                               | **Output**                                             |
|------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Registration     | Phone, name, PIN, skill code, district code, minimum pay, work type           | Check duplicate phone; validate every number; store in next free index; increase counts[0] | Welcome message; seeker logged in                      |
| Login            | Phone, PIN (max 3 tries)                                                      | Linear search for phone; compare PIN; count attempts                                         | Welcome back message or lock-out message; seeker index |
| Post opportunity | Provider name, title, skill, district, type, pay, slots, minimum score        | Validate inputs; store in next index; increase counts[1]                                   | Confirmation that the opportunity is live              |
| Match scoring    | Seeker skill, district, min pay, type; opportunity skill, district, pay, type | Weighted rules (40/25/20/15), cap at 100                                                     | Score 0â€“100                                            |
| Swipe session    | Logged-in seeker; R / L / Q for each card                                     | Score all, bubble sort, filter, record swipes, provider decision                             | Ranked cards; 'IT'S A MATCH!' or 'Interest sent'       |
| View matches     | Logged-in seeker                                                              | Loop through matches, filter by seeker                                                       | List of matches with status                            |
| Rate job         | Match number, stars 1â€“5                                                       | Ownership and duplicate checks; update total, count, status, employed flag; compute average  | New average rating of the provider                     |
| Impact report    | All stored data                                                               | Count employed seekers, right swipes, completed jobs; compute match rate                     | Seven impact indicators                                |

## 8. Pseudocode

The full pseudocode for all 19 functions is in the repository file pseudocode/WokKonek_SL_pseudocode.txt. It was produced from the same design as the Flowgorithm program so that the two always agree. The most important functions are shown below. Conventions: arrays start at index 0, arrays are passed by reference, and & joins text.

### 8.1 ComputeMatchScore

```text
// Weighted scoring algorithm (0-100) comparing a seeker profile with an opportunity.
FUNCTION ComputeMatchScore(sSkill: Integer, sDistrict: Integer, sMinPay: Integer, sType: Integer, oSkill: Integer, oDistrict: Integer, oPay: Integer, oType: Integer) RETURNS Integer
    DECLARE score AS Integer
    SET score = 0
    // 1. Skill fit (40 points). Apprenticeships accept people without the skill (20 points)
    IF oSkill = sSkill THEN
        SET score = score + 40
    ELSE IF oType = 4 THEN
        SET score = score + 20
    END IF
    // 2. Location (25 points) - same district means no transport cost
    IF oDistrict = sDistrict THEN
        SET score = score + 25
    END IF
    // 3. Pay (20 points if it meets the minimum, 10 if within 75% of it)
    IF oPay >= sMinPay THEN
        SET score = score + 20
    ELSE IF oPay * 4 >= sMinPay * 3 THEN
        SET score = score + 10
    END IF
    // 4. Work type (15 points) - type 5 means the seeker is open to anything
    IF oType = sType or sType = 5 THEN
        SET score = score + 15
    END IF
    IF score > 100 THEN
        SET score = 100
    END IF
    RETURN score
END FUNCTION
```

### 8.2 SortByScore

```text
// Bubble sort that orders opportunity indexes from best to worst match.
FUNCTION SortByScore(scores[]: Integer, order[]: Integer, total: Integer)
    DECLARE i AS Integer
    DECLARE j AS Integer
    DECLARE temp AS Integer
    // Bubble sort on the index list: highest score first
    FOR i = 0 TO total - 2 DO
        FOR j = 0 TO total - 2 - i DO
            IF scores[order[j]] < scores[order[j + 1]] THEN
                SET temp = order[j]
                SET order[j] = order[j + 1]
                SET order[j + 1] = temp
            END IF
        END FOR
    END FOR
END FUNCTION
```

### 8.3 ProviderDecision

```text
// Provider-side swipe: accepts the seeker if a slot is free and the score meets the provider's minimum.
FUNCTION ProviderDecision(score: Integer, minScore: Integer, slots: Integer) RETURNS Boolean
    DECLARE accept AS Boolean
    // The provider's rule acts as their 'swipe right': enough score AND a free slot
    IF slots > 0 and score >= minScore THEN
        SET accept = true
    ELSE
        SET accept = false
    END IF
    RETURN accept
END FUNCTION
```

### 8.4 SwipeSession

```text
// Core feature: scores, ranks and shows opportunity cards; records swipes and creates mutual matches.
FUNCTION SwipeSession(seeker: Integer, skillName[]: String, districtName[]: String, typeName[]: String, skName[]: String, skPhone[]: String, skPin[]: Integer, skSkill[]: Integer, skDistrict[]: Integer, skMinPay[]: Integer, skType[]: Integer, skEmployed[]: Boolean, opProvider[]: String, opTitle[]: String, opSkill[]: Integer, opDistrict[]: Integer, opPay[]: Integer, opType[]: Integer, opMinScore[]: Integer, opSlots[]: Integer, opRatingTotal[]: Integer, opRatingCount[]: Integer, swSeeker[]: Integer, swOpp[]: Integer, swDir[]: String, maSeeker[]: Integer, maOpp[]: Integer, maStatus[]: Integer, counts[]: Integer)
    DECLARE scores[30] AS Integer
    DECLARE order[30] AS Integer
    DECLARE i AS Integer
    DECLARE o AS Integer
    DECLARE shown AS Integer
    DECLARE action AS String
    DECLARE stop AS Boolean
    // Step 1: score every opportunity for this seeker
    FOR i = 0 TO counts[1] - 1 DO
        SET scores[i] = ComputeMatchScore(skSkill[seeker], skDistrict[seeker], skMinPay[seeker], skType[seeker], opSkill[i], opDistrict[i], opPay[i], opType[i])
        SET order[i] = i
    END FOR
    // Step 2: rank the cards best-first
    CALL SortByScore(scores, order, counts[1])
    // Step 3: show one card at a time
    SET shown = 0
    SET stop = false
    SET i = 0
    WHILE i < counts[1] and stop = false DO
        SET o = order[i]
        IF scores[o] >= 40 and opSlots[o] > 0 and HasSwiped(swSeeker, swOpp, counts, seeker, o) = false THEN
            SET shown = shown + 1
            DISPLAY ""
            DISPLAY "[" & ToString(scores[o]) & "% match] " & opTitle[o]
            DISPLAY "   " & opProvider[o] & " | " & districtName[opDistrict[o] - 1]
            DISPLAY "   " & typeName[opType[o] - 1] & " | NLe " & ToString(opPay[o]) & " | " & ToString(opSlots[o]) & " place(s) left"
            DISPLAY "R = swipe right (interested), L = swipe left (skip), Q = quit"
            INPUT action
            WHILE action <> "R" and action <> "r" and action <> "L" and action <> "l" and action <> "Q" and action <> "q" DO
                DISPLAY "Please type R, L or Q: "
                INPUT action
            END WHILE
            IF action = "Q" or action = "q" THEN
                SET stop = true
            ELSE
                IF counts[2] < 200 THEN
                    SET swSeeker[counts[2]] = seeker
                    SET swOpp[counts[2]] = o
                    SET swDir[counts[2]] = action
                    SET counts[2] = counts[2] + 1
                END IF
                IF action = "R" or action = "r" THEN
                    IF ProviderDecision(scores[o], opMinScore[o], opSlots[o]) THEN
                        IF counts[3] < 50 THEN
                            SET maSeeker[counts[3]] = seeker
                            SET maOpp[counts[3]] = o
                            SET maStatus[counts[3]] = 0
                            SET counts[3] = counts[3] + 1
                            SET opSlots[o] = opSlots[o] - 1
                            DISPLAY "IT'S A MATCH! " & opProvider[o] & " wants to work with you. Contact details shared by SMS."
                        END IF
                    ELSE
                        DISPLAY "Interest sent. The provider is looking for a stronger match right now."
                    END IF
                END IF
            END IF
        END IF
        SET i = i + 1
    END WHILE
    IF shown = 0 THEN
        DISPLAY "No new opportunities match your profile right now. Check back soon!"
    ELSE
        DISPLAY "End of swipe session."
    END IF
END FUNCTION
```

### 8.5 Login

```text
// Finds the seeker by phone, allows up to 3 PIN attempts, returns the seeker index or -1.
FUNCTION Login(skPhone[]: String, skPin[]: Integer, counts[]: Integer, skName[]: String) RETURNS Integer
    DECLARE seeker AS Integer
    DECLARE phone AS String
    DECLARE idx AS Integer
    DECLARE attempts AS Integer
    DECLARE pin AS Integer
    DECLARE success AS Boolean
    SET seeker = -1
    DISPLAY "Enter your phone number: "
    INPUT phone
    SET idx = FindSeeker(skPhone, counts, phone)
    IF idx = -1 THEN
        DISPLAY "No account found for that number. Please register first."
    ELSE
        SET attempts = 0
        SET success = false
        // Maximum of 3 PIN attempts protects the account
        WHILE attempts < 3 and success = false DO
            DISPLAY "Enter your PIN: "
            INPUT pin
            SET attempts = attempts + 1
            IF pin = skPin[idx] THEN
                SET success = true
            ELSE
                DISPLAY "Wrong PIN. Attempts left: " & ToString(3 - attempts)
            END IF
        END WHILE
        IF success THEN
            SET seeker = idx
            DISPLAY "Login successful. Welcome back, " & skName[idx] & "!"
        ELSE
            DISPLAY "Too many wrong attempts. Account locked for this session."
        END IF
    END IF
    RETURN seeker
END FUNCTION
```

### 8.6 ReadIntInRange

```text
// Reusable input validation: keeps asking until the number is inside the allowed range.
FUNCTION ReadIntInRange(message: String, low: Integer, high: Integer) RETURNS Integer
    DECLARE value AS Integer
    DISPLAY message & " (" & ToString(low) & "-" & ToString(high) & "): "
    INPUT value
    WHILE value < low or value > high DO
        DISPLAY "Invalid entry. Please enter a number from " & ToString(low) & " to " & ToString(high) & ": "
        INPUT value
    END WHILE
    RETURN value
END FUNCTION
```

### 8.7 RateJob

```text
// Marks a match as completed, records a 1-5 star rating and updates the provider's average.
FUNCTION RateJob(seeker: Integer, skEmployed[]: Boolean, districtName[]: String, opProvider[]: String, opTitle[]: String, opSkill[]: Integer, opDistrict[]: Integer, opPay[]: Integer, opType[]: Integer, opMinScore[]: Integer, opSlots[]: Integer, opRatingTotal[]: Integer, opRatingCount[]: Integer, maSeeker[]: Integer, maOpp[]: Integer, maStatus[]: Integer, counts[]: Integer)
    DECLARE pick AS Integer
    DECLARE stars AS Integer
    DECLARE o AS Integer
    DECLARE average AS Real
    IF ViewMatches(seeker, districtName, opProvider, opTitle, opSkill, opDistrict, maSeeker, maOpp, maStatus, counts) > 0 THEN
        SET pick = ReadIntInRange("Enter the match number you completed", 1, counts[3]) - 1
        IF maSeeker[pick] <> seeker THEN
            DISPLAY "That match does not belong to you."
        ELSE IF maStatus[pick] = 1 THEN
            DISPLAY "You have already rated this job."
        ELSE
            SET o = maOpp[pick]
            SET stars = ReadIntInRange("Rate " & opProvider[o] & " from 1 to 5 stars", 1, 5)
            SET opRatingTotal[o] = opRatingTotal[o] + stars
            SET opRatingCount[o] = opRatingCount[o] + 1
            SET maStatus[pick] = 1
            SET skEmployed[seeker] = true
            SET average = ToReal(opRatingTotal[o]) / opRatingCount[o]
            DISPLAY "Thank you! " & opProvider[o] & " now has an average rating of " & ToFixed(average, 1) & " stars."
        END IF
    END IF
END FUNCTION
```

## 9. System Flowchart

Figure 1 shows the complete WokKonek SL system in one draw.io flowchart. Shapes: ellipse = start/end, parallelogram = input/output, rounded rectangle = process, diamond = decision, and a small circle = connector. **Connector A** returns to the main menu and **connector B** returns to the 'More cards?' check, so the loops stay readable without long return lines. The detailed logic of each function is in the pseudocode (Section 8) and the runnable Flowgorithm file flowcharts/WokKonek_SL.fprg (sample log-in: phone 076000001, PIN 1234). The editable draw.io file is flowcharts/WokKonek_SL_Flowchart.drawio.

<img width="608" height="692" alt="image" src="https://github.com/user-attachments/assets/5345d36d-5be8-414a-8c7b-0dda3c64368c" />


*Figure 1: WokKonek SL complete system flowchart*

## 10. Expected Outputs

### 10.1 Example user inputs

| **Step** | **User**                | **Input**                                              |
|----------|-------------------------|--------------------------------------------------------|
| 1        | Aminata (sample seeker) | Menu 2 â†’ phone 076000001 â†’ PIN 1111 (wrong) â†’ PIN 1234 |
| 2        | Aminata                 | Menu 4 â†’ R, x (invalid), L, R, Q                       |
| 3        | Aminata                 | Menu 6 â†’ match 1 â†’ 4 stars                             |
| 4        | Anyone                  | Menu 7 (impact report), then 0 (exit)                  |

### 10.2 System processing

Aminata's profile is: skill 5 (IT and computer support), district 16 (Western Area Urban), minimum pay NLe 2,000, open to any work type. The matching engine calculates:

| **Opportunity**                         | **Skill**           | **District** | **Pay**   | **Type** | **Score** | **Shown?** |
|-----------------------------------------|---------------------|--------------|-----------|----------|-----------|------------|
| Computer repair assistant â€“ Bo Tech Hub | 40                  | 0            | 20        | 15       | 75        | Yes (1st)  |
| Solar panel installer â€“ Salone Power    | 0                   | 25           | 20        | 15       | 60        | Yes        |
| Tailoring apprentice â€“ Mama Fatu        | 20 (apprenticeship) | 25           | 0         | 15       | 60        | Yes        |
| Delivery rider â€“ Kekeh Rides            | 0                   | 25           | 20        | 15       | 60        | Yes        |
| Weekend catering helper â€“ Lumley Events | 0                   | 25           | 0         | 15       | 40        | Yes        |
| Maths tutor â€“ Kenema Learn              | 0                   | 0            | 10 (â‰¥75%) | 15       | 25        | No (< 40) |

Bubble sort puts Bo Tech Hub first. Right swipe on Bo Tech Hub: 75 â‰¥ provider minimum 60 and 1 slot free â†’ match. Right swipe on the tailoring apprenticeship: 60 â‰¥ 40 â†’ match. Rating 4 stars: Bo Tech Hub total = 4, count = 1, average = 4.0.

### 10.3 Expected results (program output)

```text
[Main menu] Choose an option (0-7):
> 2
Enter your phone number: 
> 076000001
Enter your PIN: 
> 1111
Wrong PIN. Attempts left: 2
Enter your PIN: 
> 1234
Login successful. Welcome back, Aminata Kamara!
[Main menu] Choose an option (0-7):
> 4
[75% match] Computer repair assistant
   Bo Tech Hub | Bo
   Full-time job | NLe 3000 | 1 place(s) left
R = swipe right (interested), L = swipe left (skip), Q = quit
> R
IT'S A MATCH! Bo Tech Hub wants to work with you. Contact details shared by SMS.
[60% match] Solar panel installer
   Salone Power Solutions | Western Area Urban
   Full-time job | NLe 3500 | 2 place(s) left
R = swipe right (interested), L = swipe left (skip), Q = quit
> x
Please type R, L or Q: 
> L
[60% match] Tailoring apprentice
   Mama Fatu Tailoring | Western Area Urban
   Apprenticeship or training | NLe 800 | 3 place(s) left
R = swipe right (interested), L = swipe left (skip), Q = quit
> R
IT'S A MATCH! Mama Fatu Tailoring wants to work with you. Contact details shared by SMS.
[60% match] Delivery rider
   Kekeh Rides | Western Area Urban
   Part-time job | NLe 2500 | 4 place(s) left
R = swipe right (interested), L = swipe left (skip), Q = quit
> Q
End of swipe session.
[Main menu] Choose an option (0-7):
> 6
--- My matches ---
Match #1: Computer repair assistant with Bo Tech Hub (Bo) - Active
Match #2: Tailoring apprentice with Mama Fatu Tailoring (Western Area Urban) - Active
Enter the match number you completed (1-2): 
> 1
Rate Bo Tech Hub from 1 to 5 stars (1-5): 
> 4
Thank you! Bo Tech Hub now has an average rating of 4.0 stars.
[Main menu] Choose an option (0-7):
> 7
====== Community Impact Report ======
Registered job seekers:   2
Opportunities posted:     6
Total swipes:             3
Mutual matches:           2
Jobs completed:           1
Seekers who found work:   1
Match success rate:       100.0%
[Main menu] Choose an option (0-7):
> 0
Thank you for using WokKonek SL. Wok de, we go konek!
```

Lines starting with `>` show what the user typed. The main menu is shortened to one line for space.

## 11. Testing and Validation (Desk Check)

Each path of the design was traced with test data (a desk check), and the same inputs were run through the logic to confirm the results. All tests passed.

| **#** | **Test**               | **Input**                               | **Expected result**                     | **Result** |
|--------|------------------------|-----------------------------------------|-----------------------------------------|------------|
| T1     | Menu without login     | Menu 4 before log-in                    | 'Please register or log in first.'      | Pass       |
| T2     | Invalid menu choice    | 9                                       | Error, asks again for 0â€“7               | Pass       |
| T3     | Wrong PIN then correct | 1111, 1234                              | 'Attempts left: 2', then welcome        | Pass       |
| T4     | Lock-out               | Three wrong PINs                        | 'Account locked for this session.'      | Pass       |
| T5     | Duplicate registration | Phone 076000001                         | 'Already registered. Please log in.'    | Pass       |
| T6     | Range validation       | PIN 99; skill 11                        | Asks again until 1000â€“9999 and 1â€“10     | Pass       |
| T7     | Ranking                | Aminata swipes                          | 75% card first, then 60%, 60%, 60%, 40% | Pass       |
| T8     | Low-score card hidden  | Tutor job (25%)                         | Not shown                               | Pass       |
| T9     | Invalid swipe key      | x                                       | 'Please type R, L or Q'                 | Pass       |
| T10    | Mutual match           | R on 75% card (min 60)                  | 'IT'S A MATCH!', slots 1 â†’ 0            | Pass       |
| T11    | Provider rejects       | Ibrahim R on 45% card (min 60)          | 'Interest sentâ€¦'                        | Pass       |
| T12    | No repeat cards        | Second swipe session                    | Already-swiped cards not shown          | Pass       |
| T13    | Rating                 | Match 1, 4 stars                        | Average 4.0 stars, status Completed     | Pass       |
| T14    | Double rating          | Match 1 again                           | 'You have already rated this job.'      | Pass       |
| T15    | Provider improvises    | New plumbing gig, Musa (plumber) swipes | 80% match shown first, match created    | Pass       |
| T16    | Impact report          | Menu 7                                  | Counts and match success rate shown     | Pass       |

## 12. Open Source, Digital Public Goods and SDG Integration

### 12.1 Why the solution should be open source

- **Public problem, public solution**: unemployment affects the whole country. An open design can be reused by the Ministry of Youth Affairs, the National Youth Commission, NGOs and local start-ups without licence fees.

- **Trust and transparency**: anyone can read exactly how the match score is calculated, so job seekers and employers can see that the ranking is fair and not influenced by payments or connections.

- **Local adaptation**: other countries in the Mano River region (Liberia, Guinea) can adapt the skill lists, districts and language.

- **Lower cost and faster improvement**: universities and developers can improve the design instead of each building a closed version from scratch.

**Licence**: the repository is published under the **MIT Licence** (code and designs), with documentation under **CC BY 4.0**. Both are approved open licences recognised by the Digital Public Goods Alliance.

### 12.2 Community contribution opportunities

- Translate prompts into Krio, Mende, Temne and Limba.

- Improve the scoring weights using real data from pilots.

- Add new skill categories (agriculture, fishing, mining support, solar).

- Design a USSD / SMS version for basic phones.

- Write test cases, report issues and review pull requests on GitHub (good-first-issue labels).

- Partner with vocational institutes to list apprenticeship opportunities.

### 12.3 Alignment with the DPG Standard

| **DPG indicator**                 | **How WokKonek SL meets it**                                                                                                                                                |
|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. Relevance to the SDGs         | Directly targets SDG 8 (decent work), with SDG 1, 4, 5 and 10 co-benefits (12.4)                                                                                            |
| 2. Open licensing                | MIT (designs/code) and CC BY 4.0 (documentation)                                                                                                                            |
| 3. Clear ownership               | Owned by the project group; copyright and authors listed in README and LICENSE                                                                                              |
| 4. Platform independence         | Pure logic with no proprietary dependencies; can be built in any language                                                                                                   |
| 5. Documentation                 | README, report, pseudocode, flowcharts and test plan in the repository                                                                                                      |
| 6. Mechanism for extracting data | Impact report gives non-personal statistics; future version exports them as CSV                                                                                             |
| 7. Privacy and applicable laws   | PIN protection, contact details shared only after a mutual match, minimal personal data; designed to respect Sierra Leone law such as the Cyber Security and Crime Act 2021 |
| 8. Standards and best practices  | Modular design, input validation, version control with Git, open review                                                                                                     |
| 9. Do no harm by design          | Providers can only see seekers after mutual consent; ratings help flag employers who do not pay; no data is sold                                                            |

### 12.4 SDG contribution

| **SDG**                                 | **Target**                                                                                    | **Contribution**                                                                      |
|-----------------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| SDG 8 â€“ Decent Work and Economic Growth | 8.5 full and productive employment; 8.6 reduce youth not in employment, education or training | Main goal: more and better matches between youth and work                             |
| SDG 1 â€“ No Poverty                      | 1.2 reduce poverty                                                                            | Steady income for households                                                          |
| SDG 4 â€“ Quality Education               | 4.4 increase youth with relevant skills                                                       | Apprenticeship opportunities score even when the seeker lacks the skill               |
| SDG 5 â€“ Gender Equality                 | 5.5 women's economic participation                                                            | Matching is based on skills, not connections; future reports can track gender balance |
| SDG 10 â€“ Reduced Inequalities           | 10.2 economic inclusion of all                                                                | Covers all 16 districts, not only Freetown                                            |

### 12.5 Public benefit and expected impact

- Shorter job searches and lower transport costs for job seekers.

- Small businesses find workers and apprentices quickly, which helps them grow.

- Ratings create a record of trust for both workers and employers.

- Government and partners get evidence (matches, completed jobs, success rate) to plan youth employment programmes.

- Example target for a pilot: 500 registered seekers and 100 providers in Western Area Urban, with 150 completed jobs in six months.

### 12.6 Long-term sustainability

- **Open community**: maintenance shared by contributors and university clubs, so the project does not depend on one team.

- **Partnerships**: the Ministry of Youth Affairs, National Youth Commission, vocational institutes and NGOs can host or fund the platform.

- **Fair revenue options**: free for job seekers always; optional low-cost 'featured posts' for large companies, or sponsorship by development partners.

- **Low running cost**: SMS/USSD and lightweight hosting keep costs low.

- **Clear roadmap**: USSD channel, mobile money stipends for apprentices, ID verification, Krio voice prompts.

## 13. GitHub Repository and Version Control

Repository name: **PROG101_FinalProject_[Class]_[GroupName]**. Structure:

```text
PROG101_FinalProject_[Class]_[GroupName]/
â”œâ”€â”€ README.md                 â† this file (project overview + full report)
â”œâ”€â”€ LICENSE
â”œâ”€â”€ CONTRIBUTING.md
â”œâ”€â”€ report/
â”‚   â”œâ”€â”€ WokKonek_SL_Final_Report.pdf
â”‚   â””â”€â”€ WokKonek_SL_Final_Report.docx
â”œâ”€â”€ flowcharts/
â”‚   â”œâ”€â”€ WokKonek_SL_Flowchart.png
â”‚   â”œâ”€â”€ WokKonek_SL_Flowchart.drawio
â”‚   â””â”€â”€ WokKonek_SL.fprg
â”œâ”€â”€ pseudocode/
â”‚   â””â”€â”€ WokKonek_SL_pseudocode.txt
â”œâ”€â”€ presentation/
â”‚   â””â”€â”€ WokKonek_SL_Presentation.pptx
â””â”€â”€ docs/
    â”œâ”€â”€ test-plan.md
    â””â”€â”€ meeting-minutes/
```

**Version control practice**: every member works on a branch (for example feature/scoring-algorithm), commits small changes with clear messages (for example 'Add swipe loop to system flowchart'), and opens a pull request that another member reviews before merging into main. Commits are made regularly from Week 4 to Week 11 so the history shows each member's contribution.

## 14. Project Management

| **Week** | **Activity**                                       | **Output**                                   |
|----------|----------------------------------------------------|----------------------------------------------|
| 4        | Brief released; group formed; topic chosen         | Meeting 1 minutes; GitHub repository created |
| 5        | Problem research and stakeholder analysis          | Problem statement                            |
| 6        | Requirements and computational thinking            | Requirements tables                          |
| 7        | Algorithm design and pseudocode                    | Pseudocode v1                                |
| 8        | System flowchart (draw.io) and Flowgorithm program | Flowchart v1, WokKonek_SL.fprg v1            |
| 9        | Testing (desk checks) and fixes                    | Test plan                                    |
| 10       | Open source, DPG, SDG sections; report             | Report draft; presentation                   |
| 11       | Final review and submission                        | Final PDF, presentation, tagged release      |

Meeting minutes for every meeting are stored in docs/meeting-minutes and record the date, attendees, decisions and action items.

## 15. Limitations and Future Work

- Data is kept in memory only; a real system needs a database and a server.

- Fixed array sizes (20 seekers, 30 opportunities) are for the design demo and would be dynamic in a real implementation.

- Seekers have one main skill; a future version will support several skills and certificates.

- Provider consent is rule-based; a future version will also let providers swipe on candidate cards themselves.

- Future features: USSD and SMS access, Krio voice prompts, mobile-money stipends for apprentices, verified IDs, and location by chiefdom as well as district.

## 16. Conclusion

WokKonek SL shows how programming logic can be used to address one of Sierra Leone's most important problems. By breaking unemployment down into finding people, finding work, scoring the fit, ranking, and getting consent from both sides, we designed a complete system of 19 functions that uses decisions, three kinds of loops, arrays, searching, sorting and reusable functions. Allowing service providers to improvise with gigs and apprenticeships means the system creates new routes into work and not just a list of vacancies. Published as open source and aligned with the DPG Standard and SDG 8, the design is ready for the community to build, test and improve.

## References

Digital Public Goods Alliance (2024) Digital Public Goods Standard. Available at: https://digitalpublicgoods.net/standard/

Federal Reserve Bank of St. Louis (2026) Youth Unemployment Rate for Sierra Leone (SLUEM1524ZSSLE), World Bank data. Available at: https://fred.stlouisfed.org/series/SLUEM1524ZSSLE

TheGlobalEconomy.com (2026) Sierra Leone: Informal employment. Available at: https://www.theglobaleconomy.com/Sierra-Leone/informal_employment/

Trading Economics (2026) Sierra Leone Unemployment Rate. Available at: https://tradingeconomics.com/sierra-leone/unemployment-rate

UNDP (2025) Baseline Study of Informal Economy in the ACP Regions: The Case of Sierra Leone. Available at: https://www.undp.org

United Nations (2015) Transforming our world: the 2030 Agenda for Sustainable Development (SDG 8). Available at: https://sdgs.un.org/goals/goal8

Flowgorithm (2026) Flowgorithm documentation. Available at: http://www.flowgorithm.org/documentation/

---

*Wok de, we go konek!* Â· Â© 2026 [Group Name] Â· MIT Licence
