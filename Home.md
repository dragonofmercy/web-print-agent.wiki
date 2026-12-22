# Web Print Agent

A Windows tray agent that exposes a `wss://` JSON-RPC API on `localhost`, so that the web pages you authorize can list the local printers and print PDFs without the browser dialog.

```mermaid
flowchart LR
    subgraph browser["Browser"]
        page["Web page<br/>https://app.example.com"]
        client["printagent-client.js"]
        page -->|"getLocalPrinters(), print()"| client
    end

    subgraph desktop["Windows desktop"]
        agent["PrintAgent.exe<br/>TLS WebSocket server"]
        prompt{"Site allowed<br/>by the user?"}
        sumatra["SumatraPDF<br/>silent printing"]
        printer[("Printer")]
        agent --> prompt
        prompt -->|"yes"| sumatra
        sumatra --> printer
    end

    client <-->|"wss://127.0.0.1:8443<br/>JSON-RPC"| agent
    prompt -.->|"no: error -32000"| client
```

## Pages

- [Installation](Installation) and [Using the Agent](Using-the-Agent), to install the agent on a computer and use it.
- [JavaScript Client](JavaScript-Client), to print from a web application. [JSON-RPC Protocol](JSON-RPC-Protocol) describes the messages, for a client in another language.
- [Configuration](Configuration), to change the behavior of the agent.
- [Troubleshooting](Troubleshooting), when something does not work.

This wiki describes version 0.2.0 and later. Versions 0.1.x were a .NET application with another installer: see [Installation](Installation#coming-from-01x) before you replace one.

## How it works

1. The user installs the agent. At its first start it creates a certificate for `localhost` and asks Windows to trust it, so that browsers accept `wss://127.0.0.1`.
2. A web page imports the TypeScript client and calls `connect()`. The first time a site connects, the agent asks the user to allow or refuse it.
3. An allowed site can list the printers, print PDFs and receive events (`job.statusChanged`, `printers.changed`).

## Source

Repository: <https://github.com/dragonofmercy/web-print-agent>. License: MIT.
