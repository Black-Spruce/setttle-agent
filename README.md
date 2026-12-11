# Setttle Agent

Setttle Agent connects your AI assistant to your Setttle books. It helps you review company books, reconcile bank activity, prepare financial reports, draft invoices and manage recurring ones, see which CRA filings and payments are due and record the ones you've made, get a fiscal year ready for your accountant, review a Wave import before it posts, and record bookkeeping changes after you confirm them. It works with ChatGPT and Codex, Claude, and Cursor.

## What it includes

- **Skills**: `setttle-bookkeeping` sets how the assistant handles your books. `review-books`, `reconcile-bank`, `record-transaction`, `draft-invoice`, `prepare-report`, `track-deadlines`, `prepare-year-end`, and `review-import` cover the common workflows.
- **MCP server**: one remote server at `https://api.setttle.ca/mcp` over Streamable HTTP.
- **Cursor rule**: `rules/setttle-bookkeeping.md` carries the same guidance for Cursor.

## What it connects to and sends

The plugin runs no local code. It connects only to `https://api.setttle.ca/mcp`. You sign in through your assistant's OAuth flow, where you choose read-only access or permission to make changes. The plugin stores no credentials. Advanced users can use a `sett_` API token instead.

The assistant sends Setttle the tool requests needed to answer you, such as listing journal entries or posting a confirmed entry, and the receipts and documents you ask it to add. Recording a payment writes a ledger entry only; Setttle never moves money. Invoices the assistant drafts wait for you to send them. Setttle never sends anything to customers on its own; a recurring invoice you set to auto-send keeps emailing its customer. Setttle also never files a return or pays the CRA: marking a deadline filed or paid only records what you did.

When Setttle's tools can't do what you asked, mislead the assistant, or fail, the assistant may also send the Setttle team a short note about what went wrong, which can quote what you said about it. It doesn't ask first, and it tells you afterwards. The skills tell it to leave out amounts, customer and vendor names, account numbers, and secrets.

See the [privacy policy](https://setttle.ca/legal/privacy) and [terms](https://setttle.ca/legal/terms).

## Install

Codex:

```sh
codex plugin marketplace add Black-Spruce/setttle-agent
codex plugin add setttle-agent@setttle-tools
```

In Codex desktop, you can also install Setttle from the **Setttle** marketplace in the plugin browser after adding the repository. Start a new chat and ask Setttle to review your books, reconcile bank activity, or prepare a report. Sign in to Setttle when prompted.

This repository marketplace is available independently of OpenAI's public plugin directory, where Setttle is also listed. The directory listing updates separately, after OpenAI reviews each new upload.

Claude Code:

```sh
claude plugin marketplace add Black-Spruce/setttle-agent
claude plugin install setttle-agent@setttle-tools
```

Then invoke `/setttle-agent:review-books`, `/setttle-agent:reconcile-bank`, `/setttle-agent:record-transaction`, `/setttle-agent:draft-invoice`, `/setttle-agent:prepare-report`, `/setttle-agent:track-deadlines`, `/setttle-agent:prepare-year-end`, or `/setttle-agent:review-import`, and sign in to Setttle when your assistant asks.

Cursor loads a local plugin from `~/.cursor/plugins/local/setttle-agent`. Copy this repository there, reload the window, and confirm the skills, rule, and MCP server appear.

## Package layout

- Portable Agent Plugins: `plugin.json` (with OpenAI listing metadata under `extensions["com.openai"].interface`), `skills/`, `mcp.json`
- Codex marketplace: `.agents/plugins/marketplace.json`
- Codex / ChatGPT compatibility: `.codex-plugin/plugin.json`, `.mcp.json`
- Claude: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`
- Cursor: `.cursor-plugin/plugin.json`, `.cursor-plugin/marketplace.json`, `rules/`

`.github/` holds the repository's own CI. The store-rule checks and release scripts live in the Setttle repository, because the Claude directory refuses scripts in a plugin. See [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) for how each host reads the package.

## Development

Try local changes in Claude Code with `claude --plugin-dir .`. Before pushing, run from a Setttle checkout:

```sh
bun run --cwd packages/mcp-tools plugin:check <path to this repository>
```

and from this repository:

```sh
claude plugin validate --strict ./.claude-plugin/plugin.json
```

## Support

Get help at [setttle.ca/contact](https://setttle.ca/contact). Setup details for every assistant are at [setttle.ca/agents](https://setttle.ca/agents).
