# BCSE301P – Software Engineering Lab

**Faculty:** Prof Anil Kumar K, SCOPE, VIT Vellore  
**Student Name:** Dhairya Sawant  
**Registration Number:** 24BCE2319  
**Experiment 1:** Analysis and Identification of Suitable Process Models  
**Project:** Placement Drive Management  
**Date:** 16 December 2026

---

## 1. Project Title

**Placement Drive Management System**

## 2. Project Description

The Placement Drive Management System is a web-based platform intended to organise campus recruitment activities by connecting students, company HR representatives and the placement officer. It provides a central place to publish placement drives, maintain student profiles and academic details, apply eligibility rules, register eligible students, publish interview schedules and track progress through multiple recruitment rounds. Company HR representatives can review eligible applicants and update round outcomes, while the placement officer can coordinate drives, verify eligibility criteria and monitor the overall recruitment process. An external notification service sends application confirmations, interview schedule updates, reminders and selection-status notifications. The system aims to reduce manual coordination, improve transparency and prevent students who do not satisfy a drive's criteria from being incorrectly shortlisted.

### Actors and Responsibilities

| Actor | What they do in the Placement Drive Management System |
|---|---|
| Student | Creates and updates a profile, enters academic details, views available drives, checks eligibility, applies for drives, views interview schedules and tracks round-wise results. |
| Company HR | Creates or provides drive requirements, reviews eligible applicants, manages interview-round details, records interview outcomes and shares final selection information. |
| Placement Officer | Verifies company and drive information, configures or approves eligibility criteria, coordinates schedules, monitors applications and oversees the placement process. |
| External Notification Service | Sends application acknowledgements, eligibility or status updates, interview invitations, schedule-change alerts and reminders through email/SMS. |

## 3. Project Characteristics

Ratings use a scale of 1 (low) to 5 (high).

- **Requirement clarity (3/5):** The main workflow of publishing drives and accepting applications is clear, but detailed eligibility combinations, backlogs, branch-specific rules and exceptions need confirmation.
- **Expected requirement change (4/5):** Company-specific criteria, recruitment policies, application deadlines and interview-round structures may change during the semester as users review the system.
- **Technical risk (4/5):** Eligibility evaluation must correctly handle multiple conditions, and the system must keep application status and interview-round results consistent when several users update them.
- **Need for early delivery (4/5):** An early working version of drive publication, eligibility checking and student applications would allow the team to validate the central workflow before implementing advanced round management.
- **Availability of users for feedback (4/5):** Students can review the application flow, while peers or faculty can provide feedback from the perspective of company HR and placement staff.
- **Need for formal documentation or compliance (4/5):** Eligibility decisions, application status and selection outcomes should be documented clearly so that the process is understandable and traceable.

## 4. Models Considered

- **Waterfall:** Development phases such as requirements, design, implementation and testing are completed sequentially. It is suitable when requirements are stable, but changes to placement rules can be costly.
- **V-Model:** A sequential model that pairs development phases with corresponding testing levels. It supports traceability, but frequent requirement changes can make it rigid.
- **Incremental:** The system is delivered in planned feature increments. Core features such as drive publication and applications can be delivered before interview tracking and reporting.
- **Spiral:** Development proceeds through repeated cycles of planning, risk analysis, engineering and evaluation. It is useful for high-risk projects but can be heavy for a small student team.
- **Scrum (Agile):** Work is organised into fixed-length sprints with a prioritised product backlog, regular reviews and retrospectives. It supports evolving requirements and frequent feedback.

## 5. Weighted Decision Matrix and Calculation

The criteria weights total 100. Each model receives a score from 1 (poor fit) to 5 (strong fit) for each criterion. The weighted score is:

**Weighted score = Σ (criterion weight × model score) ÷ 100**

| Criterion | Weight | Waterfall | V-Model | Incremental | Spiral | Scrum |
|---|---:|---:|---:|---:|---:|---:|
| Handles changing requirements | 20 | 1 | 1 | 3 | 4 | 5 |
| Early working release | 15 | 1 | 1 | 4 | 2 | 5 |
| Frequent user feedback | 15 | 1 | 1 | 3 | 3 | 5 |
| Risk control (eligibility and application status) | 20 | 2 | 3 | 3 | 5 | 4 |
| Documentation and traceability | 20 | 5 | 5 | 3 | 4 | 3 |
| Fits a small student team | 10 | 4 | 3 | 4 | 2 | 4 |
| **Weighted score (out of 5)** | **100** | **2.30** | **2.40** | **3.25** | **3.55** | **4.30** |

