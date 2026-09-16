# Settings and controls

Settings drive the Admin / project forms. Keys use `^[a-z][a-z0-9_-]{0,32}$` and must be unique within the extension.

## Setting object

| Field | Required | Notes |
| --- | --- | --- |
| `key` | yes | Unique within the extension. |
| `type` | yes | See types below. |
| `label` | yes | Form label. |
| `description` | no | Help text under the field. Max 400 characters. |
| `required` | no | UI hint. An empty secret still **skips delivery** rather than erroring. |
| `scope` | no | `site` (default) or `project`. |

Site admin currently persists **enabled** plus any site-scoped secrets (for example join-requests `webhook_url`). Webhook URL, triggers, templates, and filters for project notifications live on the **project**. Use `"scope": "project"` for those.

An extension appears on the project Extensions tab if it has any project-scoped setting **or** any custom fields.

## Types

| Type | Purpose |
| --- | --- |
| `secret` | Encrypted value (webhook URL, ntfy token). The API never returns the secret, only whether it is set. |
| `hook_select` | Project trigger checkboxes, one per declared hook. Conventional key: `triggers`. |
| `bool` | Boolean flag. |
| `priority` | Minimum task priority filter (`min_priority`). Events below this priority are ignored. |
| `tag_ids` | If any tags are selected, only matching tasks notify. |
| `time` | Clock time. Used as a pair: `quiet_hours_start` and `quiet_hours_end`. Leave start blank to send immediately. |
| `digest` | Batch notifications hourly or daily instead of sending immediately. |
| `field_filter` | Only notify when this custom field key matches (and equals the value if set). |
| `mention_map` | JSON map of Ordryn usernames to chat mentions, for example `{"ada":"<@U123>"}` or Google Chat `{"ada":"<users/123456789>"}`. Replaces `{actor}` when the username matches. |
| `project_ids` | Accepted in the manifest; no host UI in API 1. Do not rely on it. |

## Conventional keys

These keys are not special types; the host recognizes the **combination** of key + type used by the notification examples.

| Key | Type | Effect |
| --- | --- | --- |
| `webhook_url` | `secret` | Target URL. Must match `delivery.url_from`. |
| `ntfy_auth` | `secret` | Optional Bearer token for `ntfy.webhook`. |
| `triggers` | `hook_select` | Which declared hooks the project opted into. |
| `status_only` | `bool` | Skip `task.updated` unless kanban/list status changed. |
| `skip_self` | `bool` | Do not post when you are the actor. On by default for some personal “Notify me” destinations. |
| `claimed_only` | `bool` | Skip events for tasks that nobody has claimed. |
| `min_priority` | `priority` | Ignore events below this priority. |
| `tag_ids` | `tag_ids` | Restrict to selected tags. |
| `quiet_hours_start` / `quiet_hours_end` | `time` | Hold deliveries until the window ends (project timezone). |
| `digest` | `digest` | Hourly or daily batching. |
| `field_filter` | `field_filter` | Match a custom field key (and optional value). |
| `mention_map` | `mention_map` | Username → chat mention JSON. |

Discord’s example omits quiet-hour settings; most other notification examples include the full filter set.

## Controls

`controls` is an array of panel actions. Observed values:

| Control | What it does |
| --- | --- |
| `send_test` | Send a test POST. Bypasses enable/trigger filters; still needs a webhook URL. |
| `rotate_signing` | Rotate the HMAC signing secret shown once on the panel. Requests then include `X-Ordryn-Signature: sha256=<hex>` over the raw JSON body. |
| `sample_json` | Show a sample JSON body for the delivery. |

[join-requests](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/join-requests) declares only `send_test`. [discord](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/discord) declares `send_test` and `sample_json` (no `rotate_signing`). The generic webhook, Slack, Teams, Google Chat, ntfy, email, and similar examples declare all three.

## Site vs project

| Pattern | Behavior |
| --- | --- |
| Default notification examples | Site: enable only. Secrets, triggers, templates, filters: `scope: "project"`. |
| Join requests | `webhook_url` with `scope: "site"`; only `join.request`; **no** project Extensions tab. |
| Field extensions | Project enablement; they appear on the project tab because they have `fields`. |

Personal destinations (“Notify me”, Settings → Integrations) are a host feature on some chat/ntfy examples. They are not extra manifest blocks. Personal inbox tasks (no project) do not get custom fields.
