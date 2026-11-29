# Test reports

Results of the JUnit tests of Step 3, filled in by **Pair 2** (Adam, Javier) from `mvn verify` on the `hotfix` branch. The test cases come from the PDF of Pair 1 (`ISO2-2026-Grupo3A102-Testing-P3.pdf`). How to get them: README, section [For Pair 2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3#for-pair-2--junit-tests-step-3).

*Why this page:* the statement asks for the testing report results in the wiki of each project, and the professor reviews them here. With the tables ready, Pair 2 only fills in the numbers.

**Date:** 29/11/2026 · **Branch and commit:** `hotfix` at `a90b62d` · **Pull requests:** [#23](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/23) · [#26](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/26)

## Surefire (target/surefire-reports)

| Test class | Tests | Failures | Errors | Skipped |
|---|---|---|---|---|
| GreenhouseConditionsTest | 188 | 0 | 0 | 0 |
| IrrigationConsoleTest | 12 | 0 | 0 | 0 |
| **Total** | **200** | **0** | **0** | **0** |

## JaCoCo (target/site/jacoco/index.html)

| Class | Lines covered | Branches covered |
|---|---|---|
| IrrigationConsole | 56/58 (96.55 %) | 19/19 (100 %) |
| GreenhouseConditions | 28/28 (100 %) | 36/36 (100 %) |
| InvalidReadingException | 2/2 (100 %) | 0/0 (N/A) |
| Recommendation | 12/12 (100 %) | 0/0 (N/A) |
| **Total** (minimum 80 % of lines) | **98/100 (98 %)** | **55/55 (100 %)** |

See target/site/jacoco/index.html after `mvn verify`

## Tests by section of the PDF

| Section of the PDF | Test class and methods | Number of tests |
|---|---|---|
| Annex A.1. Test case matrix | `GreenhouseConditionsTest`, TC-01 to TC-43 | 43 |
| 9. MC/DC | `GreenhouseConditionsTest`, MCDC-01A to MCDC-11B | 22 |
| 6. Each use | `GreenhouseConditionsTest`, EU-01 to EU-14 | 14 |
| 6.1. Invalid cases | `GreenhouseConditionsTest`, INV-01 to INV-08 | 8 |
| 7. Pairwise | `GreenhouseConditionsTest`, PW-01 to PW-84 | 84 |
| 4.4. Error guessing | `GreenhouseConditionsTest`, EG-01 to EG-05 and EG-08 to EG-12 (10). `IrrigationConsoleTest`, EG-06 and EG-07 (2). | 12 |
| 4.3. Boundary values | `GreenhouseConditionsTest`, BV-01 to BV-07 | 7 |
| Pair 2 console cases | `IrrigationConsoleTest`, CON-01 to CON-10 | 10 |

## Comments

All 200 tests passed. The tests found no bugs, and Pair 2 kept the expected values as designed.

Pair 2 added each-use (EU), invalid (INV) and pairwise (PW) tests after Pair 1 completed the test design in [#25](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/25).

Pair 2 added console cases because the original test design had almost no console cases and line coverage was still at 75 %. The two uncovered lines in `IrrigationConsole.main()` start the program using `System.in`.

[Step 3 plan on the hotfix branch](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/hotfix/doc/testing/step3-plan.md)
