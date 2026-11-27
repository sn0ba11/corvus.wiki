# Writing your first collector

Start with the [working starter kit](https://github.com/sn0ba11/corvus/blob/main/examples/collector-template/README.md). It uses the actual adapter base class and a synthetic local catalogue, without network calls.

```sh
uv run --locked --extra dev pytest examples/collector-template/test_adapter.py
```

To add a real collector, choose a unique tool ID and supported query types, copy the example to a uniquely named module in `app/adapters/`, replace the fixture lookup with a reviewed source, and register the class in `app/adapters/__init__.py`.

```python
from app.adapters.your_module import YourAdapter

REGISTRY[YourAdapter.tool_id] = YourAdapter
```

This is an illustrative registration snippet, not an installed module. Keep specialist collectors opt-in. Move adapted tests into `tests/adapters/`, document source requirements and rebuild as appropriate. Do not register the synthetic example as a real source.

See [adapter API](Adapter-API) and [collector integration](Collector-Integration).
