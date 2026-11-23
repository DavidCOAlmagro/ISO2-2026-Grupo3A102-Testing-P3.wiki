# Meeting 1 of Pair 3 – 22 November 2026

| | |
|---|---|
| **Date** | Sunday, 22 November 2026 |
| **Time** | About 13:00, right after the general meeting ([Meeting 9](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Meeting-9), 12:00) |
| **Place** | Discord |
| **Members** | Denis-Alexandru Ionescu Telibasa, Rodrigo Muñoz Martín, David Calzado Olmo |
| **Chair and minutes** | David Calzado Olmo |
| **Goal** | Everybody knows what has been done, how we work, and what each one has to do to finish Step 1 of Irrigation |

*Agenda: the minutes will be added after the meeting.*

## Agenda

1. **What is already done (5 min).**
   - **Why:** David prepared the repository on 21/11; the three of us need to know what is there before we start.
   - **Done:**
     - The repository [ISO2-2026-Grupo3A102-Testing-P3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3), with the branches `main` and `develop`.
     - `main` and `develop` are protected, as in the main repository (D-001): nobody can write on them directly, only through a pull request approved by somebody else.
     - The whole team and the lab instructor are invited.
     - The wiki: [[Irrigation]] (what the problem is about), [[Planning]] (plan, tasks and dates), [[Traceability]] (what has been done) and [[Test reports]] (empty, for Pair 2).
     - One issue per task: [#2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/2) T1, [#3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/3) T2 and [#4](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/4) T3.
     - Pull request [#1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/1): the empty Maven project and the README. There is no Irrigation code yet.
     - The CI (an automatic check of every pull request) is ready on the branch `feature/ci-workflow`; its pull request is opened after #1.

2. **Accept the invitation (2 min, during the meeting).**
   - **Problem:** Denis and Rodrigo have not accepted the invitation to the repository yet.
   - **Why it matters:** without accepting it you cannot approve pull requests. Nobody can approve their own pull request, so pull request #1 is blocked until one of you approves it.
   - **To do:** open the invitation in GitHub (bell icon, or the e-mail from GitHub) and accept it. Then one of you approves #1.

3. **How we work, step by step (10 min).**
   - **Why:** if the three of us work the same way, nobody overwrites the work of another, and every change is checked by a second person.
   - **The steps for every task:**
     1. Take your issue (#2, #3 or #4) and assign it to yourself.
     2. Update `develop` and create your branch from it: `feature/short-description` (for example `feature/domain-rules`).
     3. Write the code and make small commits with clear messages.
     4. Open a pull request from your branch to `develop`, and write in it which issue it belongs to.
     5. Another member of the trio reviews it and approves it. When the CI is merged, GitHub also checks that `mvn verify` passes.
     6. Write `Closes #n` in the pull request: when it is merged into `develop` (the default branch), GitHub closes the issue by itself.
   - **Remember:** never commit directly on `develop` or `main` (GitHub will not let you).

4. **Review the decisions Q1–Q8 (10 min).**
   - **Why:** the statement leaves some rules open. Pair 1 designs the tests from our answers, so they must be clear and agreed by the three of us.
   - **Proposed answers** (table in the [README of #1](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/feature/maven-skeleton/README.md#decisions-on-the-statement), each with its reason):
     - Q1: moisture from 0 to 100 %, any temperature, time required; otherwise an exception.
     - Q2: peak hours from 12:00 (inside) to 16:00 (outside).
     - Q3: priority: Emergency Drainage → Critical Watering → Do Not Water → Heavy / Light Watering.
     - Q4: in peak hours, moisture below 10 % gives Critical Watering even with rain.
     - Q5: outside peak hours there is no Critical Watering.
     - Q6: "between 20 % and 40 %" includes 20 and 40.
     - Q7: two outputs of our own: "Postpone Watering" and "No Action".
     - Q8: "imminent rain" is the same input as "rain in the next 24 hours".
   - **To decide:** approve each answer or change it. Any change is made in pull request #1 before it is merged.

5. **Who does each task (5 min).**
   - **Why:** each task has one owner, so we do not work twice on the same thing.
   - **The tasks** (details in each issue):
     - **T1 · Maven skeleton and CI** ([#2](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/2)): almost done in #1; only the CI pull request is left.
     - **T2 · Domain and irrigation rules** ([#3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/3)): the input data with its checks, and the method that gives the recommendation. It is the biggest task.
     - **T3 · Console interface** ([#4](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/4)): read the data from the keyboard, call the domain and show the result.
   - **Proposal:** T1 David (already started in #1), T2 Rodrigo, T3 Denis.
   - **To decide:** confirm it, and each member assigns their own issue.

6. **Make it easy for the next pairs (5 min).**
   - **Why:** Step 1 has no grade of its own, but Pair 1 designs the tests from our code and Pair 2 writes them. The clearer our code is, the less they have to ask us.
   - **Rules for the code** (in [#3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/3) and [[Planning]]):
     - The limits (10, 20, 40, 60 %, 5 and 25 °C, 12:00 and 16:00) are constants with a name.
     - All the rules in one public method, with simple `if` statements in the order of Q3.
     - A short Javadoc comment on each public method: what it receives, what it returns and what it throws.
     - The domain never reads from or writes to the console.
   - **To do when the code is merged:** fill in the table "Methods to test" of the README (section *For Pair 1*).

7. **Dates (5 min).**
   - **Why:** Pair 1 cannot start the test design until our code is on `develop`, and the deadline is 15/12.
   - **Proposal:**
     - Tue 24/11: pull request #1 and the CI merged.
     - Fri 27/11: T2 and T3 merged, Step 1 finished; we tell Pair 1 and close [#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162) in the main repository.
   - **Our other T2 work, after that:**
     - Test design of Scholarships ([#160](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/160), the PDF), when Pair 2 has their program.
     - JUnit tests of Parking ([#158](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/158)), when Pair 1 has the program and Pair 2 the test design.
   - **To decide:** confirm the dates.

8. **Any other business and next meeting.**
