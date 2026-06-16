# Changelog

See the [PyPI releases page](https://pypi.org/project/metaengine-graphql-httpx/#history) for the full version history.

## 1.0.0

- Initial release — Python code generation from GraphQL schemas (SDL)
- **Pydantic v2 models** — `BaseModel` with `ConfigDict`, typed required/optional fields, standalone enum types
- **Async httpx client** — typed service methods over a shared transport
- **GraphQL** — `--fragments` (reusable named fragments), `--one-of-inputs` (`@oneOf` tagged-union inputs), `--custom-scalar` (map scalars to `str`/`int`/`float`/`bool`/`datetime`/`Any`)
- **Auth & resilience** — `--bearer-auth`, `--basic-auth`, `--retries`, `--timeout`, `--error-handling`, `--custom-header`, `--base-url-env`, `--sync-methods`, `--middleware`
- `--documentation`, `--camel-case-aliases`, `--options-threshold`, `--service-suffix`, `--verbose`
- **Self-contained** — each platform wheel bundles a native binary; no .NET runtime required
