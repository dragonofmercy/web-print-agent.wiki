# Troubleshooting

Start with the logs: choose **Open logs** in the menu of the tray icon, or open `%APPDATA%\PrintAgent\logs`. There is one text file per day.

## The agent does not start

- If Windows shows a message **Web Print Agent failed to start**, it holds the cause. `Could not bind any port in the configured range` means that all the ports from 8443 to 8447 are taken: close the other program, or change `PortRange` in [appsettings.json](Configuration).
- **PrintAgent is already running, but it does not answer**: end `PrintAgent.exe` in the Task Manager, then launch it again.
- If there is no icon, look in the hidden icons of the notification area. Launching the agent again from the Start menu opens its panel, even without an icon.
- An antivirus can remove `PrintAgent.exe` or `SumatraPDF.exe` by mistake. Check its history and install the agent again.

## The panel cannot be displayed

A Windows message gives the reason. The panel needs OpenGL, which can be missing in a virtual machine or a remote session. The agent keeps running and still prints.

## The browser cannot reach the agent

**Symptom:** the console of the browser shows `WebSocket connection to 'wss://127.0.0.1:8443/ws' failed`, and `connect()` rejects with `Unable to reach PrintAgent on any port`.

- Check that the agent runs, and its address on the Status page of the panel.
- Chrome, Edge and Firefox can ask whether the site may access other apps and services on this device. Allow it, then try again. If it was blocked, click the icon at the left of the address of the site and change the permission. For a page in an `<iframe>`, see [Permission of the browser](JavaScript-Client#permission-of-the-browser).
- Open that address with `https://` in the browser, for example `https://127.0.0.1:8443/`. It must show `PrintAgent` without a certificate warning. If there is a warning, the certificate is not trusted: quit the agent, launch it again and answer **Yes** to Windows.
- If that does not help, quit the agent, delete `cert.der` in `%APPDATA%\PrintAgent` and launch it again. It creates a new certificate, and Windows asks whether to remove the old one and trust the new one.
- The agent refuses the connection (HTTP status 403) if the page is served over `http://`, unless `AllowInsecureOrigins` is `true`, or if the client sends no `Origin` header, which is the case of most tools other than browsers.
- HTTP status 429 means that the site is not authorized yet and already has 4 open connections, for example in several tabs. Allow the site or close the other tabs.
- HTTP status 503 means that 32 connections are already open.

## The authorization prompt does not appear

- After a refusal or a prompt without an answer, the site is refused for 5 minutes without a prompt. Wait, or quit the agent and launch it again.
- Three prompts at most are open at the same time. Answer one of them, then connect again.
- For a page in an `<iframe>`, the site is the one of the iframe.
- The prompt opens above the other windows, on the computer where the agent runs.

## `OriginNotAuthorized`

The user refused the site, did not answer, or removed the site from the authorized sites. Call `agent.hello` again (`connect()` in the JavaScript client) to ask for the authorization.

## A print stays in `Submitted`

The agent prints one document at a time, for all the sites and printers together. The print waits for the ones before it. Each one takes 60 seconds at most (`MaxRunSeconds`).

## A print ends in `Failed`

The `error` field of the event and the panel show the reason. The most common ones:

- `timed out after 60s`: SumatraPDF did not finish. A dialog of the printer driver can wait for an answer, or the document is long: raise `MaxRunSeconds`.
- `PDF engine not found`: `SumatraPDF.exe` is missing beside `PrintAgent.exe`. Install the agent again.
- Any other text comes from SumatraPDF, for example when the file is damaged or the printer refuses it.

`Completed` means that Windows accepted the document. A printer that runs out of paper afterwards shows it in the Windows print queue only.

## `print` is refused

- Code -32001: the printer name is not the exact name of an installed printer. Upper and lower case do not matter.
- Code -32602: a parameter is invalid, and the message says which one. See the [protocol](JSON-RPC-Protocol#print) for the accepted values.
- Code -32005: the connection already has 5 prints waiting or running.

## The state of a printer looks wrong

The state comes from the Windows spooler, and many drivers do not report it well. `Available` means that the print server of a network printer does not answer, `Unknown` that the state is none of those the agent knows, such as an error or a lack of paper. Printing is not blocked.

## An update does not install

- `Could not check for updates`: the logs give the reason. A copy that was not installed by the setup cannot update itself.
- `A print job is running. The update will be applied later.`: wait for the end of the print, then click **Install** on the Status page.
- An automatic installation is tried only once per version. If it failed, use **Check for updates**, then **Install**, or run the new setup by hand.

## Reporting an issue

Open an issue at <https://github.com/dragonofmercy/web-print-agent/issues> with the version of the agent, the log of the day, the errors of the browser console, and your `appsettings.json` if you have one. The logs can contain the names of your sites and printers: remove what you do not want to publish.
