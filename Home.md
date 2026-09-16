# Ordryn extensions

An extension is a **folder with a `manifest.json`**. Ordryn loads it at startup, renders the UI itself, and (for notifications) POSTs JSON to a webhook. There is no extension process, no plugin VM, and no custom JavaScript in host API 1.

This wiki is the authoring spec for **host API 1**, taken from the working example manifests in [Ordryn-Extensions](https://github.com/sentientTD-Studios/Ordryn-Extensions).

## What you can build

| Kind | Manifest blocks | What Ordryn does |
| --- | --- | --- |
| Custom fields | `fields` | Stores values as `{extension id}.{key}` and renders sidebar editors plus list/kanban badges. |
| Notifications | `hooks` + `delivery` + `settings` | Subscribes to events and POSTs to an HTTPS URL the site or project configures. |
| Both | `fields` and `hooks` | One folder can declare fields and outbound events together. |

A minimal identity-only manifest loads, but it does nothing until you add `fields` and/or `hooks`.

## Pages

- [Creating an extension](Creating-an-extension) — folder layout, install, enablement, author checklist
- [Manifest](Manifest) — required identity fields and optional top-level blocks
- [Custom fields](Custom-fields) — field types, `show_on`, storage keys, value rules
- [Hooks](Hooks) — event names, when they fire, templates and placeholders
- [Delivery](Delivery) — webhook types, payloads, URL rules, signing
- [Settings and controls](Settings-and-controls) — admin/project form fields and panel actions
- [Examples](Examples) — the 15 drop-in folders in this repo

## Runtime model

```
data/extensions/<id>/manifest.json
        │
        ▼
 Ordryn scan at startup (not hot-reloaded)
        │
        ▼
 Admin → Extensions (site enable)
        │
        ▼
 Project settings → Extensions (project enable + configure)
        │
        ├── fields  → sidebar / list / kanban
        └── hooks   → HTTPS POST
```

Override the scan path with `EXTENSIONS_DIR` (legacy alias: `MODS_DIR`).
