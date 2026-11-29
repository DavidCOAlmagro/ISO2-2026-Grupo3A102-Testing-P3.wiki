# Traceability

What has been done in Problem 3 (Irrigation), with its date and where to find it. Newest at the bottom.

| Date | What | Who | Link |
|---|---|---|---|
| 19/11/2026 | T2 issues created in the main repository: one per problem and step, plus the repositories and the ZIP | David | [#155](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/155) to [#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166) |
| 21/11/2026 | Repository created: public, README and branches `main` and `develop` | David | [Repository](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3) |
| 21/11/2026 | Team and lab instructor invited as collaborators | David | — |
| 21/11/2026 | `main` and `develop` protected as in the main repository (D-001): pull request with one approval, no deletion or force push, empty bypass list | David | — |
| 21/11/2026 | Wiki page *Testing Part* in the main repository, and comment in #165 | David | [Testing Part](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Testing-Part) · [#165](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/165) |
| 21/11/2026 | Wiki of this repository: home page and [[Planning]] | David | — |
| 21/11/2026 | Pull request with the Maven skeleton (task T1) | David | [#1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/1) |
| 21/11/2026 | Coverage check as a warning until Step 3, and answers Q1–Q8 with their reason in the README | David | [#1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/1) |
| 21/11/2026 | One issue per task of Step 1, without owner | David | [#2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/2), [#3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/3), [#4](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/4) |
| 21/11/2026 | Wiki pages [[Irrigation]] and Traceability, plan to follow in [[Planning]] | David | — |
| 21/11/2026 | To make it easy for the next pairs: README guides for Pair 1 and Pair 2, code rules in #3 and #4, CI moved to T1, page [[Test reports]] | David | [#1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/1) |
| 24/11/2026 | Rodrigo accepted the invitation to the repository, and #3 is assigned to him | Rodrigo | [#3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/3) |
| 24/11/2026 | Maven skeleton with the answers Q1–Q8 approved by Denis and merged into `develop` | Denis, Rodrigo | [#1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/1) |
| 24/11/2026 | AGENTS.md and DECISIONS.md approved by Denis and merged into `develop` | Denis, Rodrigo | [#5](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/5) |
| 24/11/2026 | Pull request of task T2: `GreenhouseConditions` (inputs validated in the constructor and `recommend()`), `Recommendation` and `InvalidReadingException`; table "Methods to test" of the README completed | Rodrigo | [#20](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/20) |
| 24/11/2026 | Rows 4 and 5 of the decision table merged into one rule with nested `if`s, without conditions that never decide the result; same outputs as before | Rodrigo | [#20](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/20) |
| 24/11/2026 | Pull request of T2 reviewed and approved; the texts of the review fixed and a note for MC/DC added under the decision table | David, Rodrigo | [#20](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/20) |
| 29/11/2026 | Step 3: JUnit tests of the design of Pair 1 (TC, MC/DC, error guessing, boundary values) plus console cases of Pair 2, `haltOnFailure` true; 94 tests, 98 % lines and 100 % branches; merged into `develop` (`86ab693`) | Pair 2 (Adam, Javier), approved by Pair 3 | [#23](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/23) · [#164](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/164) |
| 29/11/2026 | Step 2: test design completed with the 10 sections of TW.02.01 (cases EU, PW and INV added); merged into `develop` | Pair 1 (Marcos, Ignacio), approved by Pair 3 | [#25](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/25) · [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163) |
| 29/11/2026 | Step 3, second part: tests of each use (EU), invalid (INV) and pairwise (PW) of the completed design; 200 tests, 98 % lines and 100 % branches | Pair 2 (Adam, Javier) | [#26](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/26) · [#164](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/164) |
| 29/11/2026 | Step 3: tests of the cases added to the design (EU, INV, PW); 200 tests, 98 % lines and 100 % branches; merged into `develop`, issues of Step 3 closed | Pair 2 (Adam, Javier), approved by Pair 3 | [#26](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/26) · [#17](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/17) |
| 29/11/2026 | CI with GitHub Actions: every pull request is built and tested; approved by Denis and merged into `develop` | Pair 3 | [#27](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/27) · [#2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/2) |
| 29/11/2026 | Final pull request `develop` → `main`, approved by Denis and merged: Problem 3 is finished | Pair 3 | [#24](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/24) · [#11](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/11) |
| 29/11/2026 | Setup closed: the project board is not created (closed as not planned), because the problem is finished and its tasks are in the issues and this page | Pair 3 | [#10](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/10) · [#6](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/6) |
| 29/11/2026 | Wiki page [[Time tracking]] added; coverage note of the README and status of the decisions updated, approved by Denis and merged into `develop` | David | [#31](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/31) |
| 29/11/2026 | Documentation update taken from `develop` to `main`, approved by Denis and merged | Pair 3 | [#32](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/32) |

## Pending

| What | Who | Link |
|---|---|---|
| Nothing: Problem 3 is finished | — | — |
