# semlint roadmap

semlint is a local-only audit for semantic-layer and metric definitions. This roadmap lists
what is shipped (with its commit), what is still open (with the file that says so), and what is
out of scope. Shipped items cite a commit or a file in this repo. Priorities are the maintainer's.

## Shipped

| Item | Evidence |
|---|---|
| Eight audit rules R1-R8 (duplicate, collision, owner, description, grain, orphaned dimension, AI-readiness, portability) | `semlint/rules.py`, commit `3f2c244` |
| Deterministic 0-100 Semantic Trust Score with weighted findings | `semlint/engine.py`, commit `3f2c244` |
| CLI and markdown or JSON report | `semlint/cli.py`, `semlint/report.py`, commit `3f2c244` |
| Interactive audit workspace (Streamlit) | `app.py`, commit `dc74a1e` |
| Diff-first redesign: declared versus observed values, bundled sample data | `semlint/reality.py`, `reality_demo.yml`, commit `e3fb17d` |
| CI gate: ruff, compileall, pytest, source guards; Dependabot | `.github/workflows/ci.yml`, commit `49f0dad` |
| Accessibility fixes (heading order, decorative severity bar) | commit `47c7206` |
| README explains the score for a buyer, with what it does not tell you | `README.md`, commit `b82edb3` |
| MIT license | `LICENSE`, commit `207aff4` |

Tests: `pytest -q` runs 42 tests in `tests/`.

## Open

- **Warehouse connection wording.** `app.py` says "Connect a warehouse to diff declared values"
  (around line 209). The redesign puts a warehouse connection out of scope
  (see "Not planned" below).
  Decide: keep it as a future feature, or change the sentence. Until then the UI promises more
  than the code does.
- **Standalone HTML app.** A standalone HTML app is the fallback if the Streamlit look is too
  generic; it remains available later.
- Local execution of the formulas on a SQLite file or in memory, for the mutation set.

## Not planned (out of scope)

- Connection to a warehouse, and credentials.
- New scoring rules: the eight rules stay as they are.
- Auth, multi-file projects, persistence, deployment.
- Charts beyond the gauge and severity bar.
