# Web Print Agent

A Windows tray agent (.NET 8) that exposes a `wss://` JSON-RPC API on `localhost`, so paired HTTPS web pages can list local printers and silent-print PDFs without going through the browser dialog.

```
+------------------------------------+         +-----------------------------------+
|  Web page (https://app.example.com)|         |  Windows desktop                  |
|                                    |         |                                   |
|  await pa.getLocalPrinters()       | <-----> |  PrintAgent.exe (system tray)     |
|  await pa.print({ pdfBase64, ... })|  wss:// |    Kestrel + self-signed cert     |
|                                    |  127.   |    Origin pairing prompt          |
|  printagent-client.js              |  0.0.1: |    SumatraPDF (silent printing)   |
+------------------------------------+  8443+  +-----------------------------------+
```

## Who is this wiki for?

- **End users** installing the agent on a workstation: see [Installation](Installation) and [Using the Agent](Using-the-Agent).
- **Web developers** integrating the agent into a web application: see [JavaScript Client](JavaScript-Client). For non-JavaScript clients (or to understand the wire protocol), see [JSON-RPC Protocol](JSON-RPC-Protocol).
- **System administrators** customizing behavior: see [Configuration](Configuration).
- **Anyone hitting an issue**: see [Troubleshooting](Troubleshooting).

## How it works in three steps

1. The user installs the agent once. A self-signed certificate is added to the user's *Trusted Root* store so browsers accept `wss://localhost`.
2. A web page imports the bundled TypeScript client and calls `connect()`. The first time a given origin connects, the agent shows a Windows prompt asking the user to authorize that origin.
3. Once paired, the page can list installed printers, send PDF jobs, and receive asynchronous events (`job.statusChanged`, `printers.changed`).

## Source

Repository: <https://github.com/dragonofmercy/web-print-agent>. License: MIT.
