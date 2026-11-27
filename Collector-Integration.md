# Native and containerised collectors

## Native HTTP sources

Use [DuckDuckGo Instant Answer](https://github.com/sn0ba11/corvus/blob/main/app/adapters/duckduckgo_instant.py) as a reference for a native adapter and [egress policy](https://github.com/sn0ba11/corvus/blob/main/app/services/egress_policy.py) for outbound request controls. Use fixed reviewed HTTPS endpoints, bounded response sizes, timeouts, structured failure states and mockable transports. Do not accept arbitrary destination URLs or follow unvalidated redirects.

For purely local processing, see [PhoneOfflineAdapter](https://github.com/sn0ba11/corvus/blob/main/app/adapters/phone_offline.py).

## Container-backed tools

Use the existing [runner](https://github.com/sn0ba11/corvus/blob/main/tool_containers/runner.py), [Dockerfile](https://github.com/sn0ba11/corvus/blob/main/tool_containers/Dockerfile) and [Compose configuration](https://github.com/sn0ba11/corvus/blob/main/docker-compose.yml). Pin the upstream revision, review redistribution rights, define a fixed executable and allowed flags, add a health probe and build recipe, and wire the corresponding runner URL. Check installer profiles and release packaging before enabling a new service.

Preserve non-root isolation, private networks, bounded per-job output and cancellation. Do not pass credentials in command lines or allow arbitrary command flags. A Dockerfile alone does not integrate a collector.

See [existing adapter development](Adapter-Development) for further implementation notes.
