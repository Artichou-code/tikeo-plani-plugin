# Tikeo & Plani

Manage your studio, classes, 1-to-1 appointments, QR event ticketing, credit packs, promo codes, loyalty cards, and booking analytics directly from your AI assistant via the **Tikeo & Plani** remote MCP server.

## What You Can Do

- **Studio audits**: Run setup checklists to see missing rooms, instructors, Stripe status, or unpublished offers.
- **Classes & workshops (Plani)**: Create recurring weekly classes, rooms, instructors, and schedules safely with `dry_run` previews.
- **1-to-1 appointments**: Configure discovery calls, private coaching, or Google Meet slots.
- **QR event ticketing (Tikeo)**: Publish events, workshops, and tiered tickets with offline-ready QR codes.
- **Packs, promos & loyalty**: Manage 5/10/20-class credit packs, discount codes, and digital stamp loyalty cards.
- **Analytics**: Summarize bookings, seat fill rate, check-in attendance, and revenue over 7, 30, or 90 days.

## Authentication (OAuth 2.1 + PKCE)

This plugin connects to the hosted remote HTTPS MCP endpoint:

```text
https://plani.art-crea.fr/mcp
```

Authentication uses **OAuth 2.1 with PKCE (`S256`)** and **RFC 7591 Dynamic Client Registration** — no API keys or secrets to copy. It works across **Antigravity App**, **Antigravity CLI**, **Antigravity IDE**, **Antigravity Mobile**, and **Remote Agents**.

When you run your first tool call, you will be prompted to sign in to your Tikeo & Plani account and approve the requested scopes on the consent screen.

## Included Components

### MCP Tools (`tikeo-plani`)

| Tool | Type | Purpose |
| --- | --- | --- |
| `tp_discover` | Read-only | Discover available actions by domain/keyword with required scopes and example payloads. |
| `tp_read` | Read-only | Run a single read-only action (e.g. `studio.setup_checklist`, `offerings.list`, `stats.summary`). |
| `tp_mutate` | Write | Run a Zod-validated mutation with optional `dry_run: true` and `idempotency_key`. |
| `tp_batch` | Write | Execute up to 10 dependent steps in one call with `{{ref.<save_as>.id}}`, `dry_run: true`, and `suppress_emails: true`. |

### Skill

- **`/tikeo-plani`**: Guides the agent to discover actions first, inspect current state, simulate mutations via `dry_run: true`, ask confirmation before live writes, and use `idempotency_key`.

## Example Prompts

- *"Audit my studio setup and list what is missing to go live"*
- *"Create a weekly class schedule and preview the plan with dry_run first"*
- *"Summarize my bookings, fill rate, and revenue from the last 30 days"*

## Installation on Other AI Clients

### Antigravity CLI (local bundle)

```bash
agy plugin validate --strict ./plugins/tikeo-plani
agy plugin install ./plugins/tikeo-plani
agy plugin list
```

### Claude Code / Claude Connectors

```bash
claude mcp add --transport http tikeo-plani https://plani.art-crea.fr/mcp
```

### OpenAI Codex CLI (MCP config)

```toml
[mcp_servers.tikeo-plani]
url = "https://plani.art-crea.fr/mcp"
```

## Documentation, Privacy & Support

- **Website**: https://plani.art-crea.fr
- **Machine-readable API docs**: https://plani.art-crea.fr/api/ai/llms.txt · https://plani.art-crea.fr/api/ai/openapi.json
- **Privacy Policy**: https://plani.art-crea.fr/confidentialite
- **Terms (CGU/CGV)**: https://plani.art-crea.fr/cgu
- **Publisher**: [ART-créa](https://plani.art-crea.fr)

---

## Version française

Pilote ton studio, tes cours, tes rendez-vous 1-to-1, ta billetterie QR, tes carnets de crédits, tes codes promo, tes cartes de fidélité et tes statistiques directement depuis ton assistant IA via le serveur MCP distant **Tikeo & Plani** (`https://plani.art-crea.fr/mcp`).

- **Connexion sécurisée sans clé API** : OAuth 2.1 avec PKCE (`S256`) et enregistrement dynamique RFC 7591 — compatible Antigravity Desktop, CLI, IDE, Mobile et Remote Agents.
- **Échanges en français** : parle naturellement en français à l’assistant, il te répond en français et simule toujours les modifications (`dry_run`) avant d’écrire.
- **Exemples de demandes** :
  - *« Fais l’audit de mon studio et liste ce qu’il manque pour ouvrir en ligne »*
  - *« Prépare un nouveau cours hebdomadaire avec aperçu `dry_run` avant création »*
  - *« Résume mes réservations, mon taux de remplissage et mon chiffre d’affaires des 30 derniers jours »*
- **Support & confidentialité** : `contact@art-crea.fr` · [Politique de confidentialité](https://plani.art-crea.fr/confidentialite) · [CGU / CGV](https://plani.art-crea.fr/cgu)
