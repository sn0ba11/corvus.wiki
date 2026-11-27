# Developer quick start

Install Git, Python 3.12 and uv.

```sh
git clone https://github.com/sn0ba11/corvus.git
cd corvus
uv sync --locked --extra dev --python 3.12
uv run --locked --extra dev python scripts/start.py
```

This starts the local core. For container-backed collectors, use the [full installation guide](Deployment). Use a separate development case database, not operational data.

Source layout: `app/adapters/` contains collectors; `app/services/` contains execution and analytical services; `app/api/` contains HTTP routes; `app/templates/` and `app/static/` contain the interface; `tool_containers/` contains the CLI runner and build recipes; `tests/adapters/` contains collector tests.

Next: [Writing your first collector](First-Collector).
