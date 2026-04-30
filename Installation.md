# Installation

Web Print Agent is a per-user Windows application. Installation does not require admin elevation.

## Requirements

- Windows 10 or 11, x64
- ~100 MB of free disk space (the agent ships its own .NET runtime and a vendored copy of SumatraPDF)
- A modern browser (any Chromium- or Firefox-based browser is fine) for the web pages that will talk to the agent

## Install

1. Download `PrintAgentSetup.exe` from the [Releases page](https://github.com/dragonofmercy/web-print-agent/releases).
2. Run it. The Velopack installer extracts files under `%LOCALAPPDATA%\PrintAgent\` and launches the agent automatically.
3. The first time the agent starts, it generates a self-signed certificate (`CN=localhost`) and asks Windows to add it to your **Trusted Root Certification Authorities** store. You will see a Windows security prompt — click **Yes**. Without this step, browsers will refuse to open `wss://127.0.0.1`.
4. The tray icon appears in the notification area. The agent is now listening on the first free port in `8443-8447`.

A startup shortcut is also created in your Startup folder, so the agent launches automatically with each Windows session.

## First-run sanity check

Right-click the tray icon and choose **Status…**. You should see something like:

> Web Print Agent is listening on wss://127.0.0.1:8443

If you get **Web Print Agent is not running** instead, see [Troubleshooting](Troubleshooting#agent-not-listening).

## Updating

Updates are delivered via Velopack's release feed. The agent does not auto-update by default; download a newer `PrintAgentSetup.exe` from Releases and run it. Velopack handles the in-place upgrade.

## Uninstall

Open **Settings > Apps > Installed apps**, find **Web Print Agent** (Publisher: *DragonOfMercy*), click **Uninstall**.

The uninstaller:

- Removes the application files from `%LOCALAPPDATA%\PrintAgent\`
- Removes the startup shortcut
- Removes the self-signed certificate from your Trusted Root store
- Leaves your `%APPDATA%\PrintAgent\` folder in place (logs, authorized-origins list, certificate file). Delete it manually if you want a clean slate.
