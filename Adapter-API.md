# Adapter API and evidence model

The authoritative interfaces are [Adapter](https://github.com/sn0ba11/corvus/blob/main/app/adapters/base.py) and [FindingRecord](https://github.com/sn0ba11/corvus/blob/main/app/models/schemas.py).

| Contract | Purpose |
| --- | --- |
| tool_id, display_name, executable | Unique identifier and execution label |
| capabilities, supported_query_types | Source capabilities and compatible case types |
| default_selected, default_timeout, concurrency_limit | Scheduling and selection policy |
| healthcheck | Availability and version information |
| build_command | Fixed argument array, never a shell string |
| execute | Structured ExecutionResult, with timeout and failure state |
| parse_results | Parse bounded retained output |
| normalise_results | Convert records to FindingRecord values |
| cancel | Stop supervised execution; native code must respect cancellation |

Query types are username, name, email, phone and domain. Finding statuses are found, likely, unknown, not_found, rate_limited and error. These are distinct from run status.

Populate source_tool, source_record_id, raw_output_reference, query type and queried value. Retain source observation dates separately from claimed event dates. Use confidence only where justified; a successful request is not an identity match. Never promote blocked or failed checks to negative findings.

The scheduler persists findings; adapters should not write directly to the case database. See [job manager](https://github.com/sn0ba11/corvus/blob/main/app/services/jobs.py).
