# Installation

Web Print Agent is installed for the current Windows user, without administrator rights.

## Requirements

- Windows 10 or 11, x64
- About 40 MB of free disk space
- A recent browser

## Coming from 0.1.x

**Uninstall 0.1.x before installing 0.2.0.** Versions 0.1.x used another installer and do not update to 0.2.0 by themselves. Their uninstaller deletes `%APPDATA%\PrintAgent`, which the new version also uses: in the other order, it would remove the authorized sites and the certificate of the new version.

Your sites are not carried over. Each one asks for its authorization again.

## Install

1. Download `PrintAgent-<version>-setup.exe` from the [releases page](https://github.com/dragonofmercy/web-print-agent/releases/latest).
2. Run it. The files go to `%LOCALAPPDATA%\Programs\PrintAgent`, and a shortcut to the Start menu. The last page offers to launch the agent.
3. At its first start, the agent creates a certificate for `localhost` and Windows asks whether to trust it. Answer **Yes**: without it, browsers refuse to connect to `wss://127.0.0.1`. If you answer No, Windows asks again at the next start.
4. The icon appears in the notification area. Click it to open the panel: the Status page shows the listening address, for example `wss://127.0.0.1:8443`.

The setup is not signed with an Authenticode certificate, so SmartScreen can warn about an unknown publisher and an antivirus can flag it by mistake. Download it from the releases page only.

The agent does not start with Windows by default. You can turn it on in the settings of the panel.

For an unattended installation, run the setup with `/S`. It starts the agent again if it was running. Otherwise it does not start it, and the certificate question appears at the first start.

## Updates

An installed agent looks for a new version 30 seconds after it starts, then every 6 hours. It downloads the setup, checks its signature and shows a notification. A click on the notification installs the update and restarts the agent. If you do not click it, the update is installed the next time the agent starts.

You can also use **Check for updates** in the menu of the tray icon, or run a newer setup by hand. The authorized sites and the settings are kept.

To stop the automatic updates, turn them off in the settings of the panel. **Check for updates** still works.

## Uninstall

Open **Settings > Apps > Installed apps** in Windows, find **Web Print Agent** and click **Uninstall**. For an unattended uninstallation, run `%LOCALAPPDATA%\Programs\PrintAgent\Uninstall.exe /S`.

This removes:

- the program, its shortcut and its `appsettings.json`
- the start with Windows
- the certificate, after a confirmation from Windows, which also appears in silent mode
- `%APPDATA%\PrintAgent`, with the authorized sites and the logs
- the downloaded updates
