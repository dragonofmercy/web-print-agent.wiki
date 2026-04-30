# Configuration

The agent reads `appsettings.json` from its install directory at startup. The file is small and only the keys you want to override need to be present.

## Default file

```json
{
  "PrintAgent": {
    "PortRange": [8443, 8444, 8445, 8446, 8447],
    "MaxMessageBytes": 20971520,
    "MaxJobsPerConnection": 5,
    "PairingPromptTimeoutSeconds": 60,
    "PairingRefusalCooldownMinutes": 5,
    "AllowInsecureOrigins": false,
    "LogLevel": "Information",
    "Language": "auto"
  }
}
```

## Keys

| Key | Type | Default | Effect |
|-----|------|---------|--------|
| `PortRange` | `int[]` | `[8443..8447]` | Ordered list of TCP ports to try, in order, until one binds. Clients must use the same range. |
| `MaxMessageBytes` | `int` | `20971520` (20 MiB) | Hard cap on a single WebSocket frame. PDFs above this return `InvalidParams`. |
| `MaxJobsPerConnection` | `int` | `5` | Pending-or-running jobs on a single WebSocket. Beyond this, `print` returns `RateLimited`. |
| `PairingPromptTimeoutSeconds` | `int` | `60` | If the user does not click within this window, the prompt is treated as **Refuse**. |
| `PairingRefusalCooldownMinutes` | `int` | `5` | After a refused or timed-out prompt, the same origin gets `OriginNotAuthorized` without a new prompt for this duration. |
| `AllowInsecureOrigins` | `bool` | `false` | If `true`, accept connections from `http://` origins. **Use only for local dev.** |
| `LogLevel` | `string` | `"Information"` | Serilog level — `Verbose`, `Debug`, `Information`, `Warning`, `Error`, `Fatal`. |
| `Language` | `string` | `"auto"` | UI language. `"auto"` follows the OS UI culture. Otherwise an IETF tag (`"en"`, `"fr"`, `"fr-FR"`). Falls back to OS default if the tag is unknown. |

Unknown keys are ignored. Removing a key restores its default.

## Editing safely

The file is read once at agent startup. After saving changes, **right-click the tray icon → Quit**, then relaunch the agent (it will be relaunched automatically at next sign-in if you do not need it sooner — there is also a Startup shortcut).

A malformed `appsettings.json` causes the agent to fall back to defaults and log an error in `%APPDATA%\PrintAgent\logs\`.

## Per-user runtime data

Independent of `appsettings.json`, the agent stores runtime state under `%APPDATA%\PrintAgent\`:

| File / folder | Contents |
|---------------|----------|
| `config.json` | Authorized origins list and last-bound port. Plain JSON, safe to inspect, removable to reset. |
| `cert.pfx` | The self-signed certificate (DPAPI-protected password). Removing it forces regeneration on next launch. |
| `cert.pfx.pwd` | DPAPI-encrypted password for `cert.pfx`. |
| `bin/SumatraPDF.exe` | Extracted at first run from the embedded resource. |
| `logs/` | Daily-rotated text logs. |
