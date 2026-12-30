# Changelog

Notable changes are documented here. The project follows semantic versioning.

## 0.5.7 - 2026-12-30

### Added

- `check` and `compare` accept `--quiet`: no stdout or stderr output at all, with exit status semantics unchanged (0 pass, 1 failed check, 2 transport/configuration error). Intended for cron jobs and CI pipelines that only need the exit code.
- Regression tests covering quiet success, quiet failed check, and quiet transport error.

## 0.5.6 - 2026-11-30

### Added

- `check` and `compare` accept `--retries N` to enable retries for connection-level transport failures, wiring the existing `JsonRpcClient.max_retries` through the CLI. Default comes from `KITE_RPC_RETRIES` or 0 (no retries); negative values are rejected by argument parsing.
- Regression tests for retry passthrough, the zero default, and negative-value rejection. README and usage docs updated.

## 0.5.5 - 2026-11-28

### Added

- `JsonRpcClient` accepts an optional `max_retries` count (default 0, behavior unchanged). Connection-level transport failures (DNS, refused connections, timeouts) are retried with capped exponential backoff; HTTP error responses and JSON-RPC response errors are never retried.
- `max_retries` is validated as a non-negative integer at construction.
- Regression tests for retry-then-succeed, exhausted retries, non-retry of HTTP errors, and argument validation.

## 0.5.4 - 2026-11-27

### Added

- `check` and `compare` accept repeatable `--header "NAME: VALUE"` options passed through to `JsonRpcClient`, for endpoints requiring API keys or custom metadata.
- Duplicate header names are rejected case-insensitively with exit status 2 and a structured configuration error under `--json`.
- Regression tests for header passthrough, duplicate rejection, and malformed argument handling. README and usage docs updated.

## 0.5.3 - 2026-11-26

### Added

- `JsonRpcClient` now accepts an optional `headers` dict for custom HTTP headers (e.g., API keys). Keys and values must be strings; default `Content-Type` and `Accept` headers are preserved.
- Regression tests for sending custom headers and rejecting non-dict or non-string header entries.

## 0.5.2 - 2026-11-25

### Added

- `latestBlockHash` field in JSON reports and text output, populated from `eth_getBlockByNumber`.
- Block hash validation: `run_doctor` rejects responses with missing or malformed `hash` fields.
- Regression tests for missing hash, malformed hash, and `latest_block_hash` report field.

## 0.5.1 - 2026-11-23

### Changed

- `JsonRpcClient.call` now validates its arguments up front: the method must be a non-empty string and `params` must be a list or a dict, rejecting malformed calls with `ValueError` before any network request.
- JSON-RPC by-name (dict) params are passed through verbatim; an empty dict no longer collapses to an empty list.

### Added

- Regression tests for argument validation and list/dict params acceptance.

## 0.5.0 - 2026-11-22

### Added

- `failureReasons` in comparison JSON reports: machine-readable breakdown of comparison failures (`primary_chain_id_mismatch`, `secondary_block_stale`, `chain_id_divergence`, `block_delta_exceeded`, and related codes).
- Text `compare` output now prints `Failure reasons:` whenever the comparison fails.
- Regression tests for reason breakdown, empty list on pass, JSON field, and text output.

## 0.4.1 - 2026-11-21

### Added

- Versioned JSON reports and structured JSON runtime errors for transport, RPC-response, and configuration failures.
- Standard-output error reports under `--json`, preserving text behavior for non-JSON callers.
- Regression tests for structured error type, message, version, and exit status.

## 0.4.0 - 2026-11-20

### Added

- New `compare` command for independent Kite RPC health and divergence checks.
- Configurable maximum block-height delta with chain ID and endpoint health requirements.
- Full primary/secondary comparison reports without endpoint URLs.
- Environment configuration for secondary RPC URL and block delta, with CLI and boundary tests.

## 0.3.1 - 2026-11-19

### Fixed

- Limit JSON-RPC response bodies to 1 MiB so malformed or hostile endpoints cannot cause unbounded memory consumption.
- Add a loopback regression covering responses that exceed the limit.

## 0.3.0 - 2026-11-19

### Added

- Optional `eth_getCode` check for deployed contract bytecode at the observed latest block.
- `--contract-address` and `KITE_CONTRACT_ADDRESS` configuration.
- Contract presence and latency fields in JSON reports, plus CLI output and exit-status handling.
- Validation for contract addresses and malformed bytecode responses, with loopback and CLI regressions.

## 0.2.0 - 2026-11-18

### Added

- Read the latest block with `eth_getBlockByNumber` and verify that it matches the reported height.
- Report the block timestamp, age, freshness decision, and configurable maximum age.
- Fail closed for stale or future-dated blocks while keeping read-only behavior.
- Deterministic block-age tests and loopback coverage for block detail retrieval.

## 0.1.0 - 2026-11-17

### Added

- Read-only Kite JSON-RPC checks for chain identity and latest block height.
- Text and JSON reports with per-call latency and UTC observation time.
- CLI flags and environment configuration for endpoint, expected chain ID, and timeout.
- Validation for JSON-RPC envelopes, response IDs, errors, and canonical hex quantities.
- Standard-library unit and loopback integration tests, usage documentation, and testnet smoke-check instructions.
