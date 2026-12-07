# Assemble for Claude

Assemble is construction takeoff and estimating software for builders, contractors and estimators. This plugin connects Claude to your Assemble workspace so you can measure PDF drawings, price jobs from your own library of materials and assemblies, and build estimates without leaving the chat.

## What it does

- **Measure drawings.** Claude looks at a sheet, proposes lines, areas and counts, and Assemble snaps them to the drawing's linework at the sheet's scale. You see a marked-up preview before anything is saved.
- **Price jobs.** Turn the takeoff into an estimate using your library, assemblies and templates, then set markup, margin and tax.
- **Keep prices current.** Apply a supplier price list or reprice a category by a percentage and see how it flows into assemblies.
- **Answer questions.** Pipeline totals, order lists, what's on a job, and who the customer is.

Every change is shown as a preview first and only saved when you confirm. Works in metric and imperial.

## What's included

One repo serves both Claude and ChatGPT (and other clients that read the Agent Plugins format). Both read the same `skills/` folder.

| File | Read by |
|---|---|
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`, `logo.png` | Claude (Claude Code, claude.ai, Cowork) |
| `plugin.json`, `mcp.json`, `assets/` | ChatGPT and Agent Plugins clients (Codex, Copilot, Cursor) |
| `skills/` | Both |

Both MCP files point at `https://app.assemblepro.com/api/mcp` (OAuth sign-in; you choose which permissions to grant).

## Skills

Each skill teaches the AI one job in Assemble. They load on their own when a request matches; you don't need to name them.

| Skill | What it does | Ask things like |
|---|---|---|
| `setting-up-assemble` | Checks your units, currency and tax, loads your library from a price list, builds assemblies (stud walls, slabs, roofs) and creates estimate templates and customers. | "Set up my library from this price list", "Build a stud wall assembly per m²", "Create a template for extensions" |
| `price-a-job-from-drawings` | Runs a job end to end: creates it, gets the drawings in, sets scales, measures (areas, walls, counts), stops for your review, builds and prices the estimate, then the order list. Fixes mistakes by editing or deleting shapes rather than drawing over them. | "Take off these drawings with my Extension template", "Count the doors on A-101", "Build the quote from the takeoff" |
| `update-supplier-prices` | Applies a supplier price list or a percentage change to your library, shows what moves in your assemblies, and refreshes open estimates when you ask. | "Here's my new timber price list", "Timber went up 8%", "Refresh the rates on the Murphy quote" |
| `tracking-won-jobs` | Records won or lost, logs deposits and stage payments, works through the order list and reports your pipeline. | "The Murphy job was accepted and paid 30%", "Mark the timber as ordered", "What did I quote this month?" |
| `importing-a-takeoff` | Loads a takeoff measured somewhere else (another tool, a script, your own agents) in one call: every group on every sheet, as image pixels or PDF points, then checks the totals. | "Import this takeoff JSON into the Oak Street job", "Upload these 275 groups" |

Every change is previewed before it's saved. If you tell the AI to go ahead without asking, it saves in one step instead and reports what it did. It always asks before sending anything to a customer or changing prices across your whole workspace.

Skill frontmatter sticks to the fields every client accepts (`name`, `description`, `license`). Keep it that way: Claude-only fields break uploads to claude.ai and other clients.

The plugin runs no local code. It sends requests only to the Assemble server above, which returns data from your own workspace.

## Releasing

- Ship server changes first. The skills name tools (`list_measurements`, `preview_measurements_edit`, `preview_takeoff_import`, `apply_now`) that must be live on `app.assemblepro.com` before a plugin release that mentions them.
- Bump `version` in both `plugin.json` and `.claude-plugin/plugin.json`.
- `claude plugin validate .` must pass.
- ChatGPT submission ZIP: `scripts/build-chatgpt-zip.sh` (writes to `dist/`).
- This repo replaced `assemble-claude-plugin` and `assemble-chatgpt-plugin`. See [docs/moving-from-the-old-repos.md](docs/moving-from-the-old-repos.md) for what still points at them.

## Install

- **Claude (web and desktop):** find Assemble in the connector directory and connect it.
- **Claude Code:**

  ```
  /plugin marketplace add assemblepro/assemble-pro-plugin
  /plugin install assemble-pro@assemblepro
  ```

## Requirements

An Assemble account (https://assemblepro.com). Sign in when Claude asks you to connect.

## Support and privacy

- Docs: https://assemblepro.com/mcp
- Support: support@assemblepro.com
- Privacy policy: https://app.assemblepro.com/privacy