### Calculation breakdown

- **Waterfall:** (20×1 + 15×1 + 15×1 + 20×2 + 20×5 + 10×4) ÷ 100 = 230 ÷ 100 = **2.30**
- **V-Model:** (20×1 + 15×1 + 15×1 + 20×3 + 20×5 + 10×3) ÷ 100 = 240 ÷ 100 = **2.40**
- **Incremental:** (20×3 + 15×4 + 15×3 + 20×3 + 20×3 + 10×4) ÷ 100 = 325 ÷ 100 = **3.25**
- **Spiral:** (20×4 + 15×2 + 15×3 + 20×5 + 20×4 + 10×2) ÷ 100 = 355 ÷ 100 = **3.55**
- **Scrum:** (20×5 + 15×5 + 15×5 + 20×4 + 20×3 + 10×4) ÷ 100 = 430 ÷ 100 = **4.30**

The scores are reasoned estimates for this project and should be reviewed by the project team before submission. The spreadsheet supplied with this report contains the same matrix and formula-based weighted totals.

## 6. Selected Model and Justification

**Selected model: Scrum (Agile), with explicit documentation and review checkpoints.** Scrum has the highest weighted score in the decision matrix at **4.30/5**.

1. **Supports changing placement requirements:** Eligibility rules can differ by company, course, branch, academic score or backlog status. Scrum allows these rules to be clarified and refined through backlog updates and sprint reviews.
2. **Enables early validation of the main workflow:** The team can first demonstrate drive publication, eligibility checking and student applications, then add interview-round scheduling and result tracking in later increments.
3. **Encourages feedback from different users:** Students, placement staff and people acting as company HR can review each increment and identify missing requirements before the system becomes too large.
4. **Can be tailored to retain documentation:** The team can make reviewed requirements, updated diagrams, test evidence and clear Git commits mandatory parts of its Definition of Done.

## 7. Tailoring

- **Iteration length:** Use two-week sprints where the semester schedule permits. For a lab with a shorter interval, plan a small deliverable for that lab and review it before the next experiment.
- **Ceremonies:** Sprint Planning to select backlog items; brief regular team check-ins; Sprint Review to demonstrate and verify completed work; Sprint Retrospective to identify improvements.
- **Artefacts:** Product backlog, sprint backlog, increment/review notes, requirements and eligibility-rule records, UML diagrams, test cases and repository history.
- **Tools:** Git and GitHub for version control; GitHub Projects for the task board; LibreOffice Writer or MS Word for the report; LibreOffice Calc or Excel for the decision matrix; draw.io and Modelio for diagrams in later experiments.
- **Board columns:** Backlog, Sprint, In progress, Review and Done. Each card should have an owner and a clear completion condition.
- **Definition of Done:** A task is complete only when its output is checked, relevant documentation is updated, evidence is saved where applicable, and the changes are committed to the repository.

## 8. Risks of the Chosen Model and Mitigation

1. **Risk – Weak documentation or traceability:** Fast sprint work may leave eligibility decisions or changes poorly documented.  
   **Mitigation:** Make updated requirements, diagrams, test evidence and review notes part of the Definition of Done. Ask a teammate to review important changes before merging.

2. **Risk – Scope creep:** New company-specific features may be added continuously and make a sprint unmanageable.  
   **Mitigation:** Keep new ideas in the product backlog. The team should select and agree the sprint backlog during planning rather than adding unplanned work during the sprint.

3. **Risk – Incorrect eligibility decisions:** A mistake in eligibility rules could show an unsuitable student as eligible or hide a suitable drive.  
   **Mitigation:** Write test cases for boundary values and combinations of criteria (such as branch, CGPA and backlogs), review rules with the placement-officer role, and test changes before marking them complete.

4. **Risk – Conflicting updates to interview rounds or results:** Multiple users may update schedules or outcomes, causing inconsistent information.  
   **Mitigation:** Define who is authorised to update each field, maintain a clear status flow, and test simultaneous or repeated updates.

---

## AI-use declaration

AI assistance was used to explain the experiment instructions, help organise a project-specific report structure and review the weighted-score arithmetic. The project-specific assumptions, actor responsibilities, ratings and model scores must be checked and approved by the student/team. The student should edit the report to reflect the actual work performed and must be able to explain every section during the individual viva.
