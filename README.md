# Testing Recipe for QA

A small demo Kajoo recipe with two steps and a gate between them.

```
Plan (plan.write) --> Gate (plan.gate, user answers) --> Run (run.execute)
```

- **Step 1, Plan:** read the ticket, write a test plan.
- **Gate:** the user approves, changes or drops the plan.
- **Step 2, Run:** depends on the gate. Runs the approved plan and writes a report.

## Use it

Copy `src/recipes/qa-testing-demo/` into `packages/kajoo-recipes/src/recipes/` in Kajoo.V2.
It includes the shared `workflow` skill and `kajoo-mcp` connector from that package,
so it validates there with `yarn workspace @kajoo/kajoo-recipes build`.
