# Hooks

Hook extensions subscribe to events and POST JSON to a webhook URL configured on the site or project. Declare each event as `{ "on": "<event>" }`. Duplicate `on` values are rejected.

Hook extensions also need [delivery](Delivery), at least one [setting](Settings-and-controls) for `url_from`, and usually `templates`.

## When a hook fires

A project hook fires only when **all** of these are true:

1. The extension is enabled for the site.
2. The extension is enabled for the project.
3. The event is listed in `hooks`.
4. The project owner included it in **Triggers** (`hook_select`).
5. A template exists for that event (project override, else manifest default). An empty template skips the send.
6. For `task.updated`, if the project has **Only notify when status changes** (`status_only`) on, the kanban/list status actually changed.

Additional filters, when declared as settings, also apply: `skip_self`, `claimed_only`, `min_priority`, `tag_ids`, quiet hours, `digest`, and `field_filter`. See [Settings and controls](Settings-and-controls).

`join.request` is site-level. It uses a site-scoped webhook URL (Admin → Extensions) and does not appear on project Extensions tabs.

## Event catalog

These names are used by the example manifests in this repo.

| Event | Typical meaning |
| --- | --- |
| `task.created` | A project task was created. |
| `task.updated` | A project task was edited. With `status_only`, only when kanban/list status changed. |
| `task.deleted` | A project task was deleted. |
| `task.commented` | A comment was added. `{comment}` is truncated. Later comments may thread on Discord / Slack / Google Chat when the provider returns an id. |
| `task.claimed` | Someone claimed the task. `{claimed_by}` is the claim holder. |
| `task.unclaimed` | The claim was cleared. |
| `task.due_changed` | Due date set, changed, or cleared. Empty `{due_date}` means cleared. |
| `task.moved` | Task moved (including sprint). `{sprint}` is the sprint name when present. |
| `task.tagged` | Tags changed. `{tags}` is the current tag list. |
| `task.overdue` | Due date passed. Fires **once per task per due date**. |
| `task.reordered` | Board order changed. **One** project-level POST with `{count}`, not one per card. |
| `project.updated` | Project name, members, workflow, sprints, or GitHub link changed. |
| `join.request` | Site join request. Payload includes `{join_email}` and `{join_message}`. `{url}` is Admin → Join requests when `PUBLIC_URL` is set. |

Which events you list is up to the extension. [webhook](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/webhook) declares the full set. Narrower examples:

- [comments](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/comments) — `task.commented` only
- [activity](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/activity) — board/audit events, skips routine `task.updated`
- [due-dates](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/due-dates) — `task.due_changed` and `task.overdue`
- [claimed](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/claimed) — claim / unclaim / overdue
- [join-requests](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/join-requests) — `join.request` only

`join.request` on the generic webhook example is site-level only. It is never posted into every project channel; prefer the dedicated join-requests extension for that event.

## Templates

`templates` is a map of hook name → message string. Keys must be known hook names.

Project owners can override them. If a project sets a template to blank, that trigger is skipped. If the project leaves a template unset, the manifest default is used. If neither has text, nothing is sent.

Placeholders are case-insensitive. Unknown tokens become empty. Interpolated message text is trimmed to 2000 characters; `@everyone` / `@here` are stripped.

Markup is passed through unchanged — use Discord `**bold**`, Slack/Google Chat `*bold*`, or plain text depending on the destination.

### Placeholders

| Token | Value |
| --- | --- |
| `{task}`, `{name}` | Task title (max 120 characters; newlines flattened). Aliases of each other. |
| `{status}` | Current status name. |
| `{old_status}` | Previous status (updates). |
| `{project}` | Project name. |
| `{actor}` | Username or email of the person who caused the event. May be replaced by a chat mention when `mention_map` matches. |
| `{url}` | Task link from `PUBLIC_URL` (or a URL-like `BASE_PATH`) + `/tasks/{id}`. For `join.request`, Admin → Join requests. |
| `{id}` | Task id. |
| `{priority}` | `None`, `Low`, `Medium`, or `High`. |
| `{comment}` | Comment body (`task.commented`). Truncated. |
| `{claimed_by}` | Claim holder. |
| `{due_date}` | Due date; empty if cleared. |
| `{sprint}` | Sprint name when the task is in a sprint. |
| `{tags}` | Current tags. |
| `{count}` | Number of tasks in a `task.reordered` event. |
| `{event_id}` | Event id on structured JSON deliveries. |
| `{join_email}` | Join-request email. |
| `{join_message}` | Join-request message. |

Set `PUBLIC_URL` in Ordryn’s `.env` (for example `https://todo.example.com`) so `{url}` is a clickable link.
