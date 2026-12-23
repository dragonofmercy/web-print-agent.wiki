# JSON-RPC Protocol

This page describes the messages, to write a client in any language. The [JavaScript client](JavaScript-Client) is a thin layer over them.

## Transport

- WebSocket over TLS: `wss://127.0.0.1:<port>/ws`.
- Ports: `8443, 8444, 8445, 8446, 8447` by default. The agent listens on the first free one, so try them in order.
- Certificate: self-signed, `CN=localhost`, valid for `localhost` and `127.0.0.1`, trusted by the Windows user once accepted at the first start of the agent.
- Each text message is one JSON object in UTF-8. Batches (arrays) are not supported. A message larger than `MaxMessageBytes` (20 MiB by default) closes the connection with code 1009.
- The agent sends a WebSocket ping every 30 seconds.

The agent checks the `Origin` header before it accepts the WebSocket:

| HTTP status | When |
|-------------|------|
| 400 | The request is not a WebSocket upgrade. |
| 403 | No `Origin` header, an invalid one, or an `http://` one while `AllowInsecureOrigins` is `false`. |
| 429 | The site is not authorized yet and already has 4 open connections. |
| 503 | `MaxActiveConnections` connections (32 by default) are already open. |

## Messages

The messages follow [JSON-RPC 2.0](https://www.jsonrpc.org/specification). The agent handles the requests of a connection one after the other.

### Request (client to agent)

```json
{ "jsonrpc": "2.0", "id": 1, "method": "getLocalPrinters", "params": {} }
```

### Response (agent to client)

```json
{ "jsonrpc": "2.0", "id": 1, "result": [] }
```

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32001, "message": "Printer 'HP LaserJet' is not installed." } }
```

### Notification (agent to client, without `id`)

```json
{ "jsonrpc": "2.0", "method": "job.statusChanged", "params": { "jobId": "f4c2c5a1-...", "status": "Completed" } }
```

## Handshake: `agent.hello`

Call `agent.hello` first. If the site is not authorized yet, the agent shows the authorization prompt and answers once the user has decided, or after 60 seconds. Until then, the other methods return `OriginNotAuthorized`.

**Request:**

```json
{ "jsonrpc": "2.0", "id": 1, "method": "agent.hello", "params": { "clientVersion": "0.2.0" } }
```

**Result:**

```json
{
  "agentVersion": "0.2.0",
  "capabilities": ["getLocalPrinters", "print", "getJobStatus"],
  "jobEventsSupported": true
}
```

If the user refuses or does not answer:

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32000, "message": "OriginNotAuthorized" } }
```

The site then gets the same error without a prompt for 5 minutes. A site removed from the authorized sites gets it too, on its next request.

## Methods

### `getLocalPrinters`

**Params:** none.

**Result:**

```json
[
  {
    "name": "HP LaserJet Pro M404n",
    "isDefault": true,
    "status": "Idle",
    "paperSizes": ["A4", "Letter", "A5"],
    "bins": ["Tray 1", "Tray 2"]
  }
]
```

`status` is one of:

| Status | Meaning |
|--------|---------|
| `Idle` | Ready. |
| `Printing` | Printing. |
| `Warmup` | Warming up. |
| `Stopped Printing` | Paused. |
| `Offline` | Offline. |
| `Available` | The state cannot be read, for example when a print server does not answer. |
| `Unknown` | Another state, such as an error or a lack of paper. |

`paperSizes` and `bins` come from the driver and can be empty. `bins` exists since 0.2.0.

### `print`

**Params:**

```json
{
  "printerName": "HP LaserJet Pro M404n",
  "pdfBase64": "JVBERi0xLjQKJ...",
  "options": {
    "copies": 1,
    "paperSize": "A4",
    "color": true,
    "orientation": "portrait",
    "duplex": "long",
    "bin": "Tray 2",
    "pages": "1-3,5",
    "scale": "noscale"
  }
}
```

`options` and each of its fields are optional:

