# Compelling Agent Plugin

Build B2B target lists with [Compelling](https://compelling.ai) directly in Claude, ChatGPT, Codex,
Cursor or another AI client. For sales and business development teams in any B2B market, from
German manufacturers to IT service providers and consultancies.

Describe your ideal customer in your own words: industry, location, size, technologies,
certifications, products or hiring activity. Compelling's AI research agents find matching
companies and check each one against your criteria.

- **Find target companies:** turn a plain-language description into a list of your total addressable market (TAM).
- **Find decision-makers:** identify the right people by role and research business emails and LinkedIn profiles.
- **Research anything:** answer custom questions per company, such as revenue, headcount, tech stack or funding, with source evidence.
- **Rank by fit:** score accounts against your weighted ideal customer profile (ICP) and see why each one ranks where it does.

Results are saved as live lists in your Compelling workspace, with native integrations for
HubSpot, Salesforce, Pipedrive, monday.com and more.

Try: "Find 10 machinery manufacturers in Germany with 100-500 employees that use SAP."

Requires a Compelling account. Built in Cologne, Germany, on European infrastructure.

This is an [Agent Plugin](https://agent-plugins.org) bundling:

- **MCP server** — the remote Compelling MCP at `https://mcp.compelling.ai` (Streamable HTTP,
  OAuth). Connect with your Compelling account.
- **Skills** — playbooks that teach your agent to use Compelling well:
  - `build-tam-list` — find target companies by geography and custom criteria
  - `enrich-contacts` — research company data and buying signals, or find and enrich decision-makers
  - `rank-by-icp` — prioritize target companies with explicit, weighted customer-fit criteria
  - `feedback` — report a bug or rough edge from right inside your agent

## Data sources, legal basis and opt-out

Compelling researches companies and their business contacts from public sources: company
websites, commercial registers, press articles, job postings and public professional profiles
such as LinkedIn. Customers can also import their own CRM records. Every researched answer comes
with the URLs it was taken from, a confidence score and a short reason, so each value can be
traced back to its source.

Contact results contain work data only: name, job title, employer, work e-mail, work phone and
public LinkedIn profile URL. Premium phone numbers are business mobile numbers (direct dials and
company mobiles). They are off by default, a workspace turns them on in its settings, and each
number found costs credits.

Compelling researches on behalf of its customers, who decide which companies and contacts to
research. The legal basis is Art. 6(1)(f) GDPR (legitimate interest in B2B sales).

If you are listed and want your data removed, e-mail privacy@compelling.ai.

## What the tools can change

These tools change data, share it or reach another tool. All other tools only read:

- **Delete or archive:** `compelling_delete_insight` deletes a research column,
  `compelling_delete_view` a saved view, `compelling_remove_rows` removes companies or contacts
  from a list, `compelling_update_list` archives or restores a list, `compelling_archive_routine`
  archives a routine and `compelling_remove_from_blacklist` takes a domain off the exclusion list.
- **Overwrite data:** `compelling_run_insight` replaces a column's existing answers when it is
  run again. `compelling_ingest_records` writes companies, contacts and values supplied by you
  into a list and overwrites existing answers for those columns. `compelling_update_brain` and
  `compelling_update_workspace` change the workspace's Brain and settings; Brain changes are
  saved as a new version that can be restored.
- **Publish and change access:** `compelling_share_list` creates a public read-only link to a
  list or turns it off. Contact names and contact details are masked on that link.
- **Send to other tools:** `compelling_sync_list_to_crm` writes a list's companies and contacts
  to your connected CRM. `compelling_resolve_held_accounts` decides how held accounts are
  matched in your CRM and starts that export. `compelling_decide_merge_groups` merges duplicate
  records in your HubSpot; an accepted merge cannot be undone. `compelling_export_list` creates
  a file of a list. `compelling_create_outreach_campaign` creates a paused campaign in your
  connected outreach tool; it never starts sending, you review and start it there.
- **Send a message:** `compelling_send_feedback` sends your feedback to the Compelling team.
  `compelling_update_my_settings` changes where elli's proposals reach you (Slack, e-mail).
- **Create and organize:** `compelling_create_list`, `compelling_list_from_view`,
  `compelling_copy_rows`, `compelling_add_insight`, `compelling_update_insight`,
  `compelling_apply_template`, `compelling_set_favorite_insight`, `compelling_save_view`,
  `compelling_add_to_blacklist`, `compelling_add_storeleads_columns`, `compelling_update_routine`, `compelling_stop_run` and
  `compelling_set_list_automation` create or change lists, columns, views, exclusions,
  routines and automations in your workspace.
- **Spend credits:** `compelling_find_companies`, `compelling_find_contacts`,
  `compelling_run_insight`, `compelling_rank_list`, `compelling_schedule_insight` (recurring)
  and automatic research set with `compelling_set_list_automation` use your workspace's credits.
  `compelling_estimate_credits` shows the cost before a run.

## Requirements

A [Compelling](https://compelling.ai) account. Reading data is free; sourcing, contact
discovery, enrichment, and ranking draw on your workspace's credit balance.

## Install in Claude Code

```
/plugin marketplace add seekwhens/compelling-plugin
/plugin install compelling@compelling
```

Then connect the `compelling` MCP server with your Compelling account (OAuth) when prompted.

## Install in Cursor / Grok Bot

Once listed in the Cursor Marketplace: Customize → search **Compelling** → Install. Grok Bot uses
the same Cursor plugin format (`.cursor-plugin/`), so the listing covers both.

Until then, load locally:

```bash
mkdir -p ~/.cursor/plugins/local && rsync -a --exclude .git /path/to/compelling-plugin/ ~/.cursor/plugins/local/compelling/
```

Copy the folder rather than symlinking it: Cursor skips symlinks in `~/.cursor/plugins/local` that point outside that folder.

Then reload the window and open Customize. Connect the MCP with your Compelling account (OAuth).

Setup docs: https://compelling.notion.site/Compelling-MCP-3cfc763a76238174a7aaf14f7e6353fb

## Install in Codex

Add the marketplace, then install the plugin:

```bash
codex plugin marketplace add seekwhens/compelling-plugin
codex plugin add compelling@compelling
```

For a local checkout, use `codex plugin marketplace add /absolute/path/to/compelling-plugin`
and the same install command. Start a new session, then connect the `compelling` MCP server
with your Compelling account (OAuth).

## ChatGPT

Once listed, install Compelling from the Plugin Directory at https://chatgpt.com/plugins.

Until then, add it in developer mode: Plugins, Create app, server URL `https://mcp.compelling.ai`,
authentication OAuth. Then connect with your Compelling account and pick your workspace.

## Install in Antigravity

Once listed in the Antigravity Marketplace: Customizations → Plugins → search **Compelling** →
Install, or `agy plugin install compelling`.

From a local checkout: `agy plugin install /absolute/path/to/compelling-plugin`. Then open
Customizations and authenticate the `compelling` MCP server with your Compelling account (OAuth).

## Other clients

Any [Agent Plugins](https://agent-plugins.org/specification)-compatible client can load this
directory (spec v1.0.0) — the spec's client list includes VS Code, Cursor, GitHub Copilot,
ChatGPT/Codex, and Kiro. The repo additionally ships the Claude Code plugin layout
(`.claude-plugin/`), so both ecosystems resolve the same skills and MCP server.

## Structure

```
plugin.json                        # Agent Plugins manifest (agent-plugins.org), source for the generated manifests
mcp.json                           # Agent Plugins MCP declaration
.claude-plugin/plugin.json         # Claude Code plugin manifest (generated)
.claude-plugin/marketplace.json    # Claude Code marketplace catalog (this repo)
.mcp.json                          # Claude Code / Codex MCP declaration
.codex-plugin/plugin.json          # OpenAI Codex / ChatGPT manifest (generated)
.agents/plugins/marketplace.json   # OpenAI Codex marketplace catalog (this repo)
.cursor-plugin/plugin.json         # Cursor / Grok Bot manifest (generated)
.cursor-plugin/marketplace.json    # Cursor / Grok Bot marketplace catalog (generated)
.antigravity-plugin/plugin.json    # Google Antigravity manifest (generated)
mcp_config.json                    # Google Antigravity MCP declaration (generated)
skills/
  build-tam-list/SKILL.md
  enrich-contacts/SKILL.md
  rank-by-icp/SKILL.md
  feedback/SKILL.md
```
