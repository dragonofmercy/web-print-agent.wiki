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

> **The page must be served over HTTPS.** The agent refuses `http://` sites by default. For local development, serve the page over HTTPS too, or set `AllowInsecureOrigins` in [appsettings.json](Configuration).

## Permission of the browser

Recent browsers ask the user before a site can reach a program on the same computer. Chrome does it for WebSockets since version 147, and Edge uses the same engine. Firefox has a similar permission. This question comes from the browser, in addition to the authorization prompt of the agent.

- The client waits 3 seconds for each port, so `connect()` can reject while the user reads the question. Call it again once the user has allowed the access, for example from a button.
- A page in an `<iframe>` from another site needs the permission of the page around it: `<iframe allow="loopback-network">`, or `allow="local-network-access"` before Chrome 145. With nested iframes, each one needs it.
- In a company, the policy `LoopbackNetworkAllowedForUrls` of [Chrome](https://chromeenterprise.google/policies/loopback-network-allowed-for-urls/) and [Edge](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/loopbacknetworkallowedforurls) allows chosen sites without the question.

## Quick start

```ts
import { PrintAgent } from '@/lib/printagent-client'

const pa = new PrintAgent()
const hello = await pa.connect()
// User sees the pairing prompt the first time. After clicking Allow,
// `connect()` resolves with { agentVersion, capabilities, jobEventsSupported }.

const printers = await pa.getLocalPrinters()
const myPrinter = printers.find(p => p.isDefault) ?? printers[0]

// Before print(): the first events can arrive before its answer.
pa.on('job.statusChanged', (event) => {
    console.log(event.jobId, event.status, event.error)
})

const { jobId } = await pa.print({
    printerName: myPrinter.name,
    pdfBase64: await fileToBase64(pdfFile),
    options: { copies: 1, paperSize: 'A4', orientation: 'portrait' }
})
```

## Constructor options

```ts
new PrintAgent({
    portRange?:               [8443, 8444, 8445, 8446, 8447],
    handshakeTimeoutMs?:      75_000,
    reconnectInitialDelayMs?: 1_000,
    reconnectMaxDelayMs?:     30_000,
    clientVersion?:           '1.0.0',
})
```

Change `portRange` only if you changed `PortRange` in the `appsettings.json` of the agent.

`handshakeTimeoutMs` is the longest wait for the answer to any request. The authorization prompt stays open for 60 seconds, so a lower value can make `connect()` reject while the user is still reading it.

## API

### `connect(): Promise<AgentHelloResult>`

Opens the WebSocket on the first reachable port from `portRange`, then sends `agent.hello`. Resolves with:

```ts
interface AgentHelloResult {
    agentVersion: string;
    capabilities: string[];           // ["getLocalPrinters", "print", "getJobStatus"]
    jobEventsSupported: boolean;
}
```

Rejects if no port answers, if the connection closes, if `handshakeTimeoutMs` elapses, or if the user refuses the site. In the last case the error is an `RpcError` with `code === -32000` (OriginNotAuthorized).

### `getLocalPrinters(): Promise<PrinterInfo[]>`

```ts
interface PrinterInfo {
    name: string;
    isDefault: boolean;
    status: string;        // "Idle", "Printing", "Offline", ...
    paperSizes: string[];  // e.g. ["A4", "Letter", "A5"]
    bins?: string[];       // paper trays, absent before agent 1.0.0
}
```

The agent asks Windows on every call.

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
    orientation?: 'portrait' | 'landscape';
    duplex?: 'none' | 'long' | 'short';           // the edge the pages turn on
    bin?: string;                                 // a name of PrinterInfo.bins, as is
    pages?: string;                               // e.g. "1-3,5"
    scale?: 'fit' | 'shrink' | 'noscale';         // noscale = real size, for labels
}
```

`duplex`, `bin`, `pages` and `scale` need agent 1.0.0 or later. An older agent ignores them, so check `agentVersion` when they matter. The [protocol page](JSON-RPC-Protocol#print) has the accepted values: a paper size or tray name with a comma or a semicolon, or longer than 64 characters, is refused. An invalid one rejects with code -32602.

Resolves with a `jobId` once the agent has accepted the request. The document is printed afterwards: listen to `job.statusChanged` to follow it, and add the listener before you call `print`.

```ts
// A label at its real size
await pa.print({ printerName: 'Label printer', pdfBase64, options: { scale: 'noscale' } })

// Pages 1 to 3, double-sided, from the second tray
await pa.print({ printerName, pdfBase64, options: { pages: '1-3', duplex: 'long', bin: 'Tray 2' } })
```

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
| `'printers.changed'`  | `{}` (call `getLocalPrinters()` again if you keep the list) |
| `'open'`              | `AgentHelloResult` (fires on every successful (re)connect) |
| `'close'`             | `null` (fires when the WebSocket closes; see below) |

## Reconnect behavior

When the connection closes, for example because the agent quits or installs an update, the client connects again after `reconnectInitialDelayMs`. While it cannot reach the agent, it tries again, and the delay doubles each time up to `reconnectMaxDelayMs`. Once connected, it calls `agent.hello`. If that succeeds, it emits `'open'` and the delay goes back to its first value. If the site is refused, the client does not ask again by itself as long as the connection stays open.

Only a connection that was opened once is retried. If `connect()` finds no agent, it rejects and the client does nothing more: call it again, for example from a button.

Requests that were waiting when the connection closed are not sent again. They reject at once with `Connection to PrintAgent closed`. A print among them may have been accepted by the agent, so do not send it again without asking the user. A new request rejects with `Not connected` until the connection is back.

## Error handling

All RPC errors come back as `RpcError` instances with a numeric `code`:

```ts
import { RpcError } from '@/lib/printagent-client'

try {
    await pa.print({ ... })
} catch (e) {
    if (e instanceof RpcError && e.code === -32001) {
        // PrinterNotFound: the printer was removed or renamed
    }
}
```

See [JSON-RPC Protocol](JSON-RPC-Protocol#error-codes) for the full code table.
