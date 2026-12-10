# Moving from the old repos

This repo is the one home for the Assemble plugin, for Claude and ChatGPT. It replaced two repos:

- `assemblepro/assemble-claude-plugin` (Claude Code marketplace, Claude directory listing)
- `assemblepro/assemble-chatgpt-plugin` (ChatGPT plugin files)

We don't rename or delete the old repos. They stay up, read-only, so nothing that points at them breaks. Open issues and pull requests here only.

## What points where

| Where | Points at | What to do |
|---|---|---|
| Users who ran `/plugin marketplace add assemblepro/assemble-claude-plugin` | The old repo's `marketplace.json` | Its plugin entry points at this repo, so `/plugin marketplace update assemblepro` pulls the plugin from here. Nothing for users to do |
| New Claude Code installs | README install command | `/plugin marketplace add assemblepro/plugin` |
| Claude directory listing (claude.ai/directory/manage) | The GitHub URL it reads the plugin from | Change it to this repo. If the form won't allow it, email the directory team (mcp-review@anthropic.com handled listing questions as of November 2026) with the old and new URLs |
| Official MCP Registry (`com.assemblepro/assemble-pro`) | `server.json` in this repo | `mcp-publisher login dns` then `mcp-publisher publish` from the repo root |
| ChatGPT listing | A ZIP we uploaded, not a repo | Nothing until the next submission. Build the ZIP from here with `scripts/build-chatgpt-zip.sh` |
| Marketplace `name` (`assemblepro`) and plugin `name` (`assemble-pro`) | Install ids | Keep them. Changing these does break installs |

## Order

1. **Ship the server first.** The skills name tools that must be live on `app.assemblepro.com`.
2. **Make this repo public** (Settings, General, Danger zone). The Claude directory and Claude Code can't read a private repo.
3. **Check it installs:** `claude plugin validate .`, then `/plugin marketplace add assemblepro/plugin` and `/plugin install assemble-pro@assemblepro` on a clean machine.
4. **Old Claude repo:** merge the pointer change. Its `marketplace.json` plugin `source` becomes `{"source": "github", "repo": "assemblepro/plugin"}` and its README says it moved. Then, on a machine that added the old marketplace, run `/plugin marketplace update assemblepro` and check the plugin updates.
5. **Claude directory:** change the listing's GitHub URL to this repo.
6. **Old ChatGPT repo:** add a README line pointing here.
7. **Archive both old repos** (Settings, General, Archive this repository) once step 5 is confirmed. Archived repos stay readable, so the old marketplace pointer keeps working. Don't delete them, and never create a new repo with either old name.
