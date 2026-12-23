# Configuration

Start with Windows and automatic updates are in the settings of the panel. Everything else has a default value, which an optional file can change.

## appsettings.json

The setup does not create this file. To change a default, create `appsettings.json` in the folder of the agent, `%LOCALAPPDATA%\Programs\PrintAgent`, with the keys you need. For example:

```json
{
  "PrintAgent": {
    "Language": "fr",
    "MaxRunSeconds": 120
  }
}
```

| Key | Type | Default | Effect |
|-----|------|---------|--------|
| `PortRange` | `int[]` | `[8443, 8444, 8445, 8446, 8447]` | Ports to try, in order. The agent listens on the first free one. The clients must use the same list. |
| `MaxMessageBytes` | `int` | `20971520` (20 MiB) | Largest WebSocket message. A larger one closes the connection. Base64 adds a third to the size of a PDF, so the default accepts PDFs of about 15 MiB. |
| `MaxJobsPerConnection` | `int` | `5` | Prints waiting or running for one connection. Beyond that, `print` returns `RateLimited`. |
| `MaxQueuedJobs` | `int` | `100` | Length of the print queue, all sites together. When it is full, `print` waits for a place. |
| `MaxActiveConnections` | `int` | `32` | Open WebSocket connections. The next ones are refused with HTTP status 503. |
| `MaxRunSeconds` | `int` | `60` | Longest time for one print. SumatraPDF is then stopped and the print fails. |
| `PairingPromptTimeoutSeconds` | `int` | `60` | Without an answer within this time, the authorization is refused. |
| `PairingRefusalCooldownMinutes` | `int` | `5` | After a refusal, the site is refused without a prompt for this time. |
| `AllowInsecureOrigins` | `bool` | `false` | `true` also accepts `http://` sites, which still need an authorization. **For local development only.** |
| `LogLevel` | `string` | `"Information"` | `Verbose`, `Debug`, `Information`, `Warning`, `Error` or `Fatal`. `Verbose` is the same as `Debug`. |
| `Language` | `string` | `"auto"` | `"en"` or `"fr"`, also with a region (`"fr-CH"`). `"auto"` or another value follows Windows. |
| `UpdateCheckIntervalHours` | `int` | `6` | Time between two checks for updates. |
| `UpdateInitialDelaySeconds` | `int` | `30` | Time between the start of the agent and the first check. |

Key names are case-sensitive. Unknown keys are ignored, including `UpdateRepoUrl` and `UpdateAllowPrerelease` of version 0.1.x. A key left out keeps its default.

The file is read when the agent starts: after a change, choose **Quit** in the menu of the tray icon, then launch the agent again. If the file is invalid, for example because of a missing comma or a wrong type, the agent ignores all of it and writes a warning in the logs.

Updates keep this file. Uninstalling deletes it.

## Data of the agent

The agent keeps its data in `%APPDATA%\PrintAgent`:

| File or folder | Contents |
|----------------|----------|
| `config.json` | The settings below. |
| `config.json.bad` | A copy of `config.json`, made when the agent could not read its contents and had to start from the defaults. |
| `cert.der` | The certificate for `localhost`. If you delete it, the agent creates another one at its next start. |
| `key.dpapi` | The private key of the certificate, encrypted for your Windows user. |
| `logs\` | One text file per day. The last 14 are kept. |

`config.json` holds:

| Key | Contents |
|-----|----------|
| `AllowedOrigins` | The authorized sites. |
| `AutoUpdate` | Automatic updates, `true` by default. The same setting as in the panel. |
| `CertThumbprint` | The certificate in use. |
| `StaleCertThumbprints` | Old certificates that Windows still trusts, which the agent tries to remove at each start. |
| `LastUpdateAttempt` | The last version installed without a click. It is tried only once. |

Use the panel to change the sites and the automatic updates. If you edit the file by hand, quit the agent first, and leave the two certificate keys alone: the agent needs them to remove its certificates when you uninstall it.

Downloaded updates are in `%LOCALAPPDATA%\PrintAgent\updates`.
