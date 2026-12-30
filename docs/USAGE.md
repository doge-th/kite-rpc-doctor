# CLI usage

```text
kite-rpc-doctor check [--rpc-url URL] [--expected-chain-id ID]
                      [--timeout SECONDS] [--retries N]
                      [--max-block-age-seconds SECONDS]
                      [--contract-address ADDRESS]
                      [--header "NAME: VALUE"] [--json]

kite-rpc-doctor compare --rpc-url URL --secondary-rpc-url URL
                        [--expected-chain-id ID] [--timeout SECONDS]
                        [--retries N] [--max-block-age-seconds SECONDS]
                        [--max-block-delta BLOCKS]
                        [--header "NAME: VALUE"] [--json]
```

`python3 -m kite_rpc_doctor` is equivalent to the installed command.

## Health-check examples

Check Kite Testnet with defaults:

```bash
python3 -m kite_rpc_doctor check
```

Check Kite Mainnet by chain ID:

```bash
python3 -m kite_rpc_doctor check \
  --rpc-url https://rpc.gokite.ai \
  --expected-chain-id 2366
```

Allow a ten-minute block age for a slower network:

```bash
python3 -m kite_rpc_doctor check --max-block-age-seconds 600
```

Check for contract bytecode at the observed block:

```bash
python3 -m kite_rpc_doctor check \
  --contract-address 0x38129cf4CE5E183eFF248F42A7D345Bb1B47621A \
  --json
```

Send custom HTTP headers (for example an API key), repeatable:

```bash
python3 -m kite_rpc_doctor check \
  --header "Authorization: Bearer YOUR_TOKEN" \
  --header "X-Provider: acme"
```

Header names are case-insensitive; supplying the same header twice (in any casing) is rejected with exit status 2.

Retry transient connection failures up to three times per endpoint:

```bash
python3 -m kite_rpc_doctor check --retries 3
```

Retries apply to connection-level transport failures only; HTTP error responses and malformed JSON-RPC payloads fail immediately. The same value is used for both endpoints in `compare`.

For cron or CI pipelines that only need the exit code, `--quiet` suppresses all output:

```bash
python3 -m kite_rpc_doctor check --quiet || echo "RPC unhealthy" >&2
```

## Endpoint comparison

Replace the placeholder with an independent Kite RPC provider:

```bash
python3 -m kite_rpc_doctor compare \
  --rpc-url https://rpc-testnet.gokite.ai \
  --secondary-rpc-url https://your-secondary-kite-rpc.example \
  --max-block-delta 5 \
  --json
```

Both endpoint reports must pass, chain IDs must match, and the absolute block-height difference must not exceed the configured limit. A result can fail because either endpoint is unhealthy or because their observations diverge. Reusing one URL for both sides checks the CLI flow only and is not independent evidence.

Use either command in shell automation:

```bash
if python3 -m kite_rpc_doctor compare \
  --secondary-rpc-url https://your-secondary-kite-rpc.example \
  --json > comparison.json; then
  echo "Both endpoints are consistent"
else
  status=$?
  echo "Comparison failed with status $status"
fi
```

A chain mismatch, stale block, future-dated block, requested contract with empty code, or endpoint divergence returns `1`; connectivity, configuration, and response errors return `2`. Treat all of them as a failed readiness gate. With `--json`, runtime errors are emitted as JSON with `reportVersion`, `status:"error"`, and an `error` object containing `type` and `message`; successful reports also carry `reportVersion:1`.

The base health report contains `ok`, `status`, `chainId`, `expectedChainId`, `latestBlock`, `latestBlockHex`, `latestBlockTimestamp`, `latestBlockAgeSeconds`, `maxBlockAgeSeconds`, `blockFresh`, `observedAt`, and per-call `latencyMs` fields. Contract checks add `contractAddress`, `contractDeployed`, and a `contractCode` latency field. Comparisons add `blockDelta`, `maxBlockDelta`, `chainIdsMatch`, `blocksInSync`, `primary`, and `secondary`.

## Authentication and errors

There is no wallet authentication. RPC providers that require query tokens can be used through environment variables; URL userinfo is deliberately rejected. Error output is written to standard error. Reports do not include either RPC URL.

This CLI does not expose an HTTP service or an authentication API. It is a local process that makes outbound read-only JSON-RPC requests.
