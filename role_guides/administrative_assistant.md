# Administrative Assistant — Advance Party (`advance`)

> Store-level half of the administrative-assistant training. Your **role**
> training is the hub runbook: `role_runbook role="administrative_assistant"`.
> This file says what this role does **in this store**. It exists because the
> store opted into `HUB_ADMINISTRATIVE_ASSISTANT_API_KEY`.

## Duties here

- **Website copy and content** — edit the store's text through its content
  tools (or file a change request until those tools exist). Never edit code,
  templates or configuration from this role.
- **Read and report** — health, logs, campaign status. Use read tools; do not
  change commercial data (prices, promotions) — that is the Business Manager.
- **Deployment switches** — you may reset a stuck `auto_deploy` flag and run
  `production_deploy(mode="update")` where the tool grid grants it. A deploy is
  release-only; it is not a content-edit mechanism.
- **Escalate** anything that needs code, schema, secrets or a hub change with a
  change request. A store task cannot authorise a hub change.

## Cadence

- **On request** — apply the copy change, verify the page, report the URL and
  what changed.
- **Weekly** — scan the store's customer feedback for copy/content themes and
  hand recurring ones to the Store CEO as project candidates.

## Known gaps

> Filled in per store: which content tools exist today, which pages are still
> code-only, and where the translation cache is refreshed.