| Option | Values | Default |
|--------|--------|---------|
| `copies` | A whole number. Below 1 counts as 1. | `1` |
| `paperSize` | A name of `paperSizes`. | Chosen by the printer |
| `color` | `true`, or `false` for monochrome. | `true` |
| `orientation` | `portrait`, `landscape`. Another value is ignored. | Chosen by the print engine |
| `duplex` | `none` (single-sided), `long` or `short` (the edge the pages turn on). | Setting of the printer |
| `bin` | A name of `bins`, or the number the driver gives the tray. | Setting of the printer |
| `pages` | Pages from 1 to 99999 and ranges, separated by commas without spaces. 64 characters at most. | All the pages |
| `scale` | `fit` (to the paper), `shrink` (only pages that are too large), `noscale` (real size). | Chosen by the print engine |

`paperSize` and `bin` accept 1 to 64 characters, accents and no-break spaces included: send the name exactly as `getLocalPrinters` returns it. Commas, semicolons, control characters and a leading `-` are refused, so a paper size or a tray whose name has a comma or a semicolon cannot be used by name. Such a tray can still be chosen by the number its driver gives it (`DC_BINS` in the Windows function `DeviceCapabilities`). An invalid option is refused with `InvalidParams`, except `orientation`.

`duplex`, `bin`, `pages` and `scale` exist since 0.2.0. Older agents ignore them.

**Result:**

```json
{ "jobId": "f4c2c5a1-..." }
```

The answer comes before the document is printed. Follow it with `job.statusChanged` or `getJobStatus`.

### `getJobStatus`

**Params:**

```json
{ "jobId": "f4c2c5a1-..." }
```

**Result:**

```json
{ "status": "Failed", "error": "timed out after 60s." }
```

`status` is `Submitted`, `Printing`, `Completed` or `Failed`. `error` is there only for a failed job.

The agent remembers the last 200 finished jobs until it quits, also after the connection closes. For an older job, it returns `JobNotFound`.

## Notifications

### `job.statusChanged`

```json
{ "jsonrpc": "2.0", "method": "job.statusChanged", "params": { "jobId": "f4c2c5a1-...", "status": "Printing" } }
```

Sent for each change: `Submitted`, `Printing`, then `Completed` or `Failed`, with `error` for a failure. Only the connection that sent the job gets it. The first one can arrive before the answer to `print`.

### `printers.changed`

```json
{ "jsonrpc": "2.0", "method": "printers.changed", "params": {} }
```

Sent to all the authorized connections when a printer is added or removed, or when the default printer changes. The agent checks every 2 seconds. A change of `status` alone is not notified.

## Error codes

| Code | Name | When |
|------|------|------|
| `-32600` | InvalidRequest | The message is not a JSON object, or has no `method`. |
| `-32601` | MethodNotFound | Unknown `method`. |
| `-32602` | InvalidParams | Missing or invalid parameter, invalid base64, or not a PDF. The message says which. |
| `-32603` | InternalError | The agent failed to handle the request. The logs have the details. |
| `-32000` | OriginNotAuthorized | The site is not authorized, or was refused. |
| `-32001` | PrinterNotFound | `printerName` is not an installed printer. |
| `-32004` | JobNotFound | Unknown or forgotten `jobId`. |
| `-32005` | RateLimited | The connection has `MaxJobsPerConnection` jobs waiting or running (5 by default). |

`-32002` and `-32003` are reserved and never sent. A print that fails is not an error of `print`: the job ends in `Failed`.

## Limits

- One document is printed at a time, for all the sites and printers.
- Several sites can have a prompt on screen at the same time, but each site has only one, shared by its connections. While three prompts are open, a new site is refused at once with `OriginNotAuthorized`, and can ask again later without the 5 minutes of refusal.
- Each print takes 60 seconds at most (`MaxRunSeconds`).

The number of connections, the size of the messages and the times can be changed: see [Configuration](Configuration).
