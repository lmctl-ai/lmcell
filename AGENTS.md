# AGENTS.md

lmcell is a static lmscript `_dsl_` host for agent-based cell and tissue simulation (C++, CMake): division, migration, signals, drug penetration, with results drawn by lmplot.

## Relationships

```repo-map
repo: lmctl-ai/lmcell
depends_on: lmctl-ai/.github, lmctl-ai/lmcode-cpp, lmctl-ai/lmplot
dependents: lmctl-ai/lmgallery
```

Start at [durable-memory/index.md](durable-memory/index.md). It covers purpose, libraries and licenses, schema, numerics, build/run/test, CI, examples and open items.

## Quick commands

- `scripts/sync-deps.sh`, then `cmake -S . -B build && cmake --build build --parallel 4` builds the host.
- `./test.sh` runs the full gate (pins, native scenarios, DSL programs, schema parity, gallery).
- `python3 scripts/check-gallery.py` and `python3 scripts/check-version.py` check README gallery and version.

## Rules for agents

- Do not change `deps.lock` / `sdk.lock` or licensing without updating `durable-memory/02-libraries-and-licenses.md`.
- Keep `schema/`, generated schema and docs in step (`scripts/gen-schema.py`).
- Update the matching `durable-memory/` chapter when behavior or status changes; keep `index.md` current.
- Do not commit secrets, build output or transcripts. Do not edit `.github/workflows` for docs work.
