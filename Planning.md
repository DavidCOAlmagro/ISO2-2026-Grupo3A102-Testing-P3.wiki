# Planning

## Step 1 tasks (Pair 3)

| # | Task | What it includes | Owner | Branch |
|---|---|---|---|---|
| T1 | Maven skeleton and README | `pom.xml` of `ISO2-2026-Grupo3A102-Testing-P3` with JUnit, Surefire and JaCoCo; `.gitignore`; empty packages for the domain and the console; README with how to run it and the answers to the questions below | David | `feature/maven-skeleton` |
| T2 | Domain and rules | Class with the input data and its validations (exceptions); method that returns the recommendation following the rules of ET.02.04 and the answers to the questions below | Rodrigo | `feature/domain-rules` |
| T3 | Console and CI | Command-line interface that reads the data and shows the recommendation, not coupled to the domain logic; GitHub Actions workflow that runs `mvn verify` on every pull request, like `maven.yml` of the main repository | Denis | `feature/console-ci` |

T1 goes first, because T2 and T3 start from the skeleton on `develop`. The repository owner cannot approve his own pull requests, so each pull request is approved by another member of the trio.

## Questions to agree in the trio

The statement does not answer these questions. The answers go in the README before the code is merged into `develop`.

| # | Question | Answer |
|---|---|---|
| Q1 | Which values are valid for moisture, temperature and time, and what happens with invalid ones? | *open* |
| Q2 | Are 12:00 and 16:00 inside the peak solar radiation hours? | *open* |
| Q3 | When several rules apply at the same time, which one wins? (for example, Emergency Drainage during peak hours) | *open* |
| Q4 | During peak hours, with moisture below 10 % and rain forecast: Critical Watering or Do Not Water? | *open* |
| Q5 | Does Critical Watering apply outside peak hours? | *open* |
| Q6 | Does "between 20 % and 40 %" include 20 and 40? | *open* |
| Q7 | What does the program say when a watering is postponed during peak hours, and when no rule applies? The statement names neither output. | *open* |
| Q8 | Is "imminent rain" (Do Not Water rule) the same as "rain forecast within the next 24 hours" (watering rules)? | *open* |

## Proposed dates (to reach 15/12/2026)

| Step | Who | Date |
|---|---|---|
| Questions Q1–Q8 agreed; T1 (skeleton) merged into `develop` | Pair 3 | Tue 24/11 |
| Step 1: code merged into `develop` | Pair 3 | Fri 27/11 |
| Step 2: test design PDF | Pair 1 | Fri 04/12 |
| Step 3: JUnit tests, coverage ≥ 80 %, reports in the wiki | Pair 2 | Thu 10/12 |
| Review and fixes | Everybody | Sat 12/12 |
| ZIP uploaded to the Virtual Campus (#166) | Coordinator | Sun 13/12 |

## How we work

- `main` and `develop` are protected: they only change through pull requests approved by someone other than the author (D-001 of the main repository).
- Step 1: each task on a `feature/short-description` branch created from `develop`, with a pull request to `develop`.
- Step 3: Pair 2 works on a `hotfix` branch created from `develop` (required by the statement) and opens a pull request to `develop`.
- Each pull request says which issue of the main repository it belongs to.
