# Updating Claude, ChatGPT and the MCP Registry

The listings read from two places: the live server (`app.assemblepro.com/api/mcp`) and this repo. What you changed decides what you do.

| You changed | Claude | ChatGPT | MCP Registry |
|---|---|---|---|
| **Tools on the server** (app repo release) | Nothing to submit | Nothing to submit, but new tools wait for OpenAI's approval | Nothing |
| **Skills, README, icons** (this repo) | Merge to `main` | New ZIP + review | Nothing |
| **Connector URL, name or description** | Edit the listing | New ZIP + review | Republish `server.json` |

Gemini CLI and the Docker MCP Catalog need nothing for tool or skill changes: Gemini reads this repo's `main` (its gallery recrawls daily) and Docker reads the tool list from the server. A new connector URL means editing `gemini-extension.json` here and opening a PR against `servers/assemble-pro/server.yaml` in `docker/mcp-registry`.

Who: whoever owns the Claude directory and OpenAI platform accounts submits there. Anyone with the signing key can publish to the registry.

## 1. Server changes (new or changed tools)

Ship them in the app repo first. Skills that name a tool must never reach users before the tool is live.

- **Claude** reads the tool list from the server on connect. If the directory page shows an old tool list, disconnect and reconnect Assemble in claude.ai → Settings → Connectors.
- **ChatGPT** rescans the server daily. New tools are held until OpenAI approves them. Check platform.openai.com/plugins for the review status.

## 2. Plugin changes (this repo)

1. Branch, make the change, and bump `version` in `plugin.json`, `.claude-plugin/plugin.json` and `gemini-extension.json` (same number).
2. Run `claude plugin validate .`. It must pass.
3. Open a PR and merge it to `main`.

**Claude**
- claude.ai: if the plugin listing uses *GitHub push webhook + auto-publish*, merging is the release. Otherwise, open claude.ai/directory/manage → the Assemble plugin → submit the new version.
- Claude Code users get it with `/plugin marketplace update assemblepro`.
- ⚠️ Until the listing's GitHub URL is changed to `assemblepro/plugin` (see `moving-from-the-old-repos.md`), it still reads the archived repo and won't pick up anything merged here.

**ChatGPT**
1. Check `review.demo_recording_url` in `plugin.json` is a real unlisted video link, not the `REPLACE-…` placeholder.
2. Run `scripts/build-chatgpt-zip.sh`. It writes `dist/assemble-pro-chatgpt-<version>.zip`.
3. platform.openai.com/plugins → Assemble → upload the new ZIP → check the 5 + 3 test cases → Submit for review.
4. After approval, click **Publish plugin**. It doesn't publish on its own.

Only one review runs at a time. Batch small changes rather than resubmitting each one. The listing rules still apply: no prices, trials or upgrade nudges, no competitor comparisons, don't call it "Assemble MCP".

## 3. MCP Registry (`server.json`)

Only needed when the connector URL, title or description changes.

1. Edit `server.json` and bump its `version` (registry versions can't be reused). Run `mcp-publisher validate`, then PR and merge it.
2. Get the signing key from the password manager ("MCP Registry signing key"). The matching public key is the `v=MCPv1` TXT record on assemblepro.com in NameBright.
3. From the repo root:
   ```bash
   KEY=$(openssl pkey -in mcp-registry-ed25519.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')
   mcp-publisher login dns --domain assemblepro.com --private-key "$KEY"
   mcp-publisher publish
   ```
4. Check: `curl -s "https://registry.modelcontextprotocol.io/v0.1/servers?search=com.assemblepro"`.

Lost the key? Generate a new one, replace the TXT record, then log in again. Nothing that's already published breaks.
