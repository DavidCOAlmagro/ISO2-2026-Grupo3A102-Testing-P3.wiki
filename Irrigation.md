# Irrigation

Summary of Problem 3 (ET.02.04 of the T2 statement) and of what this repository has to deliver.

## What T2 is about

T2 is the second theoretical exercise and the second part of the lab project. Its goal is **testing**: reasoning about test cases (the PDF of Step 2) and implementing them in JUnit with Surefire and JaCoCo (Step 3). The program of Step 1 "does not have its own assessment", but the next two steps are built on it, so it has to be simple and easy to test.

So in this repository we do **not** repeat the process of the main project (use cases, analysis and design in UML). The design decisions are justified in one place: the table Q1–Q8 of the [README](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3#decisions-on-the-statement), with one reason for each answer.

## The problem

An agricultural automation company wants an application that recommends how to irrigate a greenhouse.

**Inputs**

| Input | Meaning |
|---|---|
| Soil moisture | Percentage, from 0 to 100 |
| Temperature | Degrees Celsius |
| Rain forecast | Yes or no: rain is forecast in the next 24 hours |
| Time of day | Hours and minutes |

**Rules of the statement**

| Condition | Recommendation |
|---|---|
| Moisture below 20 %, temperature above 25 °C and no rain forecast | Heavy Watering |
| Moisture between 20 % and 40 %, temperature above 25 °C and no rain forecast | Light Watering |
| Moisture below 40 % and rain forecast | Do Not Water |
| Moisture above 60 % and temperature below 5 °C | Emergency Drainage |
| Peak solar radiation hours (12:00 to 16:00): standard watering is postponed, unless moisture is below 10 % | Critical Watering |

The statement does not say which rule wins when several apply, or what to answer when none applies. Our answers are in the README (Q1–Q8): for example, the priority order (Q3) and the outputs "Postpone Watering" and "No Action" (Q7).

**What the statement asks for the code**

- Command-line interface, in its own classes, not coupled to the domain logic.
- Validations in the constructor and exceptions where the data are not valid.
- Maven project with the name of the repository; code on `develop`.

## Steps of this repository

| Step | Subgroup | Result | Issue |
|---|---|---|---|
| Step 1 – Program | Pair 3 (Denis, Rodrigo, David) | Code on `develop` | [#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162) |
| Step 2 – Test design | Pair 1 (Marcos, Ignacio) | PDF `ISO2-2026-Grupo3A102-Testing-P3.pdf` with the 10 sections of TW.02.01 | [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163) |
| Step 3 – JUnit tests | Pair 2 (Adam, Javier) | Tests on a `hotfix` branch from `develop`, coverage of at least 80 %, Surefire and JaCoCo reports in this wiki | [#164](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/164) |

See [[Planning]] for the tasks and dates, and [[Traceability]] for what has been done.
