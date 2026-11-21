# Planning

## What we do, and what we do not

- Step 1 "does not have its own assessment": what is graded is the test design (PDF) and its JUnit implementation. So there are **no use cases, analysis or UML design** for this program, only clean code that is easy to test.
- Design decisions are light but justified: the table Q1–Q8 of the [README](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3#decisions-on-the-statement), with one reason for each answer. Pair 1 designs the tests from it. A new decision is added as Q9, Q10…
- Optional: a small class diagram in the README, if it helps Pair 1 with the pseudocode and the test units.

## Plan to follow

1. **Now:** Denis and Rodrigo accept the invitation; pull request [#1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/1) (Maven skeleton, with the coverage check as a warning until Step 3) is approved and merged.
2. **Trio meeting:** review the answers Q1–Q8 of the README and agree who does T1, T2 and T3.
3. **Program Irrigation** on `feature` branches with pull requests, reviewed by another member of the trio. Simple code that is easy to test: domain separated from the console, validations in the constructor and exceptions.
4. **Deliver Step 1:** code on `develop`, tell Pair 1 that they can start the test design, and close [igrt08-uclm/2026-ISO2-3A1.02#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162).
5. **Meanwhile**, when Adam and Javier have Scholarships, Pair 3 starts its test design ([#160](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/160), the PDF).
6. **Then**, the JUnit tests of Parking ([#158](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/158)), when Pair 1 has the program and Pair 2 the test design.

## Step 1 tasks (Pair 3)

| # | Task | What it includes | Owner | Issue |
|---|---|---|---|---|
| T1 | Maven skeleton | `pom.xml` with JUnit, Surefire and JaCoCo; `.gitignore`; empty packages; README with how to build and the answers Q1–Q8 | *to agree* | [#2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/2) |
| T2 | Domain and irrigation rules | Input data validated in the constructor, exceptions, and the method that returns the recommendation | *to agree* | [#3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/3) |
| T3 | Console interface | Command-line interface not coupled to the domain, and a CI workflow with `mvn verify` | *to agree* | [#4](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/4) |

T1 goes first, because T2 and T3 start from the skeleton on `develop`. The repository owner cannot approve his own pull requests, so each pull request is approved by another member of the trio.

## Proposed dates (to reach 15/12/2026)

| Step | Who | Date |
|---|---|---|
| T1 merged into `develop`; Q1–Q8 reviewed; owners agreed | Pair 3 | Tue 24/11 |
| Step 1: code merged into `develop` | Pair 3 | Fri 27/11 |
| Step 2: test design PDF | Pair 1 | Fri 04/12 |
| Step 3: JUnit tests, coverage ≥ 80 %, reports in the wiki | Pair 2 | Thu 10/12 |
| Review and fixes | Everybody | Sat 12/12 |
| ZIP uploaded to the Virtual Campus ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)) | Coordinator | Sun 13/12 |

## How we work

- `main` and `develop` are protected: they only change through pull requests approved by someone other than the author (D-001 of the main repository).
- Step 1: each task on a `feature/short-description` branch created from `develop`, with a pull request to `develop` that closes its issue.
- Step 3: Pair 2 works on a `hotfix` branch created from `develop` (required by the statement), sets `haltOnFailure` to `true` in `pom.xml`, and opens a pull request to `develop`.
- Each pull request says which issue it closes.
