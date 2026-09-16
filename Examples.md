# Examples

Drop-in folders in [Ordryn-Extensions](https://github.com/sentientTD-Studios/Ordryn-Extensions). Each has `manifest.json` and a README with operator install steps. Copy the folder to `data/extensions/<id>` (name must stay the `id`), restart, enable in Admin, then configure on the project (except join-requests).

Safe to enable `severity`, `fields-demo`, and `estimate` together (different storage keys). Enable as many notification extensions as you want; each project owner still configures a URL per extension.

## Custom fields

| Folder | What it shows |
| --- | --- |
| [severity](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/severity) | One enum (`severity.level`), sidebar + kanban badge |
| [fields-demo](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/fields-demo) | All six v1 field types |
| [estimate](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/estimate) | Fibonacci enum (`estimate.points`), sidebar + kanban |

## Generic HTTPS (`http.webhook`)

| Folder | What it shows |
| --- | --- |
| [webhook](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/webhook) | Full hook set, `format: json`, filters, signing, sample JSON |
| [comments](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/comments) | `task.commented` only |
| [activity](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/activity) | Board/audit: moved, tagged, overdue, reordered, project.updated |
| [email](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/email) | JSON to **your** HTTPS→SMTP relay (not Admin → Email); sample Go relay |
| [due-dates](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/due-dates) | `task.due_changed` / `task.overdue` only; quieter email relay |
| [join-requests](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/join-requests) | Site-scoped `join.request`; Admin URL, no project tab |

## Chat and push

| Folder | `delivery.type` | What it shows |
| --- | --- | --- |
| [discord](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/discord) | `discord.webhook` | Discord markdown, embed, comment threads |
| [slack](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/slack) | `slack.webhook` | Slack mrkdwn, Block Kit Open button |
| [teams](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/teams) | `teams.webhook` | Teams Workflows Adaptive Card |
| [google-chat](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/google-chat) | `googlechat.webhook` | Chat cards (`cardsV2`), `threadKey` |
| [ntfy](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/ntfy) | `ntfy.webhook` | ntfy topic + optional Bearer token |
| [claimed](https://github.com/sentientTD-Studios/Ordryn-Extensions/tree/main/claimed) | `ntfy.webhook` | Claim / unclaim / overdue only |

## Relays

`email/relay/main.go` and `due-dates/relay/main.go` are sample HTTPS→SMTP helpers. They are **not** loaded by Ordryn. Run them yourself behind public HTTPS and set `ORDRYN_SIGNING_SECRET` to verify `X-Ordryn-Signature`. Private/LAN relay URLs are rejected.
