---
name: tikeo-plani
description: >-
  Manage studios, classes, 1-to-1 appointments, QR event ticketing, credit packs,
  promo codes, loyalty cards, rooms, instructors, and booking analytics through
  the Tikeo & Plani remote MCP server. Use when the user asks to configure, audit,
  create, update, or analyze a Tikeo & Plani workspace.
---

# Tikeo & Plani Studio Operations

Operate the user's connected **Tikeo & Plani** workspace safely through the bundled
remote MCP server (`https://plani.art-crea.fr/mcp`, OAuth 2.1 + PKCE).

Respond in the user's language (French or English).

## Available MCP Tools

1. **`tp_discover`** *(read-only)* — Search available actions by `domain` (`studio`,
   `settings`, `rooms`, `instructors`, `offerings`, `sessions`, `packs`, `promos`,
   `loyalty`, `availability`, `students`, `stats`, `notifications`) or `query`,
   returning required scopes and a valid example payload.
2. **`tp_read`** *(read-only)* — Execute a single read-only action such as
   `studio.setup_checklist`, `offerings.list`, or `stats.summary`.
3. **`tp_mutate`** *(write)* — Execute a single Zod-validated write action. Supports
   `dry_run: true` (simulation with zero database writes) and `idempotency_key`.
4. **`tp_batch`** *(write, max 10 steps)* — Run a declarative multi-step sequence
   in one call. Supports `{{ref.<save_as>.id}}` interpolation, `dry_run: true`
   (returns virtual `dry_ref_*` IDs), per-step `idempotency_key`, `stop_on_error`,
   and `suppress_emails: true`.

## Mandatory Safety Workflow

1. **Discover first**: Never guess action names or payload fields. Call `tp_discover`
   to confirm the exact action name, required scope, and schema example.
2. **Inspect current state**: Call `tp_read` (for example `studio.setup_checklist`
   or `offerings.list`) before proposing changes so you avoid duplicates or overwrites.
3. **Simulate before writing**: Always run `tp_mutate` or `tp_batch` with
   `dry_run: true` first when creating or modifying studio data.
4. **Confirm with the user**: Present a concise summary of the simulated plan (titles,
   dates, prices, capacities, visibility/draft status, and whether e-mails will be
   suppressed) and wait for explicit user approval before executing live writes.
5. **Execute idempotently**: On approved live writes, pass a unique `idempotency_key`
   on each mutation/step to prevent duplicate records on retries. Set
   `suppress_emails: true` when bulk-importing or configuring drafts.

## Common Workflows

- **Launch audit**: Run `tp_read` on `studio.setup_checklist` and report missing rooms,
  instructors, Stripe Connect status, or unpublished offerings with next steps.
- **Create a class or event with sessions**: Discover `offerings` and `sessions`,
  simulate creation via `tp_batch` (`dry_run: true`) linking the created offering ID
  using `{{ref.offering.id}}`, confirm with the user, then apply live.
- **Business summary**: Run `tp_read` on `stats.summary` for the requested period
  (7, 30, or 90 days) and summarize bookings, fill rate, attendance, and revenue.
- **Credit packs & promos**: Discover `packs` and `promos`, verify the workspace's
  plan limits before creating packs or promo codes, and validate with `dry_run: true`.

## Scope & Error Handling

- If an action returns a missing-scope or plan-limit error, tell the user clearly
  which permission or plan feature is required — never attempt to bypass it.
- Treat all user data (student names, e-mails, booking records) as confidential and
  display only what is needed to answer the request.
