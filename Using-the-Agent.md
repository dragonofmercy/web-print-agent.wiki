# Using the Agent

The agent runs in the notification area. It starts without a window.

## The tray icon

A click on the icon opens the panel. Launching the agent again from the Start menu does the same. Closing the panel leaves the agent running.

A right-click opens a menu:

| Item | Effect |
|------|--------|
| **Open** | Opens the panel. |
| **Check for updates** | Opens the Status page and looks for a new version. |
| **Open logs** | Opens the folder of the logs, `%APPDATA%\PrintAgent\logs`. |
| **Quit** | Stops the agent, after the prints in progress (20 seconds at most). |

## The panel

- **Status** shows the listening address, the version and the updates. Below, the latest prints have their time, site, printer and result, with the error of a failed one. The list holds the last 50 prints since the agent started. It is not saved.
- **Printers** shows each installed printer, its state and which one is the default. **Test page** prints a page on it.
- **Authorized sites** lists the sites that can print. **Remove** takes one away, **Remove all** takes them all away, both after a confirmation. It takes effect at once, even if the page is connected. Prints that are already queued still come out. The site has to ask again to print.
- **Settings** has **Start with Windows** (off by default), **Automatic updates** (on by default), the logs and the version. **About** has links to the repository and the releases. A click on the name of the agent, at the top left of the panel, opens it too.

The panel is in English or French, like Windows. It is always light, even when Windows uses its dark theme.

## The authorization prompt

The first time a site connects (scheme, host and port, for example `https://app.example.com`), Windows shows this question:

> Allow this site to print?
>
> "https://app.example.com" is requesting access to your local printers.

- **Allow** adds the site to the authorized sites. It does not ask again until you remove it.
- **Refuse** rejects it. The site is then refused without a prompt for 5 minutes, so that a page cannot keep asking.

Without an answer, the request is refused after 60 seconds. Both durations can be changed: see [Configuration](Configuration).

## Notifications

A Windows notification appears when a print fails, with the printer and the error, and when an update is ready.

## Your documents

Each PDF is written to your temporary folder, printed by SumatraPDF, then deleted. If the agent stopped before it could delete one, it does so at a later start, once the file is 24 hours old. The list of the prints and the logs never contain the document.

The agent sends no statistics. It only contacts GitHub, to look for updates.
