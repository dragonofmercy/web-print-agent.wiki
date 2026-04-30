# JSON-RPC Protocol

This page documents the wire protocol so you can implement a client in any language. The bundled JavaScript client is a thin wrapper over what is described here.

## Transport

- WebSocket over TLS: `wss://127.0.0.1:<port>/ws`
- Default port range: `8443, 8444, 8445, 8446, 8447`. The agent binds the first free port; clients should try them in order until one accepts the connection.
- TLS: self-signed certificate `CN=localhost` with SAN `localhost, 127.0.0.1`. The certificate is added to the user's Trusted Root store at install time, so a standard browser accepts it.
- Frames: each message is a single JSON object encoded as UTF-8 text. No batching, no binary frames.
- Origin check: the agent reads the `Origin` HTTP header from the upgrade request. Connections from `http://` are refused unless `AllowInsecureOrigins` is `true` in `appsettings.json`.

## Message shapes

Three message types, all aligned with [JSON-RPC 2.0](https://www.jsonrpc.org/specification):

### Request (client → agent)

```json
{ "jsonrpc": "2.0", "id": 1, "method": "getLocalPrinters", "params": {} }
```

### Response (agent → client)

```json
{ "jsonrpc": "2.0", "id": 1, "result": [ ... ] }
```

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32001, "message": "PrinterNotFound" } }
```

### Notification (agent → client, no `id`, no response)

```json
{ "jsonrpc": "2.0", "method": "job.statusChanged", "params": { "jobId": "...", "status": "Completed" } }
```

## Handshake: `agent.hello`

Every connection must start with `agent.hello`. Until it succeeds, every other method call returns `OriginNotAuthorized`. This is also the trigger for the pairing prompt: if the origin is not in the allowlist, the agent shows a Windows dialog, waits for the user's decision (or a timeout), and either completes or rejects this call.

**Request:**

```json
{ "jsonrpc": "2.0", "id": 1, "method": "agent.hello",
  "params": { "clientVersion": "0.1.0" } }
```

**Result:**

```json
{
  "agentVersion": "0.1.0",
  "capabilities": ["job-events", "paper-sizes"],
  "jobEventsSupported": true
}
```

If the user clicks **Refuse** (or the prompt times out), the response is:

```json
{ "jsonrpc": "2.0", "id": 1,
  "error": { "code": -32000, "message": "OriginNotAuthorized" } }
```

The agent then enforces a per-origin cooldown (default: 5 minutes) during which the same origin gets the same error without the prompt.

## Methods

### `getLocalPrinters`

**Params:** `{}` (none)

**Result:**

```json
[
  {
    "name": "HP LaserJet Pro M404n",
    "isDefault": true,
    "status": "Available",
    "paperSizes": ["A4", "Letter", "A5", "Envelope #10"]
  }
]
```

`status` is one of: `Available`, `Offline`, `Paper Out`, `Paper Jam`, `Out of Toner`, `Door Open`, `Stopped`, `Other`. (Network printers that do not expose detailed WMI status fall back to `Available`.)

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
    "orientation": "portrait"
  }
}
```

`options` is optional. All four sub-fields are optional and default to: `copies = 1`, `paperSize` = printer's preferred size, `color = true`, `orientation` = the PDF's native orientation. `orientation` accepts `"portrait"` or `"landscape"`.

**Result:**

```json
{ "jobId": "f4c2c5a1-..." }
```

The print itself happens asynchronously. Subscribe to `job.statusChanged` to follow it, or poll `getJobStatus`.

The maximum PDF size is `MaxMessageBytes` from the agent config (default: 20 MiB). Sending a larger payload returns `InvalidParams`.

### `getJobStatus`

**Params:**

```json
{ "jobId": "f4c2c5a1-..." }
```

**Result:**

```json
{ "status": "Completed" }
```

```json
{ "status": "Failed", "error": "Printer offline." }
```

`status` is one of: `Submitted`, `Printing`, `Completed`, `Failed`.

The agent retains job records for the lifetime of the connection. Once the WebSocket closes, the agent forgets them and `getJobStatus` returns `JobNotFound`.

## Notifications

These are pushed by the agent without an `id`; clients should not respond.

### `job.statusChanged`

```json
{
  "jsonrpc": "2.0",
  "method": "job.statusChanged",
  "params": { "jobId": "f4c2c5a1-...", "status": "Printing" }
}
```

Sent each time a job transitions through `Submitted → Printing → Completed`/`Failed`. On `Failed`, `params.error` carries a short message.

Only jobs submitted on the same connection emit events to that connection. (A different page on the same origin receives nothing.)

### `printers.changed`

```json
{ "jsonrpc": "2.0", "method": "printers.changed", "params": null }
```

Fired when Windows reports a change in the installed-printer list. Re-call `getLocalPrinters` if you cache it.

## Error codes

| Code     | Name                  | When |
|----------|-----------------------|------|
| `-32600` | InvalidRequest        | Malformed JSON-RPC envelope. |
| `-32601` | MethodNotFound        | Unknown `method`. |
| `-32602` | InvalidParams         | Missing or wrong-typed parameter. Also returned for oversized PDFs. |
| `-32000` | OriginNotAuthorized   | Pre-`agent.hello`, or user refused / timed out the pairing prompt. |
| `-32001` | PrinterNotFound       | `printerName` does not match any installed printer. |
| `-32002` | PdfDecodeFailed       | `pdfBase64` could not be base64-decoded. |
| `-32003` | PrintEngineFailed     | SumatraPDF returned a non-zero exit code. The `error.data` field, when present, carries stderr. |
| `-32004` | JobNotFound           | `getJobStatus` for an unknown or expired `jobId`. |
| `-32005` | RateLimited           | More than `MaxJobsPerConnection` jobs in flight on this connection. |

## Connection limits

- One pairing prompt at a time, agent-wide. Concurrent prompts are queued.
- `MaxJobsPerConnection` (default: 5) — hard cap on jobs that have not yet reached `Completed`/`Failed` on a single connection.
- No global concurrency cap. Multiple paired pages can print in parallel; the OS print spooler serializes per-printer.
