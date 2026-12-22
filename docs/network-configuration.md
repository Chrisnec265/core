# Network configuration

This document covers the network fields accepted by `createSorokitClient` and `resolveNetwork`, the URL rules they enforce, and the errors they return when configuration is invalid.

## Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `network` | `"mainnet" \| "testnet" \| "futurenet"` | Yes | Target network. Determines default Horizon and RPC URLs. |
| `horizonUrl` | `string` | No | Override the default Horizon REST API URL. |
| `rpcUrl` | `string` | No | Override the default Soroban RPC URL. |
| `networkPassphrase` | `string` | No | Override the network passphrase. Use only with custom networks. |
| `horizonEndpoints` | `string[]` | No | Ordered Horizon endpoints. First entry is the primary; the rest are fallbacks. Takes precedence over `horizonUrl`. |
| `rpcEndpoints` | `string[]` | No | Ordered Soroban RPC endpoints. First entry is the primary; the rest are fallbacks. Takes precedence over `rpcUrl`. |

## URL rules

Both `horizonUrl` and `rpcUrl` (and entries in `horizonEndpoints` / `rpcEndpoints`) must satisfy one of the following:

- An `https://` URL for any host, e.g. `https://horizon.stellar.org`
- An `http://` URL whose hostname is `localhost`, `127.0.0.1`, or `::1`, e.g. `http://localhost:8000`

Plain HTTP on public hosts, non-HTTP(S) protocols (e.g. `ftp://`, `ws://`), and malformed strings are rejected at client creation time.

> **Note on query parameters.** Some RPC providers embed API keys directly in the endpoint URL as a query parameter, e.g. `https://rpc.example.com/soroban?apiKey=…`. The SDK accepts these URLs as structurally valid — the validator only checks the protocol and hostname. Query parameters are stripped from any URL that appears in an error message to avoid leaking credentials.

## Error codes

| Situation | `SorokitErrorCode` |
|---|---|
| `network` is missing or not one of the three known values | `INVALID_NETWORK` |
| `horizonUrl` or `rpcUrl` is provided but does not meet the URL rules | `INVALID_CONFIG` |
| Any other configuration field is invalid | `INVALID_CONFIG` |

Errors from `resolveNetwork` use `INVALID_NETWORK` for both the unknown-network and malformed-URL cases because that function's scope is network resolution; `createSorokitClient` / `validateClientConfig` use `INVALID_CONFIG` for URL fields because they validate the full client configuration object.

## Error messages

Every error message names the invalid field and describes the expected shape. For example:

```
Invalid horizonUrl (http://example.com/horizon).
Expected a valid HTTPS URL (e.g. https://horizon.example.com),
or an HTTP URL on localhost / 127.0.0.1 for local development
(e.g. http://localhost:8000). Plain HTTP on public hosts, non-HTTP(S)
protocols, and malformed strings are not accepted.
```

The URL value shown in the message has its query string removed so API keys and tokens are never echoed. The path and host are still included to help identify which endpoint is misconfigured.

## Examples

### Default networks

```ts
import { createSorokitClient } from "@sorokit/core";

// Use published defaults — no URL overrides needed.
const client = createSorokitClient({ network: "testnet" });
// client.data.networkConfig.horizonUrl === "https://horizon-testnet.stellar.org"
// client.data.networkConfig.rpcUrl     === "https://soroban-testnet.stellar.org"
```

### Custom Horizon or RPC endpoint

```ts
const client = createSorokitClient({
  network: "mainnet",
  horizonUrl: "https://my-horizon.example.com",
  rpcUrl: "https://my-rpc.example.com/soroban",
});
```

### Local development node

```ts
const client = createSorokitClient({
  network: "testnet",
  horizonUrl: "http://localhost:8000",
  rpcUrl: "http://localhost:8001/soroban/rpc",
});
```

### Failover endpoints

```ts
const client = createSorokitClient({
  network: "mainnet",
  horizonEndpoints: [
    "https://primary-horizon.example.com",
    "https://backup-horizon.example.com",
  ],
  rpcEndpoints: [
    "https://primary-rpc.example.com",
    "https://backup-rpc.example.com",
  ],
});
```

### Handling configuration errors

```ts
const result = createSorokitClient({
  network: "mainnet",
  horizonUrl: "http://my-public-horizon.example.com", // plain HTTP — not allowed
});

if (result.status === "error") {
  // result.error.code    === "INVALID_CONFIG"
  // result.error.message contains "horizonUrl" and the expected shape
  console.error(result.error.message);
}
```

### Handling an unsupported network

```ts
// @ts-ignore — runtime value from user input
const result = createSorokitClient({ network: userInput });

if (result.status === "error") {
  // result.error.code === "INVALID_NETWORK"
  // result.error.message names the bad value and lists valid options
  console.error(result.error.message);
}
```

## resolveNetwork

`resolveNetwork` is the low-level entry point. It validates overrides independently of the full client config:

```ts
import { resolveNetwork } from "@sorokit/core";

const result = resolveNetwork("testnet", {
  horizonUrl: "https://my-horizon.example.com",
});

if (result.status === "error") {
  // code    === "INVALID_NETWORK"
  // message names the field and states the URL rule
  console.error(result.error.message);
}
```

Error messages from `resolveNetwork` use `INVALID_NETWORK` and follow the same field-naming and sanitization rules.
