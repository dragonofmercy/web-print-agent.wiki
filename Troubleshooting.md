# Troubleshooting

The first stop for any issue is the log folder: **right-click the tray icon → Open logs**, or browse to `%APPDATA%\PrintAgent\logs\`. Logs are daily-rotated plain text and rarely exceed a few MB.

## Agent not listening

**Symptom:** the tray menu shows *"Web Print Agent is not running"*, or the icon is missing entirely.

Checks:

- Open the latest log file in `%APPDATA%\PrintAgent\logs\`. A line like `Failed to bind any port in [8443..8447]` means every port is already taken (another instance? a corporate VPN?). Edit `appsettings.json` to add ports or stop the conflicting process.
- A `Bootstrap_FailedToStart` MessageBox at launch usually points to a permission or filesystem issue (read the body — it includes the underlying exception).
- If the icon is gone and no log line was added in the last minute, the process probably crashed. Relaunch from the Start menu shortcut and watch the new log.

## Browser cannot reach `wss://127.0.0.1`

**Symptom:** the browser console shows `WebSocket connection to 'wss://127.0.0.1:8443/ws' failed`.

Checks:

- The page must be served over `https://`. Browsers refuse `wss://` from `http://` pages (mixed content).
- The agent's certificate must be trusted. On a healthy install, the install-time prompt added it to your **Trusted Root Certification Authorities** store. Open `certmgr.msc` → *Trusted Root* → *Certificates* and look for an entry with `CN=localhost` and a `PrintAgent`-related description. If missing, delete `%APPDATA%\PrintAgent\cert.pfx` and relaunch the agent — it will regenerate and re-prompt for trust.
- The agent must actually be listening. Confirm via the **Status…** menu item.

## Pairing prompt never appears

The agent only shows the prompt for the **`Origin` header that the browser sends on the WebSocket upgrade**.

- If the page is in an `<iframe>`, the origin reported is the iframe's origin, not the parent's.
- Some HTTP libraries (curl, Postman pre-1.5) do not send an `Origin` header at all — these fail with `OriginNotAuthorized` and never trigger a prompt. Use a real browser to seed the allowlist.
- Once an origin has been **refused**, every subsequent connection within `PairingRefusalCooldownMinutes` (default: 5 min) returns `OriginNotAuthorized` *without* a prompt. Wait it out, or remove the cooldown by deleting the entry from the *Authorized origins* window and reconnecting (the cooldown is in-memory; a fresh agent restart also clears it).

## `OriginNotAuthorized` on every call

If `agent.hello` returns this error and you never saw a prompt, the agent has classified the origin as ineligible:

- HTTP origin and `AllowInsecureOrigins` is `false` (the default). Either serve the page over HTTPS or flip `AllowInsecureOrigins` to `true` in `appsettings.json` (local dev only).
- The origin is on cooldown — see above.
- The origin string is malformed (no scheme, or non-HTTP scheme). Open the browser dev tools → Network → the WebSocket upgrade request → check the `Origin` header.

## Print job stuck in `Submitted`

A job stays in `Submitted` until the agent's worker thread picks it up. If it stays there for more than a few seconds:

- Check the log for a `SumatraPDF.exe` extraction warning. Without the binary, no job can run. Reinstall to restore `%APPDATA%\PrintAgent\bin\SumatraPDF.exe`.
- The agent serializes jobs per printer; a previous job that hung the print spooler will block the queue. Cancel the stuck job from the Windows printer queue.

## Print job goes to `Failed`

The `event.error` (in `job.statusChanged`) and the `error.data` field of the JSON-RPC response carry SumatraPDF's stderr. Common causes:

- `PrinterNotFound` — printer was removed/renamed between `getLocalPrinters` and `print`.
- `Printer offline` — physical printer is unreachable. The job is marked `Failed`; retry once the printer is back online.
- `Cannot decode PDF` — the `pdfBase64` was valid base64 but not a valid PDF.

## Network printers report odd status

Network printers that do not expose detailed WMI queries are reported as `Available` rather than a specific state. This is intentional — the alternative was `Unknown`, which clients tended to display as scary text. Trust the OS print queue for ground truth.

## Reporting an issue

If you need to file an issue, the most useful artifacts are:

1. The log file from `%APPDATA%\PrintAgent\logs\` covering the time of the problem.
2. The browser console output and the WebSocket frames from the dev tools Network panel.
3. Your `appsettings.json` (with `AllowInsecureOrigins` clearly noted).

File at <https://github.com/dragonofmercy/web-print-agent/issues>.
