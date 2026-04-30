# JavaScript Client

The repository ships a standalone TypeScript client at `client/dist/printagent-client.js` (ESM bundle) plus its `.d.ts`. Both are committed so you can copy them directly into a project without running `npm run build`.

## Installation in a web app

Copy the two files into your project, e.g. `src/lib/`:

```
src/lib/printagent-client.js
src/lib/printagent-client.d.ts
```

Import the `PrintAgent` class:

```ts
import { PrintAgent } from '@/lib/printagent-client'
```

The client has no runtime dependencies. It expects a browser environment with `WebSocket`.

> **Page must be HTTPS.** The agent rejects `http://` origins by default (mixed-content rules also forbid `wss://` from `http://` pages). Serve your app over `https://` — a local self-signed `https://*.dev.localhost` works fine in dev.

## Quick start

```ts
import { PrintAgent } from '@/lib/printagent-client'

const pa = new PrintAgent()
const hello = await pa.connect()
// User sees the pairing prompt the first time. After clicking Allow,
// `connect()` resolves with { agentVersion, capabilities, jobEventsSupported }.

const printers = await pa.getLocalPrinters()
const myPrinter = printers.find(p => p.isDefault) ?? printers[0]

const { jobId } = await pa.print({
    printerName: myPrinter.name,
    pdfBase64: await fileToBase64(pdfFile),
    options: { copies: 1, paperSize: 'A4', orientation: 'portrait' }
})

pa.on('job.statusChanged', (event) => {
    if (event.jobId === jobId) console.log(event.status)
})
```

## Constructor options

```ts
new PrintAgent({
    portRange?:               [8443, 8444, 8445, 8446, 8447],
    handshakeTimeoutMs?:      30_000,
    reconnectInitialDelayMs?: 1_000,
    reconnectMaxDelayMs?:     30_000,
    clientVersion?:           '0.1.0',
})
```

The defaults work in every supported configuration; override only if you have changed the agent's `PortRange` in `appsettings.json`.

## API

### `connect(): Promise<AgentHelloResult>`

Opens the WebSocket on the first reachable port from `portRange`, then sends `agent.hello`. Resolves with:

```ts
interface AgentHelloResult {
    agentVersion: string;
    capabilities: string[];           // e.g. ["job-events", "paper-sizes"]
    jobEventsSupported: boolean;
}
```

Rejects if no port is reachable, the handshake times out, or the user refuses (or times out) the pairing prompt — the rejection carries an `RpcError` with `code === -32000` (OriginNotAuthorized).

### `getLocalPrinters(): Promise<PrinterInfo[]>`

```ts
interface PrinterInfo {
    name: string;
    isDefault: boolean;
    status: string;        // "Available", "Offline", "Paper Out", ...
    paperSizes: string[];  // e.g. ["A4", "Letter", "A5"]
}
```

The list is fresh — it queries Windows on every call.

### `print(req: PrintRequest): Promise<{ jobId: string }>`

```ts
interface PrintRequest {
    printerName: string;
    pdfBase64: string;
    options?: PrintOptions;
}

interface PrintOptions {
    copies?: number;                              // default 1
    paperSize?: string;                           // default: printer's preferred size
    color?: boolean;                              // default true (false = monochrome)
    orientation?: 'portrait' | 'landscape';       // default: PDF's native orientation
}
```

Resolves immediately with a `jobId` after the agent has accepted the request. The actual print happens asynchronously — listen to `job.statusChanged` to follow it.

### `getJobStatus(jobId): Promise<{ status, error? }>`

Pull-based alternative to the event stream. Returns the current status of a job:

```ts
type JobStatus = 'Submitted' | 'Printing' | 'Completed' | 'Failed';
```

If the job failed, `error` carries a short human-readable message.

### Events: `pa.on(name, listener)`

| Event | Payload |
|-------|---------|
| `'job.statusChanged'` | `{ jobId, status, error? }` |
| `'printers.changed'`  | `null` (notification — re-query `getLocalPrinters` if you cache the list) |
| `'open'`              | `AgentHelloResult` (fires on every successful (re)connect) |
| `'close'`             | `null` (fires when the WebSocket closes; the client will reconnect with exponential backoff) |

## Reconnect behavior

If the connection drops (agent quits, network blip, machine sleep), the client schedules a reconnect with delays starting at `reconnectInitialDelayMs` and doubling up to `reconnectMaxDelayMs`. On a successful reconnect, the client re-runs `agent.hello` and emits `'open'` — but **the pending `Promise`s from before the disconnect are not retried**; they will reject with `'Not connected'` and your code is responsible for resubmitting if needed.

## Error handling

All RPC errors come back as `RpcError` instances with a numeric `code`:

```ts
import { RpcError } from '@/lib/printagent-client'

try {
    await pa.print({ ... })
} catch (e) {
    if (e instanceof RpcError && e.code === -32001) {
        // PrinterNotFound — printer was removed or renamed
    }
}
```

See [JSON-RPC Protocol](JSON-RPC-Protocol#error-codes) for the full code table.
