---
name: qa-demo
description: Use when running the QA Testing Demo recipe. Two steps, Plan then Run, with a user gate between them.
---

# QA Demo

Plan lives in [workflow.json](assets/workflow.json). Track status there with the `workflow` skill.

## Step 1: Plan (`plan.write`)

1. Ask the user for the ticket (key or link) if the task does not name one.
2. Read the ticket and list its acceptance criteria.
3. Write `plan.md`: one test case per criterion, each with steps and an expected result. Keep it to one page.
4. Set `plan.write` to `done` and note `plan.md` as the result.

## Gate (`plan.gate`)

Ask one question that shows `plan.md` and offers three answers:

- **Approve**: record the approval, set `plan.gate` to `done`, and continue to step 2.
- **Change**: take the user's note, update `plan.md`, ask again.
- **Drop**: set `plan.gate` to `skipped` with a note and stop. Step 2 stays pending.

Wait for the answer. Do not infer approval from silence or from step 1 succeeding. Editing `plan.md` after approval makes the approval stale: ask again.

## Step 2: Run (`run.execute`)

Starts only when `plan.gate` is `done`.

1. Run each test case from the approved `plan.md`.
2. Write `report.md`: each case with pass or fail and short evidence (what you saw).
3. Give a verdict: APPROVED, APPROVED WITH RISK, or NOT APPROVED.
4. Set `run.execute` to `done` and note `report.md` as the result.
