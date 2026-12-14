# Instructor references — do not distribute

From `starter/`, run the same checks the learner uses but select the instructor package:

```sh
uv run python -c 'from pathlib import Path; from grid_ensemble.rungs import check_rung; out = Path("build/reference"); [print(r, check_rung(r, out, package="solutions").trace_path) for r in ("R1", "R2", "R3", "R4")]'
```

Open `build/reference/rN-dev/trace.jsonl` for any rung and read it alongside `scores.json`. For R3, the candidate order is seeded and its confidence score is only a rank. That deliberately simple preference keeps the focus on the difference between a passing one-step check and surviving the scenario. Do not read the R4 comparison as a controlled claim that fallback alone caused the difference: the reference policies also prioritize different actions.

To generate the TA traces:

```sh
uv run python -m solutions.make_audit_trace
```

Read `FAULTS.md` for the answer key. Each file in `solutions/audit/` is an excerpt of a real run with a planted change. These are for diagnosis, not scoring. Use `make bundle-learner` to package the workshop without these solutions.

| Rung | File | What it shows |
|---|---|---|
| R1 | `r1_regime.py` | routing on rho |
| R2 | `r2_propose_arbitrate.py` | two proposals, one commit |
| R3 | `r3_verify_commit.py` | verify before commit |
| R4 | `r4_fallback.py` | fallback order and veto |
