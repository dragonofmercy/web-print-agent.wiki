# Using the Agent

Once installed, Web Print Agent sits silently in the notification area until a web page asks for printer access.

## The tray menu

Right-clicking the printer icon in the tray opens a small menu:

| Item | Effect |
|------|--------|
| **Status…** | Shows whether the agent is running and on which port (`wss://127.0.0.1:<port>`). |
| **Authorized origins…** | Opens the management window for the per-origin allowlist (see below). |
| **Open logs** | Opens `%APPDATA%\PrintAgent\logs\` in Explorer. Daily-rotated text files, useful when reporting an issue. |
| **Quit** | Stops the agent. The startup shortcut still launches it on next sign-in. |

## The pairing prompt

The first time a given web origin (scheme + host + port, e.g. `https://app.example.com`) calls `connect()`, the agent shows a centered Windows dialog:

> "https://app.example.com" is requesting access to your local printers.

Two buttons:

- **Allow** — the origin is added to the persistent allowlist; the connection proceeds.
- **Refuse** — the origin is rejected and put on a short cooldown (default: 5 minutes) so a malicious page cannot spam the prompt. During cooldown, every connection attempt from that origin is rejected without a prompt.

If you do not click anything, the prompt times out after 60 seconds (configurable) and the request is treated as refused.

A reused origin that has been allowed once never sees the prompt again until you remove it from the allowlist.

## Managing authorized origins

Right-click the tray icon → **Authorized origins…**

The window lists every origin you have allowed, in insertion order. Buttons:

- **Refresh** — re-reads the allowlist from disk (useful if you edited the file by hand).
- **Remove selected** — deletes one or more selected origins from the allowlist. They will see the pairing prompt again on their next connection.
- **Remove all** — clears the entire allowlist. Confirmation required.
- **Close** — closes the window. The tray icon stays.

The allowlist is stored at `%APPDATA%\PrintAgent\config.json`.

## What the agent does *not* do

- It does not show any UI during a print job. PDFs are sent silently to the chosen printer.
- It does not store the PDFs you print. Each job is written to `%TEMP%\printagent-<guid>.pdf`, sent to SumatraPDF, then deleted. Orphan temp files older than 24 hours are cleaned up at startup.
- It does not phone home, fetch updates automatically, or report telemetry.
