# ISO2-2026-Grupo3A102-Testing-P3 · Irrigation

Problem 3 (ET.02.04) of the second theoretical exercise of Software Engineering II (UCLM, 2026/27), group 3A1.02. The program recommends how to irrigate a greenhouse from the soil moisture, the temperature, the rain forecast and the time of day. It is a Maven project. The three steps are finished (29/11/2026) and merged into `main` ([#24](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/24)).

Main repository of the team: [2026-ISO2-3A1.02](https://github.com/igrt08-uclm/2026-ISO2-3A1.02) · [Testing Part](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Testing-Part)

## Who does each step

| Step | Subgroup | Members (GitHub username) | Issue | Result |
|---|---|---|---|---|
| Step 1 – Program | Pair 3 | Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) | [#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162) | Code on `develop` |
| Step 2 – Test design | Pair 1 | Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) | [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163) | PDF [ISO2-2026-Grupo3A102-Testing-P3.pdf](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/develop/ISO2-2026-Grupo3A102-Testing-P3.pdf) |
| Step 3 – JUnit tests | Pair 2 | Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) | [#164](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/164) | Tests on `develop` ([#23](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/23), [#26](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/26)); results in [[Test reports]] |

All the T2 issues of the team are in the main repository: [#155](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/155) and its sub-issues.

## Testing repositories

- **P1 · Parking:** [ISO2-2026-Grupo3A102-Testing-P1](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1)
- **P2 · Scholarships:** [ISO2-2026-Grupo3A102-Testing-P2](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2)
- **P3 · Irrigation (this repo):** [ISO2-2026-Grupo3A102-Testing-P3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3)

## AI usage in Problem 3

All AI tools used are cloud-hosted services, so their quantization is **not disclosed** by the providers. All generated code, test tables, and JUnit tests were reviewed and verified with Maven, Surefire, and JaCoCo.

| Step | Member | Tool | Model(s) | Quantization | Purpose |
|---|---|---|---|---|---|
| Step 1 – Program | Denis Ionescu (`DenisIonescu`) | Claude (claude.ai chat with Claude Code) | Claude Opus 5.5 (cloud) | Not disclosed | Implementing the console (T3): reading the conditions, showing the recommendation, rejecting 24:00 and making the JAR runnable with `java -jar` |
| Step 1 – Program | Rodrigo Muñoz (`RodrigoMunozMartin`), David Calzado (`DavidCOAlmagro`) | Claude Code | Cloud Claude (Opus 5.5 / Sonnet 5.5 / Haiku 5.5) | Not disclosed | Implementing the Irrigation recommendation logic and CLI |
| Step 2 – Test design | Marcos Loro Carrasco (`MarcosLorCar`) | Antigravity | Cloud Gemini (Gemini 4 Neon / Hydrogen) | Not disclosed | Designing test cases, boundary values, and test design document |
| Step 2 – Test design | Ignacio Romero Torres (`igrt08-uclm`) | Mainly manual; DeepSeek via `freellmapi` | DeepSeek (free API via `freellmapi`) | Not disclosed | Manual test design and occasional drafting/checks |
| Step 3 – JUnit tests | Adam Gouram (`AdamGouram`) | Claude Code, Codex, Antigravity | Cloud Claude (Opus 5.5 / Sonnet 5.5); GPT-6.2-sol (Codex); Gemini 4 Neon (Antigravity) | Not disclosed | Writing 200 JUnit tests from the test design and verifying JaCoCo coverage |
| Step 3 – JUnit tests | Javier Villanueva (`JavierVilla5`) | Claude Code | Cloud Claude (Opus 5.5 / Sonnet 5.5) | Not disclosed | Writing 200 JUnit tests from the test design and verifying JaCoCo coverage |
| Support (any step) | David Calzado (`DavidCOAlmagro`) | Codex | GPT-6.2-sol | Not disclosed | Supporting tasks and review of the repository and the T2 document |

## Pages

| Page | What you will find |
|---|---|
| [[Irrigation]] | What T2 and this problem are about: inputs, rules, and what each step delivers |
| [[Planning]] | Plan to follow, tasks of Step 1, dates and how we work |
| [[Traceability]] | What has been done, when, by whom, and what is pending |
| [[Test reports]] | Surefire and JaCoCo results of Step 3 (filled in by Pair 2) |
| [[Time tracking]] | Hours worked per task, step and member |

**Next pair?** Pair 1 starts with the README section [For Pair 1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3#for-pair-1--test-design-step-2); Pair 2 with [For Pair 2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3#for-pair-2--junit-tests-step-3).

The design decisions (Q1–Q8, with their reason) are in the [README](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3#decisions-on-the-statement).
