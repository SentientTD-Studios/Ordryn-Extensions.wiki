# Manifest

The only required file is `manifest.json`. Host API **1** is required in this repo. If `host_api` is higher than the running Ordryn build, load fails.

## Required identity

| Field | Required | Notes |
| --- | --- | --- |
| `id` | yes | Must match the folder name. Pattern `^[a-z][a-z0-9-]{1,32}$` (2–33 characters, starts with a letter). |
| `name` | yes | Display name in Admin and project settings. |
| `version` | yes | Opaque string shown in the UI (semver is conventional, not enforced). |
| `host_api` | yes | Integer. Use `1`. |
| `description` | no | Shown under the name. Max 400 characters. |

## Optional blocks

| Field | Purpose |
| --- | --- |
| `fields` | Array of custom **task** field definitions. See [Custom fields](Custom-fields). |
| `hooks` | Array of `{ "on": "<event>" }`. No duplicate `on` values. See [Hooks](Hooks). |
| `delivery` | Outbound notification transport. Required for hook extensions. See [Delivery](Delivery). |
| `settings` | Admin / project configuration form. See [Settings and controls](Settings-and-controls). |
| `templates` | Map of hook name → message string. See [Hooks](Hooks#templates). |
| `controls` | Panel actions such as `send_test`, `rotate_signing`, `sample_json`. See [Settings and controls](Settings-and-controls#controls). |
| `ui` | Reserved relative path to a future custom UI file. |

## Load rules

- Scan happens at **startup** only. Restart after adding or editing files.
- Directories whose names start with `.` are ignored.
- One invalid folder fails that extension only; others still load.
- Duplicate `id` values disable **both** copies.
- Failed extensions cannot be configured in Admin.

Log lines look like `extensions: loaded <id>` or `extensions: failed …`.

## Reserved: `ui`

`ui` is an optional relative path inside the extension folder (no `..`, no leading `/`). If set, the file must exist or load fails.

Host API 1 does **not** serve or execute that file. Custom fields and webhook settings are rendered by Ordryn. Leave `ui` omitted unless you are experimenting against a newer host.

None of the examples in this repo declare `ui`.
