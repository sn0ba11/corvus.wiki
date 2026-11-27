# Testing collectors

Use synthetic fixtures and mock transports. Default tests must not contact external services.

```sh
uv run --locked --extra dev pytest examples/collector-template/test_adapter.py
uv run --locked --extra dev ruff check .
uv run --locked --extra dev mypy app browser_agent scripts
uv run --locked --extra dev pytest -m 'not live'
```

Test normal output, no match, malformed data, incompatible query types, invalid commands, provenance preservation, timeout, cancellation and rate limits as applicable. A completed request with no evidence must not be interpreted as proof of absence.

For HTTP mocks, see [native adapter test](https://github.com/sn0ba11/corvus/blob/main/tests/adapters/test_duckduckgo_instant.py). For the offline example, see [starter kit tests](https://github.com/sn0ba11/corvus/blob/main/examples/collector-template/test_adapter.py). Keep any explicit live smoke tests separate and use identifiers you control.
