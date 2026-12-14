# Grid ensembles: task briefs

A rung is one learning step with its own check. Split the rungs between your agents: every participant has their own coding agent, and each agent takes one module on its own branch, opens a PR (CI runs the discipline check), and a teammate who did not author it merges. Verification is the executable rung checks and the trace — nobody reads diffs line-by-line. A trace is the ordered record of what the controller did. Run the commands from this directory's parent, next to the Makefile. See [COLLABORATION.md](../COLLABORATION.md) for the branch, PR and merge rules.

| Tier | Briefs |
|---|---|
| Core | [R0](core/R0.md), [R1](core/R1.md), [R2](core/R2.md), [RT](core/RT.md) |
| Stretch | [R3](stretch/R3.md), [R4](stretch/R4.md), [MK](stretch/MK.md), [TA](stretch/TA.md) |
| Advanced | [Tournament](advanced/tournament.md) |

Use the [adapter brief](adapter.md) to bring your own policy. For R1–R4, expose `build(env)` in the named module under `orchestrators/`. It takes a Grid2Op `Environment` and returns an `Orchestrator` instance and a sequence of `GridAgent` instances. Use the environment to initialize agents, not to advance the episode. The evaluation harness owns stepping the grid. `act` must return exactly the action committed through the step context.

The trace is the event log your run writes — `build/rungs/<r>/trace.jsonl`, one line per event (`route`, `propose`, `verify`, `fallback`, `commit`), each carrying a step id; you read one in R0. "Failing" means the log contradicting the rule you agreed on — a misfired `route`, a rejected action committed — not the grid blacking out: a correct rule can still lose the episode.

Run `uv run pytest orchestrators -q` to see all five runnable rungs. In a fresh copy, R0 passes and the four missing modules report `not implemented`. A successful `make rung R1` (or the corresponding rung ID) saves the trace, result and scores under `build/rungs/r1/`. Do not edit the checks to make a rung pass.
