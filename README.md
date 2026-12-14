# Grid ensembles starter

## 0. Before you arrive

Bring a laptop with git and uv installed (`curl -LsSf https://astral.sh/uv/install.sh | sh`), and your own coding agent — Claude Code, Codex, OpenCode or similar — with a working account, already able to answer one prompt. Every participant brings their own agent; you will split the rungs between them (see [COLLABORATION.md](COLLABORATION.md)).

## 1. Preflight

From this directory, run:

```sh
make preflight
```

It plays five do-nothing steps on the bundled development grid and prints one summary line.

## 1b. Post your results (once)

Ask your instructor for the collector URL and your team's token, then run once:

```sh
make setup COLLECTOR_URL=http://<host>:<port> COLLECTOR_TOKEN=<your-team-token> COLLECTOR_TEAM=team-N
```

That writes a gitignored `.env`. From then on every rung run posts its
result and trace automatically. `uv run python -m grid_ensemble.eval.run ... --no-post` opts out for one run.

## 2. Laptop install

`make preflight` needs the environment first. On a Linux laptop, install it with `uv`:

```sh
uv sync
make preflight
```

The measured cold install took 20.43 s, used 344 MiB, and `make preflight` used
223 MiB of peak memory on the build machine. Windows and macOS laptops are
unverified.

## 3. Task briefs

Start at [tasks/README.md](tasks/README.md) and split the briefs between your
team's agents, one brief per agent.
